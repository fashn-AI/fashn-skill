---
name: ai-fashion-model
description: Create a realistic AI fashion model for a clothing brand with FASHN, or keep the same model across photos. Use when someone wants an AI model generator for clothing, a virtual model described by age, ethnicity, hair, or body type, a different model in an existing fashion photo, or a consistent face for a brand.
---

# AI fashion model

Create a person who doesn't exist to wear a brand's clothes, then use the same person in every photo.

## Create a model

Five details do most of the work: gender, ethnicity, age, hair, and body type. Say the framing too, such as a portrait from the chest up or full body, or FASHN picks one. Add the outfit and background if the user has a preference. Plain basics make a good starting point.

- "Create a model. She is an East Asian woman in her early twenties with a bob hairstyle and a slim build. Portrait from the chest up, plain light gray background."
- "Create a full-body catalog photo of a model wearing a plain white T-shirt and straight-leg jeans, standing front-facing against a clean light-gray background with even lighting."
- "Create four different models for a streetwear campaign, each in a full-body shot against a plain studio background."

Offer a few options, let the user pick one, and save the link. That image is the brand's model from now on.

## Keep the same model

Send the chosen image as image 1 in every request and refer to it:

- "Put the dress from the second image on the model in the first image."
- "The same model as in the first image, seen from the side, full body, same studio."

## Change the model in a photo

- "Swap the model in the first image with the woman in the second image. Keep the outfit, pose and background."

If a photo shows a real person, use it only when they agreed to it. Don't create a model meant to look like a celebrity or anyone else who hasn't.

## Make the images

Use the FASHN MCP tools:

1. Call `generate_images` with the `prompt`, the `images`, and an `aspect_ratio` (`2:3` for full body, `4:5` for a portrait).
2. If it returns a run `id` instead of results, call `get_run` with that `id` until the run ends.
3. Give the user the full-size links.

`images` takes up to 6 public URLs or base64 data URIs (JPEG, PNG, or WebP, max 10 MB each). For a local file, encode it as a data URI, and downscale very large photos to about 1500 px on the long side first.

An image costs 1 FASHN credit at `1k`, 2 at `2k`, and 3 at `3k` or `4k`. Use `1k` for drafts and `2k` for final product photos. Before a large batch, tell the user the total and check `get_credits`.

If the tools aren't available, ask the user to connect the FASHN MCP server, `https://api.fashn.ai/mcp`, in their agent's MCP settings and sign in. That step is theirs. Setup for each agent: https://docs.fashn.ai/getting-started/mcp-server

To call FASHN from code instead, use the `fashn` skill in this repository.

## Check before you deliver

Compare every result with the user's own product photo: that the face, age, and body match what the user asked for, and that hands and hair look natural. AI can still change small details, so say what looks different instead of calling it done. When several photos should show the same person, compare the faces side by side.
