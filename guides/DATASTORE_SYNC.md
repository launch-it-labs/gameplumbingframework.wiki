# DataStore Sync Mechanics

> How ServerObject fields automatically sync to the client-side DataStore

---

## Core Concept

GPF uses **reflection** to walk through each `[Syncable]` ServerObject instance and copy field values into the client-side DataStore. This happens automatically in real-time over WebSocket connections.

**You write**: ServerObject fields
**GPF handles**: Persistence, synchronization, DataStore updates
**You use**: DataStore paths to access data client-side

**Best Practice:** The recommended way to interact with the DataStore is to write ViewBindings and bind DataStore paths to UI fields, rather than programmatically getting/setting data. This creates reactive, maintainable UI that automatically updates when data changes. See [ViewBindings Guide](../advanced/viewbindings/INDEX.md) for details.

---

## How Sync Works

### 1. ServerObject → DataStore Path Mapping

```csharp
[Register("player")]
[Syncable]                          // Enable sync to clients
[DataStorePath("sync.players")]     // Define DataStore path prefix
public class PlayerSO : ServerObject
{
    public string username;         // Will sync
    public int score;               // Will sync
    public Vector3 position;        // Will sync
    
    [DataStoreIgnore]
    public string authToken;        // Will NOT sync (secret!)
}
```

**DataStore Path Format**:
```
sync.players/<soid_suffix>/<field_name>
```

**Examples**:
- `sync.players/player_123/username` → `"alice"`
- `sync.players/player_123/score` → `42`
- `sync.players/player_123/position` → `Vector3(10, 0, 5)`

### 2. Reflection Process

When a ServerObject field changes:

1. **Server Side**: Handler modifies field
   ```csharp
   this.score += 10;
   ```

2. **GPF Reflection**: Walks the SO and detects changes
   ```csharp
   // Internal GPF process (automatic)
   foreach (var field in serverObject.GetFields())
   {
       if (!field.HasAttribute<DataStoreIgnore>())
       {
           var value = field.GetValue(serverObject);
           var path = $"{dataStorePath}/{soid}/{field.Name}";
           dataStore.Set(path, value);
       }
   }
   ```

3. **Network**: Changes sent to all synced clients

4. **Client DataStore**: Values updated automatically

5. **ViewBindings**: Listeners fire, UI updates

---

## DataStore Path Structure

### Basic Path Format

```
<prefix>/<soid_suffix>/<field_name>
```

**Example**:
```csharp
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject { ... }

// SOID: player/alice
// Field: username
// Path: sync.players/alice/username
```

### Nested Objects (Without `[ExpandData]`)

```csharp
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    public PlayerStats stats;  // Stored as single object
}

public class PlayerStats
{
    public int health;
    public int maxHealth;
}

// DataStore access:
var stats = DataStore.Instance.Get<PlayerStats>("sync.players/alice/stats");
// Access health: stats.health
```

### Nested Objects (With `[ExpandData]`)

```csharp
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    [ExpandData]
    public PlayerStats stats;  // Fields expanded individually
}

// DataStore paths:
// sync.players/alice/stats/health
// sync.players/alice/stats/maxHealth

// Access individual fields:
var health = DataStore.Instance.Get<int>("sync.players/alice/stats/health");
var maxHealth = DataStore.Instance.Get<int>("sync.players/alice/stats/maxHealth");
```

### Collections (Lists, Dictionaries)

#### Without `[ExpandData]`
```csharp
public List<string> inventory;

// Path: sync.players/alice/inventory
// Stored as entire list
var inventory = DataStore.Instance.Get<List<string>>("sync.players/alice/inventory");
```

#### With `[ExpandData]`
```csharp
[ExpandData]
public List<string> inventory;

// Paths: sync.players/alice/inventory/<index>
// Access by element ID
var itemIds = DataStore.Instance.GetElementIds("sync.players/alice/inventory");
foreach (var id in itemIds)
{
    var item = DataStore.Instance.Get<string>($"sync.players/alice/inventory/{id}");
}
```

---

## `[ExpandData]` Deep Dive

### Purpose

`[ExpandData]` tells GPF to unroll nested class fields into individual DataStore paths. This enables:
- ViewBindings to bind to individual properties
- More granular change detection
- Reusable UI components

### Basic Example

```csharp
[DataStorePath("sync.players")]
public class PlayerSO : ServerObject
{
    [ExpandData]
    public Equipment equipment;
}

[ExpandData]  // Mark nested class too
public class Equipment
{
    public string weapon;      // sync.players/alice/equipment/weapon
    public string armor;       // sync.players/alice/equipment/armor
    public string accessory;   // sync.players/alice/equipment/accessory
}

// Client access:
var weapon = DataStore.Instance.Get<string>("sync.players/alice/equipment/weapon");
```

