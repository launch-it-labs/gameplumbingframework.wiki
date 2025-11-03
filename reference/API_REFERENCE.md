# GPF API Reference

Complete API reference organized by use case: Testing, DataStore, and Client/Server operations.

**For Testing:** See the dedicated **[Testing API Reference](TESTING_API_REFERENCE.md)** for complete testing documentation.

**Best Practice:** The recommended way to interact with the DataStore is to write ViewBindings that bind DataStore paths to UI fields. This creates reactive, maintainable UI. See [ViewBindings Guide](../advanced/viewbindings/INDEX.md).

**Source Verification:** All information extracted from actual code with file path citations.

---

## Table of Contents

- **[Testing API Reference](TESTING_API_REFERENCE.md)** - Complete testing guide (ServerObjectTest, SOUnitTester, FieldIs)
- [DataStore API](#datastore-api) - For UI and data access (best practice: use ViewBindings)
- [Client/Server API](#clientserver-api) - For ServerObject communication

---

# Testing API

**→ See [Testing API Reference](TESTING_API_REFERENCE.md) for complete testing documentation.**

APIs primarily used in tests. **Not recommended for production game code** - use ViewBindings instead.

## WaitFor - Testing Only

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/Syncer/Syncer.cs`

**Purpose:** Wait for a ServerObject field to meet a condition. **Used in tests only** to verify state changes.

**Why testing only:** In production, data should always be regarded as ready, and when it's updated, views should get updated automatically via ViewBindings.

```csharp
// Wait for field to meet condition
Task WaitFor(ServerObject so, string fieldname, IFieldOperation operation)
Task WaitFor(ServerObject so, string fieldname, IFieldOperation operation, TimeSpan timeout)
Task WaitFor(ServerObject so, string fieldname, IFieldOperation operation, CancellationToken cancellationToken)
Task WaitFor(ServerObject so, string fieldname, IFieldOperation operation, TimeSpan timeout, CancellationToken cancellationToken)
```

**Test Example:**
```csharp
// Wait for health to drop below 50
await syncer.WaitFor(player, nameof(PlayerSO.health), FieldIs.LessThan(50));

// Wait for state to be READY or IN_GAME
await syncer.WaitFor(player, "state", FieldIs.EqualToItemIn(State.READY, State.IN_GAME));

// Wait with timeout
await syncer.WaitFor(player, "matchId", FieldIs.Initialized(), TimeSpan.FromSeconds(30));
```

## SendWait - Testing Only

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/Syncer/Syncer.cs`

**Purpose:** Send message and wait for SO to process it. **Used in tests only** to ensure sequential execution.

**Why testing only:** In production, use `Send()` (fire-and-forget). UI updates automatically via ViewBindings.

```csharp
// Send message and wait for SO to process it
Task SendWait(ServerObject so, ServerObjectMessage message)
Task SendWait(SOID soID, ServerObjectMessage message)
```

**Test Example:**
```csharp
[Category("PlayerTests")]
internal sealed class PlayerTest : ServerObjectTest
{
    public override async Task Run()
    {
        var syncer = this.CreateSyncer("default");
        var playerSOID = SOID.CreateUnique<PlayerSO>();
        var player = await syncer.Sync(playerSOID);

        // Send and wait for processing (tests only!)
        await syncer.SendWait(player, new PlayerSO.Move { Direction = Vector3.forward });

        // Now we can assert the state changed
        Assert.That(player.position.z, Is.GreaterThan(0));
    }
}
```

## SOUnitTester - Unit Testing

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Editor/Testing/SOUnitTester.cs`

**Namespace:** `GPFEditor` ⚠️

**Purpose:** Fast, isolated testing of ServerObject logic without network or framework overhead.

```csharp
using GPFEditor;  // Required for SOUnitTester and test base classes

public static class SOUnitTester<T> where T : ServerObject
{
    // Create a new SO for testing (generates random SOID suffix)
    public static SOUnitTester<T> Create(string suffixOverride = null);

    // Access the SO being tested
    public T so { get; }

    // Send message as if from client
    public Task<SentMessages> ClientSend(ServerObjectMessage message);

    // Send message as if from another SO
    public Task<SentMessages> ServerSend(SOID source, ServerObjectMessage message);

    // Send message with full control (including source and delay)
    public Task<SentMessages> TrustedSend(SOID source, ServerObjectMessage message, float delay = 0);
}
```

**Note:** For singleton ServerObjects with a fixed SOID, do NOT pass the SOID to `Create()`. Pass a string suffix override instead:

```csharp
// ❌ WRONG - Cannot pass SOID to Create()
var probe = SOUnitTester<TradePileSO>.Create(TradePileSO.MainSoid);

// ✅ CORRECT - Pass string suffix or use default
var probe = SOUnitTester<TradePileSO>.Create("main");  // Custom suffix
var probe = SOUnitTester<TradePileSO>.Create();        // Random suffix
```

**Example:**
```csharp
[TestFixture]
[Category("HelloWorld")]
internal sealed class HelloWorldSOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<HelloSO>.Create();

        // Simulate client message
        _ = await probe.ClientSend(new HelloSO.MyNameIs { name = "World" });

        // Assert state changed
        Assert.That(probe.so.greeting, Is.EqualTo("Hello World"));
    }
}
```

## ServerObjectTest - Integration Testing

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Editor/Testing/ServerObjectTest.cs`

