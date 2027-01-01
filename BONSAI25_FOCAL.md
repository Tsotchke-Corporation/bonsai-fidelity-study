# Bonsai-2.5 and Selenite-Focal at 27B: follow-up measurements

**Tsotchke Corporation / GeoRefine · follow-up addendum: 1 January 2027**

This addendum extends our September 2026 [Bonsai-2 study](REPORT.md) (not affiliated with Prism ML) with measurements of Prism ML's **Ternary-Bonsai-2.5-27B** (`prism-ml/Ternary-Bonsai-2.5-27B-GGUF`, pinned revision `28a7093cc25bc151cc2b284c5570f12ce343fdcf`) alongside our own sub-8 GiB on-disk lossy compression of the same `Qwen/Qwen3.8-27B` parent, [Selenite-Qwen3.8-27B-Focal](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Focal) (part of the [Selenite-Qwen3.8-27B-Focal collection](https://huggingface.co/collections/Tsotchke-Corporation/selenite-qwen38-27b-focal-6b3813e4127ebc96c61b6a05)).

No prior Bonsai-2 measurement, denominator, or threshold in [REPORT.md](REPORT.md) or [data/results.json](data/results.json) was altered. All numbers below carry separate receipts and exact build/budget labels.

## 1. Release links (Selenite-Focal 27B family)

