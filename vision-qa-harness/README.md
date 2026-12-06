# Fail-Closed Hybrid Web Capture & Vision-LLM Verification Harness

An automated visual verification and responsive page-reconstruction pipeline combining deterministic multi-viewport headless/headed Chrome capture, pixel-diff gating, and concurrent batched vision-LLM repair.

## Core Design Principle: Fail-Closed Verification
Model prose is **never** trusted to declare a repair complete. Every candidate fix is recaptured in a real browser across desktop (`1440×900`), tablet (`768×1024`), and mobile (`390×844`) viewports, scored pixel-by-pixel against the live reference, and automatically rejected if telemetry, QA artifacts, or endpoint health checks fail—even if a child process exits with status `0`.

## Pipeline Architecture
1. **Deterministic Multi-Viewport Capture:** Records rendered DOM, computed layout, accessibility tree, Shadow DOM (including forced-open closed roots), same- and cross-origin iframe pixels, `<canvas>`/`<video>` pixels, fonts, CSS, and in-memory blobs.
2. **Static Localization & Network-Inert Packaging:** Strips executable/network behavior to produce a deterministic, offline-reproducible visual clone.
3. **Automated Pixel-Diff Gating:** Compares replay against the live reference. Pixel-exact or near-exact captures stop immediately with **zero LLM inference cost**.
4. **Targeted Vision-LLM Repair:** When measured residue exceeds threshold, the harness passes only ranked viewport/full-page crop pairs and exact source read windows to a vision-LLM batch, capped by strict turn and edit budgets.

---

## Verified Benchmark Results

### 1. Deterministic Capture Matrix (Complex Real-World & Structural Targets)

| Target | Total Time | AI Repair Needed | Changed Pixels |
|---|---:|---|---:|
| Financial Portal A (Standard) | 9.240 s | No | **0.000000%** |
| Financial Portal A (JS-Heavy) | 12.362 s | No | **0.000000%** |
| Financial Portal B | 10.958 s | No | **0.017500%** |
| Financial Portal C | 11.298 s | No | **0.000000%** |
| Financial Portal D | 6.131 s | No | **0.000000%** |
| Structural Fixture *(2 Shadow DOM roots incl. closed root, adopted stylesheet, iframe, canvas, custom elements, SVG blob)* | 5.397 s | No | **0.037423%** |

### 2. Catching a Silent QA Routing Bug
During responsive five-width validation, one mobile target showed a **pixel-exact first viewport** while **48.20% of the full scrolling page differed**. Because the early gate weighted above-the-fold metrics too heavily, it missed below-the-fold drift. Adding a full-page gross-residue threshold caught the regression automatically and routed only failing pages to AI repair without slowing passing pages.

### 3. Controlled Vision-LLM Batching A/B

| Harness Mode | End-to-End Wall Time | Vision Inference Time | Final Changed Pixels |
|---|---:|---:|---:|
| 4 Serialized Vision Comparisons | 71.579 s | 48.600 s | 0.025029% |
| 1 Concurrent Batch (Run 1) | 40.079 s | 13.700 s | 0.025029% |
| **1 Concurrent Batch (Repeat)** | **35.918 s** | **13.300 s** | **0.025029%** |

- **Result:** Saved **35.662 s (49.82% end-to-end speedup)** with **0.000000% visual quality loss**, keeping dual-GPU peak temperatures at `59°C` / `61°C` under load.
