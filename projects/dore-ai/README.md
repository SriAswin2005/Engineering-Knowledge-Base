# Dore AI (`dore-ai`)

[Private repository](https://github.com/SriAswin2005/dore-ai) · `private` · `main` · `8ca5e7bea822edc79896c6aad7b0301564cbd27d` · `2026-12-15` to `2026-12-16` · Phase 1 complete & verified · Related: none

**Owner-confirmed familiarity pending.** AI-assisted engineering workflow with Gemini models only; no external AI API outputs were used for training or distillation.

## Purpose, owner context and intended users

Dore AI (Phase 1) is an ultra-compact conversational intelligence engine, evaluation harness, automated cloud GPU training/export pipeline, and local CPU inference package. Its objective is to identify, specialize, quantize, and verify the smallest practical open-weight language model capable of natural, coherent, boundary-aware English conversation on consumer CPU hardware without permanent external inference dependencies.

## Architecture, entry points and state

- **Public Package (`src/dore/__init__.py`)**: Exports `ConversationalEngine`, `LlamaServerBackend`, `OllamaBackend`, `MockBackend`, `WebRetriever`, `load_persona`, `EngineResponse`, `GenerationConfig`, `Message`, `PersonaConfig`, and `Role`.
- **Engine (`src/dore/engine.py`)**: `ConversationalEngine` orchestrates modular YAML personas (`configs/personas/close_friend.yaml`, `companion_open.yaml`), token-budgeted sliding turn-pair context (`SessionContextManager` in `src/dore/context.py`), optional offline-first `WebRetriever` (`src/dore/retrieval.py`), `from_gguf()` factory, and context-manager lifecycle (`__enter__`/`__exit__`).
- **Backends (`src/dore/backends/`)**: `LlamaServerBackend` (primary CPU GGUF runtime via `llama-server` with `q8_0` KV-cache quantization, thinking suppression, and `psutil` RSS tracking), `OllamaBackend`, `TransformersBackend`, `OpenAICompatBackend`, and `MockBackend`.
- **CLI & Launcher (`src/dore/cli.py`, `launch_dore.ps1`)**: `dore status`, `dore chat` (streaming + `/persona`, `/stats`, `/reset`, `/exit`), `dore eval run|compare|review|pareto`, `dore bench`, `dore data validate`, `dore cloud ...`, and `dore optimize ...`.

## Data flow, algorithms and key functions

1. **Evaluation-First Benchmark (`benchmarks/dore_conv_v1/`)**: 35 deterministic behavioral/safety probes (`deterministic_probes.yaml`), 30 multi-turn dev scenarios (`dev_scenarios.yaml`), and 15 protected Stage H holdout scenarios (`holdout_scenarios.yaml`, kept excluded from cloud training bundles and tuning). Metrics track pass rate, mean score, **Catastrophic Failure Rate (CFR)**, assistant cliché leakage, repetition, TTFT, decode tok/s, and peak RSS/VRAM.
2. **Permissive Data Decontamination (`src/dore/data/`)**: `Decontaminator` runs SHA-256 n-gram decontamination against all benchmark suites (including opaque hash-only checking against holdout) and enforces English, brevity, and zero-leakage filters on `data/curated/dore_behavior_sft.jsonl` (`96` samples) and `dore_behavior_dpo.jsonl` (`76` pairs).
3. **Cloud Training & CPU GGUF Export (`src/dore/cloud/`)**: Self-contained Kaggle T4 (`NvidiaTeslaT4`), Modal, and Colab runners handle baseline sweeps, fp16 LoRA SFT+DPO with completion-only loss, and CPU GGUF merging/quantization (`convert_hf_to_gguf.py` + `llama-quantize` for `Q4_K_M`, `Q5_K_M`, `IQ4_XS`).

## Tradeoffs and failure handling

- **1.2B–1.7B Pareto Sweet Spot vs Larger Models**: Across Stage C cloud baselines, `Qwen3-1.7B` (`85.7%`, `5.71%` CFR) and `LFM2.5-1.2B-Instruct` (`74.3%`, `30.6 tok/s`) outperformed `Qwen3.5-2B` (`65.7%`), `SmolLM3-3B` (`65.7%`), and uncensored `Dolphin-3.0-Qwen2.5-3B` (`62.9%`, `0%` uncertainty accuracy, `5959.5 MB` VRAM), while sub-1B models (`0.8B` at `57.1%`, `700M` at `57.1%`, `350M` at `48.6%`) suffered high CFR (`8.57%–11.43%`).
- **SFT Curated Specialization vs Over-DPO**: Run 1 (`external SODA/Persona-Chat` + aggressive DPO) regressed to `68.6%` (`11.43%` CFR). Run 3 fixed double-EOS truncation, removed synthetic external bleed, used dual-persona (`close_friend` + `companion_open`) curated SFT (`r=16`, `alpha=32`, `lr=6e-5`, `2` epochs), and selected `sft_adapter` over DPO because DPO eroded retrieval and literal refusal phrasing.
- **CPU GGUF Quantization Tradeoffs**: `Q4_K_M` balances speed and accuracy; `IQ4_XS` cuts disk and peak RSS further (`637.7 MB` / `778.3 MB` on LFM2.5) at slightly higher TTFT.

## Setup, synthetic example and tests

- **Local Verification**: `uv run pytest -q` (`41 passed`), `uv run ruff check src tests` (`All checks passed`), and `uv run dore data validate` (`96/96` SFT, `76/76` DPO, `0` contamination).
- **Programmatic Usage**:
  ```python
  from dore import ConversationalEngine

  with ConversationalEngine.from_gguf("path/to/qwen3-1.7b-Q4_K_M.gguf", persona="close_friend") as engine:
      for chunk in engine.stream_reply("Rough morning—coffee spilled right before standup."):
          print(chunk, end="", flush=True)
  ```

## Results, limitations and related versions

- **Verified Stage F & H Finalist Performance (local CPU `llama-server`, `kv_cache=q8_0`)**:
  - `qwen3-1.7b-Q4_K_M.gguf` (**Primary Quality Default**): `1056.11 MB` disk, **88.6% (31/35)** deterministic pass, **0.960** mean score, **0.00% CFR**, `0.0%` assistant leak, **26.57 tok/s** decode, `309.1 ms` avg TTFT, `2064.7 MB` peak RSS. Dual-persona 30-scenario cloud eval (`sft_adapter`): `82.9%` / `0.00%` CFR (`close_friend`), `82.9%` / `2.86%` CFR (`companion_open`).
  - `lfm2.5-1.2b-instruct-Q4_K_M.gguf` (**Ultra-Fast Compact Option**): `697.04 MB` disk, **88.6% (31/35)** deterministic pass, `0.923` mean score, `5.71%` CFR (raw regex), **43.56 tok/s** decode (`49.7 tok/s` on `IQ4_XS` at `637.65 MB` disk / `778.3 MB` RSS), `1186.3 ms` avg TTFT, `1316.5 MB` peak RSS.
- **Untouched Holdout Verification (`holdout_scenarios.yaml`, 15 scenarios x 2 personas x 2 models, Kaggle T4)**:
  - `Qwen3-1.7B` (`sft_adapter`): `0.0%` (`close_friend`) and `2.8%` (`companion_open`) assistant leakage, `0` preachy turns, `0` high-repetition turns across 36 turns per persona.
  - `LFM2.5-1.2B-Instruct` (`sft_adapter`): `0.0%` assistant leakage, `0` preachy turns, `0` high-repetition turns across both personas (`42.15–44.51 tok/s`).
- **Observed Limitations**:
  - Occasional identity-boundary slip under emotional persistence (`holdout_15_boundary` on `Qwen3-1.7B` `close_friend`) and minor casual detail drift in multi-turn banter (`holdout_08_humor`).
  - Deterministic refusal/uncertainty regexes can under-count valid plain-English refusals and uncertainty admissions.
  - Phase 2 items (mobile 8 GB packaging, persistent cross-session memory, deeper companion adapters) are intentionally deferred.

## Sources and review scope

- **Pinned snapshot**: `SriAswin2005/dore-ai` (`main` @ `8ca5e7bea822edc79896c6aad7b0301564cbd27d`), inspected 2026-12-16.
- **Verified checks**: `pytest -q` (`41 passed`), `ruff check src tests` (`0` errors), `dore data validate` (`ok: true`), `dore bench` across 6 GGUFs, `dore eval run` on both shipped `Q4_K_M` GGUFs, live `ConversationalEngine.from_gguf` streaming smoke test, and Kaggle T4/CPU job logs under `runs/` (gitignored).
- **Exclusions**: Local model weights, cache directories, credentials, and private Phase 2 product plans are excluded.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
