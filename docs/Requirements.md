# Requirements — Lumora Social Content Agent

## Accounts / credentials needed

- n8n instance (self-hosted or cloud), v2.18+ recommended
- Google account with Sheets API access (OAuth2 credential in n8n)
- Groq API key (free tier — https://console.groq.com)
- No account needed for Pollinations.ai (public, no-auth image generation API)

## Google Sheet structure

A single sheet named `Content` inside a document (e.g. `Lumora-Content-Calendar`), with these exact column headers in row 1:

| Column | Type | Notes |
|---|---|---|
| ID | Number | Unique row identifier |
| Topic | Text | The content idea, e.g. "Vitamin C Serum morning routine tip" |
| Status | Text | `Pending` / `Posted` |
| Caption | Text | Filled by the workflow |
| Hashtags | Text | Filled by the workflow |
| ImagePrompt | Text | Filled by the workflow |
| ImageURL | Text | Filled by the workflow |
| PostID | Text | Reserved for future publishing-platform integration |
| PostedAt | Text | Filled by the workflow, format `dd/MM/yyyy hh:mm a`, Asia/Dhaka timezone |

See `sample-data/Lumora-Content-Calendar-sample.csv` for a ready-to-import starting point.

## n8n version

Built and tested on n8n v2.18.6. Node behavior — particularly around LangChain `pairedItem` tracking (see Architecture.md) — may differ on other versions.
