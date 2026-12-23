## Decision:

`pnpm-workspace.yaml` overrides `css-select` to 7.0.0 for the whole tree, which brings in
`domutils` 4.1.2.

## Context:

GHSA-42h4-gpjh-8xhf (high), GHSA-qx47-vpjg-465w, GHSA-f3vc-4w2g-4762, GHSA-5pwf-qwq7-cwxj and
GHSA-pvqx-4ghw-x6gp (moderate), all in `domutils` `<=4.0.2`, fail `pnpm audit --audit-level=moderate`
in the `Site` job. `domutils` arrives only through `astro` > `svgo@4.1.0` > `css-select@6.0.0`, which
locked 3.2.2. The fix is in `domutils` 4.1.0, with no 3.x backport. svgo 4.1.0, the npm `latest`,
declares `css-select ^6.0.0`, and css-select 6 declares `domutils ^3.2.2`, so no lockfile refresh can
reach it. The job failed on #80, which does not touch the npm tree.

## Alternatives considered:

Overriding `domutils` to 4.1.2 under css-select 6. domutils 4.0.0 dropped its re-exports of
`domhandler`'s `isTag` and the other type guards, which css-select 6 calls on its built-in default
adapter. svgo always passes its own adapter, so the site would not reach that path, but the pairing
would be broken for any other caller. Ignoring the five advisories in `auditConfig.ignoreGhsas`, as
for picomatch. Waiting for an svgo release that moves to `css-select ^7`, leaving every PR blocked
meanwhile.

## Reasoning:

A patched version exists, so the advisories are removed rather than ignored, as
decisions/2026-11-18-audit-ignore-picomatch.md and decisions/2026-12-10-override-css-what.md
establish. css-select 7.0.0 declares `domutils ^4.0.2`, `domhandler ^6.0.1` and `css-what ^8.0.0`, so
css-select and its dependencies run on versions they declare together, and it agrees with the
existing `css-what` 8.1.0 override. 7.0.0 was published 2026-03-22, so it clears
`minimumReleaseAge`.

svgo imports only `is`, `selectAll` and `selectOne` from css-select (`lib/xast.js`), always with its
own adapter. css-select 7's breaking changes are ESM only, the removal of `_compileToken`, of the
`aliases`, `filters` and `pseudos` re-exports and of the `./package.json` subpath, and `:enabled`
matching only form elements; svgo uses none of them.

The site has no SVG in the repo, so `pnpm build` never loads svgo. Running svgo's `optimize()` with
`inlineStyles` directly on an SVG whose `<style>` uses a class, child combinator, attribute selector
and `:first-child` inlined each rule on the right elements with `css-select` 7.0.0.

## Trade-offs accepted:

svgo runs on a `css-select` major it does not declare or test against. The override also moves
`domhandler`, `dom-serializer`, `domelementtype`, `entities`, `nth-check` and `boolbase` up a major,
since nothing else in the tree uses their old versions. pnpm does not expire an override, so someone
has to remove it once svgo depends on `css-select ^7`; the `css-what` override can most likely go at
the same time. Any later consumer of `css-select` is also forced to 7.0.0.

## Supersedes:

none
