# ComfyUI Workflows

A catalog of 23 ComfyUI workflows for image editing, pose transfer, inpainting/outpainting, character dataset generation, image-to-video, video upscaling and music generation, each with a short design note.

<!-- TODO: add demo GIF here -->

## Overview

Every workflow is a ComfyUI graph export in [`workflows/`](workflows/) and has a matching write-up in [`docs/`](docs/) (challenge, solution, outcome, stack). The graphs cover current open model families (Qwen Image Edit 2509/2511, FLUX.1 Kontext, FLUX.2 Klein, SDXL, WAN 2.2, ACE-Step 1.5) and several speed/VRAM optimizations (Nunchaku 4-bit models, GGUF quantization, Lightning / LightX2V step-distill LoRAs, SageAttention).

## Catalog

### Image editing

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Qwen Image Edit 2509](docs/04-qwen-image-edit-2509.md) | Baseline instruction-based image editing; core nodes only | Qwen Image Edit 2509 (FP8), Qwen2.5-VL 7B encoder, `TextEncodeQwenImageEditPlus`, `CFGNorm` | [json](workflows/%C4%B0mage%20Edit%20V1.json) |
| [Fast Nunchaku Qwen Image Editor](docs/08-nunchaku-qwen-image-editor.md) | Same edit graph on a 4-bit, 4-step model for faster iteration | Nunchaku Qwen Image Edit 2509 (SVDQ FP4, Lightning 4-step), `NunchakuQwenImageDiTLoader` | [json](workflows/Nunchaku%20%C4%B0mage%20Edit.json) |
| [AI Facial Expression Editor](docs/03-facial-expression-editor.md) | Changes a portrait's expression and shows a before/after comparison (4 nodes) | `ExpressionEditor` (AdvancedLivePortrait), rgthree Image Comparer | [json](workflows/Face%20Expressions.json) |
| [AI Clothing Swap v2](docs/06-clothing-swap-v2.md) | Transfers clothing from a second image onto the subject while keeping identity and colors | FLUX.2 Klein 9B (FP8), Qwen3 8B encoder, `LanPaint_KSampler`, `ReferenceLatent`, `SetLatentNoiseMask` | [json](workflows/Clothe%20Swap.json) |
| [Identity-Preserving Hair Swap](docs/16-identity-hair-swap.md) | Same FLUX.2 Klein + LanPaint graph, prompted to swap the hairstyle without changing the face | FLUX.2 Klein 9B (FP8), Qwen3 8B encoder, `LanPaint_KSampler`, `ReferenceLatent` | [json](workflows/Hair%20Swap.json) |

### Inpainting, outpainting and compositing

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Multi-Method Inpainting & Outpainting Studio](docs/05-inpainting-outpainting-studio.md) | Several fill strategies in one graph: Fooocus inpaint, LaMa object removal, IP-Adapter tiled outpainting, masked fill/blur | JuggernautXL (SDXL), Fooocus inpaint head, LaMa (`big-lama.pt`), IP-Adapter Plus SDXL ViT-H | [json](workflows/inpainting_outpainting%20FOOCUS%20.json) |
| [Nunchaku Qwen Outpainting](docs/13-nunchaku-qwen-outpainting.md) | Pads the canvas and fills the new area with ControlNet inpainting guidance | Nunchaku Qwen Image (SVDQ FP4, Lightning 8-step), Qwen-Image InstantX ControlNet Inpainting, `ImagePadForOutpaint` | [json](workflows/Outpaint%20Nunchaku%20.json) |
| [Multi-Character Background Composer](docs/02-multi-character-background-composer.md) | Cuts out one, two or three characters and composites them onto a new background (63 nodes) | `RMBG` (6 instances), `AILab_ImageCombiner`, rgthree Fast Groups Muter for branch switching | [json](workflows/Background%20Changer.json) |
| [Qwen Product Composite Placement](docs/14-qwen-composite-placement.md) | Places an object into a scene with mask, canny, depth and OpenPose guidance | Qwen Image Edit 2509 (FP8) + Lightning 8-step LoRA, `QwenImageDiffsynthControlnet`, Depth Anything / Canny / OpenPose preprocessors | [json](workflows/Qwen%20Edit%202509%20Composite%20.json) |
| [Two-Reference Scene Composition](docs/17-two-reference-scene-composition.md) | Stitches two reference images into one scene, then upscales 4x | FLUX.1 Kontext dev (FP8), T5-XXL + CLIP-L, `ImageStitch`, `ReferenceLatent`, 4x NMKD-Siax | [json](workflows/Scene%20Create%202%20image.json) |
| [FLUX Kontext Scene Editor](docs/18-flux-kontext-scene-editor.md) | Single-reference scene/pose edit with an identity-preserving prompt and 4x upscale | FLUX.1 Kontext dev (FP8), `ReferenceLatent`, `FluxGuidance`, 4x NMKD-Siax | [json](workflows/Scene%20create%201%20image.json) |

