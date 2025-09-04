# Electron + Svelte 

Minimal starter template for building desktop apps with Electron and Svelte, powered by Vite.

## Features

- Electron main + secure preload (context isolation)
- Svelte renderer via Vite (HMR in dev)
- Simple IPC example (`ping` → `pong`)
- Clean dev/build/start scripts

## Scripts

- `npm run dev` – Runs Vite (renderer) and Electron (main) together
- `npm run build` – Builds the Svelte renderer to `dist/`
- `npm start` – Starts Electron loading the built `dist/` files

## Getting Started

1. Install deps: `npm install`
2. Dev mode: `npm run dev`
   - Vite serves the UI at `http://localhost:5173`
   - Electron starts after Vite is ready
3. Production preview:
   - Build assets: `npm run build`
   - Start Electron: `npm start`

## Project Structure

```
.
├── electron/
│   ├── main.js        # Electron entry point
│   └── preload.js     # Secure bridge to renderer
├── src/
|   ├── assets         # Static assets
│   └── css            # CSS files
│   ├── App.svelte     # Svelte root component
│   └── main.js        # Svelte mount
├── index.html         # Vite HTML entry
├── vite.config.mjs    # Vite + Svelte plugin config
├── package.json       # Scripts and deps
└── .gitignore
```

## Notes

- The `preload.js` exposes a minimal API (`window.api`) to the renderer.
- Avoid `nodeIntegration` in renderer; use the preload for IPC and safe APIs.
- Packaging (installers) isn’t included; you can add `electron-builder` later if needed.

