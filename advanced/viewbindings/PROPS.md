# Understanding Props: The Complete Beginner's Guide

**[Home](../../README) > [Documentation](../README) > [Advanced](../README) > [ViewBindings](INDEX.md) > Props**

> **🎯 Target Audience:** New GPF developers who are confused about how Props work.
>
> **📚 Prerequisites:** Basic understanding of Unity GameObjects and the GPF DataStore.

---

## Table of Contents
1. [The Big Picture](#the-big-picture)
2. [The Problem Props Solve](#the-problem-props-solve)
3. [Core Concepts](#core-concepts)
4. [How Props Work Step-by-Step](#how-props-work-step-by-step)
5. [The Props Hierarchy System](#the-props-hierarchy-system)
6. [Working with Lists: PropMapper](#working-with-lists-propmapper)
7. [PropProvider: Complete Reference](#propprovider-complete-reference)
8. [PropMapper: Advanced Patterns](#propmapper-advanced-patterns)
9. [Advanced Features](#advanced-features)
10. [Common Patterns](#common-patterns)
11. [Troubleshooting](#troubleshooting)
12. [Best Practices](#best-practices)

---

## The Big Picture

**Props** are GPF's solution for connecting UI components (ViewBindings) to data in the DataStore **without hardcoding paths everywhere**.

Think of Props like this:
- The **DataStore** is a giant warehouse full of boxes (your game data)
- Each box has a **full address** like `"game.player.inventory.item42.name"`
- **Props** let you use **relative addresses** like `"props.name"` instead
- Props automatically figure out the full address based on **where the UI component is in the hierarchy**

**Why does this matter?** Because you can reuse the same UI component for different data just by changing its parent!

---

## The Problem Props Solve

### ❌ Without Props (The Hard Way)

Imagine you're building an RPG with multiple characters. Each character needs to display their name, health, and portrait.

```csharp
// CharacterNameDisplay.cs - Version 1 (Hardcoded)
public class CharacterNameDisplay : MonoBehaviour
{
    void Start()
    {
        var text = GetComponent<Text>();
        text.text = DataStore.Instance.Get<string>("game.character.hero1.name");
    }
}
```

**Problems:**
1. This component **only works for hero1** - you can't reuse it for hero2, hero3, etc.
2. If you want to show 10 characters, you need 10 different scripts
3. If the data path changes, you have to update every single script
4. Your UI components are **tightly coupled** to specific data locations

### ✅ With Props (The Smart Way)

```csharp
// CharacterNameDisplay.cs - Using Props
public class CharacterNameDisplay : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath name;  // Set to "props.name" in Unity Inspector

    void Awake()
    {
        Props.Inject(this);
        props.AddListener<string>(name, (text) => {
            GetComponent<Text>().text = text;
        });
    }
}
```

Now you can reuse this component for ANY character by just changing the PropProvider on the parent:

```
CharacterPanel1 (PropProvider: "game.character.hero1")
  └─ NameDisplay (reads "props.name" → becomes "game.character.hero1.name")

CharacterPanel2 (PropProvider: "game.character.hero2")
  └─ NameDisplay (reads "props.name" → becomes "game.character.hero2.name")
```

**Same component, different data!** This is the power of Props.

---

## Core Concepts

### 1. Props Class

**What it is:** A "translator" that converts relative paths (like `props.name`) into absolute DataStore paths.

**Key responsibilities:**
- **Path translation**: `props.name` → `game.character.hero1.name`
- **Data access**: Get/Set data from the DataStore
- **Listener management**: Subscribe to data changes and automatically update UI

**Important methods:**

| Method | Purpose | Example |
|--------|---------|---------|
| `Props.Inject(this)` | Get Props from parent hierarchy | Always call in `Awake()` |
| `props.AddListener<T>(key, callback)` | React to data changes | `props.AddListener<string>(name, OnNameChanged)` |
| `props.Get<T>(key)` | Get current value | `var hp = props.Get<int>(health)` |
| `props.Set(key, value)` | Update data | `props.Set(health, 100)` |
| `props.RemoveListener(key, callback)` | Stop listening | Call in `OnDestroy()` if needed |

### 2. IPropReceiver Interface

**What it is:** A simple interface that marks a component as "I can receive Props".

```csharp
public interface IPropReceiver
{
    Props props { get; set; }
}
```

**Every ViewBinding must implement this interface.**

### 3. PropProvider Component

**What it is:** A Unity component you attach to GameObjects to **define the data scope** for all children.

**Two modes:**

#### Simple Mode (Most Common)
Maps all `props.*` to a single base path.

**Inspector Setup:**
- Complexity: `SIMPLE`
- Path: `"game.player.stats"`

**Result:**
- `props.health` → `game.player.stats.health`
- `props.mana` → `game.player.stats.mana`
- `props.level` → `game.player.stats.level`

#### Multi-Value Mode (Advanced)
Maps different prop names to completely different paths.

**Inspector Setup:**
- Complexity: `MULTI_VALUE`
- Prop Map:
  - `name` → `game.player.profile.displayName`
  - `health` → `game.player.combat.hp`
  - `portrait` → `content.portraits.player_default`

**Result:**
- `props.name` → `game.player.profile.displayName`
- `props.health` → `game.player.combat.hp`
- `props.portrait` → `content.portraits.player_default`

### 4. PropMapper Component

**What it is:** A component for creating **multiple instances** of UI elements, each with unique Props.

**Use case:** Lists of items, inventory systems, character rosters, leaderboards, etc.

**Special feature:** Uses `${id}` placeholder that gets replaced with actual IDs.

---

## How Props Work Step-by-Step

Let's walk through a complete example with a coin flipping game.

### Step 1: Set up the Data

```csharp
// In your controller
DataStore.Instance.Set("coin.animations.flipping", false);
```

### Step 2: Create the ViewBinding

```csharp
public class FlipButtonVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath flipping;  // We'll set this to "props.flipping"

    public GameObject EnabledButton;
    public GameObject DisabledButton;

    private void Awake()
    {
        // Step A: Inject Props from parent hierarchy
        Props.Inject(this);

        // Step B: Listen for changes
        props.AddListener<bool>(flipping, OnFlippingChanged);
    }

    private void OnFlippingChanged(bool isFlipping)
    {
        EnabledButton.SetActive(!isFlipping);
        DisabledButton.SetActive(isFlipping);
    }
}
```

### Step 3: Set up the Unity Hierarchy

```
CoinGamePanel (PropProvider)
  └─ FlipButton (FlipButtonVB)
```

**PropProvider Settings:**
- Complexity: `SIMPLE`
- Path: `"coin.animations"`

**FlipButtonVB Settings:**
- flipping: `"props.flipping"`

### Step 4: What Happens at Runtime

1. **Awake() is called** on FlipButtonVB
2. **Props.Inject(this)** searches up the hierarchy and finds PropProvider on CoinGamePanel
3. PropProvider creates a Props object with base path `"coin.animations"`
4. FlipButtonVB receives this Props object
5. **props.AddListener** is called with `"props.flipping"`
6. Props translates `"props.flipping"` → `"coin.animations.flipping"`
7. Props subscribes to DataStore at `"coin.animations.flipping"`
8. **Callback fires immediately** with current value (`false`)
9. UI updates: EnabledButton shows, DisabledButton hides
10. **When data changes**, callback fires again automatically!

```csharp
// Later in your code...
DataStore.Instance.Set("coin.animations.flipping", true);
// FlipButtonVB's OnFlippingChanged() is automatically called!
// UI updates without any manual refresh!
```

---

## The Props Hierarchy System

Props can be **nested** - child PropProviders build on parent PropProviders.

### Example: Nested Character Inventory

```
GamePanel (PropProvider: "game")
  └─ CharacterPanel (PropProvider: "props.player")
      └─ InventoryPanel (PropProvider: "props.inventory")
          └─ ItemSlot (ItemDisplay: variable = "props.count")
```

**Path Resolution (bottom to top):**

1. ItemDisplay wants `"props.count"`
2. InventoryPanel translates: `"props.count"` → `"props.inventory.count"`
3. CharacterPanel translates: `"props.inventory.count"` → `"props.player.inventory.count"`
4. GamePanel translates: `"props.player.inventory.count"` → `"game.player.inventory.count"`

**Final result:** `"game.player.inventory.count"`

This allows you to:
- Build **modular UI systems**
- **Reorganize hierarchies** without changing code
- **Reuse components** at different levels

---

## Working with Lists: PropMapper

PropMapper is essential for displaying **collections of data**.

### The Problem

You have this data:
```csharp
Dictionary<string, Character> characters = new()
{
    { "hero1", new Character { name = "Geralt", level = 10 } },
    { "hero2", new Character { name = "Yennefer", level = 12 } },
    { "hero3", new Character { name = "Ciri", level = 8 } }
};
DataStore.Instance.SetAndExpand("game.characters", characters);
```

You want to display all characters in a list. How?

### The Solution: PropMapper

#### Step 1: Create a Character Card Prefab

```
CharacterCard (Prefab)
  ├─ NameText (ExampleTextVB: variable = "props.name")
  ├─ LevelText (ExampleTextVB: variable = "props.level")
  └─ PortraitImage (ExampleImageVB: variable = "props.portrait")
```

#### Step 2: Create the List Container

```
CharacterListPanel (GameObject)
  ├─ ExampleListVB (component)
  │   - variable: "props"
  │   - item: CharacterCard (prefab reference)
  ├─ PropMapper (component)
  │   - Complexity: SIMPLE
  │   - Simple: "game.characters.${id}"
  └─ CharacterCard (child, will be hidden - used as template)
```

#### Step 3: What Happens at Runtime

1. **ExampleListVB** asks DataStore for IDs at path `"game.characters"`
2. DataStore returns: `["hero1", "hero2", "hero3"]`
3. **PropMapper.Map()** is called with these IDs
4. For each ID, PropMapper:
   - Instantiates a copy of CharacterCard prefab
   - Replaces `${id}` in the path: `"game.characters.${id}"` → `"game.characters.hero1"`
   - Adds a PropProvider to the new GameObject with that path
   - Names the GameObject `"CharacterCard(hero1)"`

**Result:**
```
CharacterListPanel
  ├─ CharacterCard(hero1) (PropProvider: "game.characters.hero1")
  │   ├─ NameText (shows "Geralt")
  │   ├─ LevelText (shows "10")
  │   └─ PortraitImage
  ├─ CharacterCard(hero2) (PropProvider: "game.characters.hero2")
  │   ├─ NameText (shows "Yennefer")
  │   ├─ LevelText (shows "12")
  │   └─ PortraitImage
  └─ CharacterCard(hero3) (PropProvider: "game.characters.hero3")
      ├─ NameText (shows "Ciri")
      ├─ LevelText (shows "8")
      └─ PortraitImage
```

**Each card automatically binds to the correct character data!**

### PropMapper with Multi-Value Mode

You can also map different props to different places:

```csharp
// PropMapper setup
Complexity: MULTI_VALUE
PropMap:
  - name → game.characters.${id}.profile.displayName
  - stats → game.characters.${id}.combat.stats
  - portrait → content.portraits.${id}
```

Now within each card:
- `props.name` → `game.characters.hero1.profile.displayName`
- `props.stats` → `game.characters.hero1.combat.stats`
- `props.portrait` → `content.portraits.hero1`

---

## PropProvider: Complete Reference

PropProvider is the cornerstone of the Props system. This section covers **all** PropProvider features from basic to advanced.

### PropProvider Modes

PropProvider has two complexity modes that control how it translates `props.*` paths:

#### Mode 0: Simple (SIMPLE)

**Most common mode** - all `props.*` paths map to a single base path.

**Unity Inspector:**
```
Complexity: 0 (SIMPLE)
Simple: "game.player.stats"
PropMap: [] (ignored in this mode)
Replacements: [] (optional - see Dynamic Replacements)
```

**Path Translation:**
- `props.health` → `game.player.stats.health`
- `props.mana` → `game.player.stats.mana`
- `props.level` → `game.player.stats.level`

**When to use:**
- Most UI components
- When all child data comes from the same base path
- 95% of use cases

---

#### Mode 1: PropMap (MULTI_VALUE)

**Advanced mode** - different `props` names can map to completely different DataStore paths.

**Unity Inspector:**
```
Complexity: 1 (MULTI_VALUE)
Simple: "game.player" (fallback base path)
PropMap:
  - id: "stats"
    target: "game.player.combat.statistics"
  - id: "portrait"
    target: "content.portraits.player_main"
Replacements: []
```

**Path Translation:**
- `props.stats` → `game.player.combat.statistics` (from PropMap)
- `props.portrait` → `content.portraits.player_main` (from PropMap)
- `props.name` → `game.player.name` (fallback to simple path)

**When to use:**
- Data comes from multiple unrelated paths
- Building complex UI with data from different systems
- Need precise control over each prop mapping

**Example use case:**
```
CharacterCard needs:
  - Character name from "game.player.profile.displayName"
  - Combat stats from "game.player.combat.stats"
  - Portrait from "content.images.portraits.player_default"

PropMap allows you to set up:
  props.name → game.player.profile.displayName
  props.stats → game.player.combat.stats
  props.portrait → content.images.portraits.player_default
```

---

### Dynamic Path Replacements with ${0}, ${1}, ${2}...

PropProvider can dynamically construct paths using **replacement variables**.

#### Basic Replacement Pattern

**Setup:**
```
PropProvider:
  Complexity: 0
  Simple: "game.characters.${0}"
  Replacements:
    [0]: "game.selectedCharacterId"
```

**How it works:**
1. PropProvider listens to `"game.selectedCharacterId"`
2. When value changes, `${0}` is replaced with that value
3. All child components automatically rebind to new path

**Example:**
```csharp
// Initially
DataStore.Instance.Set("game.selectedCharacterId", "hero1");
// Children bind to: game.characters.hero1.*

// Change selection
DataStore.Instance.Set("game.selectedCharacterId", "hero2");
// Children automatically switch to: game.characters.hero2.*
```

**Result:** Changing one value updates an entire UI panel's data source!

---

#### Multiple Replacements

You can use `${0}`, `${1}`, `${2}`, etc. for complex path construction.

**Setup:**
```
PropProvider:
  Complexity: 0
  Simple: "game.levels.${0}.zones.${1}"
  Replacements:
    [0]: "game.currentLevel"     # Replaces ${0}
    [1]: "game.currentZone"      # Replaces ${1}
```

**Example:**
```csharp
DataStore.Instance.Set("game.currentLevel", "dungeon_3");
DataStore.Instance.Set("game.currentZone", "boss_room");

// Children now bind to: game.levels.dungeon_3.zones.boss_room.*
```

**When to use:**
- Navigating nested structures (level → zone → room)
- Multi-dimensional data (category → subcategory → item)
- Dynamic UI that changes based on multiple selections

---

#### Replacements in PropMap Mode

Replacements work with **both Simple and PropMap modes**.

**Setup:**
```
PropProvider:
  Complexity: 1
  Simple: "game.items.${0}"
  PropMap:
    - id: "details"
      target: "game.items.${0}.extended_info"
  Replacements:
    [0]: "game.selectedItemId"
```

**Path Translation:**
```csharp
DataStore.Instance.Set("game.selectedItemId", "sword_legendary");

// Children get:
props.name → game.items.sword_legendary.name (from simple path)
props.details → game.items.sword_legendary.extended_info (from propmap)
```

---

#### Empty Replacements (Advanced)

You can have **placeholder replacements** for ${0}, ${1} that get filled in later.

**Scene Setup:**
```
PropProvider:
  Simple: "game.data.${1}.${0}"
  Replacements:
    [0]: ""  # Empty - will be blank unless child provides it
    [1]: ""  # Empty - will be blank unless child provides it
```

**When to use:**
- Template PropProviders where exact paths are defined lower in hierarchy
- Demonstrating invalid/incomplete paths for testing
- Building flexible component hierarchies

---

### Nested PropProviders with Relative Paths

PropProviders can be **nested** - children build on parent paths.

#### Basic Nesting

**Hierarchy:**
```
GamePanel (PropProvider: "game")
  └─ PlayerPanel (PropProvider: "props.player")
      └─ StatsPanel (PropProvider: "props.stats")
          └─ HealthText (reads: "props.health")
```

**Path Resolution Chain:**
1. HealthText wants: `"props.health"`
2. StatsPanel translates: `"props.health"` → `"props.stats.health"`
3. PlayerPanel translates: `"props.stats.health"` → `"props.player.stats.health"`
4. GamePanel translates: `"props.player.stats.health"` → `"game.player.stats.health"`

**Final path:** `"game.player.stats.health"`

**Key insight:** Each level uses `props.` to reference its parent's context!

---

#### Nesting with Replacements

**Hierarchy:**
```
LevelPanel (PropProvider: "game.levels.${0}", Replacement[0]: "game.currentLevel")
  └─ ZonePanel (PropProvider: "props.zones.${0}", Replacement[0]: "game.currentZone")
      └─ RoomPanel (PropProvider: "props.rooms.${0}", Replacement[0]: "game.currentRoom")
```

**Example:**
```csharp
DataStore.Instance.Set("game.currentLevel", "castle");
DataStore.Instance.Set("game.currentZone", "throne_room");
DataStore.Instance.Set("game.currentRoom", "main_hall");

// RoomPanel children get base path:
// "game.levels.castle.zones.throne_room.rooms.main_hall"
```

**When to use:**
- Navigating deeply nested data structures
- Building location-based UIs (world → region → city → building)
- Category hierarchies (category → subcategory → product)

---

---

## PropMapper: Advanced Patterns

PropMapper generates dynamic lists by creating PropProvider instances for each item. Here are advanced patterns from real-world usage.

### PropMapper with Simple Mode

**Most common pattern** - create instances with unique IDs.

**Setup:**
```
GameObject (ExampleListVB + PropMapper)
  - ExampleListVB:
      variable: "game.items"
  - PropMapper:
      Complexity: 0 (SIMPLE)
      Simple: "game.items.${id}"
      PropMap: [] (ignored)
```

**How ${id} works:**
1. ExampleListVB reads element IDs from `"game.items"`
2. PropMapper.Map() is called with list of IDs: `["sword", "shield", "potion"]`
3. For each ID, creates instance with `${id}` replaced:
   - Instance 1: PropProvider path = `"game.items.sword"`
   - Instance 2: PropProvider path = `"game.items.shield"`
   - Instance 3: PropProvider path = `"game.items.potion"`

---

### PropMapper with PropMap Mode

**Advanced pattern** - each list item maps to multiple data sources.

**Setup:**
```
GameObject (ExampleListVB + PropMapper)
  - ExampleListVB:
      variable: "game.characters"
  - PropMapper:
      Complexity: 1 (MULTI_VALUE)
      Simple: "game.characters.${id}"
      PropMap:
        - id: "stats"
          target: "game.characters.${id}.combat"
        - id: "portrait"
          target: "content.portraits.${id}"
```

**Result:** Each list item gets complex prop mapping:
```
Instance for "hero1":
  props.name → game.characters.hero1.name (from simple)
  props.stats → game.characters.hero1.combat (from propmap)
  props.portrait → content.portraits.hero1 (from propmap)
```

**When to use:**
- List items need data from multiple unrelated sources
- Combining character data with content/assets
- Complex UI cards with diverse data sources

---

### Large Lists (Performance)

PropMapper efficiently handles large lists (1000+ items).

**Example from PropsWorld:**
```csharp
// Create 1000 items
var items = new List<string>();
for (var i = 0; i < 1000; i++)
{
    items.Add("item" + i);
}
DataStore.Instance.SetAndExpand("game.biglist", items);

// PropMapper Setup:
// Simple: "game.biglist.${id}"
// Creates 1000 instances efficiently
```

**Performance tips:**
- PropMapper reuses GameObjects when possible
- Only visible items need to be active (use ScrollRect virtualization)
- Props system is optimized for large lists

---

### Nested PropMappers

You can nest PropMappers for hierarchical list structures.

**Example: Category → Items structure**

**Hierarchy:**
```
CategoryListPanel (ExampleListVB + PropMapper)
  - variable: "shop.categories"
  - PropMapper simple: "shop.categories.${id}"

  └─ CategoryCard (template)
      └─ ItemListPanel (ExampleListVB + PropMapper)
          - variable: "props.items"  # Relative to category!
          - PropMapper simple: "props.items.${id}"
```

**Data:**
```csharp
var categories = new Dictionary<string, Category>
{
    { "weapons", new Category {
        name = "Weapons",
        items = new Dictionary<string, Item> {
            { "sword1", new Item { name = "Iron Sword" } },
            { "axe1", new Item { name = "Battle Axe" } }
        }
    }},
    { "armor", new Category { ... } }
};
DataStore.Instance.SetAndExpand("shop.categories", categories);
```

**Result:**
- Outer PropMapper creates CategoryCards for "weapons", "armor"
- Each CategoryCard has PropProvider: `"shop.categories.weapons"`
- Inner PropMapper reads `"props.items"` → resolves to `"shop.categories.weapons.items"`
- Creates ItemCards for each item in that category

**When to use:**
- Nested list structures
- Expandable categories/folders
- Multi-level navigation

---

## Advanced Features

### 1. Listener Callback Types

Props supports three types of listener callbacks to suit different needs.

#### Simple Listener (value only)

Receives only the new value.

```csharp
props.AddListener<string>(name, (newValue) => {
    Debug.Log($"Name is now: {newValue}");
    GetComponent<Text>().text = newValue;
});
```

**Use when:**
- You only care about the new value
- Most common pattern for UI updates
- 90% of use cases

---

#### Change Listener (old and new values)

Receives both old and new values for comparison.

```csharp
props.AddListener<int>(health, (oldValue, newValue) => {
    Debug.Log($"Health changed from {oldValue} to {newValue}");

    // Play different effects based on change
    if (newValue < oldValue) {
        PlayDamageAnimation(oldValue - newValue);
    } else {
        PlayHealAnimation(newValue - oldValue);
    }
});
```

**Use when:**
- Need to calculate deltas (damage amount, score increase)
- Different behavior for increases vs. decreases
- Animations based on change magnitude

---

#### Blind Listener (no parameters)

Just notifies that something changed.

```csharp
props.AddListener(somePath, () => {
    Debug.Log("Something changed!");
    RefreshEntirePanel();
});
```

**Use when:**
- You don't care about the value, just that it changed
- Triggering full UI refreshes
- Simple "invalidate" patterns

---

### 2. Getting Data Without Listening

Sometimes you need data **once** without subscribing to changes.

```csharp
void OnButtonClick()
{
    // Just get the current value, don't listen for changes
    var currentHealth = props.Get<int>("props.health");

    if (currentHealth > 50) {
        UseAbility();
    }
}
```

**Use when:**
- Button click handlers
- One-time checks
- Validation logic

---

### 3. Setting Data Through Props

Props can update the DataStore directly.

```csharp
public class HealthBarButton : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }

    void Awake()
    {
        Props.Inject(this);
    }

    public void RestoreFullHealth()
    {
        // Update through Props - path is auto-translated
        props.Set("props.health", 100);

        // "props.health" → "game.player.stats.health" → DataStore updated
    }
}
```

**Path translation happens automatically:**
```
props.Set("props.health", 100)
  → PropProvider translates to "game.player.stats.health"
  → DataStore.Instance.Set("game.player.stats.health", 100)
  → All listeners on that path fire
```

**Use when:**
- Buttons that modify data
- Input fields bound to DataStore
- UI controls that change game state

---

## Common Patterns

### Pattern 1: Simple Text Display

```csharp
public class ExampleTextVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath variable;

    void Awake()
    {
        Props.Inject(this);
        props.AddListener<string>(variable, UpdateText);
    }

    void UpdateText(string text)
    {
        GetComponent<Text>().text = text;
    }
}
```

**Usage:** Set `variable` to `"props.playerName"` in Inspector.

### Pattern 2: Conditional Visibility

```csharp
public class ShowWhenTrueVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath condition;

    void Awake()
    {
        Props.Inject(this);
        props.AddListener<bool>(condition, (isTrue) => {
            gameObject.SetActive(isTrue);
        });
    }
}
```

**Usage:** Hide/show UI based on DataStore boolean.

### Pattern 3: Text with Replacements

```csharp
// In Inspector:
// variable: "props.message" (value: "Hello {0}, you have {1} coins!")
// replacements[0]: "props.playerName"
// replacements[1]: "props.coinCount"

// Result: "Hello Geralt, you have 150 coins!"
```

ExampleTextVB supports this out of the box!

### Pattern 4: List with Filtering

```csharp
public class FilteredListVB : ExampleListVB
{
    protected override IEnumerable<string> FilterIds(IEnumerable<string> ids)
    {
        // Only show items that meet certain criteria
        return ids.Where(id => {
            var itemLevel = props.Get<int>($"props.{id}.level");
            return itemLevel >= 10;
        });
    }
}
```

**Usage:** Show only high-level items in an inventory.

### Pattern 5: Button that Modifies Data

```csharp
public class IncrementButtonVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath counter;

    void Awake()
    {
        Props.Inject(this);
        GetComponent<Button>().onClick.AddListener(OnClick);
    }

    void OnClick()
    {
        var current = props.Get<int>(counter);
        props.Set(counter, current + 1);
    }
}
```

**Usage:** A button that increments a counter.

---

## Troubleshooting

### Problem: "NullReferenceException: props is null"

**Cause:** You forgot to call `Props.Inject(this)` or called it after trying to use `props`.

**Solution:**
```csharp
void Awake()
{
    Props.Inject(this);  // ← Always first!
    props.AddListener(...);  // ← Now props exists
}
```

### Problem: "Data not updating"

**Causes:**
1. Wrong DataPath in Inspector
2. PropProvider path doesn't match DataStore path
3. DataStore path was never set

**Debug Steps:**
```csharp
void Awake()
{
    Props.Inject(this);

    // Log the actual path being used
    Debug.Log($"Resolved path: {props.GetAddress(variable)}");

    // Log the current value
    Debug.Log($"Current value: {props.Get<string>(variable)}");
}
```

### Problem: "Listener not being called"

**Causes:**
1. Set `init: false` in AddListener (callback won't fire immediately)
2. DataStore path doesn't exist
3. Wrong type in `AddListener<T>` (type mismatch)

**Solution:**
```csharp
// Listener fires immediately by default
props.AddListener<string>(variable, callback);  // ✅ init=true (default)

// If you set init to false, it won't fire until data changes
props.AddListener<string>(variable, callback, init: false);  // ❌ Won't fire immediately

// Make sure type matches!
// If DataStore has an int, use <int> not <string>
props.AddListener<int>(variable, callback);  // ✅ Correct type
```

### Problem: "List items not appearing"

**Checklist:**
1. ✅ ExampleListVB variable points to expanded data (e.g., `"game.items"`)
2. ✅ PropMapper is attached to same GameObject as ExampleListVB
3. ✅ PropMapper path includes `${id}` placeholder
4. ✅ Data was set with `SetAndExpand()` not just `Set()`
5. ✅ Item prefab is assigned in ExampleListVB

**Debug:**
```csharp
// In your controller
var ids = DataStore.Instance.GetElementIds("game.items");
Debug.Log($"Found {ids.Length} items: {string.Join(", ", ids)}");
```

### Problem: "Props path not resolving correctly"

**Use the debug helper:**
```csharp
var propProvider = GetComponent<PropProvider>();
Debug.Log(propProvider.GetFullDebugPath("props.health"));
// Shows: "game.player.stats.health"
```

---

## Best Practices

### ✅ DO:

1. **Always use Props in ViewBindings**
   - Makes components reusable
   - Enforces separation between UI and data

2. **Call Props.Inject() in Awake()**
   - Ensures Props is ready before Start()
   - Consistent across all ViewBindings

3. **Use DataPath fields in Inspector**
   - Enables autocomplete
   - Prevents typos
   - Shows available paths

4. **Use descriptive names for PropProvider paths**
   ```csharp
   // ✅ Clear and descriptive
   "game.player.inventory"

   // ❌ Vague
   "data"
   ```

5. **Remove listeners in OnDestroy() for long-lived objects**
   ```csharp
   void OnDestroy()
   {
       props.RemoveListener(variable, callback);
       // Or remove all:
       props.RemoveAll();
   }
   ```

6. **Use SetAndExpand() for collections**
   ```csharp
   // ✅ Creates expanded data with IDs
   DataStore.Instance.SetAndExpand("game.items", itemDictionary);

   // ❌ Won't work with ExampleListVB
   DataStore.Instance.Set("game.items", itemDictionary);
   ```

### ❌ DON'T:

1. **Don't hardcode DataStore paths in ViewBindings**
   ```csharp
   // ❌ Bad - breaks reusability
   var name = DataStore.Instance.Get<string>("game.player.name");

   // ✅ Good - use Props
   var name = props.Get<string>("props.name");
   ```

2. **Don't forget to implement IPropReceiver**
   ```csharp
   // ❌ Missing interface
   public class MyVB : MonoBehaviour

   // ✅ Implements interface
   public class MyVB : MonoBehaviour, IPropReceiver
   {
       public Props props { get; set; }
   }
   ```

3. **Don't mix Props and direct DataStore access in ViewBindings**
   - Pick one approach and stick with it
   - ViewBindings should use Props
   - Controllers/ServerObjects can use DataStore directly

4. **Don't create circular dependencies**
   ```csharp
   // ❌ Bad - endless loop
   props.AddListener<int>("props.a", (val) => {
       props.Set("props.b", val);
   });
   props.AddListener<int>("props.b", (val) => {
       props.Set("props.a", val);
   });
   ```

5. **Don't use Props outside of the main thread**
   - Props is not thread-safe
   - Use only in Unity's main thread

---

## Real-World Example: RPG Inventory System

Let's build a complete inventory system to tie everything together.

### Data Structure

```csharp
[ExpandData]
public class InventoryItem
{
    public string name;
    public int count;
    public string icon;
    public int quality;  // 0=common, 1=rare, 2=epic
}

public class InventoryController : MonoBehaviour
{
    void Start()
    {
        var items = new Dictionary<string, InventoryItem>
        {
            { "sword1", new InventoryItem { name = "Iron Sword", count = 1, icon = "sword_icon", quality = 0 } },
            { "potion1", new InventoryItem { name = "Health Potion", count = 5, icon = "potion_icon", quality = 1 } },
            { "gem1", new InventoryItem { name = "Ruby", count = 3, icon = "gem_icon", quality = 2 } }
        };

        DataStore.Instance.SetAndExpand("game.player.inventory", items);
        DataStore.Instance.Set("game.player.selectedItem", "");
    }
}
```

### UI Hierarchy

```
InventoryPanel (PropProvider: "game.player.inventory")
  └─ ItemList (ExampleListVB + PropMapper)
      ├─ PropMapper: simple = "game.player.inventory.${id}"
      ├─ variable: "props"
      └─ ItemCard (prefab)
          ├─ ItemName (ExampleTextVB: variable = "props.name")
          ├─ ItemCount (ExampleTextVB: variable = "props.count")
          ├─ ItemIcon (ExampleImageVB: variable = "props.icon")
          ├─ QualityBorder (QualityColorVB: variable = "props.quality")
          └─ SelectButton (SelectItemButton)
```

### Custom ViewBindings

```csharp
// QualityColorVB.cs - Colors border based on quality
public class QualityColorVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath quality;

    private Color[] qualityColors = new[]
    {
        Color.white,   // Common
        Color.blue,    // Rare
        Color.magenta  // Epic
    };

    void Awake()
    {
        Props.Inject(this);
        props.AddListener<int>(quality, UpdateColor);
    }

    void UpdateColor(int qualityLevel)
    {
        GetComponent<Image>().color = qualityColors[qualityLevel];
    }
}

// SelectItemButton.cs - Button that sets selected item
public class SelectItemButton : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }

    void Awake()
    {
        Props.Inject(this);
        GetComponent<Button>().onClick.AddListener(OnClick);
    }

    void OnClick()
    {
        // Get the current item's ID from our Props path
        // If our PropProvider is "game.player.inventory.sword1"
        // Then we extract "sword1" and set it as selected
        var itemPath = props.GetAddress("props");  // Returns full path
        var itemId = itemPath.Split('.').Last();  // Extract ID

        DataStore.Instance.Set("game.player.selectedItem", itemId);
    }
}
```

### Selected Item Detail Panel

```
DetailPanel (PropProvider with Replacement)
  - Complexity: SIMPLE
  - Path: "game.player.inventory.${0}"
  - Replacements[0]: "game.player.selectedItem"

  └─ Details
      ├─ DetailName (ExampleTextVB: variable = "props.name")
      ├─ DetailIcon (ExampleImageVB: variable = "props.icon")
      ├─ DetailCount (ExampleTextVB: variable = "props.count")
      └─ UseButton
```

**How it works:**
1. User clicks SelectButton on "Health Potion"
2. DataStore sets `"game.player.selectedItem"` = `"potion1"`
3. DetailPanel's PropProvider listens to `"game.player.selectedItem"`
4. When it changes to `"potion1"`, path becomes `"game.player.inventory.potion1"`
5. All children of DetailPanel automatically update to show potion details!

---

## Summary

**Props** are the glue between UI and data in GPF. They provide:

✅ **Path translation** - Convert relative paths to absolute DataStore paths
✅ **Hierarchy-based scoping** - Inherit data context from parent GameObjects
✅ **Reusability** - Same component works with different data
✅ **Automatic updates** - UI refreshes when data changes
✅ **List support** - PropMapper generates dynamic lists
✅ **Clean architecture** - Separation between state and view

**The Essential Pattern:**
```csharp
// 1. Implement IPropReceiver
public class MyVB : MonoBehaviour, IPropReceiver
{
    // 2. Add Props property
    public Props props { get; set; }
    public DataPath variable;

    // 3. Inject and listen in Awake
    void Awake()
    {
        Props.Inject(this);
        props.AddListener<string>(variable, OnDataChanged);
    }

    // 4. Update UI when data changes
    void OnDataChanged(string newValue)
    {
        // Update your UI here
    }
}
```

**Remember:**
- Props = Relative paths that auto-resolve based on hierarchy
- PropProvider = Defines the scope for children
- PropMapper = Creates multiple instances with unique scopes
- All ViewBindings use Props to stay reusable and decoupled

---

## Next Steps

- **[Building View Bindings](CUSTOM_BINDINGS.md)** - Create your own custom ViewBindings
- **[Provided View Bindings](PROVIDED_BINDINGS.md)** - Learn about built-in ViewBindings
- **[Major GPF Components](../../reference/MAJOR_COMPONENTS.md)** - Understand DataStore and ServerObjects
- **[Coin Flipper Walkthrough](../../tutorials/coin-flipper-walkthrough.md)** - See Props in action

---

**Still confused?** Check out the Coin and Match demo projects - they contain many working examples of Props usage!
