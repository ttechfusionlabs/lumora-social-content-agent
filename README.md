# Lumora Social Content Agent

An n8n automation that turns a simple content topic into a ready-to-post social media asset — caption, hashtags, and a matching AI-generated image — with zero manual writing or design work.

Built for **Lumora Skincare**, a fictional D2C skincare brand created for portfolio purposes.

---

## What it does

1. Reads pending content topics from a Google Sheets content calendar
2. For each topic, an LLM (Groq / Llama 3.3 70B) generates a social-media-ready caption, hashtags, and an image prompt
3. The image prompt is sent to Pollinations.ai to generate a matching product/lifestyle image
4. The Google Sheet row is updated with the caption, hashtags, image URL, and a timestamp — status flips to "Posted"

No manual copywriting, no manual image sourcing, no manual scheduling spreadsheet upkeep.

## Why this exists

Small skincare / e-commerce brands post content daily but rarely have a dedicated content team. This agent turns a one-line topic idea into a publish-ready asset in seconds, at effectively zero marginal cost (every tool in the stack is free-tier / card-free).

## Tech stack

| Purpose | Tool |
|---|---|
| Workflow engine | n8n (self-hosted, v2.18.6) |
| Content generation | Groq — `llama-3.3-70b-versatile` |
| Image generation | Pollinations.ai (free, no API key) |
| Data store / content calendar | Google Sheets |

## Architecture

See [`docs/Architecture.md`](docs/Architecture.md) for the full node-by-node breakdown, including a documented bug fix around LangChain nodes breaking `pairedItem` tracking in n8n.

## Setup

1. Import the workflow JSON from `workflow/Portfolio/`
2. Create a Google Sheet using the structure in `sample-data/Lumora-Content-Calendar-sample.csv`
3. Connect your own Google Sheets and Groq credentials
4. Update the Document/Sheet references in the two Google Sheets nodes to point at your sheet
5. Activate the Schedule Trigger (or run manually for testing)

## Notes on production deployment

This portfolio version stops at generating the caption, hashtags, and image, and logging them back to the sheet — the actual publishing step (posting to Instagram/Facebook/etc.) is intentionally left out to keep the demo card-free and dependency-light. In a real client deployment, a publishing step (e.g. via Postiz, Buffer, or a native platform API) would be added right after the image generation step, using the same `ImageURL` and `Caption` fields already being written to the sheet.

## Author

Built by **Ttech Fusion** as part of an ongoing n8n / AI automation portfolio.
