# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-merge-studio/releases).

## v0.10.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6): merging, converting, LoRA baking, LoRA tools, the Inspector and the Doctor. It writes the diffusion model only; AIO files still need Forge Neo. No reForge file is changed
- **Conversions run on the GPU** - each layer is quantized on the graphics card, one at a time, so the model itself does not have to fit. On our test card (A40), converting Anima to W4A8 went from 206 to 20 seconds. A layer that does not fit is done on the CPU, and **Device → CPU** keeps everything there. The file can differ slightly from one made on the CPU, with the same precision
- **Extracted LoRAs are closer to the finetune** - extraction used to trim the strongest 1% of each layer, which is what the finetune changed most. It no longer does, unless you tick **Limit the strongest values (0.99)**. LoRAs you already extracted do not change
- **SDXL converts to INT8 ConvRot** - it always stopped with `Regular Hadamard size must be a power of 4, got 128`. Other models with layers of that width are fixed too, also for W4A8 and W6A8
- **Krea 2 models at different scales merge evenly** - a file that came out of a long chain of merges can store part of its attention tens of times larger, and it took over the merge without a word. Those parts are now brought to Model A's scale first. Ordinary files are not touched. Found by [@Omega-prixel](https://github.com/Omega-prixel) ([#1](https://github.com/eduardoabreu81/sd-webui-merge-studio/issues/1)), thank you!

## v0.9.0 - Working AIO, Multi Sum and New Merge Modes

- **AIO checkpoints work** - saving a merge as AIO with a chosen text encoder or VAE always stopped with an error. Merge Studio now builds the file and confirms that it opens on its own. An Anima checkpoint saved with its text encoder, by a merge, a LoRA bake or a conversion, also keeps it where Forge reads it
- **Multi Sum** - average up to eight models in one merge, each with its own share. The page shows the percentage each one will have in the finished file, and recipes save all of them
- **Four new merge modes** - **Trim Difference** adds only the biggest changes, **Low-Rank Difference** only the main ones, and the two **Cosine Sum** modes blend by how alike the models are, protecting Model A or favoring Model B
- **Test merge** - try a mix before you keep it. It is saved with `-TEST` in its name, and after generating with it you press **Keep** or **Discard**
- **Per-block weights for more models** - now for Krea 2 (including its text fusion stage), SDXL and SD 1.5, not only Anima. A rule that would do nothing on the chosen model is refused with the names that work
- **Extract a LoRA from FP8 and INT8 files** - turn on **Allow FP8 and INT8 checkpoints**. INT8 comes close to full precision, while FP8 can lose a subtle finetune
- **Anima merges include the LLM adapter** - the part that prepares the prompt for the image model was always copied from Model A in UNet Only files. Repeating an older Anima recipe can therefore give a slightly different file
- **Nothing is overwritten by accident** - merging, baking, converting or repairing into a name that already exists is refused instead of replacing the file

The new merge modes, Multi Sum, the test merge, per-block weights for more models and LoRA extraction from quantized files were proposed by [@Omega-prixel](https://github.com/Omega-prixel) ([#1](https://github.com/eduardoabreu81/sd-webui-merge-studio/issues/1)). Thank you!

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
