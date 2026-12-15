# Recipes and Inspector

## Save & Load Recipes

A recipe is the complete merge setup, saved as JSON.

- Restores models, merge settings, precision choices, VAE options, and LoRA
  selections.
- Kept inside the extension, in its own `recipes/` folder.
- Records the **components of an AIO**, so the same composition can be rebuilt.
- Records the **DARE seed**, so a random merge stays reproducible.
- Records every model of a **Multi Sum** and its share.

### Portable recipes

A recipe can be loaded even when some of the files it names are not installed
locally. What is missing is **reported and left empty** — never swapped for
something with a similar name. Filling it in is your call, not a guess the tool
makes on your behalf.

---

## Model Recipe & Inspector

Inspects checkpoints, LoRAs, text encoders and VAEs, reading only what it needs
from the safetensors header. A 6 GB checkpoint costs a few kilobytes of reading;
no tensors are decoded and no model is loaded.

What it reports:

- **Architecture and embedded components** — what is inside, under which
  namespace, and whether this architecture will actually read it.
- **Merge lineage** — the method, parent hashes, and proportions, including every
  model of a Multi Sum.
- **Baked LoRAs** and available trigger declarations.
- **LoRA and LyCORIS formats**, recognized by structure rather than filename.
- **Raw safetensors metadata**, when you need more detail than the summary.

### Architecture in every saved file

Every file Merge Studio writes — merges, bakes, conversions, merged and
extracted LoRAs — records its architecture in its metadata, by the same name
Forge's detector gives it (MOSS-Image, Krea 2, Qwen-Image 2.1, Anima and the
rest). Two fields are written: `architecture`, the readable name, and
`modelspec.architecture`, a standard id other tools read. A merged LoRA records
it when every LoRA that went in agrees on one family.

An **extracted LoRA** also records which two checkpoints it is the difference
of, and the Inspector shows them on its card.

### Reading merges made elsewhere

A checkpoint merged in another tool — or built in ComfyUI — records its own
method, proportions and per-layer rules, in its own vocabulary.

Merge Studio reads those back, explains the method in the same terms it uses for
its own merges, and **names the tool that wrote them**, instead of showing an
empty recipe next to a file that plainly has a history.

Per-layer rules from a foreign checkpoint are resolved and drawn by the same
code that draws Merge Studio's own, and can be imported directly into the
elemental weight editor. See [Anima Merges](Anima-Merges).

### The Turbo badge

The Turbo badge is a claim about **evidence**, not a guess from the file name,
and the callout under it always names which evidence it found — a baked LoRA and
its strength, a merge parent, or a reference in the workflow.

What it deliberately does *not* count:

- A LoRA recorded at **strength 0**. The name is in the recipe; the weights
  never moved.
- A node the author **bypassed or muted** before saving. A ComfyUI checkpoint
  carries two graphs: `workflow`, the one that was drawn, and `prompt`, the one
  that actually ran. Merge Studio reads `prompt`, so a Turbo LoRA switched off
  before the save is not reported as baked in.

If a model is badged Turbo and its description says nothing about it, read the
callout: the evidence is usually real and simply undocumented.

## See also

- **[AIO Checkpoints](AIO-Checkpoints)** — what validation adds to the report
- **[Merge Modes](Merge-Modes)** — the methods the inspector names
- **[HTTP API](HTTP-API)** — running a saved recipe from a script
