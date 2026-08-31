# Brokkr Forge Studio — Design & Assets

Design source of truth for **Brokkr Forge Studio** (Ásvættir Labs).  
The Electron app lives in a separate repo; this repo holds brand, splash specs, Image studio prompts, and UI reference.

## Structure

| Folder | Purpose |
|--------|---------|
| `brand/` | Colors, typography, logo usage |
| `splash/` | Startup splash spec + reference |
| `image-studio/prompts/` | Scene icon & app icon prompt templates |
| `ui-reference/` | Workbench layout notes |
| `docs/` | Integration with the Studio app repo |

## Brand (quick reference)

- **App name text:** terminal green `#3dff8a`
- **Ásvættir Labs / bindrune:** metallic silver gradient
- **Chrome:** void `#0b0b0c`, panel `#121316`, gold accent `#ffb800`
- **UI font:** Cascadia Code · **Display:** Palatino / Book Antiqua

## Image studio pipeline (Studio app)

Auto order: **Pollinations Flux** (legacy CDN fallback) → Gemini → GPT-Image-2 → procedural.

Do **not** commit API keys. Configure in Studio: Forge → Image studio.

## Link in ORA / AUREM

Connect this repo as:

```
YOUR_GITHUB_USER/brokkr-forge-studio-design
```

## License

MIT · Ásvættir Labs
