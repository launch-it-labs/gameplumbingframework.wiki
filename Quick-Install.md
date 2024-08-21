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

## 3. Set Up Your AWS Account

The Game Plumbing Framework leverages Amazon Web Services (AWS) to simplify the deployment of development backends. This setup is intended for development purposes only. For production, we provide Docker containers, allowing you to host your environment wherever you prefer.

### 3.1 Create a New IAM User

To securely manage access to your AWS resources, you'll need to create a new IAM (Identity and Access Management) user.

1. **Sign in to the AWS Management Console:**
   - Navigate to [AWS Management Console](https://aws.amazon.com/console/).
   - Log in with your AWS account credentials.

2. **Access the IAM Dashboard:**
   - In the AWS Management Console, search for "IAM" in the search bar.
   - Select "IAM" to open the IAM Dashboard.

3. **Create a New User:**
   - In the left-hand menu, click on "Users," then click the "Add User" button.
   - Enter a user name, such as `gpf_cli`, or choose a name that suits your project.

### 3.2 Assign Permissions to the User

To allow the new IAM user to perform necessary operations, assign the `AdministratorAccess` policy.

1. **Set Permissions:**
   - Under "Set permissions," choose "Attach policies directly."
   - In the search bar, type `AdministratorAccess` and select the corresponding policy from the list.
   - Click "Next: Tags" (optional) and then "Next: Review."

2. **Review and Create User:**
   - Review the details to ensure everything is correct.
   - Click "Create user."

### 3.3 Generate CLI Access Keys

CLI (Command Line Interface) access keys are needed to interact with AWS services from your development environment.

1. **Create Access Keys:**
   - After creating the user, you will see an option to generate access keys.
   - Click "Create access key" to generate the keys.

2. **Download the Access Keys:**
   - Download the `.csv` file containing the Access Key ID and Secret Access Key.
   - **Important:** Store these keys securely. You won't be able to retrieve the Secret Access Key again.

### 3.4 Configure AWS CLI on Your Development Machine

To interact with AWS from your development environment, configure the AWS CLI with the access keys.

1. **Install AWS CLI (if not already installed):**
   - Follow the installation instructions for your operating system [here](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

2. **Configure AWS CLI:**
   - Open your terminal or command prompt.
   - Run the following command: 

     ```bash
     aws configure
     ```
   - Enter the Access Key ID and Secret Access Key when prompted.
   - Specify your preferred default region (e.g., `us-west-2`).
   - Set the default output format (e.g., `json`).

3. **Verify the Configuration:**
   - Run a simple AWS CLI command, such as:

     ```bash
     aws s3 ls
     ```
   - If configured correctly, the command should return a list of your S3 buckets (if any).

You’ve successfully set up your AWS account and configured CLI access for the Game Plumbing Framework!

## 4. Register your AWS account ID with us

_We use your AWS ID to ensure the stack is installed on the intended account and to track registrations. Your ID will be stored securely and not be shared_.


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

## 8. [Review code using our walkthrough.](https://github.com/launch-it-labs/gameplumbingframework/wiki/leaderboard_walkthrough)