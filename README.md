# 🔮 Free Models Dashboard

A single-file, zero-dependency web dashboard for browsing free AI models from **OpenRouter** and **Nous Portal**. Open `index.html` in any browser — no server, no build step, no installation.

![screenshot](https://img.shields.io/badge/status-active-brightgreen)

## Features

- **Live data** — fetches model lists directly from OpenRouter and Nous Portal APIs
- **Free-first sorting** — free models always appear at the top
- **One-click copy** — copy any model ID to clipboard
- **Hermes integration** — one-click copy the `hermes config set model.default <id>` command
- **Search & filter** — type to search, filter by free/paid, Nous Portal availability
- **Dark theme** — GitHub-style dark UI, easy on the eyes
- **Nous Portal support** — optionally paste your Nous Portal access token to see which models are available there
- **No API key required** — OpenRouter's model list is public
- **Works offline-ish** — load once, data stays until you refresh

## Quick Start

1. Download `index.html`
2. Open it in your browser (Chrome, Safari, Firefox — any modern browser)
3. Click **Refresh** to fetch the latest models
4. (Optional) Click **🔑 Nous Token** and paste your Nous Portal access token to cross-reference

That's it.

## Getting a Nous Portal Token

If you use [Hermes Agent](https://github.com/NousResearch/hermes-agent) with Nous Portal:

```bash
cat ~/.hermes/shared/nous_auth.json | grep access_token
```

Or get one from [portal.nousresearch.com](https://portal.nousresearch.com).

## Why This Exists

OpenRouter has hundreds of models, many of them free. But finding which ones are actually free — and which are also available through Nous Portal — requires checking multiple APIs. This dashboard does it all in one place.

Built for AI agent users who want to:
- Quickly find free models to use
- Switch models in one click (Hermes Agent users)
- Keep track of which free models are available where

## Tech Stack

- **Single HTML file** — everything inline (CSS + JS)
- **Vanilla JavaScript** — no frameworks, no npm, no build tools
- **OpenRouter Public API** — no authentication needed
- **Nous Portal Inference API** — optional OAuth token

## License

MIT — do whatever you want with it.
