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

- **Weights in memory.** The model's weights as layer tiles in the 24 GB VRAM
  tank and the 61 GB RAM tank. For `qwen4:35b-a3b` the split is measured from
  the running load (`ollama ps`: 20.85 GB in VRAM, 65,536-token context).
  Other models are modeled at the same layer rule (24 GB x 0.94 usable).
- **One token, layer by layer.** A token walks the 41 transformer layers; layers
  that live in VRAM run fast and layers that live in RAM run slower. The read bar grows
  with the weights the token actually reads.
- **Inside one layer.** Mixture-of-experts models route each token to 8 of 256
  experts plus 1 shared expert (3.1% of the routed experts). Dense models show
  the whole FFN firing for every token.
- **Mixture of experts, full screen.** The MoE detail toggle in the masthead
  opens a full-width detail of one MoE layer: a strip above the router and
  expert grid shows all 41 transformer layers with the active layer highlighted;
  each layer's top expert for the current token appears when the walk reaches
  that layer, any layer tile can be clicked (or focused and Entered) to jump
  the walk to that layer paused at its final step (experts and weights shown),
  then a next-token slot
  that reveals an example token only after layer 40 finishes, then a router with the 256-score heatmap, the top-8 score list and their sum, a 16x16 grid of numbered
  experts with the top 8 selected, and a weighted sum of the 8 expert outputs,
  plus a weighted-vs-equal bar showing how the weights shape the output.
  It steps through score, select, run and sum for each layer, with the read size
  per layer.

## The models in the picker

| Model | Params | Layers | Experts | Weights | VRAM / RAM |
|---|---|---|---|---|---|
| `qwen4:35b-a3b` | 56.4B (3.0B active) | 41 | 256, top 8 | 36.08 GB | 20.85 / 15.23 GB, measured |
| `qwen3.8-27b:q4_k_s` | 27.3B dense | 64 | none | 15.36 GB | all in VRAM, modeled |
| `llama3.2:3b` | 3.2B dense | 28 | none | 2.02 GB | all in VRAM, modeled |

Sizes, layer counts, expert counts and context lengths come from
`ollama show` and `/api/tags` on the machine (29 Dec 2026). Per-token reads are
derived from the active-parameter count at the model's quantization.
