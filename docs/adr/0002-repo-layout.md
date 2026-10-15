# 0002. Keep GPU builds in a dedicated repository with one build workflow

- Status: Proposed
- Date: 2026-10-15
- Deciders: TBD
- Supersedes: none

## Context

- Runner groups can be restricted to selected repositories. If the GPU runner
  group is shared with a repo that has issue- or PR-triggered workflows,
  those workflows could target the GPU runners.
- `Bioconductor/BiocContributions` has nine workflows on `issues` and
  `issue_comment` triggers, and uses tokens such as `BIOC_STAGING_TOKEN` and
  `GITOLITE_SSH_KEY`.
- r-universe keeps its build logic in `r-universe-org/workflows`
  (`build.yml`) and `r-universe-org/actions`. Each universe's monorepo calls
  them.

## Decision

Create a new, dedicated repository. Working name: `bioc-gpu-build`; the
organization is TBD. It is the only repository allowed to use the GPU runner
group.

```
.github/
  CODEOWNERS               # workflows/ and scripts/ need a named reviewer
  dependabot.yml           # proposes SHA/digest bumps by PR
  workflows/
    build.yml              # schedule + workflow_dispatch only; selector → source → GPU build → results
    lint.yml               # actionlint + Python tests on GitHub-hosted runners only
scripts/
  select_gpu_packages.py   # BBS-compatible GPU_reliance selector
  tests/
image/                     # Dockerfile for the CUDA image, if we build our own (see design.md)
docs/
  design.md
  adr/
CLAUDE.md
```

- `build.yml` mirrors the shape of r-universe `build.yml`. It reuses
  `r-universe-org/actions` step actions, pinned by SHA, rather than copying
  them.
- `lint.yml` can use `pull_request`, because it never targets the GPU runner
  group. It must not have `runs-on` labels that match GPU runners.
- No secrets are stored in this repository, with one possible exception: a
  credential for the results job, once we know what Sean's system needs. That
  secret would be scoped to an Environment that only the results job uses.

## Options considered

1. **A dedicated repo** (chosen). It gives a clear runner-group boundary and a
   small review surface.
2. **Workflows inside BiocContributions.**
   - That repo has issue triggers and powerful secrets.
   - Sharing the runner group with it breaks the trigger rule. Rejected.
3. **A reusable workflow in `r-universe-org/workflows`, called from the
   Bioconductor universe monorepo.**
   - That would match r-universe most closely.
   - But the runner group would have to include a repo we don't control, and
     whose triggers we don't control.
   - Possible later, if r-universe adopts GPU support upstream.

## Consequences

- We maintain the SHA pins to `r-universe-org/actions` ourselves.
- The image build lives either here (`image/`) or in `bioconductor_salt`. That
  is decided with the image choice (candidate ADR 0004).
- Nothing else runs GPU jobs, so the GPU runner group stays dedicated to this
  repo.

## Open questions

- What is the organization, and what is the final repository name?
- Is a public or private repo preferred? Public logs are standard for
  r-universe. Private repos affect Environment availability.
