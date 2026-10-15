# 0003. Use ephemeral, single-job runners with GPU-only container access

- Status: Proposed
- Date: 2026-10-15
- Deciders: TBD
- Supersedes: none

## Context

- Packages run arbitrary R and C/C++/CUDA code during install, build and
  check.
- In BBS, builds run directly on long-lived hosts as `biocbuild`. On
  `amarone` they run inside a long-running container (`bbscontainer`) with
  `.ssh`, `.cache`, `.pyenv` and `BBS` mounted from the host.
  `Doc/GPU-enabled-builds.md` section 5.
- r-universe Linux jobs run in `ghcr.io/r-universe-org/base-image` with
  `/usr:/host/usr` mounted. On GitHub-hosted VMs that is harmless; on our
  hosts it would expose the host's `/usr`.
  - `linux-prep` deletes files under `/host/usr` for r-universe/bioc repos.
- `linux-deps` runs `apt-get install` for system requirements, so the job
  container needs root inside it.
- Each GPU host has one GPU.

## Decision

1. **Ephemeral runners.**
   - Each runner takes exactly one job (`--ephemeral` or just-in-time
     config). It is then destroyed and replaced by a host-side service that
     the host admins run.
   - Nothing persists between jobs: no workspace, R library, tool cache or
     container.
2. **Dedicated runner group.**
   - The GPU runners are in their own runner group, restricted to this
     repository and, where supported, to `build.yml` on the default branch.
   - Their labels (for example `self-hosted, linux, x64, gpu`) are not used
     by any other repo.
3. **Job container rules.**
   - Image pinned by digest.
   - `options: --gpus device=<n>` (or `all` on single-GPU hosts).
   - No `volumes:`, no host bind mounts, no Docker socket, no
     `--privileged`, no `--network host`.
   - The job is root only inside the container.
4. **Rootless runtime where possible.**
   - The runner service and container runtime run as an unprivileged host
     user (rootless Docker, or Podman with a Docker-compatible socket).
   - Otherwise, the runner user has the equivalent of root on the host.
5. **One job per GPU.** One runner per GPU, so jobs cannot overlap on a GPU.
6. **Restricted egress.** Allow only the hosts listed in `docs/design.md`
   (security control 8).
7. **We never handle registration credentials.** Host admins register
   runners. This repo contains no runner tokens, SSH keys or host
   credentials, and the people and agents working on it never ask for them.

## Options considered

1. **Ephemeral runner plus job container** (chosen). Clean state per
   package, and it matches the r-universe container model.
2. **A persistent runner on the host with a job container.**
   - The workspace and tool cache persist across jobs, so one package can
     tamper with the next.
   - Rejected.
3. **Persistent runner, no container** (closest to BBS).
   - Package code runs as the runner user on the host.
   - Rejected.
4. **A VM per job** (for example Jetstream2 instances created on demand).
   - Strongest isolation.
   - Needs cloud API credentials and adds startup cost.
   - Worth revisiting for hosts where that is available.
5. **Actions Runner Controller on Kubernetes with GPU nodes.**
   - Good isolation and scheduling.
   - Needs a cluster we don't have yet.
   - Revisit if hosts are consolidated.

## Consequences

- Host admins must run a small supervisor that re-registers an ephemeral
  runner after each job. They own its registration credential.
- Every job starts cold, so the image must already contain CUDA and the
  common build tools.
  - Dependency installation costs time on every run.
  - Caching would need to happen outside the job, through a read-only package
    mirror, never through a shared writable volume.
- If the runtime cannot run rootless, the institutions' approval to run
  third-party code matters more, and this ADR must say so explicitly before
  it is accepted.

## Open questions

- Docker or Podman on each host? Is rootless mode possible?
- Does the GitHub runner's `container:` support work with the chosen runtime
  (Podman's Docker-compatible socket has known gaps)?
- Can the target organization restrict a runner group to selected workflows?
- What egress rules can each host's network team change?
