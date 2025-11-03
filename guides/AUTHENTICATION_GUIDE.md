# GPF Authentication Guide

Complete guide to building authentication systems in GPF.

---

## Table of Contents

1. [Overview](#overview)
2. [IAuthClient Interface (Client-Side)](#iauthclient-interface-client-side)
3. [IAuthServer Interface (Server-Side)](#iauthserver-interface-server-side)
4. [[ClientSession] Attribute](#clientsession-attribute)
5. [JWT Generation in MessageHooks](#jwt-generation-in-messagehooks)
6. [Complete Example](#complete-example)
7. [Best Practices](#best-practices)

---

## Overview

GPF provides a flexible authentication system that allows you to:
- Validate JWT tokens
- Generate auth tokens in MessageHooks
- Implement request-response patterns
- Access environment variables for secrets

**Key Components:**
- `IAuthClient` - Client-side authentication interface
- `IAuthServer` - Server-side JWT validation interface
- `[ClientSession]` - Request-response attribute
- `IHookContext` - Access to environment variables
- MessageHooks - Generate tokens before handler runs

---

## IAuthClient Interface (Client-Side)

**Location:** `src/unity-gpf-client/Assets/GamePlumbing/Client/Syncer/IAuthClient.cs`

The `IAuthClient` interface defines how the client obtains and manages authentication tokens.

### Interface Definition

```csharp
public interface IAuthClient
{
    Task<string> GetAuthToken();     // Get JWT from auth service
    void OnError(string error);       // Handle auth errors
    string GetUniqueId();             // Extract unique user ID from token
    event Action signOut;             // Sign out event
    List<string> GetGroups();         // Extract user groups from token
}
```

### When to Implement IAuthClient

Implement `IAuthClient` when:
- Using custom authentication (OAuth, device ID, email/password, etc.)
- Integrating with external auth providers (Firebase, Auth0, etc.)
- Need to manage JWT tokens on the client

### Implementing IAuthClient

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using GPF;
using GPF.ServerObjects;

public class CustomAuthClient : IAuthClient
{
    private string token;
    private Syncer syncer;

    public event Action signOut;

    public CustomAuthClient(Syncer syncer)
    {
        this.syncer = syncer;
    }

    /// <summary>
    /// Called by GPF to get authentication token
    /// </summary>
    public async Task<string> GetAuthToken()
    {
        // Create unique SOID for auth ServerObject
        var authSOID = SOID.CreateUnique<AuthSO>();

        try
        {
            // Send session message (request-response pattern)
            var result = await this.syncer.SendSessionMessage(
                authSOID,
                new AuthSO.AuthRequest
                {
                    UserSecret = GetUserCredential() // Your auth logic
                }
            );

            // Store token for later use
            this.token = result.JWT;
            return result.JWT;
        }
        catch (Exception ex)
        {
            OnError($"Auth failed: {ex.Message}");
            return null;
        }
    }

    /// <summary>
    /// Extract unique user ID from JWT token
    /// Uses Registry.GetUniqueSuffix to parse JWT claims
    /// </summary>
    public string GetUniqueId()
    {
        // Registry.GetUniqueSuffix extracts fields from JWT
        // Second parameter is array of claim fields to concatenate
        return Registry.GetUniqueSuffix(this.token, new[] { "aud", "sub" });
    }

    /// <summary>
    /// Extract user groups from JWT token
    /// </summary>
    public List<string> GetGroups()
    {
        // Parse groups from token if needed
        // Or return empty list if no group-based auth
        return new List<string>();
    }

    /// <summary>
    /// Handle authentication errors
    /// </summary>
    public void OnError(string error)
    {
        Debug.LogError($"Auth Error: {error}");
        // Handle error (show UI, retry, etc.)
    }

    /// <summary>
    /// Trigger sign out
    /// </summary>
    public void SignOut()
    {
        this.token = null;
        signOut?.Invoke();
    }

    private string GetUserCredential()
    {
        // Your authentication logic here
        // Examples:
        // - Device ID: SystemInfo.deviceUniqueIdentifier
        // - User input: email/password
        // - External provider: Firebase token
        return "user_credential";
    }
}
```

### Using SendSessionMessage

`SendSessionMessage()` is the client-side method for request-response operations with `[ClientSession]` ServerObjects:

```csharp
// Send auth request and wait for response
var authSO = await syncer.SendSessionMessage(
    authSOID,
    new AuthSO.AuthRequest { UserSecret = "password123" }
);

// authSO now contains the response (with JWT field set by server)
var jwt = authSO.JWT;
```

**Key points:**
- Used with `[ClientSession]` ServerObjects
- Returns the ServerObject state after handler completes
- Blocks until server responds
- Throws exception on failure

### Registering IAuthClient

Pass your `IAuthClient` implementation when creating a Syncer:

```csharp
// Create syncer with custom auth client
var authClient = new CustomAuthClient(syncer);
var syncer = Syncer.CreateSyncer(authClient);
```

### Registry.GetUniqueSuffix

Utility method to extract fields from JWT tokens:

```csharp
// Extract "aud" and "sub" claims from JWT
var uniqueId = Registry.GetUniqueSuffix(jwtToken, new[] { "aud", "sub" });

// If JWT contains: { "aud": "myapp", "sub": "user123" }
// Result: "myapp_user123"
```

**Usage:**
- Extracts specified claims from JWT
- Concatenates them with underscore separator
- Used for generating unique user identifiers

---

## IAuthServer Interface (Server-Side)

**Location:** `src/server/SyncerServer/Impls/Auth/IAuthServer.cs`

The `IAuthServer` interface defines how GPF validates JWTs.

### Interface Definition

```csharp
public interface IAuthServer
{
    bool AuthorizeJWT(string jwt, out JWTInfo info);
}

public class JWTInfo
{
    public string UserId { get; set; }
    public string[] Groups { get; set; }
}
```

### Implementing IAuthServer

```csharp
using GPF.ServerObjects;
using Jose;

public class CustomAuthServer : IAuthServer
{
    // Environment variable key for JWT secret
    public const string SecretEnvVar = "JWT_SECRET";

    public bool AuthorizeJWT(string jwt, out JWTInfo info)
    {
        info = null;

        if (string.IsNullOrEmpty(jwt))
        {
            return false;
        }

        try
        {
            // Get secret from environment
            var secret = Environment.GetEnvironmentVariable(SecretEnvVar);
            if (string.IsNullOrEmpty(secret))
            {
                Console.WriteLine($"ERROR: {SecretEnvVar} not set");
                return false;
            }

            // Generate key from secret (e.g., using SHA256)
            var key = GenerateKey(secret);

            // Decode JWT
            var payload = JWT.Decode<Dictionary<string, object>>(jwt, key);

            if (!payload.TryGetValue("userId", out var userIdObj))
            {
                return false;
            }

            var userId = userIdObj.ToString();

            // Extract groups (optional)
            string[] groups = null;
            if (payload.TryGetValue("groups", out var groupsObj))
            {
                groups = ((object[])groupsObj).Select(g => g.ToString()).ToArray();
            }

            info = new JWTInfo
            {
                UserId = userId,
                Groups = groups ?? Array.Empty<string>()
            };

            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"JWT validation failed: {ex.Message}");
            return false;
        }
    }

    private byte[] GenerateKey(string secret)
    {
        using (var sha256 = SHA256.Create())
        {
            return sha256.ComputeHash(Encoding.UTF8.GetBytes(secret));
        }
    }
}
```

### Registering IAuthServer

In your server startup code:

```csharp
// Register your auth server implementation
ServiceLocator.Register<IAuthServer>(new CustomAuthServer());
```

---

## [ClientSession] Attribute

The `[ClientSession]` attribute marks a handler as a **request-response** operation. The framework handles session management automatically.

### How It Works

```csharp
public class AuthSO : ServerObject
{
    public class AuthRequest : ServerObjectMessage
    {
        public string UserSecret;
        public string JWT;  // Set by MessageHook
    }

    // This attribute makes the handler a request-response operation
    [ClientSession]
    public void Handler(AuthRequest msg)
    {
        // Handler can be EMPTY!
        // MessageHook already did everything
    }
}
```

### Why Empty Handler?

When using `[ClientSession]` with a MessageHook:

1. **MessageHook runs first** - Generates JWT, validates inputs
2. **Handler runs second** - Often empty, just completes the request
3. **Framework sends response** - Automatically sends response to client

**The pattern:**
- MessageHook does the work (generate JWT, call external services, etc.)
- Handler is just a placeholder to complete the request-response flow
- Client receives response automatically

### When to Use [ClientSession]

Use `[ClientSession]` when:
- Client expects immediate response
- Operation is synchronous (login, validate, etc.)
- No ongoing state changes needed
- Just need to return data to client

Don't use for:
- Fire-and-forget operations
- Ongoing state changes
- Messages that trigger workflows

---

## JWT Generation in MessageHooks

MessageHooks with `IHookContext` can access environment variables and generate JWTs.

### IHookContext Parameter

```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
public static void SecurityKeyCheck(AuthRequest msg, IHookContext context)
{
    // Access environment variables
    var secret = context.Env["JWT_SECRET"];

    if (string.IsNullOrEmpty(secret))
    {
        throw new Exception("JWT_SECRET not set");
    }

    // Generate JWT key
    var key = GenerateKey(secret);
    var userId = GetMD5(msg.UserSecret);

    var payload = new Dictionary<string, object>
    {
        {"userId", userId},
        {"exp", DateTimeOffset.UtcNow.AddHours(24).ToUnixTimeSeconds()}
    };

    var headers = new Dictionary<string, object>
    {
        {"typ", "JWT"}
    };

    // Encode JWT
    var token = Jose.JWT.Encode(payload, key, Jose.JwsAlgorithm.HS256, headers);

    // Set JWT on message (available in handler and sent to client)
    msg.JWT = token;
}
```

### IHookContext Properties

```csharp
public interface IHookContext
{
    Dictionary<string, string> Env { get; }  // Environment variables
    // Additional context properties...
}
```

### Hook Security for Auth

```csharp
// Server-only - JWT never sent to client in hook result
[MessageHook(HookSecurity.SERVER_SECRET)]
public static void GenerateJWT(AuthRequest msg, IHookContext context)
{
    msg.JWT = GenerateToken(msg.UserSecret, context.Env["JWT_SECRET"]);
}
```

**Why SERVER_SECRET:** JWT generation should never be visible to client. Only the final token is sent back.

---

## Complete Example

### Full Authentication Flow

```csharp
using System;
using System.Collections.Generic;
using System.Security.Cryptography;
using System.Text;
using GPF.ServerObjects;

[DataStorePath("sync.auth")]
[Syncable]
[Register("auth")]
public class AuthSO : ServerObject
{
    // User's JWT after successful auth
    public string jwt;

    /// <summary>
    /// Client sends this to authenticate
    /// </summary>
    public class AuthRequest : ServerObjectMessage
    {
        public string UserSecret;  // From client (password, device ID, etc.)
        public string JWT;         // Set by MessageHook
    }

    /// <summary>
    /// MessageHook: Generate JWT from user secret
    /// Runs BEFORE handler
    /// </summary>
    [MessageHook(HookSecurity.SERVER_SECRET)]
    public static void SecurityKeyCheck(AuthRequest msg, IHookContext context)
    {
        // Get server secret from environment
        var secret = context.Env["JWT_SECRET"];

        if (string.IsNullOrEmpty(secret))
        {
            throw new Exception("Environment variable JWT_SECRET not set");
        }

        // Generate key from secret
        var key = GenerateKey(secret);

        // Hash user secret to get userId
        var userId = GetMD5(msg.UserSecret);

        // Create JWT payload
        var payload = new Dictionary<string, object>
        {
            {"userId", userId},
            {"exp", DateTimeOffset.UtcNow.AddHours(24).ToUnixTimeSeconds()},
            {"groups", new[] { "users" }}  // Optional: user groups
        };

        var headers = new Dictionary<string, object>
        {
            {"typ", "JWT"}
        };

        // Encode JWT
        var token = Jose.JWT.Encode(payload, key, Jose.JwsAlgorithm.HS256, headers);

        // Set JWT on message
        msg.JWT = token;
    }

    /// <summary>
    /// Handler: Store JWT (hook already generated it)
    /// </summary>
    [FromClient]
    [ClientSession]  // Request-response pattern
    public void Handler(AuthRequest msg)
    {
        // Hook already generated JWT
        // Just store it
        this.jwt = msg.JWT;

        // Client automatically receives response with jwt field
    }

    private static string GetMD5(string input)
    {
        using (var md5 = MD5.Create())
        {
            var bytes = md5.ComputeHash(Encoding.UTF8.GetBytes(input));
            return BitConverter.ToString(bytes).Replace("-", "").ToLower();
        }
    }

    private static byte[] GenerateKey(string secret)
    {
        using (var sha256 = SHA256.Create())
        {
            return sha256.ComputeHash(Encoding.UTF8.GetBytes(secret));
        }
    }
}
```

### Auth Server Implementation

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Security.Cryptography;
using System.Text;
using GPF.ServerObjects;

public class CustomAuthServer : IAuthServer
{
    public const string SecretEnvVar = "JWT_SECRET";

    public bool AuthorizeJWT(string jwt, out JWTInfo info)
    {
        info = null;

        if (string.IsNullOrEmpty(jwt))
        {
            return false;
        }

        try
        {
            var secret = Environment.GetEnvironmentVariable(SecretEnvVar);
            if (string.IsNullOrEmpty(secret))
            {
                return false;
            }

            var key = GenerateKey(secret);

            // Decode and validate JWT
            var payload = Jose.JWT.Decode<Dictionary<string, object>>(jwt, key);

            if (!payload.TryGetValue("userId", out var userIdObj))
            {
                return false;
            }

            var userId = userIdObj.ToString();

            // Extract groups
            string[] groups = Array.Empty<string>();
            if (payload.TryGetValue("groups", out var groupsObj))
            {
                groups = ((object[])groupsObj).Select(g => g.ToString()).ToArray();
            }

            info = new JWTInfo
            {
                UserId = userId,
                Groups = groups
            };

            return true;
        }
        catch
        {
            return false;
        }
    }

    private byte[] GenerateKey(string secret)
    {
        using (var sha256 = SHA256.Create())
        {
            return sha256.ComputeHash(Encoding.UTF8.GetBytes(secret));
        }
    }
}
```

### Client Usage

```csharp
// Client sends auth request
await syncer.SendWait(authSO, new AuthSO.AuthRequest {
    UserSecret = "my_password_123"
});

// After handler completes, authSO.jwt is set
var jwt = authSO.jwt;
Console.WriteLine($"Authenticated! JWT: {jwt}");
```

---

## Best Practices

### 1. Environment Variables for Secrets

**✅ CORRECT:**
```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
public static void GenerateJWT(AuthRequest msg, IHookContext context)
{
    var secret = context.Env["JWT_SECRET"];  // From environment
    // ...
}
```

**❌ WRONG:**
```csharp
var secret = "hardcoded_secret_123";  // Never hardcode secrets!
```

### 2. SERVER_SECRET for Auth Hooks

**✅ CORRECT:**
```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]  // JWT generation never visible to client
public static void GenerateJWT(AuthRequest msg, IHookContext context)
```

**❌ WRONG:**
```csharp
[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]  // Client sees JWT generation!
```

### 3. Hash User Secrets

**✅ CORRECT:**
```csharp
var userId = GetMD5(msg.UserSecret);  // Hash for userId
```

**❌ WRONG:**
```csharp
var userId = msg.UserSecret;  // Raw password as userId!
```

### 4. Set Expiration

**✅ CORRECT:**
```csharp
var payload = new Dictionary<string, object>
{
    {"userId", userId},
    {"exp", DateTimeOffset.UtcNow.AddHours(24).ToUnixTimeSeconds()}  // Expires
};
```

**❌ WRONG:**
```csharp
var payload = new Dictionary<string, object>
{
    {"userId", userId}  // Never expires!
};
```

### 5. Empty Handler with [ClientSession]

**✅ CORRECT:**
```csharp
[ClientSession]
public void Handler(AuthRequest msg)
{
    this.jwt = msg.JWT;  // Just store result from hook
}
```

**❌ WRONG:**
```csharp
[ClientSession]
public void Handler(AuthRequest msg)
{
    // Don't regenerate JWT here - hook already did it!
    var newJWT = GenerateJWT(msg.UserSecret);  // WRONG!
}
```

### 6. Validate in IAuthServer

**✅ CORRECT:**
```csharp
public bool AuthorizeJWT(string jwt, out JWTInfo info)
{
    try
    {
        var payload = JWT.Decode<Dictionary<string, object>>(jwt, key);
        // Extract userId, validate expiration, check signature
        return true;
    }
    catch
    {
        return false;  // Invalid JWT
    }
}
```

---

## Environment Variables

Set these in your server environment:

```bash
# JWT secret (use strong random string in production)
JWT_SECRET=your_secret_key_here_minimum_32_chars

# Example production secret (use random generator)
JWT_SECRET=a9f8e7d6c5b4a3210fedcba9876543210abcdef
```

---

## Testing

```csharp
[Category("Auth")]
internal class AuthTest : ServerObjectTest
{
    public override async Task Run()
    {
        // Set environment variable for test
        Environment.SetEnvironmentVariable("JWT_SECRET", "test_secret_key_123456789012345");

        var syncer = CreateSyncer("testUser");
        var authSOID = SOID.CreateUnique<AuthSO>();
        var authSO = await syncer.Sync(authSOID);

        // Send auth request
        await syncer.SendWait(authSO, new AuthSO.AuthRequest {
            UserSecret = "my_password"
        });

        // Verify JWT was generated
        Assert.IsNotNull(authSO.jwt);
        Assert.IsTrue(authSO.jwt.Length > 0);

        // Verify JWT is valid
        var authServer = new CustomAuthServer();
        var valid = authServer.AuthorizeJWT(authSO.jwt, out var info);

        Assert.IsTrue(valid);
        Assert.IsNotNull(info);
        Assert.IsNotNull(info.UserId);
    }
}
```

---

## Common Patterns

### Pattern 1: User Registration + Auto-Login

```csharp
[ClientSession]
public void Handler(RegisterRequest msg)
{
    // Hook validates username, generates JWT
    this.username = msg.Username;
    this.jwt = msg.JWT;  // Auto-logged in
}
```

### Pattern 2: Session Refresh

```csharp
[ClientSession]
public void Handler(RefreshToken msg)
{
    // Hook validates old JWT, issues new one
    this.jwt = msg.NewJWT;
}
```

### Pattern 3: Multi-Factor Auth

```csharp
[MessageHook(HookSecurity.SERVER_SECRET)]
public static void Validate2FA(AuthRequest msg, IHookContext context)
{
    // Validate password
    var userId = ValidatePassword(msg.UserSecret);

    // Send 2FA code via external service
    var code = GenerateOTP();
    SendSMS(userId, code);

    // Store code for verification
    msg.OTPCode = code;
}
```

---

## Troubleshooting

### "JWT_SECRET not set"

**Problem:** Environment variable not configured

**Solution:**
```bash
# Linux/Mac
export JWT_SECRET="your_secret_key"

# Windows
set JWT_SECRET=your_secret_key

# Docker
docker run -e JWT_SECRET="your_secret_key" ...
```

### "JWT validation failed"

**Problem:** Secret mismatch between generation and validation

**Solution:** Ensure same JWT_SECRET used in both hook and IAuthServer

### "Empty handler not working"

**Problem:** Forgot `[ClientSession]` attribute

**Solution:**
```csharp
[ClientSession]  // Add this!
public void Handler(AuthRequest msg) { }
```

---

## Testing Authentication

For development and testing, you can implement a simple test IAuthServer without external dependencies.

### Complete Test IAuthServer Implementation

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Threading.Tasks;
using GPF.ServerObjects;

public class TestAuthServer : IAuthServer
{
    // Test configuration constants
    public const string Base64Key = "WbQs8GowdRX1zYCFi3/VuQ==";
    public const string audience = "test-auth-provider";
    public const string keyId = "test-auth-key-id";

    public string Id => "TEST";
    public bool Default => false;
    public AuthContext Context { get; set; }

    public async Task Refresh()
    {
        await Task.CompletedTask;
    }

    public ICollection<string> GetAudiences()
    {
        return new string[] { audience };
    }

    public object GetKey(string keyId)
    {
        // Return symmetric key from base64 string
        return Convert.FromBase64String(Base64Key);
    }

    public ICollection<string> GetKeyIds()
    {
        return new List<string>() { keyId };
    }

    public string GetUniqueId(string token)
    {
        // Extract unique ID from JWT using Registry.GetUniqueSuffix
        // Combines "aud" and "sub" claims with underscore
        return Registry.GetUniqueSuffix(token, new string[] { "aud", "sub" });
    }

    public List<string> GetGroups(string token)
    {
        // Extract groups from JWT token
        var result = new List<string>();
        var groups = Registry.GetField<object>(token, "groups");

        if (groups != null)
        {
            foreach (var group in groups as IEnumerable)
            {
                result.Add(group.ToString());
            }
        }

        return result;
    }
}
```

### Using Registry.GetUniqueSuffix

`Registry.GetUniqueSuffix` extracts and combines claims from a JWT token:

```csharp
// Extract "aud" and "sub" claims from JWT
var uniqueId = Registry.GetUniqueSuffix(token, new string[] { "aud", "sub" });

// Example JWT payload:
// { "aud": "test-auth-provider", "sub": "user123" }
//
// Result: "test-auth-provider_user123"
```

**Use cases:**
- Creating unique user identifiers that include app context
- Combining multiple claims for unique IDs
- Handling multi-tenant applications

### Using Registry.GetField<T>

`Registry.GetField<T>` extracts a specific claim from a JWT token:

```csharp
// Extract custom claim from JWT
var groups = Registry.GetField<object>(token, "groups");

// Example JWT payload:
// { "groups": ["admin", "users", "moderators"] }
//
// Result: object array containing ["admin", "users", "moderators"]
```

**Common usage:**
```csharp
public List<string> GetGroups(string token)
{
    var result = new List<string>();
    var groups = Registry.GetField<object>(token, "groups");

    if (groups != null)
    {
        foreach (var group in groups as IEnumerable)
        {
            result.Add(group.ToString());
        }
    }

    return result;
}
```

### Generating Test JWTs

Create a test JWT generator for your tests:

```csharp
using System;
using System.Collections.Generic;
using System.Text;

public static class TestJWTGenerator
{
    public static string GenerateTestJWT(string userId, string[] groups = null)
    {
        var key = Convert.FromBase64String(TestAuthServer.Base64Key);

        var payload = new Dictionary<string, object>
        {
            { "aud", TestAuthServer.audience },
            { "sub", userId },
            { "exp", DateTimeOffset.UtcNow.AddHours(24).ToUnixTimeSeconds() }
        };

        if (groups != null && groups.Length > 0)
        {
            payload["groups"] = groups;
        }

        var headers = new Dictionary<string, object>
        {
            { "typ", "JWT" },
            { "kid", TestAuthServer.keyId }
        };

        return Jose.JWT.Encode(payload, key, Jose.JwsAlgorithm.HS256, headers);
    }
}
```

### Using Test Auth in Tests

```csharp
[Category("Auth")]
internal class MyAuthTest : ServerObjectTest
{
    public override async Task Run()
    {
        // Register test auth server
        ServiceLocator.Register<IAuthServer>(new TestAuthServer());

        // Generate test JWT
        var jwt = TestJWTGenerator.GenerateTestJWT("user123", new[] { "admin", "users" });

        // Create syncer with test JWT
        var syncer = CreateSyncer("testUser", jwt);

        // Test authenticated operations
        var userSOID = new SOID<UserSO>("user123");
        var userSO = await syncer.Sync(userSOID);

        await syncer.SendWait(userSO, new UserSO.DoAuthenticatedAction());

        Assert.IsNotNull(userSO.lastAction);
    }
}
```

### Test Auth Server with Custom Claims

For more complex testing scenarios:

```csharp
public class TestRealisticAuthServer : IAuthServer
{
    public const string Base64Key = "WbQs8GowdRX1zYCFi3/VuQ==";
    public const string audience = "test-realistic-auth-provider";
    public const string keyId = "test-realistic-auth-key-id";

    public string Id => "TEST_REALISTIC";
    public bool Default => false;
    public AuthContext Context { get; set; }

    public async Task Refresh()
    {
        await Task.CompletedTask;
    }

    public ICollection<string> GetAudiences()
    {
        return new string[] { audience };
    }

    public object GetKey(string keyId)
    {
        return Convert.FromBase64String(Base64Key);
    }

    public ICollection<string> GetKeyIds()
    {
        return new List<string>() { keyId };
    }

    public string GetUniqueId(string token)
    {
        // More realistic: combine audience, sub, and maybe tenant
        return Registry.GetUniqueSuffix(token, new string[] { "aud", "sub" });
    }

    public List<string> GetGroups(string token)
    {
        // No groups in this simplified version
        return new List<string>();
    }
}
```

### Benefits of Test Auth Servers

**Advantages:**
- No external dependencies (Firebase, Auth0, etc.)
- Fast test execution
- Deterministic behavior
- Easy to test edge cases (expired tokens, missing claims, etc.)
- No network calls

**Best practices:**
1. **Use consistent test keys** - Same Base64Key across all tests
2. **Generate fresh JWTs** - Create new tokens for each test
3. **Test expiration** - Verify expired token handling
4. **Test missing claims** - Ensure graceful handling of malformed tokens
5. **Test groups** - Verify group-based authorization

### Testing Token Expiration

```csharp
public static string GenerateExpiredJWT(string userId)
{
    var key = Convert.FromBase64String(TestAuthServer.Base64Key);

    var payload = new Dictionary<string, object>
    {
        { "aud", TestAuthServer.audience },
        { "sub", userId },
        { "exp", DateTimeOffset.UtcNow.AddHours(-1).ToUnixTimeSeconds() } // Expired!
    };

    var headers = new Dictionary<string, object>
    {
        { "typ", "JWT" },
        { "kid", TestAuthServer.keyId }
    };

    return Jose.JWT.Encode(payload, key, Jose.JwsAlgorithm.HS256, headers);
}

// Test
[Category("Auth")]
internal class ExpiredTokenTest : ServerObjectTest
{
    public override async Task Run()
    {
        var authServer = new TestAuthServer();
        var expiredJWT = GenerateExpiredJWT("user123");

        // Should fail validation
        var valid = authServer.AuthorizeJWT(expiredJWT, out var info);
        Assert.IsFalse(valid, "Expired token should not be valid");
    }
}
```

---

## Next Steps

- See [API_REFERENCE.md](../reference/API_REFERENCE.md) for IHookContext details
- See [ATTRIBUTE_REFERENCE.md](../reference/ATTRIBUTE_REFERENCE.md) for [ClientSession] details
- See [CHEATSHEET.md](../CHEATSHEET.md) for MessageHook quick reference
- See [EXTERNAL_INTEGRATIONS.md](EXTERNAL_INTEGRATIONS.md) for production secret management
