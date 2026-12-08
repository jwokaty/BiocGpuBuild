# 0005. Copy the r-universe step actions and track upstream changes

- Status: Proposed
- Date: 2026-12-08
- Deciders: TBD
- Supersedes: ADR 0002, in part (the bullet that says to reuse the actions
  instead of copying them)

## Context

- The GPU build reuses the r-universe step actions `linux-prep`,
  `linux-deps`, `linux-build`, `linux-check` and `store-package`, and
  `bioc-check` for the BiocCheck job, plus the files they call (`getdeps.R`, `results.R`, `check.Renviron`).
  Findings: `docs/findings.md`.
- Upstream refs are branches, not tags: `r-universe-org/actions` `v12` and
  `r-universe-org/workflows` `v3`. Dependabot follows tags and releases, so it
  will not report changes on them.
- Pinning `r-universe-org/actions` by commit SHA pins the `action.yml` files,
  but those call `actions/download-artifact@v8` and
  `actions/upload-artifact@v7` by tag. We cannot pin those from our
  workflow. CLAUDE.md rule 3 does not allow floating tags.
- The upstream files changed rarely in the commits read (a few changes in
  recent months), but they do change.
- CLAUDE.md allows copying code from these repositories if the source and
  commit are noted. But `r-universe-org/actions` has no license file in the
  clone read (commit `3205d59`), so copying may not be permitted. `build-source`
  is MIT. See `docs/findings.md`, "License".
- The GPU job must have no secrets (rule 2). The upstream workflow passes
  `GITHUB_TOKEN` as `GITHUB_PAT`, so the job definition changes in any case.

## Decision

Copy six step actions (the five above plus `bioc-check`) and the files they call into `actions/` in this
repository, and pin the inner `actions/*` calls by SHA in our copy.
Record the upstream repository and commit in `actions/UPSTREAM.md`.

This applies only after the r-universe maintainers give permission or add a
license. Until then, use option 2 (reference by SHA) and record the inner
unpinned tags as a known exception.

A weekly workflow checks for upstream changes:

1. Trigger: `schedule` (and `workflow_dispatch`). Runs on a GitHub-hosted
   runner only. It never targets the GPU runner group.
2. It reads the current head of `r-universe-org/actions` `v12` and
   `r-universe-org/workflows` `v3`, compares the files we copied with our
   recorded commit, and opens or updates one issue that lists the changed
   files and a link to the diff.
3. A maintainer reviews the diff and changes our copy and `UPSTREAM.md` in a
   pull request. Nothing from upstream reaches a GPU run without that review.

The workflow needs `contents: read` and `issues: write`. It gets no other
secrets. Issue text is written from files in the repository, not from event
data (rule 4).

Our own `build.yml` keeps the r-universe job, step, artifact and `Conclude`
names. We keep our changes to the copied files small and list each one in
`UPSTREAM.md`, so a later upstream diff is easy to apply.

## Options considered

1. **Copy the actions and check upstream weekly (chosen).** Everything that
   runs on a GPU host is code we reviewed and pinned. Costs: we apply
   upstream changes by hand and keep a list of our changes.
2. **Use `r-universe-org/actions` by SHA, bump by hand.** Less to maintain.
   The inner `actions/*@v8` and `@v7` calls stay as tags, which rule 3 does
   not allow. We would need an ADR to accept that.
3. **Use `r-universe-org/actions@v12` as upstream does.** Always current, but
   upstream can change what runs on a GPU host with no review. Not allowed by
   rule 3.
4. **Git submodule or subtree of `r-universe-org/actions`.** Gives a recorded
   commit and a standard update command. It brings the whole repository
   (including Windows, macOS and wasm actions) and the inner tags still need
   changes. Not chosen, but possible if copying becomes a burden.

## Consequences

- Easier: every action that runs on a GPU host is reviewed in this repo,
  pinned, and free of secrets.
- Harder: we must review upstream diffs. If we do not, we fall behind (for
  example, changes to how `checkstatus` is computed).
- `docs/findings.md` and `docs/design.md` need the new `actions/` directory
  in the layout. ADR 0002 is updated to point here.
- The copied files must keep upstream license notices, once there is a
  license.
- We revisit this if upstream changes weekly and the review becomes a burden
  (then consider option 4), or if upstream publishes tags.

## Open questions

- Ask the r-universe maintainers for permission to copy, or for a license on
  `actions`. Who asks, and where (issue on `r-universe-org/actions`).
- Should the check also watch `r-universe-org/base-image`? The CUDA image
  is built on it (to be decided in ADR 0006).
