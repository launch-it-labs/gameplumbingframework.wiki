# Why Choose GPF? Decision Guide

**[Home](README) > [Documentation](README) > Why GPF?**

This guide helps you decide if GPF is the right framework for your project.

---

## GPF Works Well For

### 1. Server-Authoritative Multiplayer Games

This is GPF's core strength. The framework is built for turn-based games (card games, board games, strategy games), real-time multiplayer where server authority prevents cheating, competitive games (leaderboards, ranked matches, tournaments), and async multiplayer (games where players aren't online simultaneously).

Server authority prevents cheating. State persists automatically. The framework scales horizontally for large player counts.

---

### 2. Rapid Prototyping & MVPs

GPF helps you go from idea to multiplayer in hours rather than days. The fully simulated backend lets you develop without deploying. There's no backend setup: no databases, no APIs, no servers to configure. When you're ready, use one-click deployment (AWS supported out-of-the-box). Change your application state code and the multiplayer update happens instantly.

---

### 3. Indie/Small Teams Without Backend Expertise

If you know Unity, you can learn GPF. The unified C# codebase means no need to learn Node.js, databases, or DevOps. Persistence, sync, and scaling happen automatically. Deployment is built into the Unity Editor.

---

### 4. Real-Time Applications & Tools

GPF works beyond games. We've seen it used for collaborative tools, real-time dashboards, and professional applications. One production deployment provides real-time tools for professional athletes. Any interactive experience requiring server authority can use GPF.

---

### 5. Cross-Platform Multiplayer

One backend works with every C# frontend: Unity (primary), .NET console apps, Blazor WebAssembly, Xamarin/MAUI mobile apps, Godot Mono (compatible), and Unreal + UnrealCLR (compatible).

---

### 6. Games Requiring Strong Anti-Cheat

All game logic runs server-side. Clients only send input, never game state. This works well for competitive multiplayer, leaderboards with real stakes, in-game economies, and any game where cheating would ruin the experience.

---

## Consider Alternatives If

### 1. You Have Existing Backend Infrastructure

Migration complexity: Moderate to High

GPF is designed for new projects. If you have existing REST APIs, custom database schemas, or a microservices architecture, migration requires rewriting backend logic as ServerObjects and creating data migration scripts.

GPF still makes sense if you're already planning a backend rewrite or if your current system is unmaintainable.

---

### 2. You Require Non-AWS Deployment (and can't use Docker)

GPF's default is one-click AWS deployment from Unity.

Alternatives: The server is fully Dockerized, so you can deploy anywhere (GCP, Azure, self-hosted). MockCloud runs entirely in Unity for local development (no cloud needed).

This is only a problem if you have strict on-premise requirements and can't use containers.

---

### 3. Your Team Strongly Prefers Separate Backend (e.g., Go/Rust)

GPF uses a unified C# codebase.

If your team has strong Go/Rust expertise, prefers polyglot microservices, or wants control over every infrastructure detail, GPF may feel limiting. You're trading flexibility for productivity.

---

### 4. You're Building a Single-Player Offline Game

GPF adds unnecessary complexity for single-player only games, offline-first games with optional online features, or games with simple save/load (no server logic).

Better choice: Unity's built-in save system, PlayerPrefs, or simple file I/O.

---

## GPF vs Popular Alternatives

### vs PlayFab / Nakama (BaaS)

Self-Hosted vs Managed

Note: GPF is not a BaaS (Backend-as-a-Service). You host your data wherever you want. This means no third-party vendor controls your infrastructure, no per-DAU pricing, full control over your infrastructure, and you can deploy to AWS, GCP, Azure, or self-host with Docker.

| Feature | GPF | PlayFab/Nakama |
|---------|-----|----------------|
| **Hosting** | Self-hosted (AWS/Docker) | Managed cloud service |
| **Cost Model** | Pay for AWS resources you use | Per-DAU or subscription |
| **Code Unification** | Single C# codebase | Separate backend (Lua/JS) + client |
| **Data Shuffling** | Minimal (automatic sync) | Manual (APIs + client code) |
| **Customization** | Full control (open source) | Limited by platform APIs |
| **Lock-in** | Minimal (Docker + open source) | High (proprietary platform) |

Use GPF if you want control, a unified codebase, and no per-user pricing. Use BaaS if you prefer fully managed services and don't mind being dependent on a third-party platform.

---

### vs Mirror / Netcode for GameObjects

Different Architectures

| Feature | GPF | Mirror/Netcode |
|---------|-----|----------------|
| **Architecture** | Server-authoritative (mandatory) | Flexible (client or server authority) |
| **Persistence** | Automatic (Redis/S3) | Manual (separate database) |
| **Backend Code** | Unified C# | Separate server project or headless Unity |
| **Scaling** | Horizontal (automatic) | Manual (dedicated servers) |
| **Best For** | Turn-based, persistent state, anti-cheat | Real-time action, custom netcode needs |

