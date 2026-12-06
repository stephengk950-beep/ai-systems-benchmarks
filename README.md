# AI Systems Benchmarks & Verification Case Studies

Selected engineering evaluations, infrastructure benchmarks, and fail-closed QA methodologies from independent Linux, multi-GPU inference, and applied AI systems research.

Every writeup below emphasizes **reproducible measurement, leakage-free evaluation splits, controlled A/B testing, and fail-closed verification**—catching silent failure modes rather than trusting surface-level metrics.

## Case Studies

| Study | Focus Area | Key Verified Outcome |
|---|---|---|
| [**`geo3-geolocation-eval/`**](geo3-geolocation-eval/README.md) | Visual Geolocation Reranking, Leakage-Free Evals & Hardened Microservice Deployment | Cut **Im2GPS3k** median error from 241 km (GeoCLIP) to **88 km** (**12 km** urban median; **3,730** GeoGuessr score) and **YFCC4k** from 595 km to **278 km**; deployed in a non-root, read-only, egress-firewalled Docker container (~2 s/photo on CPU). |
| [**`blackwell-inference-ops/`**](blackwell-inference-ops/README.md) | Dual-RTX PRO 6000 (`sm_120a`) Multi-GPU Serving, KV/Memory A/Bs & Thermal Control | Benchmarked TP2/EP2 vLLM & SGLang profiles up to **1,249 tok/s** aggregate (C32); proved PLE CPU-offload delivers **3.6× higher single-stream speed** (150.2 vs 41.5 tok/s) and **17× larger shared KV pool**; engineered systemd BMC airflow control cutting peak GPU temps without throttling. |
| [**`vision-qa-harness/`**](vision-qa-harness/README.md) | Fail-Closed Automated Web Capture & Vision-LLM Verification | Deterministic multi-viewport capture achieved **0.00%–0.037% pixel diff** across Shadow DOM/iframe targets; concurrent vision-batching A/B cut end-to-end AI repair wall time by **49.82%** (71.6 s → 35.9 s) with zero quality loss. |

## Related Open-Source Repositories
- **`secure-vm-stack`** — Encrypted multi-hop Linux KVM/libvirt virtualization with headerless `dm-crypt`/Argon2id vaults, chained Mullvad → IVPN → Tor gateways, and fail-closed `nftables` kill switches.
- **`dpssim`** — Offline Python + Rust hybrid Monte Carlo combat simulator and multi-basin gear optimizer with automated Python/Rust numerical parity verification.
