# How qwen4 runs on a 24 GB card

An animated explainer of how a 56.4B-parameter model runs on an RTX 3090 with
24 GB of VRAM and 61 GB of RAM. Pick any of the local Ollama models and the
layout, the memory split and the per-token read update with it.

Single file, no build step: `index.html` plus bundled IBM Plex fonts (Sans,
Serif, Mono) and a favicon. The look is a light "field note" sheet: paper
background, ink rules, teal for VRAM and burnt orange for RAM.

**Live:** https://jacoblbagent.github.io/qwen4-24gb/
**Local:** http://localhost:5229/

## What it shows

- **Weights in memory.** The model's weights as block tiles in the 24 GB VRAM
  tank and the 61 GB RAM tank. For `qwen4:35b-a3b` the split is measured from
  the running load (`ollama ps`: 20.85 GB in VRAM, 65,536-token context).
  Other models are modeled at the same layer rule (24 GB x 0.94 usable).
- **One token, block by block.** A token walks the 41 blocks; blocks that live
  in VRAM run fast and blocks that live in RAM run slower. The read bar grows
  with the weights the token actually reads.
- **Inside one block.** Mixture-of-experts models route each token to 8 of 256
  experts plus 1 shared expert (3.1% of the routed experts). Dense models show
  the whole FFN firing for every token.

## The models in the picker

| Model | Params | Blocks | Experts | Weights | VRAM / RAM |
|---|---|---|---|---|---|
| `qwen4:35b-a3b` | 56.4B (3.0B active) | 41 | 256, top 8 | 36.08 GB | 20.85 / 15.23 GB, measured |
| `qwen3.6:latest` | 36.0B (3.0B active) | 40 | 256, top 8 | 23.94 GB | 22.56 / 1.38 GB, modeled |
| `qwen3.6-27b:latest` | 27.8B dense | 64 | none | 17.42 GB | all in VRAM, modeled |
| `qwen3.8-27b:q4_k_s` | 27.3B dense | 64 | none | 15.36 GB | all in VRAM, modeled |
| `qwen3-14b:latest` | 14.8B dense | 40 | none | 9.28 GB | all in VRAM, modeled |
| `llama3.2:3b` | 3.2B dense | 28 | none | 2.02 GB | all in VRAM, modeled |

Sizes, block counts, expert counts and context lengths come from
`ollama show` and `/api/tags` on the machine (29 Dec 2026). Per-token reads are
derived from the active-parameter count at the model's quantization.
