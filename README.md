# Turbopack chunk-load failure repro

Minimal reproduction for: dynamic `import()` failures under Turbopack are not recovered, even after the network comes back online.

Created from `npx create-next-app@canary -e reproduction-template`.

## Steps

```bash
pnpm install
pnpm build
pnpm start
```

Then in Chrome (or any modern browser):

1. Open `http://localhost:3000`. **Do not click the button yet.**
2. Open DevTools → Network → set throttling to **Offline**.
3. Click "Run dynamic import". Status shows `error: Failed to load chunk ...` — expected.
4. Set Network throttling back to **Online**.
5. Click the button rapidly several times within ~3 seconds.

## Expected

After connectivity is restored, the next click succeeds.

## Actual

Subsequent clicks continue to fail with the same `Failed to load chunk` error for several seconds. The failure is cached at multiple layers (browser HTTP negative cache and the Turbopack runtime), so a userland retry hits the cached failure instead of re-fetching.

The only reliable recovery is a full page reload.

## Changes from the reproduction template

- `app/page.tsx` — button that performs `await import("../components/heavy-module")` and surfaces success/failure.
- `components/heavy-module.ts` — trivial module so that the import produces a separate chunk.
- `package.json` scripts — `dev` and `build` use `--turbo` so the bug surfaces.

Nothing else.
