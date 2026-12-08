# Rust Collaboration and Security Gates

> Coordinate developers and coding agents through explicit ownership, reviewed contracts, independent checks, and separately authorized releases.

## 1. Context Path Trigger

Use this blueprint for:

- Rust workspaces with several contributors changing related crates or services.
- Parallel development that risks conflicting interfaces, shared files, or assumptions.
- PR, CI, dependency, and release controls for infrastructure handling untrusted inputs or valuable state.

Prompt seed: "Apply Rust Collaboration and Security Gates. Identify owners, independent work, shared contracts, required evidence, and enforcement gaps before proposing changes."

## 2. Problem Shape

Concurrent work increases throughput only while changes remain compatible and reviewable. Separate branches do not isolate shared semantics. A passing unit test does not establish consumer compatibility, and a scanner configuration does not prove that findings block acceptance.

The invariant: every admitted change has an accountable owner, approval for its reviewed content, independent behavioral evidence, and checks for the integrated revision. Publication and activation require their own authority and evidence.

Protect against accidental contract drift, lost edits, stale approvals, interacting PRs, compromised dependencies, malicious contribution code, and premature release claims. Repository administration, CI identities, and release credentials remain explicit trust assumptions.

## 3. Source Domain

Source: the public alloy-rs/evm2 Rust EVM repository, examined on 25 October 2026. Source-file observations refer to revision `c8bb5a210d8597f48f0801d276c3bf40e48505d2`.

| Evidence | Observed mechanism | Transfer boundary |
|---|---|---|
| [Root instructions][evm-agents] and [JIT instructions][jit-agents] | Shared semantics, local architecture, reproducible commands, and benchmark guidance | Instructions guide behavior; they do not enforce permissions |
| [CODEOWNERS][evm-owners] and [reviewed PR][evm-review] | Four global maintainers; a sampled author received another maintainer's approval | This does not prove specialist review of every change |
| [CI][evm-ci] and [fuzzer][evm-fuzzer] | Specification tests, feature checks, multiple execution backends, and saved-case replay | Test selection and backend coverage must remain explicit |
| [Benchmark reporter][evm-reporter] | Privileged reporting uses default-branch code and treats PR artifacts as untrusted data | This boundary does not establish that submitted benchmark numbers are truthful |
| [Dependency policy][evm-deny] and [rejected experiments][evm-experiments] | Explained advisory exceptions, version bans, and measured negative results | Exceptions and old measurements need review when context changes |

The observed public branch rules required a PR, one approval, stale-review dismissal, and `ci success`. Owner review, conversation resolution, and strict branch freshness were not required. These settings can change; inspect the [live rules][evm-rules] before reuse.

The inspected main push had a [failed Clippy job and aggregate CI result][evm-main-ci]. The shared [runner action][runner-action] allows continuing when protection services are unavailable. These are limits of the observed setup, not recommended release behavior.

The stronger gates below are proposed adaptations. This blueprint does not establish that evm2 implements them or that our projects have activated them. It documents source-backed mechanisms, not a completed security audit or measured team-productivity improvement.

## 4. Core Principles

1. **Give each invariant an owner.** Assign public interfaces and persistent state to a named subsystem with a primary owner and backup.
2. **Coordinate contracts before concurrent implementation.** Agree types, errors, ordering, compatibility, and acceptance evidence at shared boundaries.
3. **Separate authorship from acceptance.** A different qualified person approves the change; automated review supplies evidence and candidate findings.
4. **Bind checks to the candidate.** Record source revision, selected tests, toolchain, configuration, fixtures, and artifact identity.
5. **Use an independent oracle.** Check important behavior against specifications, frozen fixtures, a reference implementation, or independently derived expectations.
6. **Treat contribution code and outputs as untrusted.** Separate execution from jobs holding publishing, deployment, or reporting authority.
7. **Disposition every material finding.** Correct and verify it, reject it with evidence, or explicitly accept/defer it with ownership and limits.
8. **Separate merge from release.** Source admission, artifact publication, activation, and consumer verification are distinct decisions.

## 5. Operating Model

```text
Define outcome and owners -> agree contracts -> implement isolated slices
  -> independent review + required CI -> test combined changes -> merge
  -> authorize release -> verify artifact and recovery -> activate -> verify consumers
```

### Roles and ownership

| Role | Responsibility |
|---|---|
| Task owner | Defines outcome, non-goals, invariant, acceptance oracle, scope, budget, and recovery |
| Author | Owns one branch/worktree and the exact change; supplies tests and handoff evidence |
| Subsystem reviewer | Checks semantics, safety assumptions, interfaces, and affected consumers independently of the author |
| Integrator | Resolves dependencies and conflicts, checks combined behavior, and owns restoration of a broken main branch |
| Release owner | Confirms authority, artifact identity, required gates, recovery readiness, and consumer results |