### ViewBinding Benefits

**Without `[ExpandData]`** - Can't reuse ViewBindings:
```csharp
// Would need custom ViewBinding for Equipment type
public Equipment equipment;
```

**With `[ExpandData]`** - Reusable ViewBindings:
```csharp
[ExpandData]
public Equipment equipment;

// Now can use generic ExampleTextVB for weapon name:
// variable: sync.players/alice/equipment/weapon
```

### Recursive Collections

```csharp
[ExpandData(recursiveCollection: true, maxDepth: 3)]
public List<InventoryItem> inventory;

public class InventoryItem
{
    public string name;
    public int quantity;
    [ExpandData]
    public ItemStats stats;
}

// Resulting paths:
// sync.players/alice/inventory/<item_id>/name
// sync.players/alice/inventory/<item_id>/quantity
// sync.players/alice/inventory/<item_id>/stats/durability
```

**Parameters**:
- `recursiveCollection: true` - Expand elements within collections
- `maxDepth: 3` - Limit recursion depth (prevents infinite expansion)

---

## Sync Timing & Guarantees

### When Does Sync Happen?

**Automatic & Immediate**: Every time a ServerObject field changes, GPF syncs to all connected clients.

```csharp
[FromClient]
private void Handler(Move message)
{
    this.position += message.Direction;  // ← Sync happens after this
    // No explicit sync call needed!
}
```

### Real-Time WebSocket

- **Transport**: WebSocket (or QUIC) for low-latency
- **Frequency**: Immediate (not batched by default)
- **Guarantee**: All synced clients receive updates

**Note:** The DataStore runs only on the client and doesn't have performance issues regardless of update frequency. If you need to limit network traffic due to very frequent ServerObject changes, see the View Pattern in [ARCHITECTURAL_PATTERNS.md](ARCHITECTURAL_PATTERNS.md).

---

## Client-Side DataStore API

### Reading Values

```csharp
// Get single value
var score = DataStore.Instance.Get<int>("sync.players/alice/score");

// Get nested object
var stats = DataStore.Instance.Get<PlayerStats>("sync.players/alice/stats");

// Get from expanded field
var health = DataStore.Instance.Get<int>("sync.players/alice/stats/health");
```

### Setting Values (Local Only)

```csharp
// Set local value (doesn't sync to server)
DataStore.Instance.Set("local.ui.selectedPlayer", "alice");

// Use for UI state, temporary data, etc.
```

### Listening to Changes

```csharp
// Listen with no parameters (called on any change)
DataStore.Instance.AddListener("sync.players/alice/score", () =>
{
    Debug.Log("Score changed!");
    UpdateScoreUI();
});

// Listen with new value
DataStore.Instance.AddListener<int>("sync.players/alice/score", (newScore) =>
{
    Debug.Log($"New score: {newScore}");
    scoreText.text = newScore.ToString();
});

// Listen with old and new values
DataStore.Instance.AddListener<int>("sync.players/alice/score", (oldScore, newScore) =>
{
    Debug.Log($"Score: {oldScore} → {newScore}");
    AnimateScoreChange(oldScore, newScore);
});
```

### Collections with Element IDs

```csharp
// Get element IDs from expanded collection
var playerIds = DataStore.Instance.GetElementIds("sync.players");

foreach (var id in playerIds)
{
    var username = DataStore.Instance.Get<string>($"sync.players/{id}/username");
    Debug.Log($"Player {id}: {username}");
}
```

### DataStore Linking (Advanced)

Create indirection in the DataStore to avoid duplicating data or to support dynamic content:

```csharp
// Link one DataStore path to another
DataStore.Instance.Link("content.items.sword.name", "player.equipped_weapon.name");

// Now reading player.equipped_weapon.name automatically returns content.items.sword.name
var weaponName = DataStore.Instance.Get<string>("player.equipped_weapon.name");
```

**Use Cases:**
- **Content localization**: Link to different language strings
  ```csharp
  // English
  DataStore.Instance.Link("content.en.greeting", "ui.welcome_text");

  // Spanish
  DataStore.Instance.Link("content.es.greeting", "ui.welcome_text");
  ```

- **Shared resources**: Multiple UI elements showing same value
  ```csharp
  DataStore.Instance.Link("sync.players/alice/score", "ui.header.score");
  DataStore.Instance.Link("sync.players/alice/score", "ui.leaderboard.current_score");
  // Both paths automatically show the same score
  ```

