# HTTP API

Everything Merge Studio does on its tabs can also be started over HTTP, so a
script, a scheduler or an AI assistant can run merges for you. The routes live
on Forge Neo's own server, next to `/sdapi`.

---

## Turning it on

Start Forge Neo with `--api`. Without it the routes do not exist: they write
files into your model folders, which is not something to offer on a server that
did not ask for an API.

If you also use `--api-auth user:password`, the same login protects these
routes.

Every route starts with `/merge-studio/v1`. The interactive list of routes is at
`http://127.0.0.1:7860/docs` while Forge is running.

---

## How a job works

The actions that write a file return at once with a job, and the work runs in
the background:

```json
{"job": {"id": "ms-1", "kind": "merge", "status": "queued", ...}}
```

| Route | What it does |
| :--- | :--- |
| `GET /jobs/{id}` | Status, progress (0 to 1), the current step, and at the end the result or the error. |
| `GET /jobs` | Every job since Forge started, newest first. The last 50 finished ones are kept. |
| `POST /jobs/{id}/cancel` | Stops a job. |

A job's `status` is `queued`, `running`, `done`, `failed` or `cancelled`.

- **One at a time.** Jobs run in the order they were sent, and never at the
  same time as an image generation: each one waits for Forge's GPU queue, like
  a generation does.
- **Cancelling** a queued job removes it. A running merge, bake, conversion,
  extraction or LoRA merge stops at the next layer, and nothing is saved. Once a
  merge starts writing its file, it finishes. A repair cannot be stopped.
- **Forge's own progress** (`/sdapi/v1/progress`) also shows a running job.
- `warnings` on a job lists anything worth knowing before you use the result,
  such as a LoRA made for another architecture than the checkpoint.

The result of a finished job says where the file was saved and how big it is,
plus what the page would have shown: merged layers, baked LoRAs, whether an AIO
was validated, and so on.

---

## Rules every action follows

- **Names are the ones Forge shows.** Checkpoints as in `GET /models`
  (`Anima\\anima-2b.safetensors`), LoRAs by their Forge name or alias, text
  encoders and VAEs by file name.
- **Options take a key or a label.** `"format": "bf16"` and
  `"format": "BF16 (no quantization)"` are the same. `GET /info` lists every
  key with its label. This is also why a saved recipe, which records labels,
  can be sent as it is.
- **Unknown fields are refused**, with the list of the allowed ones, so a
  misspelt field never falls back to a default without you noticing.
- **Nothing is overwritten** unless you send `"overwrite": true`.
- **`output_name` is a file name**, not a path. `.safetensors` is added when
  missing. Checkpoints are saved in the checkpoint folder, LoRAs in the LoRA
  folder.
- Errors come back as `{"detail": "..."}` with status 400 (bad request), 404
  (a model that does not exist) or 409 (a file that already exists, or a job
  that cannot be stopped).

---

## Reading

| Route | Returns |
| :--- | :--- |
| `GET /info` | Version, the merge modes with what each needs, every option with key and label, and the fields each action accepts. |
| `GET /models` | Checkpoints, LoRAs, VAEs and modules. Add `?refresh=true` to rescan the folders first. |
| `GET /inspect?name=...` | What the Inspector shows for a checkpoint, LoRA, text encoder or VAE, as JSON. `&kind=checkpoint`, `lora` or `module` narrows the search. |
| `GET /components?primary=...` | For an AIO: the text encoders and VAE this checkpoint needs, and which installed files fit each slot. |
| `GET /recipes` | Saved recipe names. |
| `GET /recipes/{name}` | One recipe, as saved. |
| `GET /diagnose?name=...` | The Quant Format Doctor's diagnosis of a checkpoint. |
| `GET /test-merges` | Test merges waiting for a decision. |

---

## POST /merge

```json
{
  "primary": "modelA.safetensors",
  "secondary": "modelB.safetensors",
  "mode": "weighted_sum",
  "multiplier": 0.3,
  "output_name": "my-mix",
  "format": "bf16"
}
```

