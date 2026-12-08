# 0001. Run only accepted Bioconductor packages that declare GPU_reliance, and approved submissions that declare it

- Status: Proposed
- Date: 2026-10-15
- Deciders: TBD
- Supersedes: none
- Superseded in part by: 0004 (the approval mechanism in decision item 3; updated 2026-12-08)

## Context

GPU runners are self-hosted machines run by Bioconductor and partner
institutions. Any code that runs there runs on hardware we are responsible
for. On GitHub-hosted runners, an untrusted package costs little. On our own
hosts it can cost a lot.

Which packages run today:
- BBS runs the `bioc-gpu` build on packages in the Bioconductor git tree
  whose `.BBSoptions` has `GPU_reliance: required` or `optional`.
  - These are packages that have already been reviewed and accepted.
  - `BBS-prerun.py:41-53`, `bbs/parse.py:410-430`.
- New submissions go through `Bioconductor/BiocContributions`.
  - They are registered in the `biocstaging` universe by
    `clone_and_register.py` once the submitter comments `accept-policies`.
  - There is no reviewer approval before the first build.
  - That is acceptable on GitHub-hosted runners. It is not acceptable on GPU
    hosts.

## Decision

1. **Scheduled runs** build only packages that meet both conditions:
   - they are in the Bioconductor universe (accepted packages), and
   - their `.BBSoptions` declares `GPU_reliance` as exactly `required` or
     `optional`, the same rule BBS uses.

   No human approval is needed per run, because the package set is already
   reviewed.
2. **Manual runs** (`workflow_dispatch`) of a package that is on that list
   need no extra approval.
3. **The only other packages that run** are submissions in `biocstaging`
   that have been approved and that declare `GPU_reliance` at the approved
   commit (the same rule as item 1). Approval alone is not enough.
   - The approval is `/approve` from a member of
     `Bioconductor/packagereviewers` on the submission's BiocContributions
     issue, as described in ADR 0004. This replaces the GitHub Environment
     (`gpu-untrusted`) with required reviewers that this ADR first proposed.
   - The approval applies to a specific package and commit.
   - Any other package is blocked. That includes a package that is neither on
     the list in item 1 nor a submission, an approved submission that does
     not declare `GPU_reliance`, and a manual run of any of these. The
     approval process applies only to submissions.
4. Submissions are never built on GPU runners automatically, from issue
   events or from labels.
5. Changes to this repo's workflows need review (branch protection plus
   CODEOWNERS). A changed workflow is a changed policy.

## Options considered

1. **Allowlist from `.BBSoptions` plus an approval gate for exceptions**
   (chosen; the gate is described in ADR 0004).
   - It keeps today's trust boundary, which is accepted packages only.
   - It keeps a reviewed path for submissions.
2. **Build every `biocstaging` submission that declares `GPU_reliance`.**
   - This would match the r-universe flow for CPU builds.
   - However, a new contributor could put arbitrary code on our hosts with no
     review. Rejected.
3. **Require approval on every run, including scheduled runs.**
   - Environment protection applies to every job that references the
     Environment, so scheduled runs would block waiting for a human.
   - Rejected for the allowlisted set.
4. **A label on the submission issue triggers a GPU build.**
   - It needs an `issues` trigger on a workflow that reaches GPU runners,
     which breaks the trigger rule.
   - Rejected. A reviewer can run `workflow_dispatch` instead.

## Consequences

- The workflow has two paths:
  - a scheduled path for allowlisted packages, with no approval,
  - a path for approved submissions, started with `workflow_dispatch` after
    `/approve` on the BiocContributions issue, with input checks (ADR 0004).

  The selector decides which path a package takes.
- The selector's matching rule must stay byte-for-byte compatible with BBS.
  Tests should cover `Required`, a trailing space in the key, a missing file
  and `#` comments.
- Submitters of GPU packages wait for a reviewer before their first GPU
  result.

## Open questions

- Is the list of packages read from the universe API or from the registry?
- Does a package that is accepted but marked `optional` need GPU runs on every
  schedule, or only when it changes?