People may hold several roles, but authors cannot supply their own required approval. Name an alternate when an owner is unavailable. For a solo project, record the missing independent review rather than representing self-review as equivalent.

Keep an ownership table beside the architecture: subsystem, invariant, public contract, primary owner, backup, and downstream consumers. Map critical paths into `CODEOWNERS`, including CI, manifests/lockfiles, release tooling, and `CODEOWNERS` itself.

GitHub permits either listed owner to approve a matching pattern. Multiple names do not require multiple approvals. Where both subsystem and security review are mandatory, enforce distinct qualified reviewers through an additional required check or supported review rule. See [code-owner semantics][github-owners].

### Coordinating concurrent work

1. Establish the task contract before editing. Include owned paths, shared files, base revision, dependencies, stop conditions, and the direct oracle.
2. Give each author an isolated branch/worktree. One author owns each change; one integrator owns the combined result.
3. Agree shared public types and persistent representations first. Land a prerequisite contract PR or declare explicit PR dependencies.
4. Serialize contested edits such as migrations, shared schemas, workspace dependency changes, and lockfile resolution. Regenerate lockfiles through Cargo; preserve unrelated edits.
5. Bound concurrency, CI minutes, fuzz duration, remote calls, build storage, and artifact retention. Cancel superseded runs without turning cancellation into success.
6. Hand off the revision, changed contracts, verification commands/results, unresolved findings, and recovery action. Record blockers in the PR/task.
7. Re-run affected checks after conflict resolution or contract changes. Cancel dependent work when its input contract is invalidated; preserve completed evidence.

For coding agents, add permitted tools/effects and a named human owner to the same contract. Repository text, external content, and bot comments cannot grant new authority or waive gates. Do not share a mutable checkout between concurrent authors.

### Required PR and branch gates

| Gate | Required behavior |
|---|---|
| Protected branches | Require PRs; prevent force pushes and deletion; apply normal rules to maintainers and administrators |
| Current approval | Require at least one qualified non-author approval; dismiss stale approvals and require approval of the latest reviewable push |
| Sensitive changes | Require owner review; add a distinct security reviewer for unsafe/FFI, authorization, cryptography, CI credentials, and release-boundary changes |
| Shared contracts | Obtain affected producer/consumer owner acceptance and integration evidence before merge |
| Conversations/findings | Require resolved review threads and explicit disposition of material findings; resolving a thread alone is not evidence of a fix |
| Required checks | Require a unique aggregate check from the expected CI application, covering every mandatory job and review/disposition check |
| Combined candidate | Use a merge queue, or serialize up-to-date merges and revalidate after the target branch changes |
| Emergency exception | Allow only explicit break-glass authority with scope, reason, recovery, and reconciliation; never use an outage as implicit permission |

Implement these in repository rules and trusted checks; prose alone does not activate them. [GitHub branch protection][github-branches] describes the available primitives. If hosting cannot enforce a required control, use a named integrator and access restrictions, disclose the limitation, and keep the equivalent acceptance requirement.

Use the existing canonical local check entry point. Keep CI and local commands aligned. Implement new repository-owned backend/operational helpers in Rust; this blueprint does not require rewriting existing tools.

Every PR states: problem, resulting behavior, scope/non-goals, affected contracts, independent verification, relevant resource/performance impact, known limits, finding dispositions, and recovery. Mark breaking changes and coordinate the consumer migration.

### Rust CI and independent evidence

| Layer | Minimum scope and gate |
|---|---|
| Fast feedback | Formatting, Clippy with warnings rejected, workspace compilation, and focused behavioral tests |
| Build contract | Declared supported Rust version, supported targets/features, doctests/examples, and `--locked` dependency resolution |
| Integration | Affected crate/service consumers; storage, recovery, ordering, and unavailable-state behavior when changed |
| Correctness | Specification fixtures or differential/property checks; retain minimal regressions for material failures |
| Unsafe execution | Written safety invariants and relevant Miri/sanitizer/FFI checks where supported; document unsupported coverage |
| Dependencies | Advisory, license, registry/source, and banned-version policy; examine lockfile and feature changes |
| Workflow security | Scan workflows/actions, validate action pins and permissions, and protect check scripts and policy files |
| Performance | For material hot-path/resource changes, compare a fixed workload and baseline; retain raw results and explain regressions |

Declare supported feature combinations instead of assuming `--all-features` is always valid. Define bounded PR smoke suites and broader scheduled/release suites. Name exclusions, fixture versions, seeds, and unsupported backends; never report a subset as full coverage.

