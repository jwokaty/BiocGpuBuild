# Findings: running the r-universe Linux job in a CUDA container

- Date: 2026-12-08
- Status: Draft. Read from source; nothing has been run yet.
- Scope: how to reuse the r-universe `linux` job on a GPU host. The BBS code
  and BiocContributions have not been read (see "Not covered").

## Short answer

The r-universe Linux job already runs inside a container, and the image is a
single line in `build.yml`. Using a CUDA image means changing that line and
adding `--gpus all`. The step actions (`linux-prep`, `linux-deps`,
`linux-build`, `linux-check`, `store-package`) do not care what image they run
in, as long as it has R, `lsb_release`, `Xvfb`, `Rscript` and `apt-get`.

Recommended: build our own image **on top of the r-universe `base-image`**
and add the CUDA toolkit. Keep every step action unchanged.

Three things will not work as they are and need our own version:

1. The `source` job (`build-source`) installs the package on a CPU-only
   machine, so it fails for CUDA packages before it writes the source file name.
2. The job mounts the host's `/usr` and passes `GITHUB_TOKEN`. Both break our rules.
3. The base image points apt at a mirror (`mirror.nl.leaseweb.net`) and R at
   `p3m.dev`. Neither is on our egress list.

Confidence: high for what the files say; medium for what will happen at run
time (nothing has been run).

## Sources read

| Repo | Ref | Commit |
|------|-----|--------|
| `r-universe-org/workflows` | `v3` | `b702205848dde4d1277c8c7960528e52be86b87e` |
| `r-universe-org/actions` | `v12` | `3205d598e3e330f8cdca89b0856799e29963a3d6` |
| `r-universe-org/build-source` | default | `0248ab9d3f06d465e0f95c46d7eeb4210060b326` |
| `r-universe-org/base-image` | default | `5f671194ed7b1b40faba2bea09a6d6f7a8dfe2e5` |
| `Bioconductor/bioconductor_salt` | default | `6fc7358eddf07016cfb70611bc1d7e75ff0909d5` |

Nothing was copied. These were read only.

## How the r-universe Linux job is built

`.github/workflows/build.yml` has the jobs `source`, `linux`, `windows`,
`macos`, `wasm`, `bioconductor`, `ropensci`. The `linux` job:

- Name: `R-${{ matrix.r }} for Linux ${{ compiled && matrix.arch || '' }}`.
- Runs in a container: `ghcr.io/r-universe-org/base-image:${{ matrix.r }}`
  (`release` or `devel`). It always mounts `/usr:/host/usr`, and for the
  `bioconductor` organization it adds `--memory=12g --memory-swap=12g`.
- Steps, in order: `Prepare Linux system`, `Get dependences`,
  `Build package "<pkg>"`, `R CMD check`, `Store binaries`, `Conclude`.
- Artifact name: `package-linux-<r>-<arch>`. The source artifact is
  `package-source`.
- Conclude step name:
  `Conclude: linux-<r>-<arch>: <R version>: <checkstatus or FAIL>: <artifact id>`.

What each step does, as read from `actions`:

- `linux-prep`: starts `Xvfb`, sets `DISPLAY`, then downloads the
  `package-source` artifact. It needs a `source` job in the same run.
- `linux-deps`: runs `getdeps.R`. Installs R dependencies and runs
  `apt-get install` for `Config/pak/sysreqs` from `DESCRIPTION`.
- `linux-build`: `R CMD INSTALL --library=mylib --build`.
- `linux-check`: `R CMD check` (default `--no-manual --no-vignettes`), then
  `results.R` writes `CHECKSTATUS`.
- `store-package`: uploads the file, `pkgdata.txt`, `build.log`, and the
  `00install.out`, `00check.log`, `*.fail`, `*.Rout` files from `*.Rcheck`.

Those `*.Rcheck` files are the reporting artifacts we want.

## `checkstatus` values

`results.R` branches on `FAILURE`, `ERROR` and `WARNING`; any other value is
written through unchanged. The remaining values are expected to be `OK` and
`NOTE` (they come from R's `tools:::check_packages_in_dir_results`; not
confirmed here). `Conclude` shows `FAIL` when the check step produced no
status. The internal system should treat all five plus `FAIL` as valid.

## What assumes a CPU-only, GitHub-hosted machine

