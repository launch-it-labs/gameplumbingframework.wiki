# <center>Install GPF in 10 Minutes</center>

## 1. Run Tests Locally

*Tested with Unity 2022.3.34f1*

- **Download and Setup**: 
1. Create a new Unity Project
2. Add the folder "ServerObjects" under Assets
3. Download and double click the GPF Starter Package to install it.  Install all components. ](https://downloads.gameplumbers.com/GamePlumbingFramework.unitypackage).
- **Configure Backend**: Navigate to `GPF -> Project Settings` and set the `Backend Type` to `Simulated`.
- **Run Tests**: Open the Test Runner via `Window > General > Test Runner`, right-click, and run all tests.

## 2. Install Required Tools

To enable remote backend deployment on AWS, install these tools:

| Tool         | Verification Command | Required Version | Install Link |
| ------------ | -------------------- | ---------------- | ------------ |
| AWS CLI      | `aws --version`      | 2.0 or later     | <a href="https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html" target="_blank">Get AWS CLI</a> |
| .NET 7.0 SDK | `dotnet --list-sdks` | 7.0              | <a href="https://dotnet.microsoft.com/en-us/download/dotnet/7.0" target="_blank">Get .NET 7.0 SDK</a> |

## 3. Set Up Your AWS Account

We use AWS to streamline development backend deployment. This setup is for development only; for production, we recommend Docker containers.

### 3.1 Create an IAM User

- **Log in to AWS**: Go to the [AWS Management Console](https://aws.amazon.com/console/) and log in.
- **Access IAM**: Search for "IAM" in the AWS console search bar and select it.
- **Add New User**: Click "Users" > "Add User", name the user (e.g., `gpf_cli`), and set permissions (see below).

### 3.2 Assign Permissions

- **Permissions**: Under "Set permissions", attach the `AdministratorAccess` policy.
- **Review and Create**: Proceed through the "Next" steps and click "Create User".

### 3.3 Generate CLI Access Keys

- **Create Keys**: After creating the user, generate and download the access keys (`.csv` file).
- **Store Keys Securely**: Keep the Access Key ID and Secret Access Key safe; they cannot be retrieved later.

### 3.4 Configure AWS CLI

- **Install CLI**: [Install the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) if not already installed.
- **Configure CLI**: Run `aws configure` in your terminal, input your access keys, choose a default region, and set the output format.
- **Verify Configuration**: Test with `aws s3 ls` to ensure proper configuration.

## 4. Register Your AWS Account ID

_We use your AWS ID to ensure the correct installation and track registrations. Your ID is stored securely and not shared._
[Register here](https://gpf-public.s3.us-west-2.amazonaws.com/registration_form.html)

## 5. Configure Unity for Remote Mode

In Unity, navigate to `GPF -> Stack Manager`, select the AWS Profile you setup (gpf_cli), and enter your API Key.

## 6. Deploy It!

Deploy your stack by choosing a region and Stack Name, then click `Deploy New`. This process takes 3-5 minutes. Verify the deployment in your AWS console under `CloudFormation`.

**<center>Congrats on deploying your GPF Remote Stack!</center>**

You’ll need to redeploy whenever you modify a `ServerObject` for remote testing.

[Learn about configuring future deployments here.](https://github.com/launch-it-labs/gameplumbingframework/wiki/Deploy-Configurations)

## 7. Run Unit Tests Remotely

- **Set Backend to Fargate**: Go to `GPF -> Settings` and switch `Backend Type` to `Fargate`.
- **Run Tests**: Run the unit tests in `Test Runner` again. These may take longer due to network delays.
- **Monitor AWS**: Check your AWS console for activity in the `CloudFormation` section, particularly in the ECSCluster logs.
- **Reset Remote State**: Use `GPF -> Settings -> Stack Manager`.

## 8. [Go Through the Hello World Tutorial](https://github.com/launch-it-labs/gameplumbingframework/wiki/HelloWorld-Tutorial-part-1:-Implementing-ServerObjects/)
