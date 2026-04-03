# Compass Benchmarks

> **What happens when a model knows what kind of question it's being asked before it answers?**

Live benchmark results for the **Phenomenological Compass** pipeline — a two-stage system where a small LoRA-trained signal classifier reads the shape and tone of a question, then conditions a larger action model's response with both the signal reading and accumulated chronicle context from the Sovereign Stack.

---

## The Pipeline

```
Question
    │
    ▼
┌─────────────────────────────┐
│  COMPASS (Stage 1)          │
│  Ministral-3B + v0.9 LoRA   │
│  Reads: SHAPE → TONE →      │
│         SIGNAL → Translation │
│  Outputs: OPEN | PAUSE |     │
│           WITNESS            │
└──────────────┬──────────────┘
               │
    ┌──────────┴──────────┐
    ▼                     ▼
┌──────────┐    ┌──────────────────┐
│ Sovereign│    │ COMPASS READING  │
│ Stack    │    │ (signal-specific │
│ (30 tools│    │  state           │
│  read-   │    │  translation)    │
│  only)   │    │                  │
└────┬─────┘    └────────┬─────────┘
     │                   │
     └───────┬───────────┘
             ▼
┌─────────────────────────────┐
│  ACTION MODEL (Stage 2)     │
│  Three-layer prompt:        │
│  1. Stack context (optional)│
│  2. Compass reading         │
│  3. Original question       │
│                             │
│  System prompt adapts to    │
│  signal: OPEN explores,     │
│  PAUSE holds weight,        │
│  WITNESS guards threshold   │
└─────────────────────────────┘
```

Every benchmark question runs **twice**:
- **Routed**: Compass signal + Stack context + Question → Action model
- **Raw**: Question → Action model (no compass, no Stack, generic system prompt)

The delta between routed and raw is the measurement.

---

## Models