- **Computed values from complex engines**: Use with `ISetVariablesInDataStore`
  ```csharp
  // In SetVariables() implementation:
  DataStore.Instance.Link($"static.items.{itemId}.name", $"{basePath}.equipped.name");
  ```

**Note:** Links are one-way. Changing the linked path does not update the source.

---

## Props (Scoped DataStore Access)

### What Are Props?

**Props** provide a component-local view of the DataStore with custom path mappings. Think of them as a "scoped lens" into the DataStore that enables reusable, context-aware UI components.

**Why Props Matter:**
- Enable reusable ViewBindings that work with different data
- Allow parent GameObjects to define data context for children
- Support relative path references within a scope
- Critical for list-based UIs where each item needs its own data scope

### Basic Props Usage in ViewBindings

Every ViewBinding that uses props follows this pattern:

```csharp
public class ExampleTextVB : MonoBehaviour, IPropReceiver
{
    public DataPath variable;  // Set in Inspector
    public Props props { get; set; }

    private void Awake()
    {
        Props.Inject(this);  // Gets props from parent hierarchy or creates default
        this.props.AddListener(this.variable, this.Listener);
    }

    private void Listener()
    {
        var text = this.props.Get<string>(this.variable);
        GetComponent<Text>().text = text;
    }
}
```

**Inspector Settings:**
```
variable: sync.players/alice/username
```

**What happens:**
1. `Props.Inject(this)` searches up the GameObject hierarchy for a Props provider
2. If found, inherits that scope; otherwise uses default (global DataStore)
3. `this.props.Get<string>(this.variable)` resolves the path through the props scope
4. Changes to the data automatically trigger the listener

### Props with Path Mappings

Props can remap logical names to actual DataStore paths, enabling truly reusable components:

```csharp
// Create props with mappings
var props = new Props(new Dictionary<string, string>
{
    { "player.name", "sync.players/alice/username" },
    { "player.score", "sync.players/alice/score" },
    { "player.level", "sync.players/alice/level" }
});

// Access via logical names:
var name = props.Get<string>("player.name");    // → Resolves to sync.players/alice/username
var score = props.Get<int>("player.score");     // → Resolves to sync.players/alice/score
var level = props.Get<int>("player.level");     // → Resolves to sync.players/alice/level
```

**Use Case Example:** Create a generic `PlayerCard` component that displays player info. Different instances can point to different players by swapping the props mapping:

```csharp
// Player 1's card
var props1 = new Props(new Dictionary<string, string>
{
    { "player.name", "sync.players/alice/username" },
    { "player.score", "sync.players/alice/score" }
});

// Player 2's card (same component, different data!)
var props2 = new Props(new Dictionary<string, string>
{
    { "player.name", "sync.players/bob/username" },
    { "player.score", "sync.players/bob/score" }
});
```

### Props Scoping with Hierarchy

Props automatically inherit through the GameObject hierarchy, enabling powerful parent-child relationships:

**Example: List of Players**

```
PlayerListContainer (PropMapper with props = "sync.players")
  ├── PlayerCard_1 (inherits props, scoped to "sync.players/alice")
  │     ├── NameText (variable: "username" → resolves to sync.players/alice/username)
  │     └── ScoreText (variable: "score" → resolves to sync.players/alice/score)
  └── PlayerCard_2 (inherits props, scoped to "sync.players/bob")
        ├── NameText (variable: "username" → resolves to sync.players/bob/username)
        └── ScoreText (variable: "score" → resolves to sync.players/bob/score)
```

**Key insight:** Child ViewBindings use relative paths (`"username"`, `"score"`) that resolve differently based on their parent's props scope.

### Props with PropMapper (Lists)

`PropMapper` is a component that creates child GameObjects with scoped props for each item in a collection:

```csharp
// On parent GameObject:
// - ExampleListVB: variable = "sync.leaderboard.topScores"
// - PropMapper: props = "sync.leaderboard.topScores.${id}"

// PropMapper creates a copy of the child template for EACH id in the list
// Each copy gets props scoped to that specific id
```

**Example:**

```csharp
[DataStorePath("sync.leaderboard")]
public class LeaderboardSO : ServerObject
{
    [ExpandData]
    public List<ScoreEntry> topScores;
}

public class ScoreEntry
{
    public string username;
    public int score;
    public int rank;
}
```

