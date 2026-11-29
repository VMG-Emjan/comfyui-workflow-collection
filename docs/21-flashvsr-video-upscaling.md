# FlashVSR AI Video Upscaling Workflow

A FlashVSR-based video upscaling workflow with metadata handling and a side-by-side comparison output.

## **Challenge**

Upscaling video while being able to verify the quality gain against the source.

## **Solution**

Loads video with `VHS_LoadVideo`, reads properties via `VHS_VideoInfo`, and upscales through a `FlashVSRNode`, with `ImageResizeKJv2` for resizing. An `ImageConcatMulti` builds a side-by-side comparison, and two `VHS_VideoCombine` nodes write the upscaled result and the comparison. Adapted from an AIKnowledge2Go workflow; original author attribution is preserved in the graph.

## **Outcome**

Delivered a reusable FlashVSR video-upscaling workflow with metadata-aware processing and a built-in side-by-side comparison output.

## **Stack**

ComfyUI, FlashVSR, VHS (LoadVideo / VideoInfo / VideoCombine), ImageResizeKJv2, ImageConcatMulti

## **Credits**

Adapted from an AIKnowledge2Go workflow. The original author attribution is preserved inside the graph; the changes are mine.

---

*Source workflow file: `Video/Video-Upscale-FlashVSR Ultra - by AIknowledge2Go.json`*
