# GPF Advanced Patterns Guide

Advanced architectural patterns for complex multi-ServerObject systems.

---

## Table of Contents

1. [Message Handler Atomicity](#message-handler-atomicity)
2. [Atomic Transactions Across ServerObjects](#atomic-transactions-across-serverobjects)
3. [SOID Type Safety: Never Use String](#soid-type-safety-never-use-string)
4. [Shared Message Classes](#shared-message-classes)
5. [ServerObject Inheritance](#serverobject-inheritance)
6. [Non-Generic SOID Usage](#non-generic-soid-usage)
7. [Multi-Message Internal Workflows](#multi-message-internal-workflows)
8. [LinkedList Queue Patterns](#linkedlist-queue-patterns)
9. [Dictionary State Management](#dictionary-state-management)
10. [Message Source Validation with Fallback](#message-source-validation-with-fallback)
11. [Boolean Guard Flags](#boolean-guard-flags)

---

## Message Handler Atomicity

**GPF Guarantee:** Message handlers execute **completely or not at all**. This is GPF's fundamental atomicity guarantee that enables reliable distributed systems.

### The Guarantee

When a ServerObject processes a message:

```csharp
private void Handler(UpdateInventory message)
{
    // ALL of these state changes happen atomically:
    this.gold -= message.cost;
    this.inventory.Add(message.itemId);
    this.purchaseHistory.Add(message.purchaseId);

    // If handler completes: ALL changes are persisted
    // If handler fails: NO changes are persisted
}
```

**What this means:**
- ✅ Either the entire handler executes, or none of it does
- ✅ All field updates within a handler are atomic
- ✅ State changes are persisted atomically when handler completes
- ✅ If an exception occurs, the entire handler is rolled back

### Critical Limitation: Messages Sent Are NOT Atomic

**IMPORTANT:** While the handler itself is atomic, **messages sent to other ServerObjects are NOT part of the atomic transaction**.

```csharp
private void Handler(ExecuteTrade message)
{
    // ATOMIC: These state changes are guaranteed together
    this.gold -= 100;
    this.inventory.Add("sword");

    // NOT ATOMIC: This message might be sent even if another SO fails
    this.Send(otherPlayer, new ReceiveGold { amount = 100 });

    // If otherPlayer's handler fails, you've already lost gold!
}
```

**Key Insight:** Once you send a message to another ServerObject, you have **no guarantee** that:
- The message will be processed successfully
- The other SO's handler will complete
- The other SO's state will change as expected

### What IS Atomic

✅ **Single ServerObject state changes:**
```csharp
private void Handler(Move message)
{
    // ATOMIC: All of this happens together or not at all
    this.position = message.newPosition;
    this.lastMoveTime = message.timestamp;
    this.moveCount++;
}
```

✅ **Internal message sends (to self):**
```csharp
private void Handler(StartWorkflow message)
{
    // ATOMIC: State change
    this.workflowStarted = true;

    // Queued reliably (will be processed after this handler completes)
    this.Send(this.Id, new ProcessStep1());
}
```

### What is NOT Atomic

❌ **Cross-ServerObject operations:**
```csharp
private void Handler(Transfer message)
{
    this.balance -= 100;  // ATOMIC within this SO

    // NOT ATOMIC: Other SO might fail to process this
    this.Send(otherPlayer, new ReceivePayment { amount = 100 });

    // Problem: If other SO fails, you've lost 100 but they didn't receive it!
}
```

❌ **Multiple ServerObjects updating together:**
```csharp
// NO GUARANTEE these both succeed:
this.Send(player1, new RemoveItem { id = "sword" });
this.Send(player2, new AddItem { id = "sword" });

// Player1 might lose sword but Player2 never receives it!
```

### Using This Guarantee

**Pattern 1: Single-SO Atomicity**

Keep all related state changes in one ServerObject:

```csharp
public class PlayerSO : ServerObject
{
    public int gold;
    public List<string> inventory;

    private void Handler(BuyItem message)
    {
        // Validate
        if (this.gold < message.cost)
            return;

        // ATOMIC: Both happen or neither happens
        this.gold -= message.cost;
        this.inventory.Add(message.itemId);
    }
}
```

**Pattern 2: Coordinator Pattern (for cross-SO atomicity)**

When you need atomicity across multiple ServerObjects, use a coordinator SO with multi-phase commit:

```csharp
// See "Atomic Transactions Across ServerObjects" section below
```

### Best Practices

✅ **DO:**
- Keep related state changes in the same ServerObject when possible
- Use the handler atomicity guarantee for per-SO consistency
- Implement multi-phase protocols for cross-SO atomicity (see next section)

❌ **DON'T:**
- Assume messages to other SOs are part of your transaction
- Expect atomicity across multiple ServerObjects without explicit protocol
- Ignore the possibility that sent messages might fail

**Next Section:** [Atomic Transactions Across ServerObjects](#atomic-transactions-across-serverobjects) shows how to achieve atomicity when coordinating multiple ServerObjects.

---

## Atomic Transactions Across ServerObjects

When you need atomic operations across multiple ServerObjects (e.g., player-to-player trading), you must implement a **coordinator pattern** with explicit protocols.

### The Challenge

GPF guarantees message handler atomicity **within a single ServerObject**, but provides **no atomicity across ServerObjects**:

```csharp
// ❌ NOT ATOMIC - Can result in duplication or loss
private void Handler(ExecuteTrade message)
{
    // Player1 loses card
    this.Send(player1, new RemoveCard { id = "dragon" });

    // Player2 gains card (but what if this fails?)
    this.Send(player2, new AddCard { id = "dragon" });

    // PROBLEM: If player2's handler fails, card is lost!
}
```

### Solution: Multi-Phase Commit Protocol

Implement a coordinator ServerObject that orchestrates the transaction:

**Phase 1: VALIDATION**
- Ask all participants if they can execute
- If any says no, abort cleanly

**Phase 2: RESERVATION (Optional but Recommended)**
- Lock resources to prevent concurrent modifications
- Prevents race conditions

**Phase 3: COMMIT**
- Execute the actual state changes
- Wait for confirmations from all participants

**Phase 4: RECONCILIATION (Compensation)**
- If partial commit occurs, rollback or record debt
- Ensures eventual consistency

### Example: Atomic Player-to-Player Trading

A complete implementation of atomic trades requires:

- 3-phase commit protocol
- Reservation/locking without traditional locks
- Compensation transactions for partial commits
- Event-driven debt resolution for eventual consistency

### Key Architecture

```csharp
// Coordinator SO orchestrates the transaction
public class TradeOfferSO : ServerObject
{
    private void Handler(StartPhase1Validation message)
    {
        // Ask both players if they have the cards
        this.Send(player1, new ValidateHasCards { cardIds = offered });
        this.Send(player2, new ValidateHasCards { cardIds = requested });

        // Wait for BOTH confirmations before proceeding
    }

    private void Handler(Phase1ValidationResult message)
    {
        // Track confirmations
        if (AllConfirmed())
        {
            // Proceed to Phase 2
            this.Send(this.Id, new StartPhase2Reservation());
        }
        else
        {
            // Abort - no state changes occurred
            this.state = TradeState.FAILED;
        }
    }
}

// Player SO responds to coordinator
public class SpinPlayerSO : ServerObject
{
    private void Handler(ValidateHasCards message)
    {
        bool hasCards = CheckHasCards(message.cardIds);

        // Send confirmation back to coordinator
        this.Send(message.Source.GetSOID(), new Phase1ValidationResult {
            success = hasCards
        });
    }
}
```

### Critical Patterns

**1. Wait for ALL confirmations at each phase:**

```csharp
private Dictionary<SOID, bool> phase1Results = new();

private void Handler(Phase1ValidationResult message)
{
    phase1Results[message.Source.GetSOID()] = message.success;

    // Only proceed if BOTH confirmed
    if (phase1Results.Count == 2 && phase1Results.Values.All(r => r))
    {
        this.Send(this.Id, new StartPhase2Reservation());
    }
}
```

**2. Implement compensation for partial commits:**

```csharp
private void Handler(Phase3CommitResult message)
{
    commitResults[message.Source.GetSOID()] = message.success;

    if (commitResults.Count == 2)
    {
        bool bothSucceeded = commitResults.Values.All(r => r);

        if (bothSucceeded)
        {
            this.state = TradeState.COMPLETED;
        }
        else
        {
            // PARTIAL COMMIT - need compensation
            this.Send(this.Id, new StartPhase4Reconciliation {
                compensationTarget = FindWhoSucceeded()
            });
        }
    }
}
```

**3. Use event-driven notifications (NOT polling):**

```csharp
// ✅ CORRECT: Player notifies when state changes
private void OnCardAcquired(string cardId)
{
    if (pendingDebts.Count > 0)
    {
        // Notify debt ledger that we acquired a card
        this.Send(DebtLedgerSO.MainSoid, new CardAcquired {
            PlayerId = this.Id,
            CardId = cardId
        });
    }
}

// ❌ WRONG: Polling-based checks
this.Send(this.Id, new CheckDebtResolution(), delay: 60f);  // Don't do this!
```

### When to Use This Pattern

**✅ Use multi-phase commit for:**
- Player-to-player trading
- Resource transfers between entities
- Distributed transactions requiring strong consistency
- Any operation that must be "all or nothing" across SOs

**❌ DON'T use for:**
- Simple notifications (one-way messages)
- Operations where eventual consistency is acceptable
- Single ServerObject operations (use handler atomicity)

### Summary

| Guarantee | Scope | How to Achieve |
|-----------|-------|----------------|
| **Handler Atomicity** | Single SO | Automatic - GPF guarantees it |
| **Cross-SO Atomicity** | Multiple SOs | Manual - Implement coordinator pattern |
| **Message Delivery** | Sent messages | No guarantee - Implement confirmation protocol |

**Key Principle:** GPF guarantees message handler atomicity within a ServerObject, but you must implement explicit protocols (multi-phase commit) for atomicity across ServerObjects.

---

## SOID Type Safety: Never Use String

**Critical Rule:** When referencing ServerObjects in messages, fields, or dictionaries, ALWAYS use typed `SOID<T>`, NEVER use `string`.

### The Problem

Using `string` instead of `SOID<T>` is a common error that causes compilation failures:

```csharp
// ❌ WRONG - This compiles but will fail at runtime or when assigned
public class ReserveCardsForTrade : ServerObjectMessage
{
    public string TradeId { get; set; }  // String type
}

private void Handler(ReserveCardsForTrade message)
{
    // ERROR: Cannot implicitly convert type 'SOID<TradeOfferSO>' to 'string'
    this.Send(new SOID<TradeOfferSO>(message.TradeId), new Phase2Result());
}

// ❌ WRONG - Dictionary with string keys
public Dictionary<string, List<string>> reservedCards;

private void Handler(ReserveCardsForTrade message)
{
    // ERROR: Cannot use SOID as string key
    reservedCards[message.TradeId] = cards;  // Compile error!
}
```

**Error message you'll see:**
```
Cannot implicitly convert type 'GPF.ServerObjects.SOID' to 'string'
```

### The Solution

Use typed `SOID<T>` for all ServerObject references:

```csharp
// ✅ CORRECT - Use SOID<T> for ServerObject references
public class ReserveCardsForTrade : ServerObjectMessage
{
    public SOID<TradeOfferSO_Atomic> TradeId { get; set; }  // Typed SOID
}

private void Handler(ReserveCardsForTrade message)
{
    // Works perfectly - type-safe
    this.Send(message.TradeId, new Phase2ReservationResult());
}

// ✅ CORRECT - Dictionary with SOID keys
public Dictionary<SOID<TradeOfferSO_Atomic>, List<string>> reservedCards;

private void Handler(ReserveCardsForTrade message)
{
    // Type-safe, works correctly
    reservedCards[message.TradeId] = cards;
}
```

### When to Use What Type

| Data Type | Use Case | Example |
|-----------|----------|---------|
| `SOID<T>` | **ServerObject reference** (99% of cases) | `SOID<PlayerSO> playerId` |
| `SOID` (non-generic) | Mixed SO types in same collection | `List<SOID> roster` (players + bots) |
| `string` | **Non-SOID data only** (names, IDs, labels) | `string cardId`, `string username` |
| `IdSuffix` | SOID suffix part only | `IdSuffix suffix = soid.Suffix` |

### Real-World Examples

**✅ Correct: Trading System**

```csharp
public class SpinPlayerSO : ServerObject
{
    // Correct: SOID keys for trade reservations
    public Dictionary<SOID<TradeOfferSO_Atomic>, List<string>> reservedCards;

    public class ReserveCardsForTrade : ServerObjectMessage
    {
        public List<string> CardIds { get; set; }                    // ✅ Cards are strings
        public SOID<TradeOfferSO_Atomic> TradeId { get; set; }      // ✅ Trade reference is SOID<T>
        public string Role { get; set; }                              // ✅ Role is a string
    }

    private void Handler(ReserveCardsForTrade message)
    {
        // All type-safe operations
        reservedCards[message.TradeId] = new List<string>(message.CardIds);

        this.Send(message.TradeId, new TradeOfferSO_Atomic.Phase2ReservationResult
        {
            Role = message.Role,
            Reserved = true
        });
    }
}
```

**❌ Wrong: Using Strings**

```csharp
public class SpinPlayerSO : ServerObject
{
    // WRONG: String keys lose type information
    public Dictionary<string, List<string>> reservedCards;

    public class ReserveCardsForTrade : ServerObjectMessage
    {
        public List<string> CardIds { get; set; }
        public string TradeId { get; set; }  // ❌ Should be SOID<TradeOfferSO_Atomic>
        public string Role { get; set; }
    }

    private void Handler(ReserveCardsForTrade message)
    {
        // This won't compile when TradeId is actually a SOID
        reservedCards[message.TradeId] = new List<string>(message.CardIds);

        // ERROR: Cannot convert 'string' to 'SOID<TradeOfferSO_Atomic>'
        this.Send(new SOID<TradeOfferSO_Atomic>(message.TradeId), ...);
    }
}
```

### Converting Between Types

**If you must convert (rare cases):**

```csharp
// SOID<T> → string (loses type safety!)
SOID<PlayerSO> playerSoid = new SOID<PlayerSO>("alice");
string soidString = playerSoid.ToString();  // "player/alice"

// string → SOID<T> (risky - no validation!)
string soidString = "player/alice";
SOID<PlayerSO> playerSoid = new SOID<PlayerSO>(soidString);  // Works but error-prone

// IdSuffix only (loses prefix!)
IdSuffix suffix = playerSoid.Suffix;  // "alice"
string suffixString = suffix.ToString();  // "alice"
```

**Best Practice:** Avoid these conversions. Use `SOID<T>` throughout your code.

### Type Safety Benefits

1. **Compile-time checking:** Compiler catches mismatches
2. **IDE autocomplete:** Know what type you're referencing
3. **Refactoring safety:** Rename types without breaking references
4. **Self-documenting:** Code is clearer about what it references

### Common Mistakes to Avoid

❌ **Mistake 1: Using string "for compatibility"**
```csharp
// ❌ BAD - Comment suggests this was intentional but it's wrong
public string TradeId { get; set; }  // Store as string for compatibility
```

❌ **Mistake 2: Dictionary with string keys for SOIDs**
```csharp
// ❌ BAD - Loses type information
public Dictionary<string, TradeData> activeTradesPerPlayer;
```

❌ **Mistake 3: Converting SOID to string prematurely**
```csharp
// ❌ BAD - Don't convert until you need the string representation
string tradeIdStr = tradeId.ToString();
DoSomething(tradeIdStr);  // Pass SOID instead!
```

### Summary

**Rule of Thumb:** If it's a reference to a ServerObject instance, use `SOID<T>`. If it's any other kind of identifier (card ID, username, label), use `string`.

**Quick Check:** Ask yourself "Is this a ServerObject?" If yes → `SOID<T>`. If no → `string`.

---

## Shared Message Classes

Messages don't need to be nested inside ServerObject classes. Define shared messages in separate files for use across multiple SOs.

### Problem

Nested messages create coupling:

```csharp
// ❌ PlayerSO and ProfileSO both need SetDisplayName
public class PlayerSO : ServerObject
{
    public class SetDisplayName : ServerObjectMessage
    {
        public string displayName;
    }
}

public class ProfileSO : ServerObject
{
    // Can't use PlayerSO.SetDisplayName - it's coupled to PlayerSO
}
```

### Solution: Shared Message File

**Create `SOMessages.cs` (or any name):**

```csharp
namespace ServerObjects
{
    using GPF.ServerObjects;

    // Shared message - any SO can use it
    public class SetDisplayName : ServerObjectMessage
    {
        public string displayName;
    }
}
```

**Use in multiple SOs:**

```csharp
// RoPlayerSO forwards to ProfileSO
public class RoPlayerSO : ServerObject
{
    public SOID<ProfileSO> profileId;

    [FromClient]
    private void Handler(SetDisplayName message)
    {
        // Forward shared message to profile
        this.Send(this.profileId, message);
    }
}

// ProfileSO handles it
public class ProfileSO : ServerObject
{
    public string displayName = "player";

    private void Handler(SetDisplayName message)
    {
        this.displayName = message.displayName;
    }
}
```

### When to Use Shared Messages

**✅ Use shared messages for:**
- Common operations across SOs (SetDisplayName, UpdatePosition, etc.)
- Message forwarding between SOs
- Shared domain concepts (Payment, Notification, etc.)

**❌ Keep nested for:**
- SO-specific messages
- Messages only used within one SO
- Clear ownership/encapsulation

### Organization Pattern

```
ServerObjects/
  Common/
    SOMessages.cs          // Shared messages
  Player/
    PlayerSO.cs            // Player-specific messages nested
  Match/
    MatchSO.cs             // Match-specific messages nested
```

---

## ServerObject Inheritance

ServerObjects can inherit from other ServerObjects to share behavior and specialize functionality.

### Basic Inheritance

```csharp
// Base player SO
[DataStorePath("sync.ro_players")]
[Syncable]
[Register("ro_player")]
public class RoPlayerSO : ServerObject
{
    public enum State { IDLE, MATCHMAKING, IN_GAME }

    public State state = State.IDLE;
    public SOID<GameSO> game;

    public class StartGame : ServerObjectMessage
    {
        public SOID<GameSO> gameId;
    }

    public void Handler(StartGame msg)
    {
        this.game = msg.Source.GetSOID();
        this.state = State.IN_GAME;
    }
}

// Bot inherits ALL behavior from RoPlayerSO
[DataStorePath("sync.bots")]
[Syncable]
[Register("bot")]  // MUST have own [Register]!
public class BotSO : RoPlayerSO
{
    protected override void PostMessage(ServerObjectMessage message)
    {
        base.PostMessage(message);  // Call parent!

        var type = message.GetType();
        if (type == typeof(StartGame))
        {
            // Bot auto-plays after game starts
            this.Send(this.game, new GameSO.Move {
                move = GameSO.Moves.ROCK,
                myDirectID = Id
            });
        }
    }
}
```

### Key Rules

1. **Each class needs `[Register]` attribute:**
```csharp
[Register("ro_player")]  // Base
public class RoPlayerSO : ServerObject { }

[Register("bot")]  // Derived - different prefix!
public class BotSO : RoPlayerSO { }
```

2. **Call `base.Method()` in overrides:**
```csharp
protected override void PostMessage(ServerObjectMessage message)
{
    base.PostMessage(message);  // Execute parent logic first!
    // Add specialized logic...
}
```

3. **Override lifecycle hooks:**
```csharp
public override void Init(InitContext context)
{
    base.Init(context);  // Parent initialization
    // Specialized initialization...
}

protected override void PreMessage(ServerObjectMessage message)
{
    base.PreMessage(message);
    // Specialized pre-processing...
}
```

### Use Cases

**✅ Bot AI:**
```csharp
[Register("bot")]
public class BotSO : PlayerSO
{
    protected override void PostMessage(ServerObjectMessage message)
    {
        base.PostMessage(message);
        // Add AI logic after each message
    }
}
```

**✅ Admin/Moderator:**
```csharp
[Register("admin_player")]
public class AdminPlayerSO : PlayerSO
{
    [FromClient]
    public void Handler(BanUser msg)
    {
        // Admin-only functionality
    }
}
```

**✅ Specialized Variants:**
```csharp
[Register("premium_player")]
public class PremiumPlayerSO : PlayerSO
{
    public override void Init(InitContext context)
    {
        base.Init(context);
        this.inventory.slots = 100;  // Premium gets more slots
    }
}
```

### Inheritance Hierarchy

```csharp
// Base
public class PlayerSO : ServerObject { }

// Specialized
public class BotSO : PlayerSO { }
public class AdminSO : PlayerSO { }
public class PremiumPlayerSO : PlayerSO { }

// Can inherit from specialized (but avoid deep hierarchies)
public class SuperBotSO : BotSO { }
```

**Best Practice:** Keep hierarchy shallow (2-3 levels max).

---

## Non-Generic SOID Usage

Use non-generic `SOID` (not `SOID<T>`) when SO type is dynamic or mixed.

### Generic vs Non-Generic

```csharp
// Generic - type known at compile time
SOID<PlayerSO> playerId = new SOID<PlayerSO>("player_123");

// Non-generic - type dynamic or mixed
SOID playerId = new SOID("player/player_123");  // Full SOID string
```

### When to Use Non-Generic SOID

**✅ Mixed types in collection:**
```csharp
public class TableSO : ServerObject
{
    // Roster contains both PlayerSO and BotSO
    public List<SOID> roster = new();

    public void AddPlayer(SOID playerOrBot)
    {
        this.roster.Add(playerOrBot);  // Works for any SO type!
    }
}
```

**✅ Dynamic message routing:**
```csharp
public class GameSO : ServerObject
{
    public SOID game;  // Could be GameSO, TournamentGameSO, etc.

    public void Handler(Start msg)
    {
        // game SOID type determined at runtime
        this.Send(this.game, new GameStarted());
    }
}
```

**✅ Dictionary with SO keys:**
```csharp
public Dictionary<SOID, PlayerInfo> players = new();

// Works with any SO type as key
players[playerSOID] = new PlayerInfo();
players[botSOID] = new PlayerInfo();
```

### Creating Non-Generic SOIDs

```csharp
// From SOID<T>
SOID<PlayerSO> typedSOID = new SOID<PlayerSO>("alice");
SOID untypedSOID = typedSOID;  // Implicit conversion

// From string (full "prefix/suffix")
SOID soid = new SOID("player/alice");

// From message source
SOID sender = message.Source.GetSOID();  // Returns non-generic SOID
```

### Type Safety Trade-off

```csharp
// Generic - compile-time safety
SOID<PlayerSO> playerId = new SOID<PlayerSO>("alice");
this.Send(playerId, new PlayerSO.Attack());  // Compiler knows it's PlayerSO

// Non-generic - runtime flexibility
SOID playerId = new SOID("player/alice");
this.Send(playerId, new PlayerSO.Attack());  // Works, but no compile-time check
```

**Best Practice:** Use `SOID<T>` when type is known, `SOID` when type is dynamic.

### Polymorphic ServerObject Messages

When designing messages that need to support multiple ServerObject types (e.g., both base and derived types), use non-generic `SOID`:

```csharp
// ServerObject with messages that support both TradeOfferSO and TradeOfferSO_Atomic
public class SpinPlayerSO : ServerObject
{
    // Uses untyped SOID to support both trade types
    public List<SOID> receivedTradeOffers = new List<SOID>();

    public class AcceptTrade : ServerObjectMessage
    {
        public SOID OfferId { get; set; }  // Untyped to support polymorphism
    }

    [FromClient]
    private void Handler(AcceptTrade message)
    {
        // Polymorphic send - works with any trade type
        this.Send(message.OfferId, new TradeOfferSO.Accept());
    }
}
```

**Integration Test Pattern with Syncer.Sync():**

```csharp
// In integration test - must explicitly cast for Sync()
var offerId = player.receivedTradeOffers[0];  // Type: SOID (untyped)

// ❌ WRONG - Sync() can't infer type from untyped SOID
var tradeOffer = await syncer.Sync(offerId);
// Error: CS0411: The type arguments for method 'Syncer.Sync<T>(SOID<T>)' cannot be inferred

// ✅ CORRECT - Explicitly specify type and cast
var tradeOffer = await syncer.Sync<TradeOfferSO>((SOID<TradeOfferSO>)offerId);
// OR
var atomicTrade = await syncer.Sync<TradeOfferSO_Atomic>((SOID<TradeOfferSO_Atomic>)offerId);
```

**Why This is Needed:**
- `Syncer.Sync<T>(SOID<T> soID)` requires a typed `SOID<T>` to infer the generic type parameter
- When message properties use base `SOID`, you must explicitly cast in tests
- This enables one message type to support multiple ServerObject types (polymorphism)

**Use Cases:**
- Supporting both base and derived ServerObject types in same collection
- Abstract protocols that work with multiple implementations
- Trading systems with multiple trade offer types (2-phase, 3-phase, etc.)

---

## Multi-Message Internal Workflows

Break complex operations into multiple internal messages sent to self for clean separation of concerns.

### Problem: Monolithic Handler

```csharp
// ❌ One giant handler doing everything
private void MatchUsers()
{
    while (this.playerRefs.Count > 1)
    {
        var seat1 = this.playerRefs.First.Value;
        this.playerRefs.RemoveFirst();
        var seat2 = this.playerRefs.First.Value;
        this.playerRefs.RemoveFirst();

        var table = SOID.CreateUnique<TableSO>();

        // Inline: create offers
        this.offers[seat1] = table;
        this.offers[seat2] = table;
        this.matches[table] = new MatchInfo();
        this.matches[table].responses[seat1] = OfferResponse.WAITING;
        this.matches[table].responses[seat2] = OfferResponse.WAITING;
        this.Send(seat1, new Offer());
        this.Send(seat2, new Offer());

        // Inline: schedule timeout
        this.Send(this.Id, new CheckTimeout { matchId = table }, 15);
    }
}
```

### Solution: Multi-Message Workflow

```csharp
// ✅ Step 1: Initiate workflow
private void MatchUsers()
{
    while (this.playerRefs.Count > 1)
    {
        var seat1 = this.playerRefs.First.Value;
        this.playerRefs.RemoveFirst();
        var seat2 = this.playerRefs.First.Value;
        this.playerRefs.RemoveFirst();

        var table = SOID.CreateUnique<TableSO>();

        // Send to SELF - separate handler will process
        this.Send(this.Id, new CreateOffers {
            tableId = table,
            seat1 = seat1,
            seat2 = seat2
        });
    }
}

// ✅ Step 2: Separate handler for creating offers
public class CreateOffers : ServerObjectMessage
{
    public SOID tableId;
    public SOID seat1;
    public SOID seat2;
}

private void Handler(CreateOffers message)
{
    this.offers[message.seat1] = message.tableId;
    this.offers[message.seat2] = message.tableId;

    this.matches[message.tableId] = new MatchInfo();
    this.matches[message.tableId].responses[message.seat1] = OfferResponse.WAITING;
    this.matches[message.tableId].responses[message.seat2] = OfferResponse.WAITING;

    // Send offers to players
    this.Send(message.seat1, new RoPlayerSO.Offer());
    this.Send(message.seat2, new RoPlayerSO.Offer());

    // Schedule timeout check (also to self)
    this.Send(this.Id, new CheckOfferTimeout {
        matchId = message.tableId
    }, 15);
}

// ✅ Step 3: Separate handler for timeout
public class CheckOfferTimeout : ServerObjectMessage
{
    public SOID matchId;
}

private void Handler(CheckOfferTimeout message)
{
    if (this.matches.ContainsKey(message.matchId))
    {
        this.CancelOffers(message.matchId, true);
    }
}
```

### Benefits

1. **Single Responsibility:** Each handler does one thing
2. **Testable:** Can test each step independently
3. **Readable:** Clear workflow steps
4. **Debuggable:** Log each step separately
5. **Maintainable:** Easy to modify individual steps

### Pattern Structure

```csharp
// Internal message types (not [FromClient])
public class Step1 : ServerObjectMessage { }
public class Step2 : ServerObjectMessage { }
public class Step3 : ServerObjectMessage { }

// Workflow initiation
public void StartWorkflow()
{
    this.Send(this.Id, new Step1 { data = x });
}

// Separate handlers for each step
private void Handler(Step1 msg)
{
    // Process step 1
    this.Send(this.Id, new Step2 { data = y });
}

private void Handler(Step2 msg)
{
    // Process step 2
    this.Send(this.Id, new Step3 { data = z });
}

private void Handler(Step3 msg)
{
    // Final step
}
```

---

## LinkedList Queue Patterns

Use `LinkedList<T>` for efficient O(1) FIFO queues with priority operations.

### Why LinkedList?

```csharp
// ❌ List - O(n) for RemoveAt(0)
List<SOID> queue = new();
queue.Add(player);           // O(1)
var first = queue[0];        // O(1)
queue.RemoveAt(0);           // O(n) - shifts all elements!

// ✅ LinkedList - O(1) for all operations
LinkedList<SOID> queue = new();
queue.AddLast(player);       // O(1)
var first = queue.First.Value;  // O(1)
queue.RemoveFirst();         // O(1) - no shifting!
```

### FIFO Queue with LinkedList

```csharp
public class RoMatchmakerSO : ServerObject
{
    public LinkedList<SOID> playerRefs = new();

    // Add to back of queue
    private void Handler(Match message)
    {
        var playerRef = message.Source.GetSOID();
        this.playerRefs.AddLast(playerRef);
        this.MatchUsers();
    }

    // Remove from front (FIFO)
    private void MatchUsers()
    {
        while (this.playerRefs.Count > 1)
        {
            var seat1 = this.playerRefs.First.Value;
            this.playerRefs.RemoveFirst();  // O(1)!

            var seat2 = this.playerRefs.First.Value;
            this.playerRefs.RemoveFirst();  // O(1)!

            // Match these players...
        }
    }
}
```

### Priority Re-Queue Pattern

```csharp
// Players who didn't reject get priority
private void CancelOffers(SOID matchId, bool kickWaiters)
{
    var match = this.matches[matchId];

    foreach (var kvp in match.responses)
    {
        if (kvp.Value == OfferResponse.ACCEPTED)
        {
            // Put at FRONT for priority
            this.playerRefs.AddFirst(kvp.Key);  // O(1) priority!
        }
    }

    this.MatchUsers();  // Re-match with priority players first
}
```

### LinkedList Operations

```csharp
LinkedList<SOID> queue = new();

// Add
queue.AddLast(item);      // Add to back (enqueue)
queue.AddFirst(item);     // Add to front (priority)

// Remove
queue.RemoveFirst();      // Remove from front (dequeue)
queue.RemoveLast();       // Remove from back
queue.Remove(item);       // Remove specific item - O(n)

// Access
var first = queue.First.Value;   // Peek front
var last = queue.Last.Value;     // Peek back

// Check
if (queue.Contains(item))  // O(n) - avoid if possible
    queue.Remove(item);
```

### Use Cases

**✅ Matchmaking queue:**
- FIFO for fairness
- Priority re-queue for failed matches

**✅ Event processing:**
- Process events in order
- Defer low-priority events

**✅ Task scheduling:**
- FIFO task queue
- Urgent tasks jump to front

---

## Dictionary State Management

Use multiple dictionaries to track complex state relationships with efficient bidirectional lookups.

### Pattern: Multiple Lookup Dictionaries

```csharp
public class RoMatchmakerSO : ServerObject
{
    // Different lookup directions for same data
    public Dictionary<SOID, PlayerInfo> players = new();       // player -> info
    public Dictionary<SOID, SOID> offers = new();              // player -> tableId
    public Dictionary<SOID, MatchInfo> matches = new();        // tableId -> match data

    public class MatchInfo
    {
        public Dictionary<SOID, OfferResponse> responses = new();  // player -> response
    }
}
```

### Lookup Chain Pattern

```csharp
private void Handler(Accept message)
{
    // 1. Get table from player's offer
    var matchId = this.offers[message.Source.GetSOID()];

    // 2. Get match info from table
    var match = this.matches[matchId];

    // 3. Update player's response in match
    match.responses[message.Source.GetSOID()] = OfferResponse.ACCEPTED;

    // 4. Check if all players ready
    var allReady = match.responses.Values.All(r => r == OfferResponse.ACCEPTED);
    if (allReady)
    {
        this.StartGame(matchId);
    }
}
```

### Keeping Dictionaries in Sync

```csharp
// When adding
private void AddPlayer(SOID playerId, SOID tableId)
{
    this.players[playerId] = new PlayerInfo { ... };
    this.offers[playerId] = tableId;

    if (!this.matches.ContainsKey(tableId))
    {
        this.matches[tableId] = new MatchInfo();
    }
    this.matches[tableId].responses[playerId] = OfferResponse.WAITING;
}

// When removing - clean up ALL dictionaries!
private void RemovePlayer(SOID playerId)
{
    this.players.Remove(playerId);

    if (this.offers.TryGetValue(playerId, out var tableId))
    {
        this.offers.Remove(playerId);

        if (this.matches.TryGetValue(tableId, out var match))
        {
            match.responses.Remove(playerId);

            // Clean up empty matches
            if (match.responses.Count == 0)
            {
                this.matches.Remove(tableId);
            }
        }
    }
}
```

### Nested Dictionary Pattern

```csharp
// Outer: matchId -> match data
// Inner: playerId -> response
public Dictionary<SOID, MatchInfo> matches = new();

public class MatchInfo
{
    public Dictionary<SOID, OfferResponse> responses = new();
}

// Access nested data
var playerResponse = this.matches[matchId].responses[playerId];
```

### Use Cases

**✅ Complex relationships:**
- Player ↔ Match ↔ Table relationships
- User ↔ Session ↔ Connection tracking

**✅ Bidirectional lookups:**
- Forward: player → match
- Reverse: match → players

**✅ State machine tracking:**
- Entity → Current State
- State → List of Entities

---

## Message Source Validation with Fallback

Validate message sources with fallback for forwarded messages.

### Basic Source Validation

```csharp
private void Handler(Move message)
{
    var src = message.Source.GetSOID();

    if (!this.moves.ContainsKey(src))
    {
        this.Logger.Error($"Invalid move from {src}");
        return;
    }

    this.moves[src] = message.move;
}
```

### Fallback Pattern for Forwarded Messages

```csharp
public class GameSO : ServerObject
{
    public Dictionary<SOID, Moves> moves = new();

    public class Move : ServerObjectMessage
    {
        public Moves move;
        public SOID myDirectID;  // Fallback ID for validation
    }

    public void Handler(Move message)
    {
        // Try Source first
        var src = message.Source.GetSOID();

        if (!this.moves.ContainsKey(src))
        {
            // Fallback to explicit ID (for forwarded messages)
            src = message.myDirectID;

            if (!this.moves.ContainsKey(src))
            {
                this.Logger.Error($"Bad actor: {message.Source.GetSOID()}");
                return;
            }
        }

        this.moves[src] = message.move;
    }
}
```

### Why Fallback Needed

**Scenario: Message forwarding**

```csharp
// Player → Proxy → Game
// Source is Proxy, not Player!

// PlayerSO forwards to GameSO
this.Send(gameSOID, new GameSO.Move {
    move = myMove,
    myDirectID = this.Id  // Include real player ID
});

// GameSO validates with fallback
private void Handler(Move msg)
{
    var src = msg.Source.GetSOID();  // = ProxySOID
    if (!validPlayers.Contains(src))
    {
        src = msg.myDirectID;  // = PlayerSOID (correct!)
    }
}
```

### Pattern Structure

```csharp
public class MyMessage : ServerObjectMessage
{
    public SOID myDirectID;  // Original sender for validation
}

private void Handler(MyMessage msg)
{
    // Try Source first (direct messages)
    SOID sender = msg.Source.GetSOID();

    // Fallback to explicit ID (forwarded messages)
    if (!IsValidSender(sender))
    {
        sender = msg.myDirectID;

        if (!IsValidSender(sender))
        {
            // Invalid from both - reject
            return;
        }
    }

    // Process with validated sender
}
```

---

## Boolean Guard Flags

Use boolean flags to prevent duplicate execution when multiple code paths trigger the same action.

### Problem: Race Condition

```csharp
// ❌ Both timeout and completion trigger EndGame
public void Handler(TimeIsUp msg)
{
    this.EndGame();  // Sends results to all players
}

public void Handler(Move msg)
{
    if (AllPlayersMoved())
    {
        this.EndGame();  // Sends results AGAIN!
    }
}
```

### Solution: Guard Flag

```csharp
public class GameSO : ServerObject
{
    private bool result_sent = false;  // Guard flag

    public void Handler(TimeIsUp msg)
    {
        if (this.result_sent) return;  // Already sent!
        this.EndGame();
    }

    public void Handler(Move msg)
    {
        if (AllPlayersMoved())
        {
            if (this.result_sent) return;  // Already sent!
            this.EndGame();
        }
    }

    private void EndGame()
    {
        // Send results to all players
        for (var i = 0; i < this.roster.Count; i++)
        {
            this.Send(this.roster[i], new EndGame { result = results[i] });
        }

        this.result_sent = true;  // Mark as sent
    }
}
```

### Common Guard Flag Patterns

**✅ Initialization flag:**
```csharp
private bool initialized = false;

public override void Init(InitContext context)
{
    if (this.initialized) return;
    // ... initialize
    this.initialized = true;
}
```

**✅ Processing flag:**
```csharp
private bool processing = false;

private void ProcessQueue()
{
    if (this.processing) return;
    this.processing = true;

    try
    {
        // ... process
    }
    finally
    {
        this.processing = false;
    }
}
```

**✅ Cleanup flag:**
```csharp
private bool cleaned_up = false;

private void Cleanup()
{
    if (this.cleaned_up) return;
    // ... cleanup
    this.cleaned_up = true;
}
```

### Use Cases

**✅ Multiple triggers for same action:**
- Timeout OR completion → end game
- Multiple paths → initialization

**✅ Idempotency:**
- Ensure operation runs exactly once
- Safe to call multiple times

**✅ Re-entry prevention:**
- Prevent recursive calls
- Lock critical sections

**Best Practice:** Reset flags when state changes allow re-execution.

---

## Summary

These advanced patterns enable complex multi-ServerObject systems:

| Pattern | Use Case | Benefit |
|---------|----------|---------|
| Message Handler Atomicity | Understanding GPF guarantees | Foundation for reliable systems |
| Atomic Transactions | Cross-SO distributed transactions | Strong consistency across SOs |
| Shared Messages | Cross-SO communication | DRY, decoupling |
| SO Inheritance | Specialized variants | Code reuse, polymorphism |
| Non-Generic SOID | Mixed types | Runtime flexibility |
| Multi-Message Workflows | Complex operations | Clean separation |
| LinkedList Queues | FIFO with priority | O(1) performance |
| Dictionary State | Complex relationships | Efficient lookups |
| Source Validation Fallback | Forwarded messages | Security + flexibility |
| Boolean Guards | Race conditions | Idempotency, safety |

**Next Steps:**
- See [Architectural Patterns](../guides/ARCHITECTURAL_PATTERNS.md) for fundamental patterns
- See [Cheat Sheet](../CHEATSHEET.md) for quick syntax reference
- See [API Reference](../reference/API_REFERENCE.md) for complete API docs
- See [Scheduling Guide](../guides/SCHEDULING_GUIDE.md) for scheduling and delayed messages
- See [External Integrations](../guides/EXTERNAL_INTEGRATIONS.md) for external service integration