**Namespace:** `GPFEditor` ⚠️

**Purpose:** Test ServerObjects with full framework (syncer, DataStore, networking simulation).

```csharp
using GPFEditor;  // Required for ServerObjectTest base class

public abstract class ServerObjectTest
{
    // Implement this with your test logic
    public abstract Task Run();

    // Create a syncer for testing
    protected Syncer CreateSyncer(string userId);

    // Logging methods for test output
    protected void LogDebug(string text);   // Verbose logging
    protected void LogInfo(string text);    // Standard logging
}
```

**Note:** There is no `this.Log()` method. Use `this.LogDebug()` or `this.LogInfo()` instead.

**Example:**
```csharp
[Category("HelloWorld")]
internal sealed class HelloWorldTest : ServerObjectTest
{
    public override async Task Run()
    {
        var syncer = this.CreateSyncer("default");
        var helloSOID = SOID.CreateUnique<HelloSO>();
        var helloSO = await syncer.Sync(helloSOID);

        // Test with full framework
        await syncer.SendWait(helloSO, new HelloSO.MyNameIs { name = "World" });

        Assert.That(helloSO.greeting, Is.EqualTo("Hello World"));
    }
}
```

## FieldIs - Test Assertions

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/Syncer/FieldOperations.cs`

**Purpose:** Field condition helpers for `WaitFor()` in tests.

```csharp
public static class FieldIs
{
    public static IFieldOperation Equal<T>(T value);           // Field equals value
    public static IFieldOperation NotEqual<T>(T value);        // Field not equal to value
    public static IFieldOperation Initialized();               // Field is not null/default
    public static IFieldOperation WithCount(int count);        // Collection has count
    public static IFieldOperation EqualToItemIn<T>(params T[] values);  // Field equals one of the values
}
```

**Common Mistakes:**
```csharp
// ❌ WRONG - These methods don't exist
await syncer.WaitFor(player, "score", FieldIs.GreaterThan(100));
await syncer.WaitFor(player, "score", FieldIs.LessThan(50));
await syncer.WaitFor(player, "cards", FieldIs.Count(5));
await syncer.WaitFor(player, "score", FieldIs.GreaterThanOrEqual(50));

