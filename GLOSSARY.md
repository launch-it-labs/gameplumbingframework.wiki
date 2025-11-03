# GPF Glossary

**[Home](README) > [Documentation](README) > Glossary**

This glossary defines key terms and concepts used throughout the Game Plumbing Framework documentation.

---

## Framework Concepts

### Infraless
The architectural philosophy of GPF where infrastructure code (REST APIs, database queries, sync logic, serialization) is eliminated. Developers write only game logic in ServerObjects, and the framework handles all data shuffling automatically. This results in approximately 80% less code compared to traditional client-server architectures.

**Related:** [README: Why Infraless?](README.md#why-infraless), [Why GPF?](WHY_GPF.md)

---

### Data Shuffling Code
Boilerplate infrastructure code that moves data between systems but doesn't implement game logic. In traditional architectures, this includes: REST endpoint definitions, HTTP request construction, JSON serialization/deserialization, database query logic, WebSocket event handling, and manual UI updates. GPF eliminates this category of code entirely.

**Example:** In traditional development, updating a player's score requires ~165 lines across server REST API, client HTTP calls, database queries, and UI refresh logic. In GPF, the same functionality is ~8 lines in a ServerObject handler.

**Related:** [README: The 80% Code Reduction](README.md#-the-80-code-reduction-what-gpf-eliminates)

---

## Core Concepts

### Application State (ServerObject)
The server-authoritative constructs that manage your game's state. In GPF, application state is implemented through ServerObjects (SO), which inherit automatic persistence, synchronization, and networking capabilities from the framework. When learning GPF, focus on how to structure your application state; the technical implementation details come later.

**Technical term:** "ServerObject" or "SO" is the technical class name used in code and advanced documentation. In introductory materials, we refer to these as "application state."

**See ServerObject below for technical details.**

**Related:** [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md), [Quick Start Guide](QUICKSTART.md)

---

### ServerObject (SO)
A server-authoritative construct that manages a portion of the game state. ServerObjects inherit automatic persistence, synchronization, and networking capabilities from the framework. Developers focus on defining state (fields) and behavior (message handlers).

**Example:** A `PlayerSO` that manages individual player state, or a `LeaderboardSO` that manages global leaderboard data.

**Related:** [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md), [Quick Start Guide](QUICKSTART.md)

---

### SOID (ServerObject Identifier)
A unique identifier for a ServerObject instance. SOIDs consist of a type-specific prefix (from `[Register]` attribute) and a suffix that uniquely identifies the instance.

**Format:** `{prefix}/{suffix}`

**Example:** `player/abc123` or `match/xyz789`

**Creation:**
```csharp
// Create unique SOID
var playerSoid = SOID.CreateUnique<PlayerSO>();

// Create deterministic SOID (singleton pattern)
var leaderboardSoid = new SOID<LeaderboardSO>("main");
```

**Type Safety:** Always use the typed `SOID<T>` structure when working with ServerObject references in messages and fields. Never use `string` as a substitute, as this will cause compilation errors and lose type safety.

```csharp
// ✅ CORRECT
public SOID<PlayerSO> playerId;

// ❌ WRONG - causes "Cannot implicitly convert" errors
public string playerId;
```

**Polymorphic SOID Usage:** When a message or field needs to support multiple ServerObject types (e.g., both base and derived types), use the non-generic `SOID`:

```csharp
// Supports both TradeOfferSO and TradeOfferSO_Atomic
public List<SOID> receivedTradeOffers = new List<SOID>();

public class AcceptTrade : ServerObjectMessage
{
    public SOID OfferId { get; set; }  // Untyped for polymorphism
}
```

**Important:** When using `Syncer.Sync()` with untyped SOID in integration tests, you must explicitly cast:

```csharp
var offerId = player.receivedTradeOffers[0];  // Type: SOID (untyped)

// Must cast to typed SOID<T> for Sync()
var tradeOffer = await syncer.Sync<TradeOfferSO>((SOID<TradeOfferSO>)offerId);
```

**Related:** [API Reference](reference/API_REFERENCE.md#soidt-class), [Cheat Sheet: SOID Type Safety](CHEATSHEET.md#-soid-type-safety), [Advanced Patterns: Polymorphic SOID](guides/ARCHITECTURAL_PATTERNS.md#polymorphic-serverobject-messages), [Testing API: SOID Type Polymorphism](reference/TESTING_API_REFERENCE.md#7-soid-type-polymorphism-and-syncersync)

---

### Syncer
The client-side service that manages communication with the server. Syncer handles:
- Syncing to ServerObjects (subscribing to their state)
- Sending messages to ServerObjects
- Managing authentication
- Keeping the local DataStore in sync

**Key Methods:**
- `Sync<T>(SOID<T>)` - Subscribe to a ServerObject
- `SendWait<T>(T so, msg)` - Send message and wait for response
- `Unsync<T>(T so)` - Unsubscribe from a ServerObject

**Related:** [API Reference](reference/API_REFERENCE.md#syncer-class), [DataStore Sync](guides/DATASTORE_SYNC.md)

---

### DataStore
A client-side global data store that mirrors the state of all synced ServerObjects. The DataStore:
- Automatically updates when ServerObject state changes on the server
- Uses dot-notation paths to access nested data
- Notifies ViewBindings when data changes
- Provides type-safe Get/Set operations

**Path Structure:** `{dataStorePath}.{soidSuffix}.{fieldName}`

**Example:**
```csharp
// Get value from DataStore
var score = DataStore.Instance.Get<int>("players.abc123.score");

// Set value in DataStore (typically done by framework)
DataStore.Instance.Set("players.abc123.score", 100);
```

**Related:** [DataStore Sync Mechanics](guides/DATASTORE_SYNC.md)

---

### ViewBindings
UI components that bind Unity GameObjects to data in the DataStore. ViewBindings automatically update the UI when the underlying data changes, eliminating manual synchronization code.

**Provided ViewBindings:**
- `ExampleTextVB` - Display text values
- `ExampleListVB` - Display lists of items
- `ExampleImageVB` - Display images
- `ExampleButtonVB` - Handle button interactions

**Related:** [ViewBindings Guide](advanced/viewbindings/INDEX.md)

---

### Props
A scoping mechanism for ViewBindings that provides a filtered view of the DataStore. Props allow reusable UI components to operate on different data without hardcoding paths.

**Example:**
```csharp
// Parent provides props with base path
var props = new Props("players.abc123");

// Child ViewBinding accesses relative to props
this.props.Get<string>("name");  // Resolves to "players.abc123.name"
```

**Related:** [DataStore Sync: Props](guides/DATASTORE_SYNC.md#props-scoped-datastore-access), [ViewBindings Guide](advanced/viewbindings/INDEX.md#understanding-props)

---

### Fully Simulated Backend (MockCloud)
A simulated server environment that runs entirely within Unity, enabling rapid development and full-stack debugging without deploying to the cloud. The fully simulated backend supports:
- Running application state in Unity's Play Mode
- Setting breakpoints in server code
- Fast iteration (no deployment delays)
- Deterministic testing

**Technical term:** "MockCloud" is the internal technical name used in configuration and advanced documentation. When first learning GPF, you'll simply work with a "fully simulated backend."

**Configuration:** Set `Backend Type` to `Simulated` in `GPF → Project Settings`

**Related:** [Testing Guide](guides/TESTING_GUIDE.md#mockcloud-vs-real-server), [Quick Start Guide](QUICKSTART.md)

---

## Attributes

### `[Register(string prefix)]`
**Applied to:** ServerObject classes

Registers a ServerObject type with a unique string prefix used in SOIDs. This attribute is required for all ServerObjects.

**Example:**
```csharp
[Register("player")]
public class PlayerSO : ServerObject { }
```

**Related:** [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md#registerstring-prefix)

---

### `[Syncable]`
**Applied to:** ServerObject classes

Marks a ServerObject as syncable, allowing clients to subscribe to its state. Syncable ServerObjects have their fields automatically synchronized to the client DataStore.

**Security Note:** Only mark ServerObjects as syncable if clients should see their data. Non-syncable SOs are invisible to clients (even if they know the SOID).

**Example:**
```csharp
[Syncable]
[Register("player")]
public class PlayerSO : ServerObject { }
```

**Related:** [Security Guide: Syncable](guides/SECURITY_GUIDE.md#the-syncable-attribute), [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md#syncable)

---

### `[FromClient]`
**Applied to:** Message handler methods

Marks a message handler as accepting messages from clients. Without this attribute, handlers can only receive messages from other ServerObjects (server-to-server).

**Security Note:** Always validate input from `[FromClient]` handlers to prevent cheating.

**Example:**
```csharp
[FromClient]
private void Handler(UpdateScore msg)
{
    // Validate before updating
    if (msg.Score < 0 || msg.Score > 1000)
        return;

    this.score = msg.Score;
}
```

**Related:** [Security Guide: FromClient](guides/SECURITY_GUIDE.md#the-fromclient-attribute), [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md#fromclient)

---

### `[DataStorePath(string path)]`
**Applied to:** ServerObject classes

Specifies the base path in the DataStore where this ServerObject's fields will be stored. Required for all syncable ServerObjects.

**Example:**
```csharp
[DataStorePath("players")]
[Syncable]
[Register("player")]
public class PlayerSO : ServerObject
{
    public string name;  // Accessible at "players.{soid}.name"
}
```

**Related:** [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md#datastorepathstring-path), [DataStore Sync](guides/DATASTORE_SYNC.md)

---

### `[ExpandData]`
**Applied to:** Nested classes used in ServerObject fields

Marks a nested class so its fields are expanded into the DataStore rather than serialized as a blob. This allows ViewBindings to access individual fields within nested objects.

**Without ExpandData:**
```
players.abc123.stats = "{health:100,mana:50}"  // Opaque blob
```

**With ExpandData:**
```
players.abc123.stats.health = 100
players.abc123.stats.mana = 50
```

**Example:**
```csharp
[ExpandData]
public class PlayerStats
{
    public int health;
    public int mana;
}

public PlayerStats stats = new();
```

**Related:** [DataStore Sync: ExpandData](guides/DATASTORE_SYNC.md#expanddata-deep-dive), [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md#expanddata)

---

### `[MessageHook]`
**Applied to:** Methods in ServerObjects

Marks a method as a MessageHook, which is called before a message handler to provide deterministic values (like random numbers or timestamps). Hooks ensure server-side determinism for replay and consistency.

**Security Modes:**
- `SERVER_SECRET` - Hook runs only on server, client cannot predict values
- `SHARED_WITH_CLIENT` - Hook runs on both server and client for client-side prediction

**Example:**
```csharp
public class RollDice : ServerObjectMessage, IRandomReceiver
{
    public int randomValue { get; set; }
}

[MessageHook(HookSecurity.SERVER_SECRET)]
private void Hook(RollDice msg, HookContext ctx)
{
    msg.randomValue = ctx.Random(1, 7);  // Roll 1-6
}

private void Handler(RollDice msg)
{
    this.lastRoll = msg.randomValue;
}
```

**Related:** [Cheat Sheet: MessageHook](CHEATSHEET.md#deterministic-operations), [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md#messagehookhooksecurity-security-bool-isclientpredictable--false-bool-useinputsos--false)

---

### `[ClientSession]`
**Applied to:** Message handler parameters

Provides authentication context for a client message, including the authenticated user ID (if using authentication).

**Example:**
```csharp
[FromClient]
private void Handler(UpdateProfile msg, ClientSession session)
{
    if (session.AuthContext?.UserId != this.ownerId)
        return;  // Only owner can update

    this.profile = msg.NewProfile;
}
```

**Related:** [Authentication Guide](guides/AUTHENTICATION_GUIDE.md), [Security Guide](guides/SECURITY_GUIDE.md)

---

## Architectural Patterns

### PlayerSO Pattern
A ServerObject that manages per-player state. Each player gets their own PlayerSO instance, typically with a SOID based on their user ID.

**Use Case:** Player inventory, stats, settings, account data

**Related:** [Architectural Patterns: PlayerSO](guides/ARCHITECTURAL_PATTERNS.md#1-playerso-pattern-player-server-object)

---

### Singleton Pattern
A ServerObject with a fixed, deterministic SOID, ensuring only one instance exists globally. Used for global services.

**Use Case:** Matchmaker, global leaderboard, world state

**Example:**
```csharp
[Register("matchmaker")]
public class MatchmakerSO : ServerObject
{
    public static readonly SOID<MatchmakerSO> Instance = new("main");
}
```

**Related:** [Architectural Patterns: Singleton](guides/ARCHITECTURAL_PATTERNS.md#4-singleton-pattern)

---

### View Pattern
A pattern where a private ServerObject (not syncable) sends rate-limited updates to a separate public view ServerObject. Used to optimize bandwidth and hide sensitive data.

**Use Case:** Leaderboards, dashboards, rapidly-updating data

**Related:** [Architectural Patterns: View Pattern](guides/ARCHITECTURAL_PATTERNS.md#2-view-pattern)

---

### Quad Tree Pattern
A spatial partitioning pattern for infinite 2D worlds, where each quad (region) is a separate ServerObject. Players sync only to nearby quads.

**Use Case:** Open-world games, MMOs, spatial games

**Related:** [Architectural Patterns: Quad Tree](guides/ARCHITECTURAL_PATTERNS.md#4-quad-tree-pattern)

---

## Testing Concepts

### SOUnitTester
A test utility for unit testing individual ServerObjects without the full networking stack. Provides a simplified interface for sending messages and asserting state.

**Example:**
```csharp
var probe = SOUnitTester<PlayerSO>.Create();
await probe.ClientSend(new PlayerSO.UpdateName { Name = "Alice" });
Assert.That(probe.so.name, Is.EqualTo("Alice"));
```

**Related:** [Testing Guide: Unit Tests](guides/TESTING_GUIDE.md#tier-1-unit-tests-mockcloud)

---

### ServerObjectUnitTest
A base class for unit tests that test a single ServerObject in isolation using `SOUnitTester`.

**Related:** [Testing Guide](guides/TESTING_GUIDE.md)

---

### ServerObjectTest
A base class for integration tests that test multiple ServerObjects interacting via the full Syncer/networking stack (on MockCloud or real server).

**Related:** [Testing Guide](guides/TESTING_GUIDE.md)

---

## Deployment Concepts

### Stack
A deployed instance of your GPF backend on AWS. Each stack includes:
- Fargate containers running your ServerObjects
- DynamoDB for persistence
- API Gateway for WebSocket connections
- CloudWatch for logs

Stacks are typically created per-branch for isolated testing.

**Related:** [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md)

---

### Deploy Environment (DeployEnv)
An enum specifying where your application is running:
- `DeployEnv.LocalSimulation` - MockCloud in Unity
- `DeployEnv.LocalServer` - Local .NET server
- `DeployEnv.RemoteServer` - AWS deployment

**Related:** [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md)

---

## Common Interfaces

### `ITimeStampReceiver`
Interface for messages that need a timestamp. GPF injects the current server time via MessageHook.

```csharp
public class MyMessage : ServerObjectMessage, ITimeStampReceiver
{
    public DateTime timestamp { get; set; }
}
```

---

### `IRandomReceiver`
Interface for messages that need a random value. GPF injects a deterministic random value via MessageHook.

```csharp
public class MyMessage : ServerObjectMessage, IRandomReceiver
{
    public int randomValue { get; set; }
}
```

**Related:** [Cheat Sheet: Random Numbers](CHEATSHEET.md#deterministic-operations)

---

### `IPropReceiver`
Interface for ViewBindings that receive Props for scoped DataStore access.

```csharp
public class MyViewBinding : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
}
```

---

## Acronyms & Abbreviations

- **SO** - ServerObject
- **SOID** - ServerObject Identifier
- **VB** - ViewBinding
- **GPF** - Game Plumbing Framework
- **AWS** - Amazon Web Services
- **BAAS** - Backend-as-a-Service
- **UI** - User Interface

---

## See Also

- **[Quick Start Guide](QUICKSTART.md)** - Learn by building your first ServerObject
- **[Cheat Sheet](CHEATSHEET.md)** - Quick syntax reference
- **[Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md)** - Common SO design patterns
- **[API Reference](reference/API_REFERENCE.md)** - Complete API documentation
- **[Attribute Reference](reference/ATTRIBUTE_REFERENCE.md)** - All GPF attributes explained

---

**[← Back to Documentation Index](README)**
