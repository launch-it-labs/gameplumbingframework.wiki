# GPF Tutorials & Walkthroughs

**[Home](README) > [Documentation](README) > Tutorials**

This page lists hands-on tutorials and walkthroughs that teach GPF concepts through practical examples.

---

## Getting Started

### [Quick Start Guide](QUICKSTART.md)

This 30-minute beginner tutorial walks you through building your first ServerObject (`HelloSO`) from scratch. You'll create a ServerObject, write message handlers, test with MockCloud, and connect UI with ViewBindings.

Start here if you're new to GPF.

---

## Official Walkthroughs

These comprehensive walkthroughs guide you through building complete example applications.

### [Coin Flipper with Leaderboard](tutorials/coin-flipper-walkthrough.md)

This tutorial takes 1-2 hours and is aimed at beginner to intermediate developers. You'll build a complete coin-flipping game with a global leaderboard.

The tutorial covers the PlayerSO pattern (managing per-player state), the View pattern (rate-limiting leaderboard updates), the Singleton pattern (global leaderboard service), ViewBindings (binding coin state to UI animations), and testing (unit and integration tests).

Key concepts include `CoinPlayerSO` for player state management, `CoinLeaderboardSO` for non-syncable leaderboard logic, `CoinTopScoresSO` for the syncable leaderboard view, and custom ViewBindings for game-specific UI.

Download Project | Source Code: `src/unity-gpf-client/Assets/Apps/Coin/`

---

### [Rock Paper Scissors with Matchmaker](tutorials/matchmaker-walkthrough.md)

This intermediate tutorial takes 2-3 hours. You'll build a multiplayer Rock-Paper-Scissors game with automated matchmaking.

The tutorial covers matchmaking (queue system and player pairing), match lifecycle (creating, running, and cleaning up matches), multi-SO communication (matchmaker, match, and player SOs working together), deterministic randomness (using MessageHooks for fair gameplay), and security (validating client input to prevent cheating).

Key concepts include `MatchmakerSO` as a singleton matchmaking service, `MatchSO` for individual match state and logic, `MatchPlayerSO` for per-player match participation, message routing between SOs, and testing multiplayer scenarios.

Download Project | Source Code: `src/unity-gpf-client/Assets/Apps/Match/`

---

## Additional Guides

### [Development Workflow Guide](guides/DEVELOPMENT_WORKFLOW.md)

This 30-minute guide works for all skill levels and covers GPF's recommended feature development workflow: designing SOs (sequence diagrams, state definitions), developing SOs (test-driven development), testing SOs (MockCloud then real server), hooking up UI (ViewBindings), and testing features (QA and multiplayer testing).

This guide is useful for team leads, project managers, and developers planning features.

---

## Learning Paths

### Path 1: Absolute Beginner

Goal: Build your first ServerObject and understand GPF basics

Start by reading the Glossary to familiarize yourself with terminology. Then complete the Quick Start Guide. After that, study `CoinPlayerSO` in the Coin Flipper source code to see a real example. Complete the Coin Flipper Walkthrough to understand a full application. Finally, build a simple ServerObject on your own (like a counter or todo list) to solidify your understanding.

1. Read [Glossary](GLOSSARY.md) to familiarize yourself with terminology
2. Complete [Quick Start Guide](QUICKSTART.md)
3. Study `CoinPlayerSO` in the Coin Flipper source code
4. Complete [Coin Flipper Walkthrough](tutorials/coin-flipper-walkthrough.md)
5. Build a simple ServerObject on your own (e.g., counter, todo list)

---

### Path 2: Understanding Patterns

Goal: Learn architectural patterns for complex games

Read the Architectural Patterns Guide first to understand the common patterns. Then complete the Coin Flipper Walkthrough, focusing on the View Pattern. After that, complete the Rock Paper Scissors Walkthrough, focusing on the matchmaking patterns. Finally, study when to use each pattern in your own game.

1. Read [Architectural Patterns Guide](guides/ARCHITECTURAL_PATTERNS.md)
2. Complete [Coin Flipper Walkthrough](tutorials/coin-flipper-walkthrough.md) - Focus on View Pattern
3. Complete [Rock Paper Scissors Walkthrough](tutorials/matchmaker-walkthrough.md) - Focus on Matchmaking
4. Study when to use each pattern in your own game

---

### Path 3: Building UI

Goal: Master ViewBindings and DataStore integration

Read the ViewBindings Guide to understand the binding system. Then read DataStore Sync Mechanics to understand how data flows. Study the provided ViewBindings in `Assets/GamePlumbing/UnityClient/View/Bindings/` to see real examples. Complete the Coin Flipper Walkthrough, focusing on the UI implementation. Finally, experiment with Props and nested data structures in your own project.

