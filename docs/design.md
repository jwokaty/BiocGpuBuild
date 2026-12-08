# Design: Bioconductor GPU builds, r-universe style

Status: draft, 2026-10-15. Updated 2026-12-08 for ADR 0004 (approval of
submissions, and pulling of results).

## Goal

Build and check Bioconductor packages that declare `GPU_reliance` on
self-hosted GPU machines, with results in the same shape as an r-universe
platform job. This replaces the BBS `bioc-gpu` build type.

## What we are replacing (BBS today)

Source: `Bioconductor/BBS` at `c556ae6`.

- `GPU_reliance` is read only from the package's **`.BBSoptions`** file (DCF
  at the package root), not from `DESCRIPTION`. It is documented in
  `Doc/BBSoptions.md:31-39`.
- Accepted values are exactly `required` or `optional`. The comparison is
  **case-sensitive** and the key is not stripped (`bbs/parse.py:124-137`,
  `BBS-prerun.py:41-53`). A missing or unreadable file means "no GPU".
- Package selection (`bbs/parse.py:410-430`):
  - The `bioc` build excludes `required` from every node.
  - The `bioc-gpu` build includes `required` and `optional`.
  - `UnsupportedPlatforms` is still applied in both.
- Hosts:
  - `biocgpu`: Jetstream2, Ubuntu 24.04, NVIDIA grid driver 535.
  - `amarone`: Docker with `nvidia-container-toolkit`, running image
    `ghcr.io/bioconductor/bioconductor_salt:devel-nvidia-noble-24.04-bioc-3.22`.
  - `kakapo1`.
  - Each host has one GPU, and packages take turns using it.
- Stages reported: install, buildsrc, checksrc. The report is refreshed every
  6 hours (`BBSreportutils.py:142-195`).

Our selector must reproduce the BBS matching rule exactly (case-sensitive
`required`/`optional` from `.BBSoptions`), so the same set of packages moves
over.

## What we match (r-universe today)

Sources:
- `r-universe-org/workflows` branch `v3` at `a56eead`
- `r-universe-org/actions` branch `v12` at `b2c4fc9a40a0ff3afaa4a5015243c992ce5efd2f`

`v12` is a **branch, not a tag**, so `@v12` is not immutable. We pin the SHA.

The Linux job in `build.yml` is named `R-${r} for Linux ${arch}`. Its steps are:

| Step name | Action | Notes |
|---|---|---|
| Prepare Linux system | `linux-prep` | Starts Xvfb and downloads the `package-source` artifact from the same run |
| Get dependences | `linux-deps` | `getdeps.R`; runs `apt-get` (needs root in the container); outputs `rversion` |
| Build package "pkg" | `linux-build` | `R CMD INSTALL --build` |
| R CMD check | `linux-check` | Outputs `binarypkg`, `checkstatus`, `distro` |
| Store binaries | `store-package` | Uploads the binary, `pkgdata.txt`, `build.log` and `*.Rcheck` logs |
| `Conclude: linux-${r}-${arch}: ${rversion}: ${checkstatus}: ${artifact-id}` | `run: echo` | Machine-readable result line |

Proposed GPU names follow the same pattern. These are not final; see the
open questions.

- Job: `R-${r} for Linux GPU ${arch}`
- Artifact: `package-linux-gpu-${r}-${arch}`
- Conclude: `Conclude: linux-gpu-${r}-${arch}: ${rversion}: ${checkstatus}: ${artifact-id}`

Findings in the r-universe actions that affect us:
- `build.yml` passes `GITHUB_PAT: ${{secrets.GITHUB_TOKEN}}` to the deps,
  build and check steps.
  - None of the actions read it directly. R tooling uses it for GitHub
    downloads.
  - We drop it.
  - The only effect is a rate-limit risk in the `remotes` fallback. That risk
    is small with `NO_ADDITIONAL_REPOSITORIES` set, which `build.yml` does for
    the `bioconductor` organization.
- `build.yml` mounts `/usr:/host/usr` into the Linux container. On
  r-universe/bioc repos, `linux-prep` runs `rm -Rf` under `/host/usr`. **We
  never mount host paths.**
- `store-package` interpolates its inputs straight into the shell. That is
  safe only while every input comes from our own step outputs, never from
  package or issue text.
