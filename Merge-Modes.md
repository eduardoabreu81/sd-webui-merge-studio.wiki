# Merge Modes

Six ways to combine models. The form changes with your choice: each mode asks
only for the models and sliders it actually uses, so a field you can see is a
field that does something.

Throughout this page **α** is the *Multiplier* slider and **β** is the second
slider, whose label changes with the mode.

## The modes at a glance

| Mode | Models | Formula | Second slider |
| :--- | :--- | :--- | :--- |
| No Interpolation | A | `A` | — |
| Weighted Sum | A + B | `(1 - α)A + αB` | — |
| Add Difference | A + B + C | `A + α(B - C)` | — |
| Sum Twice | A + B + C | `(1 - β)((1 - α)A + αB) + βC` | how much of Model C |
| Similarity Add Difference | A + B + C | `(1 - s)(A + α(B - C)) + s((1 - α/2)A + (α/2)B)`, `s = β · cos(A, B)` | similarity pull |
| DARE | A + B | `A + α · (mask ⊙ (B - A)) / (1 - β)`, `mask ~ Bernoulli(1 - β)` | drop rate |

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

---

## Where the formulas come from

Weighted Sum, Add Difference and Sum Twice are written from the equations
[SuperMerger](https://github.com/hako-mikan/sd-webui-supermerger) publishes in
its README. A published equation is not code and carries no licence; no code was
taken from it.

The same table drives all three consumers — the merge loop (which models does
this need), the interface (which fields to show) and the inspector (what to call
this). They used to answer separately and drifted, which is how a Sum Twice
merge once displayed as the name of the tool that wrote it.

## See also

- **[Anima Merges](Anima-Merges)** — per-layer weights and cross-generation rules
- **[Recipes and Inspector](Recipes-and-Inspector)** — what gets recorded about a merge
