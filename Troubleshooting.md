# Troubleshooting

## The merge is blocked

**"Models are not compatible"** — the architectures or tensor shapes do not line
up. Merge Studio blocks the mismatches it knows about, but it cannot safely
guess every new or uncommon architecture. When in doubt, inspect both models
first and compare what the Inspector reports.

**"Component row is empty"** — an AIO needs every row filled. If you did not
want a self-contained file, use **UNet Only** instead of AIO. See
[AIO Checkpoints](AIO-Checkpoints).

**"carries a component Forge Neo cannot load"** — the checkpoint in that slot
bundles a sub-module Forge drops on load, so the merge could not preserve it.
Today that means Anima 3.8B v1.1's Semantic Connector v2; see
[Anima 3.8B v1.1](#anima-38b-v11) below.

**A LoRA was refused by name** — LoHa, LoKr, OFT, GLoRA and DoRA cannot be
stacked, and LoRAs from different Anima generations do not share block indices.
See [LoRA Tools](LoRA-Tools).

---

## The result is not what I expected

**A Delta merge looks like nothing happened.** That is the rule's scale, not a
failure. Delta moves roughly sixteen times less than Blend at the same number.
Raise it — 0.35 is a reasonable starting point. See
[Anima Merges](Anima-Merges).

**A cross-generation Anima merge came out as noise.** Model A has to be the
newer model with more blocks. The remap maps the smaller model onto the larger
one, so the larger has to be the output's base.

**Add Difference made things worse.** Model C has to be the model B was trained
from. `B - C` is meant to isolate B's training; with an unrelated C you are
adding the difference between two strangers.

**A DARE merge cannot be reproduced.** Only if it was made elsewhere by a tool
that records no seed — the Inspector says so. Merge Studio's own DARE merges
save their seed in the recipe.

**A LoRA seems to have done nothing.** Check the Forge console. If Forge
reported a mismatch, the checkpoint still saved, but that LoRA may have been
skipped.

**A W4A8 or W6A8 build is bigger than expected.** Layers whose input width is
not divisible by 64 stay at full precision in these formats; the console says
how many. See [Quantization and Formats](Quantization-and-Formats#which-layers-are-quantized).

**I started the wrong job.** **Cancel**, next to the button, stops a merge, bake
or conversion and saves nothing. It takes effect at the next step, so a model
that is still loading finishes loading first; once the file is being written it
can no longer be cancelled.

---

## The saved checkpoint does not load on its own

**It was marked "Not validated".** The file was kept and is perfectly usable —
it just still needs its external modules, as before. The listed reasons say what
stopped it from reopening standalone.

**It contains an encoder but Forge ignores it.** A component stored under a
namespace the architecture never reads is invisible to Forge, which quietly
falls back to whatever is configured in Additional Modules. The file *looks*
self-contained and is not. The Inspector reports exactly this case.

**Some models keep the text encoder and VAE separately.** Make sure the required
files are selected under Forge Neo's **Additional Modules**, even when saving
only the diffusion model.

---

## Known traps

### Anima 3.8B v1.1

**The merge is refused,** and the message names the Semantic Connector v2 and
its 190 tensors. Forge Neo has no support for it and drops it when the file is
opened, before any merge begins, so the saved result would be missing it.

Use the plain **Anima 3.8B** — the one that pairs with the native Qwen3 0.6B
text encoder.

The refusal is triggered by the sub-module itself, not the file name, so a
model republished from v1.1 under another name is refused too. See
[Anima Merges](Anima-Merges).

### Quantized VAEs

Quantizing a VAE affects image quality more noticeably than quantizing the
diffusion model. FP16 or BF16 is the safest choice.

### Keep the originals

Always keep the source models until you have actually generated with the result.
A merge that loads is not the same as a merge that works.

---

## Filing a bug

Useful things to include:

1. What the Inspector reports for each input model.
2. The merge mode, multiplier, and second slider value.
3. The Forge Neo console output around the failure.
4. Whether the output was marked validated or not.

[Open an issue](https://github.com/eduardoabreu81/sd-webui-merge-studio/issues)