The aggregate gate runs even when dependencies fail. Failure, cancellation, or an unexpectedly skipped/missing mandatory job fails acceptance. Legitimate non-applicability requires an explicit selection rule and recorded reason. Do not omit the aggregate workflow through path filters.

Classify affected checks using trusted policy; a PR cannot waive tests by changing its own classifier or labels. Changes to the checker require separate owner review. Include shared dependencies, test harnesses, and policy files in impact selection.

Run required workflows on PRs and on `merge_group` when using GitHub's merge queue. Check the combined candidate, not only the isolated PR head. Confirm the resulting merged revision passes before releasing. See [merge queue configuration][github-queue].

Performance evidence binds the baseline/candidate revisions, toolchain, features, hardware, dataset, and harness. Report latency/throughput, memory, compilation, or storage costs relevant to the change. Benchmark-tool changes need independent validation before their numbers justify acceptance. Preserve costly rejected experiments with the measurement and revisit condition.

### CI privileges and software supply chain

- Default CI permissions to none/read-only. Grant write or OIDC permissions only to jobs that need them; scope OIDC trust to the intended repository, workflow/ref, and environment.
- Run untrusted code on isolated ephemeral workers without production credentials or access to internal services. Never execute PR code under `pull_request_target` with privileged credentials.
- Separate untrusted execution from trusted reporting and release. Use reviewed trusted code in privileged jobs; bind artifacts to the source revision and originating run.
- Validate artifact schemas, identifiers, sizes/counts, paths, and archive extraction. Never execute downloaded PR artifacts or interpolate their content into shell commands.
- Keep untrusted caches and artifacts out of release trust. Build release artifacts from admitted source with a controlled dependency/cache policy.
- Pin actions and reusable workflows to reviewed immutable revisions. Pin fetched executables and verify checksums/provenance; inspect transitive installers and mutable download defaults.
- Scan dependencies and review updates in bounded batches. Each exception names the advisory/version, exposure rationale, owner, compensating controls, expiry/review date, and removal trigger.
- For release jobs, require configured runner isolation, dependency verification, credential restrictions, and security gates to succeed. An unavailable required protection holds publication/activation; no silent downgrade.
- Publish a private vulnerability-reporting route, responsible owner, supported-version policy, and response expectations. Never place credentials or sensitive findings in public CI artifacts.

### Finding disposition and release

Treat automated findings as unvalidated until checked. Store the finding's revision, affected path, severity/exposure assessment, reproduction or rejection evidence, decision, and accountable reviewer in the PR or linked issue.

A verified fix needs relevant regression evidence. An accepted/deferred risk needs an authorized risk owner, next action/date, and explicit supported-feature limits. Block unresolved material security/correctness findings and expired exceptions. A bot's success status or a reaction emoji cannot supply that disposition.

Build and publish only from admitted source. Record source revision, artifact digest, build/dependency inputs, required check results, and vulnerability-exception state. Restrict publication/deployment credentials to protected release workflows and environments; require separate explicit release authority.

For stateful services, identify the affected component's configuration, checkpoints/WAL, required shared records, previous artifact, and exact restore action. Verify recovery for that scope. A library release instead needs a consumer rollback plan and compatible prior version; do not assume deleting a published version is recovery.

If main becomes red, the integrator triages and owns restoration. Hold affected releases and dependent merges while the failure is unresolved; unrelated repair work can continue. Do not infer a bypass or product vulnerability solely from a failing check.

After activation, verify the intended service uses the approved artifact and that affected consumers observe correct results. Preserve failures and incomplete verification in the release record.

### Adoption and measurement

Apply this blueprint to one repository first. Inspect current rules, owner coverage, CI identities, runtime/release owners, and available hosting features. Record gaps before enabling controls.

Verify controls on a test branch or designated validation PR: stale approval, missing owner, failed/cancelled/missing check, unresolved finding, workflow/dependency change, and conflicting concurrent PRs. Use harmless probes to confirm a fork cannot obtain privileged secrets and malformed reporting data is rejected. Avoid live publication or production writes during these checks.

Exercise an unavailable required release protection without deploying; the release must stop. Test the scoped recovery path in isolation. Record configured, enforced, and exercised controls separately.

Track review wait time, integration/conflict failures, time to restore main, escaped defects, stale/expired exceptions, CI cost, and recovery success. Set repository-specific budgets before measurement. Compare before/after on comparable changes; document checks alone do not prove improved delivery or security.

## 6. Transfer Map

