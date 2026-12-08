# 0002. Keep GPU builds in a dedicated repository with one build workflow

- Status: Proposed
- Date: 2026-10-15
- Deciders: TBD
- Supersedes: none
- Superseded in part by: 0005 (the step actions are copied, not reused)
- Updated: 2026-12-08, to match ADR 0004 (secrets, Environments, and the number of the candidate image ADR)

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

Create a new, dedicated repository: `jwokaty/BiocGpuBuild`. It is the only
repository allowed to use the GPU runners.

```
.github/
  CODEOWNERS               # workflows/ and scripts/ need a named reviewer
  dependabot.yml           # proposes SHA/digest bumps by PR
  workflows/
    build.yml              # schedule + workflow_dispatch only; selector → source → GPU build → results
    lint.yml               # actionlint + Python tests on GitHub-hosted runners only
actions/                   # copies of six r-universe step actions; UPSTREAM.md (ADR 0005)
scripts/
  select_gpu_packages.py   # BBS-compatible GPU_reliance selector
  tests/
image/                     # Dockerfile for the CUDA image, if we build our own (see design.md)
docs/
  design.md
  adr/
CLAUDE.md
```

- `build.yml` mirrors the shape of r-universe `build.yml`. It uses copies of
  the `r-universe-org/actions` step actions kept in `actions/`, with the
  upstream commit recorded in `actions/UPSTREAM.md` (ADR 0005).
- `lint.yml` can use `pull_request`, because it never targets the GPU runner
  group. It must not have `runs-on` labels that match GPU runners.
- No secrets are stored in this repository, with one exception: a token that
  the validation job uses to check that an approver is a member of
  `Bioconductor/packagereviewers` (ADR 0004). That job runs on a GitHub-hosted
  runner, never on a GPU runner.
- Results leave by being pulled by an internal system (ADR 0004), so no
  credential for sending results is stored here.
- The token that BiocContributions uses to start the workflow is stored in
  BiocContributions, not here.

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

- We apply upstream changes to the copied actions ourselves (ADR 0005).
- The image build lives either here (`image/`) or in `bioconductor_salt`. That
  is decided with the image choice (candidate ADR 0006).
- Nothing else runs GPU jobs, so the GPU runner group stays dedicated to this
  repo.

### Personal account for now

The repository starts under the personal account `jwokaty`, for design work
and the first test runs on one host. A personal account has two limits:

- **No runner groups.** A self-hosted runner can be attached only to this
  repository, so the "only this repo" boundary holds by construction. Runners
  cannot, however, be restricted to `build.yml` alone. Any workflow in this
  repo could target them, so CLAUDE.md rule 5 and review of every change
  under `.github/workflows/` are the only guard.
- **Environments.** Environments with required reviewers are available on
  personal repositories only when the repository is public. Approval no
  longer uses an Environment (ADR 0004), so this limit does not affect it.

Before production, transfer the repository to an organization and move the
runners into a runner group restricted to this repository and workflow.

## Open questions

- Which organization should the repository move to before production?
- Is a public or private repo preferred? Public logs are standard for
  r-universe.
