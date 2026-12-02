## Decision:

`pnpm-workspace.yaml` overrides `ws` to 8.23.1 for the whole tree.

## Context:

GHSA-37g9-w4hg-h9qr (ws memory exhaustion via unbounded automatic pong responses, high,
`>=8.0.0 <8.23.0`) was published on or before 2026-12-02. `ws` arrives only through
`wrangler@4.165.0` > `miniflare@5.20261118.0-beta`, which pins `ws` to exactly 8.21.0, so no
lockfile refresh can reach the patched release. The `Site` job failed at the audit step on #48,
which changes only the mise version in three workflows.

## Alternatives considered:

Bumping wrangler: not checked whether a later miniflare pins a patched `ws`; the npm `latest`
miniflare still pins 8.21.0. Ignoring the advisory in `auditConfig.ignoreGhsas`, as for picomatch.

## Reasoning:

A patched version exists, so the advisory can be removed rather than ignored; the ignore list is
for advisories with no fix (decisions/2026-11-18-audit-ignore-picomatch.md). 8.23.1 is a minor
update inside the same major, published 2026-11-27, so it clears `minimumReleaseAge`. The
override is unscoped because miniflare is the only consumer of `ws` in the tree. With it,
`pnpm audit --audit-level=moderate` exits 0 and `wrangler pages dev dist` serves `/` with 200.

## Trade-offs accepted:

miniflare runs on a `ws` version it does not pin or test against. pnpm does not expire an
override: it keeps holding `ws` at 8.23.1 after miniflare pins something newer, so someone has
to remove it then. Any later consumer of `ws` is also forced to 8.23.1.

## Supersedes:

none
