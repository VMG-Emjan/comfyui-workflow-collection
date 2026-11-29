# Two-Reference Scene Composition

A FLUX Kontext workflow that combines two reference images into one scene and upscales the result.

## **Challenge**

Merging two separate references (e.g. a character and a setting) into a single coherent scene while preserving the character's identity.

## **Solution**

Stitches two `LoadImage` inputs with `ImageStitch`, then runs FLUX.1 Kontext dev (`flux1-dev-kontext_fp8_scaled`, with `t5xxl_fp16` + `clip_l` via `DualCLIPLoader`) using `ReferenceLatent` and `FluxGuidance` to place one subject into the other's context. A detailed identity-preservation prompt locks face, eyes, hair and expression. A final upscale stage (`4x_NMKD-Siax_200k` via `ImageUpscaleWithModel`) sharpens the output.

## **Outcome**

Delivered a reusable two-reference scene-composition workflow on FLUX Kontext with identity-preserving prompts and a built-in 4x upscale stage.

## **Stack**

ComfyUI, FLUX.1 Kontext dev (fp8), t5xxl + clip_l, ImageStitch, ReferenceLatent, FluxGuidance, 4x-NMKD-Siax upscaler

## **Credits**

Adapted from a Pixaroma tutorial workflow (Episode 52). Original attribution is preserved inside the graph; the two-reference composition setup and changes are mine.

---

*Source workflow file: `Scene Create 2 image.json`*
