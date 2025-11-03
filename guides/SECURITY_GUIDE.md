# GPF Security Guide

**[Home](../README) > [Documentation](../README) > Security Guide**

Security is critical in server-authoritative games. This guide covers GPF's security features and best practices for protecting your game from malicious actors.

**GPF v1.0 Production Security:** GPF has passed rigorous penetration testing by security professionals in commercial deployments. See [Production Readiness](PRODUCTION_READINESS.md) for validation details.

---

## Core Security Principles

### 1. Server Authority

**All game logic runs on the server.** Clients only:
- Display synchronized state
- Send input to the server
- Receive state updates

**Why This Matters:**
- Clients cannot modify game state directly
- Cheaters cannot manipulate local state to gain advantages
- All state changes are validated server-side

### 2. Zero Trust for Client Input

**Never trust data from clients.** Always validate.

❌ **Vulnerable:**
```csharp
[FromClient]
private void Handler(AddGold message)
{
    this.gold += message.amount; // Dangerous! Client controls amount
}
```

✅ **Secure:**
```csharp
[FromClient]
private void Handler(AddGold message)
{
    // Validate: Only allow positive, reasonable amounts
    if (message.amount <= 0 || message.amount > 100)
        return;

    this.gold += message.amount;
}
```

### 3. Trust Server-to-Server Messages

Messages sent between ServerObjects (without `[FromClient]`) can be trusted because:
- Clients cannot send these messages
- They cannot be intercepted or modified
- They're validated by your own ServerObject logic

**Only validate handlers marked `[FromClient]`.** Other handlers process trusted server messages.

---

## The [FromClient] Attribute

### What It Does

By default, message handlers **reject messages from clients**.

```csharp
// This handler ONLY accepts messages from other ServerObjects
private void Handler(SomeMessage msg)
{
    // Clients CANNOT send this message
}
```

To allow client messages, add `[FromClient]`:

```csharp
[FromClient] // Now clients can send this message
private void Handler(SomeMessage msg)
{
    // MUST validate message.* fields!
}
```

### Why This Is Important

Without `[FromClient]`, clients attempting to send the message will get an error:
```
HandlerDoesNotAcceptClientMessagesException
```

This prevents clients from:
- Triggering admin-only operations
- Sending server-to-server messages
- Exploiting unvalidated handlers

### Example: Coin Flipper

```csharp
[Syncable]
[Register("coin_player")]
public class CoinPlayerSO : ServerObject
{
    public const int FLIP_SECONDS = 1;

    public enum CoinState { HEADS, TAILS, FLIPPING }
    public CoinState state;

    public int currentStreak = 0;
    public int longestStreak = 0;
    public string username = "Anonymous";

    public class SetUsername : ServerObjectMessage
    {
        public string Username { get; set; }
    }

    [FromClient] // Client can set their username
    private void Handler(SetUsername message)
    {
        // Validate: Prevent abuse
        if (string.IsNullOrWhiteSpace(message.Username))
            return;
        if (message.Username.Length > 50)
            return;

        this.username = message.Username;

        // Update leaderboard (server-to-server message, no [FromClient] needed)
        this.Send(
            CoinLeaderboardSO.MainSoid,
            new CoinLeaderboardSO.SendScore
            {
                Score = this.longestStreak,
                Username = this.username
            }
        );
    }

    public class Flip : ServerObjectMessage { }

    [FromClient] // Client can flip the coin
    private void Handler(Flip message)
    {
        // Prevent rapid-fire flips (rate limiting)
        if (this.state != CoinState.FLIPPING)
        {
            this.state = CoinState.FLIPPING;

            // Send the result to ourselves after a delay
            // This message does NOT need [FromClient] because it's server-to-server
            this.Send(this.Id, new FlipResult(), FLIP_SECONDS);
        }
    }

    public class FlipResult : ServerObjectMessage
    {
        public bool IsHeads { get; set; }
    }

    // No [FromClient] - only the server can send this
    [MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
    public static void CoinFlipHook(FlipResult msg)
    {
        var rand = new Random();
        msg.IsHeads = rand.Next(2) == 0;
    }

    private void Handler(FlipResult message)
    {
        // This message came from ourselves, so it's trusted
        if (message.IsHeads)
        {
            this.currentStreak++;
            this.state = CoinState.HEADS;
        }
        else
        {
            this.currentStreak = 0;
            this.state = CoinState.TAILS;
        }

        if (this.currentStreak > this.longestStreak)
        {
            this.longestStreak = this.currentStreak;
            // Update leaderboard (trusted server message)
            this.Send(
                CoinLeaderboardSO.MainSoid,
                new CoinLeaderboardSO.SendScore
                {
                    Score = this.longestStreak,
                    Username = this.username
                }
            );
        }
    }
}
```

