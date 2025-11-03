# GPF Attribute Reference Guide

> Complete reference for all GPF attributes with practical examples and usage guidelines.

**Organization Philosophy:** This guide provides a centralized reference for all attributes. However, when working on specific problems, you'll find attribute information also included in topic-specific guides:
- **DataStore-related attributes** → [DATASTORE_SYNC.md](../guides/DATASTORE_SYNC.md)
- **Security-related attributes** → [SECURITY_GUIDE.md](../guides/SECURITY_GUIDE.md)
- **Testing-related attributes** → [TESTING_GUIDE.md](../guides/TESTING_GUIDE.md)

This redundancy is intentional to optimize for problem-solvers who may not know they need an "attribute reference" but will find relevant attributes when reading about DataStore, security, or testing.

---

## ServerObject Attributes

### `[Register(string prefix)]`
### `[Register(string prefix, int version)]`

**Purpose**: Registers a ServerObject type with GPF's type system.

**Required**: YES - Every ServerObject must have this attribute.

**Parameters**:
- `prefix` - Unique identifier for this ServerObject type (used in SOID)
- `version` - Optional version number for schema evolution (defaults to 0)

**Rules**:
- Prefix cannot contain `/` character
- Prefix should be unique across your application
- Use snake_case convention: `"player"`, `"coin_leaderboard"`, `"match_lobby"`

**Examples**:
```csharp
// Basic registration
[Register("player")]
public class PlayerSO : ServerObject { }

// With explicit version
[Register("player", 1)]
public class PlayerSO : ServerObject { }

// Versioning for schema evolution
[Register("match", 0)]
public class MatchSOv0 : ServerObject 
{
    public int maxPlayers;
}

[Register("match", 1)]
public class MatchSOv1 : ServerObject 
{
    public int maxPlayers;
    public string region;  // New field in v1
}
```

**When to Version**:
- Deploying breaking changes to an SO in production
- Adding/removing fields that affect persistence
- Changing field types

**Version Migration**:
When you deploy a new version, GPF requires upgrade paths. You'll get a deployment error prompting you to create migration code from old → new version.

---

### `[Syncable]`

**Purpose**: Marks a ServerObject as visible to clients. Without this, only the server can access the SO's state.

**Required**: NO (default is not syncable)

**When to Use**:
- Clients need to display the SO's data in UI
- Multiple clients observe the same state
- Data is not sensitive

**When NOT to Use**:
- SO contains secrets or sensitive data (auth tokens, admin data)
- SO changes too rapidly (use View Pattern instead)
- Only server logic needs the data

**Examples**:
```csharp
// Player state visible to client
[Register("player")]
[Syncable]  // Client can see this
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    public string username;
    public int score;
    public Vector3 position;
}

// Leaderboard with sensitive data - NOT syncable
[Register("coin_leaderboard")]
public class CoinLeaderboardSO : ServerObject  // No [Syncable]
{
    // Contains ALL player data - don't expose to all clients
    public Dictionary<SOID<CoinPlayerSO>, LeaderboardRow> scores = new();
}

// Public view - syncable
[Register("coin_top_scores")]
[Syncable]  // Safe to expose
[DataStorePath("sync.top_scores")]
public class CoinTopScoresSO : ServerObject
{
    // Only top 10 scores - safe to share
    public LeaderboardRow[] topScores = new LeaderboardRow[10];
}
```

**Performance Consideration**:
Every field update in a `[Syncable]` SO triggers a sync to all connected clients. If an SO updates very frequently, consider the View Pattern to rate-limit updates.

---

### `[DataStorePath(string path)]`

**Purpose**: Defines where this ServerObject's data appears in the client-side DataStore.

**Required**: NO (but highly recommended for `[Syncable]` SOs)

**Path Format**: Typically `"sync.<prefix>"`

**Client Access Pattern**: 
```
sync.<prefix>/<soid_suffix>/<field_name>
```

**Examples**:
```csharp
[Register("player")]
[Syncable]
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    public string username;  // Accessible at: sync.players/<player_id>/username
    public int score;        // Accessible at: sync.players/<player_id>/score
}

// Client-side DataStore access:
var username = DataStore.Instance.Get<string>("sync.players/player_123/username");
var score = DataStore.Instance.Get<int>("sync.players/player_123/score");
```

