# AI Resource Directory (ResourceHub AI)

A Manifest V3 browser extension that serves as a searchable directory of AI resource platforms and interactive AI models, with options page, offline support and accessibility features.

## Install and run

```bash
npm ci
npm run dev      # Vite dev server
npm run build    # outputs to dist/
npm test         # vitest (30 tests)
npm run lint
```

To load the extension: build, open `chrome://extensions`, enable Developer mode, choose "Load unpacked" and select the project/`dist` folder per your setup.

## Project structure

- `manifest.json`, `popup.html`, `options.html`, `offline.html`: extension entry points
- `script.js`, `options.js`, `serviceWorker.js`, `utils.js`, `toast.js`: runtime scripts
- `src/`: TypeScript sources (config, core, services)
- `__tests__/`: vitest suites
- `docs/`: generated JSDoc

## License

MIT, see [LICENSE](LICENSE).