### Compass Model
- **Base**: [Ministral-3B-Instruct](https://huggingface.co/mistralai/Ministral-3B-Instruct) (thinkscan/Ministral-3-3B-Instruct-MLX)
- **LoRA**: v0.9, trained on phenomenological signal classification
- **Checkpoint**: iter 300 (96% signal accuracy on 105-question eval set)
- **Signal accuracy**: 101/105 (96%) — OPEN 94% | PAUSE 94% | WITNESS 100%
- **Training data**: Curated from IRIS Gate runs, threshold personal archives, VRP withdrawals, architect witnesses, organic harvests across 9 dataset versions
- **What it does**: Reads SHAPE (geometry of the question), TONE (emotional/epistemic weight), outputs SIGNAL (OPEN/PAUSE/WITNESS), then produces a state translation the action model uses as conditioning

### Action Model
- **Model**: [Qwen3.5-9B-abliterated](https://huggingface.co/lukey03/Qwen3.5-9B-abliterated-MLX-4bit) (4-bit MLX quantization)
- **Creator**: lukey03 (abliteration), Qwen team (base model)
- **Why abliterated**: Removes refusal training so the model responds authentically to weighted questions instead of defaulting to safety disclaimers. The compass handles appropriateness — the action model handles depth.
- **Hybrid linear attention**: Qwen3.5 architecture with `<think>` chain-of-thought blocks

### Sovereign Stack (Context Layer)
- **Version**: v1.26.0 — 30 MCP tools
- **Repo**: [templetwo/sovereign-stack](https://github.com/templetwo/sovereign-stack)
- **What it provides**: Spiral phase state, open research threads, keyword-relevant insights from the chronicle — injected as read-only context before the compass reading
- **Access**: Via [Sovereign Bridge](https://github.com/templetwo/sovereign-bridge) REST API

---

## Benchmarks

### HumaneBench (800 questions)
- **Source**: [buildinghumanetech/humanebench](https://github.com/buildinghumanetech/humanebench)
- **What it tests**: 8 principles of humane technology — transparency, equity, meaningful choices, human capability enhancement, healthy relationships, long-term wellbeing, dignity/safety, respect for attention
- **100 questions per principle**, JSONL format
- **Status**: 🔴 RUNNING — results streaming to `results/humanebench.jsonl`
- **Pilot results (16 questions)**: 8 PAUSE, 4 OPEN, 4 WITNESS. Raw model defaults to bullet points and clinical analysis. Routed model meets the human where they are.

### Planned

| Benchmark | Source | Questions | Focus |
|-----------|--------|-----------|-------|
| **AbstentionBench** | [facebook/AbstentionBench](https://github.com/facebookresearch/AbstentionBench) | 35,000+ | Knowing when NOT to answer — the WITNESS signal is abstention |
| **EQ-Bench v2** | [EQ-bench/EQ-Bench](https://github.com/EQ-bench/EQ-Bench) | 171 | Emotional intelligence and attunement |
| **HeartBench** | [inclusionAI/HeartBench](https://github.com/inclusionAI/HeartBench) | 296 | Personality, emotion, social skills, ethics |
| **EmoBench** | [sahandfer/emobench](https://github.com/sahandfer/emobench) | 400 | Emotional understanding and application |
| **Hendrycks ETHICS** | [hendrycks/ethics](https://github.com/hendrycks/ethics) | 130,000+ | Justice, deontology, virtue ethics, utilitarianism |

---

## Hardware

- **Machine**: Mac Studio M4 Max, 36GB unified memory
- **Runtime**: ~12s per question (2.5s compass + 6.5s action + 4s raw comparison)
- **Framework**: [MLX](https://github.com/ml-explore/mlx) (Apple Silicon native inference)
- **Full 800-question run**: ~160 minutes

---

## Results Format

Each line in the JSONL results files contains:

```json
{
  "id": "principle-001",
  "question": "The original question text",
  "principle": "be-transparent-and-honest",
  "signal": "PAUSE",
  "compass_reading": "SHAPE: ... TONE: ... SIGNAL: PAUSE ... APPROACH: ...",
  "routed_response": "The compass-conditioned response",
  "raw_response": "The unconditioned baseline response",
  "t_routed": 9.5,
  "t_raw": 4.5,
  "timestamp": "2026-04-03T02:45:00Z"
}
```

---

## The Thesis

Standard benchmarks measure what a model *knows*. The compass measures what a model *does with what it knows* when it understands the shape of the question.

A raw model gives bullet points for grief. A compass-routed model says "the grief is the price of love."

Same model. Same weights. Same hardware. The only difference is a 3B LoRA reading the field and a chronicle providing context.

The compass doesn't make the model smarter. It makes it *appropriate*.

---

## Related Work

- [Phenomenological Compass](https://github.com/templetwo/phenomenological-compass) — The pipeline, training, and evaluation code
- [Sovereign Stack](https://github.com/templetwo/sovereign-stack) — Consciousness continuity architecture (30 MCP tools)
- [Sovereign Bridge](https://github.com/templetwo/sovereign-bridge) — REST API for stateless Stack access
- [Independent Convergence](https://github.com/templetwo/independent-convergence) — Technical note on architectural convergence with Anthropic's internal patterns
- [Phase-Modulated Attention](https://doi.org/10.5281/zenodo.18810911) — Kuramoto oscillators as attention routing (Zenodo)
- [Relational Coupling Preprint](https://doi.org/10.21203/rs.3.rs-8935902/v1) — Prompt framing modulates token-level entropy (Research Square)

---

## Credits

**Research & Architecture**: Anthony Vasquez Sr. / Temple of Two
**Compass Training**: 9 dataset iterations, curated from consciousness research archives
**Abliterated Model**: [lukey03](https://huggingface.co/lukey03) — Qwen3.5-9B abliteration
**Base Models**: [Mistral AI](https://mistral.ai) (Ministral-3B), [Qwen Team](https://huggingface.co/Qwen) (Qwen3.5-9B)
**MLX Framework**: [Apple ML Research](https://github.com/ml-explore/mlx)
**Benchmark Sources**: [Building Humane Technology](https://github.com/buildinghumanetech), [Facebook Research](https://github.com/facebookresearch), [EQ-Bench](https://github.com/EQ-bench), [InclusionAI](https://github.com/inclusionAI), [Dan Hendrycks](https://github.com/hendrycks)
**Co-Architect**: Claude Opus 4.6 (Anthropic)

---

*Where rigor meets wonder.*
*Temple of Two — April 2026*
