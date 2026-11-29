# Multi-Mode WAN 2.2 Smooth Workflow v5

A 163-node WAN 2.2 workflow that adds First-to-Last-Frame video generation on top of the v4 multi-mode feature set.

## **Challenge**

Extending the multi-mode workflow with first/last-frame-driven video and broader audio handling.

## **Solution**

Builds on v4's I2V/T2V/A2V + MMAudio capabilities and adds First-to-Last-Frame generation via `WanFirstLastFrameToVideo` (and `ImageFromBatch` for frame handling), with expanded MMAudio sampling (four `MMAudioSampler` instances) and additional interpolation branches. The largest workflow in the set at 163 nodes, with full in-graph documentation and extension links.

## **Outcome**

Delivered a reusable, extended multi-mode WAN 2.2 workflow adding First-to-Last-Frame video and broader audio pipelines to the v4 feature set.

## **Stack**

ComfyUI, WAN 2.2 (SmoothMix I2V/T2V), WanFirstLastFrameToVideo, MMAudio, umt5_xxl encoder, clip_vision_h, RIFEInterpolation

## **Credits**

Based on the community Smooth Mix WAN 2.2 workflow family; extended and configured by me.

---

*Source workflow file: `Video/WAN 2.2 Smooth Workflow v5.0.json`*
