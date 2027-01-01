# Changelog

## 1.1.0 — 1 January 2027

- Added [BONSAI25_FOCAL.md](BONSAI25_FOCAL.md) with follow-up measurements of Prism ML's **Ternary-Bonsai-2.5-27B** (`28a7093cc`) alongside our own sub-8 GiB lossy compression of `Qwen/Qwen3.8-27B` ([Selenite-Qwen3.8-27B-Focal](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Focal), [Abliterated-Focal](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Abliterated-Focal), [Focal-GGUF](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Focal-GGUF), and the [collection](https://huggingface.co/collections/Tsotchke-Corporation/selenite-qwen38-27b-focal-6b3813e4127ebc96c61b6a05)).
- Published matched `~131k` FP32 64-layer SAE per-layer curves ([data/sae_layers_bonsai25_focal.csv](data/sae_layers_bonsai25_focal.csv), [figures/sae_survival_bonsai25_focal.svg](figures/sae_survival_bonsai25_focal.svg)) and structured comparison receipts ([data/bonsai25_focal_comparison.json](data/bonsai25_focal_comparison.json)) with automated unit-test verification.
- **No prior Bonsai-2 measurement, denominator, or quality-gate threshold from 1.0.x was modified.**

## 1.0.1 — 28 September 2026

- Put the GeoRefine quality-gate definitions, thresholds, Bonsai-2 results and interpretation directly in the main report and a dedicated [gate guide](QUALITY_GATES.md).
- Added a 63-layer feature-survival figure generated from the already published per-layer data, with the same-run Q8_0 control and the 0.975 criterion.
- Expanded the machine-readable gate ledger and public checks. **No model was rerun and no prior measurement or threshold was changed.**
- Retitled the paired task chart with the exact Bonsai-2 and BF16 parent comparison and added accessible SVG titles.

## 1.0.0 — 28 September 2026

- Published the independent Bonsai 27B report, methods, technical tables and low-bit repair research, plus 5,403 response-free paired outcome rows and 63 SAE layer rows.
