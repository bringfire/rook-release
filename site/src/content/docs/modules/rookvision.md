---
title: RookVision
description: A second sight — round-trip image generation from inside Rhino.
sidebar:
  order: 1
---

**RookVision** gives Rook a second sight. The viewport becomes a canvas and the
canvas a viewport: you can generate imagery *from inside Rhino* — capture a view,
describe the look you want, and bring the result back into the model.

> “Render this elevation as a watercolour, dawn light, faint mist.”

## The loop

RookVision works as a round-trip:

1. **Capture** — an in-memory grab of a viewport: a named view, a display mode, a
   raytraced render.
2. **Enhance** — a prompt enhancer composes the scene context, view direction,
   units, and your intent into a strong prompt.
3. **Generate** — provider-agnostic image generation: multiple models, multiple
   keys, bring-your-own-key.
4. **Return** — approved results come back into the document as a PictureFrame,
   a material, or a reference.

## Generate or Studio?

Use **Generate** to capture a Rhino viewport and edit that image. Check the
capture shown beside your prompt before estimating or submitting the job.

Use **Studio** to start from a text prompt with FLUX.1 Schnell on fal.ai or
Replicate. If you choose an image-editing model, supply a source image.

## What it's for

- **Presentation** — turn a working view into a rendered image without leaving Rhino
- **Exploration** — try several looks for the same elevation, fast
- **Communication** — produce something to share or react to

## Video

For **Gemini Omni** video, choose Google AI Studio or fal.ai. If your workplace
provides only a fal.ai key, select the fal.ai route directly. Check the provider
and estimate before confirming.

RookVision also generates video with **Veo 3.1** (Standard, Fast, and Lite):
text-to-video, image-to-video, and first/last-frame video.

- **Source framing** — a source image is prepared automatically to fit the output
  shape. **Fit** keeps the whole image and pads it; **Fill** crops to the shape. You
  see the prepared image before you confirm.
- **Quotes and cost caps** — every job is quoted before it runs, and your cost cap
  applies.

## Providers and fallback

For **Nano Banana 3**, choose the Google AI Studio or fal.ai entry that matches
your key. For models marked **Google Enterprise**, your organization uses its
Google Cloud project (Vertex AI) for billing. Sign
in with a Google account or a Microsoft 365 / Entra identity in RookChat Settings →
Enterprise Google, then choose a "Google Enterprise" model.

On routes that offer fallback, RookVision can use a stored **fal.ai** key for
Nano Banana images, prompt enhancement and Veo 3.1 video in these cases:

- no Google key is stored, or Google rejects the stored key;
- for video, Google could not be reached before it accepted the job.

A job Google has already accepted is never sent a second time. Video from
reference images and Veo 2.0 / 3.0 have no fal.ai fallback.

## More fal.ai models & Rook 1.9.0 media tools

With a fal.ai key stored, RookVision offers additional models that run on fal.ai
directly, plus expanded local media workflows in Rook 1.9.0:

- **Nano Banana 3** endpoints — image generation, upsample, segment, dense
  perception, and layer decomposition (with multi-layer preview in the panel).
- **GPT Image 2.6** (Flare / Sunburst) and **FLUX 2 edit** — high-control image
  generation and editing alongside **FLUX 2** (experimental text-to-image, quoted at
  up to USD 0.024 per image).
- **PixVerse V6** (text to video, experimental) — length, resolution, aspect ratio,
  audio, negative prompt, style, and prompt optimization, quoted per second by
  resolution and audio.
- **Local image import & `Rook.GhMedia`** — bring local images into RookVision and
  use the `Rook.GhMedia` Grasshopper plugin with native Rhino Z-buffer depth pass
  capture for compositing and Camera Rig workflows.

### Added in Rook 1.9.2

- **Tripo v3 & 3D Gallery** — Tripo v3 3D reconstruction, PBR Smart Import fixes,
  and an integrated 3D Gallery inspector in RookVision.
- **Depth & Nano Banana 3 camera steering** — frustum-locked depth parameters
  for consistent camera framing alongside Nano Banana 3 generation steering.
- **`Rook.GhMedia` NLE & capture upgrades** — multi-track NLE timeline cards,
  dynamic pickers, and accurate display-mode viewport capture.

Each model shows its own controls in the panel, and every paid job is quoted before
it runs. Agents get the same models, controls, and quotes through Rook's image and
video tools.

## Status

- Image — **live**
- Video — **live**
- 3D — **roadmap** (see [Hunyuan 3D](/rook-release/modules/hunyuan-3d/))

:::tip[Try it — paste to your agent]
```text
Capture my current Rhino view and render it as a watercolour at dawn with faint
mist. Show me a few variants, and bring the one I pick back into the document.
```
:::

## Related

- [Image Round-Trip](/rook-release/modules/image-round-trip/) — the round-trip in detail
- [Many Providers](/rook-release/modules/multi-provider/) — the models behind it
