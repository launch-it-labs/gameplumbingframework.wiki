# GPF Testing Guide

> Learn how to test ServerObjects with MockCloud and when to use real servers.

**For Complete API Reference:** See **[Testing API Reference](../reference/TESTING_API_REFERENCE.md)** for detailed API documentation including ServerObjectTest, SOUnitTester, FieldIs, and all testing methods.

---

## Testing Philosophy

GPF testing follows a three-tier approach:

1. **Unit Tests** - Test individual ServerObjects in isolation
2. **Integration Tests** - Test systems of interacting ServerObjects
3. **Real Server Tests** - Test under production-like conditions

**Golden Rule**: Write tests → Run on MockCloud → When green, test on real server.

---

## Critical Testing Principle: State-Based Waits, Not Time-Based Delays

**NEVER use `Task.Delay()` or `await Task.Delay()` in integration tests to wait for message processing.**

❌ **WRONG - Time-Based Delay**:
```csharp
// Send a message
player1Syncer.Send(player1Id, new SpinPlayerSO.Spin());

// ❌ WRONG - Arbitrary time delay
await Task.Delay(600);

// Try to access result
var card = player1.collection.Keys.First();  // May fail if not processed yet
```

✅ **CORRECT - State-Based Wait**:
```csharp
// Send a message
player1Syncer.Send(player1Id, new SpinPlayerSO.Spin());

// ✅ CORRECT - Wait for specific state change
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.totalSpins), FieldIs.Equal(1));

// If handler sends delayed messages (e.g., 0.5s delay), wait for the result state to change
// NOTE: For dictionaries/collections initialized as empty, use FieldIs.WithCount() instead of Initialized()
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.collection), FieldIs.WithCount(1));

// Now safe to access
var card = player1.collection.Keys.First();  // ✅ Guaranteed to have content
```

**Why This Matters**:

1. **`WaitFor` automatically advances simulated time** until the condition is met or timeout occurs
2. **Delayed messages are handled correctly** - `WaitFor` will wait for the handler to process, even if it has a delay (e.g., 0.5s)
3. **Tests are deterministic** - they wait for actual state changes, not arbitrary time periods
4. **Tests are faster** - no unnecessary waiting when handlers complete quickly
5. **Tests are more reliable** - won't fail on slower machines or under load

**Common Pattern for Handlers with Delayed Messages**:

```csharp
// Example: SpinPlayerSO.Spin sends SpinResult with 0.5s delay
// The Spin handler increments totalSpins immediately
// The SpinResult handler (0.5s later) adds card to collection

// Send first spin
player1Syncer.Send(player1Id, new SpinPlayerSO.Spin());

// Wait for immediate state change (totalSpins)
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.totalSpins), FieldIs.Equal(1));

// Wait for delayed state change (collection gets card after 0.5s)
// WaitFor will advance time until SpinResult processes
// NOTE: For dictionaries initialized as empty, use WithCount() not Initialized()
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.collection), FieldIs.WithCount(1));

// Now collection is guaranteed to have at least one card
var card = player1.collection.Keys.First();  // ✅ Safe
```

**Rule of Thumb**: If you find yourself writing `await Task.Delay()`, you should instead be using `await syncer.WaitFor()` with a state condition that indicates the operation completed.

---

## Testing Tiers

### Tier 1: Unit Tests (MockCloud)

**Tool**: `SOUnitTester<T>`

**Purpose**: Test a single ServerObject's response to messages

**Speed**: Very fast (in-process, no network)

**Use For**:
- Handler logic validation
- State transitions
- Message routing
- Hook behavior
- Edge cases

**Example**:
```csharp
using GPFEditor;  // ← Required: ServerObjectTest and ServerObjectUnitTest are in GPFEditor namespace
using NUnit.Framework;

[TestFixture]
[Category("Coin")]
internal sealed class CoinPlayerSOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        // Create test probe for CoinPlayerSO
        var probe = SOUnitTester<CoinPlayerSO>.Create();
        
        // Test setting username
        var setUsernameOut = await probe.ClientSend(
            new CoinPlayerSO.SetUsername { Username = "alice" }
        );
        
        // Verify state changed
        Assert.That(probe.so.username, Is.EqualTo("alice"));
        
        // Verify message was sent
        Assert.That(setUsernameOut, Has.Count.EqualTo(1));
        var sendScore = setUsernameOut.GetSentMessage<CoinLeaderboardSO.SendScore>();
        Assert.NotNull(sendScore);
        
        // Test coin flip (with randomness)
        var flipOut = await probe.ClientSend(new CoinPlayerSO.Flip());
        Assert.AreEqual(1, flipOut.Count);
        
        // Get the delayed flip result message
        var flipResult = flipOut.GetSentMessage<CoinPlayerSO.FlipResult>();
        Assert.AreEqual(1, flipResult.Delay);  // 1 second delay
        
        // Send the delayed message as trusted (simulates server)
        var flipResultOut = await probe.TrustedSend(
            probe.so.Id, 
            flipResult.Message, 
            flipResult.Delay
        );
        
        // Verify state based on result
        if (probe.so.state == CoinPlayerSO.CoinState.HEADS)
        {
            Assert.AreEqual(1, probe.so.currentStreak);
        }
    }
}
```

---

### Tier 2: Integration Tests (MockCloud)

**Purpose**: Test multiple ServerObjects interacting with each other

**Use For**:
- Multi-SO workflows (matchmaking flow, game lifecycle)
- Message chains
- Common user journeys
- System-level scenarios

**Example**:
```csharp
[TestFixture]
[Category("Match")]
internal sealed class MatchmakerTest : ServerObjectTest
{
    public override async Task Run()
    {
        // Create player SOs
        var player1Soid = MatchPlayerSO.GetSOID("player1");
        var player2Soid = MatchPlayerSO.GetSOID("player2");
        
        // Both players request match
        await this.Send(player1Soid, new MatchPlayerSO.FindMatch());
        await this.Send(player2Soid, new MatchPlayerSO.FindMatch());
        
        // Wait for processing
        await this.WaitForCondition(() => 
        {
            var p1 = this.GetSO<MatchPlayerSO>(player1Soid);
            var p2 = this.GetSO<MatchPlayerSO>(player2Soid);
            return p1.matchId.IsValid && p2.matchId.IsValid;
        }, timeout: 5.0f);
        
        // Verify they're in the same match
        var p1State = this.GetSO<MatchPlayerSO>(player1Soid);
        var p2State = this.GetSO<MatchPlayerSO>(player2Soid);
        Assert.AreEqual(p1State.matchId, p2State.matchId);
        
        // Verify match lobby was created
        var lobby = this.GetSO<MatchLobbySO>(p1State.matchId);
        Assert.NotNull(lobby);
        Assert.Contains(player1Soid, lobby.players);
        Assert.Contains(player2Soid, lobby.players);
    }
}
```

---

### Tier 3: Real Server Tests

**Purpose**: Test under production conditions with real networking

**Use For**:
- Remote multiplayer scenarios
- Network latency effects
- Server load testing
- Cross-region testing
- Final validation before production

**When Required**:
- Testing actual player-to-player interactions
- Validating performance under load
- Testing with multiple remote clients
- After all MockCloud tests pass

---

## MockCloud vs Real Server

### MockCloud (Local Testing)

**Advantages**:
✅ Very fast (in-process)
✅ Deterministic (no network variance)
✅ Easy debugging (breakpoints work)
✅ No deployment needed
✅ Great for TDD workflow

**Limitations**:
❌ Single process (no true distributed testing)
❌ Can't test remote multiplayer interactions
❌ Doesn't test network conditions (latency, packet loss)
❌ Different timing than production

**Use MockCloud When**:
- Writing new ServerObjects
- Refactoring existing logic
- Testing business logic
- Running CI/CD tests
- Iterating rapidly

### Real Server

**Advantages**:
✅ Production-like environment
✅ Real networking (WebSocket/QUIC)
✅ True multiplayer testing
✅ Performance validation
✅ Tests deployment process

**Limitations**:
❌ Slower (network latency)
❌ Requires deployment
❌ Harder to debug
❌ Costs (AWS resources)

**Use Real Server When**:
- MockCloud tests are all green
- Testing actual multiplayer
- Validating performance
- Preparing for production
- Testing with remote clients

---

## Real Server Testing: Timing and State Management

When tests pass in MockCloud but fail on real servers, the issues are almost always related to **timing, asynchronous message processing, and persistent state**. Here are the key differences and solutions:

### Key Differences: MockCloud vs Real Server

| Aspect | MockCloud | Real Server |
|--------|-----------|-------------|
| **Message Processing** | Instant, synchronous | Async with network latency |
| **State Updates** | Immediate | Requires re-sync to observe |
| **Singleton State** | Isolated per test | Persistent across tests |
| **Timing** | Deterministic | Variable network delays |

### Common Real Server Test Failures

#### 1. Collections Not Updated After Operations

**Problem:** Test checks collection immediately after trade/transfer completes, but cards haven't been synced back yet.

**Symptoms:**
```
Player 2 should have received P1's card
Expected: True
But was: False
```

**Solution:** Wait for completion signals + re-sync before asserting:

```csharp
// ❌ WRONG - Checking immediately after state change
await player1Syncer.WaitFor(tradeOffer, nameof(TradeOfferSO.state),
    FieldIs.Equal(TradeOfferSO.TradeState.COMPLETED));

// Immediately check collections - FAILS on real server
Assert.IsTrue(player2.collection.ContainsKey(p1Card));
```

```csharp
// ✅ CORRECT - Wait for completion signals + re-sync
await player1Syncer.WaitFor(tradeOffer, nameof(TradeOfferSO.state),
    FieldIs.Equal(TradeOfferSO.TradeState.COMPLETED));

// Wait for completion notifications (sent AFTER card transfers)
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.tradesCompleted), FieldIs.Equal(1));
await player2Syncer.WaitFor(player2, nameof(SpinPlayerSO.tradesCompleted), FieldIs.Equal(1));

// Re-sync to get fresh state after trade execution
player1 = await player1Syncer.Sync(player1Id);
player2 = await player2Syncer.Sync(player2Id);

// Now safe to assert
Assert.IsTrue(player2.collection.ContainsKey(p1Card));
```

