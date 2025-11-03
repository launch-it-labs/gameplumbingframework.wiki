# Rock Paper Scissors with Matchmaker - Tutorial

**[Home](../README) > [Documentation](../README) > [Tutorials](../TUTORIALS.md) > Matchmaker Walkthrough**

This article documents the code that runs the `Matchmaker` project demonstrating how to create a matchmaker and Rock-Paper-Scissors match using `GPF`.

<!--
@TODO Update videos
_Click the image below to watch the Rock Paper Scissors with Matchmaker tutorial video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/4oxq-S-HSt0/0.jpg)](https://www.youtube.com/watch?v=4oxq-S-HSt0)
-->

[Download Matchmaker Project](https://downloads.gameplumbers.com/Matchmaker.zip)

---

## Run the Tests Locally

1. Change the project to `Simulated` mode in `Unity Editor -> GPF -> Settings -> Backend Type`
2. Open Test Runner `Unity Editor -> Window -> General -> Test Runner`
3. Run `MatchmakerTest`, see it turn Green.
4. Right Click on `Test` and open the source code.

### Notice that:

- The `PlayerActions Task` is used by 2 players, "Bob" and "Gina".
- Each `PlayerActions` uses a unique syncer.
- `PlayerActions` are essentially a script of what each player will do, read through the code and comments to gain an understanding.
- The client only interacts with `MatchPlayerSO`. It does so by sending it these messages:
  - Match
  - Accept
  - Move
- The last line of `PlayerActions` assures the test only passes if the Match resolved with the correct state for both players.

```csharp
await syncer.WaitFor(player, nameof(MatchPlayerSO.state), FieldIs.Equal(outcome));
```

---

## MatchPlayerSO

`MatchPlayerSO` is responsible for the player's state in the cloud.

Open `MatchPlayerSO.cs` and notice:

- It's `[Syncable]`, thereby allowing the client to access its state.
- The messages that the client sends up have handlers with the `[FromClient]` attribute, while the others do not.
- It interacts with other `SOs`, specifically:
  - MatchmakerSO
  - MatchGameSO

---

## Sequence Diagram

Here are the interactions from the unit test. Go through them and try to match them up with the code.

```mermaid
sequenceDiagram
CLIENT/hRTbt->>match_player/hRTbt:SetMatchmaker
CLIENT/hRTbt->>match_player/hRTbt:Match
match_player/hRTbt->>matchmaker/F3zrG:Match
CLIENT/091K.->>match_player/091K.:SetMatchmaker
CLIENT/091K.->>match_player/091K.:Match
match_player/091K.->>matchmaker/F3zrG:Match
matchmaker/F3zrG->>matchmaker/F3zrG:CreateOffers
matchmaker/F3zrG->>match_player/hRTbt:Offer
CLIENT/hRTbt->>match_player/hRTbt:Accept
match_player/hRTbt->>matchmaker/F3zrG:Accept
matchmaker/F3zrG->>match_player/091K.:Offer
CLIENT/091K.->>match_player/091K.:Accept
match_player/091K.->>matchmaker/F3zrG:Accept
matchmaker/F3zrG->>match_game/u8Xmj:Start
match_game/u8Xmj->>match_player/hRTbt:StartGame
CLIENT/hRTbt->>match_player/hRTbt:Move
match_player/hRTbt->>match_game/u8Xmj:Move
match_game/u8Xmj->>match_player/091K.:StartGame
CLIENT/091K.->>match_player/091K.:Move
match_player/091K.->>match_game/u8Xmj:Move
match_game/u8Xmj->>match_player/hRTbt:EndGame
match_game/u8Xmj->>match_player/091K.:EndGame
```

---

## Run the Game

Now let's actually play the game.

1. Open the `Matchmaker` scene in the `Assets/` folder.
2. Do a `build and run` to run a desktop instance.
3. Click the play button to run the editor instance.
4. Open the `Data Explorer` `GPF -> Data Explorer` so you can watch the state of the game change as you play through. You will have to select the `Data Explorer` to make sure it's up to date.
5. Play!

---

## UI

At this point we should understand how state is determined and how the game looks, but now lets look at how the SO's are hooked up to UI.

Open the `Hierarchy` for the `Matchmaker` scene in the `Assets/` folder and notice the `Controller` `GameObject` has a script attached to it called `MatchController.cs` (`/Assets/Scripts`). Open it.

### MatchController.cs does the following:

1. Creates a `Syncer`, which provides
   - The ability to sync UI to SOs
   - The ability to send messages to SOs.
2. Adds an alias to the `DataStore` (`match_player`) so the `MatchPlayerSO` state can be easily referenced by the UI (see [ViewBindings Guide](../advanced/viewbindings/INDEX.md))
3. Supports button callback code for:
   - StartMatchMaking
   - StopMatchMaking
   - AcceptMatch
   - RejectMatch
   - Move
   - Leave

---

## Let's Look at ViewBindings on the Hierarchy

If you turn on the inspector panel, you will notice that the `Canvas.GameStates GameObjects` has the following `ViewBinding`.

| UI                | ViewBinding   | bound to variable  |
| ----------------- | ------------- | ------------------ |
| Canvas.GameStates | SelectChildVB | match_player.state |

This video demonstrates how `SelectChildVB` is used to display states and state transitions:

<!--
@TODO Update videos
_Click the image below to watch the SelectChildVB tutorial video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/H6fzEYycHzA/0.jpg)](https://www.youtube.com/watch?v=H6fzEYycHzA)
-->

You will also notice components have events that reference `MatchController` functions for example:

| UI                                           | Function (defined in MatchController.cs) |
| -------------------------------------------- | ---------------------------------------- |
| Canvas.GameStates.MATCHMAKING.CancelButton   | StopMatchMaking                          |
| Canvas.GameStates.TABLE_OFFERED.AcceptButton | AcceptMatch                              |
| Canvas.GameStates.TABLE_OFFERED.RejectButton | RejectMatch                              |
| Canvas.GameStates.GAME_STARTED.Rock          | Move                                     |
| Canvas.GameStates.GAME_WON.LeaveButton       | Leave                                    |
| Canvas.GameStates.GAME_LOST.LeaveButton      | Leave                                    |

---

## Congratulations!

You've completed the Matchmaker Walkthrough.

---

## Next Steps

Check out the other tutorials in the [Tutorials Guide](../TUTORIALS.md) to continue learning.

---

## Resources

- **[Quick Start Guide](../QUICKSTART.md)** - Build your first ServerObject
- **[Architectural Patterns](../guides/ARCHITECTURAL_PATTERNS.md)** - Singleton and matchmaking patterns
- **[ViewBindings Guide](../advanced/viewbindings/INDEX.md)** - Complete guide to UI integration
- **[Testing Guide](../guides/TESTING_GUIDE.md)** - Integration testing strategies

**Example Code Location**: `src/unity-gpf-client/Assets/Apps/Match/`