- The actions themselves use `actions/download-artifact@v8` and
  `actions/upload-artifact@v7`, pinned by tag. Pinning `r-universe-org/actions`
  by SHA does not pin these nested references. See the open questions.
- Nothing in the actions knows about GPUs. The GPU reaches the job only
  through `container.options: --gpus ...` on our side.

## Components

1. **Selector** (GitHub-hosted runner, no GPU).
   - Lists the packages in the Bioconductor universe and reads each
     package's `.BBSoptions`.
   - Emits a matrix of the packages with `GPU_reliance` set to `required` or
     `optional`, applying the BBS rule exactly.
   - For an approved `biocstaging` submission, it reads `.BBSoptions` at the
     approved commit and checks the approval and the approver (ADR 0004).
   - It refuses any package that is neither on the list nor an approved
     submission that declares `GPU_reliance`.
   - Python, `scripts/select_gpu_packages.py`.
   - Inputs (such as a package name from `workflow_dispatch`) arrive via
     `env:`.
2. **Source** (GitHub-hosted runner, no GPU).
   - Produces the `package-source` artifact that `linux-prep` expects.
   - Preferred: download the source tarball the universe already built, so
     we check exactly what r-universe built.
   - Alternative: run `r-universe-org/build-source` ourselves.
3. **GPU build** (self-hosted GPU runner).
   - Runs one job per package, with the step sequence and names in the table
     above, inside a digest-pinned CUDA-capable image with `--gpus`.
   - `permissions: contents: read`. No secrets. No host mounts.
   - Only one job per GPU at a time (`concurrency` group per host, or a
     single runner per GPU).
4. **Results**.
   - Job 3 uploads the `Conclude` lines and artifacts as GitHub artifacts.
   - An internal system pulls them with a read-only token limited to this
     repository (ADR 0004). The GPU hosts never connect to it, and this
     repository stores no credential for sending results.
5. **Image**.
   - A CUDA-capable R image, pinned by digest. The choice is open (see
     below).
6. **Host and runner setup** (outside this repo, done by the host admins).
   - Ephemeral runners in a dedicated runner group that is limited to this
     repository. See ADR 0003.

The triggers are `schedule` (the full GPU list of packages in the Bioconductor
universe) and `workflow_dispatch`. A `workflow_dispatch` run is either a
package on that list, or an approved `biocstaging` submission that declares
`GPU_reliance`, started by BiocContributions after `/approve` from a member of
`Bioconductor/packagereviewers`. Nothing else runs. See ADR 0001 and
ADR 0004.

## Security controls

1. GPU runners are reachable only from `workflow_dispatch` and `schedule`.
   - No `pull_request*`, `issues`, `issue_comment`, `push` or `workflow_run`.
   - The runner group is limited to this repo, and if supported, to the
     selected workflow file.
2. The GPU job has `permissions: contents: read` and no `secrets.*`. The
   `GITHUB_TOKEN` is not forwarded as `GITHUB_PAT`.
3. Every `uses:` is pinned by 40-character SHA, and every image by
   `@sha256:` digest. Updates go through a pull request with review
   (Dependabot or Renovate can propose them).
4. Issue text, package names and other free text reach scripts only through
   `env:`. Never as `${{ }}` inside `run:`.
5. The package name from `workflow_dispatch` is checked against
   `^[A-Za-z][A-Za-z0-9.]*$` and against the selector's list before use. For
   a submission, the checks in ADR 0004 also apply: the package is in
   `biocstaging`, the commit is the one its standard build passed on, the
   issue is open and flagged, and the approver is a member of
   `Bioconductor/packagereviewers`. These run in a validation job on a
   GitHub-hosted runner. The GPU job gets only the result.
6. Runners are ephemeral: one job, then the runner is destroyed. No workspace,
   R library or container state carries over between packages.
7. The job container gets no host bind mounts and no Docker socket. It runs
   as non-root where `apt-get` in `linux-deps` allows. Otherwise it is root
   only inside a rootless or user-namespaced runtime.
