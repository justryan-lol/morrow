# Morrow

Morrow is a browser extension for improving prompts across ChatGPT, Claude, Gemini, DeepSeek and Perplexity.

## Features

- Prompt analysis with clarity, specificity, efficiency, safety and overall scores.
- One-click optimization with editable original-versus-improved comparison.
- Iterative refinement for follow-up instructions.
- Workspace modes: General, Developer, Study, Creative and Research.
- Prompt templates, saved coaching history and favorites.
- OpenAI, Anthropic, Gemini, OpenRouter and local Ollama support.
- Offline rule-based optimization and privacy-first cloud opt-in.
- Dark and light themes with selectable accent colors.

## Install in Zen Browser (Firefox-based)

1. Download or clone this repository.
2. In PowerShell, run `npm install` and `npm run icons`.
3. Build the Firefox package with `npm run build:firefox`.
4. Open `about:debugging#/runtime/this-firefox`.
5. Choose **This Firefox** → **Load Temporary Add-on**.
6. Select `dist/manifest.json`.
7. Open a supported AI chat site. The Morrow button appears near the prompt box.

Temporary add-ons are removed when Zen restarts. Load the add-on again after restarting.

## Configure AI

Open Morrow settings, choose a provider, add your own API key, and explicitly enable cloud AI. For OpenRouter, choose **OpenRouter** and enter the model ID you want to use. Never share your API key.

The built-in rule-based optimizer works without an API key. Cloud providers may have their own usage limits and costs.

## Development

```powershell
npm install
npm run icons
npm run verify
npm run build:firefox
```

The generated extension is in `dist/`.

## Privacy

Settings, prompt history and templates are stored in browser-local extension storage. Prompt content is sent to a cloud provider only when cloud AI is enabled and a cloud provider is selected.
