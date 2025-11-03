# ViewBindings Guide

**[Home](../../README) > [Documentation](../../README) > [Advanced](../README) > ViewBindings**

ViewBindings are the key to connecting ServerObject data to your UI in GPF. They automatically update UI elements when data changes, eliminating the need for manual update code.

**Best Practice:** The recommended way to interact with the DataStore is to use ViewBindings that bind DataStore paths to UI fields, rather than getting/setting data programmatically.

---

## What Are ViewBindings?

ViewBindings are UI components you attach to GameObjects that:
- Bind to a path in the DataStore
- Automatically update the UI when that data changes
- Run on the client only
- Separate presentation logic from game logic

### Key Concept: DataStore

The **DataStore** is a global client-side data repository where all ServerObject data is automatically synchronized. ViewBindings subscribe to DataStore paths and react to changes.

**Example DataStore Path:**
```
sync.players.player123.score
```

---

## Provided ViewBindings

GPF includes several ready-to-use ViewBindings in the `GPF.UI` namespace. You can use these as-is or as templates for building custom ViewBindings.

### ExampleTextVB

**Purpose:** Display text from the DataStore

**Companion Component:** `UnityEngine.UI.Text`

**Basic Usage:**
```
variable: sync.players.{playerId}.username
```

**Advanced: String Replacement**

Supports `{0}`, `{1}`, etc. notation for dynamic replacements:
```
variable: "Score: {0}"
replacement_0: sync.players.{playerId}.score
```

**Example:**
- If score is `42`, displays: `Score: 42`

---

### ExampleTextInputVB

**Purpose:** Two-way binding for text input fields

**Companion Component:** `UnityEngine.UI.InputField`

**Usage:**
```
variable: sync.players.{playerId}.username
```

When the user types, the DataStore is updated automatically.

---

### ExampleImageVB

**Purpose:** Display sprites based on DataStore values

**Companion Component:** `UnityEngine.UI.Image`

**Usage:**
```
variable: sync.players.{playerId}.avatarId
```

The `variable` value represents a SpriteID. Configure sprite mappings in the Inspector.

---

### ExampleSelectChildVB

**Purpose:** Show/hide child GameObjects based on state

**Companion Component:** `UnityEngine.Animator` (optional, for transitions)

**Usage:**
```
variable: ui.currentScreen
```

**How It Works:**
- Enables one child at a time based on the variable value
- If the variable is `"lobby"`, enables the child named `"lobby"`
- Supports enter/exit animations via Animator

**Common Use Cases:**
- Menu navigation
- Game state screens (lobby, playing, game-over)
- Modal dialogs

**Creating Transition Animations:**
Right-click in Assets → `Create → Game Plumbing Framework → SelectChildVB Transition`

---

### ExampleAnimationVB

**Purpose:** Control animations based on DataStore state

**Companion Component:** `UnityEngine.Animator`

**Usage:**
```
variable: sync.players.{playerId}.state
```

**How It Works:**
- Sets the Animator bool parameter matching the variable value to `true`
- Sets all other bools to `false`

**Example:**
- If `state` is `"running"`, sets animator bool `running = true`, all others `false`

**Use Cases:**
- Character animations (idle, walk, run, jump)
- UI state animations (highlight, selected, disabled)

---

### ExampleListVB

**Purpose:** Display dynamic lists from the DataStore

**Companion Component:** `GamePlumbing.Views.PropMapper`

**Usage:**
```
variable: sync.leaderboard.topScores
```

**Requirements:**
- Variable must be `IEnumerable<string>`
- Must have a child GameObject as the list item template
- Requires `PropMapper` component

**How It Works:**
1. ExampleListVB gets the list of IDs from the variable
2. PropMapper creates a copy of the child GameObject for each ID
3. Each copy gets its own `props` scoped to that item's data

**Example:**

GameObject hierarchy:
```
LeaderboardList (ExampleListVB + PropMapper)
  └── LeaderboardItem (template)
      ├── RankText (ExampleTextVB)
      ├── UsernameText (ExampleTextVB)
      └── ScoreText (ExampleTextVB)
```

Configuration:
```
ExampleListVB:
  variable: sync.leaderboard.topScores

PropMapper:
  props: sync.leaderboard.topScores.${id}
```

Each LeaderboardItem can then use relative paths:
```
UsernameText variable: username
ScoreText variable: score
```

The `${id}` is replaced with each item's ID from the list.

---

## ViewBinding Companion Components

Many ViewBindings require a companion component on the same GameObject:

