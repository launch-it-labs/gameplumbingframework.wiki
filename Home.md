# GPF Documentation

**[← Back to Main README](../README)**

---

## Quick Access

- [Quick Start Guide](QUICKSTART.md) - Build your first application state (30 minutes)
- [Cheat Sheet](CHEATSHEET.md) - One-page syntax reference
- [Glossary](GLOSSARY.md) - GPF terminology reference
- [Why GPF?](WHY_GPF.md) - Decision guide

---

## Key Components of GPF

GPF is built around four core components that work together to eliminate backend infrastructure code.

**Application State** - Server-authoritative constructs that manage your game state. You define fields and message handlers; GPF handles persistence, networking, and scaling.

**DataStore** - A global data store where all renderable data resides on the client. GPF automatically synchronizes the DataStore with the world state determined on the server.

**ViewBindings** - Reusable UI components that subscribe to and draw data from the DataStore. When application state changes, ViewBindings auto-update the UI.

**Test Framework** - A framework for developing and testing your application. The fully simulated backend lets you run the entire server inside Unity for rapid iteration, which is helpful when you're debugging game logic without deploying to the cloud.

See [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md) for detailed patterns and best practices.

---

## Core Guides

Essential guides for building with GPF:

- [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md) - PlayerSO, View, Singleton patterns
- [Security Guide](guides/SECURITY_GUIDE.md) - Validate input, prevent vulnerabilities
- [Testing Guide](guides/TESTING_GUIDE.md) - Simulated backend, unit tests, integration tests
- [Authentication Guide](guides/AUTHENTICATION_GUIDE.md) - OAuth integration, session management
- [DataStore Sync](guides/DATASTORE_SYNC.md) - How data synchronization works
- [Development Workflow](guides/DEVELOPMENT_WORKFLOW.md) - Feature development process
- [Scheduling Guide](guides/SCHEDULING_GUIDE.md) - Delayed messages, recurring tasks
- [Production Readiness](guides/PRODUCTION_READINESS.md) - Production checklist
- [External Integrations](guides/EXTERNAL_INTEGRATIONS.md) - Third-party services

---

## Reference Documentation

Complete API and technical references:

- [API Reference](reference/API_REFERENCE.md) - Complete API documentation
- [Attribute Reference](reference/ATTRIBUTE_REFERENCE.md) - All GPF attributes explained
- [Testing API Reference](reference/TESTING_API_REFERENCE.md) - Testing framework API
- [ServerObject Guide](reference/SERVEROBJECT_GUIDE.md) - Application state fundamentals
- [Major Components](reference/MAJOR_COMPONENTS.md) - Component overview

---

## Advanced Topics

Deep dives into advanced features:

- [Advanced Patterns](advanced/ADVANCED_PATTERNS.md) - Complex scenarios, optimizations
- [ViewBindings](advanced/viewbindings/INDEX.md) - Complete ViewBindings documentation
  - [Understanding Props](advanced/viewbindings/PROPS.md) - Props system deep dive
  - [Provided ViewBindings](advanced/viewbindings/PROVIDED_BINDINGS.md) - Built-in bindings
  - [Building Custom ViewBindings](advanced/viewbindings/CUSTOM_BINDINGS.md) - Create your own

---

## Deployment

Deployment and infrastructure guides:

- [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md) - AWS deployment walkthrough
- [AWS Setup Guide](deployment/AWS_SETUP_GUIDE.md) - Detailed AWS configuration
- [Deploy Configurations](deployment/DEPLOY_CONFIGURATIONS.md) - Configuration reference
- [AWS Permissions](deployment/AWS_PERMISSIONS.md) - IAM policy JSON

---

## Tutorials

Step-by-step walkthroughs:

- [Tutorials Index](TUTORIALS.md) - Complete tutorial overview
- [Coin Flipper Walkthrough](tutorials/coin-flipper-walkthrough.md) - Single-player + leaderboard
- [Rock Paper Scissors Walkthrough](tutorials/matchmaker-walkthrough.md) - Multiplayer matchmaking

---

## Community

Community resources:

- [Contact & Support](community/CONTACT.md) - Discord, email, GitHub
- [Downloads](community/DOWNLOADS.md) - Download packages and examples
- [Feature Tasking Guide](community/FEATURE_TASKING_GUIDE.md) - Task breakdown strategies

---

## Learning Paths

If you're new to GPF, here are some suggested learning paths depending on your goals.

### Path 1: Absolute Beginner

Start here if you're completely new to GPF. The Quick Start Guide takes about 30 minutes and walks you through building your first application. After that, the Coin Flipper tutorial shows you a complete working example. Once you've built something yourself, the Architectural Patterns guide will help you understand when to use different design patterns.

1. [Quick Start Guide](QUICKSTART.md)
2. [Coin Flipper Tutorial](tutorials/coin-flipper-walkthrough.md)
3. [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md)

### Path 2: Building UI

If you already understand application state and want to focus on connecting your UI to server state, start with the ViewBindings guide. The Props system is key to understanding how data flows from your state to UI components. The DataStore Sync guide explains the underlying synchronization mechanism.

1. [ViewBindings Guide](advanced/viewbindings/INDEX.md)
2. [Understanding Props](advanced/viewbindings/PROPS.md)
3. [DataStore Sync](guides/DATASTORE_SYNC.md)

### Path 3: Production Deployment

If you're ready to deploy a production game, start with the Security Guide to validate your input handling. The Deployment Guide walks you through deployment setup. The Production Readiness checklist helps you verify everything is ready.

1. [Security Guide](guides/SECURITY_GUIDE.md)
2. [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md)
3. [Production Readiness](guides/PRODUCTION_READINESS.md)

---

## Quick Reference

| I want to... | Guide |
|--------------|-------|
| Get started with GPF | [Quick Start](QUICKSTART.md) |
| Understand core patterns | [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md) |
| Connect UI to data | [ViewBindings](advanced/viewbindings/INDEX.md) |
| Secure my game | [Security Guide](guides/SECURITY_GUIDE.md) |
| Deploy to AWS | [Deployment Guide](deployment/DEPLOYMENT_GUIDE.md) |
| See all APIs | [API Reference](reference/API_REFERENCE.md) |

---

**[← Back to Main README](../README)**
