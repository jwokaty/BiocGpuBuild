# GPU runner security checklist

Status: draft, 2026-12-08.
Scope: the GPU build machines that run packages from BiocStaging and the Bioconductor universe through GitHub Actions.

How to use this list: check an item off when it is done, and add the date and the person's name. Items marked **(verify)** have not been confirmed and need a test or a check of the documentation before relying on them.

## 1. Decisions this checklist assumes

- [ ] A GPU build of a BiocStaging package needs approval. A member of the `Bioconductor/packagereviewers` team approves it with `/approve` on the package's BiocContributions issue, which is marked with the `administration required` flag. (decided; whether the flag can be used for this is still to be confirmed)
- [ ] Packages already in the Bioconductor universe that declare `GPU_reliance` run on a schedule without approval. (decided, as in ADR 0001)
- [ ] A BiocStaging package is built on a GPU only after its standard BiocStaging build passed, it declares `GPU_reliance`, and it is approved. The approval applies to one commit. (decided)
- [ ] A package that is neither on the scheduled list nor an approved BiocStaging submission that declares `GPU_reliance` is refused, including manual runs. Approval applies only to submissions. (decided)
- [ ] A package whose BiocStaging issue is closed without the `package accepted` label is removed from the GPU list, and its queued runs are cancelled. (decided)
- [ ] Job containers can reach only the hosts in `docs/design.md` control 8. Hosts are added through reviewed changes, and the rule can be loosened later by a recorded decision. (decided, as in ADR 0003)
- [ ] An internal system pulls the results from GitHub artifacts. The GPU VM does not connect to any internal system. (decided)
- [ ] No review or scan can prove a package is safe. Isolation of the machine is the main protection. (assumed)
- [ ] BiocStaging packages run on a dedicated Jetstream2 VM, not on a machine used by lab members. (proposed)

ADR 0004 (Proposed) records the approval mechanism (`/approve` on the BiocContributions issue) and the pull model for results. It replaces the approval mechanism in ADR 0001, which describes a GitHub Environment with required reviewers. Until ADR 0004 is accepted, the two differ.

## 2. Jetstream2 VM and allocation

- [ ] Create a new VM for BiocStaging packages. Do not reuse the existing BBS GPU instance (see section 13).
- [ ] Use a separate Jetstream2 allocation if possible. Everyone on an allocation has access to all of its resources.
- [ ] Remove people who no longer need access from the allocation.
- [ ] Create a dedicated security group for this VM. Do not edit the default group.
- [ ] Do not use the Exosphere default security group unchanged. It allows all inbound traffic.
- [ ] Allow inbound SSH only from named administrator addresses. Allow no other inbound traffic.
- [ ] Keep in mind that Jetstream2 filters traffic between VMs on the hypervisor, so the security group rules decide what is reachable, even inside the same subnet.
- [ ] Turn on a host firewall. Jetstream2 instances do not have one by default.
- [ ] Do not store OpenStack credentials, `openrc` files, or SSH keys for other hosts on the VM.
- [ ] Rebuild the VM from a documented image on a schedule, and after any suspected compromise. Do the rebuild from outside the VM.
- [ ] Name an owner for the allocation and its renewal, and write the name in the runbook.

## 3. Host operating system (Ubuntu)

- [ ] Enable automatic security updates.
- [ ] Hold the NVIDIA driver packages out of automatic updates. Update drivers on a planned date with a reboot and a test GPU job afterwards.
- [ ] Use key-only SSH, no root login, and a short list of named administrators.
- [ ] Create a separate account for the runner. It is not in the sudo group and is not used for anything else.
- [ ] Keep AppArmor enabled.
- [ ] Do not install anything on the VM that is not needed for the runner.

## 4. Container engine

- [ ] Install Docker Engine from Docker's apt repository, not from snap.
- [ ] Prefer rootless Docker for the runner account. Test it on the VM before deciding. **(verify)**
- [ ] Rootless mode needs cgroup v2 for CPU and memory limits. Without it, the limit flags are ignored. Confirm the limits actually apply.
- [ ] Ubuntu 24.04 restricts unprivileged user namespaces. The `docker-ce-rootless-extras` deb package includes the AppArmor profile that Docker needs. An install through the script needs the profile added by hand.
- [ ] Do not run Docker-in-Docker in rootless mode for jobs. It requires `--privileged`.
- [ ] Run job containers without `--privileged`.
- [ ] Never mount the Docker socket into a job container.
- [ ] Use `--security-opt=no-new-privileges` and drop all capabilities that jobs do not need.
- [ ] Keep Docker's default seccomp and AppArmor profiles on.
- [ ] Set memory, CPU, process-count and open-file limits for every job container. RbowtieCuda needs at least 16 GB of RAM to compile, so set the memory limit with that in mind.
- [ ] Mount no host directories into job containers, except the job workspace.
- [ ] Use a read-only root filesystem where the build allows it.
- [ ] Keep Docker Engine updated.

