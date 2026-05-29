## Cursor Cloud specific instructions

- Root validation uses `npm run validate` and `npm run test:local`; the optional catalog app lives in `apps/web-app`.
- `npm run app:dev -- --host ... --port ...` does not forward Vite flags as expected through the root script. For explicit Cloud ports, run `npm run app:setup` first, then `npm --prefix apps/web-app run dev -- --host 127.0.0.1 --port 3005`.
- `npm run app:build` regenerates web assets such as the catalog sitemap; revert generated asset churn unless the task intentionally updates the catalog output.
