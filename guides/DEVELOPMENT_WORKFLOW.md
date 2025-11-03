# Development Workflow Guide

**[Home](../README) > [Documentation](../README) > Development Workflow Guide**

GPF streamlines the process of building features. It emphasizes testability and enforces a clean separation between state and view.

The sequence of steps below provides guidance for breaking up a feature into tasks.

---

## Feature Development Phases

1. **Design SOs**
2. **Develop SOs**
3. **Test SOs**
4. **Hook Up UI (ViewBindings)**
5. **Test Feature**

---

## Phase Breakdown

| Phase | Role | Description |
|-------|------|-------------|
| **1. Design SOs** | Architect | The major nouns of your domain are good candidates to be `ServerObjects`. Design out what state each SO is responsible for, the messages they receive, the payloads within those messages, and how handling those messages should impact that SO's state. Your own design document can be laid out with sequence diagrams and tables like our [Coin Flipper Leaderboard Walkthrough](../tutorials/coin-flipper-walkthrough.md). |
| **2. Develop SOs** | Sr. Dev | Create unit tests to check whether the SOs implement their design correctly. Run these tests against the simulated backend and build out SOs until all tests pass. See [Architectural Patterns](ARCHITECTURAL_PATTERNS.md) and [Testing Guide](TESTING_GUIDE.md). |
| **3. Test SOs** | Dev | Once your tests pass locally you will want to deploy your `ServerObjects` and test them against your unit tests against the real cloud. See [Deployment Guide](../deployment/DEPLOYMENT_GUIDE.md). |
| **4. Hook Up UI** | UI Dev | Once your SOs are working correctly, it's time to hook them up to UI. At this point, the feature can be handed off to UI Developers for completion. Use the supplied `ViewBindings` and the inspector panel to bind to the properties on the SOs you want the UI to reflect. See [ViewBindings Guide](../advanced/viewbindings/INDEX.md). |
| **5. Test Feature** | QA/Dev | Once your UI is hooked up, you can create several test accounts using the test account UI to help you with play-through tests. Our test account system lets you load old accounts or create new ones when testing locally. It also allows you to enable and disable progress saving, so you can create test accounts that target different parts of your game. |

---

## Phase 1: Design ServerObjects

**Critical:** This phase must be completed before writing any code. Design decisions made here determine the architecture of your entire system.

### Step 1: Identify Use Cases

Start by listing all the user actions and system behaviors:
- User joins matchmaking
- User accepts match invitation
- Match starts countdown
- User submits move
- Match determines winner
- Leaderboard updates

### Step 2: Identify Domain Objects

The major nouns of your domain are good candidates to be ServerObjects:
- **Player Account**
- **Match**
- **Matchmaker**
- **Leaderboard**
- **Inventory**
- **Guild/Clan**

### Step 3: Create Message Sequence Diagrams

**Before writing any code**, create sequence diagrams showing message flow between ServerObjects. This is essential for team approval and design validation.

Use sequence diagrams to visualize SO interactions (lifelines = ServerObjects):

```mermaid
sequenceDiagram
    Client->>PlayerSO: JoinMatchmaking
    PlayerSO->>MatchmakerSO: AddPlayer
    MatchmakerSO->>MatchmakerSO: CreateMatch
    MatchmakerSO->>PlayerSO: MatchFound
    PlayerSO->>MatchSO: JoinMatch
```

**Get diagrams approved by team before proceeding to Step 4.**

### Step 4: Define ServerObject State

For each ServerObject identified in diagrams, define:

**1. Fields** - What state does this SO manage?
```csharp
public class PlayerSO : ServerObject
{
    public string username;
    public int level;
    public MatchState matchState;  // IDLE, IN_QUEUE, IN_MATCH
}
```

**2. Messages** - What messages does it receive (from diagrams)?
```csharp
public class JoinMatchmaking : ServerObjectMessage { }
public class MatchFound : ServerObjectMessage {
    public SOID<MatchSO> MatchId { get; set; }
}
```

