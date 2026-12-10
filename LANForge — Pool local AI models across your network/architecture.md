
# LANForge — System Architecture

## 1. High-Level Stack & Packaging
- **Control Plane & Daemon:** **Rust** (or **Go**) single static binary for low memory footprint (<25 MB RAM), cross-platform service/tray support, mDNS networking, and OS-level process/cgroup/JobObject sandboxing.
- **Embedded Web UI:** Lightweight **HTML/JS/CSS** (or Svelte/Vanilla TS compiled into static assets embedded inside the binary via `rust-embed` / `go:embed`), rendered in browser or lightweight native WebView (`webview`/`tauri` optional).
- **Compute & Inference Plane:** Bundled or managed hardware-specific **`llama.cpp`** binaries (`llama-server` + `rpc-server`) built per platform:
  - **Windows / Linux (NVIDIA):** CUDA backend (`GGML_CUDA=ON`, `GGML_RPC=ON`)
  - **macOS (Apple Silicon):** Metal backend (`GGML_METAL=ON`, `GGML_RPC=ON`)
  - **Windows / Linux (AMD / Intel / Fallback):** Vulkan backend (`GGML_VULKAN=ON`, `GGML_RPC=ON`)

## 2. Network & Security Architecture

```text
+-------------------------------------------------------------------+
|                     LANFORGE SERVER (Admin)                       |
|  - mDNS Browser & Candidate Registry                              |
|  - Internal CA (Generates mTLS Certs on Secret-Code Approval)     |
|  - Pool Fit Calculator & Model Catalog                            |
|  - OpenAI-Compatible API Gateway (:8080) & Admin Web UI           |
+-----------------------------+-------------------------------------+
                              |  mTLS Control Channel (:8443)
                              |  + Encrypted/Authenticated RPC Tunnel
        +---------------------+---------------------+
        |                                           |
        v                                           v
+-------------------------------+   +-------------------------------+
|     LANFORGE WORKER NODE 1    |   |     LANFORGE WORKER NODE 2    |
|  - mDNS Advertiser            |   |  - mDNS Advertiser            |
|  - Hardware Probe (NVML/Metal |   |  - Hardware Probe (NVML/Metal |
|    /Vulkan/sysinfo)           |   |    /Vulkan/sysinfo)           |
|  - Quota Enforcer (50% Cap)   |   |  - Quota Enforcer (50% Cap)   |
|  - Managed llama-server /     |   |  - Managed rpc-server /       |
|    rpc-server Child Process   |   |    llama-server Child Process |
+-------------------------------+   +-------------------------------+

```

### Pairing & Authentication Flow

1. **Discovery:** Worker starts mDNS service `_lanforge._tcp.local` advertising `{node_id, hostname, os, arch, status: "unpaired"}`.
2. **Challenge Generation:** Worker generates a 128-bit ephemeral token mapped to a human-readable 8-character secret code (e.g., `LF7K-92XM`), valid for 10 minutes, and hashes it with Argon2id.
3. **Server Admission:** Admin selects the candidate in the Server UI and enters `LF7K-92XM`. Server sends a PAKE (Password-Authenticated Key Exchange, e.g., SPAKE2) request over TLS.
4. **Certificate Issuance:** Upon proof verification, Server signs an X.509 client certificate for `node_id` using its local self-signed Root CA. Worker stores its keypair + cert in OS keychain/config directory.
5. **Revocation:** Server maintains a Certificate Revocation List (CRL) and immediately drops connections and terminates remote jobs if an admin removes a node.

## 3. Software Quota & Memory Enforcement Engine

* **Hardware Telemetry (`HardwareProbe`):**
* NVIDIA: Queries `NVML` (`nvidia-ml`) for total VRAM, free VRAM, temperature, and utilization.
* Apple Silicon: Queries `IOKit` / `sysctl` unified memory and recommended max working set size.
* AMD/Intel/General: Queries Vulkan device memory heaps (`VK_EXT_memory_budget`) and OS `sysinfo` for physical RAM.


* **Quota Math:**
```text
effective_vram_limit = max(0, (total_vram * slider_ratio) - system_display_reserve)
effective_ram_limit  = max(0, (total_ram * slider_ratio) - os_ram_reserve)

```


* **Enforcement Layers:**
1. **Pre-Flight Fit Check:** Server reads GGUF metadata headers (tensor shapes, layer count, architecture, quantization bits, KV cache size per token) and verifies `required_vram <= effective_vram_limit` before issuing a load command.
2. **Engine CLI Caps:** Passes exact `--tensor-split`, `-ngl` (GPU layers), and `--ctx-size` parameters so `llama.cpp` never allocates beyond the node's quota.
3. **OS Hard Ceiling:** Wraps child processes in a **Linux cgroup v2** (`memory.max`), **Windows Job Object** (`JOB_OBJECT_LIMIT_PROCESS_MEMORY`), or **macOS `setrlimit**` watch-loop that immediately terminates the worker child process if an unexpected allocation spikes past `effective_ram_limit`.



## 4. Dual Execution Modes

* **Mode A: Single-Node Routing (Preferred for Speed)**
* When `model_footprint <= single_worker.effective_vram_limit`, Server instructs that Worker to launch `llama-server` locally on an internal port, proxies OpenAI API traffic over mTLS, and load-balances parallel user requests across multiple capable workers.


* **Mode B: Pooled RPC Layer-Sharding (Preferred for Large Models)**
* When `model_footprint > max_single_worker_vram` AND `model_footprint <= sum(active_workers.effective_vram_limit)`:
1. Server instructs participating Workers to start `rpc-server` bound to an authenticated tunnel/interface with their exact `effective_vram_limit`.
2. Server launches coordinator `llama-server --rpc host1:port,host2:port --tensor-split w1,w2` proportional to each node's dedicated VRAM.
3. If any participating Worker lowers its slider below the active shard requirement or disconnects, Server cleanly aborts/unloads the pooled model and notifies API clients.





## 5. Data Models (SQLite on Server)

* `nodes`: `id`, `hostname`, `os`, `arch`, `cert_fingerprint`, `status`, `last_seen`, `total_vram`, `total_ram`, `slider_pct`, `dedicated_vram`, `dedicated_ram`.
* `node_models`: `node_id`, `model_sha256`, `filename`, `param_count`, `quant`, `size_bytes`, `local_path`.
* `pool_policies`: `default_slider_pct` (50), `schedule_json`, `allow_ram_spillover` (bool), `max_context_tokens`.
* `audit_logs`: `timestamp`, `actor`, `action` (`NODE_APPROVED`, `NODE_REMOVED`, `SLIDER_UPDATED`, `MODEL_LOADED`), `target_node_id`, `details`.

