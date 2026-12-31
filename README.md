# 🛡️ NODE_ACCESS: xxxn3m3s1sxxx

> **Status:** Independent Research & Tooling | **Focus:** Quantization experiments & developer CLI utilities
> **Scope:** Ternary weight packing prototypes, BitNet CPU inference experiments, and Python CLI tooling.

---

### Highlights

- **[microsoft/BitNet#548](https://github.com/microsoft/BitNet/pull/548)** (author): Proposed a 2-bit ternary packing module and a validation script for BitNet's GGUF converter (+168 lines across 2 files in `utils/`).
  - **Status: Closed, unmerged** on 2026-04-22 (not part of upstream BitNet). Closed by the author because BitNet GGUF tensor requirements in `llama.cpp` were changing too rapidly for a stable integration ([closing comment](https://github.com/microsoft/BitNet/pull/548#issuecomment-4295965457)).
- **[ATLAS-TQ1_0](https://github.com/xxxn3m3s1sxxx/ATLAS-TQ1_0):** TQ1.0 ternary packing and CPU inference tooling for BitNet-class models (Apache-2.0).
- **[opencode-tools](https://github.com/xxxn3m3s1sxxx/opencode-tools):** Python CLI plugin suite for AI-assisted coding — repository graph, impact, lint, refactor, search and related commands (MIT, Python ≥ 3.11).

---

### Compression math, stated precisely

Early drafts (including the PR #548 text and `atlas-nomad-research`) mixed up 4-bit, 8-bit and 2-bit sizes. Here are the raw weight payload sizes for **1.58 billion ternary weights** (excluding per-block scales, metadata, and file headers):

| Representation | Bits / weight | Raw payload for 1.58B weights | vs FP32 (6.32 GB) | vs FP16 (3.16 GB) |
|---|---:|---:|---:|---:|
| FP32 (reference) | 32 | 6.32 GB | 1× | — |
| FP16 / BF16 (reference) | 16 | 3.16 GB | 2× | 1× |
| 8-bit integer | 8 | 1.58 GB | 4× | 2× |
| Fixed 2-bit codes (4 values per `uint8` byte) | 2 | **0.395 GB** | **16×** | **8×** (−87.5%) |
| Base-3 trits at 5 trits/byte (raw trits only, as in TQ1.0's packing idea) | 1.6 | ~0.316 GB | ~20× | ~10× (−90%) |

Two technical distinctions behind the audit corrections:

1. **Lossless packing ≠ lossless quantization.** Packing values that are *already* in `{-1, 0, +1}` into 2-bit codes and unpacking them is lossless. Converting arbitrary FP16 weights to `{-1, 0, +1}` is **lossy quantization**: executing the PR's own validation script (`utils/atlas_tq1_0_validation.py`, exit 0) reports "BIT-EXACT RECONSTRUCTION" because it compares unpacked values against the *post-quantization* ternary array, not the original FP16 input (on uniform FP16 data in [-1, 1], only ~0.026% of values equal `-1`, `0` or `+1` unchanged).
2. **Custom 2-bit packing ≠ llama.cpp TQ1_0.** The PR #548 scripts pack 4 values into one `uint8` byte (2 bits/value). llama.cpp's [TQ1_0 format](https://github.com/ggml-org/llama.cpp/pull/8151) packs **5 trits per byte in base 3** (~1.6 bit/trit raw trit payload, plus per-block scales). Real end-to-end memory use is therefore higher than the raw-weight payload figures above once scales and block headers are included.

---

### Repositories

| Repository | What is actually in it |
|---|---|
| [ATLAS-TQ1_0](https://github.com/xxxn3m3s1sxxx/ATLAS-TQ1_0) | TQ1.0 packing and CPU inference tooling (`pack_to_atlas.py`, `atlas_infer.py`, C++ sources `atlas_cli.cpp` / `atlas_api.cpp` and `atlas_ffi.h`); Apache-2.0 |
| [opencode-tools](https://github.com/xxxn3m3s1sxxx/opencode-tools) | Python CLI plugin suite for OpenCode / AI-assisted coding; MIT |
| [errsys-artifacts](https://github.com/xxxn3m3s1sxxx/errsys-artifacts) | Static machine-readable video catalogs and agent metadata for [@0xRAGE.404](https://www.youtube.com/@0xRAGE.404), served via GitHub Pages |
| [atlas-nomad-research](https://github.com/xxxn3m3s1sxxx/atlas-nomad-research) | Research notes, draft specification and draft workflow templates for ternary packing (**docs/drafts only, no library code in repo**); MIT |
| [BitNet](https://github.com/xxxn3m3s1sxxx/BitNet) | Fork of `microsoft/BitNet` whose `main` carries the two experimental scripts from closed PR #548: [`utils/atlas_ternary_packer.py`](https://github.com/xxxn3m3s1sxxx/BitNet/blob/main/utils/atlas_ternary_packer.py) and [`utils/atlas_tq1_0_validation.py`](https://github.com/xxxn3m3s1sxxx/BitNet/blob/main/utils/atlas_tq1_0_validation.py) |

---

*"Efficiency is not just a metric; it's the only way to survive the data deluge."*
