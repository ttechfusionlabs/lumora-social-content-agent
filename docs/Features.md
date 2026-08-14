# Features — Lumora Social Content Agent

- **Content-calendar driven** — reads topics from a Google Sheets calendar rather than hardcoded prompts, so non-technical users can add new content ideas by just adding a row
- **AI-generated caption + hashtags** — brand-voice-aware copywriting per topic via Groq (Llama 3.3 70B)
- **AI-generated matching image** — Pollinations.ai generates a product/lifestyle image from an LLM-written prompt, no manual sourcing or stock photos
- **Batch processing** — processes any number of pending topics in a single run via the Loop node, one at a time
- **Self-healing JSON parsing** — strips markdown code fences and validates required fields before proceeding, so malformed LLM output fails loudly instead of silently corrupting the sheet
- **Full audit trail** — every generated caption, hashtag set, image prompt, image URL, and post timestamp (Bangladesh timezone) is written back to the sheet
- **Zero marginal cost** — every tool in the stack (Groq, Pollinations.ai, Google Sheets) is free-tier / card-free, making this economical to run and resell at low cost
- **Production safeguards** — retry-on-fail (3 attempts, 2s backoff) on external API calls, centralized error handler workflow, deduplication via Status filtering