8. Network egress from the hosts is limited to what the build needs:
   - GitHub (actions, artifacts, ghcr.io)
   - `*.r-universe.dev`
   - CRAN and Bioconductor mirrors
   - Ubuntu apt mirrors
   - `nvcr.io` if the image is pulled from there

   The list is enforced by domain (a proxy or DNS filtering on the host), and
   denied requests are logged. A host is added through a reviewed pull
   request that states the reason. Loosening the rule needs a recorded
   decision. See `docs/security-checklist.md`, section 6.
9. Branch protection and CODEOWNERS on this repo. Changes to
   `.github/workflows/` need a reviewer from the named list.
10. Nobody working on this repo, human or agent, handles runner registration
    tokens, SSH keys or host credentials.

## Open questions

### Hosts and runtime (needs maintainers)
- Which machines run jobs (`biocgpu`, `amarone`, `kakapo1`, or others)?
  - Their GPU models, driver and CUDA versions, and OS.
  - Who administers each one.
  - Whether their institutions must approve running third-party code.
- Docker or Podman? Is rootless mode possible?
  - GitHub Actions `container:` jobs need a Docker-compatible socket.
  - Whoever controls that socket is effectively root on the host unless it
    runs rootless.
- CUDA 13.2.1 in the salt image needs a recent driver. Can the hosts' drivers
  run it? (`biocgpu` was on branch 535.)
- What can the hosts reach on the network, and which firewall limits can we
  change?

### GitHub (needs the user)
- The repo is `jwokaty/BiocGpuBuild`, a personal account. Which
  organization should it move to before production? Runner groups and
  workflow-restricted runners exist only in organizations (see ADR 0002).
- Who are the reviewers in CODEOWNERS?
- Can we create runner groups in that organization?
- Can BiocContributions use the `administration required` flag for `/approve`
  (ADR 0004)?

### Data flow
- How do we list the Bioconductor universe's packages: the
  `https://bioconductor.r-universe.dev/api/packages` API, or the registry
  file?
- How does the push sync work, and what should trigger a rebuild between
  scheduled runs?
- Do we take the source tarball from r-universe, or build it ourselves?
- What does the internal system that pulls results need: the `Conclude`
  lines, the artifacts, or the `pkgdata.txt` format? Who runs it, and who
  owns its token?
- Will r-universe or its consumers accept new names like
  `linux-gpu-release-x86_64`, or should GPU results reuse `linux-*` under a
  separate universe?

### Image (candidate ADR 0006)
- Option 1: layer CUDA onto `ghcr.io/r-universe-org/base-image`. This matches
  r-universe's R setup, so the actions work unchanged.
- Option 2: use `ghcr.io/bioconductor/bioconductor_salt:*nvidia-noble*`. This
  already has CUDA, `libthrust-dev` and `libcub-dev`, and matches BBS.
  - It is built around `biocbuild` (uid 1007) and `/bbs_r_start`.
  - The r-universe actions may assume a different R layout.
  - It omits `ocl-icd-opencl-dev`, which conflicts with the NVIDIA driver.
- Either way, it must be pinned by digest and rebuilt on a schedule.

### Pinning
- The r-universe actions call `actions/upload-artifact@v7` and
  `actions/download-artifact@v8` internally, by tag. Do we:
  - vendor (fork) them,
  - ask upstream to pin by SHA, or
  - accept the transitive tag pins?

### Test
- The first run uses `RbowtieCuda`, which declares `GPU_reliance`.
  - It is already in Bioconductor, so it takes the scheduled path.
  - It needs a g3.medium-or-larger flavor plus `libthrust-dev` and
    `libcub-dev`.
  - Its listed system requirements also include the CUDA Toolkit (10 or
    later), C++20 and cmake, and compiling it needs about 16 GB of RAM.

## Related finding (outside this project)

In `Bioconductor/BiocContributions` at `2e040ee`,
`bioc-accept-policies.yml` gates on `startsWith(comment.body, 'accept-policies')`.
However, `scripts/accept_policies.py:81-83` calls `sys.exit(0)` when the body
is not an exact match, and that exit happens before the commenter-is-author
check.

The `clone_and_register` job (`needs` + `if: success()`) therefore runs for
any comment that starts with `accept-policies` from any user on any issue.
That job uses `BIOC_STAGING_TOKEN`. It should be reported to the
BiocContributions maintainers. It does not affect this design, because GPU
runners never run from issue events.
