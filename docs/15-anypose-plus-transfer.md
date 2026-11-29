# Pixel-Accurate AnyPose+ Transfer

A Qwen 2511 workflow using AnyPose+ LoRAs and multiple reference latents for high-precision pose copying.

## **Challenge**

Copying a pose onto a subject with pixel-level accuracy (arms, head, legs) while leaving that subject's own style and background unchanged.

## **Solution**

Runs Qwen Image Edit 2511 (`qwen_image_edit_2511_bf16` + `Qwen-Image-Edit-2511-Lightning-4steps`) with the `2511-AnyPose-base` and `2511-AnyPose-helper` LoRAs. Multiple `TextEncodeQwenImageEditPlus` and `FluxKontextMultiReferenceLatentMethod` nodes combine several reference latents, and the positive prompt demands a pixel-accurate pose match while preserving the source subject's style and background. Includes a reference table of recommended step/CFG settings in the graph notes.

## **Outcome**

Delivered a reusable high-precision pose-transfer workflow on Qwen 2511 with AnyPose+ LoRAs and multi-reference latent conditioning.

## **Stack**

ComfyUI, Qwen Image Edit 2511 (bf16) + Lightning 4-step, 2511-AnyPose base/helper LoRAs, FluxKontextMultiReferenceLatentMethod

---

*Source workflow file: `Qwen-Image-Edit-2511 AnyPose.json`*
