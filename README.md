# Shivanshu Pathak

### Software Engineer · C++ & Go · Low-Latency Systems · Distributed Systems · Performance Engineering

[![LinkedIn](https://img.shields.io/badge/LinkedIn-shivanshu814-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/shivanshu814)
[![X](https://img.shields.io/badge/X-@Shivanshu814-000000?logo=x&logoColor=white)](https://twitter.com/Shivanshu814)
[![Medium](https://img.shields.io/badge/Medium-articles-000000?logo=medium&logoColor=white)](https://medium.com/@shivanshupathak814)
[![Website](https://img.shields.io/badge/Website-shivanshu814.vercel.app-111111?logo=vercel&logoColor=white)](https://shivanshu814.vercel.app)
[![Email](https://img.shields.io/badge/Email-contact-D14836?logo=gmail&logoColor=white)](mailto:shivanshu814pathak@gmail.com)

I build backend systems and infrastructure for fintech, financial applications and distributed
platforms, with 5+ years across fintech, backend infrastructure, Web3 and AI applications.

My work now goes down the stack: memory layout, concurrency, CPU caches, networking and
measurement. I'm building the parts of a trading system from scratch in C++20: a market-data
feed handler, a matching engine, and the lock-free primitives underneath them. Each is
benchmarked, tested against a reference implementation, and run under sanitizers in CI.

---

## Low-Latency Systems

### [Mercury](https://github.com/shivanshu814/Mercury): market-data feed handler

Receives a sequenced binary exchange feed over UDP and delivers every message exactly once and in
order despite loss, duplicates, reordering and bursts. Gaps are recovered over TCP with an
adaptive retransmit timeout, and an order-by-order book is kept for every instrument.

| | Result |
|---|---|
| Protocol parse | **104–111M msg/s**, ~9 ns/msg |
| Sequencer fast path | 226–381M msg/s |
| Sequencer + decode + order book | 33–40M msg/s |
| End to end over real UDP/TCP (Linux) | **10.1M msg/s**, 100% of datagrams received |
| Recovery under 9 impairment profiles | **exact**: stream digest and book checksum match the exchange |

### [Aether](https://github.com/shivanshu814/Aether): matching engine

A miniature exchange: price-time priority matching, one book per instrument, zero allocations on
the hot path, and deterministic replay that checks every run hash-for-hash.

| | Result |
|---|---|
| Engine, single thread | **63M commands/s**, p99 83 ns, p99.9 167 ns |
| Against a `std::map` reference book | 15× throughput, ~20× lower p99.9 |
| Threaded pipeline (gateway, engine, publisher) | 27.6M commands/s |
| Sharded by instrument, 8 threads | ~270M commands/s |

### [Atom](https://github.com/shivanshu814/Atom): lock-free concurrency library

SPSC, MPSC and MPMC queues built from atomics, with every memory ordering written out and
justified, plus a Treiber stack with hazard-pointer and epoch-based reclamation. Benchmarked
against a mutex queue, including the cases where lock-free loses.

| | Result |
|---|---|
| Vyukov MPSC, 2–7 producers | 1.6–2.5× a mutex queue |
| Tail latency, 4 producers | p99 1.1 µs, against 2.4 ms for the mutex queue |
| Bounded MPMC ring, 1 producer | 97M items/s |

### How they fit together

```mermaid
flowchart LR
    EX["Exchange feed<br/>UDP + TCP recovery"] --> M["Mercury<br/>feed handler + book"]
    GW["Order entry"] --> A["Aether<br/>matching engine"]
    A -. market data .-> EX
    AT["Atom<br/>lock-free queues"] -. primitives .-> A
```

What all three share:
- Measure before claiming: medians, latency histograms, and saved benchmark output.
- Check against an oracle: reference implementations, stream digests, golden hashes.
- Run under ASan, UBSan and TSan on GCC and Clang, on Linux and macOS.

---

## Engineering Focus

- **Systems programming:** C++, memory management, data structures and operating systems.
- **Performance engineering:** CPU cache behaviour, branch prediction, profiling, allocation-free hot paths.
- **Concurrency:** atomics and memory ordering, lock-free structures, safe memory reclamation.
- **Networking:** UDP/TCP, packet processing, sequencing and gap recovery.
- **Distributed systems:** event-driven architectures, fault tolerance, idempotency, reliable processing.
- **Financial infrastructure:** order books, matching, market data, transaction processing.

## Exploring Next

- Kernel-bypass networking and NIC timestamping
- Snapshot and recovery channels for order-book state
- Cache-aware data layouts and branchless hot paths
- Quantitative trading infrastructure

## Technical Stack

| Area | Technologies |
|---|---|
| Languages | C++, Go, TypeScript, Python, Rust |
| Systems | Linux, CMake, sanitizers, multithreading, atomics, memory management |
| Backend | Go, Node.js, FastAPI, NestJS |
| Networking | TCP/IP, UDP, WebSockets, REST |
| Databases | PostgreSQL, Redis, MongoDB |
| Messaging | Kafka, BullMQ |
| Infrastructure | AWS, Docker, Kubernetes, Terraform, GitHub Actions |
| Web3 | Solana, Anchor, Web3.js |
| AI / ML | PyTorch, OpenAI APIs, Anthropic APIs |

## Other Open Source

- **[SolSyncer](https://github.com/shivanshu814/SolSyncer)** (TypeScript): bridges Solana on-chain events with off-chain job execution using BullMQ.
- **[dreamingai-mcp-server](https://github.com/shivanshu814/dreamingai-mcp-server)** (TypeScript): MCP server exposing AI assistant capabilities through the Model Context Protocol.
- **[LiquiDash](https://github.com/shivanshu814/LiquiDash)** (JavaScript): smart contracts, SDK and dashboard for an ETH-backed borrowing protocol.
- **[npm-uninstall-unused](https://github.com/shivanshu814/npm-uninstall-unused)** (JavaScript): CLI that finds and removes unused npm dependencies across projects and monorepos.
- **[cursor-storage-reset](https://github.com/shivanshu814/cursor-storage-reset)** (Python): cross-platform utility for safely resetting Cursor telemetry identifiers.

## Engineering Philosophy

- Understand the hardware, not just the abstraction.
- Measure performance instead of assuming it.
- Correctness first, then speed, and prove both.
- Design for failure, concurrency and recovery.
- Prefer predictable systems over clever ones.
- Report the trade-offs, including where the fast version loses.

## Background

- B.Tech in Computer Science · AI/ML Diploma · M.S. in AI/ML
- CGPA 9.3/10 · Amazon ML Summer School · Certified Network Defender · 4★ CodeChef

## Writing

I write about software engineering, fintech infrastructure, distributed systems and lessons from
building production software: [articles on Medium](https://medium.com/@shivanshupathak814).

---

<div align="center">

**Building systems where performance, correctness and reliability matter.**

</div>