**Security Breakdown:**
- ✅ `SetUsername` has `[FromClient]` and validates input
- ✅ `Flip` has `[FromClient]` and prevents rapid-fire abuse
- ✅ `FlipResult` does NOT have `[FromClient]` (only server sends it)
- ✅ `FlipResult` handler trusts the data because it came from the server

---

## The [Syncable] Attribute

### What It Does

By default, ServerObject state **cannot be accessed by clients**.

```csharp
[Register("secret_data")]
public class SecretDataSO : ServerObject
{
    // Clients CANNOT sync to this SO
    // Clients CANNOT see this data
}
```

To make an SO visible to clients, add `[Syncable]`:

```csharp
[Register("player_data")]
[Syncable] // Now clients can sync to this SO
public class PlayerDataSO : ServerObject
{
    // Clients CAN see this data
}
```

### When to Use [Syncable]

✅ **Use [Syncable] when:**
- Clients need to display the data in UI
- Multiple clients need to observe the same state
- The data is not sensitive

❌ **Do NOT use [Syncable] when:**
- The SO contains secrets or sensitive data
- The SO contains admin-only data
- Only the server needs the data

### Example: Leaderboard Pattern

```csharp
// Private leaderboard - contains ALL player data
[Register("coin_leaderboard")]
public class CoinLeaderboardSO : ServerObject // No [Syncable]!
{
    // This dictionary contains sensitive data from all players
    // We don't want clients to see everyone's data
    public Dictionary<SOID<CoinPlayerSO>, LeaderboardRow> scores = new();

    // Handlers do NOT have [FromClient] - only server sends messages
    private void Handler(SendScore message)
    {
        this.scores[message.Source.GetSOID()] = new LeaderboardRow
        {
            username = message.Username,
            score = message.Score
        };

        // Send only top scores to the public view
        this.UpdatePublicView();
    }

    private void UpdatePublicView()
    {
        var topScores = this.scores
            .OrderByDescending(entry => entry.Value.score)
            .Take(TOP_SCORE_RETURN_LENGTH)
            .Select(entry => entry.Value)
            .ToArray();

        // Send to the public, syncable SO
        this.Send(
            new SOID<CoinTopScoresSO>(this.Id),
            new CoinTopScoresSO.SetTopScores { Scores = topScores }
        );
    }
}

// Public view - only top scores
[Register("coin_top_scores")]
[Syncable] // Clients CAN sync to this
[DataStorePath("sync.top_scores")]
public class CoinTopScoresSO : ServerObject
{
    // Only contains top N scores - safe to expose
    public LeaderboardRow[] topScores;

    public class SetTopScores : ServerObjectMessage
    {
        public LeaderboardRow[] Scores { get; set; }
    }

    // No [FromClient] - only the leaderboard SO sends this
    private void Handler(SetTopScores message)
    {
        this.topScores = message.Scores;
    }
}
```

**Security Breakdown:**
- ✅ `CoinLeaderboardSO` is NOT `[Syncable]` (contains sensitive data)
- ✅ `CoinTopScoresSO` IS `[Syncable]` (only public data)
- ✅ Clients cannot see full leaderboard data, only top scores
- ✅ This is the **View Pattern** - separate private and public data

---

## Input Validation Best Practices

### 1. Validate All Client Input

Every `[FromClient]` handler should validate:
- **Range checks:** Is the number reasonable?
- **Null/empty checks:** Is the string valid?
- **Length limits:** Is the string too long?
- **Format validation:** Is the data in the expected format?
- **Business logic:** Does this action make sense right now?

**Example:**

