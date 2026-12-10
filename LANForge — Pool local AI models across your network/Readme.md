
# LANForge

**Pool local AI models across your network.**

LANForge is a single-binary, cross-platform (**Linux, macOS, Windows**) inference orchestrator built for research labs, universities, and multi-PC offices. It turns underutilized workstations on the same LAN into a unified, policy-bounded local AI cluster—without cloud dependencies or subscription fees.

---

## Core Capabilities

- **Single Binary, Dual Role:** Run the exact same executable on Windows, Linux, or macOS in either **Server (Coordinator)** or **Worker (Node)** mode.
- **Zero-Config Discovery & Secret-Code Pairing:** Workers broadcast presence on the LAN (`_lanforge._tcp.local`), while **only the Server** can approve candidates using a one-time rotating secret code (backed by mTLS certificates) or remove nodes from the pool.
- **Software-Enforced Resource Quotas (50% Default):** Every machine controls its contribution via a hard VRAM and System RAM slider (default **50%**), backed by OS memory limits and display safety reserves so local users never experience desktop freezes.
- **Smart Execution (Routing + Layer Sharding):**
  - **Single-Node Routing:** Routes requests to an individual capable worker at full native GPU speed whenever a model fits inside one machine's quota.
  - **Pooled Multi-Node Sharding:** Splits oversized models across multiple workers' combined VRAM via `llama.cpp` RPC when a model exceeds any single PC's memory.
- **Pool-Wide Model Inventory & Fit Calculator:** Automatically scans installed GGUF models across all paired nodes, calculates exact layer splits and safe context windows, and exposes a single OpenAI-compatible API (`/v1/chat/completions`, `/v1/models`).

---

## Quick Start

### 1. Start the Server (Coordinator)
Run on the central admin machine to start the API gateway (`:8080`), mTLS control plane (`:8443`), and Web Dashboard:
```bash
lanforge --mode server

```

### 2. Start Workers on Lab / Office PCs

Run on each contributing workstation (defaults to **50%** VRAM & System RAM dedication):

```bash
lanforge --mode worker --quota 50

```

Each unpaired worker displays a one-time 8-character pairing code (e.g., `LF7K-92XM`) in its terminal or system tray.

### 3. Approve & Pool from the Server UI

1. Open `http://localhost:8080` on the Server.
2. Select a discovered **Candidate Node** and enter its one-time secret code to issue mTLS credentials.
3. Inspect the aggregated VRAM/RAM pool, review installed and runnable models, and connect any OpenAI-compatible client to `http://<server-ip>:8080/v1`.

---

## Repository & Build-Seed Documentation

* `idea.md` — Core vision, institutional use case, and design principles.
* `features.md` — Functional specifications for discovery, pairing, quotas, and model compatibility.
* `architecture.md` — System topology, mTLS pairing flow, OS quota enforcement, and execution modes.
* `roadmap.md` — Phased implementation milestones from core daemon to cross-platform installers.

---

## Supported Platforms & Compute Backends

| OS | Architectures | Inference Backends (`llama.cpp` + RPC) |
| --- | --- | --- |
| **Windows 10/11** | `x86_64` | NVIDIA CUDA, Vulkan |
| **Linux** | `x86_64`, `arm64` | NVIDIA CUDA, Vulkan, ROCm |
| **macOS** | `arm64` (Apple Silicon), `x86_64` | Apple Metal |

---

## License

Open-source under the **MIT License**.