| Where | What | What we do |
|-------|------|------------|
| `source` job, `build-source` | Runs `R CMD INSTALL` in a CPU image and exits on failure, before writing `SOURCEPKG`. A CUDA package cannot compile there. | Write our own small `source` job: clone at the approved commit, `R CMD build --no-build-vignettes`, upload `package-source`. |
| `source` job | Builds vignettes (`articles` input, or `SKIP_VIGNETTES`). GPU vignettes need the GPU. | Skip them there; build them in the GPU job. |
| `linux` job `volumes` | `/usr:/host/usr` | Remove it. It exposes the host's `/usr` (see ADR 0003). |
| `linux` job `options` | `--memory=12g` for Bioconductor | Set to fit the package. RbowtieCuda needs about 16 GB to compile. |
| step `env` | `GITHUB_PAT: ${{ secrets.GITHUB_TOKEN }}` | Remove (rule 2). Risk: unauthenticated GitHub API calls from `remotes` hit rate limits. |
| `linux-check` | `--no-vignettes` default | Pass `checkargs` without it so vignettes run on the GPU. Test this. |
| All `uses:` | `@v12`, `@v3`, `@master` | Pin by SHA (rule 3). See the next section. |
| Everything | Triggers `push`, `workflow_dispatch` | Only `workflow_dispatch` and `schedule` (rule 5). |

## Pinning limits and upstream changes

Pinning `r-universe-org/actions` by SHA pins its `action.yml` files, but
those call `actions/download-artifact@v8` and `actions/upload-artifact@v7`
by tag. We cannot pin those from our workflow. Also, `v12` (actions) and
`v3` (workflows) are branches, not tags, so Dependabot cannot report changes
to them.

Proposed in ADR 0005: copy the six actions we use (the five above plus
`bioc-check`) into `actions/`, pin the inner actions ourselves, record the
upstream commit, and run a weekly workflow on a GitHub-hosted runner that
opens an issue when upstream changes. A maintainer reviews each change.

## Decisions (2026-12-08)

- Follow the r-universe data-package pattern. In
  `actions/before-build/package.sh`, a package with `type = data` gets
  `skip=windows,macos,wasm`. What remains is `source`, `linux` and
  (for Bioconductor) `bioconductor`. GPU builds run the same set, with
  Linux limited to `x86_64`.
- Keep the BiocCheck job (`bioc-checks` artifact, `Conclude: bioc-checks`).
  It needs no GPU, so it runs on a GitHub-hosted runner, not on the GPU host.
  To test: whether `bioc-check` needs the package installed, which fails
  without CUDA on that runner.
- R versions follow Bioconductor: R 4.7 for devel and R 4.6 for release.
  BiocStaging submissions follow Bioconductor devel, so they get one Linux
  GPU job on R 4.7 (`devel`), `x86_64` only. Scheduled packages already in
  Bioconductor are built for devel (R 4.7) and release (R 4.6), the same
  two-job shape as the r-universe Linux matrix. This needs one CUDA image per
  R version, each pinned by digest. Not decided: whether scheduled packages
  run both versions on every run.
- `bioc-check` does not need the package installed. The r-universe
  `bioconductor` job only runs `linux-prep`, `linux-deps` (dependencies) and
  `bioc-check`, and `bioccheck.R` runs `BiocCheck()` on the source tarball.
  It runs fine without CUDA. (Confirmed from the sources, not run.)
- The actions are copied and tracked as in ADR 0005 (proposed), if
  r-universe permits copying (see "License" below).

## Ways to get CUDA into the container

| Option | What it is | Fits r-universe steps? | Notes |
|--------|-----------|------------------------|-------|
| A. `base-image` + CUDA toolkit (recommended) | Our image: `FROM ghcr.io/r-universe-org/base-image@sha256:...`, add `cuda-toolkit`, `libthrust-dev`, `libcub-dev` | Yes, no step changes | Ubuntu 26.04, current R. Image is large; r-universe asks to keep theirs small, so we do not ask them to add CUDA. |
| B. `bioconductor_salt` `*-nvidia-noble` | Existing Bioconductor image from `nvcr.io/nvidia/cuda:13.2.1-devel-ubuntu24.04`, BBS layout with a `biocbuild` user | Partly. It is built for BBS, so R, repos and paths differ from r-universe | Experimental per its README. Reuse would bring BBS conventions back. |
| C. `nvcr.io/nvidia/cuda` + install R | Start from NVIDIA, add R and system libraries | Only if we recreate `Rprofile.site`, `Renviron.site`, `Xvfb`, `lsb_release` | Most work and most drift from r-universe. |

CUDA package choices on Ubuntu 26.04:

- Ubuntu archive `nvidia-cuda-toolkit`: version 12.4.1, in `multiverse`.
- NVIDIA's own repository for `ubuntu2604`: newer, currently CUDA 13.3.
- Do not mix the two (the install guide linked below warns about it).

The host needs only the NVIDIA driver and the NVIDIA Container Toolkit; the
CUDA toolkit does not need to be installed on the host. The driver must be new
enough for the toolkit version in the image (NVIDIA's compatibility table;
check when choosing the version).