| ViewBinding           | Required Companion               | Optional |
| --------------------- | -------------------------------- | -------- |
| ExampleTextVB         | UnityEngine.UI.Text              | No       |
| ExampleTextInputVB    | UnityEngine.UI.InputField        | No       |
| ExampleImageVB        | UnityEngine.UI.Image             | No       |
| ExampleAnimationVB    | UnityEngine.Animator             | No       |
| ExampleSelectChildVB  | (none)                           | Animator for transitions |
| ExampleListVB         | GamePlumbing.Views.PropMapper    | No       |

---

## Building Custom ViewBindings

You should build custom ViewBindings for your specific data structures and UI needs.

### Example: FlipButtonVB

This custom ViewBinding from the Coin Flipper demo enables/disables a button based on whether a coin is flipping.

**Complete Code:**

```csharp
using UnityEngine;
using GPF.UI;

public class FlipButtonVB : MonoBehaviour, IPropReceiver
{
    // Props give this ViewBinding a unique view of data from the DataStore
    public Props props { get; set; }

    // A DataPath field enables autocomplete in the Unity Editor
    public DataPath flipping;

    public GameObject Enabled;
    public GameObject Disabled;

    private void Awake()
    {
        // Get our props. Props can be provided from parent objects in the hierarchy
        Props.Inject(this);

        // We want the UI to be updated every time the data changes
        // The change listener will be called whenever the SO changes
        this.props.AddListener<bool>(this.flipping, this.Listener);
    }

    private void Listener(bool isFlipping)
    {
        this.Enabled.SetActive(!isFlipping);
        this.Disabled.SetActive(isFlipping);
    }
}
```

**Key Components:**

1. **IPropReceiver Interface**
   - Allows the ViewBinding to receive `Props`
   - Props provide scoped access to the DataStore

2. **DataPath Fields**
   - Use `public DataPath fieldName` for autocomplete in Unity Inspector
   - Lets designers configure paths without writing code

3. **Props.Inject(this)**
   - Called in `Awake()`
   - Retrieves props from parent GameObjects in the hierarchy
   - Enables parent→child prop passing

4. **AddListener<T>(path, callback)**
   - Subscribes to DataStore changes
   - Callback is invoked immediately with current value
   - Callback is invoked whenever the value changes

5. **Listener Function**
   - Receives the new value
   - Updates UI based on that value
   - Separates data logic from presentation logic

**Usage in Unity:**

```
FlipButton (FlipButtonVB)
  variable: coin.animations.flipping
  Enabled: [reference to enabled button GameObject]
  Disabled: [reference to disabled button GameObject]
```

### Setting Up the DataStore Path

The `coin.animations.flipping` path is set up in code:

**In Controller:**
```csharp
[DataPaths]
public class CoinDataPaths
{
    [DataPaths.Value(typeof(bool))]
    public const string ANIMATING_FLIP = "coin.animations.flipping";
}
```

**In Animation Detector:**
```csharp
private void Update()
{
    if (this.anim != null)
    {
        var currentValue = DataStore.Instance.Get<bool>(CoinDataPaths.ANIMATING_FLIP);
        var animState = this.anim.GetCurrentAnimatorStateInfo(0);
        var steady = animState.shortNameHash == this.headsNameHash ||
            (animState.shortNameHash == this.tailsNameHash && animState.normalizedTime >= 0.99f);
        var flipping = !steady;

        if (currentValue != flipping)
        {
            DataStore.Instance.Set(CoinDataPaths.ANIMATING_FLIP, flipping);
        }
    }
}
```

**Notice:** The DataStore allows complete separation of:
- **State determination** (AnimationStateDetector)
- **State visualization** (FlipButtonVB)

---

## Understanding Props

**Props** are a powerful feature that give ViewBindings scoped access to DataStore data.

### Why Props?

Without props, every ViewBinding would need absolute paths:
```
sync.players.player123.username
sync.players.player123.score
sync.players.player123.avatar
```

With props, you can scope to a player and use relative paths:
```
username
score
avatar
```

### How Props Work

1. **Parent GameObject sets the prop scope:**
   ```csharp
   propMapper.props = "sync.players.player123";
   ```

2. **Child ViewBindings inherit that scope:**
   ```csharp
   public class UsernameVB : MonoBehaviour, IPropReceiver
   {
       public Props props { get; set; }
       public DataPath username; // Resolves to: sync.players.player123.username

       private void Awake()
       {
           Props.Inject(this); // Gets props from parent
           this.props.AddListener<string>(this.username, this.UpdateUI);
       }
   }
   ```

### Props with Lists

This is especially powerful with `ExampleListVB`:

```
LeaderboardList
  props: sync.leaderboard.topScores
  └── Item (template, created for each player)
      props: sync.leaderboard.topScores.player123
      ├── Username: relative path = "username"
      ├── Score: relative path = "score"
```