### Pose

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Automatic Pose Transfer with DWPose](docs/10-pose-transfer-dwpose.md) | Extracts a skeleton from a reference photo and re-poses the subject | `DWPreprocessor`, Qwen-Image InstantX ControlNet Union, Qwen Image Edit 2509 (FP8) + Lightning 4-step LoRA | [json](workflows/Open%20Pose%20With%20DWpose.json) |
| [Reference-Based OpenPose Transfer](docs/11-reference-openpose-transfer.md) | Same pipeline, but takes a ready-made pose image instead of extracting one | Qwen-Image InstantX ControlNet Union, Qwen Image Edit 2509 (FP8) + Lightning 4-step LoRA | [json](workflows/Open%20Pose.json) |
| [Pixel-Accurate AnyPose+ Transfer](docs/15-anypose-plus-transfer.md) | Copies a pose precisely using AnyPose LoRAs and multiple reference latents | Qwen Image Edit 2511 (BF16) + Lightning 4-step, AnyPose base/helper LoRAs, `FluxKontextMultiReferenceLatentMethod` | [json](workflows/Qwen-Image-Edit-2511%20AnyPose.json) |
| [Batch OpenPose Map Generator](docs/12-batch-openpose-map-generator.md) | Loops over an image folder and saves a DWPose skeleton map per image (8 nodes) | `DWPreprocessor`, Easy-Use `loadImagesForLoop` / `forLoopEnd` | [json](workflows/Openpose%20generator.json) |

### Dataset generation

These generate training images for a character dataset; they do not train a model.

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Batch Pose Dataset Generator (Nunchaku)](docs/07-pose-dataset-generator-nunchaku.md) | Renders a reference character in every pose from a folder of pose images, clearing VRAM between iterations | Nunchaku Qwen Image Edit 2509 (SVDQ INT4, 4-step), Qwen-Image InstantX ControlNet Union, Easy-Use loop + `cleanGpuUsed` | [json](workflows/Lora%20Dataset%20Generator%20Nunchaku.json) |
| [Qwen Multi-Angle Character Dataset Generator](docs/09-qwen-multi-angle-dataset-generator.md) | Produces camera-angle, pose and expression variants of one character from a structured prompt list | Qwen Image Edit 2509 Multiple-Angles LoRA, Nunchaku Qwen (SVDQ FP4, 4-step), `JjkText`, `easy promptLine` | [json](workflows/Nunchaku%20Lora%20Dataset%20Generator%20QWEN.json) |

### Video: image-to-video and upscaling

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Dual-Stage WAN 2.2 I2V](docs/19-wan22-dual-stage-i2v.md) | Image-to-video with separate high-noise / low-noise sampling stages, then RIFE frame interpolation | WAN 2.2 I2V A14B (GGUF or SmoothMix safetensors), UMT5-XXL, 2x `KSamplerAdvanced`, RIFE, rgthree Power Lora Loader | [json](workflows/Img2VideoDouble.json) |
| [WAN 2.2 Lightning GGUF I2V](docs/22-wan22-lightning-gguf-i2v.md) | Lower-VRAM image-to-video with Q4 GGUF models and Lightning LoRAs | WAN 2.2 I2V A14B (Q4 GGUF), Lightning high/low-noise LoRAs, RIFE (`rife47`) | [json](workflows/Wan%202.2%20Lightning%20Olivio.json) |
| [Optimized WAN 2.2 14B GGUF I2V](docs/26-wan22-14b-gguf-i2v-optimized.md) | Image-to-video with speed patches applied to the model | WAN 2.2 I2V 14B (Q4_K_S GGUF or FP8), LightX2V step-distill LoRA, SageAttention + Torch settings patches (KJNodes) | [json](workflows/wan22_14B_i2v_gguf.json) |
| [Multi-Mode WAN 2.2 Smooth Workflow v5](docs/25-wan22-smooth-multimode-v5.md) | Largest graph (163 nodes): image-to-video, text-to-video and first-to-last-frame modes plus MMAudio sound generation | SmoothMix WAN 2.2 I2V/T2V, `WanFirstLastFrameToVideo`, MMAudio, CLIP Vision H, RIFE | [json](workflows/WAN%202.2%20Smooth%20Workflow%20v5.0.json) |
| [FlashVSR Video Upscaling](docs/21-flashvsr-video-upscaling.md) | Upscales a video and also writes a side-by-side comparison video | `FlashVSRNode`, VideoHelperSuite load/info/combine, `ImageResizeKJv2`, `ImageConcatMulti` | [json](workflows/Video-Upscale-FlashVSR%20Ultra%20-%20by%20AIknowledge2Go.json) |

