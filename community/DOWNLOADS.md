# Downloads

**[Home](../README) > [Documentation](../README) > Downloads**

---

## GPF Packages & Examples

| Title | Description | Download Link | Type |
|-------|-------------|---------------|------|
| **Game Plumbing Framework Starter Package** | The `HelloWorld` project along with the framework as a package. For just the framework, simply delete these files from the Asset folder:<br/>• `ServerObjects\HelloSO.cs`<br/>• `Editor\HelloWorldTest.cs`<br/>• `Scenes\HelloWorld.unity`<br/>• `HelloWorldController.cs` | [Download Unity Package](https://downloads.gameplumbers.com/GamePlumbingFramework.unitypackage) | Unity Package |
| **Coin Flipper** | Single player coin flip game with an authoritative server that talks to a leaderboard. | [Download Project](https://downloads.gameplumbers.com/Coin.zip) | Unity Project |
| **Rock Paper Scissors** | Matchmaker example with Rock-Paper-Scissors matches. | [Download Project](https://downloads.gameplumbers.com/Matchmaker.zip) | Unity Project |

---

## What's Included

### GPF Starter Package

The starter package includes the complete GPF framework, a HelloWorld example ServerObject, unit tests, and all dependencies. It's the fastest way to get started.

If you just want the framework without the HelloWorld example, import the package and delete the example files listed in the table above. See the [Quick Start Guide](../QUICKSTART.md) for setup instructions.

### Example Projects

These two example projects demonstrate different patterns and features in GPF. I'd recommend starting with Coin Flipper since it's simpler and covers the core patterns you'll use most often.

#### Coin Flipper

This is a single-player coin flip game with a global leaderboard. It demonstrates the PlayerSO pattern (managing per-player state), the View pattern (rate-limiting leaderboard updates), the Singleton pattern (global leaderboard service), and ViewBindings (binding coin state to UI animations).

When we use this as a teaching example, most people can understand the entire codebase in about an hour. It's a good introduction to how ServerObjects communicate.

See the [Coin Flipper Walkthrough](../tutorials/coin-flipper-walkthrough.md) for a detailed tutorial.

#### Rock Paper Scissors

This multiplayer matchmaker demonstrates more complex patterns: matchmaking (queue system and player pairing), match lifecycle management (creating, running, and cleaning up matches), multi-SO communication (matchmaker, match, and player SOs working together), deterministic randomness (using MessageHooks for fair gameplay), and security (validating client input to prevent cheating).

This is a better second project after you've understood Coin Flipper. The matchmaking logic is more complex but shows you how to build real multiplayer systems.

See the [Matchmaker Walkthrough](../tutorials/matchmaker-walkthrough.md) for a detailed tutorial.

---

## Requirements

| Component | Version | Purpose |
|-----------|---------|---------|
| **Unity** | 2021.3+ | Client development |
| **.NET SDK** | 8.0+ | Server compilation (for contributors) |
| **Docker** | Latest | Local server testing (optional) |
| **AWS CLI** | 2.0+ | Deployment (optional) |

---

## Next Steps

1. Download the GPF Starter Package
2. Follow the [Quick Start Guide](../QUICKSTART.md)
3. Explore the [Complete Documentation](../README)
4. Join our [Discord](https://discord.gg/bvPwWrwPDq) for support

---

**[← Back to Documentation Index](../README)**
