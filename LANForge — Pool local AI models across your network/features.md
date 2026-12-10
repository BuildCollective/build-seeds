# LANForge — Product & Functional Specifications

## 1. Unified Cross-Platform Application (Server & Worker)
- **OS Support:** Windows 10/11 (x64), Linux (x64/arm64), macOS (Apple Silicon & Intel).
- **Mode Switching:** Launch as `lanforge --mode server` or `lanforge --mode worker` (or select on first-run GUI). A Server can optionally donate its own local GPU/RAM as an embedded Worker.
- **System Tray & Daemon Mode:** Runs silently in the background with a lightweight tray icon showing current role, active pool status, and allocated memory.

## 2. LAN Auto-Discovery & Secret-Code Pairing
- **Zero-Config Discovery:** Workers advertise presence via mDNS (`_lanforge._tcp.local`) and UDP multicast beacon containing hostname, OS, hardware summary, and current state (`unpaired`, `paired`, `paused`).
- **One-Time Secret-Code Pairing:**
  - Unpaired workers generate a short, rotating 6-to-8 character alphanumeric pairing code displayed on their local UI/CLI.
  - The Server displays discovered "Candidate Nodes" on the LAN.
  - Only the Server administrator can click **Add Candidate**, enter the node's secret code, and complete a cryptographic handshake (exchanging mTLS client/server certificates).
- **Exclusive Membership Control:**
  - Only the Server can revoke certificates, remove a worker from the pool, or put a worker into maintenance mode.
  - Workers can pause their own contribution locally (via their slider or pause toggle) without breaking pairing trust.

## 3. Software-Dedicated Resource Quotas (50% Default Slider)
- **Dual Resource Sliders (Linked or Independent):**
  - **Primary Pool Dedication Slider (Default: `50%`):** Sets the maximum share of usable GPU VRAM and System RAM dedicated to LANForge.
  - **Advanced Override:** Optional separate caps for **Dedicated VRAM (%)** and **Dedicated System RAM (%)**, plus a mandatory OS/Display safety floor (e.g., minimum 1.5 GB VRAM reserved on primary display GPUs).
- **Hard Software Enforcement:**
  - The Worker agent calculates `dedicated_vram_bytes = total_vram * slider_pct - os_reserve` and `dedicated_ram_bytes = total_ram * slider_pct`.
  - Underlying inference runners (`llama-server` / `rpc-server`) are launched with strict memory limits (`--device`, `--tensor-split`, `--ctx-size`, `--mlock` disabled, and OS job-object / cgroup memory ceilings) so a model load can **never** exceed the slider cap or freeze the host desktop.
- **Institutional Idle-Boost Schedule (Optional):**
  - Administrators or local users can set a schedule (e.g., `50%` during 09:00–18:00 work hours, `85%` overnight/weekends) or auto-throttle when interactive GPU load exceeds a threshold.

## 4. Pool-Wide Model Inventory & Compatibility Engine
- **Installed Model Discovery:** Each worker scans configured local model directories (`.gguf` files and Ollama/LM Studio blob manifests) and reports model hashes, parameter counts, quantization (`Q4_K_M`, `Q8_0`, `IQ3_XS`, etc.), and file sizes to the Server.
- **"Can-Run" Fit Calculator:**
  - Continuously aggregates live `dedicated_vram` and `dedicated_ram` across all active, paired workers.
  - Evaluates any catalog or local GGUF model against two execution modes:
    1. **Fast Single-Node Fit:** Fits entirely inside at least one single worker's dedicated VRAM (highest speed).
    2. **Pooled Multi-Node Fit:** Fits across the sum of active workers' dedicated VRAM via RPC layer splitting (maximum model size).
  - Displays exact layer distribution preview (e.g., `Node-A: 42 layers [12.4 GB] | Node-B: 22 layers [6.9 GB]`) and maximum safe context window (`4K`, `16K`, `32K`) before loading.

## 5. Inference Execution & OpenAI-Compatible Gateway
- **Unified API Endpoint:** Server exposes `http://<server-ip>:8080/v1/chat/completions`, `/v1/models`, and `/v1/embeddings` so existing institutional tools, IDEs, and web UIs connect to one address.
- **Smart Execution Scheduler:**
  - Routes requests to a single capable node when possible (supporting concurrent requests across multiple nodes).
  - Spawns coordinated `rpc-server` workers + a central `llama-server` coordinator when loading oversized pooled models.
- **Built-In Admin & Chat Web UI:** Served locally on the Server for managing candidates, adjusting cluster policies, inspecting per-node VRAM/RAM bars, and testing models in chat.
