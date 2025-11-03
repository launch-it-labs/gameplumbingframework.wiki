# GPF Quick Reference Cheat Sheet

> One-page reference for common GPF patterns and syntax

**Best Practice:** The recommended way to interact with the DataStore is to write ViewBindings that bind DataStore paths to UI fields. This creates reactive, maintainable UI. See [ViewBindings Guide](advanced/viewbindings/INDEX.md).

---

## Creating a ServerObject

```csharp
[Register("my_object")]              // Required: Register SO type
[Syncable]                           // Optional: Make visible to clients
[DataStorePath("sync.my_objects")]   // Where data appears client-side
[ServerObjectAuth(SOAuth.UNIQUE)]    // Optional: Access control
public class MyObjectSO : ServerObject
{
    // Fields (automatically persisted if not [DataStoreIgnore])
    public string name;
    public int score;
    
    [ExpandData]                     // Expand nested fields
    public Stats stats;
    
    [DataStoreIgnore]                // Don't sync this field
    public string secret;
}
```

---

## Message Handlers

```csharp
// Define message type
public class DoAction : ServerObjectMessage
{
    public int Value { get; set; }
}

// Message handler
[FromClient]  // Allows clients to send this message
private void Handler(DoAction message)
{
    // ALWAYS VALIDATE [FromClient] MESSAGES
    if (message.Value < 0 || message.Value > 100)
        return;  // Invalid input

    // Process message
    this.score += message.Value;

    // Send to another SO
    this.Send(otherSOID, new OtherSO.Notify());
}
```

---

## Deterministic Operations

### Random Numbers (use MessageHook)

#### Simple Random

```csharp
public class RollDice : ServerObjectMessage
{
    public int Result { get; set; }
}

// Hook injects random value BEFORE handler
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RollHook(RollDice msg)
{
    msg.Result = new Random().Next(1, 7);  // 1-6
}

private void Handler(RollDice message)
{
    // message.Result is already set deterministically
    this.lastRoll = message.Result;
}
```

#### Weighted Random Selection

For loot drops, gacha systems, or rarity-based selection:

```csharp
public class SpinWheel : ServerObjectMessage
{
    public string Rarity { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void SpinWheelHook(SpinWheel msg)
{
    var rand = new Random();
    var roll = (float)rand.NextDouble();  // 0.0 to 1.0

    // Weighted probabilities: Common 60%, Rare 30%, Legendary 10%
    if (roll <= 0.60f)
        msg.Rarity = "common";
    else if (roll <= 0.90f)  // 0.60 + 0.30 = 0.90
        msg.Rarity = "rare";
    else
        msg.Rarity = "legendary";
}

private void Handler(SpinWheel message)
{
    // Add item of the determined rarity to player's inventory
    this.AddItemOfRarity(message.Rarity);
}
```

### Time-Based Logic (use ITimeStampReceiver)

```csharp
// For deterministic time, implement ITimeStampReceiver
public class UpdateScore : ServerObjectMessage, ITimeStampReceiver
{
    public int Points { get; set; }
    public DateTime timestamp { get; set; }  // Auto-injected by framework
}

private void Handler(UpdateScore message)
{
    this.score += message.Points;

    // Use message.timestamp, NOT DateTime.UtcNow!
    this.lastUpdateTime = message.timestamp;

    // Calculate time differences
    var secondsSinceLastUpdate = (message.timestamp - this.previousTime).TotalSeconds;
}
```

**⚠️ NEVER use `DateTime.UtcNow` in handlers - use `ITimeStampReceiver` instead!**

---

## SOIDs (Server Object IDs)

```csharp
// Create unique SOID (uses Guid)
var uniqueId = SOID.CreateUnique<PlayerSO>();

// Create named SOID
var namedId = new SOID<PlayerSO>("player_alice");

// Singleton pattern
public static readonly SOID<MatchmakerSO> MainSoid =
    new SOID<MatchmakerSO>("main");

// Get SOID from message source
SOID<PlayerSO> playerSoid = message.Source.GetSOID();
```

### ⚠️ SOID Type Safety

**ALWAYS use typed `SOID<T>` when referencing ServerObjects. NEVER use `string`.**

```csharp
// ✅ CORRECT - Typed SOID
public class TradeMessage : ServerObjectMessage
{
    public SOID<TradeOfferSO> TradeId { get; set; }  // Type-safe
}

// ❌ WRONG - String loses type information
public class TradeMessage : ServerObjectMessage
{
    public string TradeId { get; set; }  // Will cause compile errors!
}

// ✅ CORRECT - Dictionary with SOID keys
public Dictionary<SOID<TradeSO>, List<string>> activeTradesPerPlayer;

// ❌ WRONG - String keys lose type safety
public Dictionary<string, List<string>> activeTradesPerPlayer;
```

**Why:** Using `string` instead of `SOID<T>` causes "Cannot implicitly convert type 'SOID' to 'string'" errors and loses type safety.

---

## Sending Messages