**3. Handler Logic** - How does each message update state?
```
JoinMatchmaking handler:
- Validate: player must be IDLE
- Set matchState = IN_QUEUE
- Send AddPlayer to MatchmakerSO
```

### Design Documents

See our walkthroughs for complete examples:
- [Coin Flipper Leaderboard Walkthrough](../tutorials/coin-flipper-walkthrough.md)
- [Matchmaker Walkthrough](../tutorials/matchmaker-walkthrough.md)

**Deliverable:** Approved sequence diagrams + state definitions for each ServerObject

---

## Phase 2: Develop ServerObjects

### Test-Driven Development

1. **Write a failing test** - Define expected behavior
2. **Implement the handler** - Make the test pass
3. **Refactor** - Clean up code
4. **Repeat** - For each message handler

### Unit Test Example

```csharp
[Category("Player")]
internal sealed class PlayerSOUnit : ServerObjectUnitTest
{
    public override async Task Run()
    {
        var probe = SOUnitTester<PlayerSO>.Create();

        // Test message handling
        await probe.ClientSend(new PlayerSO.SetUsername { Name = "Alice" });

        // Verify state updated
        Assert.That(probe.so.username, Is.EqualTo("Alice"));
    }
}
```

### Key Resources

- **[Architectural Patterns](ARCHITECTURAL_PATTERNS.md)** - PlayerSO, Singleton, View patterns
- **[Security Guide](SECURITY_GUIDE.md)** - Validate `[FromClient]` messages
- **[Testing Guide](TESTING_GUIDE.md)** - Unit and integration testing
- **[Cheat Sheet](../CHEATSHEET.md)** - Quick syntax reference

---

## Phase 3: Test ServerObjects

### Local Testing (MockCloud)

**Advantages:**
- Fast iteration (no deployment)
- Full-stack debugging in Unity
- Breakpoints in ServerObject code
- Deterministic testing

**How:**
1. Set backend to `Simulated` mode: `Unity Editor -> GPF -> Settings -> Backend Type`
2. Run unit tests: `Window -> General -> Test Runner`
3. Debug with breakpoints in ServerObject code

### Real Server Testing

**When to Use:**
- After MockCloud tests pass
- To verify multiplayer behavior
- To test networking/latency
- Before production deployment

**How:**
1. Deploy your stack: See [Deployment Guide](../deployment/DEPLOYMENT_GUIDE.md)
2. Set backend to `Remote` mode
3. Run integration tests against real server
4. Test with multiple clients

### Verification Checklist

- [ ] All unit tests pass on MockCloud
- [ ] All integration tests pass on real server
- [ ] Security validation works (invalid inputs rejected)
- [ ] DataStore shows correct data (use DataStore Explorer)
- [ ] No exceptions in server logs

---

## Phase 4: Hook Up UI

### ViewBindings Approach

GPF uses **ViewBindings** to declaratively bind DataStore paths to UI elements.

**Best Practice:** Bind DataStore paths to UI fields using ViewBindings rather than programmatically getting/setting data.

### Steps

1. **Create Controller Script**
   ```csharp
   public class MyController : MonoBehaviour
   {
       private Syncer syncer;

       void Start()
       {
           syncer = new Syncer();
           // Add aliases for easier DataStore paths
           syncer.AddAlias("player", playerSOID);
       }
   }
   ```

2. **Add ViewBindings to GameObjects**
   - Select GameObject in Hierarchy
   - Add ViewBinding component (e.g., `ExampleTextVB`)
   - Set DataPath (e.g., `player.username`)

3. **Connect Events**
   - Button clicks → Controller methods
   - Controller methods → `syncer.Send()`

### UI Examples

| UI Element | ViewBinding | DataPath |
|------------|-------------|----------|
| Username Text | TextVB | `player.username` |
| Score Text | TextVB | `player.score` |
| Leaderboard List | ListVB | `player.leaderboard` |
| State UI | SelectChildVB | `player.state` |

