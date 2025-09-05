In this tutorial, we will create a `ServerObject` (or SO for short) called `HelloSO` whose state is simply a string field called `greeting`. The client will send a message with the word "World" up to `HelloSO`, and as a result our UI will automatically update to say "Hello World".

<!--
@TODO Update video
_Click the image below to watch the Hello World part 1 video on YouTube._
[![Server Development Video](https://img.youtube.com/vi/m7wiJUTi9OI/0.jpg)](https://www.youtube.com/watch?v=m7wiJUTi9OI)
-->

### Getting Started

1. Create a new Unity Project

2. Add the folder "ServerObjects" under Assets

3. Download and double click the [GPF Starter Package and install all components.](https://downloads.gameplumbers.com/GamePlumbingFramework.unitypackage).

4. Navigate to `Edit->Project Settings->Game Plumbing Framework` and set `Server Objects Folder` to `\ServerObjects` using the file browser.<br/>

![image](https://github.com/user-attachments/assets/a59d1209-7731-4d0c-8499-21413420a34e)

### Write SO

1.Right click on the `ServerObjects` folder you just created within the `Project` window and select `Create -> C# Script` and name it "HelloSO".

2.Open it and edit it so it looks like this:<br/>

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
            greeting = "Hello " + message.name;
        }

        public override string ToString()
        {
            return "greeting=" + this.greeting;
        }
    }
}
```

### Write SO Tests

1.Create an `Editor` folder in your Assets folder<br/>

2.Right click on the `Editor` folder you just created and select  `Create -> C# Script` and name it "HelloWorldSOUnit"

3.Open it and edit it so it looks like this:<br/>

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

4.Right click on the `Editor` folder again and select  `Create -> C# Script` and name it "HelloWorldTest"

5.Open it and edit it so it looks like this:<br/>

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

We've now used Unity's `Test Runner` to setup the two types of tests that GPF supports.   A unit Test is a simple way of checking the behavior of a simple SO and should always be written first.  A ServerObject test however will be more realistic and allow you to test the interactions between multiple SOs. 
 
### Developing HelloSO

To run the test:

1. Navigate to `GPF -> Project Settings` and set the `Backend Type` to `Simulated`.

2. Open Test Runner in the Unity Editor by clicking on `Window> General  > TestRunner`.

3. Right Click on `HelloWorldSOUnit` inside of Test Runner and select `Run`.<br/>

4. Observe that the test fails with the message.

```
System.Exception : You need to register type ServerObjects.HelloSO with the [Register()] attribute
```

5.Every `ServerObject` needs to be registered with a string that allows the system to associate IDs to Server Objects. Let's insert a line to do that on line 6 of `HelloSO.cs` so it looks like this:

```csharp
    [Register("hello")]
    public class HelloSO : ServerObject
```

6.Now re-run the test and observe the `Exception` in the test console:

```
GPF.ServerObjects.HandlerDoesNotAcceptClientMessagesException : Message Handler for MyNameIs in HelloSO does not accept message from client.
```

7. We can fix this by adding a `[FromClient]` right above the MyNameIs Message Handler.  GPF makes you whitelist any handlers that should be messaged by the client for security reasons.

```csharp
namespace HelloWorld.SOs
{
    using GPF.ServerObjects;

    [DataStorePath("sync.hello")]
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
            greeting = "Hello " + message.name;
        }
...
```

8.   Run the test again and observe the `Exception` in the test console:
```
Expected: "Hello World"
  But was:  "What's your name?"
```

9. This Exception is being thrown because we haven't implemented the logic to set greetings yet. Make the `Handler` on line 19 of `HelloSO` that looks like this:

```csharp
private void Handler(MyNameIs message)
{
    greeting = "Hello " + message.name;
}
```

10. Now re-run the test and observe that the test is green/passing.  However, remember that Unit Tests don't use much of game plumbing framework, and really just test the game logic within an SO.  We need to try an actual ServerObject Test. Right click on HelloWorldTest and click Run.

```
Syncer.GetServerObject Trying to sync not non-Syncable: hello/wPCpG8wXg99Y-59ZXbUOD3ftuf6EwJCQqBkCy2pvDMQ_ with type HelloSO
```

This occurs because on line 21 we called this code

```csharp
await syncer.Sync(helloSOID)
```

11. Here we are attempting to sync to a `HelloSO`. By default, the client can not sync to SOs. Enable this functionality by adding the `[Syncable]` attribute to the class, so it now looks like this:

```csharp
    [Syncable]
    [Register("hello")]
    public class HelloSO : ServerObject
```

12.  Now your test will pass and the full class will look like this:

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

Run the test again and it should turn green.

### Deploy SO
`ServerObjects` are made to be developed using a mock cloud, until they work, and at which point they should be deployed and ran remotely. In order to demonstrate this, we must now deploy our SOs.

Running GPF with mockcloud allows you to develop quickly locally, but at some point you will want to test multiplayer or persistence functionality for real and you will need a real remote server.  You can follow these instructions to set it up where you can easily deploy and manage servers using AWS from a Unity UI. You will need an AWS account though.
[Connecting to a remote server via AWS.](/launch-it-labs/gameplumbingframework/wiki/Setting-up-a-Remote-Server-Connection-with-Your-AWS-Account)

<center><h2>
    Congratulations! You've just built and deployed a ServerObject.</h2></center>

[Now go to Part 2 to hook up the UI](/launch-it-labs/gameplumbingframework/wiki/Quick-Start-part-2)


***

### Troubleshooting
#### Error

`Game Plumbing Framework Server Library Failed to Build`\
`Stage: Scanner ServerObjectFolder for class definitions`\
`Output:`\
`C:\Users\samli\GPFTestDec2024\Temp\GPFClassScanner\Program.csproj : error NU1101: Unable to find package MsgPack.Cli. No packages exist with this id in source(s): Microsoft Visual Studio Offline Packages`

#### Solution

In the terminal, run:

`dotnet nuget list source`\
`dotnet nuget add source https://api.nuget.org/v3/index.json --name [nuget.org](http://nuget.org/)`\
`dotnet restore`

Note: You might need to restart Unity for changes to take effect.