All three variants are derived from [`Qwen/Qwen3.8-27B`](https://huggingface.co/Qwen/Qwen3.8-27B/tree/37561816e66b5b9153b1b64c10968c18c1e6f4a0) (51.75 GiB / 55,563,118,992 B BF16 parent shards) and released under Apache-2.0 as a Research Preview:

- **[Selenite-Qwen3.8-27B-Focal Collection](https://huggingface.co/collections/Tsotchke-Corporation/selenite-qwen38-27b-focal-6b3813e4127ebc96c61b6a05)** — two sub-8 GiB on-disk safetensors checkpoints (7.8548 GiB standard, 7.8910 GiB abliterated) and a 7.634 GiB GGUF base (8.677 GiB standard VLM / 8.728 GiB abliterated VLM).
- **[Selenite-Qwen3.8-27B-Focal](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Focal)** — unified 2-shard safetensors (7.8548 GiB / 8.43 GB, 8,434,042,416 B; 172 rank-32 residual LoRAs; lossless-packed `GLC-UNI1` BF16-source vision encoder with 333 tensors; preserved MTP-1 head; measured on stock `vLLM 0.35.0`, release installation target `georefine-runtime==3.9.1`). Released checkpoint is the Round-2 OPD export preceding the separate Round-2 GRPO phase (distillation only, no RL).
- **[Selenite-Qwen3.8-27B-Abliterated-Focal](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Abliterated-Focal)** — 5-stage MPOA abliterated 2-shard safetensors (7.8910 GiB / 8.47 GB, 8,472,903,319 B; 105/105 MPOA-modified E8 output projections approximated via rank-16 SVD at 11.38% mean / 24.42% max relative Frobenius error and merged onto the frozen Focal adapters → 219 total adapters across ranks 16/32/48; `roundtrip_max_err = 0.0` on disk reload; live `vLLM` smoke returned 402; 0/20 keyword refusal-marker flags on 20 lightweight 256-token-capped probes with no base-Focal control).
- **[Selenite-Qwen3.8-27B-Focal-GGUF](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Focal-GGUF)** — native `georefine-llamacpp` GGUF bundle (7.634 GiB base + 882.95 MiB BF16-source `mmproj` [334 tensors: 111 BF16 + 223 F32] + 185.02 MiB standard LoRA + 237.28 MiB abliterated LoRA = 8.677 GiB standard / 8.728 GiB abliterated VLM, with all Gated DeltaNet LoRA tensors permuted for `llama.cpp`'s 3:1 V-head layout; Blackwell CUDA 12/12 synthetic E8 parity passed [`max rel_l2 = 4.32e-3` at N=1..8, `8.68e-4` at N=32; shared harness prints legacy "METAL" footer], `pp512 = 2,635.96 ± 34.90 tok/s`, `tg128 = 75.26 ± 0.61 tok/s` base; text-only `llama-cli` smoke returned 402 at 61.6 and 60.3 tok/s; `mmproj` image inference was not benchmarked in those logs).

*Tier disclosure:* Selenite-Focal is GeoRefine's lossy sub-8 GiB tier. Unlike [Selenite-Clear](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Clear) (0 ULP bit-exact BF16) and [Selenite-Facet](https://huggingface.co/Tsotchke-Corporation/Selenite-Qwen3.8-27B-Facet) (63/63 SAE layers >= 0.975), neither Ternary-Bonsai-2.5-27B nor Selenite-Qwen3.8-27B-Focal passes GeoRefine's >= 0.975 rare-feature survival gate (**0/63 deciding layers for both**).

## 2. Parent-fidelity comparison (32,704-token Tier-1 bank & matched ~131k FP32 SAE-64)

Selenite-Focal was evaluated directly from its exported 2-shard safetensors pack (`manifest SHA ee2b2baf1902`, 172/172 LoRAs attached, `TF32=False`) on the 3-domain 32,704-token Tier-1 bank (`wikitext2_test` 12,264 tok, `metamath_heldout` 10,220 tok, `magicoder_heldout` 10,220 tok). Ternary-Bonsai-2.5-27B was evaluated on the same three domains from an unpacked BF16 copy (per run ledger) against the live BF16 `Qwen/Qwen3.8-27B` teacher.

**Distinct KL estimators:** Bonsai-2.5's runner measured live full-vocabulary forward KL against BF16 (0.52967 token-weighted / 0.52337 3-domain unweighted). Selenite-Focal's packed evaluator scores against the cached top-64 teacher logit bank and records both renormalized cached top-64 KL (0.22919 token-weighted / 0.22223 unweighted) and unnormalized top-64 raw-logp KL (0.19914 token-weighted / 0.19398 unweighted). Because cached top-64 KL drops tail mass outside top-64, it will generally understate full-vocabulary KL; we report both values explicitly and do not quote a ratio. Top-1 parent token agreement (**84.92% vs. 75.95%**, +8.97 pp) is directly comparable.

| Parent-Fidelity Metric | Ternary-Bonsai-2.5-27B (Unpacked BF16) | Selenite-Qwen3.8-27B-Focal (Post-Export 7.85 GiB) | Comparison |
| :--- | ---: | ---: | :--- |
| **Tier-1 Forward KL** *(token-weighted, 32,704 tok)* | 0.52967 nats *(live full-vocab; unweighted 0.52337)* | 0.22919 nats *(renorm top-64; unweighted 0.22223; raw top-64 0.19914)* | Distinct estimators (no ratio quoted) |
| **Top-1 Parent Token Agreement** *(token-weighted)* | 75.95% *(unweighted 76.40%)* | **84.92%** *(unweighted 85.35%)* | **+8.97 pp** (+8.95 pp unweighted) |
| `wikitext2_test` (12,264 tok) — KL / Top-1 | 0.62425 / 69.20% | 0.33356 *(raw 0.27653)* / **78.42%** | Distinct KL estimators · **+9.22 pp** Top-1 |
| `metamath_heldout` (10,220 tok) — KL / Top-1 | 0.47483 / 79.95% | 0.17860 *(raw 0.16745)* / **89.28%** | Distinct KL estimators · **+9.32 pp** Top-1 |
| `magicoder_heldout` (10,220 tok) — KL / Top-1 | 0.47103 / 80.05% | 0.15454 *(raw 0.13795)* / **88.35%** | Distinct KL estimators · **+8.30 pp** Top-1 |
| **Full WikiText-2 Test PPL** (297,192 tok, `stride=1024`) | *(not measured on 297k full split)* | 7.5606 *(exact single coverage)* | Standalone Focal reading; no matched parent or Bonsai full-split baseline here |
| **Non-Thinking MMLU-570** *(Stage-4A protocol)* | *(not run; thinking MMLU below)* | 75.79% (432/570) | Distinct from thinking MMLU below |
| **Matched ~131k FP32 64-Layer SAE** (L1–63 deciding, `TF32=False`) | 0/63 >= 0.975 · min 0.69666 · med 0.78673 · mean 0.79822 · L64 0.55186 (131,070 tok) | 0/63 >= 0.975 · min 0.60717 · med 0.78686 · mean 0.78134 · L64 0.44424 (130,560 tok) | **Both fail 0.975 (0/63)**; medians tie; Bonsai-2.5 leads on mean, min, L64, and 40 of 63 layers |

![Matched ~131k FP32 parent rare-feature survival across layers 1–63 for Ternary-Bonsai-2.5-27B and Selenite-Qwen3.8-27B-Focal.](figures/sae_survival_bonsai25_focal.svg)

All 64 per-layer survival values (L1–63 deciding + L64 telemetry) are published in [data/sae_layers_bonsai25_focal.csv](data/sae_layers_bonsai25_focal.csv). On our shorter 16,384-token SAE probe, Selenite-Focal scored 0/63 >= 0.975, min 0.59664, mean 0.70998, L64 0.52312 — showing how sample size affects rare-feature counts and why matched ~131k evaluation is necessary for cross-model comparison.

## 3. Downstream benchmarks (matched budgets & extended thinking)

Completion budgets and harness seed (`seed=20261209`, single seed `n=1`) are matched across both sets. Thinking runs requested `temperature=0.6`, `top_p=0.95`, `top_k=20` with no `presence_penalty` set. No uncompressed BF16 parent row was run under this arena harness, and Focal vs. Bonsai-2.5 receipts reflect different revisions of the harness (`git_sha` is `"unknown"` in both). Identical effective sampling and thinking flags are not independently established by the JSON headers alone — Focal math JSONs record top-level `enable_thinking=false` due to task-specific overrides, and the Bonsai-2.5 GGUF build/revision mapping below comes from our internal run ledger rather than being embedded in the evaluation JSONs.

- **Non-64k & 32k track (per run ledger):** `PTQ1_0-mtp` (6.391 GiB) with `mmproj-Q8_0` for vision.
- **63,488-token math track (per run ledger):** `Q2_0.gguf` (7.146 GiB, text-only, no MTP file, no projector) — chosen as the closest-size higher-precision GGUF in the same `28a7093cc` repo evaluated at 63.5k.

| Benchmark & Budget | Bonsai-2.5 Build *(run ledger)* | Ternary-Bonsai-2.5-27B | Selenite-Qwen3.8-27B-Focal (7.85 GiB) | Delta (Focal − Bonsai-2.5) |
| :--- | :--- | ---: | ---: | :--- |
| **ChartQA-200** *(VLM Thinking)* | `PTQ1_0-mtp` 6.391 GiB + `mmproj-Q8_0` | 80.00% (160/200) | **82.50% (165/200)** *(`GLC-UNI1` BF16-source)* | **+2.50 pp** (+5) |
| **google/IFEval** *(541, Non-Think, 1,024 cap)* | `PTQ1_0-mtp` 6.391 GiB | 71.53% (387/541) / 80.10% instr | **74.86% (405/541) / 82.25% instr** *(76 capped)* | **+3.33 pp** (+18) / **+2.16 pp** instr |
| **google/IFEval** *(541, Thinking, 16k cap)* | `PTQ1_0-mtp` 6.391 GiB | 85.21% (461/541) / 90.17% instr | 84.66% (458/541) / 88.85% instr *(51 capped)* | −0.55 pp (−3) / −1.32 pp instr |
| **MMLU-570** *(Thinking, 57 subjects, 16k)* | `PTQ1_0-mtp` 6.391 GiB | 88.42% (504/570) | 86.67% (494/570) | −1.75 pp (−10) |
| **GPQA Diamond** *(198, Thinking, 16k)* | `PTQ1_0-mtp` 6.391 GiB | 54.04% (107/198) | 48.99% (97/198) | −5.05 pp (−10) |
| **HMMT Feb 2026** *(32,768 cap)* | `PTQ1_0-mtp` 6.391 GiB | 51.52% (17/33) | 42.42% (14/33; 20 capped) | −9.09 pp (−3) |
| **AIME 2026** *(32,768 cap)* | `PTQ1_0-mtp` 6.391 GiB | 70.00% (21/30) | 53.33% (16/30; 12 capped) | −16.67 pp (−5) |
| **AIME 2026** *(63,488 cap)* | `Q2_0` 7.146 GiB *(text-only)* | **86.67% (26/30)** · 4 capped · 16,383.5 med tok | 66.67% (20/30; 7 capped; 30,024.5 med tok) | −20.00 pp (−6) |
| **HMMT Feb 2026** *(63,488 cap)* | `Q2_0` 7.146 GiB *(text-only)* | **75.76% (25/33)** · 7 capped · 25,327 med tok | 51.52% (17/33; 15 capped; 44,008 med tok) | −24.24 pp (−8) |
| **AIME 2026 (126,976 cap, 128k ctx)** | *(no Bonsai-2.5 128k run)* | *(unmeasured at 128k)* | **76.67% (23/30; 2 capped; 32,199.5 med tok)** | *(+10.00 pp / +3 vs. 63.5k; extended-budget Selenite-Focal only)* |

## 4. Summary of the comparison

- **Scoreboard (2 ahead, 7 behind on a single seed):** Selenite-Focal (7.8548 GiB on disk, distillation only, no RL) leads Ternary-Bonsai-2.5-27B on 3-domain Top-1 parent agreement (84.92% vs. 75.95%, +8.97 pp), ChartQA-200 (+5 items), and IFEval non-thinking (+18 prompts), while trailing on IFEval thinking (−3), MMLU-570 (−10), GPQA Diamond (−10), and competition math (3–8 problems per set). Both models fail our 0.975 SAE rare-feature survival gate (0/63 deciding layers each); medians tie while Bonsai-2.5 leads on mean, min, L64, and 40 of 63 layers.
- **Truncations, paired completion accuracy, and repetition loops:** Defining conditional completed accuracy as `correct / non-truncated` (distinct from the receipt field `completed_correct_pct`, which divides by total `n`), Focal scores 20/23 (86.96%) on AIME 63.5k and 16/18 (88.89%) on HMMT 63.5k, while Bonsai-2.5 `Q2_0` scores 26/26 (100%) and 25/26 (96.15%). On items both models completed, Focal went 18/21 vs. 21/21 on AIME 63.5k and 15/17 vs. 17/17 on HMMT 63.5k. Focal thinks nearly twice as long (30,024.5 vs. 16,383.5 median tokens on AIME 63.5k; 44,008 vs. 25,327 on HMMT 63.5k) and hits caps more often (7 vs. 4 on AIME; 15 vs. 7 on HMMT). Raising Focal's AIME cap to 126,976 tokens lifts the score from 20/30 (66.67%) to **23/30 (76.67%)** with 28/30 completed (23/28 = 82.14% conditional); both remaining truncations (`idx 6`, `idx 29`) are pure token repetition loops (`presence_penalty` unset), confirming that headroom recovers +3 problems while repetition loops and 5 completed errors remain.

## 5. Serving & VRAM receipts (Blackwell RTX PRO 6000)

- **Stock `vLLM 0.35.0` (`GEOREFINE_COMPRESSED_EMBED=1`, MTP-1 on):** Cap runs recorded `georefine-runtime` 3.8.3 in the patched environment; the release pins `georefine-runtime==3.9.1`.
  - **Simulated 16 GB VRAM cap (`util=0.17`, 8,192 ctx, `--max-num-seqs 16`):** 14.54 GiB (14,894 MiB) sampled once after one smoke request (8.87 GiB reported weights, 9,681 BF16 KV tokens / ~1.18 full 8k contexts, 402 PASS in 1.19 s).
  - **Simulated 24 GB VRAM cap (`util=0.25`, 32,768 ctx, `--max-num-seqs 16`):** 22.11 GiB (22,638 MiB) sampled once after one smoke request (8.87 GiB reported weights, 104,605 BF16 KV tokens, 402 PASS in 1.19 s).
  - **Six-cell serving grid (2k / 8k / 16k prompt, 256 output, `runs=2`, 54/54 succeeded, 0 errors / 0 OOM; `vLLM` preallocates ~86.3 GiB baseline KV pool by default):**
    - Default embed (10.65 GiB logged weights): `B=1` decode 84.46 / 74.73 / 78.00 tok/s (TTFT 0.55 / 2.12 / 4.40 s); `B=8` aggregate output 162.58 / 79.25 / 46.15 tok/s (TTFT 4.12 / 13.45 / 24.52 s; peak prefill 3,842.5 tok/s; 49.5% 6-cell mean MTP acceptance).
    - Compressed embed (8.87 GiB logged weights): `B=1` decode 79.54 / 72.50 / 75.71 tok/s (TTFT 0.56 / 2.12 / 4.40 s); `B=8` aggregate output 162.50 / 77.98 / 45.59 tok/s (TTFT 4.14 / 13.74 / 24.77 s; peak prefill 3,843.1 tok/s; 47.8% 6-cell mean MTP acceptance).
- **Native `georefine-llamacpp` CUDA (Blackwell, `b13368-7b923e60a` with GeoRefine mods, `-ngl 99 -fa 1`):** 12/12 synthetic E8 CUDA parity cases passed (`max rel_l2 = 4.32e-3` at N=1..8, `8.68e-4` at N=32; shared harness prints legacy "METAL" footer), `pp512 = 2,635.96 ± 34.90 tok/s`, `tg128 = 75.26 ± 0.61 tok/s` base; text-only `llama-cli` smoke returned 402 at 61.6 tok/s (standard LoRA) and 60.3 tok/s (abliterated LoRA).

All structured comparison values are recorded in [data/bonsai25_focal_comparison.json](data/bonsai25_focal_comparison.json) and verified by [tests/test_public_data.py](tests/test_public_data.py).