**Why This Works:**
- `tradesCompleted` increments AFTER all trade processing is complete
- Re-syncing fetches the latest server state
- This pattern ensures all async operations have finished

#### 2. Singleton State Accumulation

**Problem:** Singleton ServerObjects (DebtLedger, TradePile) accumulate state across test runs on real servers.

**Symptoms:**
```
No pending debts in ledger
Expected: 0
But was: 1
```

**Solution:** Track deltas, not absolute counts:

```csharp
// ❌ WRONG - Checking absolute count
var debtLedger = await syncer.Sync(DebtLedgerSO.MainSoid);
Assert.AreEqual(0, debtLedger.allDebts.Count, "No debts in ledger");
// FAILS: Ledger has debts from previous test runs
```

```csharp
// ✅ CORRECT - Track initial count and check delta
var debtLedger = await syncer.Sync(DebtLedgerSO.MainSoid);

// Track initial state at test start
var initialPendingDebts = debtLedger.allDebts.Count(d => d.status == DebtStatus.PENDING);

// ... run test ...

// Re-sync and check that NO NEW debts were created
debtLedger = await syncer.Sync(DebtLedgerSO.MainSoid);
var currentPendingDebts = debtLedger.allDebts.Count(d => d.status == DebtStatus.PENDING);
Assert.AreEqual(initialPendingDebts, currentPendingDebts, "No new pending debts created");
```

**Why This Works:**
- Singletons persist across tests in real server mode
- Tracking deltas isolates the current test's behavior
- Filter by status (PENDING vs RESOLVED) to avoid counting historical records

#### 3. Transient State Observation

**Problem:** Trying to observe transient states (like `reservedCards` during a trade) that complete too quickly on real servers.

**Symptoms:**
```
Timeout waiting for reservedCards has count 1
But was: 0 (trade already completed)
```

**Solution:** Don't try to observe transient state; verify final outcomes instead:

```csharp
// ❌ WRONG - Trying to observe transient reservation state
player2Syncer.Send(player2Id, new SpinPlayerSO.AcceptTrade { OfferId: offer1 });

await player2Syncer.WaitFor(trade1, nameof(TradeOfferSO.state),
    FieldIs.Equal(TradeOfferSO.TradeState.RESERVING));

// Try to verify card is reserved - TIMES OUT (trade completes too fast)
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.reservedCards), FieldIs.WithCount(1));
```

```csharp
// ✅ CORRECT - Wait for trade to reach a stable state, verify outcomes
player2Syncer.Send(player2Id, new SpinPlayerSO.AcceptTrade { OfferId: offer1 });

// Wait for trade to reach RESERVING or COMMITTING (fast servers skip quickly)
await player2Syncer.WaitFor(trade1, nameof(TradeOfferSO.state),
    FieldIs.EqualToItemIn(TradeOfferSO.TradeState.RESERVING, TradeOfferSO.TradeState.COMMITTING));

// Accept second concurrent trade
player3Syncer.Send(player3Id, new SpinPlayerSO.AcceptTrade { OfferId: offer2 });

// Verify behavior through final outcomes (second trade fails)
await player3Syncer.WaitFor(trade2, nameof(TradeOfferSO.state),
    FieldIs.Equal(TradeOfferSO.TradeState.FAILED));

// Verify first trade completes successfully
await player2Syncer.WaitFor(trade1, nameof(TradeOfferSO.state),
    FieldIs.Equal(TradeOfferSO.TradeState.COMPLETED));
```

**Why This Works:**
- Real servers process messages very quickly
- Transient states (RESERVING) may complete before you can observe them
- Testing final outcomes is more reliable than observing intermediate state

#### 4. Missing Re-Sync Before Assertions

**Problem:** Asserting on stale object references without re-syncing after state changes.

**Symptoms:**
```
P1 should have received the owed card
Expected: True
But was: False
```

**Solution:** Re-sync before checking state that was modified by messages:

```csharp
// ❌ WRONG - Checking stale reference
await player2Syncer.WaitFor(player2, nameof(SpinPlayerSO.pendingDebts), FieldIs.WithCount(0));

// Immediately check if creditor received card - FAILS
Assert.IsTrue(player1.collection.ContainsKey(owedCard));
```

```csharp
// ✅ CORRECT - Re-sync to get fresh state
await player2Syncer.WaitFor(player2, nameof(SpinPlayerSO.pendingDebts), FieldIs.WithCount(0));

// Re-sync to get fresh state after card transfer
player1 = await player1Syncer.Sync(player1Id);
player2 = await player2Syncer.Sync(player2Id);

// Now safe to assert
Assert.IsTrue(player1.collection.ContainsKey(owedCard));
```

**Why This Works:**
- After sending messages, synced objects become stale
- Handlers update server state, but test references are old
- Re-syncing retrieves the updated state

### Best Practices for Real Server Testing

**1. Use Completion Signals**
Add counter fields that increment when operations complete:
```csharp
public int tradesCompleted = 0;  // Increments after trade fully processes

// Wait for this instead of checking collections directly
await syncer.WaitFor(player, nameof(SpinPlayerSO.tradesCompleted), FieldIs.Equal(1));
```

**2. Re-Sync Before Assertions**
Always re-sync objects after message-driven state changes:
```csharp
// Pattern: Message → Wait for signal → Re-sync → Assert
syncer.Send(playerId, new UpdateState());
await syncer.WaitFor(player, nameof(Player.updateCount), FieldIs.Equal(1));
player = await syncer.Sync(playerId);  // ← Critical step
Assert.That(player.state, Is.EqualTo(expectedState));
```

**3. Track Deltas for Singletons**
For singleton objects, track initial state and verify deltas:
```csharp
// At test start
var initialCount = singleton.items.Count;

// ... test operations ...

// At test end - re-sync and check delta
singleton = await syncer.Sync(singletonId);
Assert.AreEqual(initialCount + 2, singleton.items.Count, "Added 2 new items");
```

**4. Filter by Status/State**
When checking singletons, filter by relevant status:
```csharp
// ✅ CORRECT - Filter for PENDING debts only
var pendingDebts = ledger.allDebts.Count(d => d.status == DebtStatus.PENDING);
```

**5. Don't Observe Transient State**
Test outcomes, not intermediate states:
```csharp
// ❌ Avoid: Waiting for intermediate state
// await syncer.WaitFor(obj, nameof(obj.isProcessing), FieldIs.Equal(true));

// ✅ Prefer: Waiting for final outcome
await syncer.WaitFor(obj, nameof(obj.state), FieldIs.Equal(State.COMPLETED));
```

### Debugging Real Server Test Failures

**Step 1:** Run test in MockCloud → passes? Problem is real-server specific

**Step 2:** Add logging to understand timing:
```csharp
this.LogInfo($"Before wait: player.collection.Count = {player.collection.Count}");
await syncer.WaitFor(player, nameof(Player.updateCount), FieldIs.Equal(1));
this.LogInfo($"After wait: player.collection.Count = {player.collection.Count}");
player = await syncer.Sync(playerId);
this.LogInfo($"After sync: player.collection.Count = {player.collection.Count}");
```

**Step 3:** Check if missing:
- Wait for completion signal (counter field)
- Re-sync before assertion
- Delta tracking for singletons
- Status filtering for historical records

**Step 4:** Verify test isolation - previous test affecting current test?

### Real Server Testing Checklist

Before marking tests as passing on real servers:

- [ ] All completion signals waited for (counter fields, state changes)
- [ ] Re-sync before all state assertions
- [ ] Singleton state tracked as deltas, not absolutes
- [ ] Filtered by status when checking accumulated records
- [ ] No attempts to observe transient states
- [ ] Tests pass consistently (run 5+ times)
- [ ] Tests isolated from each other (can run in any order)

---

## Test Structure Best Practices

### Unit Test Structure

```csharp
[TestFixture]
[Category("Feature")]
internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        // 1. ARRANGE - Create test probe
        var probe = SOUnitTester<MySO>.Create();
        
        // 2. ACT - Send message(s)
        var outcome = await probe.ClientSend(new MySO.DoSomething { Value = 42 });
        
        // 3. ASSERT - Verify state
        Assert.That(probe.so.value, Is.EqualTo(42));
        
        // 4. ASSERT - Verify sent messages
        Assert.That(outcome, Has.Count.EqualTo(1));
        outcome.AssertMessageWasSent<OtherSO.Notification>();
    }
}
```

### Integration Test Structure

```csharp
[TestFixture]
[Category("System")]
internal sealed class MySystemTest : ServerObjectTest
{
    public override async Task Run()
    {
        // 1. ARRANGE - Create multiple SOs
        var player1 = PlayerSO.GetSOID("player1");
        var player2 = PlayerSO.GetSOID("player2");
        var service = ServiceSO.MainSoid;
        
        // 2. ACT - Simulate workflow
        await this.Send(player1, new PlayerSO.JoinGame());
        await this.Send(player2, new PlayerSO.JoinGame());
        
        // 3. WAIT for async completion
        await this.WaitForCondition(() => 
        {
            var p1 = this.GetSO<PlayerSO>(player1);
            return p1.inGame;
        }, timeout: 5.0f);
        
        // 4. ASSERT - Verify final state
        var p1State = this.GetSO<PlayerSO>(player1);
        var p2State = this.GetSO<PlayerSO>(player2);
        Assert.That(p1State.gameId, Is.EqualTo(p2State.gameId));
    }
}
```

---

## SOUnitTester API

### Creating a Probe

```csharp
// Basic creation
var probe = SOUnitTester<MySO>.Create();

// With specific SOID
var probe = SOUnitTester<MySO>.Create(new SOID<MySO>("specific_id"));

// Access the SO
MySO so = probe.so;
SOID<MySO> soid = probe.so.Id;
```

### Sending Messages

#### `ClientSend` - Simulate client message
```csharp
// Message from client (must have [FromClient] handler)
var outcome = await probe.ClientSend(new MySO.DoAction { Value = 10 });

// outcome contains messages sent by handler
Assert.That(outcome, Has.Count.EqualTo(2));
```

#### `TrustedSend` - Simulate server message
```csharp
// Message from server (no [FromClient] required)
var outcome = await probe.TrustedSend(
    targetSoid,
    new TargetSO.ServerMessage(),
    delaySeconds: 0
);
```

