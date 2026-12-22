---
name: ghost-mannequin
description: Make ghost mannequin photos, packshots, flat lays, and white-background product shots of clothing with FASHN. Use when someone wants the invisible mannequin effect, needs to remove a model or mannequin from a clothing photo, or needs clean product-only images for a catalog, marketplace, or product page.
---

# Ghost mannequin and packshots

Turn any photo of a garment into a clean, product-only photo. The source can be a hanger shot, a mannequin, a phone photo on the floor, or a photo of someone wearing it.

## Styles

| Style | Good for |
|---|---|
| Ghost mannequin | Product pages: shows the shape as if worn |
| Flat lay | Casual pieces, social posts, details and graphics |
| On a hanger | A consistent rack look |
| Floating or on a surface | Hero images, shoes, and bags |

Suggest ghost mannequin for clothing and a plain packshot for shoes and bags, unless the user says otherwise.

## Write the prompt

Name the style, the background, and the views. If the photo shows several pieces, name the one you want.

- "Make two separate ghost mannequin photos of this dress on a white background: one of the front and one of the back."
- "Make a flat lay of this set, front and back side by side, on a white floor."
- "Make a packshot of the bag in the first image, alone on a plain white background with a soft studio shadow."
- "Float the sneaker on a light grey background with a soft shadow."

Ask for "separate" photos when each view needs its own file; "front and back" alone can come back as one combined picture. For a back view, include a photo of the back. For a whole catalog, reuse one finished packshot as a style reference and keep the prompt the same, so every product looks like the same shoot.

## Make the images

Use the FASHN MCP tools:

1. Call `generate_images` with the `prompt`, the `images`, and an `aspect_ratio` (`1:1` for marketplaces, `4:5` or `3:4` for product pages).
2. If it returns a run `id` instead of results, call `get_run` with that `id` until the run ends.
3. Give the user the full-size links.

`images` takes up to 6 public URLs or base64 data URIs (JPEG, PNG, or WebP, max 10 MB each). For a local file, encode it as a data URI, and downscale very large photos to about 1500 px on the long side first.

An image costs 1 FASHN credit at `1k`, 2 at `2k`, and 3 at `3k` or `4k`. Use `1k` for drafts and `2k` for final product photos. Before a large batch, tell the user the total and check `get_credits`.

If the tools aren't available, ask the user to connect the FASHN MCP server, `https://api.fashn.ai/mcp`, in their agent's MCP settings and sign in. That step is theirs. Setup for each agent: https://docs.fashn.ai/getting-started/mcp-server

To call FASHN from code instead, use the `fashn` skill in this repository.

## Check before you deliver

Compare every result with the user's own product photo: color, print, neckline, sleeve length, hem, and labels. AI can still change small details, so say what looks different instead of calling it done. If the user needs a marketplace image, check that marketplace's own rules for background and framing.