```csharp
[FromClient]
private void Handler(PurchaseItem message)
{
    // 1. Validate item ID exists
    if (!this.shop.Items.ContainsKey(message.ItemId))
        return;

    var item = this.shop.Items[message.ItemId];

    // 2. Validate price (prevent manipulation)
    if (message.Price != item.Price)
        return;

    // 3. Validate player has enough gold
    if (this.gold < item.Price)
        return;

    // 4. Validate quantity is reasonable
    if (message.Quantity <= 0 || message.Quantity > 100)
        return;

    // 5. Validate business logic (can player buy this item?)
    if (!this.CanPurchase(item))
        return;

    // All checks passed - process purchase
    this.gold -= item.Price * message.Quantity;
    this.inventory.Add(item, message.Quantity);
}
```

### 2. Validate in the Handler, Not the Hook

Hooks must be deterministic and cannot modify SO state. Validate in the handler:

❌ **Wrong:**
```csharp
[MessageHook]
public static void Validate(PurchaseItem msg)
{
    if (msg.Quantity <= 0) // Can't reject here!
        return;
}
```

✅ **Correct:**
```csharp
[FromClient]
private void Handler(PurchaseItem message)
{
    if (message.Quantity <= 0)
        return; // Reject in the handler
}
```

### 3. Rate Limiting

Prevent clients from flooding the server with requests:

```csharp
public DateTime lastActionTime;
public const double MIN_ACTION_INTERVAL = 1.0; // seconds

[FromClient]
private void Handler(PerformAction message)
{
    // Rate limit: 1 action per second
    var timeSinceLastAction = (message.timestamp - this.lastActionTime).TotalSeconds;
    if (timeSinceLastAction < MIN_ACTION_INTERVAL)
        return; // Too soon!

    this.lastActionTime = message.timestamp;

    // Process action
}
```

### 4. State Validation

Ensure the SO is in the correct state for the action:

```csharp
public enum GameState { Lobby, Playing, GameOver }
public GameState state;

[FromClient]
private void Handler(MakeMove message)
{
    // Can only make moves while playing
    if (this.state != GameState.Playing)
        return;

    // Can only move on your turn
    if (this.currentTurn != message.Source.GetSOID())
        return;

    // Process move
}
```

---

## MessageHook Security

### HookSecurity.SERVER_SECRET

Use when the message contains sensitive data that only the sending client should see:

```csharp
public class Login : ServerObjectMessage
{
    public string AuthToken { get; set; }
}

[MessageHook(HookSecurity.SERVER_SECRET)]
public static void InjectAuthToken(Login msg)
{
    // Get the auth token from the session
    // This data is NOT synced to other clients
    msg.AuthToken = GetAuthTokenFromSession();
}
```

**Use for:**
- Auth tokens
- Passwords
- Private keys
- Sensitive player data

### HookSecurity.SHARED_WITH_CLIENT

Use for non-sensitive operations that all synced clients should see:

```csharp
public class RollDice : ServerObjectMessage
{
    public int Result { get; set; }
}

[MessageHook(HookSecurity.SHARED_WITH_CLIENT)]
public static void RollHook(RollDice msg)
{
    var rand = new Random();
    msg.Result = rand.Next(1, 7); // All clients see the same result
}
```

**Use for:**
- Dice rolls
- Random events
- Public timestamps
- Non-sensitive random values

---

## OAuth Integration

GPF integrates with OAuth for secure authentication. Data is encrypted in transit using industry-standard protocols.

**Best Practices:**
- Use OAuth for player authentication
- Never store passwords in ServerObjects
- Use `HookSecurity.SERVER_SECRET` for auth tokens
- Implement session management
- Expire sessions after inactivity

---

## Production Security Checklist

Before deploying to production:

### ServerObject Code
- [ ] All `[FromClient]` handlers validate input
- [ ] No sensitive data in `[Syncable]` ServerObjects
- [ ] Rate limiting implemented for user actions
- [ ] State validation prevents invalid actions
- [ ] Sensitive data uses `HookSecurity.SERVER_SECRET`

### Deployment Settings
- [ ] `Send Exceptions to client` is **DISABLED** (leaks server details)
- [ ] `Clearable` is **DISABLED** (protects player data)
- [ ] `Clear storage on deploy` is **DISABLED** (preserves data)
- [ ] Server Log Level is WARN or ERROR (not TRACE/DEBUG)
- [ ] Environment variables don't contain secrets (use AWS Secrets Manager)

