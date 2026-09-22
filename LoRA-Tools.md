# LoRA Tools

Two separate things: baking LoRAs **into a checkpoint**, and merging several
LoRAs **into one LoRA**. They live on different tabs because they produce
different kinds of file.

---

## Baking LoRAs into a checkpoint

On the Checkpoint Merge tab, under **Bake LoRA(s) into Checkpoint**.

- Bake up to **10 LoRAs** into one checkpoint.
- Set an individual strength for each one.
- Keep the original VAE, remove it, or bake a custom VAE.
- Available LoRA trigger declarations are preserved in the saved model recipe.

Baking uses Forge Neo's own LoRA loading path, so whatever Forge can apply at
generation time is what gets baked.

> If Forge reports a LoRA mismatch in the console, the checkpoint can still be
> saved — but that LoRA may have been skipped. Check the console before
> assuming it went in.

---

## Merging LoRAs into one LoRA

On its own tab. Combine up to six LoRAs into a single adapter.

Give each LoRA its own weight; a **negative weight subtracts** it.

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

## See also

- **[Recipes and Inspector](Recipes-and-Inspector)** — reading a LoRA's format and metadata
