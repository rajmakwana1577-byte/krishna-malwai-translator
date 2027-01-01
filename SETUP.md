# अपणी बोली
The static app works with a small set of offline examples and a ChatGPT handoff for arbitrary text. Direct AI translation requires a separately deployed backend. No provider key belongs in this repository.

## Optional AI backend
Deploy backend/worker.js as a Cloudflare Worker. Configure MODEL_BASE_URL (an OpenAI-compatible API base ending in /v1), MODEL_NAME and ALLOWED_ORIGIN=https://rajmakwana1577-byte.github.io. Set MODEL_API_KEY and a strong unique APP_TOKEN as Worker secrets. Configure provider spending limits and rate limits. The app sends text to the configured backend only when Translate is pressed. Enter the HTTPS Worker URL and APP_TOKEN in app settings; the token is held in memory only and must be entered again after reload. Never commit secrets. Check provider pricing and privacy before use.

## GitHub Pages
Settings > Pages > Deploy from a branch > main > / (root). Open the resulting Pages URL. Android Chrome menu > Add to Home screen or Install app if offered. History is opt-in and local. Offline mode supports only exact predefined examples. No AI provider has been configured by default.