### Testing
- [ ] Tested with malicious input (negative numbers, empty strings, etc.)
- [ ] Tested rapid-fire requests (rate limiting)
- [ ] Tested unauthorized actions (wrong state, wrong player)
- [ ] Tested with modified client code (simulate hacking)

### Monitoring
- [ ] Set up CloudWatch alerts for suspicious activity
- [ ] Monitor for unusual traffic patterns
- [ ] Log all `[FromClient]` validation failures
- [ ] Review logs regularly for exploit attempts

---

## Common Vulnerabilities

### 1. Trusting Client-Provided Prices

❌ **Vulnerable:**
```csharp
[FromClient]
private void Handler(BuyItem message)
{
    this.gold -= message.Price; // Client controls price!
    this.inventory.Add(message.ItemId);
}
```

✅ **Secure:**
```csharp
[FromClient]
private void Handler(BuyItem message)
{
    var actualPrice = this.shop.GetPrice(message.ItemId);
    if (this.gold < actualPrice)
        return;
    this.gold -= actualPrice;
    this.inventory.Add(message.ItemId);
}
```

### 2. Missing State Validation

❌ **Vulnerable:**
```csharp
[FromClient]
private void Handler(Attack message)
{
    message.Target.TakeDamage(10); // Can attack anytime!
}
```

✅ **Secure:**
```csharp
[FromClient]
private void Handler(Attack message)
{
    if (this.state != PlayerState.InCombat)
        return;
    if (this.lastAttackTime + attackCooldown > message.timestamp)
        return; // Cooldown not elapsed
    message.Target.TakeDamage(10);
}
```

### 3. Exposing Sensitive Data

❌ **Vulnerable:**
```csharp
[Syncable] // All clients can see this!
[Register("admin_panel")]
public class AdminPanelSO : ServerObject
{
    public List<string> bannedPlayers; // Sensitive!
}
```

✅ **Secure:**
```csharp
[Register("admin_panel")] // No [Syncable]!
public class AdminPanelSO : ServerObject
{
    public List<string> bannedPlayers; // Only server sees this
}
```

### 4. No Rate Limiting

❌ **Vulnerable:**
```csharp
[FromClient]
private void Handler(SendChatMessage message)
{
    this.chatLog.Add(message.Text); // Spam attack!
}
```

✅ **Secure:**
```csharp
[FromClient]
private void Handler(SendChatMessage message)
{
    if ((message.timestamp - this.lastChatTime).TotalSeconds < 1.0)
        return; // Max 1 message per second
    this.lastChatTime = message.timestamp;
    this.chatLog.Add(message.Text);
}
```

---

## Summary

**Key Takeaways:**

1. **Use `[FromClient]` sparingly** - Only on handlers that need client input
2. **Always validate** - Never trust client data
3. **Use `[Syncable]` carefully** - Don't expose sensitive data
4. **Implement rate limiting** - Prevent abuse
5. **Validate state** - Ensure actions are legal in the current state
6. **Use the View Pattern** - Separate private data from public views
7. **Disable debug features in production** - No exception sending, no clear storage

**Remember:** Server authority + validation + proper use of attributes = secure game.

---

## Next Steps

- **[ARCHITECTURAL_PATTERNS.md](ARCHITECTURAL_PATTERNS.md)** - View Pattern for separating public/private data
- **[API_REFERENCE.md](../reference/API_REFERENCE.md)** - Complete attribute reference
- **[DEPLOYMENT_GUIDE.md](../deployment/DEPLOYMENT_GUIDE.md)** - Production deployment settings

---

**Security is not optional.** Follow these practices to protect your game and your players!

---

## Related Guides

- **[Quick Start Guide](../QUICKSTART.md)** - Build your first ServerObject
- **[Glossary](../GLOSSARY.md)** - Security-related terminology
- **[Architectural Patterns](ARCHITECTURAL_PATTERNS.md)** - View Pattern for hiding sensitive data
- **[Authentication Guide](AUTHENTICATION_GUIDE.md)** - OAuth and user authentication
- **[Testing Guide](TESTING_GUIDE.md)** - Testing security validations
- **[Attribute Reference](../reference/ATTRIBUTE_REFERENCE.md)** - Security attributes explained
- **[Deployment Guide](../deployment/DEPLOYMENT_GUIDE.md)** - Production security settings

**[← Back to Documentation Index](../README)**
