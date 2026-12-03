# Dependency scanning and pinning

Applies to every Hostry code repo through the reusable workflows. Closes Phase 2 security review P2-M9 and Phase 1 code review L2.

## What runs

| Workflow | Tool | Pin | Where |
|---|---|---|---|
| `go-ci.yml` | `govulncheck` (call-graph analysis) | `govulncheck-version` input, default `v1.10.0`, installed with `go install ...@version`, verified by the Go module proxy and sum.golang.org (govulncheck publishes no binaries, so this is the equivalent of the sha256 check) | last step of the existing `go` job (about 20 s) |
| `ts-ci.yml` | `osv-scanner` (reads `pnpm-lock.yaml` and `package-lock.json`) | `osv-scanner-version` and `osv-scanner-sha256` inputs, checked with `sha256sum -c` like gitleaks | last step of the existing `ts` job (about 10 s; `pnpm install` has already run) |
| `gitleaks.yml` | gitleaks | version and sha256 inputs | unchanged |

Both are steps in the existing job, not new jobs, to save runner start-up on the Free plan. They run on pull requests and on push to `main`. Because the advisory databases move without a code change, an unrelated PR can turn red when a new advisory lands. The fix is the same as for any finding: bump the dependency (Dependabot opens that PR). Re-running the job does not help.

## Fail policy

**Go (`govulncheck`).** Fail only when both hold:
1. the vulnerable symbol is reachable from our code (a finding with a call trace, not merely an imported package or a required module), and
2. a fixed version exists (includes the Go standard library: the fix is a newer Go patch release, and `setup-go` reads the `go` line of `go.mod`, CI builds with the newest patch of that minor, see go-ci.yml).

Everything else (module required but not imported, package imported but symbol not called, no fix yet) is report-only: a `warning` annotation and a table in the job summary.

**TypeScript (`osv-scanner`).** osv-scanner has no call-graph analysis for npm, so reachability is approximated by scope. Fail when all hold: a fixed version exists, CVSS is 7.0 or higher (High or Critical), and the package is in the production dependency tree (`pnpm ls --prod` / `npm ls --omit=dev`). Dev-only packages (linters, bundlers, test tools), anything below High, and anything with no fix are report-only. Dev tooling can still be exploited through a malicious repo or PR, so report-only findings must be read and fixed by the normal Dependabot cycle, not ignored.

**Waiving a failing finding.** Do not edit the workflow. Fix the dependency. If no fix is possible in time, the founder approves a time-boxed exception recorded in the repo (an `osv-scanner.toml` `[[IgnoredVulns]]` entry with an `ignoreUntil` date and reason, supported by osv-scanner; govulncheck has no ignore file, so pin or replace the dependency). Not wired yet because nothing needs it.

## Container image scanning

No repo builds an image today (no Dockerfile in any `hostryhq` repo). When the deployment track adds image builds on merge to `main`, add a scan step before publish (for example Trivy or Grype, pinned with a checksum) that blocks on Critical, per the `security-privacy` skill, and attach an SBOM to the release. Tracked for the deployment track.

## Pinning callers (L2)

Callers reference these workflows by full commit SHA with a comment giving the date, for example
`uses: hostryhq/.github/.github/workflows/go-ci.yml@<40-hex> # v1.0.0 (2026-12-03)`.
A push to `.github` `main` no longer changes CI in every repo at once.

Updates: Dependabot's `github-actions` ecosystem reads `uses:` lines, including reusable workflows in another repo, and proposes a bump to the newest tag or release of the referenced repo. It needs tags to follow, so `.github` publishes SemVer tags (`v1.0.0`, `v1.1.0`, ...). To release: merge to `main`, then create an annotated tag on the merge commit. Bumps arrive as one grouped PR per week per repo; its CI run is the test of the new workflow version. Do not use a moving `v1` tag: Dependabot cannot follow it and it would reintroduce the unpinned-main problem.

Known gap: `gitleaks.yml` still checks out the shared `gitleaks-base.toml` from `config-ref` (default `main`), so the secret-scan rules float even when the workflow is pinned. Callers can pass `config-ref` with a SHA when that matters.

## Dependabot in code repos

Each code repo has `.github/dependabot.yml`: `gomod` and/or `npm` (covers pnpm), plus `github-actions`; weekly (Monday, Asia/Kolkata); minor and patch updates grouped into one PR per ecosystem, majors left separate. Security updates are separate from this schedule and arrive immediately if Dependabot security updates are enabled in the repo settings (a founder setting, see the PR description).
