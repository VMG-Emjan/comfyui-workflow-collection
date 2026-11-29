# Batch OpenPose Map Generator

A small workflow that loops through an image folder and generates DWpose/OpenPose skeleton maps in batch.

## **Challenge**

Producing pose-map images for a whole folder of source images at once, e.g. as ControlNet inputs for other workflows.

## **Solution**

An 8-node graph using `easy loadImagesForLoop` / `easy forLoopEnd` to iterate a folder, running each image through a `DWPreprocessor` (`dw-ll_ucoco`, `yolox_l.onnx`) and saving the resulting pose map. Purpose-built as a preprocessing utility that feeds pose-driven workflows.

## **Outcome**

Delivered a reusable batch pose-map generator that converts an entire image folder into OpenPose/DWpose maps in one run.

## **Stack**

ComfyUI, DWpose (dw-ll_ucoco, yolox_l), easy loop nodes, SaveImage

---

*Source workflow file: `Openpose generator.json`*
