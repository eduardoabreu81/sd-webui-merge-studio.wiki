# Merge Modes

Eleven ways to combine models. The form changes with your choice: each mode asks
only for the models and sliders it actually uses, so a field you can see is a
field that does something.

Throughout this page **α** is the *Multiplier* slider and **β** is the second
slider, whose label changes with the mode.

On this page: [the modes](#the-modes-at-a-glance) ·
[per-block weights](#per-block-weights) · [test merge](#test-merge)

## The modes at a glance

| Mode | Models | Formula | Second slider |
| :--- | :--- | :--- | :--- |
| No Interpolation | A | `A` | — |
| Weighted Sum | A + B | `(1 - α)A + αB` | — |
| Add Difference | A + B + C | `A + α(B - C)` | — |
| Sum Twice | A + B + C | `(1 - β)((1 - α)A + αB) + βC` | how much of Model C |
| Similarity Add Difference | A + B + C | `(1 - s)(A + α(B - C)) + s((1 - α/2)A + (α/2)B)`, `s = β · cos(A, B)` | similarity pull |
| DARE | A + B | `A + α · (mask ⊙ (B - A)) / (1 - β)`, `mask ~ Bernoulli(1 - β)` | drop rate |
| Trim Difference | A + B | `A + α · largest(1 - β)(B - A)` | share left out |
| Low-Rank Difference | A + B, C optional | `A + α · rank_r(B - C)` | rank |
| Cosine Sum (keeps A's structure) | A + B | `(1 - t)A + tB`, `t = α · s` | — |
| Cosine Sum (takes B's structure) | A + B | `(1 - t)A + tB`, `t = 1 - (1 - α) · s` | — |
| Multi Sum | A + B and up to 6 more | `(a·A + b·B + c·M3 + ...) / (a + b + c + ...)` | one share per model |

In the Cosine modes, `s` is how alike A and B are, row by row.

---

## No Interpolation

Passes Model A straight through. Nothing is combined — this is the mode for
converting precision, re-quantizing, rebuilding a single file, or baking LoRAs
and components into a model without changing its weights.

## Weighted Sum

The plain blend. At α = 0 you get A, at α = 1 you get B, and in between you get
a proportion of each.

## Add Difference

Takes what B learned on top of C and adds it to A.

**C has to be the model B was trained from.** That is the whole premise: `B - C`
is meant to isolate B's training. Point C at an unrelated model and you are
adding the difference between two strangers, which is usually noise.

## Sum Twice

Blends A with B, then blends that result with C. Three models in one pass, with
α setting the first blend and β the second.

## Similarity Add Difference

Add Difference that holds back where A and B already agree.

Each tensor is judged on its own. Where the two models point the same way the
merge leans towards a plain average; where they diverge it applies the full
difference. β sets how strong that pull towards agreement is.

Ported from [meh](https://github.com/s1dlx/meh) by s1dlx (MIT).

## DARE

Keeps a random share of the difference and rescales what survives, so the
result keeps the magnitude of the change while carrying fewer of the individual
edits.

β is the **drop rate**: at 0.9, nine tenths of the difference is thrown away and
the rest is multiplied by ten.

### DARE and its seed

DARE is the one mode whose result depends on a random draw, which would make its
own recipe a lie if the draw were not pinned down. So:

- One generator per merge, seeded once and advanced tensor by tensor in a
  deterministic order.
- The seed is **saved in the merge recipe** and shown again when the finished
  checkpoint is inspected.
- The same seed, models and ratios reproduce the same file, byte for byte.

A DARE merge made by another tool that records no seed cannot be reproduced
exactly. The inspector says so rather than implying otherwise.

Written from *[Language Models are Super Mario](https://arxiv.org/abs/2311.03099)*
(Yu et al., arXiv:2311.03099).

## Trim Difference

Adds only the biggest changes between B and A and leaves the small ones out. β
is the share left out of each layer: at 0.9 only the largest tenth arrives, and
at 0 it is a Weighted Sum.

It does what DARE is often used for, without the randomness: the same settings
always give the same file.

## Low-Rank Difference

Add Difference reduced to the strongest directions of each layer. The main moves
of the finetune arrive, and small scattered changes stay out. **Rank** sets how
many directions are kept; lower keeps less.

**Model C is optional here.** Leave it empty and B is measured from A itself. Use
**Clear Model C** to empty it.

This is the slowest mode. When the whole model does not fit on your graphics
card, it stays in RAM and each layer visits the card on its own, which is still
several times faster than using only the processor.

## Cosine Sum

A Weighted Sum that looks at how alike the two models are, row by row in each
layer, before deciding how much of B to let in.

- **Keeps A's structure**: where the models are most alike, B enters with the
  full α. Where they differ most, A stays as it is.
- **Takes B's structure**: where they differ most, B replaces A completely. Where
  they are most alike, the plain α applies. Even at α = 0 the rows that differ
  most come from B.

## Multi Sum

Averages up to eight models in one merge. Each model has its own **share**, and
only the proportions count: shares of 1, 1 and 2 are the same as 25%, 25% and
50%. The page shows the percentage each model will have in the finished file.

- Pick Model A and Model B as usual. Each slot you fill opens the next one.
- A share of 0 leaves that model out.
- The result takes its architecture from Model A.
- Every model is checked before the first one is loaded, so an incompatible one
  costs you nothing.
- Anima generations can be mixed, with the largest as Model A. A block that a
  smaller model does not have is averaged without it.

Equal shares weigh every model the same. A chain of 50% merges does not: the
last model merged ends up with half of the file.

Only two models are in memory at a time. If Model A is quantized, it is rounded
again after each one, so with many models an FP16 or BF16 Model A is the better
choice.

---

## Per-block weights

Take more of Model B in some parts of the model and less in others. The section
appears for **Anima**, **Krea 2**, **SDXL** (Pony and Illustrious included) and
**SD 1.5**, in every mode that uses the Multiplier.

Write one rule per line: the blocks, the names inside them, and how much of Model
B to take.

```text
L10-L19:attn:0.2
L25:1
```

The first line changes only the attention of blocks 10 to 19. The second has no
name, so it covers the whole of block 25.

| Model | Blocks | Names worth knowing |
| :--- | :--- | :--- |
| Anima | `L00` to `L27`, `L39` or `L51` | `self_attn`, `cross_attn`, `mlp` |
| Krea 2 | `L00` to `L27`, and `TXT` for the text fusion stage | `attn`, `mlp`, or one layer such as `attn.wq` |
| SDXL | `IN00` to `IN08`, `M00`, `OUT00` to `OUT08` | `attn1` (self-attention), `attn2` (reads the prompt), `ff` (the MLP) |
| SD 1.5 | `IN00` to `IN11`, `M00`, `OUT00` to `OUT11` | the same as SDXL |

- Whatever no rule names merges at the **Multiplier**, and so do the text encoder
  and the VAE.
- Where two rules overlap, **the later one wins**.
- The strip under the rules shows what each block will receive.
- A rule for blocks or names the model does not have is refused, with the names
  that work. An SD 1.5 preset is not adapted to SDXL, because its blocks sit at
  other depths.
- **Import rules** copies them from a checkpoint that was merged with some.

Multi Sum has no per-block weights, because each model already has its own share.

---

## Test merge

Not sure about a mix? Tick **Test merge** before merging.

1. The file is saved with `-TEST` in its name.
2. Refresh Forge's checkpoint list and generate with it.
3. Come back and press **Keep** to give it the final name, or **Discard** to
   delete it.

The decision waits for you, even after a restart. Discard only ever deletes files
that a test merge wrote.

---

## Where the formulas come from

Weighted Sum, Add Difference and Sum Twice are written from the equations
[SuperMerger](https://github.com/hako-mikan/sd-webui-supermerger) publishes in
its README. A published equation is not code and carries no licence; no code was
taken from it.

Trim Difference, Low-Rank Difference, the two Cosine Sums and Multi Sum were
proposed by [Omega-prixel](https://github.com/Omega-prixel) (MIT) and rewritten
here. The cosine pair was inspired by SuperMerger's modes of that name.

The same table drives all three consumers — the merge loop (which models does
this need), the interface (which fields to show) and the inspector (what to call
this). They used to answer separately and drifted, which is how a Sum Twice
merge once displayed as the name of the tool that wrote it.

## See also

- **[Anima Merges](Anima-Merges)** — cross-generation rules
- **[Recipes and Inspector](Recipes-and-Inspector)** — what gets recorded about a merge
