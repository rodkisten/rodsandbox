# Sandbox federation deployment

The browser application and federated remote are built separately. Production uses `sandbox.migos.club`; pull requests use `pr<number>.sandbox.migos.club`.

## Local validation

```sh
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
pnpm build:browser
pnpm build:module
```

`build:remote` builds only the federation remote. `build:module` additionally packages it locally for development. CI instead uses `rodkisten/github/package-module` with full discovery metadata and managed Cloudflare headers.

## CI contract

- `package-module`: creates the mutable discovery pointer and immutable SHA-addressed remote.
- `retain-modules`: restores up to two prior versions in the same deployment lane.
- `verify-module`: checks published discovery identity and federation manifest.
- `scripts/verify-module.mjs`: additional Sandbox-specific propagation, MIME, CORS, worker and WASM checks.

The archive contains only the current SHA. Previous modules are restored separately. Never mix PR and production archives.

## Preview verification

```sh
origin=https://pr19.sandbox.migos.club
curl -fsS "$origin/api/health"
curl -fsS "$origin/rod-module.json" | jq .
curl -fsS "$origin/rod-module.json" | jq -r .entry | xargs curl -fsS | jq .
```

Replace the preview number for subsequent PRs. Discovery must be non-cacheable; immutable assets must be cacheable and accessible cross-origin. The local packaging script remains available until a shared local CLI exists.
