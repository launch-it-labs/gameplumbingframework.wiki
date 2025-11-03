# Architectural Patterns for GPF ServerObjects

**[Home](../README) > [Documentation](../README) > Architectural Patterns**

> **Note**: Focus on these patterns when building with GPF. Internal server implementation (AKKA, sharding, etc.) is handled automatically.

---

## What GPF Handles Automatically

Before diving into patterns, understand what GPF handles for you with **zero code required**:

### ✨ Automatic Reconnection (No Code Needed)

**GPF's middleware automatically handles player disconnections and reconnections.** When a player loses connection:

1. **Client auto-reconnects** - Built into GPF networking layer
2. **State persists on server** - ServerObjects remain active during disconnection
3. **State auto-resyncs** - Client receives latest state when reconnected
4. **Zero handler code** - You don't write any disconnection/reconnection logic

**What this means:**
- ✅ No heartbeat messages to implement
- ✅ No disconnection detection code
- ✅ No reconnection handlers
- ✅ No state resync logic
- ✅ Games naturally support async "pick up where you left off" gameplay

**Example:** Turn-based game player disconnects for 2 hours. On reconnect, their game state is exactly as they left it, ready for their next move. **No code required from you.**

**For more details:** See the comprehensive testing in [Connection resilience tests](../../src/unity-gpf-client/Assets/Tests/Editor/) - GPF has 10+ automated tests covering reconnection, message replay, and desync recovery.

### Other Automatic Features

GPF also handles automatically:
- **Persistence** - All ServerObject fields auto-save to Redis/S3
- **Synchronization** - State changes auto-broadcast to subscribed clients
- **UI Updates** - ViewBindings auto-refresh when data changes
- **Scaling** - Horizontal scaling via AKKA.NET actor model
- **Networking** - WebSocket/QUIC with sub-10ms latency

**Bottom line:** Focus on game logic. GPF handles infrastructure.

---

## Core Patterns

### 1. PlayerSO Pattern (Player Server Object)

**Pattern**: Create a dedicated ServerObject per player that handles all input and stores player state.

**When to Use**:
- Every game/app with user input
- When you need per-user state management
- When organizing complex systems with multiple features

**Key Insight**: In complex apps with multiple systems, create a **separate PlayerSO per system/feature** for simplicity.

**Example Structure**:
```
GamePlayerSO         - Main player state (position, health, inventory)
MatchPlayerSO        - Match-specific state (team, ready status)
ChatPlayerSO         - Chat state (channels, muted users)
ShopPlayerSO         - Shopping state (cart, purchase history)
```

**Code Example**:
```csharp
[Register("player")]
[Syncable]
[DataStorePath("sync.players")]
public class GamePlayerSO : ServerObject
{
    public string username;
    public Vector3 position;
    public int health;
    
    public class Move : ServerObjectMessage 
    { 
        public Vector3 Direction { get; set; } 
    }
    
    [FromClient]
    private void Handler(Move message)
    {
        // Validate input
        if (message.Direction.magnitude > 1f)
            return; // Invalid input
            
        this.position += message.Direction;
    }
}
```

**Benefits**:
- Clear ownership (one player = one SO)
- Natural access control ([FromClient] messages)
- Easy to reason about player state
- Scales automatically (each player is independent)

**Common Pattern: PlayerSO → Singleton Communication**

PlayerSOs often need to notify global services (matchmaker, leaderboard, etc.):

```csharp
[Register("player")]
[Syncable]
public class GamePlayerSO : ServerObject
{
    public string username;
    public int score;

    public class UpdateScore : ServerObjectMessage
    {
        public int Points { get; set; }
    }

    [FromClient]
    private void Handler(UpdateScore message)
    {
        // Validate
        if (message.Points < 0) return;

        this.score += message.Points;

        // Notify leaderboard (cross-SO communication)
        this.Send(
            LeaderboardSO.MainSoid,  // Singleton SO
            new LeaderboardSO.SendScore {
                PlayerName = this.username,
                Score = this.score
            }
        );
    }
}
```

