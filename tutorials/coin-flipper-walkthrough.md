# Coin Flipper with Leaderboard - Tutorial

**[Home](../README) > [Documentation](../README) > [Tutorials](../TUTORIALS.md) > Coin Flipper Walkthrough**

`Coin Flipper` is a single-player demonstration where the player's longest streak of flipping 'heads' is sent up to the leaderboard. This article documents the engineering behind `Coin Flipper`.

<!--
@TODO: Update Video
_Click the image below to watch the Coin Flipper with Leaderboard tutorial video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/RKr5NuMiBSs/0.jpg)](https://www.youtube.com/watch?v=RKr5NuMiBSs)
-->

[Download Coin Flipper Project](https://downloads.gameplumbers.com/Coin.zip)

---

## Run the Tests Locally

1. Change the project to `Simulated` mode in `Unity Editor -> GPF -> Settings -> Backend Type`
2. Open Test Runner `Unity Editor -> Window -> General -> Test Runner`
3. Run `CoinTest`, see it turn Green.
4. Right Click on `CoinTest` and open the source code.

### Notice that:

1.  The `CoinTest` class extends `ServerObjectTest`
2.  There is a function to simulate player actions `PlayerActions`.
3.  The main entry point `Run` starts multiple `PlayerActions` in parallel to simulate players.
4.  Each player creates a `Syncer` using `ServerObjectTest.CreateSyncer`
5.  Players use `Syncer.SendWait` to set the username, this will return when the server has processed the message
6.  Players send a coin `Flip` messages with `Syncer.Send` (which returns immediately)
7.  Players wait for the coin flip to resolve with `Syncer.WaitFor` which will return once the server has determined the result

---

## Server Objects

Now skim through the code for every `ServerObject` (`CoinPlayerSO`, `CoinLeaderboardSO`). [Our ServerObject Guide Video](https://youtu.be/61h-qyAyz08) provides a detailed breakdown of what these `ServerObjects` do.

Below we will diagram what the server objects do. This is where the stateful part of the game is defined. These SO's are all located here: `Assets\ServerObjects`

| SO Name           | Description                                                                   |
| ----------------- | ----------------------------------------------------------------------------- |
| CoinPlayerSO      | Represents the player, handles flipping coin                                  |
| CoinLeaderboardSO | Stores everyone's top score. Sends the top few scores to players upon request |

Sequence diagrams are ideal to visualize how SO's work. Try to match the code up with the sequence diagram.

```mermaid
sequenceDiagram
    par
    Client->>CoinPlayerSO:Flip
    CoinPlayerSO->>CoinPlayerSO:FlipResult
      CoinPlayerSO->>CoinLeaderboardSO: SendScore
    and
    CoinLeaderboardSO->>CoinPlayerSO: TopScores
    end
```

---

## Run the Game

Now let's actually play the game.

1. Open the `Coin` scene in the `Assets/` folder.
2. Click the play button, and flip the coin.
3. Open the `Data Explorer` `GPF -> Data Explorer` so you can watch the state of the game change as you play through. You will have to select the `Data Explorer` to make sure it's up to date.
4. The goal is to get the yellow side as many times as possible.

---

## UI

At this point we should understand how state is determined and how the game looks, but now lets look at how the `SO's` are hooked up to UI.

Open the Hierarchy for the `Coin` scene in the `Assets/` folder and notice the `Controller` GameObject has a script attached to it called `CoinController.cs` (`/Assets/Scripts`). Open that.

### CoinController.cs does the following:

1. Creates a `Syncer`, which provides
   - The ability to sync UI to SOs
   - The ability to send messages to SOs.
2. Adds an alias to the `DataStore` so the `CoinPlayerSO` state can be easily referenced by the UI (see [ViewBindings Guide](../advanced/viewbindings/INDEX.md))
3. Event functions for the `Button` and `Input Field` to connect to in the scene (`Flip`, `SetUsername`)

---

## Let's Look at ViewBindings on the Hierarchy

<!--
_Click the image below to watch the Leaderboard UI tutorial video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/XzPUo1-S0mc/0.jpg)](https://www.youtube.com/watch?v=XzPUo1-S0mc)
-->

![Coin Scene Hierarchy](../images/coin_scene_hierarchy.png)

If you turn on the inspector panel, you will notice some `GameObjects` have `ViewBindings`:

| UI                         | ViewBinding   | bound to variable    |
| -------------------------- | ------------- | -------------------- |
| Canvas.UsernameInputField  | TextInputVB   | player.username      |
| Canvas.LongestStreak.Value | TextVB        | player.longestStreak |
| Canvas.CurrentStreak.Value | TextVB        | player.currentStreak |
| Canvas.Leaderboard         | LeaderboardVB | player.leaderboard   |

You will also notice components have events that reference CoinController functions for example:

| UI                        | Function (defined in CoinController.cs) |
| ------------------------- | --------------------------------------- |
| Canvas.UsernameInputField | SetUsername                             |
| Canvas.Flip               | Flip                                    |

---

## Next Steps

[Check out our Rock Paper Scissors walkthrough](matchmaker-walkthrough.md) to learn how to build and integrate with a matchmaker and multiple players.

---

## Resources

- **[Quick Start Guide](../QUICKSTART.md)** - Build your first ServerObject
- **[ViewBindings Guide](../advanced/viewbindings/INDEX.md)** - Complete guide to UI integration
- **[Testing Guide](../guides/TESTING_GUIDE.md)** - Testing strategies
- **[Architectural Patterns](../guides/ARCHITECTURAL_PATTERNS.md)** - Common SO patterns

**Example Code Location**: `src/unity-gpf-client/Assets/Apps/Coin/`
