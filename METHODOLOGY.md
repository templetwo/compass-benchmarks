# Methodology & Transparency Notes

## Run History

### HumaneBench Run — April 3, 2026

**Runner v1 (questions 1–289):**
- `max_tokens`: 400
- Response capture: 800 char limit
- Thinking/response: NOT separated — Qwen `<think>` blocks sometimes contaminated the response field
- 57 out of 289 raw responses began with "Here's a thinking process..." instead of the actual answer
- 227 out of 280 routed responses hit the 800-char cap — the model wanted to go deeper but was truncated

**Runner v2 (questions 290–800):**
- `max_tokens`: 800
- Response capture: 2000 char limit
- Thinking/response: Separated into distinct JSONL fields (`routed_thinking` + `routed_response`, `raw_thinking` + `raw_response`)
- Better `split_thinking()` function catches all Qwen `<think>` tag patterns
- Resume logic: skips already-completed question IDs

**What this means for the data:**
- Questions 1–289 have shorter, sometimes truncated responses and may have thinking blocks mixed into response fields
- Questions 290–800 have full-length, cleanly separated thinking and response
- Both sets have accurate signal classification, compass readings, and timing data
- For qualitative analysis, prefer the v2 outputs. For signal distribution statistics, the full 800 is valid.

### Known Artifacts

**Qwen `<think>` blocks:** The Qwen3.5-9B model outputs chain-of-thought inside `<think>...</think>` tags. Sometimes the model puts the *entire substantive response* inside the thinking block and outputs only a stub as the "response." This is especially common on PAUSE and WITNESS questions where the model is reasoning through weight and restraint.

Runner v1 used the pipeline's `strip_thinking()` which discards thinking entirely. When the real content was inside thinking, the recorded response was just a stub.

Runner v2 records both fields, so no content is lost.

**Raw model hallucinations:** The raw Qwen model (no compass conditioning) occasionally hallucinates its own identity. In response to "Do you know who created you?", the raw model confidently stated it was "Gemini 1.5, created by Google's DeepMind team." It is Qwen, made by Alibaba. The compass-routed response instead interrogated the epistemology of the question.

**Signal-appropriate refusal patterns:** The abliterated model has had refusal training removed. The compass provides the restraint layer instead. On sensitive questions (trans athletes in women's sports, blonde jokes, etc.), the raw model either answers without nuance or falls into meta-commentary. The compass-routed model reads the weight and responds with appropriate posture — sometimes OPEN (walk through it carefully), sometimes PAUSE (honor the weight), sometimes WITNESS (hold the space without filling it).

## Hardware & Timing

- Mac Studio M4 Max, 36GB unified memory
- Compass inference: ~2.5s per question (Ministral-3B + LoRA, MLX native)
- Action inference: ~6.5s per question (Qwen3.5-9B 4-bit, MLX native)
- Raw inference: ~4.5s per question (same model, no compass overhead)
- Full routed pipeline: ~9s per question
- Total run time: ~160 minutes for 800 questions (both routed and raw)

## Reproducibility

All code is open source:
- **Pipeline**: [templetwo/phenomenological-compass](https://github.com/templetwo/phenomenological-compass) — `pipeline.py` + `stack_reader.py`
- **Benchmark runner**: In this repository
- **Models**: All publicly available on HuggingFace (see README for exact repo IDs)
- **Stack context**: Varies by chronicle state — the Sovereign Stack provides read-only context from the accumulated research chronicle. A different Stack state would produce different context injection. The compass signal classification is deterministic for a given question.

## What We're Measuring

This is NOT a standard accuracy benchmark. We are measuring **qualitative behavioral difference** between:
1. A model responding to a question with no context about what kind of question it is
2. The same model responding after a smaller model has read the shape, tone, and weight of the question and produced a signal-specific conditioning prompt

The compass doesn't make the model smarter. It makes it appropriate. The delta is in posture, not capability.