Each item gets its own scoped props, so all children use simple relative paths.

---

## Other View Components

GPF includes additional view components (not ViewBindings):

| Component       | Purpose |
| --------------- | ------- |
| **SafeArea**    | Handles device notches (iPhone X, etc.) by adjusting UI safe area |
| **FlexibleElement** | Provides different anchors for portrait and landscape modes, enabling responsive UI |

---

## Best Practices

### 1. Always Use ViewBindings for UI Updates

❌ **Don't do this:**
```csharp
void Update()
{
    scoreText.text = DataStore.Instance.Get<int>("sync.player.score").ToString();
}
```

✅ **Do this:**
```csharp
// Attach ExampleTextVB to scoreText
// Set variable to: sync.player.score
```

**Why?** ViewBindings only update when data changes, not every frame.

### 2. Use Props for Reusable Components

If you're binding to the same object in multiple places, use props:

```csharp
[DataPaths]
public class PlayerDataPaths
{
    [DataPaths.SoAlias(typeof(PlayerSO))]
    public const string PLAYER = "player";
}

// In controller:
syncer.Alias(playerSO, PlayerDataPaths.PLAYER);
```

Now all ViewBindings can use:
```
player.username
player.score
player.level
```

### 3. Keep ViewBindings Simple

Each ViewBinding should do one thing well:
- ✅ Display a username
- ✅ Show/hide based on a bool
- ✅ Populate a list
- ❌ Complex business logic

Put business logic in ServerObjects, not ViewBindings.

### 4. Use DataPath Fields for Designer-Friendly Configuration

```csharp
public class MyVB : MonoBehaviour, IPropReceiver
{
    public Props props { get; set; }
    public DataPath username; // Designer can configure this in Inspector
    public DataPath score;
    public DataPath avatar;
}
```

This enables non-programmers to configure ViewBindings in the Unity Editor.

### 5. Test ViewBindings with DataStore Explorer

While the game is running:
1. Open `GPF → DataStore Explorer`
2. Find your data path
3. Verify values are correct
4. Check that ViewBindings update when you change values

---

## Debugging ViewBindings

### ViewBinding Not Updating

**Checklist:**
1. Is the data in the DataStore?
   - Open DataStore Explorer and check the path
2. Is the ServerObject marked `[Syncable]`?
3. Does the ServerObject have `[DataStorePath]`?
4. Is the DataPath in the ViewBinding correct?
5. Is the ViewBinding's GameObject active?
6. Did you call `Props.Inject(this)` in `Awake()`?

### Wrong Data Displayed

1. Check the DataPath in the Inspector
2. Verify the DataStore path with DataStore Explorer
3. Check for typos in path strings
4. Ensure prop scope is correct

### List Not Populating

1. Verify the variable is `IEnumerable<string>`
2. Check that PropMapper is attached
3. Verify the child template GameObject exists
4. Check prop mapping uses `${id}` correctly

---

## Examples in GPF

Study these examples in `src/unity-gpf-client/Assets/Apps/`:

### Coin Flipper
- **FlipButtonVB**: Custom ViewBinding for button state
- **ExampleTextVB**: Display score, username
- **ExampleAnimationVB**: Coin flip animation

### Matchmaker
- **ExampleSelectChildVB**: Menu state management (lobby, matchmaking, in-game)
- State transitions with enter/exit animations

### Leaderboard
- **ExampleListVB**: Display top scores
- **PropMapper**: Scope each leaderboard entry
- Dynamic list updates as scores change

---

## Next Steps

- **[TUTORIALS.md](../../TUTORIALS.md)** - See ViewBindings in action with complete examples
- **[DATASTORE_SYNC.md](../../guides/DATASTORE_SYNC.md)** - Deep dive into how DataStore synchronization works
- **[CHEATSHEET.md](../../CHEATSHEET.md)** - Quick reference for ViewBinding usage

---

**Ready to build?** Start with the provided ViewBindings, then create custom ones for your game's specific needs!

---

## Related Guides

- **[Quick Start Guide](../../QUICKSTART.md)** - Build your first ServerObject and connect UI
- **[Glossary](../../GLOSSARY.md)** - ViewBindings, Props, DataStore terminology
- **[DataStore Sync](../../guides/DATASTORE_SYNC.md)** - How data flows from server to client
- **[Architectural Patterns](../../guides/ARCHITECTURAL_PATTERNS.md)** - SO patterns that work with ViewBindings
- **[Tutorials](../../TUTORIALS.md)** - Hands-on ViewBinding examples
- **[API Reference](../../reference/API_REFERENCE.md)** - Complete DataStore and Props API

**[← Back to Documentation Index](../../README)**
