# Fast Nunchaku Qwen Image Editor

A four-step, Nunchaku-quantized version of the Qwen Image Edit workflow for fast instruction-based edits.

## **Challenge**

The standard FP8 Qwen edit workflow is slower than needed for iterative editing; speed matters for quick turnaround.

## **Solution**

Replaces the diffusion loader with `NunchakuQwenImageDiTLoader` running the FP4 quantized 4-step model (`svdq-fp4_r128 ... lightningv2.0-4steps`), keeping the `qwen_2.5_vl_7b` encoder and `qwen_image_vae`. Uses `TextEncodeQwenImageEditPlus`, `ModelSamplingAuraFlow` and `CFGNorm` in a lean 13-node graph optimized for low step count.

## **Outcome**

Delivered a reusable fast-editing workflow: FP4 Nunchaku quantization plus a 4-step lightning schedule for quick Qwen Image Edit iterations.

## **Stack**

ComfyUI, Nunchaku Qwen Image Edit (svdq-fp4, 4-step), qwen_2.5_vl_7b encoder, qwen_image_vae, ModelSamplingAuraFlow, CFGNorm

---

*Source workflow file: `Nunchaku İmage Edit.json`*
