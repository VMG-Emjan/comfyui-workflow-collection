# Nunchaku Qwen Outpainting Workflow

A controlled canvas-expansion workflow using Qwen ControlNet Inpainting and Nunchaku acceleration.

## **Challenge**

Extending an image beyond its borders while keeping the new content coherent with the original.

## **Solution**

Pads the canvas with `ImagePadForOutpaint`, then uses `Qwen-Image-InstantX-ControlNet-Inpainting` via `ControlNetInpaintingAliMamaApply` on a Nunchaku-quantized Qwen model (`svdq-fp4_r32 ... lightningv1.1-8steps`) to fill the extended region. An rgthree `Image Comparer` shows original vs. outpainted result. Adapted from a Pixaroma tutorial (Episode 66); original attribution is preserved in the graph notes.

## **Outcome**

Delivered a reusable, Nunchaku-accelerated outpainting workflow with ControlNet inpainting guidance and a built-in before/after comparison.

## **Stack**

ComfyUI, Nunchaku Qwen (svdq-fp4, 8-step), Qwen-Image-InstantX-ControlNet-Inpainting, AliMama ControlNet Apply, ImagePadForOutpaint

## **Credits**

Adapted from a Pixaroma tutorial workflow (Episode 66). Original attribution is preserved inside the graph; the Nunchaku setup and changes are mine.

---

*Source workflow file: `Outpaint Nunchaku .json`*
