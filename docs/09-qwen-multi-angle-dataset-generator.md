# Qwen Multi-Angle Character Dataset Generator

A Qwen workflow that generates multiple camera-angle, pose and expression views of a single character for dataset preparation.

## **Challenge**

Building a varied, multi-angle image set of one character ("Genesis Image") for dataset/training-image use from a single source.

## **Solution**

Combines the `Qwen-Image-Edit-2509-Multiple-Angles-LoRA` with a Nunchaku FP4 Qwen model (`svdq-fp4 ... lightningv2.0-4steps`). A structured prompt list (`JjkText` / `easy promptLine`) drives a set of camera angles, poses and expressions (front / upper-body / close-up views, camera-rotation instructions), and the graph steps through them to render the character in each configuration. Documented in-graph as "The Genesis Engine" with upload, prompting, models and output stages. Generates dataset images only — no training nodes are present.

## **Outcome**

Delivered a reusable multi-angle dataset-image generator: a single character image plus a structured angle/pose/expression prompt set produces a coordinated set of views, accelerated by a 4-step Nunchaku Qwen model.

## **Stack**

ComfyUI, Qwen Image Edit 2509 Multiple-Angles LoRA, Nunchaku Qwen (svdq-fp4, 4-step), qwen_2.5_vl_7b encoder, JjkText / easy promptLine

## **Credits**

Based on the community "Genesis Engine" Qwen multi-angle workflow concept; the multi-angle LoRA setup and configuration are adapted by me.

---

*Source workflow file: `Nunchaku Lora Dataset Generator QWEN.json`*
