---
name: fashion-lookbook
description: Create a fashion lookbook or campaign set with FASHN, with one consistent model wearing every outfit, in one location and light. Use when someone wants a lookbook, a collection shoot, an editorial set, or several outfits photographed on the same AI model from flat lays or product photos.
---

# Fashion lookbook

Shoot a collection as one set: the same model, the same place, the same light, a different outfit in each photo.

## What to ask for

- **A photo of each outfit.** One flat lay can hold a full outfit, including shoes and a bag.
- **A portrait of the model.** Optional, but it keeps the face the same.
- **A photo of the location.** Optional. A short description also works.

One request takes 6 photos in total, so a portrait, a location, and four outfits fit together. Split a larger collection into several requests and send the first look along each time.

## Write the prompt

Have the first look made first, then every other look from it. This keeps the face, room, and light steady.

> Make a lookbook of four full body photos. Image 1 is the model, image 2 is the location, and images 3 to 6 are four outfits, one per look. Make look 1 first. Then make looks 2, 3 and 4, each one directly from look 1, in a different pose, head angle and expression. In every look, use the face from image 1, so the model matches image 1 exactly.

To add a look later, send look 1 and the new outfit:

> Change only her outfit in the first image to the pieces in the second image. Give her a different pose, head angle and expression. Keep her face, hair, the room, light and framing the same.

Always build from look 1, not from the latest look. Small changes add up when each photo is an edit of the one before.

## Make the images

Use the FASHN MCP tools:

1. Call `generate_images` with the `prompt`, the `images`, and an `aspect_ratio` (`2:3` for a lookbook).
2. If it returns a run `id` instead of results, call `get_run` with that `id` until the run ends.
3. Give the user the full-size links.

`images` takes up to 6 public URLs or base64 data URIs (JPEG, PNG, or WebP, max 10 MB each). For a local file, encode it as a data URI, and downscale very large photos to about 1500 px on the long side first.

An image costs 1 FASHN credit at `1k`, 2 at `2k`, and 3 at `3k` or `4k`. Use `1k` for drafts and `2k` for final product photos. Before a large batch, tell the user the total and check `get_credits`.

If the tools aren't available, ask the user to connect the FASHN MCP server, `https://api.fashn.ai/mcp`, in their agent's MCP settings and sign in. That step is theirs. Setup for each agent: https://docs.fashn.ai/getting-started/mcp-server

To call FASHN from code instead, use the `fashn` skill in this repository.

## Check before you deliver

Compare every result with the user's own product photo: each outfit's pieces, colors, and prints. AI can still change small details, so say what looks different instead of calling it done. Then put the looks side by side and check that the face matches. If one drifted, make it again from look 1 with the portrait attached.