// ✅ CORRECT - Use these instead
await syncer.WaitFor(player, "score", FieldIs.Equal(100));
await syncer.WaitFor(player, "cards", FieldIs.WithCount(5));
await syncer.WaitFor(player, "state", FieldIs.EqualToItemIn(State.READY, State.ACTIVE));
await syncer.WaitFor(player, "matchId", FieldIs.Initialized());
```

---

# DataStore API

**Best Practice:** Use ViewBindings to bind DataStore paths to UI fields rather than programmatic Get/Set. This creates reactive UI that updates automatically.

For app/game development, **bind data to UI** using ViewBindings. Only use programmatic access for special cases.

See [ViewBindings Guide](../advanced/viewbindings/INDEX.md) for recommended patterns.

## DataStore Class

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/DataStore/DataStore.cs`

Client-side global data store where all ServerObject state is synchronized.

### Getting the DataStore

```csharp
// Global instance
DataStore.Instance

// Get specific DataStore by name
bool DataStore.TryGetDataStore(string name, out DataStore dataStore)

// List available DataStores
string[] DataStore.GetAvailableDataStores()
```

### Reading Values

**Note:** For UI, prefer ViewBindings over Get().

```csharp
// Get single value
T Get<T>(string path)

// Get with default if not found
T Get<T>(string path, T defaultValue)

// Check if path exists
bool Has(string path)
```

**Example (consider using ViewBinding instead):**
```csharp
var score = DataStore.Instance.Get<int>("sync.players/alice/score");
var username = DataStore.Instance.Get<string>("sync.players/alice/username", "Anonymous");
```

### Setting Values (Local Only)

**Note:** You cannot set synced ServerObject data. Use this for local UI state only.

```csharp
// Set local value (doesn't sync to server)
void Set(string path, object value)
```

**Example:**
```csharp
// Local UI state (not synced to server)
DataStore.Instance.Set("local.ui.selectedPlayer", "alice");
DataStore.Instance.Set("local.ui.showMenu", true);
```

### Listening to Changes

**Best Practice:** Use ViewBindings instead of manual listeners for UI updates.

```csharp
// Listen with no parameters (called on any change)
void AddListener(string path, Action callback)

// Listen with new value
void AddListener<T>(string path, Action<T> callback)

// Listen with old and new values
void AddListener<T>(string path, Action<T, T> callback)

// Remove listener
void RemoveListener(string path, Action callback)
void RemoveListener<T>(string path, Action<T> callback)
void RemoveListener<T>(string path, Action<T, T> callback)
```

**Example (ViewBindings are better):**
```csharp
// Manual listener (consider ViewBinding instead)
DataStore.Instance.AddListener<int>("sync.players/alice/score", (newScore) =>
{
    Debug.Log($"New score: {newScore}");
    scoreText.text = newScore.ToString();
});
```

### Collections with Element IDs

```csharp
// Get element IDs from expanded collection
string[] GetElementIds(string path)
```

**Example:**
```csharp
var playerIds = DataStore.Instance.GetElementIds("sync.players");

foreach (var id in playerIds)
{
    var username = DataStore.Instance.Get<string>($"sync.players/{id}/username");
    Debug.Log($"Player {id}: {username}");
}
```

## Props - Scoped DataStore Access

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/View/Props.cs`

**Purpose:** Provide component-local views of the DataStore with custom path mappings. Essential for reusable ViewBindings.

**Best Practice:** Always use Props in ViewBindings for reusability and proper scoping.

See [DATASTORE_SYNC.md - Props](../guides/DATASTORE_SYNC.md#props-scoped-datastore-access) for complete documentation.

```csharp
public class Props
{
    // Create Props with path mappings
    public Props(Dictionary<string, string> mappings);

    // Create Props with base path
    public Props(string basePath);

    // Inject props from parent hierarchy
    public static void Inject(IPropReceiver receiver);

    // Get value through props mapping
    public T Get<T>(DataPath path);

    // Add listener through props mapping
    public void AddListener<T>(DataPath path, Action<T> callback);

