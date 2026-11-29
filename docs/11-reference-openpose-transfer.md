# Reference-Based OpenPose Transfer

A pose-transfer workflow driven by a supplied reference pose image, with identity-preserving conditioning.

## **Challenge**

Applying an existing pose reference to a subject while keeping face, clothing, hair, background and lighting identical.

## **Solution**

Feeds a reference pose image into `Qwen-Image-InstantX-ControlNet-Union` on Qwen Image Edit 2509 (`qwen_image_edit_2509_fp8` + `Qwen-Image-Edit-Lightning-4steps` LoRA), with a positive prompt that explicitly instructs the model to "keep face, clothing, hair and background identical, preserve identity and lighting, only adjust the pose to match the reference." Distinct from the DWpose variant in that it consumes a pose reference directly rather than auto-extracting one.

## **Outcome**

Delivered a reusable reference-driven pose-transfer workflow with explicit identity/lighting preservation via prompt and ControlNet conditioning.

## **Stack**

ComfyUI, Qwen Image Edit 2509 (fp8) + Lightning 4-step LoRA, Qwen-Image-InstantX-ControlNet-Union, ModelSamplingAuraFlow, CFGNorm

---

*Source workflow file: `Open Pose.json`*
