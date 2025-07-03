Now that our SO works, the next step is to hook it's data up to UI.

<!--
@TODO: Update Video
_Click the image below to watch the Helloworld part 3video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/6vubN8K97sA/0.jpg)](https://www.youtube.com/watch?v=6vubN8K97sA)
-->

### Singleton SOs
One problem that was not solved in the tests is that we want to use a single instance of HelloSO and we need a way of referencing it.  We can make that straightforward just by adding this line to HelloSO (as line 10).
```
public static readonly SOID<HelloSO> Main = new("main");
```

### Adding a controller

1.Create and save a new `Scene` from the `Project` window under `Assets\Scenes` called `HelloWorld`

2.Select that scene from the `Hierarchy` window, add an empty `GameObject`, call it `Controller`, and add a new script component to it called `HelloWorldController`. 
In GPF Controllers serve two purposes:
* They instantiate a `Syncer`.  Syncer maintains the connection to the backend, provides a way of accessing server objects, and ensures server objects are in sync between server and client. 

* The controller will also contain our button callback code.

3.Open the newly created script and replace the `using` block with these lines:

```csharp
using GPF;
using UnityEngine;
using HelloWorld.SOs;
using GPF.ServerObjects;
using System.Threading.Tasks;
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
        this.helloSO = await syncer.Sync(HelloSO.Main);
    }
```

6.Add the following function to HelloWorldController so we can handle the "Send" button click:

```csharp
    public void SendName()
    {
        // Let's tell the SO our name so it can say hello to us.
        syncer.Send(this.helloSO, new HelloSO.MyNameIs { name = "World" });
    }
```

Notice that, inside of `SendName`, we are now using `Syncer.Send` instead of await `Syncer.SendWait`. The difference being, in the test we needed to know the message had been sent and processed before we could evaluate the Assert on the next line, however in this case we can just fire and forgot.

7.The main instance of `DataStore` is a global place for data to go to. Putting data here not only makes it accessible anywhere in your application, it allows our `ViewBindings` to bind to those values. `Syncer` will sync every SO's field values into the `DataStore`.  To set that up add this alias class inside of the HelloWorldController class.
```
    [DataPaths]
    public class HWDataPaths
    {
        [DataPaths.SoAlias(typeof(HelloSO))]
        public const string HELLO = "hello_object";
    }
```

8. Then add this line of code at the end of the Start method so the path "hello_object" are aliased to the serverObject `this.helloSO`
```
 this.syncer.Alias(this.helloSO, HWDataPaths.HELLO);
```

9. Go back to `HelloSO` inside of `ServerObjects` and add this attribute, if it's not already there, to the top of the class, so `this.helloSO` gets a home inside of the data store.

```csharp
[DataStorePath("sync.hello")]
```

 You will now be able to inspect the HelloSO values at runtime using `DataStore Explorer` (through the alias `hello_object` or directly)

### Running the Game
We've made some changes, and so it's a good time to try to run the game to make sure everything is working correctly. 


First try running the game locally.   Goto `GPF -> Project Settings` and set the backend type to `Simulated`.  Now run the tests in test runner and then run the game in play mode. 

Once that works try to run the tests and game remotely.  Make sure that under `GPF -> Project Settings` the backend type is AWS_FARGATE and the stack is the stack we had previously deployed.   Take note that the color indicator near the stack name is yellow now, a warning that we have updated a server object without redeploying.  This is because we added a line to the SO.

If you try to run the game in this state you will have an error that says `Client version does not match.`. 

Click `Redeploy` and then `Deploy` on the deploy window and wait for the stack deploy to be completed and run the game.

If you continue to get `Client version does not match.` just delete the stack and redeploy a fresh stack. 

If you see the "Directory not found" error, it means we haven't correctly told the project settings what folder contains server objects.  Do this by finding your "ServerObjects" folder (where HelloSO lives) after clicking the find button.

### View game state with DataStore Explorer

`DataStore Explorer` is a really powerful tool that can confirm whether or not our state is setup correctly when we are debugging issues. Before adding UI, we can play the scene and use the `DataStore Explorer` to look at the state of the app.  With the game running, click on `GPF -> DataStore Explorer.` Then click on `hello_object` within the datastore explorer and observe the initial state of the helloSO.


### Adding UI to the Scene

Within the `Hierarchy` window, select the `HelloWorld` Scene and click `GameObject -> UI-> Canvas` to add a `Canvas`, name it "Canvas"

2.Within the `Hierarchy` window, select the `Canvas` click `GameObject -> UI-> Legacy -> Text` and name it `greeting_txt`. Set the `Text` field to "Hello Default" to help us confirm our `ViewBinding` properly takes control of `greeting_txt`.

3.Attach `Example Text VB` Component to `greeting_txt`. This is a `ViewBinding` that comes with `GPF` that allows us to sync SO state to UI.

4.Set `variable` inside of the `Example Text VB` to `hello_object.greeting`.

5.Play the scene, you should see the text "What's your name?" in the Editor window because this is the default text in the SO.

6.Add a button to the scene under Canvas and hook it up to the `SendName` function within `HelloController`.

![What's your name](https://docs.gameplumbers.com/images/whats-your-name.png)

7.Play it again, and you should see the "What's your name?" text switch to "Hello World" when the button is pressed. You can also open the `DataStore Explorer` and observe the same change there.

![Hello World Final](https://docs.gameplumbers.com/images/hello-world-final.png)

<center><h2>Congratulations! You are syncing data from a remote computer all the way into your UI.</h2></center>


### Learn More
Check out the [Coin Flipper/ Leaderboard Walkthrough](/launch-it-labs/gameplumbingframework/wiki/Coin-Flipper-Leaderboard-Walkthrough) to go through a working project.
 
[Learn more about the View Bindings we provide here](/launch-it-labs/gameplumbingframework/wiki/Provided-View-Bindings/)

[Learn more about ServerObjects here](/launch-it-labs/gameplumbingframework/wiki/Serverobject-Guide/)
