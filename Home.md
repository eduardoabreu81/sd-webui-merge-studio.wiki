# Merge Studio Wiki

The [README](https://github.com/eduardoabreu81/sd-webui-merge-studio) covers
installation and the everyday path through each tab. This wiki holds the
reference material: how each merge mode is defined, what an AIO checkpoint
actually contains, why Anima needs its own rules, and what to do when a result
is not what you expected.

## Pages

| Page | What is in it |
| :--- | :--- |
| **[Merge Modes](Merge-Modes)** | The eleven modes and their formulas, Multi Sum, per-block weights, and the test merge. |
| **[Anima Merges](Anima-Merges)** | Cross-generation merges, inserted blocks, Blend vs Delta, and the LLM adapter. |
| **[AIO Checkpoints](AIO-Checkpoints)** | Self-contained checkpoints: the component rows, what each architecture needs, and how validation works. |
| **[LoRA Tools](LoRA-Tools)** | Baking LoRAs into a checkpoint (also from a pasted prompt), merging several LoRAs into one adapter, and extracting a LoRA from a finetune. |
| **[Recipes and Inspector](Recipes-and-Inspector)** | What a recipe stores, portable recipes, and reading merges made in other tools. |
| **[Quantization and Formats](Quantization-and-Formats)** | Output precisions from FP32 to W4A8, which layers each architecture keeps at full precision, what cannot be converted, and the Quant Format Doctor. |
| **[HTTP API](HTTP-API)** | Starting merges, bakes, conversions and LoRA jobs from a script or an AI assistant: every route and field. |
| **[Troubleshooting](Troubleshooting)** | Known traps, refusals explained, and what to check first. |
| **[Changelog](Changelog)** | What each version brought |

## Scope

Merge Studio is built for
[Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) and
follows the model support Forge Neo provides. If Forge Neo cannot load a file,
Merge Studio cannot process it either — that is a deliberate limit, not a gap.

---

<div align="center">

Made with ❤️ for the Stable Diffusion community

**[Repository](https://github.com/eduardoabreu81/sd-webui-merge-studio)** • **[Report Bug](https://github.com/eduardoabreu81/sd-webui-merge-studio/issues)** • **[☕ Ko-fi](https://ko-fi.com/eduardoabreu81)**

</div>
