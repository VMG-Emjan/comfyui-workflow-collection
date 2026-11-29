# Multi-Character Background Composer

A 63-node ComfyUI system that cuts out one, two or three characters and composites them onto a new background.

## **Challenge**

Placing a variable number of subjects (single, pair or trio) onto a shared background cleanly, without manual masking for each case.

## **Solution**

Uses `RMBG` background removal (six instances) plus `AILab_ImageCombiner` and `AILab_LoadImage` nodes, organized into three dedicated groups — single, double and triple character — so the same graph handles 1-, 2- and 3-subject compositions. A `Fast Groups Muter` toggles which composition branch runs. Get/Set node routing keeps the large graph wired cleanly.

## **Outcome**

Delivered a reusable ComfyUI compositing workflow that supports one-, two- and three-character background replacement from a single graph, with automated subject cutout via RMBG.

## **Stack**

ComfyUI, RMBG, AILab_ImageCombiner, AILab_LoadImage, rgthree Fast Groups Muter

---

*Source workflow file: `Background Changer.json`*
