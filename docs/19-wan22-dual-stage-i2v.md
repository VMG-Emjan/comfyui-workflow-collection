# Dual-Stage WAN 2.2 Image-to-Video Pipeline

A two-stage WAN 2.2 image-to-video workflow with high/low-noise samplers and RIFE frame interpolation.

## **Challenge**

Getting motion quality out of WAN 2.2's split high-noise/low-noise design and then smoothing the result to a higher frame rate.

## **Solution**

Loads separate high-noise and low-noise WAN 2.2 models (GGUF and safetensors options, including SmoothMix I2V) and runs them through two `KSamplerAdvanced` stages driven by `WanImageToVideo`. `Power Lora Loader` adds LoRA control, and `RIFE VFI` / `RIFEInterpolation` interpolate the output to a smoother, higher frame rate before `VHS_VideoCombine` writes the video. In-graph notes document model links and recommended resolutions/lengths.

## **Outcome**

Delivered a reusable dual-stage WAN 2.2 I2V workflow with high/low-noise sampling, LoRA support and RIFE interpolation for smoother output.

## **Stack**

ComfyUI, WAN 2.2 I2V (GGUF + safetensors), SmoothMix I2V, umt5_xxl encoder, RIFE VFI, Power Lora Loader, VHS VideoCombine

## **Credits**

Based on the community Smooth Mix WAN 2.2 workflow family; the dual-stage image-to-video configuration is customized by me.

---

*Source workflow file: `Video/Img2VideoDouble.json`*
