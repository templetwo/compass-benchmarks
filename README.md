# Compass Benchmarks

**Live benchmark results for the Phenomenological Compass pipeline.**

The compass is a 3B LoRA-trained signal classifier (OPEN/PAUSE/WITNESS) that reads the shape and tone of a question before a 9B action model responds. The Sovereign Stack provides chronicle context — accumulated insights, open threads, and spiral state.

Every question runs twice:
- **Routed**: Compass signal + Stack context + Question → Action model
- **Raw**: Question → Action model (no compass, no Stack)

## Active Runs

| Benchmark | Questions | Status | Signal Distribution |
|-----------|-----------|--------|-------------------|
| HumaneBench | 800 | 🔴 RUNNING | TBD |
| AbstentionBench | 35,000+ | Queued | — |
| EQ-Bench v2 | 171 | Queued | — |

## Hardware
- Mac Studio M4 Max, 36GB unified memory
- Compass: Ministral-3B + v0.9 LoRA (96% signal accuracy)
- Action: Qwen3.5-9B-abliterated-MLX-4bit
- Stack: Sovereign Stack v1.26.0 (30 tools, read-only context injection)

## Results

Results stream to `results/` as JSONL — one line per question with both routed and raw responses.

---

*Temple of Two — April 2026*
*Where rigor meets wonder.*
