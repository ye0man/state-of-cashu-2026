# State of Cashu — 2026

A data-driven review of the Cashu ecosystem over 2026: releases, spec work, security hardening, mint landscape, feature adoption and adoption signals.

**Live slides:** https://ye0man.github.io/state-of-cashu-2026/

## Navigating

- Arrow keys / space / PageUp / PageDown to move
- `Home` / `End` to jump to the start or end
- `f` to toggle fullscreen
- Click the left or right half of the screen to step
- Deep link to a slide with `#slide-N`, e.g. `#slide-6`

## Scope

**Window:** 1 January – 3 December 2026.

**Repos:** `cashubtc/nuts`, `cashubtc/nutshell`, `cashubtc/cdk`, `cashubtc/cashu-ts`, `cashubtc/coco`, `cashubtc/Numo`, `cashubtc/wallet`, `cashubtc/orchard` and related org repos.

**Sources**
- [GitHub API and search](https://github.com/search?q=org%3Acashubtc+is%3Apr+is%3Amerged&type=pullrequests) — PRs, releases, contributors
- [ye0man/cashu-war-room](https://github.com/ye0man/cashu-war-room) — daily mint snapshots
- [cashubtc/dev-calls](https://github.com/cashubtc/dev-calls) — community calls 29–37
- [ye0man/cashu-mint-directory](https://github.com/ye0man/cashu-mint-directory) · [live feed](https://ye0man.github.io/cashu-mint-directory/) — mint directory and online status
- npm · PyPI — package release metadata

**Caveats**
- PR counts are org-wide and filtered to `is:merged`; contributors exclude `dependabot`, `github-actions` and the `cdk-bot` release account.
- Releases cover nine core repos and apps (208 total, 119 stable); GitHub prerelease flags define stability, and CDK binding nightlies are excluded.
- The mint trend uses raw online records; the current donut covers live non-test mints.
- Online status is a single directory probe, not an uptime guarantee.
- Open NUT PRs are classified by whether their diff adds a specification document.

## Running locally

Single static file — open `index.html` in a browser, or serve the folder:

```
python -m http.server
```
