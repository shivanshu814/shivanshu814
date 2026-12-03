# Shivanshu Pathak

### Software Engineer | C++ | Go | Distributed Systems | Performance Engineering

I build backend systems and infrastructure for fintech, financial applications, and distributed platforms.

My engineering interests are increasingly focused on the lower layers of software: memory management, concurrency, CPU architecture, networking, and performance optimization.

Currently building the pieces of a trading stack from scratch in C++20: a market-data feed handler, a matching engine, and the lock-free primitives underneath them, each measured and tested under sanitizers.

[LinkedIn](https://linkedin.com/in/shivanshu814) · [GitHub](https://github.com/shivanshu814) · [X](https://twitter.com/Shivanshu814) · [Medium](https://medium.com/@shivanshupathak814) · [Email](mailto:shivanshu814pathak@gmail.com)

---

## Engineering Focus

- **Systems Programming** — C++, memory management, data structures, and operating systems.
- **Performance Engineering** — CPU cache behavior, profiling, memory allocation, and optimization.
- **Concurrency** — Multithreading, atomic operations, synchronization, and lock-free programming.
- **Distributed Systems** — Event-driven architectures, fault tolerance, idempotency, and reliable processing.
- **Networking** — TCP/IP, UDP, WebSockets, and efficient message processing.
- **Financial Infrastructure** — Fintech platforms, transaction processing, and trading-related systems.

## Low-Latency Systems

| Project | What it is | Highlights |
|---|---|---|
| **[Mercury](https://github.com/shivanshu814/Mercury)** | Market-data feed handler | Binary protocol parser at **100M+ msg/s**; gap detection, reorder ring and TCP recovery with an adaptive retransmit timeout; **10M msg/s** end to end over real UDP/TCP; exact recovery under loss, duplicates, reordering and bursts |
| **[Aether](https://github.com/shivanshu814/Aether)** | Matching engine | Price-time priority order book, zero-allocation hot path, lock-free SPSC rings, deterministic event replay |
| **[Atom](https://github.com/shivanshu814/Atom)** | Lock-free concurrency library | SPSC and MPSC queues built from atomics with every memory ordering justified, hazard pointers and epoch-based reclamation |

```mermaid
flowchart LR
    EX[exchange feed<br/>UDP + TCP recovery] --> M[Mercury<br/>feed handler + book]
    M -. market data .-> A[Aether<br/>matching engine]
    AT[Atom<br/>lock-free queues] -. primitives .-> A
```

## Current Research Interests

I'm particularly interested in understanding how performance-critical systems are designed and optimized.

Areas I'm exploring:

- Kernel-bypass networking and packet processing
- CPU cache optimization, memory locality and branch behaviour
- Lock-free data structures and memory reclamation
- Limit order books and matching engines
- Market data processing and recovery protocols
- High-frequency trading and quantitative infrastructure

## Technical Stack

| Area | Technologies |
|---|---|
| Languages | C++, Go, TypeScript, Python |
| Systems | Linux, Multithreading, Atomics, Memory Management |
| Backend | Go, Node.js, FastAPI, NestJS |
| Networking | TCP/IP, UDP, WebSockets, REST |
| Databases | PostgreSQL, Redis, MongoDB |
| Messaging | Kafka, BullMQ |
| Infrastructure | AWS, Docker, Kubernetes, Terraform |
| Web3 | Solana, Anchor, Rust, Web3.js |
| AI / ML | PyTorch, OpenAI APIs, Anthropic APIs |

## Other Open Source

Tools and products I've built:

- **[SolSyncer](https://github.com/shivanshu814/SolSyncer)** — TypeScript. Bridges Solana on-chain events with off-chain job execution using BullMQ.
- **[dreamingai-mcp-server](https://github.com/shivanshu814/dreamingai-mcp-server)** — TypeScript. MCP server exposing AI assistant capabilities through the Model Context Protocol.
- **[LiquiDash](https://github.com/shivanshu814/LiquiDash)** — JavaScript. Smart contracts, SDK, and dashboard for an ETH-backed borrowing protocol.
- **[npm-uninstall-unused](https://github.com/shivanshu814/npm-uninstall-unused)** — JavaScript. CLI for detecting and removing unused npm dependencies across projects and monorepos.
- **[cursor-storage-reset](https://github.com/shivanshu814/cursor-storage-reset)** — Python. Cross-platform utility for safely resetting Cursor telemetry identifiers.

## Engineering Philosophy

- Understand the hardware, not just the abstraction.
- Measure performance instead of assuming.
- Prefer predictable systems over unnecessary complexity.
- Design for failure, concurrency, and recovery.
- Optimize for correctness before optimization.
- Understand the trade-offs behind every engineering decision.

## Background

5+ years of software engineering experience across fintech, backend infrastructure, distributed systems, Web3, and AI applications.

B.Tech in Computer Science · AI/ML Diploma · M.S. in AI/ML

CGPA: 9.3/10 · Amazon ML Summer School · Certified Network Defender · 4★ CodeChef

## Writing

I write about software engineering, fintech infrastructure, distributed systems, and lessons from building production software.

[Read my articles on Medium](https://medium.com/@shivanshupathak814)

---

<div align="center">

**Building systems where performance, correctness, and reliability matter.**

</div>
