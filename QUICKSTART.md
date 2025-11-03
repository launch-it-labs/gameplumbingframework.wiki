# GPF Quick Start Guide

**[Home](README) > [Documentation](README) > Quick Start Guide**

This tutorial will guide you through creating your first ServerObject from scratch, testing it, and connecting it to UI.

## What You'll Build

A simple `HelloSO` ServerObject that:
- Stores a greeting message
- Accepts a name from the client
- Responds with "Hello [name]"
- Updates the UI automatically when the greeting changes

**Estimated time:** 30-45 minutes

---

## Part 1: Create and Test Your ServerObject

### Prerequisites

1. **Unity 2021+** installed
2. **.NET 8 SDK** installed (verify with `dotnet --version`)

### Step 1: Set Up Your Unity Project

1. Create a new Unity Project

2. Add a folder named `ServerObjects` under Assets

3. Download and install the [GPF Starter Package](https://downloads.gameplumbers.com/GamePlumbingFramework.unitypackage)
   - Double-click the package
   - Install all components

4. Navigate to `Edit -> Project Settings -> Game Plumbing Framework`
   - Set `Server Objects Folder` to `\ServerObjects` using the file browser

![Project Settings](https://github.com/user-attachments/assets/a59d1209-7731-4d0c-8499-21413420a34e)

### Step 2: Write Your First ServerObject

1. Right-click on the `ServerObjects` folder in the Project window
   - Select `Create -> C# Script`
   - Name it **`HelloSO`**

2. Open it and replace the contents with:

```csharp
namespace HelloWorld.SOs
{
    using GPF.ServerObjects;

    [DataStorePath("sync.hello")]
    public class HelloSO : ServerObject
    {
        public string greeting = "What's your name?";

        public class MyNameIs : ServerObjectMessage
        {
            public string name;
        }

        private void Handler(MyNameIs message)
        {

        }

        public override string ToString()
        {
            return "greeting=" + this.greeting;
        }
    }
}
```

### Step 3: Write Tests for Your ServerObject

Testing is a core part of the GPF development workflow. You'll write two types of tests:
- **Unit Tests**: Fast, simple tests that check SO logic in isolation
- **ServerObject Tests**: More realistic tests that exercise the full framework

#### Create Unit Test

1. Create an `Editor` folder under Assets

2. Right-click on `Editor` and select `Create -> C# Script`
   - Name it **`HelloWorldSOUnit`**

3. Open it and replace the contents with:

```csharp
namespace HelloWorldTests
{
    using System.Threading.Tasks;
    using GPFEditor;
    using HelloWorld.SOs;
    using NUnit.Framework;

    [TestFixture]
    [Category("HelloWorld")]
    internal sealed class HelloWorldSOUnit : ServerObjectUnitTest
    {
        public override async Task Run()
        {
            var probe = SOUnitTester<HelloSO>.Create();
            _ = await probe.ClientSend(new HelloSO.MyNameIs { name = "World" });

            // Now let's check to see things went as planned.
            Assert.That(probe.so.greeting, Is.EqualTo("Hello World"));
        }
    }
}
```

#### Create Integration Test

1. Right-click on `Editor` again and create another C# Script
   - Name it **`HelloWorldTest`**

2. Open it and replace the contents with:

```csharp
namespace HelloWorldTests
{
    using System.Threading.Tasks;
    using GPF.ServerObjects;
    using GPFEditor;
    using HelloWorld.SOs;
    using NUnit.Framework;

    [Category("HelloWorld")]
    internal sealed class HelloWorldTest : ServerObjectTest
    {
        public override async Task Run()
        {
            // Create a syncer
            var syncer = this.CreateSyncer("default");

            // Get an ID
            var helloSOID = SOID.CreateUnique<HelloSO>();

            // Get reference to helloSO
            var helloSO = await syncer.Sync(helloSOID);

            // Let's tell the SO our name so it can say hello to us.
            // Note: await syncer.SendWait doesn't return until the SO is updated.
            await syncer.SendWait(helloSO, new HelloSO.MyNameIs { name = "World" });

            // Now let's check to see things went as planned.
            Assert.That(helloSO.greeting, Is.EqualTo("Hello World"));
        }
    }
}
```

### Step 4: Develop HelloSO Using Test-Driven Development

Now we'll use the tests to drive our implementation.

1. **Configure MockCloud**
   - Navigate to `GPF -> Project Settings`
   - Set `Backend Type` to `Simulated`

2. **Open Test Runner**
   - Click `Window > General > Test Runner`

3. **Run the first test**
   - Right-click on `HelloWorldSOUnit`
   - Select `Run`
   - **Expected failure:**
   ```
   System.Exception: You need to register type ServerObjects.HelloSO with the [Register()] attribute
   ```

4. **Fix: Add [Register] attribute**

   Update `HelloSO.cs` line 6:
   ```csharp
   [Register("hello")]
   public class HelloSO : ServerObject
   ```

5. **Run the test again**
   - **Expected failure:**
   ```
   HandlerDoesNotAcceptClientMessagesException: Message Handler for MyNameIs in HelloSO
   does not accept message from client.
   ```

6. **Fix: Add [FromClient] attribute**

   For security, GPF requires you to explicitly allow handlers to receive client messages:
   ```csharp
   [FromClient]
   private void Handler(MyNameIs message)
   {

   }
   ```

7. **Run the test again**
   - **Expected failure:**
   ```
   Expected: "Hello World"
   But was:  "What's your name?"
   ```

8. **Fix: Implement the handler logic**
   ```csharp
   [FromClient]
   private void Handler(MyNameIs message)
   {
       this.greeting = "Hello " + message.name;
   }
   ```

9. **Run the test again**
   - ✅ **Test passes!**

10. **Run the integration test**
    - Right-click on `HelloWorldTest`
    - Select `Run`
    - **Expected failure:**
    ```
    Syncer.GetServerObject Trying to sync to non-Syncable: hello/... with type HelloSO
    ```

11. **Fix: Add [Syncable] attribute**

    By default, clients cannot sync to SOs. Enable this:
    ```csharp
    [Syncable]
    [Register("hello")]
    public class HelloSO : ServerObject
    ```

12. **Run the test again**
    - ✅ **Test passes!**

### Your Complete HelloSO

```csharp
namespace HelloWorld.SOs
{
    using GPF.ServerObjects;

    [DataStorePath("sync.hello")]
    [Syncable]
    [Register("hello")]
    public class HelloSO : ServerObject
    {
        public string greeting = "What's your name?";

        public class MyNameIs : ServerObjectMessage
        {
            public string name;
        }

        [FromClient]
        private void Handler(MyNameIs message)
        {
            this.greeting = "Hello " + message.name;
        }

        public override string ToString()
        {
            return "greeting=" + this.greeting;
        }
    }
}
```

---

## Part 2: Connect Your ServerObject to UI

Now that your SO works, let's hook it up to Unity UI using GPF's DataStore and ViewBindings.

### Step 1: Create a Singleton Reference

For this simple example, we want a single shared instance of HelloSO. Add this line to `HelloSO` (around line 10):

```csharp
public static readonly SOID<HelloSO> Main = new("main");
```

### Step 2: Add a Controller

Controllers in GPF serve two purposes:
- Instantiate a `Syncer` to maintain the connection to the backend
- Contain UI callback code

1. Create and save a new Scene: `Assets/Scenes/HelloWorld`

2. In the Hierarchy window:
   - Add an empty GameObject
   - Name it **`Controller`**
   - Add a new script component called **`HelloWorldController`**

3. Open `HelloWorldController.cs` and replace the `using` block:

```csharp
using GPF;
using UnityEngine;
using HelloWorld.SOs;
using GPF.ServerObjects;
using System.Threading.Tasks;
```

4. Add these variables to the class:

```csharp
private Syncer syncer;
private HelloSO helloSO;
```

5. Replace the `Start` function:

```csharp
private async void Start()
{
    this.syncer = Syncer.CreateSyncer();
    this.helloSO = await syncer.Sync(HelloSO.Main);
}
```

6. Add the button callback function:

```csharp
public void SendName()
{
    // Let's tell the SO our name so it can say hello to us.
    syncer.Send(this.helloSO, new HelloSO.MyNameIs { name = "World" });
}
```

> **Note:** We use `Send` instead of `SendWait` here because we don't need to wait for confirmation. We can "fire and forget."

### Step 3: Set Up DataStore Alias

The DataStore is a global location where SO data is synced. ViewBindings bind to DataStore paths to automatically update UI.

1. Add this class inside `HelloWorldController`:

```csharp
[DataPaths]
public class HWDataPaths
{
    [DataPaths.SoAlias(typeof(HelloSO))]
    public const string HELLO = "hello_object";
}
```

2. Add this line at the end of the `Start` method:

```csharp
this.syncer.Alias(this.helloSO, HWDataPaths.HELLO);
```

3. Confirm `HelloSO` has the `[DataStorePath]` attribute (it should already be there):

```csharp
[DataStorePath("sync.hello")]
```

You can now inspect HelloSO values at runtime using the DataStore Explorer!

### Step 4: Test Locally and Remotely

#### Test Locally (MockCloud)

1. Go to `GPF -> Project Settings`
   - Set backend type to `Simulated`

2. Run your tests in Test Runner

3. Enter Play mode and verify everything works

#### Test Remotely (Optional)

To test multiplayer or persistence with a real server, you'll need to deploy to AWS. See [DEPLOYMENT_GUIDE](deployment/DEPLOYMENT_GUIDE.md) for setup instructions.

Quick steps:
1. Set backend type to `AWS_FARGATE` under `GPF -> Project Settings`
2. Select your deployed stack
3. Note the yellow warning if SO has changed - click `Redeploy`
4. Run tests and game remotely

### Step 5: Inspect State with DataStore Explorer

Before adding UI, let's verify our state is correct:

1. With the game running, click `GPF -> DataStore Explorer`

2. Click on `hello_object` in the DataStore Explorer

3. Observe the initial state of `helloSO`

This tool is invaluable for debugging state issues!

### Step 6: Add UI to the Scene

1. In the Hierarchy window, select `HelloWorld` Scene
   - Click `GameObject -> UI -> Canvas`
   - Name it **`Canvas`**

2. Select `Canvas` in the Hierarchy
   - Click `GameObject -> UI -> Legacy -> Text`
   - Name it **`greeting_txt`**
   - Set the Text field to `"Hello Default"` (this helps confirm the ViewBinding takes control)

3. Attach the `Example Text VB` component to `greeting_txt`
   - This is a ViewBinding provided by GPF that syncs SO state to UI

4. In the `Example Text VB` component:
   - Set `variable` to **`hello_object.greeting`**

5. Play the scene
   - You should see "What's your name?" (the default greeting from the SO)

6. Add a Button under Canvas
   - Hook it up to the `SendName` function in `HelloController`

![What's your name](images/whats-your-name.png)

7. Play again and click the button
   - The text should change to "Hello World"
   - Open DataStore Explorer to see the same change there!

![Hello World Final](images/hello-world-final.png)

---

## 🎉 Congratulations!

You've just:
- ✅ Created a ServerObject
- ✅ Written unit and integration tests
- ✅ Used test-driven development
- ✅ Connected server data to UI using ViewBindings
- ✅ Synchronized data from a remote backend to your UI

### What Makes This Powerful?

Notice what GPF handled automatically:
- **Persistence**: Your greeting is automatically saved
- **Synchronization**: Changes sync to all connected clients automatically
- **UI Updates**: ViewBindings update the UI when data changes
- **Testing**: You can develop and test entirely locally with MockCloud

---

## Next Steps

1. **[Coin Flipper Tutorial](TUTORIALS.md#coin-flipper-with-leaderboard)**
   - Learn the View Pattern for rate-limiting rapid updates
   - Build a leaderboard
   - Work with multiple ServerObjects

2. **[Rock Paper Scissors Tutorial](TUTORIALS.md#rock-paper-scissors-with-matchmaker)**
   - Build a matchmaker system
   - Handle multiplayer interactions
   - Learn about match state management

3. **[ViewBindings Guide](advanced/viewbindings/INDEX.md)**
   - Learn about provided ViewBindings
   - Build custom ViewBindings for your data structures

4. **[Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md)**
   - PlayerSO Pattern
   - Singleton Pattern
   - View Pattern
   - Scaling strategies

---

## Troubleshooting

### Error: `Game Plumbing Framework Server Library Failed to Build`

**Output:**
```
Stage: Scanner ServerObjectFolder for class definitions
C:\Users\...\Temp\GPFClassScanner\Program.csproj : error NU1101:
Unable to find package MsgPack.Cli. No packages exist with this id in source(s):
Microsoft Visual Studio Offline Packages
```

**Solution:**

In terminal, run:
```bash
dotnet nuget list source
dotnet nuget add source https://api.nuget.org/v3/index.json --name nuget.org
dotnet restore
```

**Note:** You might need to restart Unity for changes to take effect.

### Error: `Directory not found`

This means the project settings don't know where your ServerObjects folder is.

**Solution:**
- Go to `GPF -> Project Settings`
- Click the file browser button for "Server Objects Folder"
- Navigate to your ServerObjects folder (where HelloSO lives)

### Values Not Showing Up in UI

Debug checklist:
1. Is the value in the DataStore? (Check with DataStore Explorer)
2. If not in DataStore:
   - Is the field marked `[Syncable]` on the SO?
   - Is the SO itself marked `[Syncable]`?
   - Does the SO have `[DataStorePath]`?
3. If in DataStore:
   - Is the ViewBinding's DataPath correct? (Check Inspector)
   - Is the path properly aliased in your Controller?

---

**Ready for more?** Check out the [TUTORIALS](TUTORIALS.md) for complete working examples!

---

## Related Guides

- **[Glossary](GLOSSARY.md)** - GPF terminology reference
- **[Cheat Sheet](CHEATSHEET.md)** - Quick syntax reference
- **[Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md)** - Common ServerObject patterns
- **[ViewBindings Guide](advanced/viewbindings/INDEX.md)** - Complete UI binding documentation
- **[Testing Guide](guides/TESTING_GUIDE.md)** - Testing strategies and best practices
- **[Security Guide](guides/SECURITY_GUIDE.md)** - Security and validation
- **[Deployment Guide](deployment/DEPLOYMENT_GUIDE.md)** - Deploy to AWS

**[← Back to Documentation Index](README)**
