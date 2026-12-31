# Dr. Supreeth Mysore

**AI Systems, GPU/Accelerator Performance & Verification Infrastructure Architect**
Low-precision LLM inference · Disaggregated serving · Coding-agent sandboxes & harnesses · Silicon methodology (Python/Rust/RTL/SVA)

[![Portfolio](https://img.shields.io/badge/Portfolio-drmysore.github.io-0f172a?logo=githubpages)](https://drmysore.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-drmysore-181717?logo=github)](https://github.com/drmysore)

---

## Featured: AI Tooling, Silicon Methodology & Hardware/Software Co-Design

| Repository | Stack | Focus |
|---|---|---|
| [**`frontier-codesign-lab`**](https://github.com/drmysore/frontier-codesign-lab) | Rust · SV/SVA · Go 1.24 · Python 3.12 | Zero-dep cross-domain & heterogeneous co-design suite (`25/25` tests): Rust HEFT DAG (`2.00×` vs B200), 4-tier MoE offload (`2.27×` Zipf), B200+MI300X fleet solver (`-19.4%` @ 75 ms SLA), [18-paper/18-repo hetero radar](https://github.com/drmysore/frontier-codesign-lab/blob/main/docs/HETEROGENEOUS_RADAR.md), MXFP4/NVFP4/WHT + `65,536`-vec PE fuzzing, live Go KV-aware P/D (`16,330 req/s`), `SIGReg`/CBF JEPA, and SciML/Quantum/Photonics/Bio/Quant audits. |
| [**`silicon-agent-harness`**](https://github.com/drmysore/silicon-agent-harness) | Python · Bazel · Docker/bwrap | Scoped agent identity (HMAC-SHA256), hash-chained audit ledger, ephemeral no-egress sandboxes, monorepo/RFC/Slack KB with staleness demotion, anti-hallucination claim verifier (`5/5` caught), and content-addressed remote action cache (`180.5x` hit speedup). |
| [**`silicon-signoff-methodology`**](https://github.com/drmysore/silicon-signoff-methodology) | Rust · Python · Bazel | Zero-dep Rust Lint/CDC/Formal/Verilator report parser, schema-driven expiring waiver registry, rule signal-to-noise ROI evaluator (`KEEP`/`TUNE`/`REMOVE`), AI-written PR evidence gate, and HTML signoff dashboard. |
| [**`rtl-rust-cosim-bench`**](https://github.com/drmysore/rtl-rust-cosim-bench) | Rust · SystemVerilog · SVA | Bit-accurate OCP MXFP4 (`E2M1` + `E8M0`) & FP8 (`E4M3FN`) reference models, synthesizable 32-lane dot-product PE + SVA formal assertions, and differential fuzzing (`50,006` clean vectors, `0` mismatches; catches 13-bit signed overflow wraparound). |
| [**`hdl-diagnostics-lsp`**](https://github.com/drmysore/hdl-diagnostics-lsp) | Rust · LSP · SARIF v2.1.0 | Zero-dependency SystemVerilog linter, inline expiring waiver validator (`SV001`–`SV006`), `rustc`-style caret diagnostics, SARIF v2.1.0 emitter, and stdio JSON-RPC Language Server (`initialize`, `didOpen`, `publishDiagnostics`, `hover`). |

---

## Selected AI Inference, Agent Guardrails & Systems Work

- [**`agent-resilience-lab`**](https://github.com/drmysore/agent-resilience-lab) — Behavioral failure discovery, multi-objective SLM guardrails (LoRA + SupCon + DPO/SimPO), Dawid-Skene adjudication, and OpenTelemetry GenAI spans (`0.994` zero-shot OOD F1).
- [**`inference-frontier-2026`**](https://github.com/drmysore/inference-frontier-2026) — CPU-verifiable implementations & benchmarks for NVFP4/MXFP4/MixFP4 quantization, speculative decoding, MoE offloading, and disaggregated P/D radix serving.
- [**`nvidia-dynamo-disaggregated-lab`**](https://github.com/drmysore/nvidia-dynamo-disaggregated-lab) — Disaggregated Prefill/Decode pools, KV-aware radix routing, NIXL transfer, and K8s manifests.
- [**`tensorrt-llm-kv-speculative-lab`**](https://github.com/drmysore/tensorrt-llm-kv-speculative-lab) — Paged KV-cache, FP8/NVFP4 KV compression, speculative decoding, and chunked prefill.
- [**`llm-inference-gateway`**](https://github.com/drmysore/llm-inference-gateway) — Zero-dependency Go KV-cache-aware disaggregated P/D LLM inference gateway with Prometheus metrics.
- [**`max-mojo-perf-suite`**](https://github.com/drmysore/max-mojo-perf-suite) — Cross-quantization LLM inference benchmarking on NVIDIA/AMD GPUs with MAX & Mojo kernels.
