# Automatic Pose Transfer with DWpose

A workflow that automatically extracts a pose from a reference image with DWpose and transfers it via ControlNet and Qwen Image Edit.

## **Challenge**

Transferring a pose from an arbitrary reference photo without manually building an OpenPose skeleton.

## **Solution**

A `DWPreprocessor` (using `dw-ll_ucoco_384` and `yolox_l.onnx`) extracts the skeleton directly from the reference image, which drives `Qwen-Image-InstantX-ControlNet-Union` on top of Qwen Image Edit 2509 (`qwen_image_edit_2509_fp8` + `Qwen-Image-Edit-Lightning-4steps` LoRA). An identity-preserving positive prompt keeps outfit, hair and background unchanged while only the pose is adjusted.

## **Outcome**

Delivered a reusable auto pose-transfer workflow: DWpose skeleton extraction feeding ControlNet + Qwen Image Edit, with prompt-level identity preservation.

## **Stack**

ComfyUI, DWpose (dw-ll_ucoco, yolox_l), Qwen Image Edit 2509 (fp8) + Lightning 4-step LoRA, Qwen-Image-InstantX-ControlNet-Union

---

*Source workflow file: `Open Pose With DWpose.json`*