**Best Practices:**
- Use constants for delays: `public const float DELAY_TIME = 5.0f;`
- **Always validate `[FromClient]` messages** - This is only necessary for handlers marked `[FromClient]` since they allow messages from the outside world. Other handlers process trusted server-to-server messages that cannot be intercepted, so validation isn't required. See [SECURITY_GUIDE.md](SECURITY_GUIDE.md) for details.
- Send to singleton SOs for global state updates

---

### 2. View Pattern

**Pattern**: When a ServerObject updates rapidly, create a separate "View" ServerObject that provides rate-limited, public access to derived data.

**When to Use**:
- ServerObject changes very frequently
- Multiple clients need to observe changes
- You want to prevent overwhelming clients with updates
- You need to hide implementation details or sensitive data

**Problem Solved**: View Pattern addresses message frequency issues, not DataStore performance. The DataStore runs only on the client and doesn't have performance problems regardless of how fast data changes. The issue being solved is the **network messages** that need to be sent when ServerObject data changes too quickly.

If every client receives every update to a rapidly-changing SO via network messages, you create:
1. **Bandwidth waste** - Excessive network traffic
2. **Processing overhead** - Clients must process every message
3. **Potential exposure of sensitive data** - Full internal state visible to all clients

**Example: Coin Flipper Leaderboard**

```csharp
// PRIVATE: Updates frequently, stores all player data
[Register("coin_leaderboard")]
public class CoinLeaderboardSO : ServerObject  // NOT [Syncable]
{
    public const float MAX_UPDATE_RATE = 0.3f;
    
    // Stores ALL players (could be thousands)
    public Dictionary<SOID<CoinPlayerSO>, LeaderboardRow> scores = new();
    
    public class SendScore : ServerObjectMessage
    {
        public string Username { get; set; }
        public int Score { get; set; }
    }
    
    private void Handler(SendScore message)
    {
        this.scores[message.Source.GetSOID()] = 
            new LeaderboardRow { username = message.Username, score = message.Score };
        this.scoresChanged = true;
        
        // Rate-limit updates to view
        if ((DateTime.Now - lastSendTime).TotalSeconds >= MAX_UPDATE_RATE)
        {
            UpdateView();
        }
    }
    
    private void UpdateView()
    {
        var topScores = FindTopScores(3);
        var viewSoid = new SOID<CoinTopScoresSO>(this.Id);
        this.Send(viewSoid, new CoinTopScoresSO.SetTopScores { Scores = topScores });
    }
}

// PUBLIC VIEW: Updates at controlled rate, only top scores
[Register("coin_top_scores")]
[Syncable]  // Clients can see this
[DataStorePath("sync.top_scores")]
public class CoinTopScoresSO : ServerObject
{
    public LeaderboardRow[] topScores = new LeaderboardRow[3];
    
    public class SetTopScores : ServerObjectMessage
    {
        public LeaderboardRow[] Scores { get; set; }
    }
    
    private void Handler(SetTopScores message)
    {
        this.topScores = message.Scores;
    }
}
```

**Benefits**:
- Reduces bandwidth (only meaningful updates)
- Hides sensitive data (full player list stays private)
- Rate-limiting (controlled update frequency)
- Separation of concerns (data vs presentation)

**Variations**:
- **Aggregation View**: Summarize many data points (top 10, averages, totals)
- **Filtered View**: Show subset based on criteria (nearby players, relevant items)
- **Transformed View**: Different representation (leaderboard, heatmap, statistics)

---

### 3. Hierarchical SOID Pattern

**Problem:** Child SOs need to know their parent/creator SO without storing extra state.

**Solution:** Embed parent ID in child's SOID suffix.

**Use Case:** Players belonging to game rooms, matches, or servers.

### Example: Players with Room Hierarchy

