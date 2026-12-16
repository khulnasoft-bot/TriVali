# Contributing

## Setup

```bash
pnpm install
```

## Common commands

```bash
pnpm lint        # ESLint (src + test)
pnpm typecheck   # TypeScript type check
pnpm testonly    # Vitest (async + sync projects)
pnpm test-sync   # Vitest sync project only
pnpm build       # Build to lib/ (ESM + CJS + types) and update README TOC
```

## Before opening a PR

- Run `pnpm lint`, `pnpm typecheck`, and `pnpm testonly`.
- Keep changes focused and add/update tests for behavior changes.
- If you change the public API or package exports, update `README.md` and the build/pack output as needed.

## Releases

Releases are published via the GitHub Actions `Publish` workflow (tag `v*` / manual dispatch) after tests pass.
