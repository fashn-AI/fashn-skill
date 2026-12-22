---
name: virtual-try-on
description: Virtual try-on for clothing with FASHN. Dress the person in a photo in a different garment and keep their face, pose, and background. Use when someone wants to try clothes on a person or model photo, change an outfit in a photo, show one model in several products, or add a try-on feature to a store or app.
---

# Virtual try-on

Put a garment from one photo on the person in another photo. The face, pose, light, and background stay the same.

## What to ask for

- **A photo of the person**, sharp, with the face large enough to see. A tiny face comes back looking like someone else.
- **A photo of each garment**, front at least. Add the back if the person is turned away.

If the photo shows a real person, it must be the user or someone who agreed to it.

## Write the prompt

Put the person first and refer to the photos by position.

- "Put the jacket from the second image on the person in the first image."
- "Put this set on her."
- "Put the dress and the shoes from images 2 and 3 on the model in image 1."
- "Put each garment from images 2 to 4 on the model from image 1, one image per garment."

Say how it is worn when it matters: buttoned, tucked in, sleeves rolled.

## Try-on or a new photo?

- **Keep this exact photo and change the clothes:** virtual try-on, this skill.
- **A new photo of someone wearing the product:** use `fashion-product-photography`.
- **A "try it on" button for shoppers in a store or app:** that needs code. Use the `fashn` skill, which covers the API and the try-on endpoint for real-time use.

## Make the images

Use the FASHN MCP tools:

1. Call `generate_images` with the `prompt`, the `images`, and an `aspect_ratio` (omit it to keep the frame of the person's photo).
2. If it returns a run `id` instead of results, call `get_run` with that `id` until the run ends.
3. Give the user the full-size links.

`images` takes up to 6 public URLs or base64 data URIs (JPEG, PNG, or WebP, max 10 MB each). For a local file, encode it as a data URI, and downscale very large photos to about 1500 px on the long side first.

An image costs 1 FASHN credit at `1k`, 2 at `2k`, and 3 at `3k` or `4k`. Use `1k` for drafts and `2k` for final product photos. Before a large batch, tell the user the total and check `get_credits`.

If the tools aren't available, ask the user to connect the FASHN MCP server, `https://api.fashn.ai/mcp`, in their agent's MCP settings and sign in. That step is theirs. Setup for each agent: https://docs.fashn.ai/getting-started/mcp-server

To call FASHN from code instead, use the `fashn` skill in this repository.

## Check before you deliver

Compare every result with the user's own product photo: the garment's color, print, logo, and length, and that the face, pose, and background didn't change. AI can still change small details, so say what looks different instead of calling it done. If the face changed, ask for a larger photo of the person.
