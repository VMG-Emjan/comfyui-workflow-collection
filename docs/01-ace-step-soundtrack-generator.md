# ACE-Step 1.5 AI Soundtrack Generator

A ComfyUI workflow that turns structured, section-tagged lyrics into a finished multi-genre song exported as MP3.

## **Challenge**

Generating a complete, mixed music track locally with controllable structure (intro, verse, pre-chorus, chorus) instead of a single undifferentiated audio blob.

## **Solution**

Built around the ACE-Step 1.5 turbo diffusion model with a dual Qwen text-encoder setup (qwen_0.6b and qwen_1.7b ACE1.5 encoders) driving `TextEncodeAceStepAudio1.5`. Song structure and genre are described in tagged lyric blocks (e.g. `[Intro - Synth Rise]`, `[Verse 1 - Trap Rap]`), duration is controlled by an `EmptyAceStep1.5LatentAudio` node, and the result is decoded through `ace_1.5_vae` and written to disk via `SaveAudioMP3`. Includes documented model download links in an in-graph note.

## **Outcome**

Delivered a reusable 13-node ComfyUI audio workflow that produces an MP3 soundtrack from a structured lyric/genre prompt, with configurable duration and a dual-encoder conditioning setup.

## **Stack**

ComfyUI, ACE-Step 1.5 turbo, qwen_0.6b / qwen_1.7b ACE1.5 text encoders, ace_1.5_vae, EmptyAceStep1.5LatentAudio, SaveAudioMP3

## **Credits**

Based on the official ComfyUI ACE-Step 1.5 example workflow (Comfy-Org). Lyrics, song structure and configuration are my own.

---

*Source workflow file: `audio_ace_step_1_5_split Soundtrack.json`*
