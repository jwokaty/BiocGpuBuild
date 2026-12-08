# 0004. Approve GPU builds of submissions with `/approve` on the BiocContributions issue, and collect results by pulling

- Status: Proposed
- Date: 2026-12-08
- Deciders: TBD
- Supersedes: the approval mechanism in ADR 0001 (decision item 3)

## Context

- ADR 0001 requires approval before a submission in `biocstaging` runs on a
  GPU runner. It does this with a GitHub Environment (`gpu-untrusted`) with
  required reviewers.
- ADR 0002 notes that on a personal account, Environments with required
  reviewers are available only on public repositories.
- Reviewers already work in the BiocContributions issue for each submission.
  Per ADR 0001, a package is registered in `biocstaging` automatically once
  the submitter comments `accept-policies`, and gets a standard build first.
  That build fixes the commit.
- When a package is accepted, its `Bioconductor/BiocStaging` issue gets the
  `package accepted` label and is closed. An issue closed without that label
  means the package was not accepted.
- Package code runs inside the GPU job container. Anything the container can
  reach, the package can reach. Results still have to get to an internal
  system.

## Decision

Submissions run on the GPU only after a member of the
`Bioconductor/packagereviewers` team approves them on the BiocContributions
issue. Results are collected by an internal system
that pulls them from GitHub.

1. **Eligibility.** A `biocstaging` package is eligible for a GPU build when
   all of these hold:
   - its standard build passed at a commit,
   - that commit is approved (item 2),
   - its `.BBSoptions` at that commit declares `GPU_reliance` as exactly
     `required` or `optional` (the same rule as ADR 0001), and
   - its issue is open.
2. **Approval.** A member of the `Bioconductor/packagereviewers` team
   comments `/approve` on the package's BiocContributions issue. The issue is
   marked with the `administration required` flag (to be confirmed, see Open
   questions). After approval, the package becomes visible to the GPU
   selector, which reads `GPU_reliance` at the approved commit. A package
   that does not declare it at that commit is not built.
3. **Starting the run.** A BiocContributions workflow checks who commented,
   then starts `build.yml` in this repository with `workflow_dispatch`. The
   inputs are the package name and the commit SHA. No workflow in this
   repository that can reach a GPU runner uses an issue trigger, so
   `CLAUDE.md` rule 5 still holds.
4. **Checks in this repository.** `build.yml` does not trust its inputs. It
   confirms that:
   - the package is in `biocstaging`,
   - the commit is the one its standard build passed on,
   - `.BBSoptions` at that commit declares `GPU_reliance` as exactly
     `required` or `optional`,
   - the issue is open and has the flag, and
   - the approver is a member of `Bioconductor/packagereviewers`.
5. **One commit.** An approval applies to one commit. A new commit needs a
   new approval.
6. **Dispatch token.** The token BiocContributions uses can start this
   workflow and do nothing else. It is stored where only the approval
   workflow can read it.
7. **Removal.** Each scheduled run recomputes the eligible `biocstaging`
   packages. A package whose issue was closed without `package accepted` is
   dropped, and its queued runs are cancelled. A reopened issue makes the
   package eligible again after a new standard build and a new approval.
   Accepted packages follow the scheduled flow for packages in the
   Bioconductor universe (ADR 0001, decision item 1), with no approval.
8. **Everything else is blocked.** A package that is neither on the
   scheduled list (ADR 0001, decision item 1) nor an approved `biocstaging`
   submission that declares `GPU_reliance` is not built. Approval alone is
   not enough. The input checks in item 4 refuse manual runs of
   such packages. The approval process applies only to submissions.
9. **Results.** The GPU job uploads its results as a GitHub artifact. An
   internal system pulls them with a read-only token limited to this
   repository. The GPU host does not connect to any internal system. The
   pulling side checks `summary.json` against the schema and ignores
   anything unexpected.

## Options considered

1. **`/approve` on the BiocContributions issue** (chosen).
   - Reviewers stay in the place where they already work.
   - It does not depend on Environments being available.
   - It needs a new workflow and a token in a repository that already holds
     powerful secrets (ADR 0002), so this repository must validate
     everything it receives.
2. **GitHub Environment with required reviewers** (ADR 0001).
   - GitHub enforces it.
   - Approvals happen in a second place, and Environments may not be
     available on a private personal repository.
3. **A label on the issue starts a GPU build.**
   - It needs an `issues` trigger on a workflow that reaches GPU runners.
   - Rejected, as in ADR 0001.
4. **The GPU job or host sends results to the internal system.**
   - Package code could reach the internal system too.
   - Rejected.
5. **A publish job on a separate trusted runner inside the internal network.**
   - It would work if pulling is not possible.
   - It adds a second runner to secure. Kept as a fallback.

## Consequences

- BiocContributions needs a new workflow for `/approve` and a dispatch token.
- This repository needs input checks and a way to learn the status of the
  standard build for a commit.
- Submitters of GPU packages wait for a reviewer before their first GPU
  result.
- The internal system needs a token and a schedule for pulling artifacts.
- ADR 0001 needs updating to match this ADR.
- ADR 0002 refers to ADR 0004 as the candidate for the image choice. That
  candidate becomes ADR 0006 (ADR 0005 is about the r-universe actions).
- We revisit this if the flag cannot be used, or if the pulling system
  cannot be built.

## Open questions

- Can the `administration required` flag be used to mark issues that need
  `/approve`? If not, which marker should be used? This is to be asked of the
  BiocContributions maintainers.
- Is the approval process specific to GPU builds, or general to
  submissions? The answer decides whether `/approve` is used for other
  purposes too.
- Should an approver be barred from approving their own submission?
- Which token reads team membership, and where is it stored? The plan is the
  validation job in this repository (ADR 0002).
- How does BiocContributions start the workflow: a fine-grained token or a
  GitHub App?
- How does this repository learn the commit and status of a package's
  standard build in `biocstaging` (the r-universe API, or another source)?
- Do pending approvals expire?
- Who runs the internal system that pulls results, and who owns its token?
