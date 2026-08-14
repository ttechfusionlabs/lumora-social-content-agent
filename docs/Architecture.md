# Architecture — Lumora Social Content Agent

## Flow diagram (textual)

```
Trigger (Schedule / Manual)
        │
        ▼
Read Pending Content Rows      (Google Sheets — Get Row(s), filter Status = Pending)
        │
        ▼
Loop - Process Each Topic      (Split in Batches, size 1)
        │
        ├────────────────────────────┐
        ▼                            │
Generate Caption & Image Prompt      │   (loop output, second branch)
(Basic LLM Chain + Groq Chat Model)  │
        │                            │
        ▼                            ▼
        Merge → Parse & Validate LLM Output   (Combine, by Position)
        │
        ▼
Parse & Validate LLM Output    (Code node — JSON.parse + field validation)
        │
        ▼
Generate Image - Pollinations  (HTTP Request — GET, Response Format: File)
        │
        ▼
Update Content Row - Posted    (Google Sheets — Update Row, Manual Mapping)
        │
        ▼
   (loop continues until all Pending rows are processed)
```

## Node-by-node

| Node | Type | Purpose |
|---|---|---|
| Trigger | Schedule Trigger / Manual Trigger | Kicks off a content run |
| Read Pending Content Rows | Google Sheets — Get Row(s) | Pulls all rows where `Status = Pending` |
| Loop - Process Each Topic | Split in Batches (size 1) | Processes one topic at a time |
| Generate Caption & Image Prompt | Basic LLM Chain + Groq Chat Model | Generates caption, hashtags, and an image prompt as JSON |
| Merge → Parse & Validate LLM Output | Merge (Combine, by Position) | Re-attaches the original row's ID/Topic to the LLM output — see bug note below |
| Parse & Validate LLM Output | Code (JavaScript) | Parses the LLM's JSON string, strips markdown fences, validates required fields |
| Generate Image - Pollinations | HTTP Request (GET) | Calls Pollinations.ai with the URL-encoded image prompt to generate an image |
| Update Content Row - Posted | Google Sheets — Update Row (Manual Mapping) | Writes caption, hashtags, image URL, and timestamp back to the sheet; flips Status to Posted |

## Key design decisions

**Why Basic LLM Chain, not AI Agent.** This workflow is a single-purpose generation task — topic in, caption/hashtags/image-prompt out. There's no tool orchestration or multi-step reasoning for the model to perform (the sequence of API calls is fixed and designed directly in n8n, not decided by the LLM). AI Agent is reserved for workflows where the model itself needs to choose which tool to call and when — for example, an order-processing agent that decides whether to check inventory, create an order, or escalate to a human. Adding an Agent loop here would only add latency and an extra failure point without any functional benefit.

**Why no Structured Output Parser.** Groq's function-calling / structured-output support is inconsistent in n8n's LangChain integration. Instead, the LLM prompt explicitly instructs "return ONLY the raw JSON object," and a downstream Code node handles `JSON.parse()`, strips any markdown code fences, and validates the required fields — a more reliable pattern for this model.

**Why the image URL is reconstructed, not extracted from the response.** The Pollinations HTTP Request node uses **Response Format: File**, which returns binary image data, not JSON — there's no `url` field in the response to read. Since the request URL is deterministic (it's built directly from the prompt), the same URL is simply reconstructed for storage:

```
{{ 'https://image.pollinations.ai/prompt/' + encodeURIComponent($json.ImagePrompt) }}
```

## Bug: LangChain nodes break `pairedItem` tracking

**Symptom:** After the "Generate Caption & Image Prompt" (Basic LLM Chain) node, every attempted method of referencing the original loop item's data — `$('Loop - Process Each Topic').item`, `.itemMatching($itemIndex)`, and `.all()[$itemIndex]` — returned the LLM node's own output instead of the original row's `ID` and `Topic`.

**Root cause:** In this n8n version, the Basic LLM Chain (LangChain) node does not reliably preserve `pairedItem` metadata, so any reference relying on that chain resolves incorrectly downstream.

**Fix:** A **Merge node** (Mode: Combine, Combine By: Position) was inserted directly after the LLM node, with:
- Input 1 ← Generate Caption & Image Prompt (LLM output)
- Input 2 ← Loop - Process Each Topic (original row data, wired directly from the same loop output)

This reunites the LLM's output with the original row's `ID`/`Topic` by position rather than by broken pairedItem metadata, and downstream nodes can then safely reference `$json.ID` / `$json.Topic` directly.

## Bug: Google Sheets "Map Automatically" column-mapping cache

**Symptom:** The Update Row node repeatedly created a duplicate `ImageURL` column instead of writing into the existing one, even after the sheet header was manually retyped.

**Root cause:** The node's cached column mapping (from "Map Automatically" mode) held a stale/mismatched reference to the column name, unrelated to the actual current header text in the sheet.

**Fix:** Switched the node to **"Map Each Column Manually"**, selecting each target column directly from the dropdown (not by typing/matching text). This mode uses the column's internal reference rather than a live name-match, which eliminates the caching issue entirely.
