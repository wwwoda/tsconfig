# Secret scanning

The `Secret scan` workflow runs the `secret-scan` job on GitHub-hosted
`ubuntu-24.04` for every pull request, branch or tag push, and merge group.
There are no path filters, so documentation-only changes are included.
It has read-only repository permissions and no application secrets.

The generated files and their source revision are recorded in
[`provenance.json`](../provenance.json). Do not edit the generated workflow or
runtime by hand. Request a reviewed source update and replace the whole generated
distribution, then verify every recorded digest. CODEOWNERS protects both the
distribution and its provenance.

The workflow reads the scanner runtime from the actual base for PRs targeting
the default branch, and from the previous revision for default-branch pushes.
Feature/tag pushes and PRs targeting other branches use the fetched default
branch runtime. New default-branch bootstrap is rejected. Candidate runtime,
policy and exception edits do not authorize themselves. Candidate repository
contents are inspected as data. The scanner download has a pinned version and
verified archive and binary SHA-256 digests.

Changes to the scanner workflow, policy, version pins, exception records and
CODEOWNERS require review by @wolfgangschaefer or @davidmondok. Only these
maintainers may approve an exception. An existing fixture or inline allow
comment is not approval.

An exception must identify the exact finding fingerprint and record its rule,
path, reason, approver, approval date and approval reference. Never include a
secret value in an exception record. Do not use a directory-wide exclusion or
turn history findings into a baseline. The distributed exception list is empty.

The scanner is separate from the published TypeScript configuration. Scanner
changes must preserve the package files, runtime configuration and release
process. Detector test fixtures stay in disposable local repositories; do not
push them to demonstrate a failure.

## Review and enforcement

CODEOWNERS alone does not enforce review. Repository protection must separately
require a pull request, code-owner approval and a successful `secret-scan` check
for the current head. That platform change needs a separate approved plan.

A repository workflow can be edited or removed. Another GitHub Actions workflow
can also emit a check with the same name. Binding the check to GitHub Actions
does not distinguish those workflows. Human review of protected scanner files
is part of this design; the workflow is not an independent server-side gate.

CI checks run after upload. Local commit and push checks are the intended
pre-upload barrier, but people controlling their machine can bypass hooks.
Neither layer guarantees that every secret is detectable.

## Public distribution and bootstrap

This public repository must use a generated, pinned scanner distribution with
reviewable provenance and file digests. CI must not fetch private repositories,
use a personal access token or inherit application secrets. It must not execute
candidate repository scripts or trust candidate policy and exception changes.

The first scanner pull request has no approved base-branch scanner. The
generated workflow must fail closed when that trusted runtime is absent; it
must not fall back to executing the candidate runtime. The first PR therefore
cannot demonstrate a passing ordinary trusted-base gate.

Validate steady-state behavior in disposable repositories with an explicitly
trusted base, or through a separately reviewed controlled validation. Record
that evidence separately from the actual PR check. Neither simulation nor a
bootstrap validation establishes that required review and checks are active.
Review and validate the distribution before it becomes trusted base policy.

Before requiring the check, record its actual emitted name and source, and
verify ordinary and documentation-only pull requests, branch and tag pushes,
and public fork behavior. Record missing, failed, stale and spoofed-check limits
without treating an untested case as passed. Enable merge-queue support before
using a merge queue.

## Initial pilot evidence

The initial [push run](https://github.com/wwwoda/tsconfig/actions/runs/47649723483)
emitted `secret-scan` from GitHub Actions (App ID `15368`) on `ubuntu-24.04`.
It failed with `trusted runtime missing; reviewed bootstrap required`, as
expected while the default branch has no approved runtime. This is bootstrap
refusal evidence, not a successful detector run or installed merge protection.

The corrected scanner is pinned in `provenance.json`. Its local acceptance
checks cover staged partial changes, intermediate commits, merge/tag cases,
candidate-runtime rejection and fail-closed missing inputs. Independent tests
of the exported runtime also verify that candidate ignore files cannot suppress
findings, event branch and lightweight-tag names are scanned, clean events pass,
and empty pre-push input is a no-op while malformed input is blocked.
Historical source merges retain their own commit scope: a proposed-tree
path-only approval or an earlier blob approval cannot approve them. Local
PR and merge-group tests check this boundary and explicit commit fingerprints
using disposable synthetic approvals; none are shipped in the distribution. The staged pilot
files and complete introduced commit range are checked with the pinned scanner.
No detector fixtures were uploaded. Actual fork execution and enforced blocking
of absent, stale or spoofed checks remain unverified.