Open build question: whether nvcc 12.4 or 13.x accepts the compiler
(GCC) that Ubuntu 26.04 ships. Not checked. RbowtieCuda needs C++20.
A test build of the image answers this.

## Changes to the job (sketch, not final)

```yaml
linux:
  needs: [validate, source]
  runs-on: [self-hosted, gpu]            # runner group, see design.md
  permissions:
    contents: read
  name: R-${{ matrix.r }} for Linux GPU ${{ matrix.arch }}
  container:
    image: <our-cuda-image>@sha256:<digest>
    options: --gpus all --memory=<limit>
    # no volumes
  steps:
    - name: "Prepare Linux system"       # linux-prep, pinned by SHA
    - name: "Get dependences"            # linux-deps, no GITHUB_PAT
    - name: Build package "<pkg>"        # linux-build
    - name: "R CMD check"                # linux-check, checkargs: --no-manual
    - name: "Store binaries"             # store-package, name: package-linux-gpu-<r>-<arch>
    - name: "Conclude: linux-gpu-<r>-<arch>: <R>: <checkstatus or FAIL>: <id>"
```

GitHub's container `options` pass through to `docker create`, except
`--network` and `--entrypoint`, which are not supported. So `--gpus all`
should be allowed, but I have not confirmed it on a self-hosted runner.
Because `--network` is not available, network limits for the job must come
from the host or VM, not from the workflow.

## License

In the clones, `r-universe-org/actions`, `workflows` and `base-image` have no
license file and no license text in their README. `build-source` has an MIT
`LICENSE`. I could not read the license shown on GitHub (API access to those
repositories is not enabled in this session), so this is from the files only.
Without a license, copying is not clearly permitted. Using the actions by
reference (not copying) does not need a license from us. Ask the r-universe
maintainers for permission or a license before copying (ADR 0005).

## Effect on the egress allow-list

The base image and r-universe profiles reach hosts that `docs/design.md`
control 8 does not list:

- `mirror.nl.leaseweb.net`: the base image rewrites apt sources to it.
  Our image can restore the Ubuntu mirrors, or we add the host.
- `p3m.dev`: CRAN binaries (`Rprofile.site`). Needed unless we use
  `cloud.r-project.org` only, which means slower source installs.
- `ctan.math.illinois.edu` (and TinyTeX downloads): only if a package needs
  missing LaTeX packages while building vignettes.
- `github.com`: `getdeps.R` falls back to `remotes` for missing packages.

The allow-list stays the starting point; these are the first additions to
expect.

## Not covered

- `Bioconductor/BBS`: GitHub blocks reading the code tree. Only the README,
  blog post and docs have been used for `GPU_reliance`.
- `Bioconductor/BiocContributions`: not read yet.
- Nothing was run: no image build, no runner, no `--gpus all` test.

## Open questions

1. Do scheduled packages run on both R 4.7 and 4.6 every time?
   (BiocStaging submissions run R 4.7 only.)
2. CUDA version for the image, and the driver version on the Jetstream2 GPU.
3. Does GCC on Ubuntu 26.04 work with that nvcc, and does RbowtieCuda build?
4. Can rootless Docker run `--gpus all` for runner container jobs? (Toolkit
   needs extra settings for rootless; test on the VM.)
5. Which memory limit and timeout for the job?

## Resources

- [NVIDIA Container Toolkit install guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.13.1/install-guide.html):
  host needs only the driver; `nvidia-ctk runtime configure`; `--gpus all`.
  (Older release of the guide; use the current one when setting up the host.)
- [GitHub: run jobs in a container](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/run-jobs-in-a-container):
  `options`, `--network` and `--entrypoint` unsupported.
- [GitHub: customize containers on self-hosted runners](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/customize-containers):
  job hooks (public preview), `ACTIONS_RUNNER_REQUIRE_JOB_CONTAINER`.
- [NVIDIA CUDA repository for Ubuntu 26.04](https://packages.nvidia.com/release/cuda/resolute/)
  and [Ubuntu `nvidia-cuda-toolkit` (resolute)](https://packages.ubuntu.com/hu/source/resolute/nvidia-cuda-toolkit).
- [How to install CUDA on Ubuntu 26.04](https://linuxize.com/post/how-to-install-nvidia-cuda-toolkit-on-ubuntu-26-04/):
  archive and NVIDIA packages should not be mixed.
- [bioconductor_salt](https://github.com/Bioconductor/bioconductor_salt):
  `build_ghcr.yaml` builds the `nvidia-noble` image.
- [r-universe workflows](https://github.com/r-universe-org/workflows),
  [actions](https://github.com/r-universe-org/actions),
  [base-image](https://github.com/r-universe-org/base-image),
  [build-source](https://github.com/r-universe-org/build-source).