## 5. GPU

- [ ] Install the NVIDIA Container Toolkit from NVIDIA's apt repository.
- [ ] For rootless Docker, configure the runtime with the user-level `daemon.json` and set `no-cgroups` as described in NVIDIA's installation guide.
- [ ] Check that `--gpus device=N` really limits which GPU a container can see in rootless mode, because `no-cgroups` changes how device access is controlled. **(verify)**
- [ ] Run one job per GPU at a time.
- [ ] Check that GPU memory is cleared between jobs, and reset the device if it is not. **(verify)**
- [ ] After each job, check for processes still using the GPU, and stop them.
- [ ] Record the driver and CUDA versions in every job summary.
- [ ] The job image needs the CUDA development toolkit, because RbowtieCuda compiles CUDA code. Keep the image as small as that allows.
- [ ] Pin images by digest and rebuild them on a schedule.
- [ ] Scan images for known vulnerabilities.

## 6. Network

- [ ] Block outbound traffic from job containers to private address ranges, link-local addresses and the VM itself.
- [ ] Block access to the cloud metadata address (`169.254.169.254`) from job containers.
- [ ] Allow outbound traffic only to the hosts in `docs/design.md` control 8: GitHub (actions, artifacts, `ghcr.io`), `*.r-universe.dev`, CRAN and Bioconductor mirrors, Ubuntu apt mirrors, and `nvcr.io` if the image comes from there. Block everything else.
- [ ] Filter by domain with a proxy or DNS filtering on the VM. Jetstream2 security groups filter by address only, and the addresses of these hosts change.
- [ ] Make the proxy the only route for job containers, and block direct outbound connections from containers.
- [ ] Log denied requests, and make the denied host visible in the job log.
- [ ] Add a host only through a pull request that states the reason and is reviewed by the code owners. Hosts that packages may need include `zenodo.org`, the AnnotationHub and ExperimentHub data hosts, NCBI and Ensembl.
- [ ] Loosening the rule needs a named decision-maker and a short ADR. The fallback is to block only internal addresses and a list of protected public addresses, and allow the rest.
- [ ] Allow no inbound connections to job containers.
- [ ] With rootful Docker: put host rules in the `DOCKER-USER` chain. The `ufw` firewall does not filter container traffic. Do not edit Docker's own rules. Rules differ if Docker uses its nftables backend.
- [ ] With rootless Docker: container traffic leaves the VM as traffic from the runner account's processes, so host rules need to match that account instead of the Docker bridge. **(verify)**
- [ ] Test from inside a job container that these addresses are unreachable: an internal address, the metadata address, another VM in the allocation.
- [ ] Keep these blocks even if the rule is loosened: internal addresses, the metadata address, and the public addresses of other build machines and allocation VMs. Check that those other machines accept connections only from named addresses, not from "anything on Jetstream2".

## 7. GitHub runner

- [ ] Register runners as ephemeral (one job per runner), either with `--ephemeral` or just-in-time registration through the REST API.
- [ ] Put the runners in a runner group limited to the GPU workflow repository.
- [ ] Use runner labels so jobs for BiocStaging packages run only on the dedicated VM.
- [ ] Keep no registration token on the VM after registration.
- [ ] Update the runner software on a schedule. GitHub stops sending jobs to a runner that is more than 30 days out of date.
- [ ] If automatic runner updates are turned off, record who does the updates.
- [ ] Send runner logs to a place outside the VM before going to production.
- [ ] Jobs wait up to 24 hours when no runner with the label is online. Set timeouts and cancel superseded runs.

## 8. Workflow repository

- [ ] Allow only `workflow_dispatch` and `schedule` triggers on workflows that use the GPU runners. No `pull_request`, no fork-triggered events.
- [ ] If a BiocContributions workflow handles `/approve` and then starts the GPU workflow with `workflow_dispatch`, the GPU repository checks the inputs itself: the package is in BiocStaging, the commit is the one its standard build passed on, the issue has the flag, and the approver is a member of `Bioconductor/packagereviewers`. It does not trust the inputs.
- [ ] The token that reads team membership is used only by a validation job on a GitHub-hosted runner. The GPU job receives only the result of that check.
- [ ] The token that BiocContributions uses to start the GPU workflow can do nothing else, and it is stored where only the approval workflow can read it.
- [ ] Set the default `GITHUB_TOKEN` permission to read-only, and raise it per job only where needed.
- [ ] The job that runs package code has no secrets.
- [ ] Use CODEOWNERS and branch protection for `.github/workflows/` and the runner scripts.
- [ ] Keep write access to the repository to a small group. Anyone with write access can read the repository's secrets.
- [ ] Pass values from issues, package names and DESCRIPTION fields to scripts through environment variables. Never insert them directly into shell commands.
- [ ] Check repository URLs and refs against an allowed pattern before use.
- [ ] Pin third-party actions by commit SHA, including the r-universe actions.
- [ ] Secret redaction in logs is not guaranteed, so keep secrets out of jobs that run package code.