1. Read [ViewBindings Guide](advanced/viewbindings/INDEX.md)
2. Read [DataStore Sync Mechanics](guides/DATASTORE_SYNC.md)
3. Study provided ViewBindings in `Assets/GamePlumbing/UnityClient/View/Bindings/`
4. Complete [Coin Flipper Walkthrough](tutorials/coin-flipper-walkthrough.md) - Focus on UI
5. Experiment with Props and nested data structures

---

### Path 4: Multiplayer & Deployment

Goal: Deploy and test real multiplayer games

Read the Testing Guide to understand the testing framework. Complete the Rock Paper Scissors Walkthrough to see multiplayer patterns in action. Read the Deployment Guide to understand AWS deployment. Finally, deploy your project and test with multiple clients to verify everything works in production.

1. Read [Testing Guide](guides/TESTING_GUIDE.md)
2. Complete [Rock Paper Scissors Walkthrough](tutorials/matchmaker-walkthrough.md)
3. Read [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md)
4. Deploy your project and test with multiple clients

---

### Path 5: Security & Production

Goal: Build secure, production-ready games

Read the Security Guide to understand common vulnerabilities. Study validation patterns in the example apps to see how they handle untrusted input. Review the Authentication Guide for user management. Apply the security checklist to your ServerObjects. Finally, load test your deployed stack to verify performance.

1. Read [Security Guide](guides/SECURITY_GUIDE.md)
2. Study validation patterns in example apps
3. Review [Authentication Guide](guides/AUTHENTICATION_GUIDE.md)
4. Apply security checklist to your ServerObjects
5. Load test your deployed stack

---

## Quick Reference

| I want to... | Tutorial/Guide |
|--------------|----------------|
| Build my first ServerObject | [Quick Start Guide](QUICKSTART.md) |
| Build a leaderboard | [Coin Flipper Walkthrough](tutorials/coin-flipper-walkthrough.md) |
| Build a matchmaker | [Rock Paper Scissors Walkthrough](tutorials/matchmaker-walkthrough.md) |
| Plan feature development | [Development Workflow Guide](guides/DEVELOPMENT_WORKFLOW.md) |
| Deploy to AWS | [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md) |
| Understand GPF terminology | [Glossary](GLOSSARY.md) |
| See all architectural patterns | [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md) |

---

## Example Source Code

All tutorial source code is located in: `src/unity-gpf-client/Assets/Apps/`

| App | Location | Concepts |
|-----|----------|----------|
| **Coin Flipper** | `Apps/Coin/` | PlayerSO, View Pattern, Leaderboard, Rate-limiting |
| **Rock Paper Scissors** | `Apps/Match/` | Matchmaking, Multi-SO communication, State machines |

Browse the code:
- ServerObjects: `Apps/{AppName}/ServerObjects/`
- UI Scripts: `Apps/{AppName}/Scripts/`
- Tests: `Apps/{AppName}/Scripts/Editor/`

---

## Common Mistakes When Learning GPF

When teaching GPF, we've noticed a few patterns that trip people up:

**Not using MockCloud during development** - Deploy locally before pushing to AWS. You can set breakpoints in ServerObject handlers and step through the code, which is way faster than deploying to the cloud every time you make a change.

**Forgetting to test edge cases** - Write tests before implementing features. A common mistake is assuming the happy path will always work, then finding bugs in production when clients send unexpected input.

**Over-complicating ServerObject communication** - Start simple. If you find yourself passing messages between 5+ ServerObjects, you might be overengineering. Study the example apps to see how they keep communication patterns straightforward.

**Ignoring the debugger** - Set breakpoints in ServerObject handlers. Many people forget they can debug server code directly in Unity when using MockCloud.

**Not reading the guides when stuck** - The Security Guide and Testing Guide contain solutions to most common problems. Check those before asking for help.

---

## Getting Help

Stuck on a tutorial? Check the [Troubleshooting section](README.md#troubleshooting) in the docs index, search for errors in the [Security Guide](guides/SECURITY_GUIDE.md) or [Testing Guide](guides/TESTING_GUIDE.md), ask in [Discord](https://discord.gg/bvPwWrwPDq), or review the [Quick Start Troubleshooting](QUICKSTART.md#troubleshooting).

---

## See Also

- **[Documentation Index](README)** - Complete documentation navigation
- **[Glossary](GLOSSARY.md)** - GPF terminology reference
- **[Cheat Sheet](CHEATSHEET.md)** - Quick syntax reference
- **[API Reference](reference/API_REFERENCE.md)** - Complete API documentation

---

**[← Back to Documentation Index](README)**
