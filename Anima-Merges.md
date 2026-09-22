# Anima Merges

Anima is the one family with rules of its own, for two reasons: its generations
have different block counts, and it is the family where weighting individual
layers is supported.

---

## Why cross-generation needs a remap

Each Anima generation was produced by **inserting** new transformer blocks in
between the previous generation's blocks — 28 → 40 → 52 — rather than by
appending them at the end.

So a name-for-name merge lines up `blocks.5` of a 28-block model with `blocks.5`
of a 40-block model. Those are different layers at different depths, and the
result is noise.

Merge Studio bridges the generations using **Forge Neo's own mapping tables**,
the same ones Forge applies to LoRAs in `process_anima`. Rather than copying
them — they are locals inside a function, and would drift when a new generation
lands — the tables are read back out of Forge at runtime by running its mapper
over a synthetic adapter whose tensors carry their own block index. Vendored
copies exist only as a fallback for when that probe fails.

The mapping terminology matches the manifests published by
[ComfyUI-Anima-Remap](https://github.com/shin131002/ComfyUI-Anima-Remap), whose
28/40, 40/52 and 28/52 tables were verified to agree with Forge's exactly:

| Term | Meaning |
| :--- | :--- |
| **target** | An index in the larger, newer model — the merge output's base. |
| **source** | An index in the smaller, older model. |
| **frozen** | A target block carried over from the older generation. It has a real counterpart, so it can be merged normally. |
| **inserted** | A target block created by the expansion. It has no counterpart in the older model. |

> **Put the newer model with more blocks in Model A.** The remap maps the
> smaller model onto the larger one, so the larger has to be the output's base.

---

## Inserted blocks: Blend or Delta

The frozen blocks merge like any other pair. The inserted blocks are the
problem: there is nothing in the older model at that depth, so you have to say
what to write there.

Two rules, and you pick one. The controls — the **inserted-block blend** slider
and the **write rule** beside it — appear only when Model A and Model B are
Anima checkpoints of two different generations, because that is the only case
where inserted blocks exist.

### Blend

Mixes each inserted block with the older block it grew out of. Simple, but the
two sit at different depths, so what you get is an average of two models inside
one block.

This is the original behaviour and remains the default.

### Delta

Adds only the distance Model B travelled away from its own neighbour, and never
Model B's raw weights.

### The same number means very different things

This is the part that catches people out.

Blend travels all the way to a block from another depth, so it moves a lot.
Delta only adds how far Model B drifted from its own neighbour — and two
finetunes of the same family are close relatives. **At the same setting, Delta
changes the block roughly sixteen times less.**

| | Blend | Delta |
| :--- | :--- | :--- |
| What is written | A mix of two blocks from different depths | Model B's drift from its own neighbour |
| Relative movement | Large | ~16× smaller at the same number |
| Good starting point | the default | **0.35**, with Multiplier at **0.0** |

Setting the Multiplier to 0.0 with Delta keeps the shared blocks exactly as
Model A published them, so the only change in the file is the one you asked for.

At a blend of 0, neither rule runs and the inserted blocks are left exactly as
Model A had them.

> If a Delta merge looks like almost nothing happened, that is the rule's scale,
> not a failure. Raise the number rather than assuming it did not run.

The Delta write rule follows
[Anima Delta Mix](https://github.com/bestluner-create/Anima-Delta-Mix) by
bestluner-create, whose block maps were verified to agree with Forge Neo's.

---

## Weighting some layers differently

A merge normally applies the same multiplier to the whole model. For Anima
checkpoints you can override that for a range of layers — which is how you keep
one model's composition while taking another's style.

Write one rule per line, naming the layers, the parts of them it applies to, and
the weight:

```text
L05-L09:self_attn.q_proj self_attn.k_proj:0.08
L15-L27:mlp.layer1:0.50
```

The syntax is `L<start>-L<end>:<module> <module>:<weight>`, and the ranges are
inclusive at both ends.

- Anything no rule names merges at the **Multiplier**.
- Where two rules overlap, **the later one wins**.
- The editor shows which layers each rule ends up touching, so you can check it
  before merging.
- Rules can be **imported from a checkpoint** that already carries them.

Ten rules in one merge is ordinary, several of them overlapping, which is why a
recipe written this way is unreadable as text and gets resolved and drawn
instead. The strip under the editor is drawn by the same code that draws a
downloaded checkpoint's recipe — so what you see before merging is what the
finished file will show.

The syntax is not ours: it is what the tools producing these checkpoints already
write. Adopting it is interoperability; a second syntax meaning the same thing
would be a tax on the only person who has to type it.

---

## Anima 3.8B v1.1 is refused

**Use the plain Anima 3.8B instead** — the one that pairs with the native
Qwen3 0.6B text encoder.

Anima 3.8B **v1.1** carries an extra Semantic Connector v2 that Forge Neo has no
support for. Forge drops it when the file is opened, *before any merge begins*,
so the merge would read a model the file does not describe and save a result
missing the part that made it different — silently, with nothing to show what
was lost.

Merge Studio blocks it, in any of the three model slots, with a message naming
what it found and how many tensors it accounts for.

### How it is detected

By structure, not by file name. The two files side by side:

| | Tensors |
| :--- | ---: |
| `Anima-3.8B.safetensors` | 1168 |
| `Anima-3.8B-v1.1.safetensors` | 1358 |

The 1358 are a strict superset — there is no key the plain model has that v1.1
lacks — and all 190 extra ones sit under a single segment, `anima_v2_connector`.
That segment is the signal, matched wherever it appears in a key, so a
republished finetune that carries the sub-module under `model.diffusion_model.`
instead of `net.` is caught the same way, whatever it is called.

## See also

- **[Merge Modes](Merge-Modes)** — the arithmetic the multiplier feeds
- **[Troubleshooting](Troubleshooting)** — refusals and what they mean
