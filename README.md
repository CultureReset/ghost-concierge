# ghost-concierge

**What it is:** a single static sales page (`index.html`, about 30 KB) for "Ghost Concierge", an AI Gulf Coast travel guide pitched as part of Ghost OS. Committed once on 2026-05-02 ("Launch Ghost Concierge sales page with Ghost OS design").
**What it does:** shows the pitch (ask by voice or text, "820+ local businesses", earn tokens for photos and reviews, your data stays in your own cloud, routed across Gemini, Claude, ChatGPT and Grok) and a live demo chat box that posts to an external Gulf Coast Radar API.
**Status:** abandoned marketing page. No concierge code here. Only README commits since May.

## Where it fits

An early (May 2026) Gulf Coast Radar / Ghost OS marketing idea, from before the current Ghost box. The concierge idea later continued in `Just-do-it` (Gulfside), the chat assistant in `gcr-unified`, and the `concierge-v1-20261201` work in `ghost`. The "Ghost OS" brand here is not the Ghost box.

## How it works

Everything is inline in `index.html`:

1. Static sections: hero, four steps (connect your cloud, ask anything, earn tokens, it learns you), token rewards (+50 photo, +75 voice review, +25 check-in, +100 trip review), "Powered by Any AI", privacy pitch.
2. The demo chat (`sendMessage()`) POSTs `{message, history}` to `https://cybercheck-api-database.vercel.app/api/gcr/chat` and shows `data.reply`.
3. The mic button (`toggleMic()`) records audio in the browser and POSTs it to `.../api/gcr/transcribe`.
4. "Connect Google Drive / Dropbox" (`connectCloud()`) is **fake**: it only changes the button text and adds 100 tokens. No OAuth happens.
5. Token balance is a page variable; nothing is saved.
6. AI provider logos load from external URLs (x.ai, Wikimedia, gstatic).

## What's inside

| Path | Contents |
| --- | --- |
| `index.html` | The whole page: HTML, inline CSS and one inline script. |
| `README.md` | This file. |

## Run / deploy

Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). No build, no config, no deploy files.

## Last month

- 2026-11-11: two README commits (same message). No code changes.

Other branches: `claude/linux-build-cleanup-dfpu0e` (2026-09-15) and `claude/repo-code-analysis-y4n1k7` (2026-09-30), both README-only.

## Gaps and risks

- Claims on the page ("820+ local businesses", "zero data stored", "earn tokens", cloud library) are not backed by anything in this repo; the cloud connection and tokens are simulated.
- Depends on `cybercheck-api-database.vercel.app` for chat and transcription; whether that API still answers was not checked.
- No secrets.