    // Get element IDs through props mapping
    public string[] GetElementIds(DataPath path);
}
```

**Example:**
```csharp
public class ExampleTextVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath variable;  // Set in Inspector

    private void Awake()
    {
        Props.Inject(this);  // Gets props from parent
        this.props.AddListener<string>(this.variable, this.Listener);
    }

    private void Listener(string text)
    {
        GetComponent<Text>().text = text;
    }
}
```

---

# Client/Server API

APIs for client-server communication and ServerObject development.

## Syncer Class

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/Syncer/Syncer.cs`

Client interface for accessing and messaging ServerObjects.

### Creating a Syncer

```csharp
// Default configuration
var syncer = Syncer.CreateSyncer();

// Custom configuration
var syncer = Syncer.CreateSyncer(new SyncerConfigs {
    DataStore = myDataStore,
    SimulateBackend = true,  // Use MockCloud
    UriProvider = myUriProvider
});

// For testing (with simulated time)
var syncer = Syncer.CreateTestSyncer(dataStore, timeService, mockCloud, versions, enableLogging);
```

### Syncing to ServerObjects

```csharp
// Get reference to SO (creates if doesn't exist)
Task<T> Sync<T>(SOID<T> soid) where T : ServerObject

// Pre-load SO data before Sync() call
void PreSync(params SOID[] soIDs)

// Stop syncing (client no longer receives updates)
void UnSync(SOID soID)
void UnSync(ServerObject so)
```

**Example:**
```csharp
var playerSOID = SOID.CreateUnique<PlayerSO>();
var player = await syncer.Sync(playerSOID);

// Later, stop syncing
syncer.UnSync(player);
```

### Sending Messages

**Production code:** Use `Send()` (fire-and-forget). UI updates via ViewBindings.

```csharp
// Send message (fire-and-forget)
void Send(ServerObject so, ServerObjectMessage message)
void Send(SOID soID, ServerObjectMessage message)
```

**Example:**
```csharp
// Production code
syncer.Send(player, new PlayerSO.Move { Direction = Vector3.forward });

// UI updates automatically via ViewBindings
```

### Syncer State

```csharp
// Current connection state
enum State { CONNECTING, RECONNECTING, CONNECTED, CLOSED, PAUSED }
State state { get; }

// Current auth state
enum AuthState { NONE, AVAILABLE, AUTHENTICATING, AUTHENTICATED, ERROR }
AuthState authState { get; }

// Version compatibility state
enum VersionState { UNKNOWN, MATCH, MISMATCH }
VersionState versionState { get; }

// State change events
event Action<State> OnStateChanged
event Action<AuthState> OnAuthStateChanged
event Action<VersionState> OnVersionStateChanged
```

### DataStore Paths

Syncer writes state to DataStore at these paths:

```csharp
"syncer.state"          // Syncer.State
"syncer.auth_state"     // Syncer.AuthState
"syncer.version_state"  // Syncer.VersionState
```

## SOID<T> Class

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Shared/SOID/SOID.cs`

Typed ServerObject identifier.

### Creating SOIDs

```csharp
// Create unique SOID (uses Guid)
SOID<PlayerSO> soid = SOID.CreateUnique<PlayerSO>();
// Result: "player/a1b2c3d4-..."

// Create named SOID
SOID<PlayerSO> soid = new SOID<PlayerSO>("alice");
// Result: "player/alice"

// Singleton pattern
public static readonly SOID<MatchmakerSO> MainSoid = new SOID<MatchmakerSO>("main");
// Result: "matchmaker/main"
```

### ⚠️ Type Safety Warning

**Always use typed `SOID<T>` when referencing ServerObjects. Never use `string` as a substitute.**

This is a common mistake that causes compilation errors:

```csharp
// ✅ CORRECT - Use SOID<T> for ServerObject references
public class InitiateTrade : ServerObjectMessage
{
    public SOID<TradeOfferSO> TradeId { get; set; }
}

public Dictionary<SOID<TradeSO>, TradeData> activeTrades;

// ❌ WRONG - Using string will cause "Cannot implicitly convert" errors
public class InitiateTrade : ServerObjectMessage
{
    public string TradeId { get; set; }  // Compile error when assigned a SOID!
}

