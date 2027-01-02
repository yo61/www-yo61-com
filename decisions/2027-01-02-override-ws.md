## Decision:

`pnpm-workspace.yaml` overrides `ws` to 8.23.4 for the whole tree, up from 8.23.1.

## Context:

GHSA-rx28-c24h-x234 and GHSA-w7p6-25gg-jppr (fixed in 8.23.2), and GHSA-8862-65x6-997w and
GHSA-25qv-j4h4-x525 (fixed in 8.23.4), all high, were published on 2026-12-30 and 2026-12-31. They
cover the 8.23.1 that the existing override held, so `pnpm audit --audit-level=moderate` fails the
`Site` job on #91, #92, #93 and #94. `ws` arrives only through `wrangler` > `miniflare`.

## Alternatives considered:

Removing the override and bumping wrangler. wrangler 4.177.0, the npm `latest` and the version #93
moves to, brings in miniflare 5.20261217.1, which pins `ws` to exactly 8.23.1. Ignoring the four
advisories in `auditConfig.ignoreGhsas`, as for picomatch.

## Reasoning:

A patched version exists, so the advisories are removed rather than ignored, as
decisions/2026-11-18-audit-ignore-picomatch.md establishes. 8.23.4 is the only 8.x release that fixes
all four. It is a patch update whose release notes list only bug fixes, published 2026-12-18, so it
clears `minimumReleaseAge`.

## Trade-offs accepted:

miniflare runs on a `ws` version it does not pin or test against. pnpm does not expire an override,
and an exact one also holds `ws` back from later fixes, so a new `ws` advisory needs another edit
here until miniflare pins 8.23.4 or later and the override can go.

## Supersedes:

decisions/2026-12-02-override-ws.md
