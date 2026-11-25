# Quantization and Formats

Merge Studio processes the quantized checkpoints Forge Neo already knows how to
load, instead of being limited to FP16 and BF16 files. Precision is chosen
separately for the diffusion model, the text encoder and the VAE.

## Output precisions

| Format | Notes |
| :--- | :--- |
| **Same as source** | Each tensor keeps the precision it arrived with. |
| **FP16** | The safe default. |
| **BF16** | Wider range, same size as FP16. |
| **FP32** | No quantization, twice the size of BF16. |
| **FP8 e4m3fn** | The common FP8 choice for diffusion models. |
| **FP8 e5m2** | More exponent, less mantissa. |
| **INT8** | Tensor-wise, one scale for the whole tensor. |
| **INT8 ConvRot** | Per-channel scales with a rotation applied first: the INT8 most community builds use, and the recommended one. Told apart from plain INT8 by its metadata. |
| **NVFP4** | 4-bit, NVIDIA format. |
| **MXFP8** | 8-bit floating point with a shared scale per block of values. |
| **INT4 ConvRot W4A4** | 4-bit weights and activations. |
| **W4A8** | 4-bit weights, 8-bit activations, with ConvRot. About half the size of INT8. |
| **W6A8** | 6-bit weights, 8-bit activations, with ConvRot. Between W4A8 and INT8 in size. |

> Quantizing a **VAE** affects image quality more noticeably than quantizing the
> diffusion model. FP16 or BF16 is the safest choice for the VAE.

## Which layers are quantized

Not every layer of a model is quantized, and which ones stay at full precision
matters as much as the format.

- **From a quantized source**, the output mirrors it layer by layer: whatever
  its builder kept at full precision stays that way.
- **From BF16, FP16 or FP32**, there is nothing to mirror. For these
  architectures Merge Studio quantizes the same layers as the published
  official builds, read from their headers:

  | Architecture | Profile |
  | :--- | :--- |
  | Krea 2 | Keeps `first`, `last`, `tmlp` and `tproj`; the text stage (`txtfusion`) is quantized only when **Also quantize the text stage** is ticked |
  | Qwen-Image 2.1 | Keeps `img_in` and `proj_out` |
  | FLUX 3 | Keeps `txt_in` and `time_in` |
  | MOSS-Image, Iris 3B, FIBO 2 | As their official builds |
  | FLUX.2 [klein] 9B and Iris-Z | As the official INT8 ConvRot and W4A8 builds |

  Where one model's official builds select differently by format (FP8, INT8,
  4-bit), the profile follows the build of that format.
- **Any other architecture** gets the general rule: normalization, embedding
  and modulation layers, and layers narrower than 64 features, stay at full
  precision.
- **W4A8 and W6A8** rotate each row in groups, so a layer whose input width is
  not divisible by 64 stays at full precision. The console says how many.
- Layers left at full precision keep the **source's** precision: an FP32 source
  stays FP32 there, not BF16.

## Not supported

These cannot be read, converted, or embedded:

- **GGUF** models
- **Nunchaku / SVDQuant** models
- **NF4** and legacy bitsandbytes storage
- **SD2 and SD3**, which Forge Neo's current model loader does not support

This tracks Forge Neo. If Forge Neo cannot load a file, Merge Studio cannot
process it.

### Already-quantized components

A text encoder distributed as `fp8_scaled` or `fp8mixed` is embedded **exactly
as it is**. It cannot be converted to another precision, because that would mean
unpacking the quantization. See [AIO Checkpoints](AIO-Checkpoints).

### The LLM adapter

On architectures whose text encoder is a language model, the adapter that
connects it to the diffusion model stays on the **diffusion model's** precision,
not the encoder's. They are different tensors doing different jobs, and pinning
the adapter to the encoder was a bug.

---

## Quant Format Doctor

Some checkpoints ship with quantization metadata that is missing or wrong. The
model then fails to load, often with an error that points nowhere near the
cause.

The Doctor:

- **Diagnoses** the file without loading its tensors — header reads only.
- **Repairs** the original in place, or writes a corrected copy.
- Catches known metadata problems before they become model-loading errors.

Open it, select the model, click **Diagnose**. If a known issue is found, choose
whether to repair in place or create a copy.

## Precision reporting

A checkpoint's precision is reported by **element count**, not by tensor count.
A model with a thousand tiny FP32 tensors and ten enormous FP8 ones is an FP8
model, and counting tensors would say otherwise.

The inspector records only what it reads back from the file, never what it was
asked to write.

## See also

- **[AIO Checkpoints](AIO-Checkpoints)** — which components can be embedded
- **[Troubleshooting](Troubleshooting)** — when a file will not load
