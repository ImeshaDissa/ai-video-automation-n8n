# AI Video Automation (n8n)

Automated YouTube Shorts idea and approval pipeline for a horror channel.

<img width="912" height="718" alt="image" src="https://github.com/user-attachments/assets/5c4a1b6d-d397-4563-a4d3-8eaa168fb67e" />

## Note:
The Veo video generation step uses an HTTP Request node placed in parallel after approval and left disconnected in the demo—this avoids paid API billing during testing and keeps the Sheets status update decoupled from video generation.

## How it works
1. Reads existing ideas from Google Sheets
2. Gemini generates a new idea as structured JSON
3. Code node parses and validates the JSON
4. Checks for duplicates against existing titles and regenerates if needed
5. Saves the idea to Sheets with status `pending`
6. Sends a Telegram approval message (**Approve** / **Reject**)
7. Updates the Sheets status to `Approved` or `Rejected`
8. Approved ideas flow into Veo video generation, Google Drive storage, and YouTube upload

## Tech Stack
- n8n
- Google Gemini API (Veo)
- Google Sheets
- Telegram Bot API
- Google Drive
- YouTube Data API

## Note
Video generation and upload nodes are disabled in the demo to avoid Veo API billing. Enable them with a paid Gemini API project to run end-to-end.

## Setup
Import `workflow.json` into n8n and reconnect your own credentials for Gemini, Sheets, Telegram, Drive, and YouTube.