#### Delayed Messages
```csharp
// Handler sends delayed message
var outcome = await probe.ClientSend(new MySO.StartTimer());

// Get the delayed message
var delayed = outcome.GetSentMessage<MySO.TimerExpired>();
Assert.That(delayed.Delay, Is.GreaterThan(0));

// Execute the delayed message
var result = await probe.TrustedSend(
    probe.so.Id,
    delayed.Message,
    delayed.Delay
);
```

### Asserting Outcomes

#### Basic Assertions
```csharp
var outcome = await probe.ClientSend(message);

// Check count
Assert.That(outcome, Has.Count.EqualTo(1));

// Check message was sent
outcome.AssertMessageWasSent<OtherSO.Notification>();

// Check message to specific SOID
outcome.AssertMessageWasSent<OtherSO.Notify>(otherSoid);

// Get sent message
var msg = outcome.GetSentMessage<OtherSO.Notify>();
Assert.That(msg.Message.Text, Is.EqualTo("Hello"));
```

#### Coverage Testing
```csharp
// Test both branches
var heads_covered = false;
var tails_covered = false;

do
{
    var outcome = await probe.ClientSend(new CoinSO.Flip());
    var result = outcome.GetSentMessage<CoinSO.FlipResult>();
    
    if (result.Message.IsHeads)
        heads_covered = true;
    else
        tails_covered = true;
        
} while (!heads_covered || !tails_covered);
```

---

## Integration Test API

### Creating Test Environment

```csharp
internal sealed class MyTest : ServerObjectTest
{
    public override async Task Run()
    {
        // Test runs with MockCloud automatically
    }
}
```

### Sending Messages

```csharp
// Send to SO
await this.Send(soid, new MySO.Message());

// With delay
await this.Send(soid, new MySO.Message(), delaySeconds: 1.0f);
```

### Reading SO State

```csharp
// Get SO instance
var so = this.GetSO<MySO>(soid);

// Check fields
Assert.That(so.value, Is.EqualTo(42));
Assert.That(so.items, Has.Count.EqualTo(5));
```

### Logging in Tests

**Integration Tests (ServerObjectTest):**
```csharp
// ServerObjectTest provides logging methods
this.LogDebug("Debug message");  // Verbose logging
this.LogInfo("Info message");    // Standard logging

public override async Task Run()
{
    this.LogInfo("Starting matchmaking test");
    await this.Send(player1, new PlayerSO.JoinQueue());
    this.LogInfo("Match found successfully");
}
```

**Unit Tests (ServerObjectUnitTest):**
```csharp
using UnityEngine;  // Required for Debug.Log

internal sealed class MySOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        Debug.Log("Testing MyServerObject");  // Use Unity Debug.Log
        var probe = SOUnitTester<MySO>.Create();
        // ...
    }
}
```

**Important:**
- ✅ `ServerObjectTest` (integration tests) → Use `this.LogDebug()` and `this.LogInfo()`
- ✅ `ServerObjectUnitTest` (unit tests) → Use `Debug.Log()`, `Debug.LogWarning()`, `Debug.LogError()`
- ❌ Neither has `this.Log()` - this method does not exist

### Waiting for Conditions

```csharp
// Wait for state change
await this.WaitForCondition(() => 
{
    var so = this.GetSO<MySO>(soid);
    return so.ready == true;
}, timeout: 5.0f);

// Wait for multiple SOs
await this.WaitForCondition(() => 
{
    var p1 = this.GetSO<PlayerSO>(player1Soid);
    var p2 = this.GetSO<PlayerSO>(player2Soid);
    return p1.matched && p2.matched;
}, timeout: 10.0f);
```

---

## Common Testing Patterns

### Pattern: Test Message Validation

```csharp
[Test]
public async Task TestInvalidInput()
{
    var probe = SOUnitTester<PlayerSO>.Create();
    
    // Send invalid move (magnitude > 1)
    var outcome = await probe.ClientSend(
        new PlayerSO.Move { Direction = new Vector3(10, 0, 0) }
    );
    
    // State should NOT change (validation rejected)
    Assert.That(probe.so.position, Is.EqualTo(Vector3.zero));
    
    // No messages should be sent (invalid input)
    Assert.That(outcome, Has.Count.EqualTo(0));
}
```

### Pattern: Test MessageHooks (Two-Step Pattern)

When testing handlers that use MessageHooks, use the **two-step pattern**:

1. Send initial message to handler
2. Get delayed result message (hook has set values)
3. Send result via `TrustedSend` to complete the flow

```csharp
[Test]
public async Task TestWithHook()
{
    var probe = SOUnitTester<DiceSO>.Create();

    // Step 1: Send Roll (handler sends delayed RollResult)
    var outcome = await probe.ClientSend(new DiceSO.Roll());

    // Step 2: Get RollResult (hook already set the value)
    var rollResult = outcome.GetSentMessage<DiceSO.RollResult>();
    Assert.NotNull(rollResult);
    Assert.That(rollResult.Message.Value, Is.InRange(1, 6));

    // Step 3: Complete the flow with TrustedSend
    await probe.TrustedSend(
        probe.so.Id,
        rollResult.Message,
        rollResult.Delay
    );

    // Verify final state
    Assert.That(probe.so.lastRoll, Is.EqualTo(rollResult.Message.Value));
}
```

