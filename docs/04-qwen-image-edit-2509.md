# Qwen Image Edit 2509 Workflow

A standard Qwen Image Edit 2509 workflow for instruction-based image editing at FP8 precision.

## **Challenge**

Running reliable text-instruction image edits on the Qwen Image Edit 2509 model with a clean, general-purpose graph.

## **Solution**

Loads `qwen_image_edit_2509_fp8_e4m3fn` with the `qwen_2.5_vl_7b_fp8_scaled` text encoder and `qwen_image_vae`. Conditioning goes through dual `TextEncodeQwenImageEditPlus` nodes, generation uses a single `KSampler` with `ModelSamplingAuraFlow` and `CFGNorm`, and inputs are normalized with `ImageScaleToTotalPixels` before encoding.

## **Outcome**

Delivered a reusable 13-node baseline workflow for Qwen Image Edit 2509 at FP8, with CFG normalization and pixel-count scaling for consistent inputs.

## **Stack**

ComfyUI, Qwen Image Edit 2509 (fp8_e4m3fn), qwen_2.5_vl_7b encoder, qwen_image_vae, ModelSamplingAuraFlow, CFGNorm

---

*Source workflow file: `İmage Edit V1.json`*