```csharp
// GameRoomSO creates players with hierarchical SOIDs
[Register("game_room")]
public class GameRoomSO : ServerObject
{
    public static SOID<PlayerSO> CreatePlayerSOID(string roomID)
    {
        var playerGuid = IdSuffix.GenerateUnique().ToString();
        var suffix = $"{roomID}/{playerGuid}";  // Embed room ID!
        return new SOID<PlayerSO>(suffix);
    }
}

// PlayerSO can extract its room from its own SOID
[Register("player")]
public class PlayerSO : ServerObject
{
    private SOID<GameRoomSO> GetMyRoom()
    {
        // Extract parent ID from THIS SO's SOID
        var slashIndex = this.Id.Suffix.ToString().IndexOf("/");
        var roomID = this.Id.Suffix.ToString()[..slashIndex];
        return new SOID<GameRoomSO>(roomID);
    }

    [FromClient]
    private void Handler(SendChatMessage msg)
    {
        // Can always find my room without storing it!
        var roomSOID = this.GetMyRoom();
        this.Send(roomSOID, new GameRoomSO.ChatMessage {
            PlayerName = this.username,
            Message = msg.Text
        });
    }
}
```

**SOID Format:** `"player/room_123/player_abc456"`

**Benefits:**
- No need to store parent SOID as a field
- Automatic relationship tracking
- Multiple parent instances can coexist (multi-tenant)
- Works with `message.Source.GetSOID()` pattern

**When to use:**
- Players in rooms/matches/servers
- Items in inventories/containers
- Any parent-child relationship

---

## 4. Singleton Pattern

**Pattern**: Use a well-known SOID suffix to create globally accessible ServerObjects.

**When to Use**:
- Service objects (matchmaker, leaderboard, global state)
- Single source of truth for system-wide data
- Coordination points for distributed operations

**Implementation**:
```csharp
[Register("matchmaker")]
public class MatchmakerSO : ServerObject
{
    // Define well-known suffix as const
    public const string MAIN_SUFFIX = "matchmaker_main";

    // Provide static SOID for easy access
    public static readonly SOID<MatchmakerSO> MainSoid =
        new SOID<MatchmakerSO>(MAIN_SUFFIX);

    public LinkedList<SOID<MatchPlayerSO>> waitingPlayers = new();

    public class JoinQueue : ServerObjectMessage { }

    private void Handler(JoinQueue message)
    {
        var playerSoid = message.Source.GetSOID();
        waitingPlayers.AddLast(playerSoid);
        TryMatchPlayers();
    }
}

// Usage from other SOs:
this.Send(MatchmakerSO.MainSoid, new MatchmakerSO.JoinQueue());
```

**⚠️ Important: Singleton Scaling**

Singletons may eventually become overloaded in production. When this happens, they can be ported to patterns that distribute work better without completely rewriting your system. For example:

- **Singleton → Load Balancer + Workers**: Transform your singleton into a load balancer that forwards to multiple worker SOs
- **Singleton → Sharded Instances**: Split by region, user hash, or other criteria
- **Singleton → View Pattern**: Separate read operations from write operations

**Mitigation Strategies**:
1. **Sharding**: Break into multiple instances (e.g., `matchmaker_region_us_east`)
2. **View Pattern**: Offload read-heavy operations to view SOs
3. **Delegation**: Route work to worker SOs (singleton becomes load balancer)
4. **Caching**: Use client-side caching for rarely-changing data

**When to Avoid**:
- Don't create singletons prematurely
- Only optimize after observing bottlenecks
- Premature sharding complicates the system

**Key Insight**: GPF's architecture allows you to start with simple singleton patterns and evolve them to distributed patterns as your scale demands, without major rewrites.

---

### 4. Quad Tree Pattern

**Pattern**: Represent an infinite 2D world by linking ServerObjects that represent regions in a spatial hierarchy.

