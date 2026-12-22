---
name: fashion-product-photography
description: Turn clothing photos into on-model product photos for online stores with FASHN. Use when someone wants product photography for apparel, shoes, bags, or accessories, wants to put clothes on a model, or has flat-lay, hanger, mannequin, or ghost mannequin photos and needs front, side, and back shots for a product page, marketplace, ad, or campaign.
---

# Fashion product photography

Turn photos of a garment into photos of a person wearing it.

## What to ask for

- **Product photos.** The front and the back at full size. With only a front photo, the back has to be guessed and often comes out wrong. On a person is best, then a mannequin, then a flat lay or hanger.
- **A close-up** of any small detail that matters, such as a logo or stitching.
- **Who wears it and where.** Optional. Without it, FASHN creates a model on its own.

Don't ask more than you need. If the user gave a photo and a goal, start.

## Write the prompt

Say who wears it, the framing, the background, and how many images. Refer to photos by position. FASHN doesn't ask questions back; it guesses what you leave out.

- "Put this on a model for my product page: front, side and back, on a white background."
- "Put this blazer on a model, buttoned. Full body photo."
- "Create a full-body campaign photo of a model wearing this jacket with black trousers, walking through a modern city setting."
- "Put each garment from images 2 to 4 on the model from image 1, one image per garment. Full body, front view, plain light gray studio background, the same pose and lighting in every image."

Skip words like "4K" or "ultra realistic", and don't ask it to preserve details. Neither improves the result.

## Make the images

Use the FASHN MCP tools:

1. Call `generate_images` with the `prompt`, the `images`, and an `aspect_ratio` (`2:3` for full-body product pages, `1:1` for marketplaces, `4:5` for social feeds).
2. If it returns a run `id` instead of results, call `get_run` with that `id` until the run ends.
3. Give the user the full-size links.

`images` takes up to 6 public URLs or base64 data URIs (JPEG, PNG, or WebP, max 10 MB each). For a local file, encode it as a data URI, and downscale very large photos to about 1500 px on the long side first.

An image costs 1 FASHN credit at `1k`, 2 at `2k`, and 3 at `3k` or `4k`. Use `1k` for drafts and `2k` for final product photos. Before a large batch, tell the user the total and check `get_credits`.

If the tools aren't available, ask the user to connect the FASHN MCP server, `https://api.fashn.ai/mcp`, in their agent's MCP settings and sign in. That step is theirs. Setup for each agent: https://docs.fashn.ai/getting-started/mcp-server

To call FASHN from code instead, use the `fashn` skill in this repository.

## Check before you deliver

Compare every result with the user's own product photo: color, print, logo, buttons, length, and the back. AI can still change small details, so say what looks different instead of calling it done. If the back or a detail is wrong, ask for a photo of that part and run it again from the original photos.
