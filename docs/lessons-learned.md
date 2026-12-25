# Lessons learned

Traps and fixes specific to this project. Check here first when something behaves
unexpectedly.

### `npm run dev` crashes with "Missing field moduleType"

- **Symptom:** the client dev server crashes with that error from rolldown. The production
  build still works.
- **Cause:** `@tailwindcss/vite` 4.3 and `vitest` 4.1 also accept Vite 8, so npm installed
  Vite 8 and rolldown at the repo root. The client's plugins used that copy instead of the
  client's own Vite 7.
- **Rule:** keep `"vite": "^7.3.1"` under `overrides` in the root `package.json`. To move to
  Vite 8, upgrade `vite` and `@vitejs/plugin-react` together and remove the override in the
  same change. Check which plugin version Vite 8 needs first; an earlier note said 6.
- **Applies to:** Vite 7. Remove this entry after the Vite 8 upgrade.
- **Source:** commit e62ea9b, 2026-06-28

### `lightningcss` is a root dependency

- **Rule:** don't remove `lightningcss` from the root `package.json` without testing a clean
  install, `npm run dev` and `npm run build`.
- **Cause (not verified):** an earlier note said Vite can't find it in this npm workspace
  unless it's installed at the root.
- **Applies to:** lightningcss 1.32, Vite 7