### Key Resources

- **[ViewBindings Guide](../advanced/viewbindings/INDEX.md)** - Complete UI integration guide
- **[DataStore Sync](DATASTORE_SYNC.md)** - How data flows to UI
- **DataStore Explorer** - `GPF -> DataStore Explorer` to inspect data

---

## Phase 5: Test Feature

### Test Account System

GPF provides a test account system for local testing:
- Load old accounts
- Create new test accounts
- Enable/disable progress saving
- Target different parts of your game

### Manual Testing Checklist

- [ ] UI displays correct initial state
- [ ] UI updates when data changes
- [ ] User input flows correctly to ServerObjects
- [ ] State transitions work as expected
- [ ] Error states handled gracefully

### Multiplayer Testing

1. Deploy to real server
2. Build standalone client
3. Run Unity Editor + standalone simultaneously
4. Verify data syncs across clients
5. Test edge cases (disconnections, timeouts)

### Performance Testing

- Monitor server response times
- Check for memory leaks
- Verify UI performance with many updates
- Test with realistic data volumes

---

## Workflow Diagram

```mermaid
graph TD
    A[Design SOs] --> B[Write Unit Tests]
    B --> C[Implement SOs]
    C --> D{Tests Pass?}
    D -->|No| C
    D -->|Yes| E[Deploy to Server]
    E --> F[Test on Real Server]
    F --> G{Tests Pass?}
    G -->|No| C
    G -->|Yes| H[Hook Up UI]
    H --> I[Test Feature]
    I --> J{Feature Complete?}
    J -->|No| H
    J -->|Yes| K[Ship It!]
```

---

## Team Collaboration

### Parallel Workflows

GPF's architecture allows teams to work in parallel:

| Team Member | Focus Area | Dependencies |
|-------------|------------|--------------|
| Architect | SO Design | None |
| Backend Dev | SO Implementation | SO Design complete |
| UI Dev | ViewBindings & UI | SOs deployed & tested |
| QA | Feature Testing | UI complete |

### Handoff Points

1. **Design → Development**: Sequence diagrams and state definitions
2. **Development → Testing**: Deployed stack with passing unit tests
3. **Testing → UI**: Verified SOs with DataStore paths documented
4. **UI → QA**: Complete feature with ViewBindings

---

## Best Practices

1. **Design First** - Spend time on sequence diagrams before coding
2. **Test Early** - Write tests before implementation
3. **MockCloud First** - Use local testing for fast iteration
4. **Security Always** - Validate all `[FromClient]` messages
5. **Document Paths** - Keep DataStore paths documented for UI team
6. **Incremental Deployment** - Deploy small changes, test frequently

---

## Anti-Patterns to Avoid

❌ **Don't skip MockCloud testing** - Deploy to server too early
❌ **Don't build UI before SOs are tested** - Wasted effort if SO design changes
❌ **Don't ignore security** - Validate client inputs from the start
❌ **Don't manually update UI** - Use ViewBindings instead
❌ **Don't test in production** - Always use dev/staging stacks

---

## Resources

### Documentation
- **[Quick Start Guide](../QUICKSTART.md)** - Build your first SO
- **[Architectural Patterns](ARCHITECTURAL_PATTERNS.md)** - Common SO designs
- **[Security Guide](SECURITY_GUIDE.md)** - Secure SO development
- **[Testing Guide](TESTING_GUIDE.md)** - Testing strategies
- **[ViewBindings Guide](../advanced/viewbindings/INDEX.md)** - UI integration
- **[Deployment Guide](../deployment/DEPLOYMENT_GUIDE.md)** - AWS deployment

### Tutorials
- **[Coin Flipper Walkthrough](../tutorials/coin-flipper-walkthrough.md)** - Single-player example
- **[Matchmaker Walkthrough](../tutorials/matchmaker-walkthrough.md)** - Multiplayer example

---

**Next**: Learn about [Security Best Practices](SECURITY_GUIDE.md) to keep your ServerObjects secure.
