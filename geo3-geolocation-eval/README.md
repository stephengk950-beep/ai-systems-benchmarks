# Multi-Source Visual Geolocation Reranker & Leakage-Free Evaluation (`geo3`)

## Problem
Single-source visual geolocation models struggle across mixed real-world imagery: street-view retrieval indexes excel on urban roads but miss landmarks and nature scenes, while global vision-language encoders (such as GeoCLIP) generalize broadly but lose fine-grained city/street precision.

## Architecture
`geo3` combines three complementary candidate sources into a single **55-feature neural reranker/judge** trained on **127,589 queries**:
1. **Street-View Gallery (OSV-5M):** 4.9M street-level embeddings indexed across DINOv3 and complementary vision backbones.
2. **Community Photography Gallery (MP-16 / Flickr):** Broad landmark, indoor, and natural-scene retrieval embeddings.
3. **GeoCLIP Global Prior:** Continuous GPS gallery probability distribution for out-of-index generalization.

### Leakage Prevention & Evaluation Discipline
- **Drive-disjoint street splits:** All photos from held-out scorecard drives are excluded from training queries.
- **Photographer-disjoint Flickr splits:** Training queries come from ~9k held-out photographers, and **every photo by the same photographer is stripped from the retrieval candidates** so the model cannot cheat via "same person, same trip" leakage.
- **Zero-overlap benchmark reporting:** On YFCC4k (4,536 total photos), the **534 photos overlapping MP-16** are explicitly excluded from headline offline metrics (`n = 4,002`).

---

## Verified Benchmark Results

### 1. Im2GPS3k (`n = 2,997`, 0% MP-16 overlap)

| Model | Median Error | < 1 km | < 25 km | < 200 km | < 750 km | < 2,500 km | GeoGuessr Score |
|---|---:|---:|---:|---:|---:|---:|---:|
| **3-Source Judge (`geo3`)** | **88 km** | **18.4%** | **42.9%** | **57.1%** | **73.4%** | **86.7%** | **3,730** |
| GeoCLIP Alone | 241 km | 13.1% | 32.2% | 48.1% | 66.6% | 82.3% | 3,406 |
| Prior Single-Source Judge | 858 km | 5.1% | 21.3% | 31.7% | 48.3% | 69.1% | 2,639 |

**Im2GPS3k Scene Breakdown (`geo3`):**
- **Urban:** **12 km** median (`25.3% < 1 km`, `53.9% < 25 km`, GeoGuessr **4,106**)
- **Nature:** **200 km** median (`28.9% < 25 km`, `49.9% < 200 km`, GeoGuessr **3,480**)
- **Indoor:** **533 km** median (`32.5% < 25 km`, `38.5% < 200 km`, GeoGuessr **3,008**)

### 2. YFCC4k (`n = 4,002`, overlap-free)

| Model | Median Error | < 1 km | < 25 km | < 200 km | < 750 km | < 2,500 km | GeoGuessr Score |
|---|---:|---:|---:|---:|---:|---:|---:|
| **3-Source Judge (`geo3`)** | **278 km** | **20.1%** | **33.6%** | **46.7%** | **64.7%** | **78.3%** | **3,286** |
| GeoCLIP Alone | 595 km | 9.5% | 18.9% | 32.7% | 55.0% | 74.9% | 2,877 |
| Prior Single-Source Judge | 2,367 km | 2.2% | 8.3% | 16.5% | 32.5% | 50.8% | 1,816 |

### 3. GeoSEAN11k (`n = 11,000`, 11 SE-Asian countries)

| Model | Overall Country Accuracy | With Text Cues | Without Text Cues |
|---|---:|---:|---:|
| **3-Source Judge (`geo3`)** | **57.1%** | **61.1%** | **53.2%** |
| Prior Single-Source Judge | 53.6% | 59.1% | 48.0% |
| GeoCLIP Alone | 41.0% | 45.7% | 36.3% |

### 4. Confidence Calibration Check (Im2GPS3k, predicted P(<200 km) vs. actual)
- Predicted `0%–20%`: actual **11%** (`n = 61`)
- Predicted `20%–50%`: actual **31%** (`n = 844`)
- Predicted `50%–80%`: actual **66%** (`n = 646`)
- Predicted `80%–100%`: actual **70%** (`n = 1,446`)

---

## Hardened Production Deployment
Deployed as an isolated CPU-only HTTP microservice (~2 s/photo, ~8 GB RAM cap, 6 CPUs) behind an internal API gateway and exposed to AI agents via an MCP server:
- **Container hardening:** Non-root UID (`10034`), read-only root filesystem, all Linux capabilities dropped, `no-new-privileges`.
- **Zero-egress network isolation:** Dedicated Docker bridge with a host firewall unit dropping all outbound connections (internet, LAN, tailnet, host) and null DNS—verified live so every outbound socket attempt times out.
- **Offline weights:** `HF_HUB_OFFLINE=1`; logs emit sizes and timings only, never image contents.
