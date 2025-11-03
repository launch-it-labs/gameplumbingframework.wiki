# Scheduling and Delayed Messages Guide

This guide covers how to schedule tasks, implement timers, and create recurring jobs using GPF's delayed message system.

## Table of Contents

- [Overview](#overview)
- [Core Concepts](#core-concepts)
- [ITimeStampReceiver Interface](#itimestampreceiver-interface)
- [Delayed Message Sending](#delayed-message-sending)
- [Building a Complete Scheduler](#building-a-complete-scheduler)
- [Common Patterns](#common-patterns)
- [Best Practices](#best-practices)

---

## Overview

GPF provides built-in support for scheduling through:
- **Delayed message sending** - Send messages with a delay
- **ITimeStampReceiver** - Get accurate server timestamps
- **Self-scheduling patterns** - ServerObjects can schedule themselves

Common use cases:
- Cooldown timers
- Session timeouts
- Recurring events (daily rewards, weekly resets)
- Scheduled game events
- Background maintenance tasks
- Rate limiting

---

## Core Concepts

### Delayed Message Sending

You can send any message with a delay using the `Send()` method:

```csharp
// Send a message after 5 seconds
this.Send(targetSOID, new MyMessage(), delayInSeconds: 5.0f);

// Send to self after 10 seconds
this.Send(this.Id, new CheckStatus(), delayInSeconds: 10.0f);
```

**Key points:**
- Delay is in seconds (float)
- Messages are guaranteed to arrive **after** the delay (not exactly at the delay time)
- Delayed messages persist across server restarts (if ServerObject is syncable)
- Use for both one-time and recurring tasks

---

## ITimeStampReceiver Interface

Get accurate server timestamps in your messages to handle timing correctly.

### Basic Usage

```csharp
public class MyMessage : ServerObjectMessage, ITimeStampReceiver
{
    public DateTime timestamp { get; set; }
}

public void Handler(MyMessage msg)
{
    // msg.timestamp contains the server time when the message was processed
    var now = msg.timestamp;

    // Calculate time-based logic
    var futureTime = now + TimeSpan.FromMinutes(5);
}
```

### Why Use ITimeStampReceiver?

**Don't do this:**
```csharp
// BAD - Client time can be wrong, manipulated, or out of sync
public class BadMessage : ServerObjectMessage
{
    public DateTime clientTime; // Never trust client-provided time!
}
```

**Do this:**
```csharp
// GOOD - Server provides accurate timestamp
public class GoodMessage : ServerObjectMessage, ITimeStampReceiver
{
    public DateTime timestamp { get; set; } // Automatically set by server
}
```

**Benefits:**
- Guaranteed accurate server time
- Prevents client time manipulation
- Consistent across all clients and servers
- Works correctly across time zones

---

## Building a Complete Scheduler

Here's a production-ready scheduler implementation that supports one-time and recurring jobs.

### The Scheduler ServerObject

```csharp
using System;
using System.Collections.Generic;
using GPF.ServerObjects;

[Register("chron_scheduler")]
public class ChronSchedulerSO : ServerObject
{
    public static SOID<ChronSchedulerSO> MainSOID = new SOID<ChronSchedulerSO>("main");

    // Job notification message
    public class RunChronJob : ServerObjectMessage { }

    // Track one-time scheduled jobs
    public Dictionary<DateTime, List<SOID>> Scheduled = new();

    // Track repeating jobs
    public class RunInterval
    {
        public DateTime next;
        public TimeSpan interval;
    }
    public Dictionary<SOID, RunInterval> Repeating = new();

    // Message ID to prevent stale messages
    public int MessageId;

    // Initialize the scheduler
    public class Start : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    public void Handler(Start msg)
    {
        this.RunNext(msg.timestamp);
    }

    // Schedule a one-time job
    public class ScheduleAt : ServerObjectMessage, ITimeStampReceiver
    {
        public SOID target;
        public DateTime runAt;
        public DateTime timestamp { get; set; }
    }

    public void Handler(ScheduleAt msg)
    {
        // If time already passed, run immediately
        if (msg.runAt <= msg.timestamp)
        {
            this.Send(msg.target, new RunChronJob());
            return;
        }

        // Add to scheduled jobs
        if (!this.Scheduled.ContainsKey(msg.runAt))
        {
            this.Scheduled.Add(msg.runAt, new List<SOID>());
        }
        this.Scheduled[msg.runAt].Add(msg.target);

        this.RunNext(msg.timestamp);
    }

    // Cancel a scheduled job
    public class CancelAt : ServerObjectMessage
    {
        public SOID target;
        public DateTime runAt;
    }

    public void Handler(CancelAt msg)
    {
        if (this.Scheduled.ContainsKey(msg.runAt))
        {
            this.Scheduled[msg.runAt].Remove(msg.target);
            if (this.Scheduled[msg.runAt].Count == 0)
            {
                this.Scheduled.Remove(msg.runAt);
            }
        }
    }

    // Schedule a repeating job
    public class ScheduleRepeating : ServerObjectMessage, ITimeStampReceiver
    {
        public SOID target;
        public TimeSpan interval;
        public bool sendNow;
        public DateTime timestamp { get; set; }
    }

    public void Handler(ScheduleRepeating msg)
    {
        var info = new RunInterval
        {
            interval = msg.interval,
            next = msg.timestamp + msg.interval,
        };

        // Run immediately if requested
        if (msg.sendNow)
        {
            this.Send(msg.target, new RunChronJob());
        }
        // Preserve earlier next run time if already scheduled
        else if (this.Repeating.ContainsKey(msg.target))
        {
            if (this.Repeating[msg.target].next < info.next)
            {
                info.next = this.Repeating[msg.target].next;
            }
        }

        this.Repeating[msg.target] = info;
        this.RunNext(msg.timestamp);
    }

    // Cancel a repeating job
    public class CancelRepeating : ServerObjectMessage
    {
        public SOID target;
    }

    public void Handler(CancelRepeating msg)
    {
        if (this.Repeating.ContainsKey(msg.target))
        {
            this.Repeating.Remove(msg.target);
        }
    }

    // Internal message for running scheduled jobs
    public class RunJobs : ServerObjectMessage, ITimeStampReceiver
    {
        public int MessageId;
        public DateTime timestamp { get; set; }
    }

    public void Handler(RunJobs msg)
    {
        // Ignore stale delayed messages
        if (msg.MessageId != this.MessageId)
        {
            return;
        }

        // Run one-time jobs that are due
        var remove = new List<DateTime>();
        foreach (var kvp in this.Scheduled)
        {
            if (kvp.Key <= msg.timestamp)
            {
                foreach (var soid in kvp.Value)
                {
                    this.Send(soid, new RunChronJob());
                }
                remove.Add(kvp.Key);
            }
        }
        foreach (var time in remove)
        {
            this.Scheduled.Remove(time);
        }

        // Run repeating jobs that are due
        foreach (var kvp in this.Repeating)
        {
            if (kvp.Value.next <= msg.timestamp)
            {
                this.Send(kvp.Key, new RunChronJob());
                kvp.Value.next = msg.timestamp + kvp.Value.interval;
            }
        }

        this.RunNext(msg.timestamp);
    }

    // Schedule the next run
    private void RunNext(DateTime now)
    {
        if (this.Scheduled.Count == 0 && this.Repeating.Count == 0)
        {
            return;
        }

        // Find the next time we need to wake up
        var next = DateTime.MaxValue;
        foreach (var kvp in this.Scheduled)
        {
            if (kvp.Key < next)
            {
                next = kvp.Key;
            }
        }
        foreach (var kvp in this.Repeating)
        {
            if (kvp.Value.next < next)
            {
                next = kvp.Value.next;
            }
        }

        // Increment MessageId to invalidate any previous delayed messages
        this.MessageId++;

        // Send delayed message to ourselves
        var delaySeconds = (float)(next - now).TotalSeconds;
        this.Send(this.Id, new RunJobs { MessageId = MessageId, remainingHops = this.RemainingHops + 1 }, delaySeconds);
    }
}
```

### Receiving Scheduled Jobs

```csharp
[DataStorePath("sync.my_receiver")]
[Syncable]
[Register("my_receiver")]
public class MyReceiverSO : ServerObject
{
    public static SOID<MyReceiverSO> MainSOID = new SOID<MyReceiverSO>("main");

    public int TimesRun;

    // Handle scheduled job
    public void Handler(ChronSchedulerSO.RunChronJob msg)
    {
        this.TimesRun++;

        // Your scheduled task logic here
        this.Logger.Log($"Scheduled job ran! Total runs: {TimesRun}");
    }
}
```

### Using the Scheduler

```csharp
using System;
using GPF.ServerObjects;

public class SchedulerStartup : Startup
{
    public override void Start(IGPFLogger logger, ServerEnv env, ITimeService timeService)
    {
        // Start the scheduler
        this.Send(ChronSchedulerSO.MainSOID, new ChronSchedulerSO.Start { });

        // Schedule a one-time job 5 seconds from now
        this.Send(ChronSchedulerSO.MainSOID,
            new ChronSchedulerSO.ScheduleAt
            {
                target = MyReceiverSO.MainSOID,
                runAt = timeService.UtcNow + TimeSpan.FromSeconds(5)
            });

        // Schedule a repeating job every 5 minutes
        this.Send(ChronSchedulerSO.MainSOID,
            new ChronSchedulerSO.ScheduleRepeating
            {
                target = MyReceiverSO.MainSOID,
                interval = TimeSpan.FromMinutes(5),
                sendNow = true // Run immediately, then every 5 minutes
            });

        // Schedule daily reset at midnight
        var now = timeService.UtcNow;
        var tomorrow = now.Date.AddDays(1); // Next midnight UTC
        this.Send(ChronSchedulerSO.MainSOID,
            new ChronSchedulerSO.ScheduleAt
            {
                target = DailyResetSO.MainSOID,
                runAt = tomorrow
            });
    }
}
```

---

## Common Patterns

### Pattern 1: Cooldown Timer

```csharp
[DataStorePath("sync.player_with_cooldown")]
[Syncable]
[Register("player_with_cooldown")]
public class PlayerWithCooldownSO : ServerObject
{
    public DateTime? abilityReadyAt; // null = ready now

    public class UseAbility : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    [FromClient]
    public void Handler(UseAbility msg)
    {
        // Check if on cooldown
        if (this.abilityReadyAt.HasValue && msg.timestamp < this.abilityReadyAt)
        {
            var remaining = (this.abilityReadyAt.Value - msg.timestamp).TotalSeconds;
            this.Logger.Log($"On cooldown for {remaining:F1} more seconds");
            return;
        }

        // Use ability
        this.Logger.Log("Ability used!");

        // Set 10 second cooldown
        this.abilityReadyAt = msg.timestamp + TimeSpan.FromSeconds(10);

        // Optional: Schedule self-clear when cooldown expires
        this.Send(this.Id, new ClearCooldown(), delayInSeconds: 10.0f);
    }

    public class ClearCooldown : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    public void Handler(ClearCooldown msg)
    {
        // Only clear if this message isn't stale
        if (this.abilityReadyAt.HasValue && msg.timestamp >= this.abilityReadyAt)
        {
            this.abilityReadyAt = null;
        }
    }
}
```

### Pattern 2: Session Timeout

```csharp
[DataStorePath("sync.session")]
[Syncable]
[Register("session")]
public class SessionSO : ServerObject
{
    public bool IsActive;
    public int TimeoutMessageId; // Prevent stale timeout messages

    public class Activity : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    [FromClient]
    public void Handler(Activity msg)
    {
        if (!this.IsActive)
        {
            this.IsActive = true;
            this.Logger.Log("Session started");
        }

        // Refresh timeout - 5 minutes of inactivity
        this.TimeoutMessageId++;
        this.Send(this.Id,
            new CheckTimeout { MessageId = this.TimeoutMessageId },
            delayInSeconds: 300.0f);
    }

    public class CheckTimeout : ServerObjectMessage, ITimeStampReceiver
    {
        public int MessageId;
        public DateTime timestamp { get; set; }
    }

    public void Handler(CheckTimeout msg)
    {
        // Ignore stale timeout messages
        if (msg.MessageId != this.TimeoutMessageId)
        {
            return;
        }

        // No activity for 5 minutes - timeout
        this.IsActive = false;
        this.Logger.Log("Session timed out");
    }
}
```

### Pattern 3: Daily Reset

```csharp
[DataStorePath("sync.daily_rewards")]
[Syncable]
[Register("daily_rewards")]
public class DailyRewardsSO : ServerObject
{
    public int DailyClaimsRemaining;
    public DateTime NextResetAt;

    public class Initialize : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    public void Handler(Initialize msg)
    {
        this.DailyClaimsRemaining = 3;

        // Schedule reset at next midnight UTC
        var tomorrow = msg.timestamp.Date.AddDays(1);
        this.NextResetAt = tomorrow;

        var delaySeconds = (float)(tomorrow - msg.timestamp).TotalSeconds;
        this.Send(this.Id, new DailyReset(), delayInSeconds: delaySeconds);
    }

    public class ClaimReward : ServerObjectMessage
    {
    }

    [FromClient]
    public void Handler(ClaimReward msg)
    {
        if (this.DailyClaimsRemaining > 0)
        {
            this.DailyClaimsRemaining--;
            this.Logger.Log($"Reward claimed! {this.DailyClaimsRemaining} remaining");
        }
        else
        {
            this.Logger.Log("No claims remaining today");
        }
    }

    public class DailyReset : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    public void Handler(DailyReset msg)
    {
        // Reset claims
        this.DailyClaimsRemaining = 3;
        this.Logger.Log("Daily reset occurred");

        // Schedule next reset (tomorrow at midnight UTC)
        var tomorrow = msg.timestamp.Date.AddDays(1);
        this.NextResetAt = tomorrow;

        var delaySeconds = (float)(tomorrow - msg.timestamp).TotalSeconds;
        this.Send(this.Id, new DailyReset(), delayInSeconds: delaySeconds);
    }
}
```

### Pattern 4: Rate Limiting

```csharp
[DataStorePath("sync.rate_limited")]
[Syncable]
[Register("rate_limited")]
public class RateLimitedSO : ServerObject
{
    public int ActionsThisWindow;
    public DateTime WindowStartedAt;
    public const int MaxActionsPerMinute = 10;

    public class PerformAction : ServerObjectMessage, ITimeStampReceiver
    {
        public DateTime timestamp { get; set; }
    }

    [FromClient]
    public void Handler(PerformAction msg)
    {
        // Reset window if more than 1 minute has passed
        if ((msg.timestamp - this.WindowStartedAt).TotalMinutes >= 1)
        {
            this.ActionsThisWindow = 0;
            this.WindowStartedAt = msg.timestamp;
        }

        // Check rate limit
        if (this.ActionsThisWindow >= MaxActionsPerMinute)
        {
            var windowEnds = this.WindowStartedAt.AddMinutes(1);
            var remainingSeconds = (windowEnds - msg.timestamp).TotalSeconds;
            this.Logger.Log($"Rate limited! Try again in {remainingSeconds:F1} seconds");
            return;
        }

        // Perform action
        this.ActionsThisWindow++;
        this.Logger.Log($"Action performed ({this.ActionsThisWindow}/{MaxActionsPerMinute})");
    }
}
```

---

## Best Practices

### 1. Always Use MessageId to Prevent Stale Messages

When rescheduling yourself, increment a MessageId to invalidate previous delayed messages:

```csharp
public int ScheduleId;

public void Handler(StartTimer msg)
{
    this.ScheduleId++;
    this.Send(this.Id, new TimerExpired { Id = this.ScheduleId }, delayInSeconds: 10.0f);
}

public class TimerExpired : ServerObjectMessage
{
    public int Id;
}

public void Handler(TimerExpired msg)
{
    // Ignore stale messages
    if (msg.Id != this.ScheduleId)
    {
        return;
    }

    // Process timer expiration
}
```

### 2. Use ITimeStampReceiver for All Time-Based Logic

```csharp
// GOOD
public class MyMessage : ServerObjectMessage, ITimeStampReceiver
{
    public DateTime timestamp { get; set; }
}

public void Handler(MyMessage msg)
{
    var now = msg.timestamp; // Use this
}

// BAD - don't use DateTime.UtcNow in handlers
public void Handler(MyMessage msg)
{
    var now = DateTime.UtcNow; // Don't do this - timing inconsistencies
}
```

### 3. Handle Edge Cases

```csharp
public void Handler(ScheduleAt msg)
{
    // Handle: What if time already passed?
    if (msg.runAt <= msg.timestamp)
    {
        this.Send(msg.target, new RunJob());
        return;
    }

    // Handle: What if delay is too short?
    var minDelay = TimeSpan.FromSeconds(1);
    if (msg.runAt - msg.timestamp < minDelay)
    {
        this.Send(msg.target, new RunJob());
        return;
    }

    // Normal scheduling
    // ...
}
```

### 4. Consider Persistence

Syncable ServerObjects persist across server restarts, including delayed messages:

```csharp
// Delayed messages are preserved if the ServerObject is [Syncable]
[DataStorePath("sync.persistent_timer")]
[Syncable] // This ServerObject and its delayed messages survive restarts
[Register("persistent_timer")]
public class PersistentTimerSO : ServerObject
{
    // Scheduled messages will still arrive after server restart
}
```

### 5. Use remainingHops for Self-Scheduling

When sending messages to yourself that might forward to others, preserve hops:

```csharp
// Prevent infinite hop chains
this.Send(this.Id,
    new RunJobs { remainingHops = this.RemainingHops + 1 },
    delayInSeconds: 5.0f);
```

---

## Related Documentation

- [ADVANCED_PATTERNS.md](../advanced/ADVANCED_PATTERNS.md) - Advanced ServerObject patterns
- [ATTRIBUTE_REFERENCE.md](../reference/ATTRIBUTE_REFERENCE.md) - All GPF attributes
- [API_REFERENCE.md](../reference/API_REFERENCE.md) - Complete API documentation

---

## Summary

**Key Takeaways:**

1. **Use delayed messages** - `Send(id, msg, delayInSeconds)` for all scheduling
2. **Use ITimeStampReceiver** - Get accurate server timestamps automatically
3. **Use MessageId versioning** - Prevent stale delayed messages from executing
4. **Self-scheduling pattern** - ServerObjects can schedule themselves efficiently
5. **Handle edge cases** - Past times, negative delays, rate limits

With these patterns, you can build sophisticated timing systems for cooldowns, sessions, events, and background tasks!
