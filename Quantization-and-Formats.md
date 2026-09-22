# Quantization and Formats

Merge Studio processes the quantized checkpoints Forge Neo already knows how to
load, instead of being limited to FP16 and BF16 files. Precision is chosen
separately for the diffusion model, the text encoder and the VAE.

## Output precisions

| Format | Notes |
| :--- | :--- |
| **FP16** | The safe default. |
| **BF16** | Wider range, same size as FP16. |
| **FP8 e4m3fn** | The common FP8 choice for diffusion models. |
| **FP8 e5m2** | More exponent, less mantissa. |
| **INT8** | Tensor-wise. |
| **INT8 ConvRot** | INT8 with a rotation applied first; told apart from plain tensor-wise INT8 by its metadata. |
| **NVFP4** | 4-bit, NVIDIA format. |
| **INT4 ConvRot W4A4** | 4-bit weights and activations. |
| **Same as source** | Each tensor keeps the precision it arrived with. |

> Quantizing a **VAE** affects image quality more noticeably than quantizing the
> diffusion model. FP16 or BF16 is the safest choice for the VAE.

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
