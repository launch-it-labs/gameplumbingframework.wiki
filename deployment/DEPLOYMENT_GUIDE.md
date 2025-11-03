# GPF Deployment Guide

**[Home](../README) > [Documentation](../README) > Deployment Guide**

This guide covers deploying GPF ServerObjects to AWS for production-ready, scalable backends.

---

## Overview

GPF provides two deployment modes:

1. **MockCloud (Simulated)** - Local development and testing
   - Runs entirely in Unity
   - Fast iteration
   - No network latency
   - Single process (can't test true multiplayer)

2. **AWS Fargate** - Production deployment
   - True remote server
   - Multi-region support
   - Horizontal scaling
   - Real multiplayer testing
   - Persistent storage

**Best Practice:** Develop with MockCloud until all tests pass, then deploy to AWS for multiplayer and persistence testing.

---

## Part 1: Setting Up AWS Deployment

### Prerequisites

Close Unity and restart your machine after installing these tools.

| Tool         | Verification Command | Required Version | Install Link |
| ------------ | -------------------- | ---------------- | ------------ |
| AWS CLI      | `aws --version`      | 2.0 or later     | [Get AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) |
| .NET SDK     | `dotnet --list-sdks` | 8.0 or later     | [Get .NET SDK](https://dotnet.microsoft.com/en-us/download) |

### Step 1: Create an AWS Account

If you don't have an AWS account, create one at [aws.amazon.com](https://aws.amazon.com).

**Note:** GPF uses AWS for streamlined development deployment. Production deployments can use Docker containers and be hosted anywhere.

### Step 2: Create an IAM User

1. **Log in to AWS Console**
   - Go to the [AWS Management Console](https://aws.amazon.com/console/)

2. **Access IAM**
   - Search for "IAM" in the AWS console search bar

3. **Create User**
   - Click `Users` → `Create User`
   - Name the user (e.g., `gpf_cli`)
   - **Do not** enable console access (not needed)

### Step 3: Assign Permissions

1. **Set Permissions**
   - Under "Set permissions", choose `Attach policies directly`
   - Attach the `AdministratorAccess` policy

   > **For Production:** Use a more refined policy. See [GPF AWS Permissions JSON](AWS_PERMISSIONS.md) for a custom inline policy with minimal required permissions.

2. **Review and Create**
   - Click through "Next" steps
   - Click "Create User"

### Step 4: Generate CLI Access Keys

1. **Create Access Keys**
   - Click on the user in the IAM Users list
   - Go to the `Security Credentials` tab
   - Click `Create access key`
   - Choose `Command Line Interface (CLI)`
   - Download the access keys (`.csv` file)

2. **Store Keys Securely**
   - Keep the Access Key ID and Secret Access Key safe
   - **Important:** They cannot be retrieved later

### Step 5: Configure AWS CLI

1. **Configure CLI Profile**

   Run in your terminal:
   ```bash
   aws configure --profile gpf_cli
   ```

   Enter:
   - **Access Key ID:** From the downloaded CSV
   - **Secret Access Key:** From the downloaded CSV
   - **Default region:** Choose closest to you (see table below)
   - **Output format:** `json`

   **Common Regions:**
   - North America: `us-east-1` (Virginia) or `us-west-2` (Oregon)
   - Europe: `eu-west-1` (Ireland) or `eu-central-1` (Frankfurt)
   - Asia Pacific: `ap-northeast-1` (Tokyo) or `ap-southeast-1` (Singapore)

2. **Verify Configuration**
   ```bash
   aws configure list --profile gpf_cli
   ```

### Step 6: Configure Unity for Remote Deployment

1. In Unity, navigate to `GPF → Stack Manager`

2. Click **Refresh** to load your AWS profiles

3. Choose the AWS Profile you set up (`gpf_cli`)

4. Add all regions you want to work with

5. Click **Scan** to populate previously deployed stacks

![Stack Manager](https://github.com/user-attachments/assets/ecdcd327-1977-4669-bdc4-089fc4460562)

---

## Part 2: Deploying Your First Stack

### Step 1: Deploy New Stack

1. In Unity, go to `GPF → Stack Manager`

2. Click `Deploy New`

3. **Configure Basic Settings:**
   - **Region:** Select your preferred AWS region
   - **Stack Name:** Choose a unique name (e.g., `mygame-dev-yourname`)
   - **Use DNS:** Uncheck for simplest setup
     - If you have a domain and certificate, you can enable this ([Setup Guide](https://www.youtube.com/watch?v=vTKGTy6vCSA))

![Deploy New Stack](https://github.com/user-attachments/assets/f00fd1bc-62d7-41ca-8425-b03bf538e4d5)

4. Click **Deploy**

**Deployment time:** 3-5 minutes

You can verify deployment in your AWS console under `CloudFormation`.

### Step 2: Run Tests Against Remote Server

1. **Switch Backend Mode**
   - Go to `GPF → Project Settings`
   - Set `Backend Type` to `Fargate`
   - Under "Stack", choose the stack you just deployed

![Backend Settings](https://github.com/user-attachments/assets/85febf04-3d1b-496e-91f3-9a56117ebe11)

2. **Run Tests**
   - Open Test Runner (`Window → General → Test Runner`)
   - Run your tests
   - Tests using Syncer will take slightly longer due to network latency

3. **Monitor in AWS Console**
   - Go to AWS Console → CloudFormation
   - Click into your stack
   - **Events Tab:** View all log messages
   - **Resources Tab:** See all AWS resources in the stack

![AWS Console](https://github.com/user-attachments/assets/de15de07-3069-4592-a27c-27bf8b87adb3)

---

## Part 3: Deployment Configuration

When deploying or redeploying a stack, you can configure various settings:

### Basic Settings

| Field        | Description |
| ------------ | ----------- |
| **Region**   | AWS region where your stack will run. Choose the region closest to your target audience for lowest latency. |
| **Stack Name** | Unique identifier for this stack. Example: `mygame-dev-alice` or `mygame-prod`. |
| **Use DNS**  | Whether to use a custom domain name. If unchecked, GPF provides a default URL. |
| **Choose Domain** | (If Use DNS enabled) Your registered domain name. |
| **Subdomain** | (If Use DNS enabled) Subdomain for this stack (e.g., `api` or `dev`). |
| **Choose Cert** | (If Use DNS enabled) SSL certificate for HTTPS. |

### Advanced Settings

| Field        | Description | Recommended For |
| ------------ | ----------- | --------------- |
| **vCPU**     | Fargate CPU allocation (0.25, 0.5, 1, 2, 4). Higher = more throughput. [Learn more](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html) | Start with 0.5, increase under load |
| **Memory**   | Fargate memory allocation. Must be compatible with vCPU choice. [Learn more](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) | Start with 1GB |
| **Clearable** | Whether users can easily clear state externally. | ✅ Dev/Test<br>❌ Production |
| **Enable REST** | Allow public traffic to REST endpoints built into your ServerObjects. | Enable if using REST APIs |
| **Enable QUIC** | Support QUIC protocol for lower latency. **Note:** Unity does not support QUIC; use with .NET Core clients only. | ❌ Unity projects<br>✅ .NET Core clients |
| **Clear storage on deploy** | Wipe all data when redeploying. Saves time in dev but destroys player data. | ✅ Dev/Test<br>❌ Production |
| **Send Exceptions to client** | Send server exception details to clients for debugging. **Security Risk:** Never enable in production. | ✅ Dev/Test<br>❌ Production |
| **Server Log Level** | Verbosity of server logs (TRACE, DEBUG, INFO, WARN, ERROR). | Dev: TRACE<br>Prod: WARN |
| **Limit AuthServers** | Configure which authentication servers to include. | Optional |
| **Environment Variables** | Custom environment variables accessible by ServerObjects. | For feature flags, config values |

### Deployment Ramifications

**Development Stacks:**
- Enable `Clearable` for easy state reset
- Enable `Send Exceptions to client` for debugging
- Enable `Clear storage on deploy` for clean testing
- Use TRACE or DEBUG log level
- Lower vCPU/memory to save costs

**Production Stacks:**
- Disable `Clearable` to protect player data
- Disable `Send Exceptions to client` (security risk)
- Disable `Clear storage on deploy` (data preservation)
- Use WARN or ERROR log level
- Scale vCPU/memory based on load testing

---

## Part 4: Managing Deployments

### Redeploying After ServerObject Changes

When you modify ServerObjects, you must redeploy:

1. In Unity, notice the **yellow indicator** in Stack Manager
   - This warns that SO code has changed

2. Click `Redeploy`

3. Click `Deploy` in the deploy window

4. Wait for deployment to complete

**Why?** GPF synchronizes ServerObjects between backend and frontend. Definitions must match exactly.

### Deactivating Stacks (Save Money!)

AWS charges ~$10/month per active stack. **Deactivate development stacks when not in use:**

1. Go to `GPF → Stack Manager`

2. Select your stack

3. Click `Deactivate`

**What happens:**
- ✅ Removes all AWS resources (no charges)
- ✅ Keeps configuration and compiled DLLs locally
- ✅ Can reactivate quickly

**Important:** If you change ServerObject code, do a full `Redeploy` instead of reactivating. This ensures SO definitions stay synchronized.

### Deleting Stacks Permanently

To completely remove a stack:

1. Go to `GPF → Stack Manager`

2. Select your stack

3. Click `Delete`

This removes:
- All AWS resources
- Local configuration
- Compiled DLLs

---

## Part 5: Using Environment Variables

Environment variables allow you to configure ServerObjects without code changes.

### Setting Environment Variables

1. In the Deploy window, expand **Advanced Settings**

2. Click `Environment Variables`

3. Add key-value pairs

**Example:**
```
FEATURE_NEW_MATCHMAKING=true
MAX_PLAYERS_PER_MATCH=8
DEBUG_MODE=false
```

### Accessing in ServerObjects

Use the standard .NET environment variable API:

```csharp
public class MyServerObject : ServerObject
{
    private void Handler(SomeMessage msg)
    {
        var maxPlayers = int.Parse(Environment.GetEnvironmentVariable("MAX_PLAYERS_PER_MATCH") ?? "4");
        var featureEnabled = bool.Parse(Environment.GetEnvironmentVariable("FEATURE_NEW_MATCHMAKING") ?? "false");

        if (featureEnabled)
        {
            // New matchmaking logic
        }
    }
}
```

**Best Practice:** Always provide default values with the `??` operator.

---

## Part 6: Multi-Region Deployment

Deploy the same game to multiple regions for global low-latency access:

1. In Stack Manager, click `Deploy New`

2. Choose a different region (e.g., `us-east-1`, `eu-west-1`, `ap-northeast-1`)

3. Use a different stack name (e.g., `mygame-prod-us`, `mygame-prod-eu`, `mygame-prod-asia`)

4. Deploy with the same configuration

**Client-side:** Use geo-location or let players choose their region at login.

---

## Troubleshooting

### Error: `Win32Exception: ApplicationName='aws'`

**Full error:**
```
Win32Exception: ApplicationName='aws', CommandLine='configure list-profiles --output json',
CurrentDirectory='', Native error= The system cannot find the file specified.
```

**Cause:** GPF can't locate the AWS CLI.

**Solution:**
1. Verify AWS CLI is installed: `aws --version`
2. If installed but error persists:
   - Go to `GPF → Project Settings`
   - Scroll to bottom
   - Set the AWS Path to your AWS CLI installation

### Error: `Client version does not match`

**Cause:** ServerObject code changed but stack wasn't redeployed.

**Solution:**
1. Go to `GPF → Stack Manager`
2. Click `Redeploy`
3. Wait for deployment to complete
4. Try again

### Error: `Directory not found`

**Cause:** Project settings don't know where ServerObjects are.

**Solution:**
1. Go to `GPF → Project Settings`
2. Set `Server Objects Folder` to your ServerObjects location

### Deployment Hangs or Fails

**Common causes:**
- AWS region quota exceeded
- Invalid credentials
- Network connectivity issues

**Solution:**
1. Check AWS Console → CloudFormation for detailed error messages
2. Verify AWS credentials: `aws configure list --profile gpf_cli`
3. Try a different region

### High AWS Costs

**Solution:**
- Deactivate unused stacks
- Use lower vCPU/memory for dev stacks
- Delete old test stacks
- Monitor usage in AWS Console → Billing Dashboard

---

## Next Steps

- **[Testing Guide](../guides/TESTING_GUIDE.md)** - Learn testing strategies for deployed stacks
- **[Architectural Patterns](../guides/ARCHITECTURAL_PATTERNS.md)** - Design scalable ServerObject systems
- **[Security Guide](../guides/SECURITY_GUIDE.md)** - Secure your production deployment

---

## AWS Resources Created by GPF

When you deploy a stack, GPF creates these AWS resources:

- **ECS Cluster** - Container orchestration
- **Fargate Tasks** - Serverless compute
- **S3 Bucket** - Persistent storage
- **CloudFormation Stack** - Infrastructure as code
- **VPC & Networking** - Isolated network environment
- **IAM Roles** - Service permissions
- **CloudWatch Logs** - Application logging

All resources are managed automatically. Deactivating the stack removes everything.

---

**Ready to deploy?** Follow the steps above and start testing with a real backend!

---

## Related Guides

- **[Quick Start Guide](../QUICKSTART.md)** - Build and test locally first
- **[Glossary](../GLOSSARY.md)** - Deployment terminology (Stack, DeployEnv)
- **[Testing Guide](../guides/TESTING_GUIDE.md)** - Test on MockCloud before deploying
- **[Security Guide](../guides/SECURITY_GUIDE.md)** - Production security checklist
- **[API Reference](../reference/API_REFERENCE.md)** - Environment variables reference

**[← Back to Documentation Index](../README)**
