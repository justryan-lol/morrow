# Morrow

Morrow is a browser extension for improving prompts across ChatGPT, Claude, Gemini, DeepSeek and Perplexity.

## What it includes

- Prompt analysis with clarity, specificity, efficiency, safety and overall scores.
- One-click optimization with editable original-versus-improved comparison.
- Iterative refinement so you can request another pass without starting over.
- Workspace modes for General, Developer, Study, Creative and Research tasks.
- Prompt templates, saved coaching history and favorites.
- Multiple AI providers, including OpenRouter, plus a local offline rule-based engine.
- Dark and light themes with selectable accent colors.
- Privacy-first defaults: cloud AI stays disabled until you explicitly enable it.

## Install in Zen Browser (Firefox-based)

1. Download or clone this repository.
2. Run `npm install` and then `npm run icons`.
3. Open `about:debugging#/runtime/this-firefox`.
4. Choose **This Firefox** → **Load Temporary Add-on**.
5. Select `manifest.firefox.json` from the repository folder.
6. Open a supported AI chat site. The Morrow floating button appears near the prompt box.

Temporary add-ons are removed when the browser restarts. Load the add-on again after restarting.

## Configure AI

Open the extension's settings, choose a provider, add your own API key, and explicitly enable cloud AI. For OpenRouter, choose **OpenRouter** and enter the model ID you want to use. Never share your API key.

The built-in rule-based optimizer works without an API key. Cloud providers may have their own usage limits and costs.

## Development

```powershell
npm install
npm run icons
npm run verify
```

Build output is generated in `dist`. For Firefox, load the generated Firefox manifest as described above.

## Notes

Morrow stores settings, prompt history and templates in browser-local extension storage. The cloud provider only receives prompt content when cloud AI is enabled and a cloud provider is selected.
