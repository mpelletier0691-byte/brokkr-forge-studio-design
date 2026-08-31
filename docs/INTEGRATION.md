# Integrating this repo with Brokkr Forge Studio

## 1. Add as a workspace root (local)

In Studio: **Projects → Add entire folder** → select this repo clone.

Agents can read prompts and brand docs from the tree.

## 2. Sync into the app repo (optional)

| From this repo | To BrokkrForgeStudio |
|----------------|----------------------|
| `brand/tokens.css` | reference for `src/renderer/src/styles/global.css` |
| `image-studio/prompts/*` | agent context / copy into chat |
| Logo PNGs in `brand/` | `src/renderer/src/assets/brand/` + `resources/splash/assets/` |

## 3. Connect in ORA / AUREM Client Projects

Step 1 — **Which GitHub repo?**

```
YOUR_GITHUB_USER/brokkr-forge-studio-design
```

Ensure the GitHub App can access the repo (Settings → Applications → ORA/AUREM).

## 4. Secrets

Never commit keys. Studio reads from:

- AppData `settings.json` (Image studio fields)
- Local gitignored `src/main/studio-secrets.local.ts` in the app repo
