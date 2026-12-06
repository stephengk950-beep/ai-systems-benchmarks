# Dual-RTX PRO 6000 Blackwell (`sm_120a`) Inference & Thermal Operations

Engineering notes and controlled A/B measurements from operating a mixed dual-96 GB NVIDIA RTX PRO 6000 Blackwell workstation (192 GB VRAM total, PCIe 5.0 x16, direct CUDA/NCCL P2P, 128 GB Resizable BAR) serving multi-model local LLM workloads behind an authenticated OpenAI-compatible gateway.

## Hardware Profile
- **GPU 0:** RTX PRO 6000 Workstation Edition (96 GB), governed at 550 W ceiling
- **GPU 1:** RTX PRO 6000 Max-Q Workstation Edition (96 GB), governed at 275 W ceiling via a custom `systemd` policy service
- **Secondary Compute Node:** Companion ARM/GPU worker node running staggered Docker Compose services (vLLM worker, Qwen3-Embedding-4B, Qwen3-Reranker-4B, ASR/TTS voice APIs, and isolated photo-ID microservice)

---

## 1. Multi-Model Serving & Concurrency Benchmarks (2× 96 GB Blackwell, TP2)

Measured locally (medians over 512 generated tokens, direct PCIe P2P, CUDA graphs):

| Model Profile | Serving Stack & Config | Single-Stream (`C1`) | Batched Aggregate | Shared KV Pool / Context |
|---|---|---:|---:|---|
| **Qwen3.8-Flash NVFP4 (Interactive K2)** | vLLM SM120 Marlin W4/BF16, PLE CPU offload, TP2 + EP, MTP | **150.22 tok/s** | **777.32 tok/s** (`C8`) | 3.27M tokens (262K native ctx) |
| **Qwen3.8-Flash NVFP4 (Throughput K3)** | Same stack, K3 speculative depth | — | **1,249.21 tok/s** (`C32`) | 3.27M tokens (262K native ctx) |
| **DeepSeek-V4-Flash-Vision** | SGLang + custom SM120 `top-k=384/512` dual-cache dispatcher patch, TP2, DSpark, NCCL LL | **107.37 tok/s** (TF32 off) | **396.31 tok/s** (`C4`, TF32 on) | 715K tokens (524K request cap) |
| **GLM-5.3-Flash EXL3 + MTP K2** | vLLM SM120, TP2 + EP2 + DCP2, sparse MLA, NVFP4 KV | **103.69 tok/s** | **408.80 tok/s** (`C8`) | 1.85M tokens (262K request cap) |

### Key Engineering Findings

#### A. Per-Layer Embedding (PLE) Offload vs. GPU-Resident A/B
For Qwen3.8-Flash, the 95.43 GiB PLE tensors shard to ~47.7 GiB/GPU when kept in VRAM. Testing both modes on identical hardware revealed a counterintuitive result:
- **GPU-resident PLE:** `41.50 tok/s` (`C1`), `189,828`-token shared KV pool, only `1.60 GiB` VRAM headroom on display-attached GPU 1.
- **CPU-offloaded PLE:** **`150.22 tok/s` (`C1`)** (**3.6× faster**), **`3,270,282`-token shared KV pool** (**17.2× more KV capacity**), `47.6 GiB` free KV VRAM.

#### B. SM120 Vision Kernel Dispatcher Fix
Processing 1440p desktop screenshots crashed the stock FlashInfer `top-k=512` path on `sm_120a`. Building a patched container image registering the missing `top-k=384` and `top-k=512` dual-cache dispatch shapes resolved the crash while maintaining 107+ tok/s single-stream decode.

#### C. Power-Ceiling A/B (550 W vs. 600 W)
Matched Qwen `C1` decode tests on GPU 0 showed **142.29 tok/s at 550 W** vs. **139.77 tok/s at 600 W**—because single-stream decode drew only ~264 W peak (memory-bandwidth and TP2 sync bound, not power-limited), confirming the 550 W cap costs zero throughput.

---

## 2. Thermal Control & Multi-Node Operations
- **GPU-Aware BMC Airflow Daemon (`systemd`):** Because the workstation BMC factory fan curve lacked GPU temperature telemetry, a lightweight `systemd` daemon polls live GPU utilization, wattage, and temperature across all workloads:
  - Ramps chassis fan groups to 90% when any GPU reaches `≥ 55°C` with `≥ 20%` util or `≥ 150 W` (plus a `68°C` utilization-independent safety backstop).
  - Restores automatic BMC control after 60 s of cool/idle state or immediately on service stop/shutdown.
  - **4-minute soak result:** Lowered GPU 1 from `91°C → 89°C` (blower `95% → 81%`) and GPU 0 from `73°C → 69°C` with zero throughput loss.
- **Reliability Patterns:** Staggered Docker startup with explicit `--kv-cache-memory-bytes` eliminated cold-start OOM race conditions (0 restarts); a 5-minute automated watchdog probes every inference endpoint and triggers alerts after 2 consecutive failures; dynamic schema guards automatically fall back from strict `json_schema` decoding when routing fails over to worker models.
