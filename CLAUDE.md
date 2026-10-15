# CLAUDE.md

## Goal

Build Bioconductor packages that need a GPU on self-hosted GPU machines, in a
way that matches r-universe. This replaces the BBS GPU build.

"Matches r-universe" means a GPU build should look like one more platform job
in `r-universe-org/workflows` `build.yml` (branch `v3`). It uses the same step
sequence (prep → deps → build → check → store-package), the same artifact
layout and the same `Conclude` line, so that anything that reads r-universe
build results can also read ours.

## Source repos (read-only references, cloned next to this repo in `../src/`)

| Repo | Why we read it |
|------|----------------|
| `r-universe-org/workflows` | `build.yml` at `v3`: job/step/artifact/`Conclude` naming |
| `r-universe-org/actions` | `linux-prep`, `linux-deps`, `linux-build`, `linux-check`, `store-package`, `build-matrix` |
| `Bioconductor/BiocContributions` | Python scripts and workflows for the submission flow |
| `Bioconductor/BBS` | Only to see how `GPU_reliance` is parsed |
| `Bioconductor/bioconductor_salt` | GPU image and host setup |

Do not copy code from these repos without noting the source and commit.

## Rules

1. **Naming follows r-universe.** Jobs, steps, artifacts and the `Conclude`
   line use r-universe names and formats. The only BBS element we keep is
   `GPU_reliance`, which decides which packages go to the GPU runners.
2. **The GPU job gets no secrets.** Its `permissions:` block is
   `contents: read` and nothing else. Do not pass `secrets.*` (including
   `GITHUB_TOKEN` as `GITHUB_PAT`) into any step of a job that runs on a GPU
   runner. If a step needs credentials, put it in a separate job on a
   GitHub-hosted runner.
3. **Pin everything.** Actions are pinned by full commit SHA, with the tag in
   a trailing comment (`uses: owner/repo@<40-char-sha> # v12`). Container
   images are pinned by digest (`image@sha256:...`). Floating tags such as
   `@master`, `@v12` or `:latest` are not allowed.
4. **Issue text goes through environment variables.** Issue titles, bodies,
   comments, labels and branch names reach scripts only through `env:`.
   They are never written as `${{ github.event.* }}` inside a `run:` block or
   passed as a script argument that the shell parses.
5. **GPU runners use only two triggers: `workflow_dispatch` and `schedule`.**
   Do not use `pull_request`, `pull_request_target`, `issues`,
   `issue_comment`, `push` or `workflow_run` on any workflow that can reach
   a GPU runner.
6. **Every significant decision gets an ADR** in `docs/adr/`, written from
   `docs/adr/0000-template.md` and numbered in sequence. A change that
   contradicts an accepted ADR must add a new ADR that supersedes the old one.
7. **No runner tokens or host credentials.** Never ask for, store, print or
   use runner registration tokens, SSH keys, host passwords or
   organization-level tokens. Maintainers register runners and run
   production jobs themselves.

## Checks before committing

- `actionlint` passes on every file in `.github/workflows/`.
- `grep -nE 'uses: [^ ]+@(v[0-9]|main|master)'` and `grep -n ':latest'`
  return nothing under `.github/`.
- No `${{ github.event.` appears inside a `run:` block.
- Any job with `runs-on` that targets the GPU runner group has
  `permissions: contents: read` and no `secrets.` references.

## Layout

- `docs/design.md`: components, security controls, open questions
- `docs/adr/`: architecture decision records
