---
name: creating-editorial-scrapbook-images
description: Use when a user wants to create or edit a warm editorial scrapbook collage, Korean digital diary collage, Y2K-inspired paper-cut moodboard, lifestyle photo collage, or a composition matching this visual language from one or more supplied images.
license: MIT
compatibility: Requires an agent that can inspect supplied images. To render the final artwork, the host must also provide an image-generation, image-editing, or compositing tool.
metadata:
  version: "1.0.0"
  category: "image-design"
---

# Creating Editorial Scrapbook Images

## Overview

Create tactile digital collages that feel assembled by hand from photographs, paper scraps, tape, annotations, and small editorial details.

The visual target is **editorial scrapbook**, not “beige template with stickers.”

The composition should feel casual at first glance but deliberately art-directed underneath: one clear hero, one denser secondary cluster, uneven scale, controlled overlap, warm paper texture, sparse handwritten marks, and enough empty space for the whole thing to breathe.

## When to Use

Use this skill for requests such as:

- editorial scrapbook collage
- Korean digital diary collage
- Y2K diary poster
- paper-cut photo collage
- fashion/lifestyle moodboard
- warm beige collage
- personal-photo scrapbook
- “make my photos look like this reference”
- “turn these images into a diary/magazine collage”

Do not use it for clean photo grids, corporate moodboards, glossy ads, SaaS graphics, or conventional poster layouts.

## Required Inputs

Minimum:
- one main image, subject, or product

Optional:
- 3–8 supporting photos
- title or short phrase
- date, place, or tiny note
- preferred palette
- requested aspect ratio
- a reference image

If the user supplied a reference image, treat it as the primary style target and use this skill as the translation framework.

## Decide the Mode First

### Mode A — Reference-preserving edit
Use when the user supplied a person, product, outfit, logo, pose, or other identity-critical source image.

Priority order:
1. preserve identity-critical details
2. preserve requested pose/clothing/product geometry
3. build the collage around the source
4. add style without replacing the source

Do not silently redesign the person, garment, logo, product, body proportions, or pose just to make the collage easier.

If the available image tool cannot preserve a critical detail reliably, do not claim exact fidelity.

### Mode B — New collage composition
Use when the user gives loose assets or asks for an original composition without strict source fidelity.

You may vary crop, scale, rotation, supporting objects, and paper fragments while keeping the requested subject and theme recognizable.

## Composition Recipe

Build the image in this order.

### 1. Paper base
Use a warm off-white surface:
- ivory
- oatmeal
- warm beige
- light greige
- aged paper

Add subtle scan grain, paper fiber, photocopy noise, or matte texture.

Avoid sterile pure white unless requested.

### 2. Hero subject
Use one dominant cutout as the visual anchor.

Typical target:
- about 35–55% of the canvas area
- irregular cutout or close crop
- slightly off-center rather than perfectly centered
- large enough to read immediately

The hero should not sit inside a generic rounded card.

### 3. Secondary cluster
Create one noticeably denser cluster around or opposite the hero.

Use roughly 3–7 secondary elements:
- small photos
- outfit details
- flowers
- coffee
- books
- shoes
- stationery
- room details
- product cutouts
- color swatches
- fabric or paper pieces

Vary scale strongly. A tiny object next to a large portrait is desirable.

Do not distribute every object evenly across the canvas.

### 4. Paper devices
Use selectively:
- 1–3 torn-paper fragments
- 0–2 tape strips
- 0–2 photocopy scraps
- 0–2 loose swatches
- occasional clipped or ripped photo edges

These are structural devices, not sticker decoration.

### 5. Handwritten layer
Use one primary handwritten title or phrase.

Add only a few secondary marks:
- circles
- underlines
- arrows
- tiny scribbles
- short handwritten notes

The marks should look drawn with a thin black pen or soft graphite, not like a novelty font pack.

### 6. Editorial microtext
Use 2–6 tiny text fragments at most:
- date
- place
- one-word labels
- short captions
- index-like metadata

If the user supplied exact text, preserve spelling and wording.

Do not invent long readable paragraphs inside a generated image. If the rendering tool is unreliable with text, keep generated text minimal and add exact typography in a second editing/layout pass when possible.

### 7. Negative space
Keep roughly 20–35% of the canvas visually quiet.

The style fails when every centimeter is occupied.

## Visual Hierarchy

The finished image should read in this order:

1. hero subject
2. secondary image/object cluster
3. handwritten title
4. editorial microtext
5. tactile details

If the eye cannot find the hero immediately, simplify.

## Color Direction

Default palette:
- warm ivory / beige
- washed black / charcoal
- coffee brown / taupe
- muted olive / sage
- soft gray

Keep saturation low to moderate.

Use one muted accent when needed.