**Unity Hierarchy:**
```
LeaderboardUI
  ├── ExampleListVB (variable: "sync.leaderboard/main/topScores")
  ├── PropMapper (props: "sync.leaderboard/main/topScores.${id}")
  └── ScoreRowTemplate (child template)
        ├── RankText (ExampleTextVB, variable: "rank")
        ├── UsernameText (ExampleTextVB, variable: "username")
        └── ScoreText (ExampleTextVB, variable: "score")
```

**What happens:**
1. ExampleListVB gets the IDs from `sync.leaderboard/main/topScores`
2. For each ID (e.g., `"entry1"`, `"entry2"`, `"entry3"`):
   - PropMapper creates a copy of ScoreRowTemplate
   - Sets props on the copy to scope: `sync.leaderboard/main/topScores.entry1`
3. Child ViewBindings in each copy use relative paths:
   - `"rank"` → `sync.leaderboard/main/topScores.entry1/rank`
   - `"username"` → `sync.leaderboard/main/topScores.entry1/username`
   - `"score"` → `sync.leaderboard/main/topScores.entry1/score`

**Result:** Fully reusable list item components that automatically bind to the correct data.

### Props.Inject() Deep Dive

`Props.Inject(this)` is called in `Awake()` and does the following:

1. **Searches up the hierarchy** for a GameObject with a Props provider
2. **If found**, assigns that Props instance to `this.props`
3. **If not found**, creates a default Props instance (points to global DataStore)
4. **Enables inheritance**, so children automatically get parent context

**Example:**

```csharp
public class CustomVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath healthPath;

    private void Awake()
    {
        // This will search for props from parent GameObjects
        Props.Inject(this);

        // Now props might be:
        // - A custom scope from PropMapper
        // - Global DataStore (default)
        // - Inherited from a parent component

        this.props.AddListener<int>(this.healthPath, OnHealthChanged);
    }

    private void OnHealthChanged(int newHealth)
    {
        // healthPath is resolved through props scope
        Debug.Log($"Health changed: {newHealth}");
    }
}
```

### Props Best Practices

1. **Always call `Props.Inject(this)` in `Awake()`**
   - This is required for ViewBindings to receive their props context

2. **Use relative paths in reusable components**
   ```csharp
   // Good - works with any player via props scoping
   public DataPath username; // Set to "username" in Inspector

   // Bad - hardcoded to specific player
   public DataPath username; // Set to "sync.players/alice/username"
   ```

3. **Let parents define the scope**
   - Use PropMapper to set scope for list items
   - Use custom Props for complex UIs with multiple data sources

4. **Test with DataStore Explorer**
   - Verify your paths resolve correctly
   - Check that props scoping works as expected

### Props vs Direct DataStore Access

**Without Props (Direct):**
```csharp
// Must know full path
var score = DataStore.Instance.Get<int>("sync.players/alice/score");

// Not reusable - hardcoded to alice
```

**With Props (Scoped):**
```csharp
// Works with any player based on props scope
var score = this.props.Get<int>("score");

// Parent sets scope to different player, same code works!
```

**Recommendation:** Use props for all ViewBindings to maximize reusability.

---

## ViewBindings Examples

### Text Binding

```csharp
// Displays text from DataStore
public class ExampleTextVB : MonoBehaviour, IPropReceiver
{
    public DataPath variable;  // sync.players/alice/username
    
    private void Listener()
    {
        var text = this.props.Get<string>(this.variable);
        GetComponent<UnityEngine.UI.Text>().text = text;
    }
}
```

### List Binding

```csharp
// Displays list of items from DataStore
public class ExampleListVB : MonoBehaviour, IPropReceiver
{
    public DataPath variable;  // sync.players/alice/inventory
    public GameObject itemPrefab;
    
    private void Redraw()
    {
        var ids = this.props.GetElementIds(this.variable);
        
        foreach (var id in ids)
        {
            // Instantiate prefab for each item
            var obj = Instantiate(itemPrefab, this.transform);
            
            // Map props for child (so it can access item data)
            var childProps = new Props($"{this.variable}/{id}");
            childProps.Set("this.name", $"{this.variable}/{id}/name");
        }
    }
}
```

### Image Binding

```csharp
// Sets image based on DataStore value
public class ExampleImageVB : MonoBehaviour, IPropReceiver
{
    public DataPath variable;  // sync.players/alice/avatarId
    public ExampleImageManager imageManager;
    
    private void Listener()
    {
        var avatarId = this.props.Get<string>(this.variable);
        var sprite = imageManager.GetSprite(avatarId);
        GetComponent<UnityEngine.UI.Image>().sprite = sprite;
    }
}
```

---

## Common Patterns

### Pattern: Dynamic Player Data

