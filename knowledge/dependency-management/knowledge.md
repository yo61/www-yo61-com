# Dependency management: knowledge

- Renovate (run from `yo61/infrastructure`) updates CI tools; Dependabot updates npm.
- Dependabot's updater ships its own Node (24 as of 2026-11-16) and ignores `mise.toml`.
- Dependabot reports a failed pnpm install as `unknown_error` on the job only; the alert shows
  nothing. Check the job log under Insights → Dependency graph → Dependabot.
- A weekly Dependabot run "succeeds" when the cooldown filters out every update, so a green run
  does not prove updates work.
- Confirmed 2026-11-17: after dropping `engineStrict` (#23), Dependabot run 44129379848 ran pnpm
  on its own Node and opened #26 with a regenerated lockfile.
- `pnpm audit` checks the lockfile against the advisory database at run time, so a new advisory
  can fail every open PR without any change to dependencies. Seen 2026-11-17: GHSA-fc5q-39xc-vjpf
  (no patched version) blocked #25 and #28; ignored in `auditConfig.ignoreGhsas`.
- pnpm 12 reads `auditConfig.ignoreGhsas` from `pnpm-workspace.yaml` and reports matches as
  "ignored", exiting 0.
- pnpm fills a peer dependency that no ancestor declares with the highest matching version
  anywhere in the tree, so an unrelated update can change what a package loads. Seen 2026-11-27
  (#43): `@astrojs/astro2tsx@0.1.3` did not declare `@emnapi/runtime`; rolldown 1.2.19 added
  2.0.0-beta.2 to the tree and `astro check` failed with `this.bridge.setLastError is not a
  function`. astro2tsx 0.1.5 declares it.
- Dependabot bumps only the packages in its group. A fix that ships in a transitive dependency
  inside its parent's range (`@astrojs/language-server` allows astro2tsx `^0.1.2`) stays at the
  locked version until `pnpm update <pkg> --depth Infinity` moves it.
- An advisory with a patched version can still be unreachable by update when the parent pins the
  dependency exactly. Seen 2026-12-02: miniflare pins `ws: 8.21.0`; GHSA-37g9-w4hg-h9qr (fixed in
  8.23.0) blocked #48 until `overrides` in `pnpm-workspace.yaml` forced `ws` to 8.23.1.
- pnpm 12 reads `overrides` from `pnpm-workspace.yaml` and records them at the top of
  `pnpm-lock.yaml`; `pnpm audit` reports nothing for an advisory an override has removed.
- A parent's caret range can block a fix as firmly as an exact pin when the patch ships only in a
  new major. Seen 2026-12-10: svgo 4.1.0 declares `css-what ^7.0.0`; three advisories fixed in
  8.1.0 blocked #63-#66 until an override forced `css-what` to 8.1.0.
- When the fix is in a new major of a leaf, check what that major removed against what its
  parent calls, and prefer overriding the parent to a release that declares the fixed range.
  Seen 2026-12-23: `domutils` 4 dropped its `isTag` re-export, which css-select 6 calls on its
  default adapter, so the override went on `css-select` 7.0.0 (declares `domutils ^4.0.2`), not
  on `domutils`.
- `pnpm build` is no evidence for a package the site never loads. svgo runs only for SVG
  components and this site has none, so an override under svgo needs svgo exercised directly.
- An exact override ages like any other pin and can itself hold the vulnerable version. Seen
  2027-01-02: the `ws: 8.23.1` override from #49 fell inside four new advisories (fixed in 8.23.2
  and 8.23.4) and failed #91-#94. When an audit failure names an overridden package, check the
  override before the parent.