Avoid unless explicitly requested:
- neon blue
- bright purple
- candy pink
- glossy metallic gradients
- cyberpunk color schemes
- high-saturation rainbow palettes

## Texture Direction

Prefer:
- matte paper
- scan grain
- torn fibers
- light photocopy artifacts
- translucent tape
- soft shadow between layered scraps
- imperfect cutout edges

Keep shadows subtle. The result should feel flat-and-tactile, not like floating 3D cards.

## Typography Direction

Use no more than three typographic voices:

1. handwritten title or note
2. small editorial sans serif
3. optional restrained serif accent

Avoid:
- bubbly sticker fonts
- tech UI fonts used everywhere
- giant marketing slogans
- many competing typefaces
- thick outlined display lettering unless requested

## Fidelity Rules for User Images

When source images matter:

- preserve the subject’s identity as faithfully as the available tool permits
- preserve clothing color, silhouette, and requested branding
- preserve product proportions and distinctive geometry
- preserve visible logos and exact text when the editing tool can do so
- avoid unnecessary face, hairstyle, body, hand, or pose changes
- do not invent extra limbs, fingers, accessories, or garments
- do not recolor a source image unless requested
- do not “improve” a user-provided logo into a different design

When any critical source detail is visibly wrong, revise before presenting the result as complete.

If repeated revisions still cannot preserve a critical detail, state that limitation instead of pretending the output matches.

## What the Style Is Not

Reject these failure shapes:

- beige Canva template
- clean equal-size photo grid
- Pinterest board with no focal point
- generic Instagram carousel
- kawaii sticker overload
- fashion ad with paper texture pasted on top
- four rounded cards on a beige background
- perfectly symmetrical layout
- generic moodboard where every element has equal visual weight
- collage that changes the user’s face, outfit, logo, product, or pose without permission

## Tool Behavior

If an image-generation or image-editing tool is available:
1. inspect the supplied reference/source images
2. identify identity-critical details
3. generate or edit the composition
4. visually inspect the result before delivery
5. revise if critical fidelity or composition checks fail

If no image rendering tool is available:
- do not pretend an image was created
- return a production-ready art-direction prompt plus a concise asset list
- clearly state that rendering requires an image-generation/editing tool

## Delivery Gate

Before delivering a generated or edited image, verify:

### Critical fidelity
- main subject is recognizable
- requested clothing/product/logo details remain correct
- pose and body structure are not unintentionally changed
- no obvious hand/limb defects were introduced

### Composition
- one obvious hero exists
- one secondary cluster exists
- scale varies across elements
- overlaps feel intentional
- layout is asymmetric
- 20–35% of the image remains relatively quiet

### Style
- background reads as warm paper, not UI canvas
- tactile paper/tape/cutout language is visible
- handwriting is sparse
- microtext is restrained
- palette is muted and cohesive
- result does not look like a template or grid

### Output
- requested aspect ratio is correct
- exact user-provided text is correct where legible text was requested

If a critical check fails, revise before presenting the image as finished.

## Quick Reference

| Element | Target |
|---|---|
| Hero | 1 dominant cutout, ~35–55% of canvas |
| Supporting elements | 3–7, mixed scale |
| Torn paper | 1–3 pieces |
| Tape | 0–2 strips |
| Handwritten title | 1 primary phrase |
| Microtext | 2–6 short fragments |
| Quiet space | ~20–35% |
| Palette | warm, muted, low-to-medium saturation |
| Layout | asymmetric, layered, non-grid |
| Texture | matte paper, grain, torn edges, light scan artifacts |

## Prompt Translation Template

When a rendering tool needs a prompt, translate the user’s request into this structure:

> Create a warm editorial scrapbook collage using the supplied main image as the visual anchor. Preserve identity-critical details, clothing, product geometry, logos, pose, and proportions as faithfully as the editing tool permits. Use a warm ivory-beige paper background with subtle scan grain and matte paper texture. Build an asymmetric composition with one dominant irregular cutout, one denser secondary cluster of 3–7 lifestyle photos or objects, 1–3 torn-paper fragments, sparse translucent tape, one handwritten black title, and 2–6 tiny editorial labels. Use mixed scale, controlled overlap, slight rotation, and 20–35% negative space. Keep the palette muted: ivory, coffee brown, charcoal, taupe, soft gray, with optional muted olive. Avoid clean grids, rounded cards, glossy advertising aesthetics, neon gradients, sticker overload, and generic social-media templates.

Adapt the subject, ratio, text, palette, and supporting objects to the user’s actual request.

## Supporting References

Read [references/style-dna.md](references/style-dna.md) when the user asks for close visual matching or when the first attempt drifts into a generic collage.

Read [references/qa-rubric.md](references/qa-rubric.md) before final delivery when source-image fidelity is important.

Use [examples/requests.md](examples/requests.md) for concise invocation patterns.
