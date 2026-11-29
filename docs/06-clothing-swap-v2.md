# AI Clothing Swap Workflow v2

A FLUX.2 Klein + LanPaint workflow that transfers clothing from one image onto a subject in another while preserving identity.

## **Challenge**

Swapping an outfit between two references while keeping the wearer's face, colors and identity consistent.

## **Solution**

Uses the FLUX.2 Klein 9B model (`flux2Klein9bFp8_fp8`) with `flux2-vae` and the `qwen_3_8b_fp4mixed` text encoder, and a `LanPaint_KSampler` for mask-aware generation. A positive prompt drives the transfer ("Replace the clothes in Image 1 with the clothes from Image 2, while keeping the colors consistent"), with `SetLatentNoiseMask` and `ReferenceLatent` handling the region and reference conditioning. In-graph note documents all model download links.

## **Outcome**

Delivered a reusable clothing-transfer workflow on FLUX.2 Klein with LanPaint masking and identity/color preservation via prompt and reference-latent control.

## **Stack**

ComfyUI, FLUX.2 Klein 9B (fp8), flux2-vae, qwen_3_8b encoder, LanPaint KSampler, SetLatentNoiseMask, ReferenceLatent

---

*Source workflow file: `Clothe Swap.json`*
