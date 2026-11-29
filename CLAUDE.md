# Sound Visualizer

3D lighting visualizer that reads a SoundSwitch rig and plays its show live over Art-Net.
Electron + React + three.js + TypeScript, plus a web version on Cloudflare. GitHub: itsadrenaline/sound-visualizer.
This is the current project; ../lighting-visualizer is an old copy.

- Run: `npm install`, `npm run setup` (first time), `npm run dev`. Web: `npm run dev:web`, deploy `npm run deploy:cloudflare`.
- Check: `npm run check` (types + tests). Mac release: `npm run dist:mac`. See RELEASING.md and WEB.md.
- Layout: src/main, src/preload, src/renderer, src/shared, src/worker (Cloudflare), src/bridge.
- Positioning: ease of use, plug and play, not a feature farm. Visual feedback is crucial.
- Never silently wipe a user's show when switching SoundSwitch projects; give explicit choices.
- No personal info in the app or repo. Testers are on GitHub releases; don't penalize them.
- Plan before big features (e.g. fixture editor). Business plan: free tier plus paid upgrades.
