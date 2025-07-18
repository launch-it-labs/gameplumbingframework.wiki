## 1. If you have not installed the GPF package, install it.
- **Download and Setup**: 
1. Create a new Unity Project
2. Add the folder "ServerObjects" under Assets
3. Download and double click the GPF Starter Package to install it.  Install all components. ](https://downloads.gameplumbers.com/GamePlumbingFramework.unitypackage).

## 2. Install Required Tools
Close Unity. Restart your machine after installation.
To enable remote backend deployment on AWS, install these tools:

| Tool         | Verification Command | Required Version | Install Link |
| ------------ | -------------------- | ---------------- | ------------ |
| AWS CLI      | `aws --version`      | 2.0 or later     | <a href="https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html" target="_blank">Get AWS CLI</a> |
| .NET SDK | `dotnet --list-sdks` | 8.0  or later           | <a href="https://dotnet.microsoft.com/en-us/download" target="_blank">Get .NET SDK</a> |

## 3. Set Up Your AWS Account

We use AWS to streamline development backend deployment. This setup is for development only; (production can use Docker containers and be hosted anywhere).

### 3.1 Create an IAM User

- **Log in to AWS**: Go to the [AWS Management Console](https://aws.amazon.com/console/) and log in.
- **Access IAM**: Search for "IAM" in the AWS console search bar and select it.
- **Add New User**: Click "Users" > "Create User", name the user (e.g., `gpf_cli`).  
-- You will not need this user to have console access.

### 3.2 Assign Permissions
- **Permissions**: Under "Set permissions", Choose `Attach policies directly` and attach the `AdministratorAccess` policy.
-  *If you want a more refined policy, you can add [this policy](https://github.com/launch-it-labs/gameplumbingframework/wiki/GPF-%E2%80%90-AWS-Permissions-JSON) as a custom inline policy instead.
- **Review and Create**: Proceed through the "Next" steps and click "Create User". 

### 3.3 Generate CLI Access Keys

- **Create Keys**: After creating the user, click on the user in the IAM `Users` list, then click the `Security Credentials` tab and click `Create access key` and choose `Command Line Interface (CLI)` and generate and download the access keys (`.csv` file).
- **Store Keys Securely**: Keep the Access Key ID and Secret Access Key safe; they cannot be retrieved later.

### 3.4 Configure AWS CLI
- **Configure CLI**: Run `aws configure --profile gpf_cli` in your local terminal, input the Access Key ID and AWS Secret Access Key from the downloaded csv (they should also present in the aws console UI), choose a default region to whichever region is closest to you, and set the output format to `json`.

Common `region` choices based on location:
North America: us-east-1 (Virginia) or us-west-2 (Oregon)
Europe: eu-west-1 (Ireland) or eu-central-1 (Frankfurt)
Asia Pacific: ap-northeast-1 (Tokyo) or ap-southeast-1 (Singapore)

- **Verify Configuration**: Test with `aws iam list-attached-user-policies --profile gpf_cli` to ensure proper configuration.

## 4. Register Your AWS Account ID

_We use your AWS ID to ensure the correct installation and track registrations. Your ID is stored securely and not shared._
[Register here](https://gpf-public.s3.us-west-2.amazonaws.com/registration_form.html)

## 5. Configure Unity for Remote Mode

In Unity, navigate to `GPF -> Stack Manager`.  Click Refresh so your profiles load. Choose the AWS Profile you setup (gpf_cli), and enter your API Key that you received from letstalk@gameplumbers.com.  Then add all regions you are interested in working with.

![image](https://github.com/user-attachments/assets/ad939774-ead8-4785-ac70-afe3c9950d5d)


## 6. Deploy It!
Under stack manager click `Deploy New` to deploy a new stack.
- You will need to select a region and come up with a stack name.
- The simplest way is to not "Use DNS".  
- If you have a domain and certificate setup, you can "Use DNS" and select the domain.  [Here is how to setup a domain and certificate](https://www.youtube.com/watch?v=vTKGTy6vCSA)  

![image](https://github.com/user-attachments/assets/f00fd1bc-62d7-41ca-8425-b03bf538e4d5)


This process takes 3-5 minutes. Verify the deployment in your AWS console under `CloudFormation`.

**<center>Congrats on deploying your GPF Remote Stack!</center>**

You’ll need to redeploy whenever you modify a `ServerObject` for remote testing.

[Learn about configuring future deployments here.](/launch-it-labs/gameplumbingframework/wiki/Deploy-Configurations)

## 7. Run Unit Tests Remotely

- **Set Backend**: Go to `GPF -> Settings` and switch `Backend Type` to `Fargate`. Under stack choose the stack you just deployed
![image](https://github.com/user-attachments/assets/85febf04-3d1b-496e-91f3-9a56117ebe11)

- **Run Tests**: Run the unit tests in `Test Runner` again. Tests that use Syncer (eg HelloWorldTest) will take slightly longer due to network delays.
- **Monitor AWS**: You can also check your AWS console for activity in the `CloudFormation` section.  Clicking into the stack will give you tabs for "Events" (all of the log messages) and "Resources" ( a list of all of the AWS resources that went into the stack)
![image](https://github.com/user-attachments/assets/de15de07-3069-4592-a27c-27bf8b87adb3)

If you were following the hello world tutorial, you can now go to [part 2 and learn how to hook up UI](/launch-it-labs/gameplumbingframework/wiki/Quick-Start-part-2)


## 8. Deactivate
Once you deploy a stack AWS will start billing you at around $10 a month if you choose to keep the stack up.  We recommend "Deactivating" development stacks when your not testing to save money.  You can do this from Unity, just go to `GPF -> Stack Manager` and make sure all stacks are deactivated when you don't need to use them.  Deactivating removes every trace of the stack from AWS so you don't get charged but leaves the configuration and compiled DLLS locally so you can reactivate deactivated stacks relatively quickly.  If you change Server Object code though, you should do a full redeploy because the only way GPF can synchronize serverobjects from the backend to the frontend is if the definitions for those server objects match.

## 9. Trouble Shooting 
If you receive this error
`Win32Exception: ApplicationName='aws', CommandLine='configure list-profiles --output json', CurrentDirectory='', Native error= The system cannot find the file specified.`

Then either the aws cli was not properly installed on your computer, or GPF can't locate it in the default location.  You can specify the location within Unity by going to `GPF -> Project Settings` and scrolling to the bottom and setting the AWS Path.