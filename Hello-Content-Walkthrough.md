This article documents the code that runs the `Hello Content` project which illustrates the GPF's content pipeline.

<!--
@TODO: Update Video
_Click the image below to watch the ServerObject primer video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/oPSLufB5s7E/0.jpg)](https://www.youtube.com/watch?v=oPSLufB5s7E)
-->
[Download Hello Content Project](https://downloads.gameplumbers.com/HelloContent.zip)

### Explore the spreadsheet.

1. Open the [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1_WN5JmYfGNXZdaOOcFDlRSi4PHXiJ2UTQRsqslL3NXQ/edit?usp=sharing) for reference.

2. Familiarize yourself with each of the sheets: `config`, `characters`, `strings`, `images`

### Run the Tests locally

1. Change the project to `Simulated` mode in `Unity Editor -> GFP -> Settings -> Backend Type`
2. Open Test Runner `Unity Editor -> Window -> General -> Test Runner`
3. Run `HelloContentTest`, see it turn Green.
4. Look at the `HelloContentTest.cs` source code

##### Notice that:

```csharp
Assert.Greater(contentSO.Sheets[ContentSchema.CONFIG_SHEET].Ids.Count, 0);
```

- Here `contentSO.Sheets` allows us to access spreadsheet data in a hardcoded way.

```csharp
    var charIds = datastore.Get<List<string>>($"{HCDataPaths.CONTENT}.{ContentSchema.CHARACTER_SHEET}");
    Assert.Greater(charIds.Count, 0);
    foreach (var id in charIds)
    {
        await syncer.SendWait(helloSO, new HelloContentUserSO.SelectCharacter { id = id });

        Assert.AreEqual(helloSO.characterId, id);
    }
```

- Here we are simply setting `helloSO` to every possible character and confirming that it get's set.

5. Open `HelloContentSO.cs`

### HelloContentSO

HelloContentSO is super straight forward, it handles a `SelectCharacter` message from the `Cleint` by changing the state of the `character` field.

```mermaid
sequenceDiagram
    Client->>HelloContentSO:SelectCharacter
```

### Run the Game

Now let's actually play the game.

1. Open the `Hello` scene in the `Assets/` folder.
2. Click the play button, and select various characters and languages.
3. Open the `Data Explorer` `GPF -> Data Explorer` so you can watch the state of the game change as you play through. You will have to select the `Data Explorer` to make sure it's up to date.

### UI

At this point we should understand how state is determined and how the game looks, but now lets look at how the SO's are hooked up to UI. As a part of the Content pipeline, the information in the `google spreadsheet` is automatically put inside the `Datastore` and thus eligilble to be used by our ViewBindings.

Open the `Heirarchy` for the `Hello` scene in the `Assets/` folder
and notice the `Controller` `GameObject` has a script attached to it called `HelloContentController.cs` (`/Assets/Scripts`). Open it.

### HelloContentController.cs does the following:

1. Creates a `Syncer`, which provides
   - The ability to sync UI to SOs
   - The ability to send messages to SOs.
2. Adds an alias to the `DataStore` (`hc_player`) so the `HelloContentSO` state can be easily referenced by the UI ([See Hooking Up UI](/launch-it-labs/gameplumbingframework/wiki/Hello-World-Tutorial:-part-2:-Hooking-up-UI/))
3. Supports buttons that set the language and character.

### Let's look at ViewBindings on the the Hierarchy

<center>
<Video videoTitle="hellocontentUIFromWalkthrough" youtubeID="UclNLCdEd90" />
</center>

If you turn on the inspector panel, you will notice some `GameObjects` have `ViewBindings`. Also note that `variable` path's that start with "content" refence values from the google spreadsheet:

| UI                              | ViewBinding   | bound to variable                |
| ------------------------------- | ------------- | -------------------------------- |
| Canvas.CharSelect.Text          | TextVB        | content.strings.select_char.loc  |
| Canvas.CharSelect.CharacterList | ListVB        | content.characters               |
| Canvas.Card.Name                | TextVB        | hc_player.character.name.loc     |
| Canvas.Card.Photo               | ImageVB       | hc_player.character.image.sprite |
| Canvas.Card.Stats.Wins.Label    | TextVB        | content.strings.wins.loc         |
| Canvas.Card.Stats.Wins.Value    | TextVB        | hc_player.character.wins         |
| Canvas.Connecting               | SelectChildVB | loading                          |
| Canvas.Header.Title             | TextVB        | content.strings.title.loc        |
| Canvas.Header.LangList          | ListVB        | content.languages                |

You will also notice components have events that reference HelloContentController functions for example:

| UI                                     | Function (defined in CoinController.cs) |
| -------------------------------------- | --------------------------------------- |
| Canvas.CharSelect.CharacterList.Button | SelectCharacter(string id)              |
| Canvas.Header.LangList.Button          | SetLanguage(string lang)                |
