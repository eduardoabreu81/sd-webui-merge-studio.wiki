# Merge Studio on reForge

Merge Studio runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) with the same install as on Forge Neo, in its own **Merge Studio** tab. It changes no reForge file.

## What works

| Feature | reForge |
| :--- | :--- |
| Merge, every mode, with per-block weights, Multi Sum and Test merge | Yes |
| Convert and quantize | Yes |
| Bake LoRAs, and a VAE of your choice | Yes |
| Extract LoRA and LoRA Merge | Yes |
| Inspector, Recipes and Quant Format Doctor | Yes |
| HTTP API | Yes |
| AIO checkpoints, with the text encoder and VAE inside | Forge Neo only |

On reForge the only **Save mode** is **UNet Only**: the file holds the diffusion model, and reForge loads the text encoder and VAE beside it, as it does for any model of that kind.

The result is the same file. We ran 23 jobs on both - merges, conversions, LoRA bakes and extractions with Anima, SDXL, Krea 2 and Iris 3B - and every tensor was identical.

## Differences

- A model has to be one that reForge itself can load. Models that an extension adds to reForge, such as Iris 3B, work while that extension is installed
- A VAE baked into an **Anima** file is stored under the name each WebUI gives it, and the other one does not look there. Moving the file to the other WebUI works, but pick the VAE there yourself
- A LoRA that changes Anima's LLM adapter is refused: it can be baked on Forge Neo only
- A recipe saved for an AIO on Forge Neo stops with a message instead of saving an incomplete file