```csharp
// Unity script
public class PlayerUI : MonoBehaviour
{
    public string playerId = "alice";
    
    void Start()
    {
        // Listen to player's score
        DataStore.Instance.AddListener<int>(
            $"sync.players/{playerId}/score", 
            UpdateScore
        );
        
        // Listen to player's health
        DataStore.Instance.AddListener<int>(
            $"sync.players/{playerId}/stats/health", 
            UpdateHealthBar
        );
    }
    
    void UpdateScore(int score)
    {
        scoreText.text = $"Score: {score}";
    }
    
    void UpdateHealthBar(int health)
    {
        healthBar.fillAmount = health / 100f;
    }
}
```

### Pattern: Leaderboard from Collection

```csharp
public class LeaderboardUI : MonoBehaviour
{
    void Start()
    {
        // Listen to leaderboard changes
        DataStore.Instance.AddListener("sync.leaderboard/main/topScores", Redraw);
    }
    
    void Redraw()
    {
        var ids = DataStore.Instance.GetElementIds("sync.leaderboard/main/topScores");
        
        foreach (var id in ids)
        {
            var username = DataStore.Instance.Get<string>(
                $"sync.leaderboard/main/topScores/{id}/username"
            );
            var score = DataStore.Instance.Get<int>(
                $"sync.leaderboard/main/topScores/{id}/score"
            );
            
            Debug.Log($"{username}: {score}");
        }
    }
}
```

### Pattern: Reusable Health Bar

```csharp
// Reusable component (works with any health field)
public class HealthBarVB : MonoBehaviour, IPropReceiver
{
    public DataPath currentHealth;  // e.g., sync.players/alice/stats/health
    public DataPath maxHealth;      // e.g., sync.players/alice/stats/maxHealth
    public Props props { get; set; }
    
    private void Awake()
    {
        Props.Inject(this);
        this.props.AddListener(this.currentHealth, UpdateBar);
        this.props.AddListener(this.maxHealth, UpdateBar);
    }
    
    private void UpdateBar()
    {
        var current = this.props.Get<int>(this.currentHealth);
        var max = this.props.Get<int>(this.maxHealth);
        
        var fillAmount = (float)current / max;
        GetComponent<UnityEngine.UI.Image>().fillAmount = fillAmount;
    }
}
```

---

## Performance Considerations

### 1. `[ExpandData]` Trade-offs

**Pros**:
- Granular change detection
- Reusable ViewBindings
- Bind to individual fields

**Cons**:
- Larger DataStore (more paths)
- More reflection overhead
- Deep hierarchies can be slow

**Recommendation**: Only expand what ViewBindings actually need.

### 2. Collections

**Without Expansion**:
- Entire collection syncs on any change
- Good for small, frequently-changing collections

**With Expansion**:
- Individual elements sync
- Good for large, rarely-changing collections

### 3. Sync Frequency

- **High frequency SO** (position updates every frame) → Use View Pattern
- **Low frequency SO** (user settings, inventory) → Sync directly

---

## Debugging DataStore

### Viewing DataStore Contents

```csharp
// Get all DataStore names
var names = DataStore.GetAvailableDataStores();

// Get specific DataStore
if (DataStore.TryGetDataStore("Instance", out var ds))
{
    // Inspect contents
    var value = ds.Get<string>("sync.players/alice/username");
    Debug.Log($"Username: {value}");
}
```

### Logging Changes

```csharp
// Log all changes to a path
DataStore.Instance.AddListener("sync.players/alice/score", () =>
{
    var score = DataStore.Instance.Get<int>("sync.players/alice/score");
    Debug.Log($"[DataStore] Score changed: {score}");
});
```

### Common Issues

**Issue**: Value not syncing
- Check SO has `[Syncable]` attribute
- Check field doesn't have `[DataStoreIgnore]`
- Verify `[DataStorePath]` is set

**Issue**: Wrong path
- Check SOID format: `prefix/suffix`
- Check DataStorePath matches
- Check field name (case-sensitive)

**Issue**: ViewBinding not updating
- Check DataPath in Inspector
- Verify listener is registered
- Check Props.Inject() was called

---

## Summary

1. **ServerObject fields** → GPF uses reflection → **DataStore paths**
2. **Path format**: `<DataStorePath>/<soid_suffix>/<field_name>`
3. **`[ExpandData]`** → Unroll nested fields for ViewBindings
4. **Sync is automatic** → Changes push to clients in real-time
5. **ViewBindings** → React to DataStore changes, update UI
6. **Props** → Scoped DataStore views for reusable components

**Remember**: You write ServerObject logic, GPF handles sync. Access data client-side via DataStore paths.
