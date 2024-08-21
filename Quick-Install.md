# <center>Install GPF in 10 minutes</center>

## 1. Run Tests Locally

_Tested using Unity 2022.3.34f1

a. Download our [Coin Flipper Unity project here and unzip and open.](https://downloads.gameplumbers.com/Coin.zip)

d. Go to `GPF -> Project Settings` and set the `backend type` to `Simulated`

e. Open Unity Test Runner by going to `Window > General > Test Runner`.

f. Right click and run all of tests.

## 2. Install Tools

Now that we have GPF installed in our project and can develop locally, we want to give GPF the ability to rollout real backends  to a remote aws cloud.  To set up the backend you will need:

| Tool         | Verification command | Expected Version | Install Link                                                 |
| ------------ | -------------------- | ---------------- | ------------------------------------------------------------ |
| AWS CLI      | aws --version        | 2.0 or later     | <a href="https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html" target="_blank">Get AWS CLI</a> |
| .NET 7.0 SDK | dotnet --list-sdks   | 7.0(exactly)     | <a href="https://dotnet.microsoft.com/en-us/download/dotnet/7.0" target="_blank">Get .NET 7.0 SDK</a> |

## 3. Set up your AWS Account

Game Plumbing Framework uses Amazon Web Services (AWS) to make deploying backends quick and easy. This is only for development, as we can provide the docker so you can host the production environment where ever you like.

a.[Create an IAM user.  Put this user in the Admin Group. Then create access keys for that user ](https://www.youtube.com/watch?v=F9CoGojcviY)

b.[Download and configure the keys for that user onto your development machine.](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-creds)

## 4. Register your AWS account ID with us

_We use your AWS ID to ensure the stack is installed on the intended account and to track registrations. Your ID will be stored securely and not be shared_.

## AWS Registration Form

<form id="aws-form">
  <strong>
    <label for="name" class="aws-form-label">Name:
      <input id="name" type="text" required>
    </label>
  </strong>
  <br>
  <strong>
    <label for="email" class="aws-form-label">Email:
      <input id="email" type="email" required>
    </label>
  </strong>
  <br>
  <strong>
    <label for="awsid" class="aws-form-label">AWS ID:
      <input id="awsid" type="text" required pattern="\d{12}" title="AWS ID must be a 12-digit number">
    </label>
  </strong>
  <br>
  <input type="submit" id="submit-button" value="Submit" style="background-color: #21447c; color: #fff; padding: 10px 25px; border: none; text-transform: capitalize; font-size: 16px; border-radius: 5px; cursor: pointer;">
</form>

<div id="status-message" style="margin-top: 10px;"></div>

<script>
  document.getElementById('aws-form').addEventListener('submit', function(event) {
    event.preventDefault();

    var name = document.getElementById('name').value;
    var email = document.getElementById('email').value;
    var awsid = document.getElementById('awsid').value;

    // Simple email and AWS ID validation
    var emailPattern = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
    var awsIdPattern = /^\d{12}$/;

    if (!emailPattern.test(email)) {
      document.getElementById('status-message').innerText = "Invalid email address, please try again.";
      document.getElementById('status-message').style.color = "red";
      return;
    }

    if (!awsIdPattern.test(awsid)) {
      document.getElementById('status-message').innerText = "Invalid AWS ID, please try again.";
      document.getElementById('status-message').style.color = "red";
      return;
    }

    document.getElementById('status-message').innerText = "Submitting...";
    document.getElementById('status-message').style.color = "blue";

    fetch("https://nzulb1xx6e.execute-api.us-west-2.amazonaws.com/Prod/register", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ name: name, email: email, awsid: awsid }),
    })
    .then(response => {
      if (!response.ok) throw new Error("Server error");
      return response.json();
    })
    .then(data => {
      document.getElementById('status-message').innerText = "Key Sent. Check your inbox.";
      document.getElementById('status-message').style.color = "green";
    })
    .catch(error => {
      document.getElementById('status-message').innerText = "Something went wrong.";
      document.getElementById('status-message').style.color = "red";
    });
  });
</script>


## 5. Configure Unity for Remote Mode

Within the Unity Editor, Go to `GPF -> Stack Manager` , select the AWS Profile that we just configured, and paste your key into the API Key field.  

## 6. Deploy It!

As a quick sanity check to make sure everything has been setup properly, try to deploy a stack by selecting a region and Stack Name just to check.  Pressing `Deploy New` should kick off a 3-5 minute deploy process and will look like this when complete.

<br />

Once deployed, you can look at the stack in your AWS console inside of `CloudFormation`.

<br />

**<center>Congrats on deploying your GPF Remote Stack!</center>**

<br />

You will have to redeploy your stack whenever you change a `ServerObject` and want to test it remotely.

This table explains how to configure future deploys.

| Field                                | Description                                                  |
| ------------------------------------ | ------------------------------------------------------------ |
| Region                               | Allows you to choose the AWS region you want your stack to run in. |
| Stack Name                           | Any Unique name for this stack. For example, it could be your game name concatenated with the developer name. |
| Use DNS                              | Whether or not to use a Domain Name Server for the api. If you have one, use it. |
| Choose Domain                        | If you clicked "Use DNS" you will have to specify a domain.  |
| Subdomain                            | If you clicked "Use DNS" you will have to specify a sub-domain. |
| Choose Cert                          | If you clicked "Use DNS" you will have to specify a certificate. |
| Advanced-vCpu                        | Fargate vCpu setting. Learn more here https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html |
| Advanced- memory                     | Fargate memory setting. Learn more here https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html |
| Advanced - Enable REST               | You can create REST endpoints using GPF.  The port used for these calls does not accept public traffic by default.  Enabling REST will allow public traffic to hit REST endpoints you build into your ServerObjects. |
| Advanced - Clear storage on deploy   | Whether the server should clear all data on deployment. This can be save a little time on development environments and prevent chasing bugs that wont ever exist in production environments. This might even be ok for Alpha releases if players understand their accounts will be wiped time to time, but never a completely live game. |
| Advanced - Send Exceptions to client | Whether the server should send exceptions to the client. This is helpful for debugging but turning this setting on in prod will result in a security vulnerability. |
| Server Log Level                     | What level the server should log at.                         |
| Limit AuthServers                    | Configure which Auth servers to include on the server.       |
| Environment Variables                | Configure environment variables that ServerObjects will have access to. |

## 7. Run Unit Tests Remotely

We will now run all of our unit tests again, but remotely, on the stack we just deployed.

a.In the Unity Editor, go to `GPF -> Settings` and flip `Backend Type` to `Fargate`

b.Run the unit tests in `Test Runner` again. They should take a longer time since simulation time is and messages have to go over the network.

c.When the tests have all run you can look into your AWS console to see activity. You should be able to find the stack under CloudFormation. Clicking on resources in CloudFormation will let you go straight to the ECSCluster where you can view logs.

d.Reset remote state using `GPF -> Settings-> Stack Manager`.