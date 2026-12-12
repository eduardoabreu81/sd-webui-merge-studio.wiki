# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-merge-studio/releases).

## v0.8.0 - HTTP API and Named Outputs

- **Control Merge Studio over HTTP** - with Forge started with `--api`, merges, bakes, conversions, LoRA extraction, LoRA merges and repairs can be started from a script or an AI assistant. Each one runs as a background job you can follow and stop, one at a time and never during an image generation. Saved recipes can be run as they are. See the [HTTP API](HTTP-API) wiki page
- **Every saved file names its architecture** - merges, bakes, conversions, merged and extracted LoRAs record MOSS-Image, Krea 2, Qwen-Image 2.1, Anima and the rest in their metadata, in a form other tools read too
- **Extract LoRA is back** - turn what a finetune changed into a LoRA. The preview names both models' architecture and refuses two different ones, and the Inspector shows which two checkpoints an extracted LoRA came from
- **Progress for every long action** - Extract LoRA and LoRA Merge now show a progress bar on the page, and the console shows one progress line that redraws in place instead of a line per layer
- **Extract LoRA and LoRA Merge show their result properly** - it appeared as raw HTML split into single characters

## v0.7.0 - Recipes Checked by Hash

- **Recipes remember each file by its hash** - the SHA-256 and size of every model, LoRA and Bake VAE are saved, so a file you moved or renamed is found and selected when the recipe loads
- **Changed or missing files stay on screen** - they are listed in a review table, and Merge waits until you tick **Merge anyway**. Older recipes still load by name
- **Baked LoRAs record their SHA-256** in the checkpoint's `baked_loras` metadata
- **Cancel shows only while a merge is running**, instead of staying on screen after every merge

## v0.6.0 - FLUX.2 [klein] and Iris-Z Quantization

- **FLUX.2 quantization profile** - INT8 ConvRot and W4A8 builds of FLUX.2 [klein] 9B and Iris-Z, quantizing the same layers as the published official builds
- **Iris-Z recognised** - named in the inspectors, and FLUX.2 [klein] and Iris-Z listed among the newer models

## v0.5.0 - LoRA Workflow and Reliability

- **LoRAs merged and baked in float32**, so small deltas survive
- **Real LoRA names and architectures** in the dropdowns, and **LoRA rows filled from a pasted prompt**
- **Cancel** a running merge, bake or conversion, and a **Clear All** button on the merge tab
- **Krea 2 builds can quantize their text stage** too
- **Less memory**: every parameter merged, unused models skipped, a bake's peak RAM halved, memory freed before and during a merge
- **FP32 sources keep their precision** when quantizing, and LoRA files are read directly now that Forge Neo dropped `load_lora_state_dict`

## v0.4.0 - The Newer Architectures

- **Recognises FLUX 3, MOSS-Image, Iris 3B, Qwen-Image 2.1 and FIBO 2**, with their text encoders and VAEs
- **Quantizes them the way their official builds do**, keeping the precision of the layers a quantized output leaves alone
- **Reads the quantization a checkpoint declares** in its metadata

## v0.3.0 - Merge Modes, LoRA Merge and History

- **Merge modes in one table, with three new ones**, and **per-block weights** where they can act
- **DARE merges are repeatable**: the seed is shown and saved
- **LoRA merge**: several LoRAs into one, on a tab of its own
- **Reads the recipes other tools write**, including ComfyUI's ModelMergeSimple, and **draws the merge history** a checkpoint records
- **Architectures named by Forge's own detector**, and a checkpoint Forge cannot fully load is refused before merging

## v0.2.0 - AIO Checkpoints

- **Self-contained checkpoints** that load with no Additional Modules, built from components Forge preflights
- **Component precision and provenance preserved**, and every AIO **validated by reopening it**
- **Recipe v2** records AIO compositions

## v0.1.0 - First Release

- **Checkpoint merge, precision conversion, LoRA and VAE baking** in one Forge Neo tab
- **Cross-generation Anima merges** with block remapping
- **Recipes** saved and loaded as JSON
- **Inspector** for checkpoints, LoRAs, text encoders and VAEs, telling ConvRot INT8 apart from plain INT8
