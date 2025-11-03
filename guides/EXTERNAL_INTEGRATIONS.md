# External Integrations Guide

This guide covers how to integrate external services with GPF, including secure secret management, API calls, and third-party service integration.

## Table of Contents

- [Overview](#overview)
- [Secure Secret Management](#secure-secret-management)
- [Environment Variables with Hooks](#environment-variables-with-hooks)
- [AWS Secrets Manager Integration](#aws-secrets-manager-integration)
- [HTTP/REST API Integration](#httprest-api-integration)
- [Best Practices](#best-practices)

---

## Overview

Production applications often need to:
- Access secrets (API keys, database passwords, third-party credentials)
- Call external REST APIs
- Integrate with cloud services (AWS, Firebase, etc.)
- Handle environment-specific configuration

GPF provides patterns for secure integration with external services.

---

## Secure Secret Management

### The Problem

**Never hardcode secrets in your code:**

```csharp
// ❌ BAD - Secrets in code
public class BadExample : ServerObject
{
    private const string API_KEY = "sk_live_abc123..."; // DON'T DO THIS!
    private const string DATABASE_PASSWORD = "password123"; // NEVER!
}
```

**Why this is dangerous:**
- Secrets are visible in source control
- Secrets are in compiled binaries
- No way to rotate secrets without redeploying
- Different environments (dev/staging/prod) need different secrets

### The Solution: Environment Variables + Hooks

GPF allows you to inject environment variables securely using **MessageHooks** with `HookSecurity.SERVER_SECRET`.

---

## Environment Variables with Hooks

### HookSecurity.SERVER_SECRET

This special hook security level allows you to inject server-side environment variables into messages **before** they're processed, but **after** client validation.

**How it works:**
1. Client sends a message (potentially empty)
2. Server validates the client
3. **Hook injects environment variables** from server config
4. Handler receives message with secrets populated
5. Client never sees the secrets

### Basic Pattern

```csharp
using GPF.ServerObjects;

[Register("secure_service")]
public class SecureServiceSO : ServerObject
{
    public class SecretRequest : ServerObjectMessage
    {
        // These fields will be populated by the hook
        public string apiKey;
        public string databasePassword;
        public string deploymentEnv;
    }

    // Hook runs BEFORE handler, injects secrets from environment
    [MessageHook(HookSecurity.SERVER_SECRET)]
    private static void InjectSecrets(SecretRequest msg, IHookContext context)
    {
        msg.apiKey = context.Env["API_KEY"];
        msg.databasePassword = context.Env["DATABASE_PASSWORD"];
        msg.deploymentEnv = context.Env["DEPLOYMENT_ENV"];
    }

    [FromClient]
    public async Task Handler(SecretRequest msg)
    {
        // msg now contains secrets from environment variables
        // Client never sent or received these values

        await this.UseSecret(msg.apiKey, msg.databasePassword);
    }

    private async Task UseSecret(string apiKey, string password)
    {
        // Use secrets to call external services
        // ...
    }
}
```

### Environment-Specific Configuration

Use environment variables to handle dev vs production:

```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
private static void InjectConfig(SecretRequest msg, IHookContext context)
{
    msg.deploymentEnv = context.Env["DEPLOYMENT_ENV"]; // "Development" or "Production"
    msg.apiEndpoint = context.Env["API_ENDPOINT"];
    msg.apiKey = context.Env["API_KEY"];
}

public async Task Handler(SecretRequest msg)
{
    if (msg.deploymentEnv == "Production")
    {
        // Use production API
        await this.CallProductionAPI(msg.apiEndpoint, msg.apiKey);
    }
    else
    {
        // Use dev/mock API
        await this.CallDevAPI(msg.apiEndpoint);
    }
}
```

### Setting Environment Variables

Environment variables are set in your server configuration (outside GPF code):

**Docker:**
```dockerfile
ENV DEPLOYMENT_ENV=Production
ENV API_KEY=sk_live_abc123...
ENV DATABASE_PASSWORD=secure_password_here
```

**Kubernetes:**
```yaml
env:
  - name: DEPLOYMENT_ENV
    value: "Production"
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: api-secrets
        key: api-key
```

**Local Development (.env file):**
```
DEPLOYMENT_ENV=Development
API_KEY=sk_test_xyz789...
DATABASE_PASSWORD=dev_password
```

---

## AWS Secrets Manager Integration

For production deployments, use AWS Secrets Manager to store and rotate secrets automatically.

### AWS Secrets Utility

```csharp
using System.Threading.Tasks;
#if !UNITY_2017_1_OR_NEWER
using System;
using System.IO;
using Amazon;
using Amazon.SecretsManager;
using Amazon.SecretsManager.Model;
#endif

namespace MyGame.Secrets
{
    public static class AwsSecretUtil
    {
        public static async Task<string> GetSecret(string secretName, string region)
        {
            var secret = "";

#if !UNITY_2017_1_OR_NEWER
            // Server-side only (not Unity client)
            IAmazonSecretsManager client = new AmazonSecretsManagerClient(
                RegionEndpoint.GetBySystemName(region)
            );

            var request = new GetSecretValueRequest
            {
                SecretId = secretName,
                VersionStage = "AWSCURRENT"
            };

            try
            {
                var response = await client.GetSecretValueAsync(request);

                if (response.SecretString != null)
                {
                    secret = response.SecretString;
                }
                else
                {
                    // Handle binary secrets
                    var memoryStream = response.SecretBinary;
                    var reader = new StreamReader(memoryStream);
                    secret = System.Text.Encoding.UTF8.GetString(
                        Convert.FromBase64String(reader.ReadToEnd())
                    );
                }
            }
            catch (DecryptionFailureException)
            {
                // KMS key issue
                throw;
            }
            catch (ResourceNotFoundException)
            {
                // Secret doesn't exist
                throw;
            }
#else
            // Unity client - return fake secret for local testing
            await Task.Yield();
            secret = "fake_secret_for_unity";
#endif
            return secret;
        }
    }
}
```

### Using AWS Secrets Manager

```csharp
[Register("aws_secret_example")]
public class AwsSecretExampleSO : ServerObject
{
    public class FetchSecret : ServerObjectMessage
    {
        public string deploymentEnv;
        public string secretName;
        public string secretRegion;
        public string devSecret; // Fallback for development
    }

    [MessageHook(HookSecurity.SERVER_SECRET)]
    private static void InjectSecretIds(FetchSecret msg, IHookContext context)
    {
        msg.deploymentEnv = context.Env["DEPLOYMENT_ENV"];
        msg.secretName = context.Env["SECRET_NAME"];
        msg.secretRegion = context.Env["SECRET_REGION"];
        msg.devSecret = context.Env["DEV_SECRET"];
    }

    [FromClient]
    public async Task Handler(FetchSecret msg)
    {
        string secret;

        if (msg.deploymentEnv == "Production")
        {
            // Production: Use AWS Secrets Manager
            secret = await AwsSecretUtil.GetSecret(msg.secretName, msg.secretRegion);
        }
        else if (!string.IsNullOrEmpty(msg.devSecret))
        {
            // Development: Use environment variable
            secret = msg.devSecret;
        }
        else
        {
            // Fallback: Use embedded secret for local testing
            secret = "embedded_test_secret";
        }

        // Use the secret
        await this.UseSecret(secret);
    }

    private async Task UseSecret(string secret)
    {
        // Call external API with secret
        // ...
    }
}
```

### Environment Configuration for AWS

```bash
# Production
DEPLOYMENT_ENV=Production
SECRET_NAME=my-app/api-key
SECRET_REGION=us-east-1

# Development
DEPLOYMENT_ENV=Development
DEV_SECRET=sk_test_local_key
```

---

## HTTP/REST API Integration

### Basic HTTP Request

```csharp
using System.Net.Http;
using System.Threading.Tasks;
using GPF.ServerObjects;

[Register("api_caller")]
public class ApiCallerSO : ServerObject
{
    public class CallAPI : ServerObjectMessage
    {
        public string apiKey;
    }

    [MessageHook(HookSecurity.SERVER_SECRET)]
    private static void InjectApiKey(CallAPI msg, IHookContext context)
    {
        msg.apiKey = context.Env["API_KEY"];
    }

    [FromClient]
    public async Task Handler(CallAPI msg)
    {
        var result = await this.MakeApiCall(msg.apiKey);

        // Send result back to client
        this.Send(this.Id, new ApiResponse { data = result });
    }

    private async Task<string> MakeApiCall(string apiKey)
    {
        var httpClient = new HttpClient();
        var request = new HttpRequestMessage(HttpMethod.Post, "https://api.example.com/data");

        // Add authentication
        request.Headers.Add("Authorization", $"Bearer {apiKey}");

        // Add body
        request.Content = new StringContent(
            "{\"query\": \"data\"}",
            System.Text.Encoding.UTF8,
            "application/json"
        );

        try
        {
            var response = await httpClient.SendAsync(request);
            response.EnsureSuccessStatusCode();

            return await response.Content.ReadAsStringAsync();
        }
        catch (HttpRequestException ex)
        {
            this.Logger.Error($"API call failed: {ex.Message}");
            return null;
        }
    }

    public class ApiResponse : ServerObjectMessage
    {
        public string data;
    }

    public void Handler(ApiResponse msg)
    {
        // Process response
    }
}
```

### Async Request Pattern with User Feedback

```csharp
[DataStorePath("sync.api_user")]
[Syncable]
[Register("api_user")]
public class ApiUserSO : ServerObject
{
    public string lastResult;
    public bool isLoading;

    public class RequestData : ServerObjectMessage { }

    [FromClient]
    public void Handler(RequestData msg)
    {
        this.isLoading = true;

        // Trigger async request in separate ServerObject
        var requestSOID = new SOID<ApiRequestSO>(this.Id.Suffix);
        this.Send(requestSOID, new ApiRequestSO.FetchData());
    }

    public class DataReceived : ServerObjectMessage
    {
        public string result;
    }

    public void Handler(DataReceived msg)
    {
        this.isLoading = false;
        this.lastResult = msg.result;
    }
}

[Register("api_request")]
public class ApiRequestSO : ServerObject
{
    public class FetchData : ServerObjectMessage
    {
        public string apiKey;
    }

    [MessageHook(HookSecurity.SERVER_SECRET)]
    private static void InjectApiKey(FetchData msg, IHookContext context)
    {
        msg.apiKey = context.Env["API_KEY"];
    }

    public async Task Handler(FetchData msg)
    {
        var result = await this.CallExternalAPI(msg.apiKey);

        // Send result back to user
        var userSOID = new SOID<ApiUserSO>(this.Id.Suffix);
        this.Send(userSOID, new ApiUserSO.DataReceived { result = result });
    }

    private async Task<string> CallExternalAPI(string apiKey)
    {
        // Make HTTP request
        // ...
        return "api_result";
    }
}
```

---

## Best Practices

### 1. Never Expose Secrets to Clients

```csharp
// ✅ GOOD - Secret stays on server
[MessageHook(HookSecurity.SERVER_SECRET)]
private static void InjectSecret(MyMessage msg, IHookContext context)
{
    msg.secret = context.Env["SECRET"];
}

public async Task Handler(MyMessage msg)
{
    // Use secret server-side only
    await this.CallAPI(msg.secret);

    // Don't send secret to client!
    this.Send(this.Id, new Response { success = true }); // No secret here
}

// ❌ BAD - Don't send secrets to client
public void Handler(MyMessage msg)
{
    this.Send(this.Id, new Response { secret = msg.secret }); // NEVER!
}
```

### 2. Use Environment-Specific Configuration

```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
private static void InjectConfig(ConfigMessage msg, IHookContext context)
{
    msg.env = context.Env["DEPLOYMENT_ENV"];
    msg.apiUrl = context.Env["API_URL"];
    msg.apiKey = context.Env["API_KEY"];
}

public async Task Handler(ConfigMessage msg)
{
    if (msg.env == "Production")
    {
        // Production: Use real API
        await this.CallProductionAPI(msg.apiUrl, msg.apiKey);
    }
    else if (msg.env == "Staging")
    {
        // Staging: Use staging API
        await this.CallStagingAPI(msg.apiUrl, msg.apiKey);
    }
    else
    {
        // Development: Use mock/local API
        await this.CallMockAPI();
    }
}
```

### 3. Handle API Failures Gracefully

```csharp
private async Task<string> CallAPIWithRetry(string apiKey)
{
    int maxRetries = 3;
    int delayMs = 1000;

    for (int i = 0; i < maxRetries; i++)
    {
        try
        {
            var httpClient = new HttpClient();
            var request = new HttpRequestMessage(HttpMethod.Get, "https://api.example.com");
            request.Headers.Add("Authorization", $"Bearer {apiKey}");

            var response = await httpClient.SendAsync(request);
            response.EnsureSuccessStatusCode();

            return await response.Content.ReadAsStringAsync();
        }
        catch (HttpRequestException ex)
        {
            this.Logger.Warning($"API call failed (attempt {i + 1}/{maxRetries}): {ex.Message}");

            if (i < maxRetries - 1)
            {
                await Task.Delay(delayMs * (i + 1)); // Exponential backoff
            }
            else
            {
                this.Logger.Error("API call failed after all retries");
                throw;
            }
        }
    }

    return null;
}
```

### 4. Validate Environment Variables

```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
private static void InjectAndValidate(SecretMessage msg, IHookContext context)
{
    msg.apiKey = context.Env["API_KEY"];
    msg.databaseUrl = context.Env["DATABASE_URL"];

    // Validate required environment variables
    if (string.IsNullOrEmpty(msg.apiKey))
    {
        throw new Exception("API_KEY environment variable is not set!");
    }

    if (string.IsNullOrEmpty(msg.databaseUrl))
    {
        throw new Exception("DATABASE_URL environment variable is not set!");
    }
}
```

### 5. Use Conditional Compilation for Server-Only Code

```csharp
#if !UNITY_2017_1_OR_NEWER
// Server-only code (won't compile in Unity client)
using Amazon.SecretsManager;
using Microsoft.EntityFrameworkCore;
#endif

public async Task<string> GetSecret(string name)
{
#if !UNITY_2017_1_OR_NEWER
    // Server-side: Use real AWS Secrets Manager
    var client = new AmazonSecretsManagerClient();
    var response = await client.GetSecretValueAsync(new GetSecretValueRequest
    {
        SecretId = name
    });
    return response.SecretString;
#else
    // Unity client: Return mock secret
    await Task.Yield();
    return "mock_secret_for_client";
#endif
}
```

---

## Complete Example: Secure Third-Party API Integration

Here's a complete example showing all the patterns together:

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using GPF.ServerObjects;

// User-facing ServerObject
[DataStorePath("sync.payment_user")]
[Syncable]
[Register("payment_user")]
public class PaymentUserSO : ServerObject
{
    public string lastTransactionId;
    public bool isProcessing;

    public class ProcessPayment : ServerObjectMessage
    {
        public decimal amount;
    }

    [FromClient]
    public void Handler(ProcessPayment msg)
    {
        if (msg.amount <= 0)
        {
            this.Logger.Error("Invalid payment amount");
            return;
        }

        this.isProcessing = true;

        // Trigger payment processing in separate ServerObject
        var paymentSOID = new SOID<PaymentProcessorSO>(this.Id.Suffix);
        this.Send(paymentSOID, new PaymentProcessorSO.ProcessPayment { amount = msg.amount });
    }

    public class PaymentComplete : ServerObjectMessage
    {
        public string transactionId;
        public bool success;
    }

    public void Handler(PaymentComplete msg)
    {
        this.isProcessing = false;

        if (msg.success)
        {
            this.lastTransactionId = msg.transactionId;
            this.Logger.Log($"Payment successful: {msg.transactionId}");
        }
        else
        {
            this.Logger.Error("Payment failed");
        }
    }
}

// Server-only payment processor (handles secrets)
[Register("payment_processor")]
public class PaymentProcessorSO : ServerObject
{
    public class ProcessPayment : ServerObjectMessage
    {
        public decimal amount;

        // Injected by hook
        public string deploymentEnv;
        public string apiKey;
        public string apiUrl;
    }

    [MessageHook(HookSecurity.SERVER_SECRET)]
    private static void InjectPaymentConfig(ProcessPayment msg, IHookContext context)
    {
        msg.deploymentEnv = context.Env["DEPLOYMENT_ENV"];
        msg.apiKey = context.Env["PAYMENT_API_KEY"];
        msg.apiUrl = context.Env["PAYMENT_API_URL"];

        // Validate
        if (string.IsNullOrEmpty(msg.apiKey))
        {
            throw new Exception("PAYMENT_API_KEY not configured!");
        }
    }

    public async Task Handler(ProcessPayment msg)
    {
        try
        {
            string transactionId;

            if (msg.deploymentEnv == "Production")
            {
                // Production: Real payment API
                transactionId = await this.CallPaymentAPI(msg.apiUrl, msg.apiKey, msg.amount);
            }
            else
            {
                // Development: Mock payment
                transactionId = $"test_{Guid.NewGuid()}";
                this.Logger.Log($"Mock payment processed: {transactionId}");
            }

            // Notify user of success
            var userSOID = new SOID<PaymentUserSO>(this.Id.Suffix);
            this.Send(userSOID, new PaymentUserSO.PaymentComplete
            {
                transactionId = transactionId,
                success = true
            });
        }
        catch (Exception ex)
        {
            this.Logger.Error($"Payment processing failed: {ex.Message}");

            // Notify user of failure
            var userSOID = new SOID<PaymentUserSO>(this.Id.Suffix);
            this.Send(userSOID, new PaymentUserSO.PaymentComplete
            {
                transactionId = null,
                success = false
            });
        }
    }

    private async Task<string> CallPaymentAPI(string apiUrl, string apiKey, decimal amount)
    {
        var httpClient = new HttpClient();
        var request = new HttpRequestMessage(HttpMethod.Post, $"{apiUrl}/charge");

        request.Headers.Add("Authorization", $"Bearer {apiKey}");
        request.Content = new StringContent(
            $"{% raw %}{{\"amount\": {amount}, \"currency\": \"USD\"}}{% endraw %}",
            System.Text.Encoding.UTF8,
            "application/json"
        );

        var response = await httpClient.SendAsync(request);
        response.EnsureSuccessStatusCode();

        var responseBody = await response.Content.ReadAsStringAsync();

        // Parse transaction ID from response
        // (simplified - use JSON parser in real code)
        return Guid.NewGuid().ToString();
    }
}
```

---

## Related Documentation

- [AUTHENTICATION_GUIDE.md](AUTHENTICATION_GUIDE.md) - Authentication patterns
- [SECURITY_GUIDE.md](SECURITY_GUIDE.md) - Security best practices
- [ADVANCED_PATTERNS.md](../advanced/ADVANCED_PATTERNS.md) - Advanced ServerObject patterns
- [ATTRIBUTE_REFERENCE.md](../reference/ATTRIBUTE_REFERENCE.md) - All GPF attributes including HookSecurity

---

## Summary

**Key Takeaways:**

1. **Use HookSecurity.SERVER_SECRET** - Inject environment variables securely via hooks
2. **Never hardcode secrets** - Use environment variables for all sensitive data
3. **Environment-specific config** - Different secrets for dev/staging/production
4. **AWS Secrets Manager** - Use for production secret rotation
5. **Keep secrets server-side** - Never send secrets to clients
6. **Handle failures gracefully** - Retry logic, error handling, user feedback

With these patterns, you can securely integrate any external service with your GPF application!
