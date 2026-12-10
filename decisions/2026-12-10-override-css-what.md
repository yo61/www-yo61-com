## Decision:

`pnpm-workspace.yaml` overrides `css-what` to 8.1.0 for the whole tree.

## Context:

GHSA-4x64-245j-54h4, GHSA-2xp8-p559-r942 and GHSA-9j36-46c5-8qff (all moderate, `css-what`
`<8.1.0`) fail `pnpm audit --audit-level=moderate` in the `Site` job. `css-what` arrives only
through `astro` > `svgo@4.1.0`, directly and through `css-select@6.0.0`. svgo 4.1.0, the npm
`latest`, declares `css-what ^7.0.0` and `css-select ^6.0.0`, so no lockfile refresh can reach the
patched release. The job failed on #63, #64, #65 and #66, none of which touch `css-what`.

## Alternatives considered:

Ignoring the three advisories in `auditConfig.ignoreGhsas`, as for picomatch. Waiting for an svgo
release that moves to `css-what ^8`, leaving every PR blocked meanwhile.

## Reasoning:

A patched version exists, so the advisories can be removed rather than ignored, as
decisions/2026-11-18-audit-ignore-picomatch.md and decisions/2026-12-02-override-ws.md establish.
Unlike the `ws` override, this one crosses a major version: 7.0.0 to 8.1.0. The only breaking
change in 8.0.0 is that the package is ESM-only; svgo 4 and css-select 6 load it without error on
Node 26. 8.1.0 was published 2026-12-02, so it clears `minimumReleaseAge`.

The site has no SVG in `src/` or `public/`, so `pnpm build` never loads svgo. Running svgo's
`optimize()` directly on an SVG whose `<style>` uses a class, child combinator, attribute selector
and `:first-child` inlined the rule correctly with `css-what` 8.1.0.

## Trade-offs accepted:

svgo and css-select run on a `css-what` major they do not declare or test against. 8.1.0 also
rejects some selectors 7.0.0 accepted (an unescaped `{`, `}`, `@` or `(` at the start of a name),
which matters only if svgo ever parses such a selector. pnpm does not expire an override, so
someone has to remove it once svgo depends on `css-what ^8`. Any later consumer of `css-what` is
also forced to 8.1.0.

## Supersedes:

none
