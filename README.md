## Shivanshu Pathak

**I build low-latency trading infrastructure in C++20.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/shivanshu814)
[![X](https://img.shields.io/badge/X-000000?logo=x&logoColor=white)](https://twitter.com/Shivanshu814)
[![Medium](https://img.shields.io/badge/Medium-000000?logo=medium&logoColor=white)](https://medium.com/@shivanshupathak814)
[![Hashnode](https://img.shields.io/badge/Hashnode-2962FF?logo=hashnode&logoColor=white)](https://hashnode.com/@shivanshu814)
[![Website](https://img.shields.io/badge/Website-111111?logo=vercel&logoColor=white)](https://shivanshu814.vercel.app)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:shivanshu814pathak@gmail.com)
![Profile views](https://komarev.com/ghpvc/?username=shivanshu814&color=555555&label=views)

Four years on fintech backends: brokerage, derivatives, crypto accounting and payments. I'm now
building the core of a trading system from first principles in C++20. My rule for each
component: state what it guarantees, prove it against a reference implementation, and only then
make it fast, with every number reproducible.

### Systems

| | Problem | Result | Verified by |
|---|---|---|---|
| **[Mercury](https://github.com/shivanshu814/Mercury)**<br/>feed handler | Deliver an exchange's UDP feed exactly once and in order when the network loses, duplicates, reorders and bursts | **111M msg/s** parse · **10.1M msg/s** end to end over real UDP/TCP · gaps recovered over TCP with an adaptive RTO | Stream digest and book checksum match the exchange in 9 impairment profiles · ASan, UBSan, TSan |
| **[Aether](https://github.com/shivanshu814/Aether)**<br/>matching engine | Match orders by price-time priority with predictable tail latency | **63M cmd/s**, **p99 83 ns** on one core · zero heap allocations after start-up · ~270M cmd/s sharded over 8 threads | Differential tests against a `std::map` book, event by event · hash-checked deterministic replay |
| **[Atom](https://github.com/shivanshu814/Atom)**<br/>lock-free library | Move data between threads without locks, and free memory safely while other threads still read it | Vyukov MPSC at **1.6–2.5×** a mutex queue · **p99 1.1 µs vs 2.4 ms** under contention | Stress tests under TSan and ASan · benchmarks that include where lock-free *loses* |

```mermaid
flowchart LR
    EX["Exchange<br/>UDP feed + TCP recovery"] --> M["Mercury<br/>sequencing · recovery · order book"]
    GW["Order entry"] --> A["Aether<br/>matching · replay"]
    AT["Atom<br/>SPSC/MPSC queues · reclamation"] -. inter-thread hand-off .-> A
```

### Experience

| | |
|---|---|
| **Kryptos**<br/><sub>Software Engineer II · Dec 2023 – Now</sub> | Exchange and multi-chain connectors (CCXT; Solana, EVM, Cardano, UTXO) over Pub/Sub, an NLP transaction classifier at 94% production accuracy, sub-16 ms ledger queries, CARF/DAC8 compliance reporting |
| **BWLabs / Baskt**<br/><sub>Founding Engineer · Feb 2024 – Sep 2025</sub> | Pre-trade risk service for a derivatives platform, an 18-stream Redis Streams event bus with dead-letter queues and circuit breakers, an Anchor/Rust program for the trading lifecycle |
| **Mantle**<br/><sub>Software Engineer · Aug 2023 – Jul 2024</sub> | Concurrent Go microservices, and a payments backend on a double-entry ledger with idempotent settlement |
| **Touch Computing**<br/><sub>Co-founder & CTO · Jan 2023 – Apr 2026</sub> | TouchOS, a browser-based cloud OS with VM orchestration |

### Design notes

The write-ups are where the decisions and trade-offs live:

- **Mercury**: [design](https://github.com/shivanshu814/Mercury/blob/main/docs/MERCURY_DESIGN.md) covers the sequencer invariant, the hole lifecycle, an RFC 6298-style retransmit timeout, and five bugs found by sanitizers and benchmarks. [Benchmarks](https://github.com/shivanshu814/Mercury/blob/main/docs/BENCHMARKS.md) · [wire protocol](https://github.com/shivanshu814/Mercury/blob/main/docs/PROTOCOL.md)
- **Aether**: [design](https://github.com/shivanshu814/Aether/blob/main/docs/AETHER_DESIGN.md) covers the tick-indexed book, intrusive price-level queues, and lookahead prefetch. [Benchmarks and optimisation log](https://github.com/shivanshu814/Aether/blob/main/docs/BENCHMARKS.md)
- **Atom**: [design](https://github.com/shivanshu814/Atom/blob/main/docs/ATOM_DESIGN.md) justifies every memory ordering and compares hazard pointers with epochs. [Benchmarks](https://github.com/shivanshu814/Atom/blob/main/docs/BENCHMARKS.md)

### How I work

- **Correctness has an oracle.** A fast path ships only once a simple implementation agrees with it on millions of randomised inputs.
- **Numbers come with context.** Machine, compiler, input distribution and method are stated, and so are the cases where an optimisation doesn't win.
- **Failure is a design input.** Loss, retries, backpressure and recovery are specified up front, not patched later.
- **Readable history.** Small PRs, CI on GCC and Clang with sanitizers, and commit messages that explain why.


### LeetCode & Problem Solving

I regularly practice Data Structures and Algorithms to strengthen problem-solving skills and improve my understanding of algorithms, complexity, and efficient solutions.

[![LeetCode](https://img.shields.io/badge/LeetCode-Shivanshu--Pathak-orange?logo=leetcode&logoColor=white)](https://leetcode.com/u/Shivanshu-Pathak/)

![LeetCode Stats](https://leetcard.jacoblin.cool/Shivanshu-Pathak?theme=dark&font=Ubuntu&ext=heatmap)

### Stack

**Daily:** C++20, Go, TypeScript, Python, Linux, CMake, PostgreSQL, Redis, Kafka, Docker, Kubernetes, AWS, Terraform
<br/>**Also:** Rust, Solana/Anchor, NestJS, FastAPI, PyTorch

<details>
<summary>Other projects</summary>
<br/>

- [SolSyncer](https://github.com/shivanshu814/SolSyncer): bridges Solana on-chain events with off-chain jobs via BullMQ
- [dreamingai-mcp-server](https://github.com/shivanshu814/dreamingai-mcp-server): MCP server for AI assistant capabilities
- [LiquiDash](https://github.com/shivanshu814/LiquiDash): contracts, SDK and dashboard for an ETH-backed lending protocol
- [npm-uninstall-unused](https://github.com/shivanshu814/npm-uninstall-unused): finds and removes unused npm dependencies in monorepos
- [cursor-storage-reset](https://github.com/shivanshu814/cursor-storage-reset): cross-platform reset of Cursor telemetry identifiers

</details>

---

<sub>B.Tech CSE, Bennett University (CGPA 9.3/10) · M.S. AI/ML, LJMU (in progress) · Diploma ML/AI, IIIT Bangalore · Amazon ML Summer School · Certified Network Defender · 4★ CodeChef<br/>Open to senior backend and low-latency systems roles. If one of these repos helps you, a ⭐ helps others find it.</sub>
