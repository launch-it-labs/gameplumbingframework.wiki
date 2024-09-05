Now that our SO works, the next step is to hook it's data up to UI.

_Click the image below to watch the Helloworld part 3video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/6vubN8K97sA/0.jpg)](https://www.youtube.com/watch?v=6vubN8K97sA)


### Adding a controller

1.Create and save a new `Scene` from the `Project` window under `Assets\Scenes` called `HelloWorld`

2.Select that scene from the `Hierarchy` window, add an empty `GameObject`, call it `Controller`, and add a new script component to it called `HelloWorldController`. This is where we will instantiate `Syncer` (and thus get access to `ServerObjects`). This script will also contain our button callback code.

3.Open the newly created script and replace the `using` block with these lines:

```csharp
using GPF;
using UnityEngine;
using HelloWorld.SOs;
using GPF.ServerObjects;
```

4.Add these statements to the classes variable declarations. `Syncer` is the main hook into the framework and `HelloSO` will allow us to access the SO we built.

```csharp
private Syncer syncer;
private HelloSO helloSO;
```

5.Replace the Start function with this code:

```csharp
  private async void Start()
  {
      this.syncer = Syncer.CreateSyncer();
      // get an ID, for learning puposes use a hard coded value "hello_object_id"
      var helloSOID = SOID.CreateUnique<HelloSO>();
      // get reference to helloSO
      helloSO = await this.syncer.Sync(helloSOID);
  }
```

One problem that was not solved in the tests is that we want to use a single instance of HelloSO.  We can make that straightforward just by adding this line to HelloSO.
```
public static readonly SOID<HelloSO> Main = new("main");
```

6.Now we can refer to that static value. We also need to create a Datastore link to that SO so our UI can reflect it's state. 
Add the following function to HelloWorldControllerso we can handle the "Send" button click:

```csharp
    public void SendName()
    {
        // Let's tell the SO our name so it can say hello to us.
        syncer.Send(helloSO, new HelloSO.MyNameIs { name = "World" });
    }
```

Notice that, inside of `SendName`, we are now using `Syncer.Send` instead of await `Syncer.SendWait`. The difference being, in the test we needed to know the message had been sent and processed before we could evaluate the Assert on the next line, however in this case we can just fire and forgot.

7.The main instance of `DataStore` is a global place for data to go to. Putting data here not only makes it accessible anywhere in your application, it allows our `ViewBindings` to bind to those values. `Syncer` will automatically sync every SO's field values into the `DataStore`.

Go back to `HelloSO` inside of `ServerObjects` and add this attribute to the top of the class

```csharp
[DataStorePath("sync.hello")]
```

This will tell `Syncer` where to put the SO's values within the datastore, and subsequently let us bind it's fields to UI.

### View game state with DataStore Explorer

`DataStore Explorer` is a really powerful tool that can confirm whether or not our state is setup correctly when we are debugging issues. Before adding UI, we can play the scene and use the `DataStore Explorer` to look at the state of the app by clicking on `GPF -> DataStore Explorer.` Then click on sync.hello within the datastore explorer and observe the initial state of the helloSO.
![Data Explorer](https://docs.gameplumbers.com/images/hello-world-dataexplorer.png)

### Adding UI to the Scene

Within the `Hierarchy` window, select the `HelloWorld` Scene and click `GameObject -> UI-> Canvas` to add a `Canvas`, name it "Canvas"

2.Within the `Hierarchy` window, select the `Canvas` click `GameObject -> UI-> Text` and name it `greeting_txt`. Set the `Text` field to "Hello Default" to help us confirm our `VeiwBinding` properly takes control of `greeting_txt`.

3.Attach `Text VB` Component to `greeting_txt`. This is a `ViewBinding` that comes with `GPF` that allows us to sync SO state to UI.

4.Set `variable` to `sync.hello.greeting` (this refers to the datastore attribute we put on HelloSO).

![Text View](https://docs.gameplumbers.com/images/text_view_sq.png)

5.Play the scene, you should see the text "What's your name?" in the Editor window because this is the default text in the SO.

6.Add a button to the scene under Canvas and hook it up to the `SendName` function within `HelloController`.

![What's your name](https://docs.gameplumbers.com/images/whats-your-name.png)

7.Play it again, and you should see the "What's your name?" text switch to "Hello World" when the button is pressed. You can also open the `DataStore Explorer` and observe the same change there.

![Hello World Final](https://docs.gameplumbers.com/images/hello-world-final.png)

<center><h2>Congratulations! You are syncing data from a remote computer all the way into your UI.</h2></center>

### Learn More
[Learn more about Hooking up UI here](/launch-it-labs/gameplumbingframework/wiki/Guide-to-Hooking-Up-UI/)

[Learn more about ServerObjects here](/launch-it-labs/gameplumbingframework/wiki/Serverobject-Guide/)
