## 1. Core Vision
**LANForge** is a cross-platform (Linux, macOS, Windows) single-binary application that turns ordinary institutional PCs (computer labs, research groups, office workstations) on the same local network into a unified, administrator-controlled AI inference cluster.

Every machine runs the exact same executable in either **Server (Coordinator)** mode or **Worker (Node)** mode. Nodes automatically discover each other on the LAN, pair once via a time-limited secret code approved exclusively by the Server, enforce software-defined GPU VRAM and System RAM dedication caps (defaulting to **50%**), and expose an OpenAI-compatible API plus a unified model compatibility & inventory dashboard.

## 2. Target Audience & Problem Solved
- **Target Users:** University research labs, educational computer labs, startups, and small-to-medium institutions with dozens of heterogeneous PCs (mixed NVIDIA, Apple Silicon, AMD/Intel GPUs, and system RAM) that sit underutilized during off-hours or background work.
- **Problem:** Institutional machines have fragmented compute—no single desktop can run large 32B–70B+ parameter models, while cloud APIs raise data privacy concerns and recurring subscription costs. Existing tools either lack LAN discovery/access control (`llama.cpp` RPC), focus on a single OS (`exo` on macOS), or only pool cards inside a single Windows PC (`Pool Forge`).
- **Solution:** A zero-cloud, policy-bounded LAN pool where:
  1. Only the Server can admit, configure, or evict Worker nodes.
  2. Each machine protects its local user via a hard software quota slider (default **50%** VRAM & RAM).
  3. The Server automatically computes which models can run across the pool (via whole-node routing or cross-node RPC layer sharding) and reports live installed vs. runnable models.

## 3. Core Principles
1. **Single Binary, Dual Role:** One installer/binary runs on Linux, macOS, and Windows; role (`server` or `worker`) is toggled via CLI flag, config file, or UI setup wizard.
2. **Server Sovereignty:** Workers broadcast presence, but **only** the Server can initiate pairing, validate the one-time secret code, or remove a node from the pool.
3. **Hard Software Quotas:** Host stability comes first. A machine's slider (0%–95%, default **50%**) strictly bounds how much VRAM and System RAM LANForge can allocate to inference engines and KV caches.
4. **Honest Execution Strategy:** Automatically chooses **Whole-Node Routing** when a single worker can fit the requested model (maximizing tokens/sec), and **Cross-Node Layer Sharding (RPC)** only when a model exceeds every individual node's dedicated quota.
5. **100% Local & Air-Gap Friendly:** Zero external telemetry, cloud accounts, or internet dependencies after local binary/model installation.