**ViewBinding Example**:
```csharp
// In Unity Inspector, bind to:
// variable: sync.players/player_123/username
public class ExampleTextVB : MonoBehaviour, IPropReceiver
{
    public DataPath variable;  // Set in Inspector
    
    private void Listener()
    {
        var text = this.props.Get<string>(this.variable);
        GetComponent<Text>().text = text;
    }
}
```

**Conventions**:
- Start with `sync.` for synced data
- Use plural for collections: `"sync.players"`, `"sync.matches"`
- Keep paths shallow for better performance

---

### `[ServerObjectAuth(SOAuth type, params string[] groups)]`

**Purpose**: Controls authentication and access requirements for ServerObjects.

**Required**: NO (default is `SOAuth.NONE`)

**Auth Types**:

#### `SOAuth.NONE` (Default)
Anyone with the SOID can sync - no authentication required.
```csharp
[Register("public_leaderboard")]
[Syncable]
[ServerObjectAuth(SOAuth.NONE)]
public class PublicLeaderboardSO : ServerObject { }
```

#### `SOAuth.UNIQUE`
SOID suffix must match the user ID from auth token.
```csharp
[Register("player")]
[Syncable]
[ServerObjectAuth(SOAuth.UNIQUE)]
public class PlayerSO : ServerObject 
{
    // Only user "alice" can sync to SOID "player/alice"
}
```

#### `SOAuth.OWN`
The first user to sync becomes the owner; only they can access.
```csharp
[Register("private_match")]
[ServerObjectAuth(SOAuth.OWN)]
public class PrivateMatchSO : ServerObject { }
```

#### `SOAuth.DELAYED_OWN`
Unauthenticated users can access, but once they log in, they become the owner.
```csharp
[Register("player")]
[ServerObjectAuth(SOAuth.DELAYED_OWN)]
public class PlayerSO : ServerObject 
{
    // Guest plays, then logs in and "owns" their progress
}
```

#### `SOAuth.RESTRICTED`
Only authenticated users can connect.
```csharp
[Register("premium_content")]
[ServerObjectAuth(SOAuth.RESTRICTED)]
public class PremiumContentSO : ServerObject { }
```

#### `SOAuth.ID_IS_GROUP`
Users must be in the group matching the SOID suffix.
```csharp
[Register("guild")]
[ServerObjectAuth(SOAuth.ID_IS_GROUP)]
public class GuildSO : ServerObject 
{
    // SOID "guild/warriors" requires user to be in "warriors" group
}
```

**With Groups**:
```csharp
[ServerObjectAuth(SOAuth.RESTRICTED, "admin", "moderator")]
public class AdminPanelSO : ServerObject 
{
    // User must be authenticated AND in "admin" or "moderator" group
}
```

---

## Message Handler Attributes

### `[FromClient]`

**Purpose**: Allows clients to send this message type to the ServerObject.

**Required**: YES for any client-originated message

**Default**: Handlers are server-only unless marked with `[FromClient]`

**Security**: **ALWAYS VALIDATE** inputs from `[FromClient]` messages - never trust client data.

**Examples**:
```csharp
public class Move : ServerObjectMessage
{
    public Vector3 Direction { get; set; }
}

[FromClient]  // Client can send this
private void Handler(Move message)
{
    // VALIDATE INPUT - never trust client!
    if (message.Direction.magnitude > 1f)
    {
        Logger.Warning($"Invalid move magnitude: {message.Direction.magnitude}");
        return;
    }
    
    // Now safe to process
    this.position += message.Direction * moveSpeed;
}

// Server-only handler (no [FromClient])
public class ServerTick : ServerObjectMessage { }

private void Handler(ServerTick message)
{
    // Only server can send this - no validation needed
    this.UpdateGameLogic();
}
```

**Common Validation Patterns**:
```csharp
[FromClient]
private void Handler(AttackEnemy message)
{
    // Validate target exists
    if (!IsValidTarget(message.TargetId))
        return;

    // Validate range
    if (Vector3.Distance(this.position, message.TargetPosition) > attackRange)
        return;

    // Validate cooldown
    if (Time.Now - lastAttackTime < attackCooldown)
        return;

    // Now process attack
    ProcessAttack(message.TargetId);
}
```

### Testing Considerations

Handlers decorated with `[FromClient]` can be invoked directly from test code using `Syncer.Send()`:

```csharp
// Without [FromClient]: Test cannot send this message
private void Handler(RecordDebt msg) { ... }  // ❌ Test fails

// With [FromClient]: Test can send this message
[FromClient]
private void Handler(RecordDebt msg) { ... }  // ✅ Test succeeds
```

