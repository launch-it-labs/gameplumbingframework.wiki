# Testing API Reference

**Complete API reference for testing ServerObjects in GPF.**

**See Also:**
- [Testing Guide](../guides/TESTING_GUIDE.md) - Best practices and workflows
- [API Reference](API_REFERENCE.md) - Complete framework API

---

## Table of Contents

1. [Test Base Classes](#test-base-classes)
2. [SOUnitTester](#sounit tester)
3. [FieldIs Operations](#fieldis-operations)
4. [Test Assertions](#test-assertions)
5. [Common Patterns](#common-patterns)
6. [Common Mistakes](#common-mistakes)

---

## Test Base Classes

### ServerObjectUnitTest

**Namespace:** `GPFEditor`
**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Editor/Testing/ServerObjectUnitTest.cs`

**Purpose:** Base class for unit tests that test a single ServerObject in isolation.

```csharp
using GPFEditor;
using NUnit.Framework;
using UnityEngine;  // Required for Debug.Log

[TestFixture]
[Category("MyFeature")]
internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        Debug.Log("Starting test");  // Use Unity Debug.Log for logging

        var probe = SOUnitTester<MySO>.Create();
        // Test logic here...
    }
}
```

**Logging:** Use Unity's `Debug.Log()`, `Debug.LogWarning()`, `Debug.LogError()` - NOT `this.LogInfo()`

---

### ServerObjectTest

**Namespace:** `GPFEditor`
**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Editor/Testing/ServerObjectTest.cs`

**Purpose:** Base class for integration tests with full framework (Syncer, DataStore, networking).

```csharp
using GPFEditor;
using NUnit.Framework;

[Category("MyFeature")]
internal sealed class MyIntegrationTest : ServerObjectTest
{
    public override async Task Run()
    {
        this.LogInfo("Starting integration test");  // ✅ Use this.LogInfo() here

        var syncer = this.CreateSyncer("player1");
        // Test logic here...
    }

    // Available methods:
    protected Syncer CreateSyncer(string userId);
    protected void LogDebug(string text);
    protected void LogInfo(string text);
}
```

**Logging:** Use `this.LogInfo()` and `this.LogDebug()` - NOT Unity's Debug.Log

---

## SOUnitTester

**Namespace:** `GPFEditor`
**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Editor/Testing/SOUnitTester.cs`

**Purpose:** Test utility for unit testing individual ServerObjects.

### API

```csharp
public static class SOUnitTester<T> where T : ServerObject
{
    // Create a new SO for testing
    public static SOUnitTester<T> Create(string suffixOverride = null);

    // Access the SO being tested
    public T so { get; }

    // Send message as if from client
    public Task<SentMessages> ClientSend(ServerObjectMessage message);

    // Send message as if from another SO
    public Task<SentMessages> ServerSend(SOID source, ServerObjectMessage message);

    // Send message with full control (source + delay)
    public Task<SentMessages> TrustedSend(SOID source, ServerObjectMessage message, float delay = 0);
}
```

### Create() Method

```csharp
// ✅ CORRECT - Generate random suffix
var probe = SOUnitTester<PlayerSO>.Create();

// ✅ CORRECT - Use custom string suffix for singletons
var probe = SOUnitTester<TradePileSO>.Create("main");

// ❌ WRONG - Cannot pass SOID to Create()
var probe = SOUnitTester<TradePileSO>.Create(TradePileSO.MainSoid);
```

**Error:** `Argument 1: cannot convert from 'SOID<T>' to 'int'`
**Fix:** Pass a string suffix instead: `Create("main")`

### TrustedSend() Method

```csharp
// ✅ CORRECT - Source is first positional parameter
await probe.TrustedSend(targetId, new TradeOfferSO.Accept());
await probe.TrustedSend(probe.so.Id, new MySO.Message());

// With delay
await probe.TrustedSend(probe.so.Id, new MySO.Message(), delay: 1.0f);

// ❌ WRONG - Named 'source' parameter doesn't exist
await probe.TrustedSend(probe.so.Id, new MySO.Message(), source: targetId);
```

**Error:** `The best overload for 'TrustedSend' does not have a parameter named 'source'`
**Fix:** Use positional parameters: `TrustedSend(sourceSOID, message, delay)`

### Example

```csharp
[TestFixture]
[Category("Trading")]
internal sealed class TradeOfferSOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<TradeOfferSO>.Create();

        // Test initialization
        await probe.TrustedSend(probe.so.Id, new TradeOfferSO.Init
        {
            InitiatorId = SOID.CreateUnique<PlayerSO>(),
            TargetId = SOID.CreateUnique<PlayerSO>()
        });

        Assert.That(probe.so.state, Is.EqualTo(TradeOfferSO.State.PENDING));

        // Test client message
        var outcome = await probe.ClientSend(new TradeOfferSO.Accept());
        Assert.That(probe.so.state, Is.EqualTo(TradeOfferSO.State.ACCEPTED));

        // Verify messages sent
        outcome.AssertMessageWasSent<PlayerSO.TradeAccepted>();
    }
}
```

---

## FieldIs Operations

**Namespace:** `GPF`
**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/Syncer/FieldOperations.cs`

**Purpose:** Condition helpers for `Syncer.WaitFor()` in integration tests.

### Available Methods

```csharp
public static class FieldIs
{
    // Field equals value
    public static IFieldOperation Equal<T>(T value);

    // Field not equal to value
    public static IFieldOperation NotEqual<T>(T value);

    // Field is not null/default
    public static IFieldOperation Initialized();

    // Collection has specific count
    public static IFieldOperation WithCount(int count);

    // Field equals one of the provided values
    public static IFieldOperation EqualToItemIn<T>(params T[] values);
}
```

### Examples

```csharp
// Wait for field to equal value
await syncer.WaitFor(player, "score", FieldIs.Equal(100));
await syncer.WaitFor(player, "username", FieldIs.Equal("alice"));

// Wait for field to be initialized
await syncer.WaitFor(player, "matchId", FieldIs.Initialized());

// Wait for collection to have count
await syncer.WaitFor(player, "inventory", FieldIs.WithCount(5));
await syncer.WaitFor(player, "cards", FieldIs.WithCount(0));

// Wait for field to be one of several values
await syncer.WaitFor(player, "state", FieldIs.EqualToItemIn(
    PlayerState.READY,
    PlayerState.IN_GAME
));
```

### Common Mistakes

```csharp
// ❌ WRONG - These methods don't exist
await syncer.WaitFor(player, "score", FieldIs.GreaterThan(100));
await syncer.WaitFor(player, "score", FieldIs.LessThan(50));
await syncer.WaitFor(player, "score", FieldIs.GreaterThanOrEqual(50));
await syncer.WaitFor(player, "cards", FieldIs.Count(5));

// ✅ CORRECT - Use these instead
await syncer.WaitFor(player, "score", FieldIs.Equal(100));
await syncer.WaitFor(player, "cards", FieldIs.WithCount(5));
await syncer.WaitFor(player, "state", FieldIs.EqualToItemIn(State.READY, State.ACTIVE));
```

**Errors:**
- `'FieldIs' does not contain a definition for 'Count'` → Use `WithCount()`
- `'FieldIs' does not contain a definition for 'GreaterThan'` → Use `Equal()` or logic in test
- `'FieldIs' does not contain a definition for 'GreaterThanOrEqual'` → Use `Equal()` or `EqualToItemIn()`

---

## Test Assertions

### SentMessages API

After sending a message with `ClientSend()`, `ServerSend()`, or `TrustedSend()`, you get a `SentMessages` object:

```csharp
var outcome = await probe.ClientSend(new MySO.DoAction());

// Check if specific message was sent
outcome.AssertMessageWasSent<OtherSO.Notify>();

// Check message was sent to specific destination
outcome.AssertMessageWasSent<OtherSO.Notify>(destinationSOID);

// Get sent message for inspection
var msg = outcome.GetSentMessage<OtherSO.Notify>();
Assert.That(msg, Is.Not.Null);
Assert.That(msg.Message.Value, Is.EqualTo(42));

// Get all messages of a type
var messages = outcome.GetSentMessages<OtherSO.Notify>();
Assert.That(messages.Count(), Is.EqualTo(2));  // Use LINQ .Count() method

// Check message count on outcome itself
Assert.That(outcome, Has.Count.EqualTo(3));  // outcome supports Has.Count
```

### NUnit Assertions

Use standard NUnit assertions:

```csharp
// State assertions
Assert.That(probe.so.value, Is.EqualTo(42));
Assert.That(probe.so.items, Has.Count.EqualTo(5));
Assert.That(probe.so.username, Is.Not.Null);

// Boolean assertions
Assert.IsTrue(probe.so.isActive);
Assert.IsFalse(probe.so.isExpired);

// Collection assertions
Assert.Contains("card_123", probe.so.inventory);
Assert.That(probe.so.players, Is.Empty);
```

---

## Common Patterns

### Testing Singleton ServerObjects

```csharp
[TestFixture]
[Category("Leaderboard")]
internal sealed class LeaderboardSOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        // Use string suffix for singletons
        var probe = SOUnitTester<LeaderboardSO>.Create("main");

        // Test adding scores
        await probe.TrustedSend(probe.so.Id, new LeaderboardSO.AddScore
        {
            PlayerId = SOID.CreateUnique<PlayerSO>(),
            Score = 1000
        });

        Assert.That(probe.so.scores, Has.Count.EqualTo(1));
    }
}
```

### Testing Message Chains

```csharp
[TestFixture]
internal sealed class TradeFlowUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<TradeOfferSO>.Create();
        var initiatorId = SOID.CreateUnique<PlayerSO>();
        var targetId = SOID.CreateUnique<PlayerSO>();

        // Initialize trade
        await probe.TrustedSend(probe.so.Id, new TradeOfferSO.Init
        {
            InitiatorId = initiatorId,
            TargetId = targetId
        });

        // Target accepts (simulated from target player)
        var outcome = await probe.TrustedSend(targetId, new TradeOfferSO.Accept());

        // Verify state changed
        Assert.That(probe.so.state, Is.EqualTo(TradeOfferSO.State.ACCEPTED));

        // Verify notifications sent
        outcome.AssertMessageWasSent<PlayerSO.TradeAccepted>(initiatorId);
        outcome.AssertMessageWasSent<PlayerSO.TradeAccepted>(targetId);
    }
}
```

### Testing Integration with Multiple SOs

```csharp
[Category("Matchmaking")]
internal sealed class MatchmakingTest : ServerObjectTest
{
    public override async Task Run()
    {
        this.LogInfo("Testing matchmaking flow");

        // Create two players
        var player1Syncer = this.CreateSyncer("player1");
        var player2Syncer = this.CreateSyncer("player2");

        var player1Id = SOID.CreateUnique<PlayerSO>();
        var player2Id = SOID.CreateUnique<PlayerSO>();

        var player1 = await player1Syncer.Sync(player1Id);
        var player2 = await player2Syncer.Sync(player2Id);

        // Both join queue
        player1Syncer.Send(MatchmakerSO.MainSoid, new MatchmakerSO.JoinQueue
        {
            PlayerId = player1Id
        });

        player2Syncer.Send(MatchmakerSO.MainSoid, new MatchmakerSO.JoinQueue
        {
            PlayerId = player2Id
        });

        // Wait for match to be created
        await player1Syncer.WaitFor(player1, "matchId", FieldIs.Initialized());
        await player2Syncer.WaitFor(player2, "matchId", FieldIs.Initialized());

        // Verify same match
        Assert.That(player1.matchId, Is.EqualTo(player2.matchId));

        this.LogInfo("✓ Match created successfully");
    }
}
```

---

## Common Mistakes

### 1. Wrong Logging Method

```csharp
// ❌ WRONG - Unit tests
internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        this.LogInfo("Test");  // ERROR: Method doesn't exist
    }
}

// ✅ CORRECT - Unit tests
using UnityEngine;

internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        Debug.Log("Test");  // Use Unity Debug.Log
    }
}

// ✅ CORRECT - Integration tests
internal sealed class MyTest : ServerObjectTest
{
    public override async Task Run()
    {
        this.LogInfo("Test");  // this.LogInfo() is available here
    }
}
```

### 2. Wrong SOUnitTester.Create() Parameter

```csharp
// ❌ WRONG
var probe = SOUnitTester<TradePileSO>.Create(TradePileSO.MainSoid);
// Error: cannot convert from 'SOID<TradePileSO>' to 'int'

// ✅ CORRECT
var probe = SOUnitTester<TradePileSO>.Create("main");
```

### 3. Wrong FieldIs Method

```csharp
// ❌ WRONG
await syncer.WaitFor(player, "cards", FieldIs.Count(5));
// Error: 'FieldIs' does not contain a definition for 'Count'

// ✅ CORRECT
await syncer.WaitFor(player, "cards", FieldIs.WithCount(5));
```

### 4. Wrong TrustedSend Signature

```csharp
// ❌ WRONG - Named 'source' parameter
await probe.TrustedSend(probe.so.Id, new MySO.Message(), source: sourceId);
// Error: does not have a parameter named 'source'

// ✅ CORRECT - Source is first positional parameter
await probe.TrustedSend(sourceId, new MySO.Message());
```

### 5. Missing using Statements

```csharp
// ❌ WRONG - Missing namespaces
internal sealed class MySOUnit : ServerObjectUnitTest  // ERROR: Type not found
{
    public override async Task Run()
    {
        Debug.Log("Test");  // ERROR: Debug not found
    }
}

// ✅ CORRECT - All required namespaces
using GPFEditor;       // For ServerObjectUnitTest
using NUnit.Framework; // For [TestFixture], Assert
using UnityEngine;     // For Debug.Log

internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        Debug.Log("Test");
    }
}
```

### 6. SOID Type Conversions

```csharp
// ❌ WRONG - Converting SOID to string
player.reservedCards[tradeId.Suffix.ToString()] = cards;
// Error: Cannot implicitly convert 'string' to 'SOID<TradeOfferSO>'

// ✅ CORRECT - Use SOID directly
player.reservedCards[tradeId] = cards;
```

### 7. GetSentMessages with Has.Count Assertion

```csharp
// ❌ WRONG - GetSentMessages doesn't support Has.Count
var messages = outcome.GetSentMessages<PlayerSO.Notify>();
Assert.That(messages, Has.Count.EqualTo(2));
// Error: System.ArgumentException : Property Count was not found

// ✅ CORRECT - Use LINQ .Count() method with Is.EqualTo
using System.Linq;

var messages = outcome.GetSentMessages<PlayerSO.Notify>();
Assert.That(messages.Count(), Is.EqualTo(2));

// ✅ CORRECT - outcome itself supports Has.Count
Assert.That(outcome, Has.Count.EqualTo(3));
```

**Why This Happens:**
- `GetSentMessages<T>()` returns a custom collection type that doesn't expose a `Count` property for NUnit's `Has.Count` constraint
- The collection implements `IEnumerable<T>`, so you can use LINQ's `.Count()` extension method
- The `outcome` object itself (SentMessages) does support `Has.Count`

**Pattern:**
```csharp
var outcome = await probe.TrustedSend(sourceId, new MySO.Message());

// ✅ Check total message count
Assert.That(outcome, Has.Count.EqualTo(3));

// ✅ Check specific message type count
var transfers = outcome.GetSentMessages<PlayerSO.TransferCard>();
Assert.That(transfers.Count(), Is.EqualTo(2));  // Use .Count() from LINQ

// ✅ Check if any messages of type exist
var notifications = outcome.GetSentMessages<PlayerSO.Notify>();
Assert.That(notifications.Any(), Is.True);  // LINQ methods work

// ✅ Alternative: Check if empty
Assert.That(notifications.Count(), Is.EqualTo(0));
```

### 8. ServerObjectFieldAlteredException - Direct Field Modification

```csharp
// ❌ WRONG - Directly modifying SO fields in tests
var probe = SOUnitTester<PlayerSO>.Create();
probe.so.receivedTradeOffers.Add(offerId);  // ERROR!
probe.so.spinEnergy = 5;  // ERROR!
// Error: ServerObjectFieldAlteredException: A ServerObject field value was changed
// in a test, outside of a message Handler function. This is not allowed.

// ✅ CORRECT - Modify fields through message handlers
var probe = SOUnitTester<PlayerSO>.Create();

// Add trade offer via message handler
await probe.TrustedSend(probe.so.Id, new PlayerSO.TradeOfferReceived
{
    OfferId = offerId
});

// Drain energy by sending Spin messages
for (int i = 0; i < 5; i++)
{
    var spinOutcome = await probe.ClientSend(new PlayerSO.Spin());
    await probe.TrustedSend(probe.so.Id, spinOutcome.GetSentMessage<PlayerSO.SpinResult>().Message);
}
Assert.That(probe.so.spinEnergy, Is.EqualTo(5));
```

**Why This Happens:**
- GPF enforces that **all ServerObject state changes must happen through message handlers**
- This ensures determinism and proper state management
- Direct field modification bypasses the message-driven architecture
- SOUnitTester tracks field changes and throws exceptions for direct modifications

**Pattern - Find the Right Message:**
1. **Read the ServerObject** to find which message handlers modify the field
2. **Send that message** to trigger the handler instead of direct modification
3. **Verify the result** after the handler executes

**Example - Setting Up Test State:**

```csharp
// TASK: Test trade acceptance when player has received offers

// ❌ WRONG - Direct modification
var probe = SOUnitTester<PlayerSO>.Create();
probe.so.receivedTradeOffers.Add(offerId);  // Bypasses handler
var outcome = await probe.ClientSend(new PlayerSO.AcceptTrade { OfferId = offerId });

// ✅ CORRECT - Use TradeOfferReceived message
var probe = SOUnitTester<PlayerSO>.Create();
await probe.TrustedSend(probe.so.Id, new PlayerSO.TradeOfferReceived { OfferId = offerId });
var outcome = await probe.ClientSend(new PlayerSO.AcceptTrade { OfferId = offerId });
```

**Example - Testing with Specific State Values:**

```csharp
// TASK: Test energy recharge when player has 5 energy

// ❌ WRONG - Direct assignment
var probe = SOUnitTester<PlayerSO>.Create();
probe.so.spinEnergy = 5;  // Bypasses energy drain logic
var outcome = await probe.TrustedSend(probe.so.Id, new PlayerSO.RechargeEnergy());

// ✅ CORRECT - Drain energy properly
var probe = SOUnitTester<PlayerSO>.Create();
// Drain 5 energy by spinning 5 times
for (int i = 0; i < 5; i++)
{
    var spinOutcome = await probe.ClientSend(new PlayerSO.Spin());
    await probe.TrustedSend(probe.so.Id, spinOutcome.GetSentMessage<PlayerSO.SpinResult>().Message);
}
Assert.That(probe.so.spinEnergy, Is.EqualTo(5), "Setup: Should have 5 energy");

// Now test recharge
var outcome = await probe.TrustedSend(probe.so.Id, new PlayerSO.RechargeEnergy());
Assert.That(probe.so.spinEnergy, Is.EqualTo(6), "Should recharge to 6");
```

**Common Fields That Trigger This Error:**
- Collection fields: `list.Add()`, `dict[key] = value`, `list.Remove()`
- Numeric fields: `energy = 5`, `score += 100`
- Reference fields: `currentMatch = matchId`, `target = playerId`

**Solution Steps:**
1. Identify the field being modified
2. Search the ServerObject for handlers that modify that field
3. Create and send the appropriate message to trigger that handler
4. Assert the result after the handler executes

### 9. Expected Error Logs - LogAssert.Expect

```csharp
// ❌ WRONG - Test triggers error but doesn't expect it
var outcome = await probe.TrustedSend(probe.so.Id, new PlayerSO.ExecuteTradeCommit
{
    CardsToRemove = new List<string> { "fake_card_not_in_pile" }
});
// Error: Unhandled log message: '[Error] PHASE 2 ERROR: Card fake_card_not_in_pile
// disappeared from trade pile!'. Use UnityEngine.TestTools.LogAssert.Expect

// ✅ CORRECT - Expect the error before triggering it
UnityEngine.TestTools.LogAssert.Expect(UnityEngine.LogType.Error,
    "PHASE 2 ERROR: Card fake_card_not_in_pile disappeared from trade pile!");

var outcome = await probe.TrustedSend(probe.so.Id, new PlayerSO.ExecuteTradeCommit
{
    CardsToRemove = new List<string> { "fake_card_not_in_pile" }
});

// Now verify the handler dealt with the error correctly
Assert.That(result.Success, Is.False, "Commit should fail when card missing");
```

**When to Use:**
- Testing error handling paths
- Testing validation that logs errors
- Testing rollback scenarios that log failures

**LogAssert API:**
```csharp
using UnityEngine.TestTools;

// Expect exact error message
LogAssert.Expect(LogType.Error, "Exact error message");

// Expect error containing substring
LogAssert.Expect(LogType.Error, new System.Text.RegularExpressions.Regex("Card .* disappeared"));

// Expect warning
LogAssert.Expect(LogType.Warning, "Player doesn't have enough energy");

// Multiple expected logs
LogAssert.Expect(LogType.Error, "First error");
LogAssert.Expect(LogType.Error, "Second error");
// Both must occur in order
```

**Pattern:**
1. Call `LogAssert.Expect()` with the exact log message BEFORE the action
2. Perform the action that triggers the log
3. Assert the handler responded correctly to the error condition

### 10. IGPFLogger API - Logger.Info() Does Not Exist

```csharp
// ❌ WRONG - Logger.Info() doesn't exist
private void Handler(MyMessage message)
{
    this.Logger.Info("Processing message");  // ERROR!
    this.Logger.Info($"Value: {message.Value}");  // ERROR!
}
// Error: CS1061: 'IGPFLogger' does not contain a definition for 'Info'

// ✅ CORRECT - Use Logger.Log() instead
private void Handler(MyMessage message)
{
    this.Logger.Log("Processing message");
    this.Logger.Log($"Value: {message.Value}");
}
```

**IGPFLogger Available Methods:**
```csharp
public interface IGPFLogger
{
    void Log(string message);        // ✅ General logging
    void Error(string message);      // ✅ Error logging
    void Warning(string message);    // ✅ Warning logging
    void Exception(Exception exception);  // ✅ Exception logging
}
```

**Common Mistakes:**
- ❌ `Logger.Info()` - Does NOT exist
- ❌ `Logger.Debug()` - Does NOT exist
- ❌ `Logger.LogInfo()` - Does NOT exist
- ✅ `Logger.Log()` - Use this for general logging
- ✅ `Logger.Warning()` - Use this for warnings
- ✅ `Logger.Error()` - Use this for errors

**Pattern - Logging in ServerObject Handlers:**
```csharp
public class MyServerObject : ServerObject
{
    private void Handler(ProcessData message)
    {
        // General logging
        this.Logger.Log("Handler called");
        this.Logger.Log($"Processing {message.ItemCount} items");

        // Warning logging
        if (message.ItemCount > 100)
        {
            this.Logger.Warning($"Large batch: {message.ItemCount} items");
        }

        // Error logging
        if (message.Items == null)
        {
            this.Logger.Error("Items list is null");
            return;
        }

        // Exception logging
        try
        {
            ProcessItems(message.Items);
        }
        catch (Exception ex)
        {
            this.Logger.Exception(ex);
        }
    }
}
```

**Note:** In unit tests (`ServerObjectUnitTest`), use Unity's `Debug.Log()` instead. In integration tests (`ServerObjectTest`), use `this.LogInfo()`. See [Section 1: Wrong Logging Method](#1-wrong-logging-method) for details.

### 11. Server-to-Server Message Routing in Unit Tests

**CRITICAL:** When testing server-to-server message flows in unit tests, you must send messages from `probe.so.Id` (the ServerObject's own ID), not from external SO IDs.

```csharp
// SCENARIO: Testing a 2-phase commit protocol where:
// 1. TradeOfferSO sends ValidateHasCards to SpinPlayerSO
// 2. SpinPlayerSO responds with Phase1ValidationResult back to TradeOfferSO

// ❌ WRONG - Sending from player SOID
var probe = SOUnitTester<TradeOfferSO>.Create();
var initiatorId = SOID.CreateUnique<SpinPlayerSO>();

// This sends ValidateHasCards (step 1 works)
await probe.TrustedSend(probe.so.Id, new TradeOfferSO.StartPhase1Validation());

// ⚠️ PROBLEM: Trying to simulate step 2 by sending from player SOID
await probe.TrustedSend(
    initiatorId,  // ❌ From player SOID
    new TradeOfferSO.Phase1ValidationResult { Role = "initiator", HasCards = true }
);
// Handler is NOT invoked! Message is received but not processed.

// ✅ CORRECT - Send from probe.so.Id
var probe = SOUnitTester<TradeOfferSO>.Create();

// Step 1: Send ValidateHasCards
await probe.TrustedSend(probe.so.Id, new TradeOfferSO.StartPhase1Validation());

// Step 2: Simulate the response by sending from TradeOfferSO itself
await probe.TrustedSend(
    probe.so.Id,  // ✅ From TradeOfferSO's own ID
    new TradeOfferSO.Phase1ValidationResult { Role = "initiator", HasCards = true }
);
// Handler IS invoked correctly
```

**Why This Happens:**
- In unit tests with `SOUnitTester`, you're testing a **single ServerObject in isolation**
- There are no real instances of other ServerObjects (like SpinPlayerSO) running
- When you send from an external SOID, the test framework may not route the message to the handler
- By sending from `probe.so.Id`, you're simulating the SO receiving a message back from itself (which is the pattern after processing external responses)

**Real Flow vs Unit Test Flow:**

```csharp
// REAL RUNTIME FLOW:
// 1. TradeOfferSO → ValidateHasCards → SpinPlayerSO
// 2. SpinPlayerSO processes it
// 3. SpinPlayerSO → Phase1ValidationResult → TradeOfferSO ✓
// 4. TradeOfferSO handler receives and processes it

// UNIT TEST FLOW (no real SpinPlayerSO):
// 1. TradeOfferSO sends ValidateHasCards (we verify it was sent)
// 2. [NO SpinPlayerSO TO PROCESS IT]
// 3. We manually send Phase1ValidationResult FROM probe.so.Id ✓
// 4. TradeOfferSO handler receives and processes it
```

**Pattern - Testing Multi-SO Message Chains:**

```csharp
[TestFixture]
internal sealed class TradeOfferSOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<TradeOfferSO>.Create();
        var initiatorId = SOID.CreateUnique<SpinPlayerSO>();
        var targetId = SOID.CreateUnique<SpinPlayerSO>();

        // Initialize trade
        await probe.TrustedSend(probe.so.Id, new TradeOfferSO.InitTradeOffer
        {
            InitiatorId = initiatorId,
            TargetId = targetId,
            OfferedCardIds = new List<string> { "card1" },
            RequestedCardIds = new List<string> { "card2" }
        });

        // Accept trade - this triggers Phase 1 validation
        var acceptOutcome = await probe.TrustedSend(targetId, new TradeOfferSO.Accept());

        // Process the StartPhase1Validation message that Accept sent
        acceptOutcome.AssertMessageWasSent<TradeOfferSO.StartPhase1Validation>(probe.so.Id);
        var phase1Outcome = await probe.TrustedSend(
            probe.so.Id,
            acceptOutcome.GetSentMessage<TradeOfferSO.StartPhase1Validation>().Message
        );

        // Verify ValidateHasCards was sent to both players
        phase1Outcome.AssertMessageWasSent<SpinPlayerSO.ValidateHasCards>(initiatorId);
        phase1Outcome.AssertMessageWasSent<SpinPlayerSO.ValidateHasCards>(targetId);

        // ✅ CORRECT: Simulate both players responding (send from probe.so.Id)
        await probe.TrustedSend(
            probe.so.Id,  // Not from initiatorId!
            new TradeOfferSO.Phase1ValidationResult
            {
                Role = "initiator",
                HasCards = true
            }
        );

        var outcome = await probe.TrustedSend(
            probe.so.Id,  // Not from targetId!
            new TradeOfferSO.Phase1ValidationResult
            {
                Role = "target",
                HasCards = true
            }
        );

        // Now verify Phase 2 started
        outcome.AssertMessageWasSent<TradeOfferSO.StartPhase2Commit>(probe.so.Id);
    }
}
```

**When This Issue Occurs:**
- Testing protocols that involve message chains between multiple SOs
- 2-phase commit, 3-phase commit, or any multi-step coordination
- Request-response patterns between different ServerObject types
- Any scenario where SO A sends to SO B, and SO B responds back to SO A

**Solution:**
Always send server-to-server response messages from `probe.so.Id` in unit tests, not from the external SO IDs.

### 12. SOID Type Polymorphism and Syncer.Sync()

When working with base `SOID` (untyped) in messages that support multiple ServerObject types:

```csharp
// ServerObject has polymorphic message that accepts both types
public class AcceptTrade : ServerObjectMessage
{
    public SOID OfferId { get; set; }  // Untyped SOID to support both TradeOfferSO and TradeOfferSO_Atomic
}

// In integration test - accessing the untyped SOID from a list
var offerId = player.receivedTradeOffers[0];  // Type: SOID (untyped)

// ❌ WRONG - Syncer.Sync() can't infer type from untyped SOID
var tradeOffer = await syncer.Sync(offerId);
// Error: CS0411: The type arguments for method 'Syncer.Sync<T>(SOID<T>)' cannot be inferred from the usage

// ✅ CORRECT - Explicitly specify type parameter and cast
var tradeOffer = await syncer.Sync<TradeOfferSO>((SOID<TradeOfferSO>)offerId);

// ✅ CORRECT - Alternative: Cast when accessing from list
var offerId = (SOID<TradeOfferSO>)player.receivedTradeOffers[0];
var tradeOffer = await syncer.Sync(offerId);
```

**Why This Happens:**
- `Syncer.Sync<T>(SOID<T> soID)` requires a typed `SOID<T>` to infer the generic type parameter
- When a message property uses base `SOID` (to support polymorphism), you must explicitly cast it
- This is common when one message type needs to support multiple ServerObject types (e.g., both 2-phase and 3-phase atomic trades)

**Pattern for Polymorphic ServerObject Messages:**

```csharp
// In ServerObject definition - use untyped SOID for polymorphism
public List<SOID> receivedTradeOffers = new List<SOID>();  // Supports both TradeOfferSO and TradeOfferSO_Atomic

public class TradeOfferReceived : ServerObjectMessage
{
    public SOID OfferId { get; set; }  // Untyped to support both types
}

// In integration test - cast when syncing
var offerId = player.receivedTradeOffers[0];

// Cast to specific type you expect in this test
var basicTrade = await syncer.Sync<TradeOfferSO>((SOID<TradeOfferSO>)offerId);
// OR
var atomicTrade = await syncer.Sync<TradeOfferSO_Atomic>((SOID<TradeOfferSO_Atomic>)offerId);
```

---

## Quick Reference

| Task | Unit Test (ServerObjectUnitTest) | Integration Test (ServerObjectTest) |
|------|----------------------------------|-------------------------------------|
| **Namespace** | `using GPFEditor;` | `using GPFEditor;` |
| **Logging** | `Debug.Log()` (UnityEngine) | `this.LogInfo()`, `this.LogDebug()` |
| **Create SO** | `SOUnitTester<T>.Create()` | `await syncer.Sync(soid)` |
| **Send Message** | `probe.ClientSend(msg)` | `syncer.Send(soid, msg)` |
| **Wait for State** | N/A (direct assertions) | `await syncer.WaitFor(so, field, FieldIs.Equal(value))` |
| **Assert State** | `Assert.That(probe.so.field, ...)` | `Assert.That(so.field, ...)` |

---

**See Also:**
- [Testing Guide](../guides/TESTING_GUIDE.md) - Workflows and best practices
- [API Reference](API_REFERENCE.md) - Complete framework API
- [Cheat Sheet](../CHEATSHEET.md) - Quick syntax reference