## 9. Limits and abuse controls

- [ ] One GPU run per package per commit.
- [ ] A daily maximum number of GPU runs per package.
- [ ] A maximum number of queued runs overall.
- [ ] A job timeout (120 minutes planned) and a timeout per step.
- [ ] A disk quota for job workspaces and Docker storage, on its own filesystem.
- [ ] Maximum size for logs and artifacts.
- [ ] A pause switch, such as one repository variable that stops all new GPU runs. Test it.
- [ ] A way to block a package or maintainer if needed.

## 10. Package checks (advisory only)

These checks raise warnings for a person to read. They do not make a package safe.

- [ ] The standard BiocStaging build passed at the commit being built.
- [ ] Flag install-time scripts (`configure`, `Makevars`) that download files or run shell commands.
- [ ] Flag compiled binaries committed to the repository.
- [ ] Flag `Remotes` in DESCRIPTION and dependencies from outside CRAN and Bioconductor.
- [ ] Flag unusually large packages.

## 11. Results and publishing

- [ ] The job that runs package code only creates the artifact bundle.
- [ ] The GPU job uploads results as a GitHub artifact. An internal system pulls them. The GPU VM does not connect to it.
- [ ] The internal system uses a read-only token limited to this repository.
- [ ] The pulling side checks `summary.json` against the schema and ignores anything unexpected.
- [ ] Set artifact retention explicitly.
- [ ] Review logs for secrets or internal addresses before they are made public.

## 12. Monitoring and incident response

- [ ] Keep logs from the VM and runners outside the VM.
- [ ] Alert on jobs that exceed the timeout, unusual outbound traffic, low disk space and GPU processes left running.
- [ ] Write an incident procedure: use the pause switch, de-register runners, rebuild the VM, rotate tokens, review the artifacts and logs, tell the people who need to know.
- [ ] Name who gets the alerts and who runs the procedure.
- [ ] Test the procedure once before production.

## 13. Existing BBS GPU instance on Jetstream2

This instance is not containerized. BBS builds run directly on the host.

- [ ] Do not register a GitHub runner on this instance.
- [ ] Keep it running for BBS GPU builds until the new GPU workflow gives comparable results.
- [ ] Record its OS, driver and CUDA versions and installed system packages, to use in the new image.
- [ ] List the accounts that can log in and the credentials and keys stored on it. Remove or rotate them when it is retired or rebuilt.
- [ ] Confirm which packages it builds today (the BBS manifest) and who can change that list.
- [ ] Decide whether to retire it, or rebuild it from scratch as a containerized runner host for accepted packages.

## 14. Items to confirm

- [ ] r-universe removes a package on the next sync when it is removed from the universe.
- [ ] How to link a BiocStaging package to its issue.
- [ ] Whether the institution that hosts each machine requires approval to run third-party code.
- [ ] GPU flavors available in the Jetstream2 allocation (full GPU or a share) and their memory.
- [ ] Whether the `administration required` flag can be used to mark issues that need `/approve`.
- [ ] How to enforce the domain list on the VM (proxy or DNS filtering).
- [ ] Who runs the internal system that pulls results, and who owns its token.
- [ ] The items marked **(verify)** above.

## 15. Resources

Links were found through search on 2026-12-08. The GitHub hardening guide was checked through GitHub's Enterprise Server copy, and the current page may sit under a slightly different path.

GitHub Actions
- Self-hosted runners (ephemeral runners, autoscaling, updates): https://docs.github.com/en/actions/reference/runners/self-hosted-runners
- Security hardening for GitHub Actions: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions

Docker
- Rootless mode: https://docs.docker.com/engine/security/rootless/
- Rootless troubleshooting (AppArmor, cgroups): https://docs.docker.com/engine/security/rootless/troubleshoot/
- Rootless tips (resource limits): https://docs.docker.com/engine/security/rootless/tips/
- Packet filtering and firewalls (including ufw): https://docs.docker.com/engine/network/packet-filtering-firewalls/
- Docker with iptables (`DOCKER-USER`): https://docs.docker.com/engine/network/firewall-iptables/
- OWASP Docker security cheat sheet: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html

NVIDIA
- Container Toolkit installation and rootless setup: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

Jetstream2
- Security FAQ: https://docs.jetstream-cloud.org/faq/security/
- Firewalls on instances: https://docs.jetstream-cloud.org/general/firewalls/
- Security groups in Horizon: https://docs.jetstream-cloud.org/ui/horizon/security_group/
