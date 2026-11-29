# Identity-Preserving AI Hair Swap

A FLUX.2 Klein + LanPaint workflow that transfers a hairstyle between images without altering the face.

## **Challenge**

Swapping a hairstyle from one reference onto a subject while keeping the subject's face and colors intact.

## **Solution**

Uses FLUX.2 Klein 9B (`flux2Klein9bFp8_fp8`), `flux2-vae` and the `qwen_3_8b_fp4mixed` encoder with a `LanPaint_KSampler` for mask-aware generation. The positive prompt drives the transfer ("Replace the hair in Image 1 with the hair from Image 2, while keeping the colors consistent, Do not change face"), with `SetLatentNoiseMask` and `ReferenceLatent` isolating the hair region. Shares the FLUX.2 Klein + LanPaint architecture with the clothing-swap project but is tuned and prompted specifically for hair with face preservation.

## **Outcome**

Delivered a reusable hair-transfer workflow on FLUX.2 Klein with LanPaint masking and explicit face preservation.

## **Stack**

ComfyUI, FLUX.2 Klein 9B (fp8), flux2-vae, qwen_3_8b encoder, LanPaint KSampler, SetLatentNoiseMask, ReferenceLatent

---

*Source workflow file: `Hair Swap.json`*