**See [Cheat Sheet: Deterministic Operations](../CHEATSHEET.md#deterministic-operations)** for why handlers use MessageHooks and the two-step pattern.

### Pattern: Test Message Chain

```csharp
[Test]
public async Task TestMessageChain()
{
    var probe = SOUnitTester<CoordinatorSO>.Create();
    var workerSoid = new SOID<WorkerSO>("worker1");
    
    // Start workflow
    var outcome1 = await probe.ClientSend(new CoordinatorSO.StartWork());
    
    // Verify message sent to worker
    outcome1.AssertMessageWasSent<WorkerSO.DoWork>(workerSoid);
    
    // Simulate worker response
    var outcome2 = await probe.TrustedSend(
        probe.so.Id,
        new CoordinatorSO.WorkComplete { Result = "done" }
    );
    
    // Verify final state
    Assert.That(probe.so.status, Is.EqualTo("complete"));
}
```

### Pattern: Test Delayed Messages

```csharp
[Test]
public async Task TestDelayedMessage()
{
    var probe = SOUnitTester<TimerSO>.Create();
    
    // Start timer (handler sends delayed message)
    var outcome = await probe.ClientSend(
        new TimerSO.StartTimer { Seconds = 5 }
    );
    
    // Get the delayed message
    var expired = outcome.GetSentMessage<TimerSO.TimerExpired>();
    Assert.That(expired.Delay, Is.EqualTo(5f));
    
    // Execute delayed message
    var result = await probe.TrustedSend(
        probe.so.Id,
        expired.Message,
        expired.Delay
    );
    
    // Verify state after timer expires
    Assert.That(probe.so.timerActive, Is.False);
}
```

### Pattern: Test Multi-SO Interaction

```csharp
[TestFixture]
internal sealed class MatchmakingTest : ServerObjectTest
{
    public override async Task Run()
    {
        var matchmaker = MatchmakerSO.MainSoid;
        var player1 = new SOID<MatchPlayerSO>("p1");
        var player2 = new SOID<MatchPlayerSO>("p2");
        
        // Both players join queue
        await this.Send(matchmaker, new MatchmakerSO.Match { Source = player1 });
        await this.Send(matchmaker, new MatchmakerSO.Match { Source = player2 });
        
        // Wait for match to be created
        await this.WaitForCondition(() => 
        {
            var mm = this.GetSO<MatchmakerSO>(matchmaker);
            return mm.players.Count == 0;  // Queue empty (match found)
        }, timeout: 5.0f);
        
        // Verify match lobby exists
        var p1 = this.GetSO<MatchPlayerSO>(player1);
        var lobby = this.GetSO<MatchLobbySO>(p1.lobbyId);
        Assert.NotNull(lobby);
        Assert.That(lobby.players, Has.Count.EqualTo(2));
    }
}
```

---

## Integration vs Unit Testing Strategy

### When to Use Integration Tests

**Purpose**: Test happy paths and natural failure cases with real message orchestration

**Best for:**
- End-to-end workflows (e.g., 3-phase atomic trades)
- Multi-ServerObject coordination
- Event-driven flows (e.g., debt resolution on card acquisition)
- Natural failures (e.g., validation failures, resource conflicts)

**Limitations:**
- Cannot reliably inject failures in synchronous message chains
- Race conditions when competing with real handler messages
- Timing-dependent sabotage is unreliable

**Example - Integration Test**:
```csharp
[TestFixture]
[Category("SpinTrade")]
internal sealed class AtomicTradeIntegrationTest : ServerObjectTest
{
    public override async Task Run()
    {
        var player1Syncer = this.CreateSyncer("Player1");
        var player2Syncer = this.CreateSyncer("Player2");

        var player1Id = SOID.CreateUnique<SpinPlayerSO>();
        var player2Id = SOID.CreateUnique<SpinPlayerSO>();

        // Test 3-phase commit with real message orchestration
        var tradeId = SOID.CreateUnique<TradeOfferSO_Atomic>();
        player1Syncer.Send(tradeId, new TradeOfferSO_Atomic.InitTradeOffer { ... });
        player2Syncer.Send(tradeId, new TradeOfferSO_Atomic.Accept());

        // Wait for trade to complete naturally
        await player1Syncer.WaitFor(trade, nameof(TradeOfferSO_Atomic.state),
            FieldIs.Equal(TradeState.COMPLETED));
    }
}
```

### When to Use Unit Tests

**Purpose**: Test edge cases and failure injection directly

**Best for:**
- Partial commit scenarios (inject Phase2CommitResult failures)
- Rollback/reconciliation logic
- Error handling paths
- State transitions under specific conditions

**Example - Unit Test with Failure Injection**:
```csharp
[TestFixture]
internal sealed class TradeOfferSO_AtomicUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<TradeOfferSO_Atomic>.Create();

        await CompletePhase1Successfully(probe);
        await CompletePhase2Successfully(probe);

        // ✅ Direct injection - no race conditions
        await probe.TrustedSend(probe.so.Id, new StartPhase3Commit());

        // Inject partial commit (initiator succeeds, target fails)
        await probe.TrustedSend(probe.so.Id, new Phase2CommitResult {
            Role = "initiator", Success = true
        });
        await probe.TrustedSend(probe.so.Id, new Phase2CommitResult {
            Role = "target", Success = false
        });

        // Verify rollback triggered
        Assert.That(probe.so.currentPhase, Is.EqualTo(CommitPhase.RECONCILING));
    }
}
```

### Integration Test Race Condition Example

❌ **Why This Fails in Integration Tests:**
```csharp
// Integration test attempting to inject failure
await syncer.Send(tradeId, new StartPhase3Commit());

// Try to inject failure by sending Phase2CommitResult
await syncer.Send(tradeId, new Phase2CommitResult {
    Role = "target", Success = false
});

// PROBLEM: Real handler ExecuteTradeCommit runs and sends its own
// Phase2CommitResult messages. Those arrive first and both succeed.
// Our injected failure message is ignored.
```

✅ **Why This Works in Unit Tests:**
```csharp
// Unit test with direct injection
await probe.TrustedSend(probe.so.Id, new StartPhase3Commit());

// Direct injection to the handler - no competing messages
await probe.TrustedSend(probe.so.Id, new Phase2CommitResult {
    Role = "target", Success = false
});

// SUCCESS: Only our injected messages exist, no race condition
```

### Test Coverage Strategy

**Document in your integration test file**:
```csharp
/// <summary>
/// Integration test for 3-Phase Atomic Trading Protocol
///
/// Test Coverage Strategy:
/// - Integration tests focus on happy path scenarios and natural failure cases
/// - Rollback/reconciliation scenarios (partial commits) are tested in unit tests
///   (see TradeOfferSO_AtomicUnit.cs) where message injection is reliable
/// - These integration tests verify end-to-end flows with real message orchestration
///
/// Tests: Successful 3-Phase Commit, Reservation Conflicts, Debt Resolution
/// </summary>
```

---

## Sending Messages from Tests

### The `[FromClient]` Attribute for Testing

By default, message handlers can only receive messages from other ServerObjects. To allow tests to send messages directly, handlers must be decorated with `[FromClient]`:

```csharp
[FromClient]  // Required for tests to send this message
private void Handler(MyMessage message) { ... }
```

**When to use `[FromClient]` for testing:**
- Messages that tests need to send directly (e.g., RecordDebt, CardAcquired)
- Messages with specific test data (e.g., SpinResult with predetermined CardId)
- Simulating server responses in integration tests

**Example - Debt Recording Test**:
```csharp
// In DebtLedgerSO.cs
[FromClient]  // Allow tests to send this message
private void Handler(RecordDebt message)
{
    var entry = new DebtEntry { ... };
    allDebts.Add(entry);
    // ...
}

// In test
player1Syncer.Send(DebtLedgerSO.MainSoid, new DebtLedgerSO.RecordDebt
{
    Debtor = player1Id,
    Creditor = player2Id,
    OwedCards = new List<string> { "rare_griffin" },
    Reason = "Test debt"
});
```

### State Modification Pattern

❌ **WRONG - Direct state modification doesn't update server:**
```csharp
// This only modifies the synced client-side object!
player.collection[cardId] = 1;

// Handler checks server state - still empty!
```

✅ **CORRECT - Use messages to update server state:**
```csharp
// Send message that properly updates server state
playerSyncer.Send(playerId, new SpinPlayerSO.SpinResult { CardId = cardId });

// Server handler processes message and updates collection
```

**Why**: Tests work with synced copies of ServerObjects. Modifying the synced object doesn't change the server-side state. Only sending messages updates the server.

### Message → Sync → Wait Pattern

After sending state-modifying messages, re-sync before waiting:

```csharp
// 1. Send message that modifies ServerObject state
syncer.Send(debtLedgerId, new DebtLedgerSO.RecordDebt { ... });

// 2. Re-sync to get latest state
debtLedger = await syncer.Sync(debtLedgerId);

// 3. Now wait for updated state
await syncer.WaitFor(debtLedger, nameof(DebtLedgerSO.allDebts), FieldIs.WithCount(1));
```

**Why Re-Sync is Needed**: After sending a message, the synced object becomes stale. The handler processes the message and updates server state, but your test's reference still points to the old state. Re-syncing retrieves the updated state.

**Example - Synced Object Becomes Stale**:
```csharp
// Initial sync
var debtLedger = await syncer.Sync(DebtLedgerSO.MainSoid);
Console.WriteLine(debtLedger.allDebts.Count);  // 0

// Send RecordDebt message
syncer.Send(DebtLedgerSO.MainSoid, new RecordDebt { ... });

// ❌ debtLedger object is now STALE!
Console.WriteLine(debtLedger.allDebts.Count);  // Still 0 (stale reference)

// ✅ Re-sync to get fresh state
debtLedger = await syncer.Sync(DebtLedgerSO.MainSoid);
Console.WriteLine(debtLedger.allDebts.Count);  // 1 (updated!)
```

### MessageHooks and Test Data

MessageHooks run BEFORE handlers and can override message fields. To support test-provided data, check if the value is already set:

```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void SpinResultHook(SpinResult msg)
{
    // ✅ If CardId already set (e.g., by tests), don't override
    if (!string.IsNullOrEmpty(msg.CardId))
        return;

    // Otherwise generate random card for production use
    msg.CardId = GenerateRandomCard();
}
```

**Why**: Tests need to send specific values (e.g., a specific card for debt resolution tests). Without this check, the hook would override the test's value with a random one.

**Example - Test with Predetermined Card**:
```csharp
// Test sends SpinResult with specific card
player1Syncer.Send(player1Id, new SpinPlayerSO.SpinResult
{
    CardId = "epic_phoenix"  // Test needs this specific card
});

// Hook sees CardId is set, skips random generation
// Handler receives "epic_phoenix" as intended
```

---

## Common Testing Pitfalls and Solutions

### Pitfall 1: Private Fields Not Serialized

**Problem**: Private fields are NOT serialized between message handler calls in unit tests. The test framework deserializes the ServerObject before each handler, causing private fields to reset to their default values.

**Symptoms**:
- Dictionary or collection is empty when it should have data
- State doesn't persist between handler calls
- Countdown timers reset unexpectedly

**Example - WRONG**:
```csharp
public partial class TradeOfferSO : ServerObject
{
    // ❌ Private - NOT serialized!
    private Dictionary<string, bool> validations = new Dictionary<string, bool>();

    private void Handler(ValidationResult message)
    {
        validations[message.Role] = message.Success;

        // This will NEVER be true - dictionary gets reset to empty before each handler!
        if (validations.ContainsKey("player1") && validations.ContainsKey("player2"))
        {
            // Never reached!
        }
    }
}
```

**Solution - CORRECT**:
```csharp
public partial class TradeOfferSO : ServerObject
{
    // ✅ Public - IS serialized!
    public Dictionary<string, bool> validations = new Dictionary<string, bool>();

    private void Handler(ValidationResult message)
    {
        validations[message.Role] = message.Success;

        // ✅ Now works! Dictionary persists between handlers
        if (validations.ContainsKey("player1") && validations.ContainsKey("player2"))
        {
            this.Send(this.Id, new StartNextPhase());
        }
    }
}
```

**Why This Happens**:
The `SOUnitTester` deserializes the ServerObject from its serialized state before EACH message handler call (see `SOUnitTester.cs:111`). This ensures deterministic testing. Only `public` fields are serialized by default.

**Fields That Must Be Public**:
- State dictionaries tracking multi-step protocols
- Enums used as field types (if the field is public)
- Collections that persist between handlers
- Any data that needs to survive serialization/deserialization

**Fields That Can Be Private**:
- Constants (`const` or `readonly`)
- Computed/derived values
- Temporary calculation variables
- Values set in every handler

---

### Pitfall 2: DateTime.UtcNow in Handlers is Non-Deterministic

**Problem**: Handlers cannot use `DateTime.UtcNow` because it returns different values each time. The test framework runs handlers twice to verify determinism, and `DateTime.UtcNow` will cause `NonDeterministicHandlerException`.

**Symptoms**:
- `NonDeterministicHandlerException: Message Handler for X in Y is non deterministic`
- Test fails even though logic seems correct
- Same issue with `Guid.NewGuid()`, `Random`, etc.

**Example - WRONG**:
```csharp
public class InitTradeOffer : ServerObjectMessage
{
    public SOID<PlayerSO> Player1 { get; set; }
    public SOID<PlayerSO> Player2 { get; set; }
}

private void Handler(InitTradeOffer message)
{
    this.player1 = message.Player1;
    this.player2 = message.Player2;

    // ❌ Non-deterministic! Will fail in unit tests
    this.createdAt = DateTime.UtcNow;
    this.expiresAt = DateTime.UtcNow.AddSeconds(10);
}
```

**Solution - CORRECT**:
```csharp
public class InitTradeOffer : ServerObjectMessage
{
    public SOID<PlayerSO> Player1 { get; set; }
    public SOID<PlayerSO> Player2 { get; set; }
    public DateTime CreatedAt { get; set; }  // ✅ Added timestamp property
}

// ✅ MessageHook injects deterministic timestamp BEFORE handler
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void InitTradeOfferHook(InitTradeOffer msg, IHookContext context)
{
    // ✅ Use context.TimeService.UtcNow - deterministic in tests!
    msg.CreatedAt = context.TimeService.UtcNow;
}

private void Handler(InitTradeOffer message)
{
    this.player1 = message.Player1;
    this.player2 = message.Player2;

    // ✅ Use hook-injected timestamp - deterministic!
    this.createdAt = message.CreatedAt;
    this.expiresAt = message.CreatedAt.AddSeconds(10);
}
```

**Why MessageHooks Are Needed**:
- Hooks run BEFORE handlers and inject deterministic values
- `context.TimeService.UtcNow` uses mock time in unit tests (repeatable)
- Same pattern for random numbers, GUIDs, and other non-deterministic operations

**When to Use Hooks**:
- Generating timestamps (`DateTime.UtcNow` → `context.TimeService.UtcNow`)
- Random numbers (`Random.Next()` → `context.RandomInt()`)
- Unique IDs (`Guid.NewGuid()` → hook-generated ID)
- Reading other ServerObjects for validation (`useInputSOs: true`)

**MessageHook Reference for Testing**:

**Basic Hook Syntax**:
```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void MyMessageHook(MyMessage msg, IHookContext context)
{
    // Inject deterministic values into message
    msg.Timestamp = context.TimeService.UtcNow;
}
```

**Hook Security Levels**:
- `HookSecurity.SHARED_WITH_CLIENT` - Can be called from unit tests (✅ use this for testing)
- `HookSecurity.SERVER_SECRET` - Only runs on server, NOT in unit tests (❌ avoid for testable code)

**IHookContext Properties**:
```csharp
context.TimeService.UtcNow      // Deterministic timestamp (use instead of DateTime.UtcNow)
context.RandomInt(min, max)     // Deterministic random number
context.GetSO<T>(soid)          // Access other SOs (requires useInputSOs: true)
context.Logger                  // Logging interface
context.Env                     // Server environment info
```

**Common Hook Patterns**:

1. **Timestamp Injection**:
```csharp
public class RecordEvent : ServerObjectMessage
{
    public DateTime Timestamp { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RecordEventHook(RecordEvent msg, IHookContext context)
{
    msg.Timestamp = context.TimeService.UtcNow;  // ✅ Deterministic
}
```

2. **Random Number Generation**:
```csharp
public class RollDice : ServerObjectMessage
{
    public int Result { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RollDiceHook(RollDice msg, IHookContext context)
{
    msg.Result = context.RandomInt(1, 6);  // ✅ Deterministic random
}
```

3. **Unique ID Generation**:
```csharp
public class CreateItem : ServerObjectMessage
{
    public string ItemId { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void CreateItemHook(CreateItem msg, IHookContext context)
{
    var timestamp = context.TimeService.UtcNow.Ticks;
    msg.ItemId = $"item_{timestamp}";  // ✅ Deterministic ID
}
```

**Hook Rules**:
- Hooks must be `static` methods
- Hooks run BEFORE handlers (modify message first)
- One hook per message type (no chaining)
- Cannot access target ServerObject (use `context.GetSO()` for other SOs)
- Keep hooks fast - they run on every message

**For complete hook documentation**, see [ATTRIBUTE_REFERENCE.md - MessageHook](../reference/ATTRIBUTE_REFERENCE.md#messagehook).

---

### Pitfall 3: Server-to-Server Messages Must Use probe.so.Id in Unit Tests

**Problem**: In unit tests, when simulating server-to-server message responses, you must send messages from `probe.so.Id` (the ServerObject's own ID), not from the external SOID that would send it in production.

**Symptoms**:
- Handler is called but expected message is not sent
- Dictionary or state is mysteriously empty
- Test passes for first validation but fails when checking for both

**Example - WRONG**:
```csharp
private async Task TestPhase1_BothValidate_Success()
{
    var probe = await CreateInitializedOffer();
    var initiatorId = new SOID<PlayerSO>("player1");
    var targetId = new SOID<PlayerSO>("player2");

    // Start validation phase
    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.StartPhase1Validation());

    // ❌ WRONG - Sending from player SOIDs
    await probe.TrustedSend(
        initiatorId,  // ❌ External SOID
        new TradeOfferSO.Phase1ValidationResult { Role = "initiator", HasCards = true }
    );

    await probe.TrustedSend(
        targetId,  // ❌ External SOID
        new TradeOfferSO.Phase1ValidationResult { Role = "target", HasCards = true }
    );

    // Test fails - messages might not route correctly
}
```

**Solution - CORRECT**:
```csharp
private async Task TestPhase1_BothValidate_Success()
{
    var probe = await CreateInitializedOffer();

    // Start validation phase
    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.StartPhase1Validation());

    // ✅ CORRECT - Sending from probe.so.Id
    await probe.TrustedSend(
        probe.so.Id,  // ✅ The SO's own ID
        new TradeOfferSO.Phase1ValidationResult { Role = "initiator", HasCards = true }
    );

    await probe.TrustedSend(
        probe.so.Id,  // ✅ The SO's own ID
        new TradeOfferSO.Phase1ValidationResult { Role = "target", HasCards = true }
    );

    // ✅ Test passes - messages routed correctly
}
```

**Why This Happens**:
- In unit tests with `SOUnitTester`, you're testing a **single ServerObject in isolation**
- There are NO real instances of other ServerObjects (like PlayerSO) running
- When you send from an external SOID, the framework may not route the message to the handler
- By sending from `probe.so.Id`, you're simulating the SO receiving a message back from itself

**When to Use probe.so.Id**:
- Testing server-to-server message responses in isolation
- Simulating responses from ServerObjects that don't exist in the test
- Any message that would come FROM another SO in production

**When to Use External SOIDs**:
- Client messages (use `probe.ClientSend()` instead)
- Messages genuinely sent between SOs in integration tests
- Real-server testing where all SOs actually exist

**Production vs Unit Test Difference**:
```csharp
// PRODUCTION FLOW:
// 1. TradeOfferSO sends ValidateHasCards → PlayerSO
// 2. PlayerSO handler processes it
// 3. PlayerSO sends Phase1ValidationResult → TradeOfferSO

// UNIT TEST FLOW:
// 1. TradeOfferSO sends ValidateHasCards → (nowhere, PlayerSO doesn't exist)
// 2. Test simulates PlayerSO's response by sending from probe.so.Id
// 3. TradeOfferSO receives Phase1ValidationResult (as if from itself)
```

**Complete Multi-Step Test Example**:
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

**When This Pattern Applies**:
- Testing 2-phase commit, 3-phase commit, or any multi-step coordination
- Request-response patterns between different ServerObject types
- Any scenario where SO A sends to SO B, and SO B responds back to SO A

---

### Pitfall 4: Expected Log Messages in Tests

**Problem**: When testing failure scenarios that log errors or warnings, the test framework will fail if you don't explicitly expect the log messages.

**Symptoms**:
- `Unhandled log message: '[Error] ...'`
- Test fails even though the error behavior is correct
- Warning says `Use UnityEngine.TestTools.LogAssert.Expect`

**Example - WRONG**:
```csharp
private async Task TestCommitFailure()
{
    var probe = SOUnitTester<TradeSO>.Create();

    // Send message that will log an error
    await probe.TrustedSend(
        probe.so.Id,
        new TradeSO.CommitFailed { Reason = "Player disconnected" }
    );

    // ❌ Test FAILS - Unhandled error log
    Assert.That(probe.so.state, Is.EqualTo(TradeState.FAILED));
}
```

**Solution - CORRECT**:
```csharp
private async Task TestCommitFailure()
{
    var probe = SOUnitTester<TradeSO>.Create();

    // ✅ Expect the error log BEFORE it's generated
    UnityEngine.TestTools.LogAssert.Expect(
        UnityEngine.LogType.Error,
        "PHASE 2: ✗ Commit failed - PARTIAL STATE UPDATE OCCURRED!"
    );

    // Send message that will log an error
    await probe.TrustedSend(
        probe.so.Id,
        new TradeSO.CommitFailed { Reason = "Player disconnected" }
    );

    // ✅ Test PASSES - Error was expected
    Assert.That(probe.so.state, Is.EqualTo(TradeState.FAILED));
}
```

**When to Use LogAssert.Expect**:
- Testing validation failures (security warnings)
- Testing error handling (critical errors)
- Testing edge cases that log warnings
- Any test where a handler calls `Logger.Error()` or `Logger.Warning()`

**Log Types**:
```csharp
// For errors
UnityEngine.TestTools.LogAssert.Expect(UnityEngine.LogType.Error, "exact message");

// For warnings
UnityEngine.TestTools.LogAssert.Expect(UnityEngine.LogType.Warning, "exact message");

// For regex matching
UnityEngine.TestTools.LogAssert.Expect(
    UnityEngine.LogType.Error,
    new System.Text.RegularExpressions.Regex(".*partial state.*")
);
```

**Important**: Call `LogAssert.Expect()` BEFORE the code that generates the log. The framework will then "consume" the log message when it appears.

---

### Pitfall 5: Forgetting to Process Delayed Messages

**Problem**: When a handler sends a delayed message to itself, you must manually process that message in the test.

**Symptoms**:
- Handler sends delayed message but nothing happens
- Test doesn't complete the workflow
- Missing assertion about final state

**Example - WRONG**:
```csharp
private async Task TestPhase1Success()
{
    var probe = await CreateOffer();

    // Accept trade - this sends StartPhase1Validation to itself
    var acceptOutcome = await probe.TrustedSend(
        targetId,
        new TradeOfferSO.Accept()
    );

    // ❌ WRONG - Didn't process the StartPhase1Validation message!
    // Test is incomplete
}
```

**Solution - CORRECT**:
```csharp
private async Task TestPhase1Success()
{
    var probe = await CreateOffer();

    // Accept trade - this sends StartPhase1Validation to itself
    var acceptOutcome = await probe.TrustedSend(
        targetId,
        new TradeOfferSO.Accept()
    );

    // ✅ CORRECT - Extract and process the delayed message
    acceptOutcome.AssertMessageWasSent<TradeOfferSO.StartPhase1Validation>(probe.so.Id);
    var phase1Outcome = await probe.TrustedSend(
        probe.so.Id,
        acceptOutcome.GetSentMessage<TradeOfferSO.StartPhase1Validation>().Message
    );

    // ✅ Now we can verify the validation requests were sent
    phase1Outcome.AssertMessageWasSent<PlayerSO.ValidateHasCards>(initiatorId);
    phase1Outcome.AssertMessageWasSent<PlayerSO.ValidateHasCards>(targetId);
}
```

**Pattern for Multi-Step Protocols**:
```csharp
// Step 1: Initial action
var outcome1 = await probe.ClientSend(new MySO.StartProcess());

// Step 2: Process any delayed/self-sent messages
var delayed = outcome1.GetSentMessage<MySO.ProcessStep1>();
var outcome2 = await probe.TrustedSend(probe.so.Id, delayed.Message, delayed.Delay);

// Step 3: Continue the chain
var nextDelayed = outcome2.GetSentMessage<MySO.ProcessStep2>();
var outcome3 = await probe.TrustedSend(probe.so.Id, nextDelayed.Message);

// Step 4: Verify final state
Assert.That(probe.so.state, Is.EqualTo(ProcessState.COMPLETED));
```

---

### Pitfall 6: Using Count() Instead of Count Property

**Problem**: `SentMessages` has a `Count` property, not a `Count()` method. Using `.Count()` causes compilation errors.

**Symptoms**:
- `error CS1955: Non-invocable member 'SentMessages.Count' cannot be used like a method`

**Example - WRONG**:
```csharp
var outcome = await probe.ClientSend(message);

// ❌ WRONG - Count is a property, not a method
Assert.That(outcome.Count(), Is.EqualTo(2));
```

**Solution - CORRECT**:
```csharp
var outcome = await probe.ClientSend(message);

// ✅ CORRECT - Count is a property
Assert.That(outcome.Count, Is.EqualTo(2));
```

---

### Pitfall 7: Using Task.Delay() Instead of probe.Wait() for Mock Time

**Problem**: Unit tests use a **mock time service** that doesn't advance with real time. Using `Task.Delay()` advances real time but not mock time, so `context.TimeService.UtcNow` (used in MessageHooks) won't reflect elapsed time.

**Symptoms**:
- Countdown timers don't decrease
- Timestamps are identical when they should differ
- Time-based tests fail even though real time has passed
- `secondsRemaining` stays at initial value (e.g., 10.0f)

**Example - WRONG**:
```csharp
private async Task TestCountdownUpdate()
{
    var probe = await CreateInitializedOffer();

    // ❌ WRONG - Advances real time, not mock time
    await Task.Delay(100);

    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.UpdateCountdown());

    // FAILS - secondsRemaining is still 10.0f, not 9.9f
    Assert.That(probe.so.secondsRemaining, Is.LessThan(10f));
}
```

**Solution - CORRECT**:
```csharp
private async Task TestCountdownUpdate()
{
    var probe = await CreateInitializedOffer();

    // ✅ CORRECT - Advances mock time
    probe.Wait(100);

    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.UpdateCountdown());

    // ✅ PASSES - secondsRemaining is now 9.9f
    Assert.That(probe.so.secondsRemaining, Is.LessThan(10f));
}
```

**Why This Happens**:
- `SOUnitTester` uses a mock time service (`UnitTestTimeService`) for deterministic testing
- MessageHooks inject `context.TimeService.UtcNow` which uses this mock time
- Mock time only advances when you call `probe.Wait()`, not with real time
- `Task.Delay()` pauses the test thread but doesn't affect the mock clock

**When to Use probe.Wait()**:
- Testing countdown timers or expiration
- Testing time-based state transitions
- Testing scheduled messages or delays
- Any test where elapsed time matters

**Available Methods**:
```csharp
// Wait milliseconds
probe.Wait(100);  // Advance mock time by 100ms

// Wait using TimeSpan
probe.Wait(TimeSpan.FromSeconds(10));  // Advance mock time by 10 seconds
```

**Example - Testing Expiration**:
```csharp
private async Task TestExpiration()
{
    var probe = await CreateInitializedOffer();

    // ✅ Advance mock time by 11 seconds
    probe.Wait(11000);

    // Trigger countdown update
    var outcome = await probe.TrustedSend(probe.so.Id, new TradeOfferSO.UpdateCountdown());

    // ✅ Trade expired because mock time advanced past the 10 second timeout
    Assert.That(probe.so.state, Is.EqualTo(TradeOfferSO.TradeState.EXPIRED));
    Assert.That(probe.so.secondsRemaining, Is.LessThanOrEqualTo(0f));
}
```

**Real Time vs Mock Time**:
```csharp
// PRODUCTION:
// - Uses DateTime.UtcNow (real system time)
// - Time advances automatically

// UNIT TESTS:
// - Uses context.TimeService.UtcNow (mock time)
// - Time only advances when you call probe.Wait()
// - Ensures deterministic, repeatable tests
```

**See Also**: MessageHook deterministic time injection (Pitfall 2 above) for how `context.TimeService.UtcNow` works with hooks.

---

### Pitfall 8: Shared State Between Tests

**Problem**: Singleton ServerObjects (like DebtLedgerSO) accumulate state across tests in integration test suites.

**Symptoms**:
```
Timeout waiting for allDebts has count 2
SO: DebtLedger: 3 pending, 2 resolved, 5 total
```

**Example - WRONG**:
```csharp
private async Task TestMultiplePendingDebts()
{
    // Test 6 expects exactly 2 debts
    // But Test 5 already added 1 resolved debt to the shared ledger!

    await syncer.WaitFor(ledger, nameof(allDebts), FieldIs.WithCount(2));
    // FAILS: allDebts has 3 (1 from Test 5 + 2 from Test 6)
}
```

**Solution - CORRECT**:
```csharp
private async Task TestMultiplePendingDebts()
{
    // ✅ Check for specific state, not total counts
    Assert.AreEqual(2, player1.pendingDebts.Count,
        "P1 should have 2 pending debts");

    // ✅ Filter by status to avoid counting resolved debts from previous tests
    Assert.AreEqual(2, ledger.allDebts.Count(d =>
        d.status == DebtStatus.PENDING && d.debtor == player1Id),
        "Ledger should have 2 PENDING debts for P1");
}
```

**Why This Happens**: Integration tests run sequentially in the same test session. Singleton ServerObjects (those with MainSoid or shared IDs) persist state across tests. Each test adds to the shared state.

**When This Applies**:
- Singleton ServerObjects (Leaderboards, Matchmakers, Ledgers)
- Tests that create records without cleanup
- Any shared resource across tests

---

### Pitfall 9: DebtId or Unique ID Collisions

**Problem**: Messages sent in quick succession get the same timestamp, causing ID collisions.

**Symptoms**:
```
🔴 DEBT RECORDED: debt_player123_637575228027000000
🔴 DEBT RECORDED: debt_player123_637575228027000000  // Same ID!
```

**Example - WRONG**:
```csharp
// Send two debts immediately
player1Syncer.Send(ledger, new RecordDebt { ... });  // Gets timestamp T
player1Syncer.Send(ledger, new RecordDebt { ... });  // Gets same timestamp T!
// Both generate same DebtId = "debt_player_T"
```

**Solution - CORRECT**:
```csharp
// Send first debt
player1Syncer.Send(ledger, new RecordDebt { ... });

// ✅ Wait for first to process (ensures time advances)
await syncer.WaitFor(player1, nameof(pendingDebts), FieldIs.WithCount(1));

// Send second debt (now has different timestamp)
player1Syncer.Send(ledger, new RecordDebt { ... });

// ✅ Unique IDs guaranteed
```

**Why This Happens**: MessageHooks use `context.TimeService.UtcNow` to generate IDs. When messages are sent synchronously, they get the same timestamp. Waiting between sends allows mock time to advance.

**Applies To**:
- Any ID generated from timestamps
- Rapid message sends in tests
- Batched operations without delays

---

### Pitfall 10: Compensation Logic in Multi-Phase Commits

**Problem**: In atomic transaction protocols (2-phase, 3-phase commit), compensation logic that rolls back partial commits must correctly identify which cards/resources the player actually received vs. what they sent.

**Symptoms**:
- Debt recorded shows wrong cards/items
- Test expects one set of items but gets another
- Rollback attempts return wrong resources

**Example - WRONG**:
```csharp
// In a trade: initiator offers "legendary_dragon", requests "epic_phoenix"
// Initiator commits successfully (receives epic_phoenix from target)
// Target fails to commit
// Need to rollback: initiator must return epic_phoenix

// ❌ WRONG - Returns what initiator SENT, not what they RECEIVED
var debtor = compensationTarget == "initiator" ? initiator : target;
var creditor = compensationTarget == "initiator" ? target : initiator;
var owedCards = compensationTarget == "initiator" ? offeredCardIds : requestedCardIds;
// If initiator committed, this returns offeredCardIds (legendary_dragon)
// But they actually received requestedCardIds (epic_phoenix)!
```

**Solution - CORRECT**:
```csharp
// ✅ CORRECT - Returns what player RECEIVED (needs to return to other player)
var debtor = compensationTarget == "initiator" ? initiator : target;
var creditor = compensationTarget == "initiator" ? target : initiator;
var owedCards = compensationTarget == "initiator" ? requestedCardIds : offeredCardIds;
// If initiator committed, returns requestedCardIds (epic_phoenix)
// This is what they received and must return!
```

**Why This Happens**:
- When a player successfully commits, they **receive** resources from the other player
- If the other player fails, the first player needs to **return what they received**
- The owed resources are always what the successful committer **received**, not what they sent
- Think of it as: "You got the item, now you owe it back"

**Trade Example Walkthrough**:
```csharp
// Setup
initiator offers: ["legendary_dragon"]
initiator requests: ["epic_phoenix"]
target offers: ["epic_phoenix"]
target requests: ["legendary_dragon"]

// Scenario 1: Initiator commits, target fails
// - Initiator successfully received: ["epic_phoenix"] from target
// - Target failed to receive anything
// - Rollback needed: Initiator must return ["epic_phoenix"]
// - Owed cards = requestedCardIds (what initiator received)

// Scenario 2: Target commits, initiator fails
// - Target successfully received: ["legendary_dragon"] from initiator
// - Initiator failed to receive anything
// - Rollback needed: Target must return ["legendary_dragon"]
// - Owed cards = offeredCardIds (what target received, which was initiator's offered cards)
```

**Complete 3-Phase Commit Example**:
```csharp
#region PHASE 4: RECONCILIATION - Compensation & Debt

private void Handler(StartPhase4Reconciliation message)
{
    this.currentPhase = CommitPhase.RECONCILING;

    // Determine who needs rollback (who successfully committed)
    var playerToRollback = compensationTarget == "initiator" ? initiator : target;

    // ✅ CORRECT: Cards to return are what they RECEIVED, not what they sent
    // If initiator committed: they received requestedCardIds, must return those
    // If target committed: they received offeredCardIds, must return those
    var cardsToReturn = compensationTarget == "initiator" ? requestedCardIds : offeredCardIds;
    var cardsToRestore = compensationTarget == "initiator" ? offeredCardIds : requestedCardIds;

    this.Send(playerToRollback, new PlayerSO.RollbackTrade
    {
        TradeId = this.Id,
        Role = compensationTarget,
        CardsToReturn = cardsToReturn,     // Return what you received
        CardsToRestore = cardsToRestore    // Restore what you sent
    });
}

// If rollback fails, record debt
private void Handler(Phase4ReconciliationResult message)
{
    if (!message.RollbackSucceeded)
    {
        this.state = TradeState.DEBT_RECORDED;

        // ✅ CORRECT: Owed cards are what the player RECEIVED
        // The player who committed successfully owes back what they received
        var debtor = compensationTarget == "initiator" ? initiator : target;
        var creditor = compensationTarget == "initiator" ? target : initiator;
        var owedCards = compensationTarget == "initiator" ? requestedCardIds : offeredCardIds;

        this.Send(DebtLedgerSO.MainSoid, new DebtLedgerSO.RecordDebt
        {
            Debtor = debtor,       // Player who successfully committed
            Creditor = creditor,   // Player who didn't receive anything
            OwedCards = owedCards  // What debtor received (and now owes back)
        });
    }
}
#endregion
```

**Testing This Logic**:
```csharp
[Test]
public async Task TestPhase4_RollbackFailed_DebtRecorded()
{
    var probe = await CreateInitializedOffer();
    // initiator offers: ["legendary_dragon"]
    // initiator requests: ["epic_phoenix"]

    // Complete phases 1-2
    await CompletePhase1Successfully(probe);
    await CompletePhase2Successfully(probe);

    // Phase 3: Initiator commits, target fails
    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.StartPhase3Commit());
    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.Phase3CommitResult
    {
        Role = "initiator",
        Success = true  // Initiator received epic_phoenix
    });
    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.Phase3CommitResult
    {
        Role = "target",
        Success = false  // Target didn't send anything
    });

    // Phase 4: Rollback fails
    await probe.TrustedSend(probe.so.Id, new TradeOfferSO.StartPhase4Reconciliation());
    var outcome = await probe.TrustedSend(probe.so.Id, new TradeOfferSO.Phase4ReconciliationResult
    {
        Role = "initiator",
        RollbackSucceeded = false  // Can't return epic_phoenix
    });

    // ✅ Verify debt: Initiator owes epic_phoenix (what they received)
    var debtMsg = outcome.GetSentMessage<DebtLedgerSO.RecordDebt>();
    Assert.That(debtMsg.Message.Debtor, Is.EqualTo(initiatorId));
    Assert.That(debtMsg.Message.Creditor, Is.EqualTo(targetId));
    Assert.That(debtMsg.Message.OwedCards, Is.EqualTo(requestedCards));  // Not offeredCards!
}
```

**When This Pattern Applies**:
- Any atomic transaction protocol (2PC, 3PC, Saga)
- Resource trading systems (cards, items, currency)
- Inventory transfers with rollback capability
- Multi-party exchanges requiring compensation
- Any scenario where partial completion requires reversal

**Key Takeaway**: In compensation logic, always track what was **received**, not what was **sent**. The player who successfully committed owes back what they received, because the other player never got their side of the transaction.


---

### Pitfall 11: Syncer Bound Objects - WaitFor Must Use Same Syncer That Synced the Object

**Problem**: Each Syncer maintains its own set of bound objects. You can only call `WaitFor()` on objects that were synced by that specific Syncer instance. Attempting to wait on an object using a different Syncer will fail with a runtime error.

**Symptoms**:
- `System.Exception: Attempting to wait for a server object field of an SO that Sync hasn't been initiated for: <SOID>`
- Test fails even though the object exists and has been synced
- Error occurs when using multiple Syncers in integration tests

**Example - WRONG**:
```csharp
[Test]
public async Task TestTrade()
{
    var player1Syncer = this.CreateSyncer("Player1");
    var player2Syncer = this.CreateSyncer("Player2");

    var tradeOfferId = new SOID<TradeOfferSO>("trade_offer/abc123");

    // Player 2 creates and syncs the trade offer
    player2Syncer.Send(tradeOfferId, new TradeOfferSO.InitTradeOffer { ... });
    var tradeOffer = await player2Syncer.Sync<TradeOfferSO>(tradeOfferId);

    // Player 1 accepts the trade
    player1Syncer.Send(tradeOfferId, new TradeOfferSO.Accept());

    // ❌ WRONG - trying to wait on object synced by player2Syncer using player1Syncer
    await player1Syncer.WaitFor(tradeOffer, nameof(TradeOfferSO.state),
        FieldIs.Equal(TradeOfferSO.TradeState.COMPLETED));
    // Error: Attempting to wait for a server object field of an SO that Sync hasn't been initiated for
}
```

**Solution - CORRECT**:
```csharp
[Test]
public async Task TestTrade()
{
    var player1Syncer = this.CreateSyncer("Player1");
    var player2Syncer = this.CreateSyncer("Player2");

    var tradeOfferId = new SOID<TradeOfferSO>("trade_offer/abc123");

    // Player 2 creates and syncs the trade offer
    player2Syncer.Send(tradeOfferId, new TradeOfferSO.InitTradeOffer { ... });
    var tradeOffer = await player2Syncer.Sync<TradeOfferSO>(tradeOfferId);

    // Player 1 accepts the trade
    player1Syncer.Send(tradeOfferId, new TradeOfferSO.Accept());

    // ✅ CORRECT - use the same Syncer that synced the object
    await player2Syncer.WaitFor(tradeOffer, nameof(TradeOfferSO.state),
        FieldIs.Equal(TradeOfferSO.TradeState.COMPLETED));

    // If player1 needs to wait, they should sync their own reference first
    var player1TradeView = await player1Syncer.Sync<TradeOfferSO>(tradeOfferId);
    await player1Syncer.WaitFor(player1TradeView, nameof(TradeOfferSO.state),
        FieldIs.Equal(TradeOfferSO.TradeState.COMPLETED));
}
```

**Why This Happens**:
- Each Syncer maintains a registry of objects it has synced
- `WaitFor()` needs to track the object's state changes through that registry
- When you sync an object with `syncerA`, only `syncerA` can wait on that reference
- Different Syncers represent different client connections in your test

**Best Practice**:
- If multiple Syncers need to observe the same ServerObject, each should sync their own reference
- Always use the same Syncer for sync and wait operations on a given object reference
- Think of each Syncer as a separate "client connection" with its own view of server state

---

### Pitfall 12: Waiting for Multiple Delayed Messages - Use Counter Fields

**Problem**: When you send multiple messages that each trigger a delayed response (e.g., `this.Send(this.Id, new SpinResult(), 0.5f)`), waiting for a collection to reach `WithCount(1)` will return as soon as the FIRST delayed message processes. The remaining delayed messages will still be pending, causing subsequent assertions to fail with empty or incomplete data.

**Symptoms**:
- Test fails with "Expected: greater than 0 But was: 0" even though messages were sent
- Collection or state appears empty when it should have multiple items
- First item appears but subsequent items are missing
- Issue only occurs with delayed messages (messages with non-zero delay parameter)

**Example - WRONG**:
```csharp
public partial class SpinPlayerSO : ServerObject
{
    public Dictionary<string, int> collection = new Dictionary<string, int>();
    public int totalSpins = 0;

    [FromClient]
    private void Handler(Spin message)
    {
        totalSpins++;
        // Delayed message - adds card after 0.5 seconds
        this.Send(this.Id, new SpinResult(), 0.5f);
    }

    [FromClient]
    private void Handler(SpinResult message)
    {
        var cardId = message.CardId;
        if (!collection.ContainsKey(cardId))
            collection[cardId] = 0;
        collection[cardId]++;
    }
}

// Test
[Test]
public async Task TestMultipleSpins()
{
    var player1Syncer = this.CreateSyncer("Player1");
    var player1Id = new SOID<SpinPlayerSO>("player1");

    // Spin 5 times
    for (int i = 0; i < 5; i++)
    {
        player1Syncer.Send(player1Id, new SpinPlayerSO.Spin());
    }

    // Wait for immediate state (totalSpins increments in Spin handler)
    await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.totalSpins), FieldIs.Equal(5));

    // ❌ WRONG - only waits for FIRST SpinResult to process (after 0.5s)
    // The other 4 SpinResult messages (also delayed 0.5s) are still pending
    await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.collection), FieldIs.WithCount(1));

    // Re-sync to get fresh state
    player1 = await player1Syncer.Sync(player1Id);

    // ❌ FAILS - collection might only have 1 card, not 5
    Assert.That(player1.collection.Count, Is.GreaterThanOrEqualTo(5));
}
```

**Solution - CORRECT (Add Counter Field)**:
```csharp
public partial class SpinPlayerSO : ServerObject
{
    public Dictionary<string, int> collection = new Dictionary<string, int>();
    public int totalSpins = 0;
    public int totalCardsReceived = 0;  // ✅ Counter field for delayed messages

    [FromClient]
    private void Handler(Spin message)
    {
        totalSpins++;
        this.Send(this.Id, new SpinResult(), 0.5f);
    }

    [FromClient]
    private void Handler(SpinResult message)
    {
        var cardId = message.CardId;
        if (!collection.ContainsKey(cardId))
            collection[cardId] = 0;
        collection[cardId]++;

        totalCardsReceived++;  // ✅ Increment counter
    }
}

// Test
[Test]
public async Task TestMultipleSpins()
{
    var player1Syncer = this.CreateSyncer("Player1");
    var player1Id = new SOID<SpinPlayerSO>("player1");

    // Spin 5 times
    for (int i = 0; i < 5; i++)
    {
        player1Syncer.Send(player1Id, new SpinPlayerSO.Spin());
    }

    // Wait for immediate state (totalSpins increments in Spin handler)
    await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.totalSpins), FieldIs.Equal(5));

    // ✅ CORRECT - wait for ALL 5 delayed SpinResult messages to process
    await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.totalCardsReceived), FieldIs.Equal(5));

    // Re-sync to get fresh state
    player1 = await player1Syncer.Sync(player1Id);

    // ✅ PASSES - all 5 SpinResult messages have processed
    Assert.That(player1.totalCardsReceived, Is.EqualTo(5));
    Assert.That(player1.collection.Count, Is.GreaterThan(0));
}
```

**Why This Happens**:
- All 5 Spin handlers execute immediately (time T=0)
- All 5 schedule SpinResult messages for T=0.5 seconds
- `WaitFor` advances time to T=0.5 and processes the first SpinResult
- `WaitFor(collection, WithCount(1))` condition is now met, so it returns immediately
- The other 4 SpinResult messages are still at T=0.5, but haven't been processed yet
- Without waiting for them, your test moves forward with incomplete data

**The Counter Field Pattern**:
1. Add a counter field (e.g., `totalCardsReceived`, `messagesProcessed`, `transactionsCompleted`)
2. Make it `public` so tests can observe it
3. Increment it in the delayed message handler
4. Wait for `counter == expectedTotal` instead of `collection.WithCount(1)`

**When to Use This Pattern**:
- Any time you send multiple messages that trigger delayed responses
- Batch operations where each item triggers a delayed callback
- Scenarios where delayed messages might arrive in any order
- When testing handlers that use `this.Send(..., delaySeconds: 0.5f)` or similar

**Alternative Pattern (If You Can't Modify ServerObject)**:
If you cannot add a counter field to the ServerObject, wait for the collection to reach the final expected size:
```csharp
// Wait for collection to have at least N unique cards
// Note: Player might get duplicate cards, so use >= not ==
await player1Syncer.WaitFor(player1, nameof(SpinPlayerSO.collection),
    FieldIs.WithCount(expectedUniqueCards));
```

However, this is less reliable if duplicate items are possible, so the counter field pattern is strongly preferred.

**Key Takeaway**: When testing multiple delayed messages, use a counter field to track exactly how many have processed. Don't rely on collection counts or "first item appears" conditions, as they will return too early.

---

## Iterative Development Workflow

**GPF development is fastest with rapid iteration cycles:**

### Recommended Workflow

1. **Write code** → 2. **Run tests immediately** → 3. **Fix errors** → 4. **Repeat until green**

**Do NOT skip test runs.** Each iteration reveals compilation errors, test failures, and logic issues early.

### Command-Line Testing for Automation

Run Unity tests from command line for rapid feedback:

```bash
# Windows
"C:\Program Files\Unity\Hub\Editor\{VERSION}\Editor\Unity.exe" -runTests -batchmode \
  -projectPath "path/to/unity-gpf-client" \
  -testResults "test-results.xml" \
  -testPlatform EditMode \
  -logFile "test-output.log"

# Check results
type test-output.log | findstr "error"
```

**Exit codes:**
- `0` = All tests passed
- `1` = Compilation errors or test failures

### Iterate Until Tests Pass

**Expected pattern:**
1. First run: Compilation errors (missing `partial`, duplicate definitions)
2. Fix errors, run again
3. Second run: Test failures (logic errors, incorrect assertions)
4. Fix logic, run again
5. Third run: All green ✅

**Never assume code works without running tests.** GPF's determinism requirements, MessageHooks, and partial classes create subtle issues that only manifest at runtime.

### Benefits of Rapid Iteration

- **Catches issues immediately** - Fix while code is fresh in mind
- **Prevents compound errors** - Each fix builds on verified working code
- **Builds confidence** - Green tests = deployment-ready code
- **Saves time** - 10 small iterations faster than 1 giant debug session

---

## Testing Checklist

### Before Committing Code

- [ ] **All unit tests pass on MockCloud** ⚠️ **REQUIRED** - No compilation errors, all assertions green
- [ ] Edge cases covered (invalid input, edge values)
- [ ] Message validation tested
- [ ] Hook behavior verified
- [ ] State transitions tested
- [ ] **Ran tests at least once** - Never commit untested code

### Before Deploying to Production

- [ ] All MockCloud tests green
- [ ] Ran tests on real dev server
- [ ] Tested with multiple clients (if multiplayer)
- [ ] Performance validated
- [ ] No regressions in existing features

---

## Test Organization

### File Structure
```
Assets/
  Apps/
    Coin/
      Scripts/
        Editor/
          CoinPlayerSOUnit.cs        # Unit test
          CoinLeaderboardUnit.cs     # Unit test
          CoinIntegrationTest.cs     # Integration test
```

### Naming Conventions
- Unit tests: `<SOName>Unit.cs`
- Integration tests: `<Feature>Test.cs` or `<System>IntegrationTest.cs`
- Test methods: `TestDescriptiveName` or inherit from `ServerObjectTest`/`ServerObjectUnitTest`

### Categories
```csharp
[TestFixture]
[Category("Coin")]        // Feature category
[Category("Fast")]        // Speed category
[Category("Critical")]    // Priority category
internal sealed class CoinPlayerSOUnit : ServerObjectUnitTest
```

---

## Debugging Tests

### MockCloud Debugging

**Advantages**: Full debugging support

```csharp
var probe = SOUnitTester<MySO>.Create();

// Set breakpoint here 👇
var outcome = await probe.ClientSend(message);

// Inspect SO state
Debug.Log(probe.so.ToString());
Debug.Log(probe.so.value);

// Inspect outcomes
foreach (var sent in outcome)
{
    Debug.Log($"Sent to: {sent.Target}, Type: {sent.Message.GetType()}");
}
```

### Common Issues

**Issue**: Test times out
```csharp
// Increase timeout
await this.WaitForCondition(() => condition, timeout: 30.0f);
```

**Issue**: Message not sent
```csharp
// Check if handler has [FromClient]
[FromClient]  // ← Make sure this is present
private void Handler(MyMessage msg) { }
```

**Issue**: Hook didn't run
```csharp
// Check hook signature
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void MyHook(MyMessage msg)  // Must be static!
{
    msg.Value = ...;
}
```

---

## Performance Testing

### Simulating Load

```csharp
[Test]
public async Task TestManyPlayers()
{
    var probes = new List<SOUnitTester<PlayerSO>>();
    
    // Create 100 players
    for (int i = 0; i < 100; i++)
    {
        var probe = SOUnitTester<PlayerSO>.Create();
        probes.Add(probe);
    }
    
    // All players send messages
    foreach (var probe in probes)
    {
        await probe.ClientSend(new PlayerSO.Move { Direction = Vector3.forward });
    }
    
    // Verify all processed
    foreach (var probe in probes)
    {
        Assert.That(probe.so.position.z, Is.GreaterThan(0));
    }
}
```

---

## Best Practices Summary

1. **Test Early** - Write tests as you write ServerObjects (TDD)
2. **MockCloud First** - Iterate fast with MockCloud
3. **Real Server Last** - Validate on real server before production
4. **Validate Everything** - Test all [FromClient] validation logic
5. **Cover Branches** - Test success and failure paths
6. **Test Interactions** - Integration tests for multi-SO workflows
7. **Debug Locally** - Use MockCloud's debugging support
8. **Name Clearly** - Descriptive test names and categories
9. **Keep Fast** - Unit tests should run in milliseconds
10. **Automate** - Run tests in CI/CD pipeline

---

## Example: Complete Test Suite

```csharp
namespace CoinTests
{
    // Unit test for CoinPlayerSO
    [TestFixture]
    [Category("Coin")]
    [Category("Fast")]
    internal sealed class CoinPlayerSOUnit : ServerObjectUnitTest
    {
        public override async Task Run()
        {
            var probe = SOUnitTester<CoinPlayerSO>.Create();
            
            // Test username
            await probe.ClientSend(new CoinPlayerSO.SetUsername { Username = "alice" });
            Assert.That(probe.so.username, Is.EqualTo("alice"));
            
            // Test flip
            var outcome = await probe.ClientSend(new CoinPlayerSO.Flip());
            outcome.AssertMessageWasSent<CoinPlayerSO.FlipResult>();
        }
    }
    
    // Integration test for coin system
    [TestFixture]
    [Category("Coin")]
    [Category("Integration")]
    internal sealed class CoinSystemTest : ServerObjectTest
    {
        public override async Task Run()
        {
            var player = new SOID<CoinPlayerSO>("player1");
            var leaderboard = CoinLeaderboardSO.MainSoid;
            
            // Player sets name and flips
            await this.Send(player, new CoinPlayerSO.SetUsername { Username = "alice" });
            await this.Send(player, new CoinPlayerSO.Flip());
            
            // Wait for processing
            await Task.Delay(1500);  // Wait for flip delay
            
            // Verify leaderboard updated
            var lb = this.GetSO<CoinLeaderboardSO>(leaderboard);
            Assert.That(lb.scores, Contains.Key(player));
        }
    }
}
```

---

## Production Testing & Validation

### Load Testing
Before deploying to production, validate your ServerObjects under realistic load:

**Recommended Tools:**
- **Unity Test Runner** with multiple client simulation
- **.NET LoadTest** projects (see `src/dotnet-gpf-client/LoadTest/`)
- **Custom scripts** spawning concurrent Syncers

**What to Test:**
- Concurrent user counts (CCU) you expect to support
- Message throughput per ServerObject
- Database performance under load (Redis/S3)
- Network latency with realistic player distribution

**Key Metrics:**
- Message round-trip time (should stay sub-10ms with QUIC)
- ServerObject handler processing time
- Memory usage per ServerObject
- Database read/write latency

### Production Validation Checklist
Before going live:

- [ ] Unit tests passing for all ServerObjects
- [ ] Integration tests passing for multi-SO workflows
- [ ] Load tested at 2x expected peak CCU
- [ ] Real-server multiplayer testing completed
- [ ] Security validation complete (see [Security Guide](SECURITY_GUIDE.md))
- [ ] Monitoring and alerting configured
- [ ] Database backup strategy tested
- [ ] Deployment rollback plan ready

### Framework Validation
**GPF v1.0 includes 200+ automated tests** covering:
- Connection resilience (reconnection, message replay)
- Authentication and authorization
- Data synchronization (DataStore updates, ExpandData)
- Client-side prediction (optimistic updates, rollback)
- ServerObject lifecycle (persistence, message handling)
- Performance (memory leaks, constant load)

**Production Proven:** GPF has been deployed in commercial applications serving professional users and has passed rigorous penetration testing. See [Production Readiness](PRODUCTION_READINESS.md) for details.

---

**Ready to deploy?** See [Production Readiness Guide](PRODUCTION_READINESS.md) for deployment preparation.

**Remember**: MockCloud for speed, Real Server for confidence. Write tests, iterate fast, deploy with confidence.