| Field | Default | Notes |
| :--- | :--- | :--- |
| `primary` | required | Model A. |
| `secondary` | | Model B, for every mode except `no_interpolation`. |
| `tertiary` | | Model C, for the modes that use it (see `GET /info`). |
| `mode` | `weighted_sum` | `no_interpolation`, `weighted_sum`, `add_difference`, `sum_twice`, `similarity_add_difference`, `dare`, `trim_difference`, `low_rank_difference`, `cosine_a`, `cosine_b`, `multi_sum`. See [Merge Modes](Merge-Modes). |
| `multiplier` | `0.5` | |
| `beta` | `0.5` | The second slider, for the modes that have one. |
| `seed` | `0` | DARE only. |
| `rank` | `64` | Low-Rank Difference only. |
| `share_a`, `share_b` | `1` | Multi Sum only: the shares of Model A and Model B. |
| `extra_models` | | Multi Sum only: `[{"checkpoint": "...", "share": 1}]`, up to 6. |
| `block_weights` | | Per-block rules, as typed on the page. See [Merge Modes](Merge-Modes#per-block-weights). |
| `anima_extend_ratio` | `0` | Cross-generation Anima merges. |
| `anima_extend_rule` | `blend` | `blend` or `delta`. |
| `save_mode` | `unet_only` | `unet_only` or `full` (AIO). |
| `components` | | For `full`: `[{"slot": "...", "module": "file name or keep", "format": "same"}]`. `GET /components` lists the slots. |
| `format`, `clip_format`, `vae_format` | `same` | Output precision of each part. See [Quantization and Formats](Quantization-and-Formats). |
| `merge_precision` | `native` | `native` or `fp32`. |
| `quantize_text_stage` | `false` | Krea 2 only. |
| `loras` | | LoRAs to bake in: `[{"name": "...", "strength": 0.8}]`, up to 10. |
| `bake_vae` | `original` | `original`, `none` (strip it) or a VAE's file name. |
| `discard` | | Regular expression of keys to leave out. |
| `config_source` | `["A", "B", "C"]` | |
| `save_metadata`, `add_merge_recipe` | `true` | |
| `device` | `auto` | `auto`, `gpu` or `cpu`. |
| `output_name` | required | |
| `test` | `false` | Saves a [test merge](Merge-Modes#test-merge), to be kept or discarded. |
| `overwrite` | `false` | |
| `recipe` | | A saved recipe's name. Its settings are used, and any field you also send replaces the recipe's value. |

A recipe is matched by file names only here. The hash check the page does when
it loads a recipe is not run.

## POST /test-merges/keep and /test-merges/discard

Send `{"name": "my-mix-TEST.safetensors"}`, as listed by `GET /test-merges`.
**Keep** gives the file its final name and **discard** deletes it. Both answer at
once, without a job, and only accept files that a test merge wrote.

## POST /bake

LoRAs into a checkpoint, without merging.

| Field | Default |
| :--- | :--- |
| `checkpoint` | required |
| `loras` | required, `[{"name": "...", "strength": 1.0}]` |
| `output_name` | required |
| `format`, `clip_format`, `vae_format` | `same` |
| `save_mode` | `unet_only` |
| `merge_precision` | `native` |
| `bake_vae` | `original` |
| `device` | `auto` |
| `overwrite` | `false` |

## POST /quantize

| Field | Default |
| :--- | :--- |
| `checkpoint` | required |
| `format` | required, anything but `same` |
| `save_mode` | `unet_only` |
| `device` | `auto`: each layer is quantized on the GPU, one at a time. `cpu` keeps it all on the CPU |
| `output_name` | required |
| `overwrite` | `false` |

## POST /extract-lora

| Field | Default | Notes |
| :--- | :--- | :--- |
| `original` | required | What the tune started from. |
| `tuned` | required | The finished model. |
| `rank` | `64` | |
| `conv_rank` | `16` | SD 1.5 and SDXL only. |
| `dtype` | `BF16` | `BF16`, `F16` or `F32`. |
| `device` | `auto` | `auto`, `gpu` or `cpu`. |
| `allow_quantized` | `false` | Accepts FP8 and INT8 checkpoints. See [LoRA Tools](LoRA-Tools). |
| `limit` | `false` | Trims the strongest 1% of each layer, as up to 0.9.0. See [LoRA Tools](LoRA-Tools). |
| `min_diff` | as on the page | Modules that moved less than this share of their weight are left out. |
| `output_name` | from the two model names | |
| `overwrite` | `false` | |
| `dry_run` | `false` | Returns the plan (what would be extracted, refusals, warnings) and writes nothing. |

## POST /lora-merge

| Field | Default | Notes |
| :--- | :--- | :--- |
| `loras` | required | 2 to 6, `[{"name": "...", "strength": 1.0}]`. A negative strength subtracts. |
| `target_rank` | `0` | `0` keeps it exact. See [LoRA Tools](LoRA-Tools). |
| `dtype` | `BF16` | |
| `device` | `auto` | |
| `output_name` | from the LoRA names | |
| `overwrite` | `false` | |
| `dry_run` | `false` | Returns the plan and writes nothing. |

## POST /repair

| Field | Notes |
| :--- | :--- |
| `checkpoint` | required |
| `output_name` | Saves a repaired copy beside the original. |
| `in_place` | `true` repairs the file itself instead. Send one or the other. |
| `overwrite` | For `output_name`. |

---

## A full run with curl

```bash
# Start it
curl -X POST http://127.0.0.1:7860/merge-studio/v1/merge \
  -H "Content-Type: application/json" \
  -d '{"recipe": "my-recipe", "output_name": "my-mix-v2", "multiplier": 0.35}'

# Follow it
curl http://127.0.0.1:7860/merge-studio/v1/jobs/ms-1

# Stop it
curl -X POST http://127.0.0.1:7860/merge-studio/v1/jobs/ms-1/cancel
```

## See also

- **[Recipes and Inspector](Recipes-and-Inspector)** — what a recipe stores
- **[Troubleshooting](Troubleshooting)** — when a merge fails
