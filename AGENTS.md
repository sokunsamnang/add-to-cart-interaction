# AGENTS.md

## Cursor Cloud specific instructions

### Product

Single Expo (React Native) app: animated product detail + add-to-cart quantity controls. No backend, database, or env secrets. Product data is hardcoded in `constants/Product.ts`.

### Run (dev)

- Install: `npm install` (npm lockfile; see `package.json` scripts and README).
- Preferred client in this environment: **web** — `npx expo start --web --port 8081` (or `npm run web`). Metro serves at `http://localhost:8081`.
- iOS/Android scripts require native simulators/toolchains not available in the cloud VM; use web for end-to-end UI checks.

### Lint / test

- Lint: `npm run lint` (`expo lint` → ESLint). Expect existing `react-hooks/exhaustive-deps` / `react/display-name` warnings in `components/CartControls.tsx` (0 errors).
- Tests: `package.json` defines `npm test` as `jest --watchAll` (interactive). For a one-shot CI-style run use `npx jest --ci --passWithNoTests` — there are currently no `*.test.*` files in the repo.

### Hello-world check

Open the web app, use the bottom cart controls: tap **Add**, then **+** / **−** and confirm quantity and cart badge update.