### Audio

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [ACE-Step 1.5 Soundtrack Generator](docs/01-ace-step-soundtrack-generator.md) | Turns section-tagged lyrics and genre tags into an MP3 song of configurable length; core nodes only | ACE-Step 1.5 turbo, Qwen 0.6B / 1.7B ACE-Step encoders, `EmptyAceStep1.5LatentAudio`, `SaveAudioMP3` | [json](workflows/audio_ace_step_1_5_split%20Soundtrack.json) |

## Getting started

1. **Update ComfyUI.** Several graphs rely on recent core nodes (Qwen Image Edit Plus encoder, FLUX.2, ACE-Step 1.5, WAN first-last-frame) and the clothing/hair swap graphs use subgraphs.
2. **Load a workflow.** Drag the `.json` file onto the ComfyUI canvas, or use *Workflow > Open*.
3. **Install missing custom nodes.** With ComfyUI-Manager, use *Install Missing Custom Nodes* and restart ComfyUI.
4. **Download the models** listed for the workflow into the matching `ComfyUI/models/` subfolder (`diffusion_models` / `unet`, `text_encoders`, `vae`, `loras`, `controlnet`, `upscale_models`). Many graphs include download links in their note nodes or in node model metadata.
5. **Set the inputs** (`LoadImage` nodes, or the folder path in the batch/loop workflows) and queue the prompt.

### Custom node packs used

Only the two workflows marked "core nodes only" above run on a stock ComfyUI install. The others use these packs:

| Node pack | Used by |
|---|---|
| rgthree-comfy | Most workflows (Image Comparer, Fast Groups Muter/Bypasser, Power Lora Loader, Image Resize) |
| ComfyUI-Easy-Use | Batch loops, prompt lists, image-size helpers and VRAM cleanup (pose/dataset generators, outpainting, composite placement, Kontext, WAN v5) |
| ComfyUI-KJNodes | Set/Get routing, `ImageResizeKJv2`, SageAttention / Torch patches, `ImageConcatMulti` |
| ComfyUI-nunchaku | All Nunchaku workflows |
| ComfyUI-GGUF | WAN 2.2 GGUF workflows |
| ComfyUI-VideoHelperSuite | All video workflows |
| comfyui_controlnet_aux | DWPose / OpenPose / depth / canny preprocessing |
| ComfyUI-Frame-Interpolation, ComfyUI-VFI | RIFE interpolation (Dual-Stage, Lightning and Smooth v5 WAN workflows) |
| ComfyUI-RMBG | Background Composer |
| ComfyUI-AdvancedLivePortrait | Facial Expression Editor |
| LanPaint, cg-use-everywhere | Clothing and Hair Swap |
| comfyui-inpaint-nodes, ComfyUI_IPAdapter_plus | Inpainting & Outpainting Studio |
| ComfyUI_essentials | AnyPose+ Transfer, Composite Placement |
| ComfyUI-FlashVSR_Ultra_Fast | FlashVSR Upscaling |
| ComfyUI-MMAudio, ComfyUI-WanVideoWrapper, comfy_mtb, Comfyroll, ComfyUI-NAG, comfyui-adaptiveprompts, ComfyUI-mxToolkit | WAN 2.2 Smooth v5 (its in-graph note lists the links) |
| ComfyUI_LayerStyle, ComfyUI_StringOps, ComfyLiterals, ComfyUI-Jjk-Nodes | Multi-Angle Dataset Generator |

## Project structure

```
workflows/   23 ComfyUI workflow exports (.json)
docs/        one design note per workflow, numbered 01-26 (numbers 20, 23 and 24 are unused)
```

## Credits

Eleven workflows are adapted from public examples or tutorials; where stated in the docs, the original attribution is kept inside the graph:

- ACE-Step 1.5 Soundtrack Generator: based on the official ComfyUI (Comfy-Org) example workflow.
- Nunchaku Qwen Outpainting, Two-Reference Scene Composition, FLUX Kontext Scene Editor: adapted from Pixaroma tutorial workflows (episodes 66 and 52).
- Qwen Product Composite Placement: adapted from a Chinese-language Qwen Image Edit tutorial.
- Qwen Multi-Angle Character Dataset Generator: based on the community "Genesis Engine" concept.
- Dual-Stage WAN 2.2 I2V and WAN 2.2 Smooth v5: based on the community Smooth Mix WAN 2.2 workflows.
- WAN 2.2 Lightning GGUF I2V: adapted from an Olivio workflow.
- FlashVSR Video Upscaling: adapted from an AIKnowledge2Go workflow.
- Optimized WAN 2.2 14B GGUF I2V: based on a community WAN 2.2 14B GGUF image-to-video workflow.

## Status and limitations

- The graphs are exported as used; they are not pinned to a specific ComfyUI or custom-node version, so newer node releases may require re-linking widgets.
- Models are not included and some are large (14B video models, 9B image models); VRAM requirements are not documented per workflow. The Nunchaku and GGUF variants exist to reduce memory use.
- No example inputs or outputs are included in the repository.
