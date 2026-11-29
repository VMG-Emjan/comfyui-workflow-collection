# WAN 2.2 Lightning GGUF Image-to-Video

A lightweight WAN 2.2 image-to-video workflow using Q4 GGUF high/low-noise models, a Lightning LoRA and RIFE.

## **Challenge**

Running WAN 2.2 I2V on limited VRAM by using quantized GGUF models and a fast Lightning LoRA, then smoothing to a higher frame rate.

## **Solution**

Loads Q4 GGUF high- and low-noise models (`Wan2.2-I2V-A14B-HighNoise-Q4_K_S`, `LowNoise-Q4_0`) via `UnetLoaderGGUF`, applies Lightning LoRAs (`w22-I2VL` high/low) with `LoraLoaderModelOnly`, runs two `KSamplerAdvanced` stages from `WanImageToVideo`, and interpolates with `RIFE VFI` (`rife47`) before `VHS_VideoCombine`. Adapted from an Olivio workflow; attribution preserved.

## **Outcome**

Delivered a reusable, VRAM-friendly WAN 2.2 I2V workflow using Q4 GGUF models, Lightning LoRAs and RIFE interpolation.

## **Stack**

ComfyUI, WAN 2.2 I2V A14B (Q4 GGUF), w22-I2VL Lightning LoRAs, umt5_xxl encoder, RIFE VFI

## **Credits**

Adapted from an Olivio workflow; the GGUF + Lightning LoRA configuration is mine.

---

*Source workflow file: `Video/Wan 2.2 Lightning Olivio.json`*
