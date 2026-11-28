# Contributing

Use Node 26.13.1 and pnpm 12.6.0 for development and builds. Install Corepack
explicitly with `npm install --global corepack@0.36.0`, then `corepack enable`.
The Action still executes on Node 24; CI retains a focused bundled local
Sandbox rerun on Node 24 after the complete Node 26 quality gate. Work on feature branches. MIT licensing and
CommerceKit ownership follow the existing action repositories.

Configure GitHub Packages authentication in your user-level configuration using
an authorized read-only credential. The committed `.npmrc` contains only the
scope registry. Never print credentials or commit them. Then run:

```sh
pnpm install --frozen-lockfile
pnpm format:check
pnpm lint
pnpm typecheck
pnpm bundle
```

Full validation uses the exact published notification contract and the existing
local sandbox described in `docs/sandbox-testing.md`. Set
`CLEANUP_SANDBOX_PATH` to the reviewed sandbox checkout when running coverage,
so the bundled-action end-to-end test runs instead of being skipped. No
notification-contract source checkout, alias or candidate preparation is needed.
Run `pnpm test:coverage`, `pnpm bundle:check`, `pnpm metadata:check`,
`pnpm scan:public` and `pnpm audit`. Coverage thresholds are 98% in all metrics,
including the entry point and destructive orchestration. Do not weaken them.

Commit source, lockfile and `dist` together. Package installation is required
only for development; consumers execute the bundle. Keep retention pure and
network operations in endpoint adapters/orchestration. Reuse action-kit auth,
transport and notification contracts. Provider delivery belongs to Notify.

No contribution or sandbox success authorizes publication or SAP deletion.
Read the release gates before any non-production apply experiment.
