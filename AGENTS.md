## Cursor Cloud specific instructions

- This repo is primarily skill content plus the optional Vite catalog in `apps/web-app`; the automatic update script installs both root and web app dependencies.
- For a custom host or port in Cursor Cloud, run `npm run app:setup` first, then run the Vite app from `apps/web-app` with `npm run dev -- --host 127.0.0.1 --port 5173`. Passing host/port through the root `npm run app:dev -- ...` script is not forwarded correctly.
- Standard verification commands are already in `package.json`: root `npm run test`, plus `npm run app:test` and `npm run app:build` for the catalog UI.