public Dictionary<string, TradeData> activeTrades;  // Loses type safety
```

**When to use each type:**
- **`SOID<T>`:** When referencing a specific ServerObject instance (99% of cases)
- **`string`:** Only for non-SOID data like player names, card IDs, or other string identifiers

**Common error:** "Cannot implicitly convert type 'GPF.ServerObjects.SOID' to 'string'"
- **Cause:** Using `string` type for a field that receives a `SOID<T>` value
- **Fix:** Change the field type from `string` to `SOID<T>` where T is the ServerObject type

### Format

```
prefix/suffix
```

- **Prefix:** From `[Register("prefix")]` attribute on SO class
- **Suffix:** Instance identifier (Guid or custom string)
- **Max length:** 512 characters total

### Properties

```csharp
bool IsValid { get; }       // True if SOID is valid
string ToString()           // Returns "prefix/suffix"
IdSuffix Suffix { get; }    // Access the suffix part
```

## IdSuffix Struct

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Shared/SOID/IdSuffix.cs`

The suffix part of a SOID. Used for creating SOIDs with specific suffixes or extracting suffix from existing SOIDs.

### Creating IdSuffix

```csharp
// Generate unique suffix (Guid-based)
IdSuffix suffix = IdSuffix.GenerateUnique();

// From string
IdSuffix suffix = new IdSuffix("player_123");

// Extract from SOID
SOID<PlayerSO> soid = new SOID<PlayerSO>("alice");
IdSuffix suffix = soid.Suffix;  // "alice"
```

### Using IdSuffix

```csharp
// Pattern: Share suffix across related SOs
public class AccountSO : ServerObject
{
    public SOID<ProfileSO> profileSOID;
    public SOID<InventorySO> inventorySOID;

    private void Handler(Initialize message)
    {
        // Generate one unique suffix for both SOs
        var suffix = IdSuffix.GenerateUnique();

        // Use same suffix for related SOs (ensures matching IDs)
        this.profileSOID = new SOID<ProfileSO>(suffix);
        this.inventorySOID = new SOID<InventorySO>(suffix);
        // Now both have same suffix but different prefixes!
    }
}
```

## ServerObject Class

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Shared/ServerObject.cs`

Base class for all ServerObjects. Extend this to create your game logic.

### Properties

```csharp
public SOID Id { get; }                  // SO's unique identifier
protected IGPFLogger Logger { get; }     // Logging interface
```

**Note:** `UpdateOrder` and `RemainingHops` are internal implementation details not relevant to users.

### Lifecycle Hooks

Override these to customize behavior:

```csharp
// Called when SO is first created
public virtual void Init(InitContext context) { }

// Called before any message handler
protected virtual void PreMessage(ServerObjectMessage message) { }
protected virtual async Task PreMessageAsync(ServerObjectMessage message) { }

// Called after any message handler
protected virtual void PostMessage(ServerObjectMessage message) { }
protected virtual async Task PostMessageAsync(ServerObjectMessage message) { }

// Called when handler throws exception
protected virtual void OnMessageException(ServerObjectMessage message, Exception exception) { }
```

### Sending Messages

```csharp
// Send to another SO
protected void Send(SOID soid, ServerObjectMessage message, float delaySeconds = 0)

// Send to MessageDest (SO or client)
protected void Send(MessageDest dest, ServerObjectMessage message, float delaySeconds = 0)
```

**Example:**
```csharp
// Send immediately
this.Send(targetSOID, new Attack { Damage = 10 });

// Send after 5 seconds (cooldowns, delayed actions)
this.Send(this.Id, new DelayedAction(), delaySeconds: 5.0f);

// Send to singleton SO
this.Send(LeaderboardSO.MainSoid, new UpdateScore { Score = 100 });
```

## InitContext Class

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Shared/ServerObject.cs`

Context provided to `Init()` method.

