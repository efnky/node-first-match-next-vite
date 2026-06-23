# node-first-match-next-vite

A single `package.json` that declares **both `next` and `vite`** as
dependencies.

- `next` (+ `react`/`react-dom`) in `dependencies`.
- `vite` in `devDependencies`.
- Scripts are Next's (`next dev/build/start`); a real Next `pages/` app.

## Expected on deploy
**First-match detection → classified as Next.js (not Vite).** When a detector
checks framework markers in priority order and Next is checked before Vite, the
presence of `next` wins and the repo is treated as a Next.js app, ignoring the
`vite` dependency.

This is a happy-path: `next build` succeeds and the app should deploy/serve as
Next.js.

## Run
```bash
npm install
npm run build
npm start
```
