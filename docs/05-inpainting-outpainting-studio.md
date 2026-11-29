# Multi-Method Inpainting & Outpainting Studio

A ComfyUI workflow combining several inpainting and outpainting methods in one graph.

## **Challenge**

Different edit tasks (object removal, adding content, outpainting) need different fill strategies; switching tools mid-project is slow.

## **Solution**

Combines Fooocus inpaint (`INPAINT_LoadFooocusInpaint` / `INPAINT_ApplyFooocusInpaint`), a LaMa model (`big-lama.pt`) for object removal, IP-Adapter tiling (`ip-adapter-plus_sdxl_vit-h` via `IPAdapterTiled`) for outpainting, plus masked-fill and blur nodes and `ImagePadForOutpaint`. Built on a JuggernautXL checkpoint. In-graph notes document which method suits removal vs. adding content vs. outpainting.

## **Outcome**

Delivered a reusable multi-method inpaint/outpaint workflow that consolidates Fooocus inpaint, LaMa, IP-Adapter and mask-fill approaches into a single documented graph.

## **Stack**

ComfyUI, JuggernautXL, Fooocus Inpaint, LaMa (big-lama), IP-Adapter Plus (SDXL ViT-H), ImagePadForOutpaint

---

*Source workflow file: `inpainting_outpainting FOOCUS .json`*