**When to add `[FromClient]` for testing:**
- Messages that integration tests need to send directly (e.g., `RecordDebt`, `CardAcquired`)
- Messages with specific test data (e.g., `SpinResult` with predetermined `CardId`)
- Simulating server responses when other ServerObjects don't exist in the test

**Security Note**: Only add `[FromClient]` to handlers that are already safe for client invocation, or are needed specifically for testing. Document why tests need direct access.

**Example - Test-Only `[FromClient]`:**
```csharp
// In DebtLedgerSO.cs
[FromClient]  // Allow tests to send this message directly
private void Handler(RecordDebt message)
{
    var entry = new DebtEntry { ... };
    allDebts.Add(entry);
    // Normally this would only be sent from TradeOfferSO during rollback failure
    // But tests need to send it directly to test debt resolution flows
}

// In integration test
player1Syncer.Send(DebtLedgerSO.MainSoid, new DebtLedgerSO.RecordDebt
{
    Debtor = player1Id,
    Creditor = player2Id,
    OwedCards = new List<string> { "rare_griffin" },
    Reason = "Test debt for event-driven resolution"
});
```

**See also**: [Testing Guide - Sending Messages from Tests](../guides/TESTING_GUIDE.md#sending-messages-from-tests) for detailed patterns and best practices.

---

### `[ClientSession]`

**Purpose**: Marks a handler as a session-specific message (related to client connection lifecycle).

**Required**: NO

**Use Cases**:
- Connection establishment
- Authentication flows
- Session cleanup

**Difference from `[FromClient]`**:
- `[FromClient]` - Regular game messages
- `[ClientSession]` - Connection/session management messages

**Example**:
```csharp
public class Authenticate : ServerObjectMessage
{
    public string Token { get; set; }
}

[ClientSession]  // This is a session lifecycle message
private void Handler(Authenticate message)
{
    // Validate auth token
    if (ValidateToken(message.Token))
    {
        this.authenticated = true;
    }
}
```

---

### `[MessageHook(HookSecurity security, bool isClientPredictable = false, bool useInputSOs = false)]`

**Purpose**: Pre-processes messages to inject non-deterministic data (random numbers, timestamps) or access other SOs.

**Required**: NO (only for non-deterministic operations)

**Why Hooks Exist**: 
ServerObject handlers must be deterministic (same input → same output). Non-deterministic operations (random, time-based, accessing other SOs) must happen in hooks **before** the handler runs.

**Parameters**:

#### `HookSecurity security`

**`HookSecurity.SHARED_WITH_CLIENT`** (Most Common)
- Hook output is visible to all synced clients
- Use for: dice rolls, public random events, timestamps

```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void CoinFlipHook(FlipResult msg)
{
    var rand = new Random();
    msg.IsHeads = rand.Next(2) == 0;  // Everyone sees same result
}
```

**`HookSecurity.SERVER_SECRET`**
- Hook output only visible to sending client and server
- Use for: auth tokens, sensitive data, secrets

```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
public static void AuthHook(AuthMessage msg)
{
    // Inject secret - other clients won't see this
    msg.ServerSecret = GenerateSecret();
}
```

#### `bool isClientPredictable = false`

When `true`, the client can run the same hook code locally for instant feedback.

**Use Cases**:
- Movement (immediate position update)
- Attacks (instant animation)
- UI feedback (responsive interactions)

**How it Works**:
1. Client sends message
2. Client runs hook + handler locally (prediction)
3. Client updates UI immediately
4. Server processes message
5. Server result overrides client prediction

```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, isClientPredictable: true)]
public static void MoveHook(Move msg)
{
    msg.Timestamp = DateTime.UtcNow;  // Time is predictable enough
}

[FromClient]
private void Handler(Move message)
{
    this.position += message.Direction;
    // Client sees this instantly, server authoritative result arrives later
}
```

#### `bool useInputSOs = false`

When `true`, the hook can read (but not modify) other ServerObjects for context.

**Performance**: Accessing input SOs has a cost. Only enable when necessary.

**Use Cases**:
- Need data from another SO to process message
- Validation requires checking related state

```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, useInputSOs: true)]
public static void AttackHook(Attack msg, HookContext ctx)
{
    // Can read target SO to check if it's attackable
    var targetSO = ctx.GetSO<EnemySO>(msg.TargetId);
    msg.TargetWasValid = targetSO != null && !targetSO.IsDead;
}
```

**Full Example**:
```csharp
public class RollDice : ServerObjectMessage
{
    public int Result { get; set; }
}

// Hook injects random number (non-deterministic)
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RollDiceHook(RollDice msg)
{
    var rand = new Random();
    msg.Result = rand.Next(1, 7);  // 1-6
}

// Handler uses the result (deterministic)
[FromClient]
private void Handler(RollDice message)
{
    // Result was set by hook - handler just processes it
    this.score += message.Result;
}
```

#### Using `IHookContext` for Deterministic Time and SO Access

When your hook needs access to deterministic time or other ServerObjects, use the `IHookContext` parameter:

**IHookContext Properties**:
- `TimeService` - Provides deterministic `UtcNow` for unit tests
- `GetSO<T>(SOID)` - Access other ServerObjects (requires `useInputSOs: true`)
- `Env` - Server environment information
- `Self` - The target ServerObject (WARNING: may be null in hooks)
- `Logger` - Logging interface

**Deterministic Timestamp Example**:
```csharp
public class RecordDebt : ServerObjectMessage
{
    public string DebtId { get; set; }
    public DateTime RecordedAt { get; set; }
    public SOID<PlayerSO> Debtor { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RecordDebtHook(RecordDebt msg, IHookContext context)
{
    // Use TimeService for deterministic time (not DateTime.UtcNow!)
    msg.RecordedAt = context.TimeService.UtcNow;

    // Generate unique ID using deterministic timestamp
    if (string.IsNullOrEmpty(msg.DebtId))
    {
        var timestamp = context.TimeService.UtcNow.Ticks;
        msg.DebtId = $"debt_{msg.Debtor.Suffix}_{timestamp}";
    }
}
```

**Accessing Other SOs Example**:
```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, useInputSOs: true)]
public static void ValidateTradeHook(InitiateTrade msg, IHookContext context)
{
    // Access player's inventory SO to validate they have the items
    var playerSO = context.GetSO<PlayerSO>(msg.PlayerId);
    msg.HasRequiredItems = playerSO.inventory.Contains(msg.ItemId);
}
```

#### Common Pitfalls and Solutions

**❌ WRONG - Using DateTime.UtcNow in handler**:
```csharp
private void Handler(RecordDebt message)
{
    var timestamp = DateTime.UtcNow;  // ❌ Non-deterministic!
    // This will cause NonDeterministicHandlerException in unit tests
}
```

**✅ CORRECT - Inject timestamp via hook**:
```csharp
public class RecordDebt : ServerObjectMessage
{
    public DateTime RecordedAt { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RecordDebtHook(RecordDebt msg, IHookContext context)
{
    msg.RecordedAt = context.TimeService.UtcNow;  // ✅ Deterministic
}

private void Handler(RecordDebt message)
{
    var timestamp = message.RecordedAt;  // ✅ Use hook-injected value
}
```

**❌ WRONG - Using Guid.NewGuid() in handler**:
```csharp
private void Handler(CreateItem message)
{
    var itemId = Guid.NewGuid().ToString();  // ❌ Non-deterministic!
}
```

**✅ CORRECT - Inject GUID via hook**:
```csharp
public class CreateItem : ServerObjectMessage
{
    public string ItemId { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void CreateItemHook(CreateItem msg, IHookContext context)
{
    if (string.IsNullOrEmpty(msg.ItemId))
    {
        msg.ItemId = Guid.NewGuid().ToString();  // ✅ Hook can be non-deterministic
    }
}
```

**❌ WRONG - Trying to access target SO in hook**:
```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, useInputSOs: true)]
public static void MyHook(MyMessage msg, IHookContext context)
{
    var mySO = context.GetSO(MySO.MainSoid);  // ❌ Cannot access target SO!
    msg.Count = mySO.items.Count;  // Will throw exception
}
```

**✅ CORRECT - Use message data or access different SOs**:
```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void MyHook(MyMessage msg, IHookContext context)
{
    // Generate ID without accessing target SO
    var timestamp = context.TimeService.UtcNow.Ticks;
    msg.ItemId = $"item_{msg.UserId.Suffix}_{timestamp}";  // ✅ Use message properties
}

// OR access a DIFFERENT SO if needed:
[MessageHook(HookSecurity.SHARED_WITH_CLIENT, useInputSOs: true)]
public static void MyHook(MyMessage msg, IHookContext context)
{
    var playerSO = context.GetSO<PlayerSO>(msg.PlayerId);  // ✅ Access other SOs
    msg.PlayerLevel = playerSO.level;
}
```

**❌ WRONG - Using HookSecurity.SERVER_SECRET in unit tests**:
```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]  // ❌ Not accessible from SOUnitTester
public static void MyHook(MyMessage msg, IHookContext context)
{
    msg.Timestamp = context.TimeService.UtcNow;
}
```

**✅ CORRECT - Use SHARED_WITH_CLIENT for unit-testable hooks**:
```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]  // ✅ Unit tests can access
public static void MyHook(MyMessage msg, IHookContext context)
{
    msg.Timestamp = context.TimeService.UtcNow;
}
```

#### Hook Execution Rules

1. **Hooks run BEFORE handlers** - Message is modified by hook, then passed to handler
2. **Hooks must be static** - Cannot access instance state
3. **Hooks cannot access target SO** - Only other SOs via `useInputSOs`
4. **One hook per message type** - Cannot chain multiple hooks
5. **Hooks should be fast** - They run on every message

#### When to Use Hooks vs Handlers

**Use Hooks For**:
- Generating random numbers (dice rolls, loot drops)
- Injecting timestamps (creation time, last modified)
- Reading other SOs for validation
- Generating unique IDs (GUIDs, counters)

**Use Handlers For**:
- All game logic
- State modifications
- Sending messages to other SOs
- All deterministic operations

---

## Field Attributes

### `[DataStoreIgnore]`

**Purpose**: Excludes a field from DataStore synchronization.

**Required**: NO (all public fields sync by default in `[Syncable]` SOs)

**When to Use**:
- Complex internal state (engines, AI, rules systems)
- Computed values managed by `ISetVariablesInDataStore`
- Non-serializable objects
- Performance optimization (don't sync large internal data)

**Example: Internal State**:
```csharp
[Syncable]
[DataStorePath("sync.space_players")]
[Register("space_player")]
public class SpacePlayerSO : ServerObject, ISetVariablesInDataStore
{
    // NOT synced - internal game engine
    [DataStoreIgnore]
    public EconomyEngine myEcon;

    // NOT synced - derived value
    [DataStoreIgnore]
    private bool variablesInitialized;

    // Custom sync via ISetVariablesInDataStore
    public void SetVariables(IDataStore datastore, string basePath)
    {
        // Manually sync computed values from myEcon
        var vars = this.myEcon.GetCurrentValues();
        foreach (var v in vars)
        {
            datastore.Set($"{basePath}.{v.Key}", v.Value);
        }
    }
}
```

**Pattern: Internal vs Synced State**:
```csharp
[Syncable]
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    // Auto-synced (public)
    public int health;
    public Vector3 position;

    // NOT synced (private)
    private PlayerAI ai;

    // NOT synced (explicitly ignored)
    [DataStoreIgnore]
    public ComplexPhysicsEngine physics;

    // NOT synced (marked)
    [DataStoreIgnore]
    public List<HistoricalEvent> history;  // Too large to sync
}
```

**Use with `ISetVariablesInDataStore`**:

When implementing custom sync logic, mark all internal state with `[DataStoreIgnore]` and manually sync only what clients need:

```csharp
[DataStoreIgnore]
public RulesEngine rules;  // Complex internal state

public void SetVariables(IDataStore datastore, string basePath)
{
    // Sync only computed outputs from rules engine
    datastore.Set($"{basePath}.canMove", this.rules.CanPlayerMove());
    datastore.Set($"{basePath}.score", this.rules.GetCurrentScore());
}
```

---

### `[ExpandData]`
### `[ExpandData(bool recursiveCollection = false, int maxDepth = -1)]`

**Purpose**: Expands nested class/struct fields into individual DataStore paths.

**Required**: NO (default: nested objects stored as single unit)

**When to Use**:
- ViewBindings need access to individual fields
- Want to bind UI to specific properties of nested objects
- Creating reusable ViewBindings (bind to strings, ints, not whole objects)

**Without `[ExpandData]`**:
```csharp
[Syncable]
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    public PlayerStats stats;  // Whole object at sync.players/<id>/stats
}

public class PlayerStats
{
    public int health;
    public int maxHealth;
}

// Client access - only whole object:
var stats = DataStore.Instance.Get<PlayerStats>("sync.players/player_123/stats");
```

**With `[ExpandData]`**:
```csharp
[Syncable]
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    [ExpandData]  // Expand fields individually
    public PlayerStats stats;
}

public class PlayerStats
{
    public int health;     // sync.players/<id>/stats/health
    public int maxHealth;  // sync.players/<id>/stats/maxHealth
}

// Client access - individual fields:
var health = DataStore.Instance.Get<int>("sync.players/player_123/stats/health");
var maxHealth = DataStore.Instance.Get<int>("sync.players/player_123/stats/maxHealth");
```

**Reusable ViewBindings**:
```csharp
// Generic health bar can bind to ANY expanded health field
public class HealthBarVB : MonoBehaviour
{
    public DataPath currentHealth;  // sync.players/player_123/stats/health
    public DataPath maxHealth;      // sync.players/player_123/stats/maxHealth
    
    private void UpdateBar()
    {
        var current = props.Get<int>(currentHealth);
        var max = props.Get<int>(maxHealth);
        healthBar.fillAmount = (float)current / max;
    }
}
```

**Recursive Collections**:
```csharp
[ExpandData(recursiveCollection: true, maxDepth: 3)]
public List<InventoryItem> inventory;

public class InventoryItem
{
    public string name;
    public int quantity;
    // Each item's fields are expanded: sync.players/<id>/inventory/<item_id>/name
}
```

**Performance Consideration**:
- Expanding deep hierarchies increases DataStore size
- Use `maxDepth` to limit recursion
- Only expand what ViewBindings actually need

---

### `[DataStoreIgnore]`

**Purpose**: Excludes a field from DataStore synchronization.

**Required**: NO

**When to Use**:
- Sensitive data that shouldn't go to clients
- Transient/cached values
- Internal state not needed for rendering

**Examples**:
```csharp
[Syncable]
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    public string username;       // Synced
    public int score;             // Synced
    
    [DataStoreIgnore]
    public string authToken;      // NOT synced - secret!
    
    [DataStoreIgnore]
    public DateTime lastUpdate;   // Transient - don't sync
    
    [DataStoreIgnore]
    private HashSet<string> cachedData;  // Internal cache
}
```

**MessagePack Note**:
If you want to exclude from both DataStore AND persistence, use both:
```csharp
[DataStoreIgnore]
[MessagePackIgnore]
public string tempValue;
```

---

## Summary Table

| Attribute | Applies To | Required | Purpose |
|-----------|-----------|----------|---------|
| `[Register]` | ServerObject | YES | Registers SO type with GPF |
| `[Syncable]` | ServerObject | NO | Makes SO visible to clients |
| `[DataStorePath]` | ServerObject | NO* | Where data appears in DataStore |
| `[ServerObjectAuth]` | ServerObject | NO | Access control rules |
| `[FromClient]` | Handler | YES** | Allows client to send message |
| `[ClientSession]` | Handler | NO | Session lifecycle message |
| `[MessageHook]` | Static method | NO | Pre-process non-deterministic ops |
| `[ExpandData]` | Field | NO | Expand nested fields in DataStore |
| `[DataStoreIgnore]` | Field | NO | Exclude from DataStore sync |

\* Required if `[Syncable]` is used  
\*\* Required for any client-originated message

---

## Checklist: Creating a New ServerObject

```csharp
// 1. Register the type
[Register("my_object")]

// 2. If clients need to see it
[Syncable]
[DataStorePath("sync.my_objects")]

// 3. Optional: Add auth
[ServerObjectAuth(SOAuth.UNIQUE)]

public class MyObjectSO : ServerObject
{
    // 4. Public fields (synced by default if [Syncable])
    public string name;
    
    // 5. Expand nested objects if needed
    [ExpandData]
    public Stats stats;
    
    // 6. Hide sensitive data
    [DataStoreIgnore]
    public string secret;
    
    // 7. Define messages
    public class DoSomething : ServerObjectMessage 
    { 
        public int Value { get; set; } 
    }
    
    // 8. Add hooks for non-deterministic ops
    [MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
    public static void DoSomethingHook(DoSomething msg)
    {
        msg.RandomValue = new Random().Next();
    }
    
    // 9. Implement handler
    [FromClient]  // If clients can send it
    private void Handler(DoSomething message)
    {
        // VALIDATE if [FromClient]!
        if (message.Value < 0) return;
        
        // Process
        this.name = $"Value: {message.Value}";
    }
}
```

---

When in doubt:
- **Validate** all `[FromClient]` inputs
- Use **`HookSecurity.SHARED_WITH_CLIENT`** unless data is sensitive
- Only **`[ExpandData]`** what ViewBindings need
- Mark **secrets** with `[DataStoreIgnore]`
- Start simple, add attributes as needed