Use GPF if server authority and automatic persistence matter more than netcode flexibility. Use Mirror/Netcode if you need fine-grained control over network optimization or flexible authority models.

---

### vs Custom REST API + WebSockets

Framework vs DIY

| Feature | GPF | Custom Backend |
|---------|-----|----------------|
| **Development Time** | Hours (for MVP) | Weeks (for equivalent) |
| **Code Volume** | ~50 lines per feature | ~165+ lines per feature |
| **Persistence** | Automatic | Manual DB queries |
| **Sync** | Automatic | Manual WebSocket events |
| **Scaling** | Automatic | Manual load balancers |
| **Testing** | Fully simulated backend (no deploy) | Requires local/staging server |

Use GPF if rapid iteration matters more than total infrastructure control. Use custom if you have specific infrastructure needs GPF can't meet.

---

## What GPF Handles Automatically

When writing ServerObjects, developers can focus on server-authoritative logic because GPF automatically handles:

### Core Infrastructure
- **Persistence** - Application state automatically saves to your datastore
- **Synchronization** - State syncs to subscribed clients in real-time
- **UI Updates** - Views automatically update when state changes
- **Networking** - Ultra-low latency bidirectional communication
- **Serialization** - All data serialization handled automatically

### Scalability & Reliability
- **Horizontal Scaling** - Load distributes automatically across instances
- **Reconnection** - Automatic reconnection with state recovery (no code needed)
- **Load Balancing** - Built-in load distribution across server instances

### Security & Validation
- **Server Authority** - All game logic runs server-side, preventing client-side cheating
- **Type Safety** - C# type system prevents malformed messages
- **Access Control** - `[Syncable]` and `[FromClient]` attributes control data access

### Development Tools
- **Fully Simulated Backend** - Develop and debug application state within Unity (no server deployment needed)
- **Full-Stack Debugging** - Set breakpoints in server code triggered from gameplay
- **Test Framework** - 200+ tests covering all framework features
- **One-Click Deployment** - Deploy directly from Unity Editor (AWS supported out-of-the-box)

**Result:** You write game logic. GPF handles the infrastructure.

**See [Development Workflow](guides/DEVELOPMENT_WORKFLOW.md)** for how to build features with GPF.

---

## Built-In High-Performance Networking

GPF includes a custom-built netcode layer optimized for server-authoritative multiplayer games:

### Network Protocols
- **Modern protocols** - Ultra-low latency bidirectional communication with automatic protocol selection
- **Message batching and compression** - Efficient bandwidth usage with automatic message coalescing
- **Delta synchronization** - Only changed data is transmitted, reducing bandwidth usage

### Architecture
- **Actor-based concurrency** - Distributed, fault-tolerant message processing
- **Horizontal scaling** - Automatic load distribution across multiple server instances without code changes
- **Automatic reconnection** - Built-in reconnection handling with state recovery (no code required)
- **Client-side prediction** - Built-in middleware for optimistic updates with server reconciliation

### Performance Characteristics
- **Ultra-low latency** - Single-digit millisecond round-trip times
- **Linear scaling** - Handles growing concurrent connections seamlessly
- **High throughput** - Handles thousands of simultaneous game sessions per instance
- **Efficient bandwidth** - Lower bandwidth usage than traditional approaches through delta synchronization

### Proven at Scale
GPF is architected for server-authoritative games where security, consistency, and persistence are paramount. The underlying architecture uses patterns proven at massive scale in enterprise applications.

**Why this matters:** You get enterprise-grade networking without writing networking code. Just define your application state and GPF handles the rest.

---

## GPF Production Readiness Checklist

Before committing to GPF, verify:

- My game/app needs server-authoritative logic (anti-cheat, persistence, real-time sync)
- I'm comfortable with C# for both client and server
- I can use AWS or Docker deployment
- I value rapid iteration over building my own infrastructure
- My team can learn GPF patterns (1-2 days onboarding)
- I'm building a new project or willing to migrate existing backend

If all checked, GPF is likely a good fit. Start with the [Quick Start Guide](QUICKSTART.md).

---

## Next Steps

Convinced GPF is right for you?

1. Try the Quick Start: [Build HelloSO in 30 minutes](QUICKSTART.md)
2. Study Examples: [Coin Flipper](tutorials/coin-flipper-walkthrough.md) and [Matchmaker](tutorials/matchmaker-walkthrough.md)
3. Join Discord: [Ask questions, see what others are building](https://discord.gg/bvPwWrwPDq)
4. Deploy to AWS: [One-click deployment guide](deployment/DEPLOYMENT_GUIDE.md)

Still unsure?

- Read [Architectural Patterns](guides/ARCHITECTURAL_PATTERNS.md) to see how GPF solves common problems
- Check [Production Readiness](guides/PRODUCTION_READINESS.md) for deployment validation
- Check [API Reference](reference/API_REFERENCE.md) for technical details
- Ask in [Discord #help](https://discord.gg/bvPwWrwPDq)

---

**[← Back to Documentation](README)**