```csharp
// Send to another SO
this.Send(targetSOID, new TargetSO.Message { Value = 42 });

// Send with delay (use constants for delays)
public const float RESPAWN_TIME = 5.0f;
this.Send(targetSOID, new TargetSO.Message(), delaySeconds: RESPAWN_TIME);

// Send to self (delayed action, cooldowns, scheduled events)
this.Send(this.Id, new CheckCooldown { Action = actionId }, delaySeconds: 10.0f);

// Send to singleton SO
this.Send(MatchmakerSO.MainSoid, new MatchmakerSO.JoinQueue());

// Send to different SO type (cross-SO communication)
this.Send(
    LeaderboardSO.MainSoid,
    new LeaderboardSO.UpdateScore {
        PlayerName = this.username,
        Score = this.score
    }
);
```

### Delayed Self-Messages Pattern

Use for cooldowns, scheduled events, time-based logic:

```csharp
public class SpacePlayerSO : ServerObject
{
    public class ApplyAction : ServerObjectMessage, ITimeStampReceiver
    {
        public string Action;
        public DateTime timestamp { get; set; }
    }

    public class CheckScheduled : ServerObjectMessage
    {
        public DateTime timestamp { get; set; }
    }

    [FromClient]
    public void Handler(ApplyAction msg)
    {
        var nextEventTime = this.ProcessAction(msg.Action, msg.timestamp);

        if (nextEventTime != null)
        {
            // Schedule future work
            var span = nextEventTime.Value - msg.timestamp;
            var delaySeconds = (int)Math.Ceiling(span.TotalSeconds);
            this.Send(this.Id, new CheckScheduled { timestamp = nextEventTime.Value }, delaySeconds);
        }
    }

    public void Handler(CheckScheduled msg)
    {
        // Process scheduled event
        this.ProcessScheduledEvent(msg.timestamp);
    }
}
```

**Use cases:**
- Cooldowns (ability used → schedule re-enable)
- Scheduled events (building completes in 5 minutes)
- Timeout handling (match starts in 30 seconds)
- Periodic checks (refresh resources every hour)

---

## DataStore (Client-Side)

```csharp
// Get value from DataStore
var score = DataStore.Instance.Get<int>("sync.players/player_123/score");

// Set value
DataStore.Instance.Set("local.ui.selected", playerId);

// Listen to changes
DataStore.Instance.AddListener<int>("sync.players/player_123/score", (newScore) =>
{
    Debug.Log($"Score changed: {newScore}");
});

// Listen with old/new values
DataStore.Instance.AddListener<int>("sync.players/player_123/score", (oldScore, newScore) =>
{
    Debug.Log($"Score: {oldScore} → {newScore}");
});
```

**Path Format**: `sync.<prefix>/<soid_suffix>/<field_name>`

---

## ViewBindings (Unity UI)

```csharp
// In Unity component
public class ExampleTextVB : MonoBehaviour, IPropReceiver
{
    public DataPath variable;  // Set in Inspector: sync.players/player_123/username
    public Props props { get; set; }
    
    private void Awake()
    {
        Props.Inject(this);
        this.props.AddListener(this.variable, this.Listener);
    }
    
    private void Listener()
    {
        var text = this.props.Get<string>(this.variable);
        GetComponent<Text>().text = text;
    }
}
```

---

## Attributes Quick Reference

| Attribute | Where | Purpose |
|-----------|-------|---------|
| `[Register("prefix")]` | ServerObject | Register SO type (Required) |
| `[Syncable]` | ServerObject | Make visible to clients |
| `[DataStorePath("path")]` | ServerObject | Where data appears in DataStore |
| `[FromClient]` | Handler | Allow clients to send message |
| `[ClientSession]` | Handler | Session lifecycle message |
| `[MessageHook(security)]` | Static method | Pre-process non-deterministic ops |
| `[ExpandData]` | Field | Expand nested fields in DataStore |
| `[DataStoreIgnore]` | Field | Don't sync this field |
| `[ServerObjectAuth(type)]` | ServerObject | Access control |

---

## Hook Security

```csharp
// Shared with all clients (dice roll, public random)
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]

// Server secret (auth tokens, sensitive data)
[MessageHook(HookSecurity.SERVER_SECRET)]

// Client prediction (instant feedback)
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, isClientPredictable: true)]

// Access other SOs (performance cost!)
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, useInputSOs: true)]
```

---

## Testing

```csharp
// Unit test
[TestFixture]
[Category("Feature")]
internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<MySO>.Create();
        
        // Send message
        var outcome = await probe.ClientSend(new MySO.DoAction { Value = 42 });
        
        // Assert state
        Assert.That(probe.so.value, Is.EqualTo(42));
        
        // Assert messages sent
        outcome.AssertMessageWasSent<OtherSO.Notify>();
    }
}

// Integration test
[TestFixture]
internal sealed class MySystemTest : ServerObjectTest
{
    public override async Task Run()
    {
        var soid = new SOID<MySO>("test");
        
        // Send message
        await this.Send(soid, new MySO.DoAction());
        
        // Wait for condition
        await this.WaitForCondition(() => 
        {
            var so = this.GetSO<MySO>(soid);
            return so.ready;
        }, timeout: 5.0f);
        
        // Assert
        var so = this.GetSO<MySO>(soid);
        Assert.That(so.value, Is.EqualTo(42));
    }
}
```