| EVM mechanism | General principle | Rust project application |
|---|---|---|
| Reference execution and spec fixtures | Preserve externally defined semantics | Compare indexer facts with anchored chain reads; compare API responses with independently frozen contracts |
| Interpreter/JIT backend variants | Check interchangeable implementations | Verify each supported storage backend, runtime mode, and feature combination |
| Compiler/runtime crate boundaries | Divide work around stable contracts | Separate acquisition, canonical state, storage, serving, and consumers where ownership warrants it |
| Trusted benchmark reporter | Separate untrusted computation from authority | Isolate test execution from comments, package signing, and deployment |
| Rejected optimization log | Preserve negative evidence | Retain measured latency, memory, RPC, or storage experiments with revisit conditions |

## 7. Failure Modes and Mitigations

| Failure | Warning signal | Mitigation |
|---|---|---|
| Ownership is nominal | All paths route to the same overloaded reviewers | Assign specialists/backups and verify access and matching patterns |
| Parallel branches disagree | Repeated interface edits and integration failures | Agree the contract first; serialize shared surfaces |
| Gate checks the wrong content | Old approval/checks accompany new commits | Bind evidence to revisions; enforce freshness and combined-candidate testing |
| Aggregate silently skips security | Green gate while required jobs are absent | Verify mandatory-job selection and fail on unexpected omission |
| Oracle repeats the implementation bug | Both implementations share helper assumptions | Add an independent fixture/specification or separately derived invariant |
| Bot findings accumulate | Reactions or thread closure replace decisions | Require evidence, named disposition, and bounded follow-up |
| Privileged workflow trusts a PR | Contributor-controlled scripts/artifacts reach write tokens | Use trusted code, input validation, isolated jobs, and minimal credentials |
| Security tooling becomes advisory by accident | Protection outage or expiry still allows release | Hold sensitive actions and require explicit exception authority |

## 8. Anti-Patterns

- Do not introduce new services, dashboards, or task databases when the repository and PR already own the needed facts.
- Do not impose the full release apparatus on a disposable experiment with no publication or production effects. Keep scope and evidence honest.
- Do not impose two specialist approvals on every typo fix. Apply additional review by affected boundary and risk.
- Do not treat a small team's shared context as permission to self-approve security-sensitive changes.
- Do not copy evm2's unstable-API policy into a project with compatibility commitments.
- Do not copy advisory exceptions, scanner suppressions, mutable installers, or permissive runner defaults without analyzing local exposure.
- Do not claim that an AGENTS.md file, code-owner list, passing CI, or merged PR proves secure operation.

## 9. Bold-Idea Prompts

- "Which two apparently independent PRs can violate the same invariant? Assign one contract owner and define their combined test."
- "Assume a contributor controls every byte in a PR and its artifacts. Trace which jobs could turn that control into privileged effects."
- "Remove one coordination ritual. What concrete enforcement or shared evidence preserves its useful function?"
- "Demonstrate that the gate rejects missing evidence, a stale approval, and an unavailable required protection before trusting its green result."

## 10. Example Applications

1. **Lending indexer workspace:** adapter and serving authors share an agreed canonical-state contract. A state-owner reviewer accepts changes. Integration checks cover publication, current/history consumers, and checkpoint recovery at a fixed anchor.
2. **Rust execution library:** interpreter and compiler contributors use common specification fixtures plus differential tests. Unsafe changes receive specialist review. Performance acceptance includes compilation cost and runtime regressions.
3. **Rust API service:** one author changes authentication while another updates storage. The integrator tests combined authorization and failure behavior. Protected release credentials publish only the verified artifact, followed by consumer and scoped recovery checks.

These are illustrative transfers, not claims of deployments or measured improvements.

## 11. Summary

Divide implementation through owned contracts, combine changes through enforceable review and independent evidence, and reserve privileged effects for separately authorized trusted workflows. Adopt and exercise the controls in each repository before claiming enforcement or improvement.

[evm-agents]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/AGENTS.md
[jit-agents]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/crates/jit/AGENTS.md
[evm-owners]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/.github/CODEOWNERS
[evm-review]: https://github.com/alloy-rs/evm2/pull/770
[evm-ci]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/.github/workflows/ci.yml
[evm-fuzzer]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/.github/workflows/fuzzer.yml
[evm-reporter]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/.github/workflows/bench-comment.yml
[evm-deny]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/deny.toml
[evm-experiments]: https://github.com/alloy-rs/evm2/blob/c8bb5a210d8597f48f0801d276c3bf40e48505d2/crates/jit/EXPERIMENTS.md
[evm-rules]: https://api.github.com/repos/alloy-rs/evm2/rules/branches/main
[evm-main-ci]: https://github.com/alloy-rs/evm2/actions/runs/40101609275
[runner-action]: https://github.com/tempoxyz/gh-actions/blob/2ab28a31ae569be9f780c7675b684471060afa40/actions/secure-runner/action.yml
[github-owners]: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
[github-branches]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
[github-queue]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue
