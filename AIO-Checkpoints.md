# AIO Checkpoints

Modern models keep their text encoder and VAE in separate files. An **AIO** is a
checkpoint that carries its own, so it loads without anything configured in
Forge's Additional Modules.

## Building one

Pick a model, choose **AIO** as the save mode, and a row appears for each
component that model needs:

```text
Text Encoder   ( ) Keep what is in the file
               (•) [ qwen_3_06b_base.safetensors  ▾ ]
VAE            (•) [ qwen_image_vae.safetensors   ▾ ]
```

**How many rows** comes from the model. Anima needs one encoder and a VAE;
Flux 1 needs two encoders and a VAE; SDXL needs only a VAE, because its encoders
are always inside the checkpoint.

**Keep what is in the file** appears only when the checkpoint already carries
that component *and* Forge can actually read it.

**Nothing is filled in for you.** The Additional Modules configured in Forge are
never used here — what goes into the file is what you picked.

**The same files open every model in the merge.** If you keep Model A's own
component and another model has none of its own, the merge stops before loading
anything and says which one. Pick a file for that row instead.

**Each row has its own precision.** A row left at *Same as component source*
follows the text encoder and VAE formats of the tab.

**Every row has to be filled.** Leave one empty and the merge is blocked with a
message naming it. If you did not want a self-contained file, use **UNet Only**.

Component files are read from `models/text_encoder/` and `models/VAE/`, the same
places Forge loads them from.

---

## What each architecture needs

The rule is **one text encoder and one VAE**. Flux 1 is the only exception.

| Architecture | Text encoder(s) | VAE |
| :--- | :--- | :--- |
| **Flux 1** (Dev / Schnell / Kontext) | **2** — CLIP-L + T5XXL | ae |
| SDXL / Pony / Illustrious / NoobAI | built in, not selectable | sdxl-vae |
| SD 1.5 | built in, not selectable | vae-ft-mse |
| Anima (all generations) | Qwen3 0.6B | Qwen-Image VAE |
| Krea2 | Qwen3-VL 4B | Qwen-Image VAE |
| Qwen-Image / Edit | Qwen2.5-VL 7B | Qwen-Image VAE |
| Z-Image / Turbo | Qwen3 4B | ae |
| Flux.2-Klein 4B | Qwen3 4B | flux2-vae |
| Flux.2-Klein 9B | Qwen3 8B | flux2-vae |
| Wan 2.x | UMT5XXL | wan vae |
| Lumina Image 2 | Gemma2 2B | ae |
| Chroma | T5XXL | ae |
| Ernie-Image | Ministral3 3B | flux2-vae |

> Despite the shared name, **Flux 2 Klein takes one encoder, not two.**

## Which component files can be embedded

Only `.safetensors` components can go into a checkpoint.

| Format | Embeddable | Note |
| :--- | :--- | :--- |
| FP16 / BF16 safetensors | Yes | Converted freely |
| `fp8_scaled`, `fp8mixed` | Yes | Copied exactly as they are |
| GGUF | No | — |
| Nunchaku / SVDQ | No | — |
| NF4 | No | — |

An `fp8_scaled` or `fp8mixed` encoder cannot be converted to another precision,
because that would mean unpacking the quantization. It is embedded unchanged.

**Same as component source** reads the precision from the component file you
picked, not from the model you are merging.

---

## Verified, or clearly not

After saving, Merge Studio reopens the file **with no external modules at all**.
Only then is it reported as an AIO.

This matters more than it sounds. A checkpoint can contain a perfectly good
encoder stored under a namespace its own architecture never reads — Forge
ignores it and quietly falls back to whatever is configured, so the file *looks*
self-contained and is not. Reopening is the only way to tell the two apart.

> AIO merges with chosen components only work from **v0.9.0** on. Earlier versions
> stopped with *"Components were selected but no component plan was built for
> them."*

If the file does not reopen on its own it is **kept**, marked **Not validated**,
and the reasons are listed. It is still a usable checkpoint; it just needs its
external modules, like before.

The [Model Recipe & Inspector](Recipes-and-Inspector) reports the same thing for
any checkpoint: which components are inside, which namespace they use, and
whether this architecture will read them.

## See also

- **[Quantization and Formats](Quantization-and-Formats)** — output precisions per component
- **[Recipes and Inspector](Recipes-and-Inspector)** — recording an AIO's composition
