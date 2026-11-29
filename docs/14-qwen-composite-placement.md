# Qwen Product Composite Placement System

A multi-control Qwen workflow for placing an object/product into a scene with mask, perspective, lighting, edge, depth and pose guidance.

## **Challenge**

Compositing a subject into a target scene so that perspective, lighting and geometry stay believable.

## **Solution**

Layers multiple ControlNet-style preprocessors — `OpenposePreprocessor`, `DepthAnythingPreprocessor` (`depth_anything_vitl14`), `CannyEdgePreprocessor` and `Mask Fill Holes` — feeding `QwenImageDiffsynthControlnet` and a `QwenImageIntegratedKSampler` on Qwen Image Edit 2509 (`Qwen-Image-Edit-2509_fp8` + `Qwen-Image-Lightning-8steps`). Grouped stages cover expanded image, mask control, canny, depth and OpenPose. Adapted from a Chinese-language tutorial; the original tutorial links are preserved in the graph note.

## **Outcome**

Delivered a reusable multi-control composite-placement workflow combining depth, canny, pose and mask guidance for believable object insertion.

## **Stack**

ComfyUI, Qwen Image Edit 2509 (fp8) + Lightning 8-step, QwenImageDiffsynthControlnet, DepthAnything, Canny, OpenPose, Mask Fill Holes

## **Credits**

Adapted from a Chinese-language Qwen Image Edit tutorial workflow (original YouTube/Bilibili tutorial links are preserved inside the graph); the multi-control configuration is adapted by me.

---

*Source workflow file: `Qwen Edit 2509 Composite .json`*
