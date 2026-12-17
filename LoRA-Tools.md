# LoRA Tools

Three separate things: baking LoRAs **into a checkpoint**, merging several
LoRAs **into one LoRA**, and **extracting a LoRA** from a finetune. They live on
different tabs because they produce different kinds of file.

---

## Baking LoRAs into a checkpoint

On the Checkpoint Merge tab, under **Bake LoRA(s) into Checkpoint**.

- Bake up to **10 LoRAs** into one checkpoint.
- Set an individual strength for each one.
- **Paste a prompt** with `<lora:name:weight>` tags to fill the rows: each tag
  is matched by name, then by alias, ignoring case, and the ones that match
  nothing are listed.
- Keep the original VAE, remove it, or bake a custom VAE.
- Available LoRA trigger declarations are preserved in the saved model recipe.

The LoRA dropdowns show each LoRA's **real name and architecture** next to its
filename (`Detail Tweaker XL · v2.0 · xl`), taken from the CivitAI sidecar files
next to it or from the name its trainer gave it. Recipes still store the
filename.

LoRAs are baked in **float32**, so small changes are not rounded away on the
way into a BF16 or quantized checkpoint.

Baking uses Forge Neo's own LoRA loading path, so whatever Forge can apply at
generation time is what gets baked.

> If Forge reports a LoRA mismatch in the console, the checkpoint can still be
> saved — but that LoRA may have been skipped. Check the console before
> assuming it went in.

---

## Merging LoRAs into one LoRA

On its own tab. Combine up to six LoRAs into a single adapter.

Give each LoRA its own weight; a **negative weight subtracts** it. The merge
runs in float32, like baking.

### Exact by default

Adding the tensors of two adapters does not add their effects. The product of
two summed factors is not the sum of the two products — the cross terms are
spurious, and the result is an adapter that does something neither input did.

So the factors are **stacked** instead. The result reproduces every input
exactly, at a rank that is the sum of the input ranks.

### Compressing it back down

Stacking means the output carries the combined rank of its inputs. Set a
**target rank** to compress that back down when the file size matters more than
the last decimal.

### What is refused, and why

**Plain LoRA / LoCon only.**

LoHa, LoKr, OFT, GLoRA and DoRA store their change in a form that does not
stack. They are refused **by name, with the reason**, rather than merged into
something that loads and is silently wrong.

LoRAs targeting different Anima generations are also refused: their block
indices do not line up, and the cross-generation remap is a checkpoint feature,
not a LoRA one. See [Anima Merges](Anima-Merges).

---

## Extracting a LoRA from a finetune

On the **Extract LoRA** tab. Pick the model a tune **started from** and the
**tuned** result; what comes out is a LoRA that reproduces the change, at a
fraction of the size.

- **Rank** (64 by default) decides how much of the difference is kept. Higher
  keeps more and takes more disk.
- **Conv rank** (16) is used only by SD 1.5 and SDXL.
- **Difference floor**: a layer that moved less than this share of its own
  weight is left out instead of adding noise.
- **Limit the strongest values (0.99)**, off by default, trims the largest 1% of
  each layer, as kohya's extractor does and Merge Studio did up to 0.9.0. Those
  values are what the finetune changed most: in our tests with two Anima models
  and one SDXL, the LoRA without the limit came closer to the finetune every
  time. If a LoRA comes out too strong, use a lower weight in the prompt first.
- **Compute on** Auto, GPU or CPU. The work is many SVDs: on CPU, expect minutes
  to tens of minutes.

Before anything runs, a panel shows what would be extracted: how many layers the
two models share, which ones differ in shape, and the file name it will use. The
LoRA is saved in your LoRA folder.

### What is refused, and why

- **Quantized checkpoints**, unless you allow them. Use FP32, FP16 or BF16 on
  both sides when you can. For a model that only exists as **FP8 or INT8**, turn
  on **Allow FP8 and INT8 checkpoints**: INT8 comes close to full precision, while
  FP8 can lose a subtle finetune. Layers that changed no more than the rounding
  are left out, and the result says how many. Other quantized formats are always
  refused.
- **Two different architectures**, as named by Forge's own detector.
- **The same file on both sides**: the difference would be empty.

The extracted LoRA records its architecture and which two checkpoints it is the
difference of; the Inspector shows both. See
[Recipes and Inspector](Recipes-and-Inspector).

---

## Progress

Baking, merging and extracting all show a progress bar on the page, and one
progress line in the Forge console that redraws in place, instead of a line per
layer.

## See also

- **[Recipes and Inspector](Recipes-and-Inspector)** — reading a LoRA's format and metadata
- **[HTTP API](HTTP-API)** — running these from a script
