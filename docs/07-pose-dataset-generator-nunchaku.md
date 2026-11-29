# Batch Pose Dataset Generator with Nunchaku

A Nunchaku-accelerated ComfyUI workflow that loops over a folder of pose images to generate a batch of character dataset images.

## **Challenge**

Producing many consistent character images in different poses for dataset/training-image preparation, without manual per-image runs.

## **Solution**

Loads a reference character and iterates a folder of pose images with `easy loadImagesForLoop` / `easy forLoopEnd`, applying `Qwen-Image-InstantX-ControlNet-Union` for pose control on top of a Nunchaku-quantized Qwen Image Edit 2509 model (`svdq-int4_r128 ... lightningv2.0-4steps`). Output size is fixed via an `EmptySD3LatentImage`, and `easy cleanGpuUsed` clears VRAM between iterations. Note: this workflow generates dataset images; it does not train a model (no training nodes present).

## **Outcome**

Delivered a reusable batch dataset-image generator: loops a pose folder, applies ControlNet pose conditioning on a 4-step Nunchaku Qwen model, and clears VRAM per iteration for stable long runs.

## **Stack**

ComfyUI, Nunchaku Qwen Image Edit 2509 (svdq-int4, 4-step), Qwen-Image-InstantX-ControlNet-Union, easy loop nodes, CFGNorm, VRAM cleanup

---

*Source workflow file: `Lora Dataset Generator Nunchaku.json`*