**When to Use**:
- Large or infinite 2D game worlds
- Need spatial queries (what's nearby?)
- Want to distribute world load across multiple SOs

**Structure**:
```
WorldRootSO (covers entire world)
    ├─ QuadrantNWSO (northwest)
    │   ├─ Quadrant_NW_NWSO
    │   ├─ Quadrant_NW_NESO
    │   ├─ Quadrant_NW_SWSO
    │   └─ Quadrant_NW_SESO
    ├─ QuadrantNESO (northeast)
    ├─ QuadrantSWSO (southwest)
    └─ QuadrantSESO (southeast)
```

**Implementation Concept**:
```csharp
[Register("world_region")]
[Syncable]
public class WorldRegionSO : ServerObject
{
    public Bounds bounds;
    public List<SOID<EntitySO>> entities = new();
    
    // Links to adjacent/child regions
    public SOID<WorldRegionSO> parentRegion;
    public SOID<WorldRegionSO>[] childRegions = new SOID<WorldRegionSO>[4];
    
    public class EntityEntered : ServerObjectMessage
    {
        public SOID<EntitySO> EntityId { get; set; }
        public Vector2 Position { get; set; }
    }
    
    private void Handler(EntityEntered message)
    {
        // Check if entity belongs in this region
        if (bounds.Contains(message.Position))
        {
            entities.Add(message.EntityId);
        }
        else
        {
            // Forward to appropriate neighbor/child
            var targetRegion = FindRegionForPosition(message.Position);
            this.Send(targetRegion, message);
        }
    }
    
    public class QueryNearby : ServerObjectMessage
    {
        public Vector2 Position { get; set; }
        public float Radius { get; set; }
    }
    
    private void Handler(QueryNearby message)
    {
        // Return entities in this region and query neighbors if needed
        var results = entities.Where(e => IsInRadius(e, message.Position, message.Radius));
        
        // Query adjacent regions if search radius extends beyond bounds
        if (RadiusOverlapsNeighbor(message.Position, message.Radius))
        {
            foreach (var neighbor in GetOverlappingNeighbors())
            {
                this.Send(neighbor, message);
            }
        }
    }
}
```

**Benefits**:
- Distributes world load across many SOs
- Enables efficient spatial queries
- Scales to very large worlds
- Load balancing (each region is independent)

**Considerations**:
- Complexity increases with tree depth
- Edge cases at region boundaries
- Need to handle entity movement between regions

---

## 5. Init Message Pattern

**Problem:** New SOs need startup context/data from their creator.

**Solution:** Creator sends an Init message to newly created SO with initialization data.

**Use Case:** Creating child SOs (lobbies, matches, games) that need startup parameters.

### Example: Matchmaker Creating Lobby

```csharp
// MatchmakerSO creates a lobby for matched players
[Register("matchmaker")]
public class MatchmakerSO : ServerObject
{
    private void MatchUsers()
    {
        // Take 2 players from queue
        var player1 = queue.First.Value;
        queue.RemoveFirst();
        var player2 = queue.First.Value;
        queue.RemoveFirst();

        // Create new Lobby SO
        var lobbySOID = SOID.CreateUnique<MatchLobbySO>();

        // Send Init message with startup data
        this.Send(lobbySOID, new MatchLobbySO.Init {
            players = new List<SOID> { player1, player2 },
            matchType = MatchType.RANKED
        });
    }
}

// MatchLobbySO receives Init and sets up
[Register("match_lobby")]
public class MatchLobbySO : ServerObject
{
    public Dictionary<SOID, bool> playerAcceptance = new();
    public SOID<MatchmakerSO> creatorMatchmaker;

    public class Init : ServerObjectMessage
    {
        public List<SOID> players;
        public MatchType matchType;
    }

    private void Handler(Init msg)
    {
        // Know who created us
        this.creatorMatchmaker = msg.Source.GetSOID();

        // Initialize with provided data
        foreach (var player in msg.players)
        {
            this.playerAcceptance[player] = false;
            this.Send(player, new MatchPlayerSO.EnterLobby());
        }

        // Set up timeout
        this.Send(this.Id, new Timeout(), 10.0f);
    }
}
```

**Benefits:**
- Creator's SOID automatically available via `msg.Source.GetSOID()`
- Flexible initialization data (any message properties)
- Follows message-driven pattern consistently
- Child knows its parent without extra state

**When to use:**
- Creating child SOs (lobbies, games, rooms)
- Passing complex initialization data
- Establishing creator-child relationship

**Note:** This is different from the `Init(InitContext context)` lifecycle hook, which is for framework initialization.

---

## 6. Message Source Validation Pattern

**Problem:** Server-to-server messages can be spoofed - any SO could claim to be the matchmaker.

**Solution:** Store expected sender's SOID, validate against `msg.Source.GetSOID()`.

**Use Case:** Security for server-to-server communication (not `[FromClient]`).

### Example: Validating Lobby Messages

```csharp
[Register("match_player")]
[Syncable]
public class MatchPlayerSO : ServerObject
{
    public SOID<MatchLobbySO> currentLobby;

    // Message from MatchLobbySO
    public class EnterLobby : ServerObjectMessage { }

    private void Handler(EnterLobby msg)
    {
        // Store who sent this (the lobby)
        this.currentLobby = msg.Source.GetSOID();
        this.state = State.IN_LOBBY;
    }

    // Later, lobby sends updates
    public class LobbyKicked : ServerObjectMessage { }

    private void Handler(LobbyKicked msg)
    {
        // ✅ Validate sender is the expected lobby
        if (msg.Source.GetSOID() != this.currentLobby)
        {
            this.Logger.Warning($"Received LobbyKicked from unexpected source: {msg.Source.GetSOID()}");
            return;  // Ignore spoofed message
        }

        // ✅ Verified, process message
        this.currentLobby = null;
        this.state = State.IDLE;
    }
}
```

**Security Implications:**
- Without validation, rogue SOs could impersonate the matchmaker
- Could send fake "match found" notifications
- Could kick players from lobbies they're not in
- Critical for multi-tenant systems

**Pattern:**
1. Store expected sender's SOID when relationship established
2. On subsequent messages, validate `msg.Source.GetSOID()` matches
3. Ignore or log messages from unexpected sources

**When to use:**
- Server-to-server messages (not `[FromClient]`)
- Multi-step workflows (matchmaking, trading)
- Any time SO identity matters

**Note:** `[FromClient]` messages are already validated by the framework - this pattern is for SO-to-SO communication.

---

## 7. Multi-SO State Machine Pattern

**Problem:** Complex workflows have multiple state transitions with different requirements.

**Solution:** Use separate SOs for each major state/phase, creating a state machine across SOs.

**Use Case:** Matchmaking, auction systems, multi-round games.

### Example: Matchmaking Flow

```
Player: IDLE → QUEUEING → IN_LOBBY → IN_GAME

MatchmakerSO (singleton)
    │ - Manages queue
    │ - Matches players
    │
    └─> Creates MatchLobbySO (per-match-attempt)
            │ - Handles accept/reject
            │ - 10-second timeout
            │ - Cancellation logic
            │
            └─> Creates MatchGameSO (per-active-game)
                    │ - Game logic
                    │ - Win/loss tracking
                    │
                    └─> Sends results back to players
```

**Why use multiple SOs:**

1. **Separation of Concerns**
   - MatchmakerSO: Queue management only
   - MatchLobbySO: Acceptance workflow only
   - MatchGameSO: Game logic only

2. **Independent Timeouts**
   - Lobby can timeout after 10 seconds
   - Game can have different timeout rules
   - Each SO manages its own timing

3. **Parallel Instances**
   - Multiple lobbies can run simultaneously
   - Multiple games can run simultaneously
   - No interference between instances

4. **Clean Cancellation**
   - Lobby handles rejects/timeouts
   - Sends players back to matchmaker
   - Matchmaker doesn't need to know lobby details

### Implementation

```csharp
// MatchmakerSO: Queue manager
[Register("matchmaker")]
public class MatchmakerSO : ServerObject
{
    public LinkedList<SOID<MatchPlayerSO>> queue = new();

    private void MatchUsers()
    {
        while (queue.Count >= 2)
        {
            var player1 = queue.First.Value;
            queue.RemoveFirst();
            var player2 = queue.First.Value;
            queue.RemoveFirst();

            // Create lobby for this match attempt
            var lobbySOID = SOID.CreateUnique<MatchLobbySO>();
            this.Send(lobbySOID, new MatchLobbySO.Init {
                players = new List<SOID> { player1, player2 }
            });
        }
    }

    // Lobby sends players back on cancel/timeout
    public class Rematch : ServerObjectMessage
    {
        public List<SOID> players;
    }

    private void Handler(Rematch msg)
    {
        // Re-queue players (with priority)
        foreach (var player in msg.players)
        {
            queue.AddFirst(player);  // High priority
        }
        MatchUsers();
    }
}

// MatchLobbySO: Acceptance phase
[Register("match_lobby")]
public class MatchLobbySO : ServerObject
{
    public Dictionary<SOID, bool> acceptances = new();
    public SOID<MatchmakerSO> matchmaker;
    public bool resolved;

    public class Init : ServerObjectMessage
    {
        public List<SOID> players;
    }

    private void Handler(Init msg)
    {
        this.matchmaker = msg.Source.GetSOID();

        foreach (var player in msg.players)
        {
            acceptances[player] = false;
            this.Send(player, new MatchPlayerSO.EnterLobby());
        }

        // Timeout after 10 seconds
        this.Send(this.Id, new Timeout(), 10.0f);
    }

    private void CheckAcceptances()
    {
        if (acceptances.Values.All(accepted => accepted))
        {
            // All accepted - start game!
            this.resolved = true;
            var gameSOID = SOID.CreateUnique<MatchGameSO>();
            this.Send(gameSOID, new MatchGameSO.Start {
                players = acceptances.Keys.ToList()
            });
        }
    }

    private void Handler(Timeout msg)
    {
        if (this.resolved) return;

        // Send accepting players back to matchmaker
        var requeue = acceptances.Where(kvp => kvp.Value)
                                 .Select(kvp => kvp.Key)
                                 .ToList();

        if (requeue.Count > 0)
        {
            this.Send(this.matchmaker, new MatchmakerSO.Rematch {
                players = requeue
            });
        }
    }
}
```

**Benefits:**
- Each SO has single responsibility
- Easy to test in isolation
- Can run many instances in parallel
- Clean error handling and cancellation
- Scales well (load distributed)

**When to use:**
- Multi-step workflows (matchmaking, auctions, trading)
- States with different timeout requirements
- Workflows where participants can cancel/reject
- Complex game loops with multiple phases

**Anti-pattern:**
Don't create intermediate SOs for simple workflows. Use this when you have genuinely different phases with different logic.

---

### 8. Bottleneck Mitigation Pattern

**Pattern**: When a ServerObject becomes overloaded, split it into multiple instances to distribute load.

**When to Use**:
- Observed performance degradation
- Single SO handling too many messages
- Global/Singleton SOs under heavy load

**⚠️ Important**: Only optimize when you **observe** the bottleneck. Premature splitting adds unnecessary complexity.

**Signs of Bottleneck**:
- Message processing delays
- Client lag on updates
- Server logs showing high message queue depth

**Strategy 1: Regional Sharding**
```csharp
// Before: One global matchmaker
MatchmakerSO.MainSoid

// After: Regional matchmakers
new SOID<MatchmakerSO>("matchmaker_us_east")
new SOID<MatchmakerSO>("matchmaker_us_west")
new SOID<MatchmakerSO>("matchmaker_eu")
```

**Strategy 2: Hash-Based Sharding**
```csharp
// Distribute players across N leaderboard shards
var shardId = playerId.GetHashCode() % NUM_SHARDS;
var leaderboardSoid = new SOID<LeaderboardSO>($"leaderboard_shard_{shardId}");
```

**Strategy 3: View Pattern** (see above)
Separate read-heavy operations into view SOs.

**Decision Matrix**:

| Scenario | Solution | Complexity |
|----------|----------|------------|
| Global singleton overloaded | Regional sharding | Medium |
| Many reads, few writes | View Pattern | Low |
| Rapid updates | Rate-limiting + View | Low |

---

## Pattern Combinations

Real-world systems often combine patterns:

### Example: Multiplayer Battle Royale

```
GameManagerSO (Singleton)
    ├─ Manages match lifecycle
    └─ Coordinates regional servers

RegionalMatchSO (Sharding by region)
    ├─ Handles players in geographic region
    └─ Uses Quad Tree for world space

WorldRegionSO (Quad Tree)
    ├─ Spatial partitioning
    └─ Entity queries

PlayerSO (Player Pattern)
    ├─ Per-player state and input
    └─ Communicates with RegionSO

MatchStatsViewSO (View Pattern)
    ├─ Aggregates stats from all players
    └─ Rate-limited updates to spectators
```

---

## Anti-Patterns to Avoid

### ❌ God ServerObject
One SO that does everything (player state, matchmaking, leaderboard, chat).

**Solution**: Split into focused SOs with clear responsibilities.

### ❌ Premature Sharding
Splitting SOs before observing bottlenecks.

**Solution**: Start simple. Optimize when you measure performance issues.

### ❌ Chatty ServerObjects
Many small messages between SOs in tight loops.

**Solution**: Batch messages or redesign to reduce communication.

### ❌ Forgetting Validation
Trusting [FromClient] messages without validation.

**Solution**: Always validate client inputs in handlers.

### ❌ Syncable Everything
Making all SOs [Syncable] even when clients don't need the data.

**Solution**: Only sync what clients need to render. Use View Pattern for derived/filtered data.

---

## Best Practices

1. **Start Simple**: One PlayerSO, one singleton service SO
2. **Measure First**: Use logging/metrics to identify bottlenecks
3. **Iterate**: Add patterns as needed (View, Sharding, Quad Tree)
4. **Focus SOs**: Each SO should have a single, clear purpose
5. **Validate Inputs**: Never trust [FromClient] messages
6. **Test Locally**: Use MockCloud for fast iteration
7. **Test Real**: Deploy and test under real multiplayer conditions

---

## Pattern Selection Guide

**Need per-user state?** → PlayerSO Pattern (1)

**Rapid updates overwhelming clients?** → View Pattern (2)

**Child SOs need to know parent?** → Hierarchical SOID Pattern (3)

**Global service (matchmaker, leaderboard)?** → Singleton Pattern (4)

**Creating child SOs with context?** → Init Message Pattern (5)

**Server-to-server security?** → Message Source Validation (6)

**Complex multi-step workflow?** → Multi-SO State Machine (7)

**Large 2D world?** → Quad Tree Pattern (4)

**Observed bottleneck?** → Bottleneck Mitigation (8)

**Multiple features?** → Multiple PlayerSOs (one per feature)

---

When in doubt, start with the simplest pattern that solves your problem. GPF's "infraless" design means you can refactor and scale later without rewriting your entire system.

---

## Related Guides

- **[Quick Start Guide](../QUICKSTART.md)** - Build your first ServerObject
- **[Glossary](../GLOSSARY.md)** - GPF terminology reference
- **[Testing Guide](TESTING_GUIDE.md)** - Testing your ServerObjects
- **[Security Guide](SECURITY_GUIDE.md)** - Validating client input
- **[DataStore Sync](DATASTORE_SYNC.md)** - How data flows to clients
- **[Advanced Patterns](../advanced/ADVANCED_PATTERNS.md)** - Complex scenarios
- **[API Reference](../reference/API_REFERENCE.md)** - Complete API documentation

**[← Back to Documentation Index](../README)**
