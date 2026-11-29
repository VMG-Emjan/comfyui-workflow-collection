# Optimized WAN 2.2 14B GGUF I2V

A performance-optimized WAN 2.2 14B image-to-video workflow using GGUF, SageAttention, Torch patching and a LightX2V LoRA.

## **Challenge**

Squeezing more speed/efficiency out of WAN 2.2 14B I2V on constrained hardware.

## **Solution**

Loads Q4_K_S GGUF high/low-noise models (with fp8_scaled alternatives) and applies performance patches: `PathchSageAttentionKJ` (SageAttention) and `ModelPatchTorchSettings` (Torch settings), plus a LightX2V step-distill LoRA (`Wan21_lightx2v_I2V_14B_480p_cfg_step_distill_rank32`) via `LoraLoaderModelOnly`. Two `KSamplerAdvanced` stages run the high/low-noise split from `WanImageToVideo`, with `ImageResizeKJv2` for sizing and `VHS_VideoCombine` for output.

## **Outcome**

Delivered a reusable, optimized WAN 2.2 14B I2V workflow combining Q4 GGUF, SageAttention, Torch patching and a LightX2V distill LoRA for faster generation.

## **Stack**

ComfyUI, WAN 2.2 I2V 14B (Q4 GGUF / fp8), LightX2V step-distill LoRA, SageAttention (KJ), Torch settings patch, umt5_xxl encoder

## **Credits**

Based on a community WAN 2.2 14B GGUF image-to-video workflow; the SageAttention, Torch-patching and LightX2V LoRA optimizations are configured by me.

---

*Source workflow file: `Video/wan22_14B_i2v_gguf.json`*
