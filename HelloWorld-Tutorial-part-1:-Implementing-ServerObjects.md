In this tutorial, we will create a `ServerObject` (or SO for short) called `HelloSO` whose state is simply a string field called `greeting`. The client will send a message with the word "World" up to `HelloSO`, and as a result our UI will automatically update to say "Hello World".

_Click the image below to watch the Hello World part 1 video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/m7wiJUTi9OI/0.jpg)](https://www.youtube.com/watch?v=m7wiJUTi9OI)

### Getting Started

1. Create a new Unity Project
2. Add the folder "ServerObjects" under Assets
3. Download and double click the GPF Starter Package and install all components.](https://downloads.gameplumbers.com/GamePlumbingFramework.unitypackage).
4. Navigate to `Edit->Project Settings->Game Plumbing Framework` and set `Project Path` to `Assets\ServerObjects` using the file browser.<br/>

### Write SO

1.Right click on the `ServerObjects` folder you just created within the `Project` window and select `Create -> GPF -> Server Object` and name it "HelloSO".

2.Open it and edit it so it looks like this:<br/>

```csharp
namespace HelloWorld.SOs
{
    using GPF.ServerObjects;

    [DataStorePath("sync.hellos")]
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

### Write SO Test

1.Create an `Editor` folder in your Assets folder<br/>

2.Right click on the `Editor` folder you just created and select `Create -> -> GPF -> Server Object Test` and name it "HelloWorldSOUnit"

3.Open it and edit it so it looks like this:<br/>

```csharpnamespace HelloWorldTests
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
            //probe.ClientSend(new HelloSO.MyNameIs { name = "World" });
            _ = await probe.ClientSend(new HelloSO.MyNameIs { name = "World" });
            // Now let's check to see things went as planned.
            Assert.That(probe.so.greeting, Is.EqualTo("Hello World"));
        }
    }
}

```

2.Right click on the `Editor` folder again and select `Create -> -> GPF -> Server Object Test` and name it "HelloWorldTest"

3.Open it and edit it so it looks like this:<br/>

```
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

            //get an ID
            var helloSOID = SOID.CreateUnique<HelloSO>();

            // get reference to helloSO
            var helloSO = await syncer.Sync(helloSOID);

            // Let's tell the SO our name so it can say hello to us.
            // Note  await syncer.SendUpdateWait doesn't return until the SO is updated.
            await syncer.SendWait(helloSO, new HelloSO.MyNameIs { name = "World" });

            // Now let's check to see things went as planned.
            Assert.That(helloSO.greeting, Is.EqualTo("Hello World"));
        }
    }
}

```

### Developing HelloSO

To run the test:
1. Navigate to `GPF -> Project Settings` and set the `Backend Type` to `Simulated`.
2.Open Test Runner in the Unity Editor by clicking on `Window> General  > TestRunner`.
3.Right Click on `HelloWorldTest` inside of Test Runner and select `Run`.<br/>
4.Observe that the test fails with the message.

```
System.Exception : You need to register type ServerObjects.HelloSO with the [Register()] attribute
```

4.Every `ServerObject` needs to be registered with a string that allows the system to associate IDs to Server Objects. Let's insert a line to do that on line 7 of `HelloSO.cs` so it looks like this:

```csharp
namespace HelloWorld.SOs
{
    [Register("hello")]
    public class HelloSO : ServerObject
```

5.Now re-run the test and observe the `Exception` in the test console:

```
Syncer.GetServerObject Trying to sync not non-Syncable: hello/wPCpG8wXg99Y-59ZXbUOD3ftuf6EwJCQqBkCy2pvDMQ_ with type HelloSO
```

This occurs because on line 18 we called this code

```csharp
await syncer.Sync(helloSOID)
```

6.Here we are attempting to sync to a `HelloSO`. By default, the client can not sync to SOs. Enable this functionality by adding the `[Syncable]` attribute to the class, so it now looks like this:

```csharp
namespace HelloWorld.SOs
{
    [Syncable]
    [Register("hello")]
    public class HelloSO : ServerObject
```

7.Run the test and observe the Exception:

```
Expected: "Hello World"
  But was:  "What's your name?"
```

8.This Exception is being thrown by the NUnit test framework and occurs because we haven't implemented the logic to set greetings yet. Add a `Handler` on line 14 of `HelloSO` that looks like this:

```csharp
void Handler(MyNameIs message)
{
    greeting = "Hello " + message.name;
}
```

Now, this line of code from the `HelloWorldTest`:

```csharp
await syncer.SendWait(helloSO, new HelloSO.MyNameIs { name = "World" });
```

will cause the new SO handler to be triggered and greeting to be updated.

9.Run the test and observe the Exception:

```
at HelloWorldTests.HelloWorldTest+<Run>d__0.MoveNext () [0x00125] in Assets\Apps\HelloWorld\Editor\HelloWorldTest.cs:25
--- End of stack trace from previous location where exception was thrown ---
...
---
Connection 1 open with connect time: 00:00:00.0739987. backlog: 2
hello/EtcuCK5qwl...:Method with params ServerObjects.HelloSO+MyNameIs not allowed to handle messages from WSS_CLIENT.
...
```

this test still doesn't pass and this line in the list of exceptions tells us why

```
ServerObjects.HelloSO+MyNameIs not allowed to handle messages from WSS_CLIENT.
```

It's because, by default, SOs don't handle messages from the client, so our handler was never run. 10. Enable this ability by adding the `[FromClient]` attribute to the method. Once you do that, your test will pass and the full class will look like this:

```csharp
using GPF.ServerObjects;

namespace HelloWorld.SOs
{
    [Syncable]
    [Register("hello")]
    public class HelloSO : ServerObject
    {
        public string greeting = "What's your name?";

        public class MyNameIs : ServerObjectMessage {
            public string name;
        }

        [FromClient]
        void Handler(MyNameIs message)
        {
            greeting = "Hello " + message.name;
        }

        public override SOID ID { get; set; }
    }
}
```

Run the test again and it should turn green.

### Now you will need to follow these instructions to make sure we can deploy to a remote server. 
[Connecting to a remote server.](https://github.com/launch-it-labs/gameplumbingframework/wiki/Connecting-to-Remote-Server)

### Deploy SO

`ServerObjects` are made to be developed using a mock cloud, until they work, and at which point they should be deployed and ran remotely. In order to demonstrate this, we must now deploy our SOs.

Simply go to the Unity Menu `GPF -> Deploy Server`

### Test SO Remotely

1.Now that the SO is up, switch to remote mode: In the Unity editor, go to `GPF -> Settings` and set `Backend Type` to `Cloud`.

2.Clear the DB: in the Unity editor, go to `GPF -> Clear Remote DB`

3.Run the unit test again and observe it turn green on the server.

<center><h2>
    Congratulations! You've just built and deployed a ServerObject.</h2></center>