### Properties

```csharp
public class InitContext
{
    public ITimeService timeService { get; }  // Deterministic time
}
```

### ITimeService Interface

```csharp
public interface ITimeService
{
    DateTime Now { get; }  // Current deterministic timestamp
}
```

### Usage

```csharp
public override void Init(InitContext context)
{
    // Get deterministic timestamp during initialization
    this.createdAt = context.timeService.Now;

    // Use for initializing time-based state
    this.lastUpdateTime = context.timeService.Now;
    this.nextScheduledEvent = context.timeService.Now.AddMinutes(5);
}
```

**Why deterministic:** All server nodes must initialize with same timestamp for consistency.

## ServerObject.Logger Property

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Shared/ServerObject.cs`

### IGPFLogger Interface

```csharp
public interface IGPFLogger
{
    void Trace(string message);
    void Debug(string message);
    void Info(string message);
    void Warn(string message);
    void Error(string message);
    void Error(Exception ex, string message);
}
```

### Usage

```csharp
public override void Init(InitContext context)
{
    this.Logger.Info($"Initializing {this.Id}");

    try
    {
        // Complex initialization...
    }
    catch (Exception ex)
    {
        this.Logger.Error(ex, "Failed to initialize");
        throw;
    }
}

[FromClient]
private void Handler(PlayerAction msg)
{
    this.Logger.Debug($"Processing action: {msg.ActionType}");

    if (!IsValid(msg))
    {
        this.Logger.Warn($"Invalid action from {msg.Source.GetSOID()}");
        return;
    }

    // Process valid action...
}
```

---

## Deployment Configuration

**Note:** Users deploy servers through Unity UI (`GPF → Stack Manager`). Environment variables are for contributors.

### Unity Deploy Settings

When deploying through Unity, these settings are available:

#### Basic Settings:
- **Region** - AWS region (choose closest to your users)
- **Stack Name** - Unique identifier for this deployment
- **Use DNS** - Whether to use a custom domain (requires domain + certificate setup)

#### Advanced Settings:
- **vCPU** - CPU allocation: 0.25, 0.5, 1, 2, or 4
  - Higher = more throughput
  - Start with 0.5, increase under load

- **Memory** - RAM allocation (must be compatible with vCPU)
  - Start with 1GB

- **Clearable** - Whether users can easily clear state
  - **Dev/Test:** true (allows easy reset)
  - **Production:** false (protects player data)

- **Enable REST** - Allow public traffic to REST endpoints
  - Only enable if you've built REST endpoints in ServerObjects

- **Enable QUIC** - Enable QUIC protocol
  - **Note:** Unity does not support QUIC
  - Only use with .NET Core clients

- **Clear storage on deploy** - Wipe data when redeploying
  - **Dev/Test:** true (clean slate for testing)
  - **Production:** false (preserves player data)

- **Send Exceptions to client** - Send exception details to clients
  - **Dev/Test:** true (helpful for debugging)
  - **Production:** false (security risk - leaks server details)

- **Server Log Level** - Logging verbosity (TRACE, DEBUG, INFO, WARN, ERROR)
  - **Dev:** DEBUG or TRACE
  - **Production:** WARN or ERROR

- **Environment Variables** - Custom variables accessible by ServerObjects
  - Use for feature flags, config values

- **Limit Auth Servers** - Configure which auth servers to include

See [DEPLOYMENT_GUIDE.md](../deployment/DEPLOYMENT_GUIDE.md) for complete deployment documentation.

---

## Next Steps

- **[ViewBindings Guide](../advanced/viewbindings/INDEX.md)** - Learn the best practice for DataStore interaction
- **[DataStore Sync](../guides/DATASTORE_SYNC.md)** - Understand how data flows from server to client
- **[Testing Guide](../guides/TESTING_GUIDE.md)** - Write effective tests for your ServerObjects
- **[Deployment Guide](../deployment/DEPLOYMENT_GUIDE.md)** - Deploy to production
