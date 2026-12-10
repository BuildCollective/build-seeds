
# LANForge — Implementation Roadmap

## Phase 1: Core Daemon, Hardware Probe & Quota Engine (Weeks 1–2)
- [ ] Initialize cross-platform **Rust** workspace (`lanforge-core`, `lanforge-daemon`, `lanforge-ui`).
- [ ] Implement `HardwareProbe` module for Linux, macOS, and Windows (detecting NVIDIA NVML, Apple Metal unified memory, Vulkan GPUs, and physical system RAM).
- [ ] Build the **50% Default Dedication Slider** state manager and software quota calculator (`dedicated_vram`, `dedicated_ram`, OS safety reserve).
- [ ] Implement OS-level process memory guards (Windows Job Objects, Linux cgroups v2, macOS watchdog).
- [ ] Build GGUF header parser to inspect model parameter counts, quantization, layer count, and exact VRAM/KV-cache footprint without loading weights into memory.

## Phase 2: LAN Discovery, Secret-Code Pairing & Server Sovereignty (Weeks 3–4)
- [ ] Implement mDNS service advertisement (`_lanforge._tcp.local`) for Worker discovery and candidate listing on the Server.
- [ ] Implement ephemeral 8-character secret-code generation on Workers and SPAKE2 + local Root CA mTLS certificate issuance on the Server.
- [ ] Enforce Server-only candidate approval, revocation (CRL), and removal endpoints.
- [ ] Build persistent heartbeat stream (every 3 seconds) syncing live slider percentages, free/dedicated VRAM & RAM, and installed GGUF file lists from Workers to Server.

## Phase 3: Inference Orchestration — Single-Node & Pooled RPC (Weeks 5–6)
- [ ] Bundle/manage platform-specific `llama-server` and `rpc-server` binaries with automatic backend selection (CUDA / Metal / Vulkan).
- [ ] Implement **Mode A (Single-Node Routing)**: launch local model on best available worker and proxy `/v1/chat/completions` over mTLS.
- [ ] Implement **Mode B (Pooled Multi-Node RPC)**: orchestrate `rpc-server` across multiple workers with proportional `--tensor-split` weights derived from each node's active slider quota.
- [ ] Implement graceful unload and OOM/disconnect recovery if a worker drops offline or reduces its slider mid-session.

## Phase 4: Institutional Web Dashboard, Tray App & Policy Controls (Weeks 7–8)
- [ ] Build the embedded Admin & Worker Web UI:
  - Server view: Candidate approval modal (secret code input), node list with remove/revoke controls, cluster VRAM/RAM capacity bar, installed vs. runnable models table, and built-in chat playground.
  - Worker view: Live 50% dedication slider, pause/resume toggle, current allocated VRAM/RAM gauge, and local model folder selector.
- [ ] Add institutional schedule policies (e.g., daytime `50%` cap vs. overnight `85%` boost) and audit logging in SQLite.
- [ ] Package standalone binaries/installers for **Windows (`.exe`/`.msi`)**, **Linux (`.deb`/`.tar.gz`/systemd unit)**, and **macOS (`.dmg`/launchd)**.