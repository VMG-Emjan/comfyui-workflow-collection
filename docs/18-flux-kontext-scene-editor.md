# FLUX Kontext Scene Editor

A single-reference FLUX Kontext workflow for identity-preserving scene and pose edits with upscaling.

## **Challenge**

Editing a scene or a subject's pose from one reference image while keeping the subject consistent.

## **Solution**

Runs FLUX.1 Kontext dev (`flux1-dev-kontext_fp8_scaled`, `t5xxl_fp16` + `clip_l`) with `ReferenceLatent` and `FluxGuidance` from a single `LoadImage` input, driven by an edit prompt (e.g. changing hand position while keeping the subject's position and scale fixed). Ends with a `4x_NMKD-Siax_200k` upscale. This is the single-reference counterpart to the two-reference composition project.

## **Outcome**

Delivered a reusable single-reference FLUX Kontext editing workflow with identity preservation and an integrated 4x upscale.

## **Stack**

ComfyUI, FLUX.1 Kontext dev (fp8), t5xxl + clip_l, ReferenceLatent, FluxGuidance, 4x-NMKD-Siax upscaler

## **Credits**

Adapted from a Pixaroma tutorial workflow (Episode 52). Original attribution is preserved inside the graph; the single-reference editing setup and changes are mine.

---

*Source workflow file: `Scene create 1 image.json`*