---

## Common Patterns

### PlayerSO Pattern
```csharp
[Register("player")]
[Syncable]
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    public string username;
    public Vector3 position;
    
    [FromClient]
    private void Handler(Move msg)
    {
        // Validate
        if (msg.Direction.magnitude > 1f) return;
        
        // Update
        this.position += msg.Direction;
    }
}
```

### Singleton Pattern
```csharp
[Register("matchmaker")]
public class MatchmakerSO : ServerObject
{
    public static readonly SOID<MatchmakerSO> MainSoid = 
        new SOID<MatchmakerSO>("main");
}

// Usage:
this.Send(MatchmakerSO.MainSoid, new MatchmakerSO.JoinQueue());
```

### View Pattern
```csharp
// Private: rapid updates
[Register("leaderboard")]
public class LeaderboardSO : ServerObject  // Not [Syncable]
{
    private Dictionary<SOID, int> allScores;  // All players
    
    private void UpdateView()
    {
        var topScores = GetTopScores(10);
        this.Send(viewSoid, new LeaderboardViewSO.Update { Scores = topScores });
    }
}

// Public: rate-limited view
[Register("leaderboard_view")]
[Syncable]
[DataStorePath("sync.leaderboard")]
public class LeaderboardViewSO : ServerObject
{
    public ScoreEntry[] topScores;  // Only top 10
}
```

---

## Validation Pattern

```csharp
[FromClient]
private void Handler(Attack message)
{
    // Validate target exists
    if (!IsValidTarget(message.TargetId))
        return;
    
    // Validate range
    if (Vector3.Distance(this.position, target.position) > attackRange)
        return;
    
    // Validate cooldown
    if (Time.Now - lastAttackTime < cooldownSeconds)
        return;
    
    // Validate resources
    if (this.mana < attackCost)
        return;
    
    // NOW process attack (all validation passed)
    ProcessAttack(message.TargetId);
}
```

---

## Client Connection (Syncer)

```csharp
// In Unity MonoBehaviour
var syncer = Syncer.Instance;

// Connect to server
await syncer.Connect(serverUrl);

// Sync to SO
await syncer.Sync<PlayerSO>(playerSoid);

// Send message
await syncer.Send(playerSoid, new PlayerSO.Move { Direction = Vector3.forward });

// Unbind
await syncer.Unbind<PlayerSO>(playerSoid);

// Disconnect
await syncer.Disconnect();
```

---

## Deployment (Unity Editor)

1. Open **GPF** → **Stack Manager**
2. Configure settings (region, instance size)
3. Click **Deploy Stack**
4. Wait for CloudFormation to complete
5. Test against deployed server

---

## Troubleshooting

| Error | Solution |
|-------|----------|
| "Handler does not accept messages from a client" | Add `[FromClient]` to handler |
| "No handler found for message type" | Implement `Handler(MessageType msg)` |
| "SOID exceeds max length" | Use shorter suffix |
| "Message exceeding maximum hops" | Infinite loop - check message sends |
| "Hook altered state" | Hooks must be deterministic (no SO field changes) |

---

## Key Principles

1. **Infraless** - GPF handles persistence, sync, scaling automatically
2. **Validate** - Always validate `[FromClient]` messages
3. **Deterministic** - Handlers must be deterministic; use hooks for randomness
4. **Test Early** - MockCloud → Real Server
5. **Start Simple** - Add patterns (View, Sharding) when needed
6. **Focus SOs** - Each SO has one clear purpose
7. **World Always On** - Server continues even when clients disconnect

---

## File Organization

```
Assets/
  GamePlumbing/          # GPF SDK (don't modify)
  Apps/
    YourGame/
      ServerObjects/     # Your ServerObject classes
      Scripts/
        Controllers/     # Unity game controllers
        Editor/
          Tests/         # Unit and integration tests
```

---

## Learning Path

1. Study `CoinPlayerSO` example - Simple SO with messages
2. Study `MatchmakerSO` example - Singleton and coordination
3. Read `ARCHITECTURAL_PATTERNS.md` - Common patterns
4. Read `ATTRIBUTE_REFERENCE.md` - All attributes explained
5. Read `TESTING_GUIDE.md` - How to test
6. Build your first SO!

---

## Quick Start Template

```csharp
using GPF.ServerObjects;

[Register("my_feature")]
[Syncable]
[DataStorePath("sync.my_features")]
public class MyFeatureSO : ServerObject
{
    // State
    public int value;
    
    // Message
    public class UpdateValue : ServerObjectMessage
    {
        public int NewValue { get; set; }
    }
    
    // Hook (if needed)
    [MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
    public static void UpdateValueHook(UpdateValue msg)
    {
        msg.Timestamp = DateTime.UtcNow;
    }
    
    // Handler
    [FromClient]
    private void Handler(UpdateValue message)
    {
        // Validate
        if (message.NewValue < 0) return;
        
        // Update
        this.value = message.NewValue;
    }
}
```

---

**Remember**: When in doubt, look at the examples in `Assets/Apps/`!
