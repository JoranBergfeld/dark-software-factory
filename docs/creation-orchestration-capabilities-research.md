# Creation loop: GitHub Agentic Workflows and Copilot cloud agent capabilities

Ticket: #233 (parent map #232). Research date: 2026-11-26. Worktree base: `7a1bd63`.
Scope: facts and constraints only. No policy, no workflow implementation.

All sources were fetched on 2026-11-26 from the live docs. I did not run any
API call, so nothing below is verified by execution. The docs are moving
quickly (several pages mention preview, experimental, or October 2026 rollouts).
Re-check any claim before encoding it in a policy.

`docs/adr/0016-*.md` and `docs/adr/0019-*.md` were read as DSF design context only. They are
not evidence of platform behaviour. Where they conflict with a source, the conflict is
listed in [Conflicts with existing DSF design](#conflicts-with-existing-dsf-design).

Status legend: **GA/documented** = described without a preview or experimental
marker. **Preview** = source says preview or public preview. **Experimental** =
source says experimental. **Limitation** = source states a restriction.
**Unverified** = no source found, or inferred.

## Summary

- **gh-aw is the orchestration layer.** It compiles Markdown into a GitHub Actions
  workflow that runs an AI engine. It reacts to many events and writes back through
  validated "safe outputs" ([overview](https://github.github.com/gh-aw/introduction/overview/),
  [docs.github.com](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows)).
- **Copilot cloud agent is the execution layer.** It takes an assigned issue or `@copilot`
  mention, works on one branch, and opens a draft PR for human review
  ([risks and mitigations](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations)).
- **The hardest constraint is identity.** Assigning an issue to Copilot via API needs a user
  token. GitHub App installation tokens are rejected
  ([gh-aw](https://github.github.com/gh-aw/reference/copilot-cloud-agent/#authentication),
  [GitHub](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api)).
  This conflicts with ADR 0016's "one DSF GitHub App" assignment path.
- **Recursion is blocked by default.** `GITHUB_TOKEN` events do not start new runs, and
  Copilot's PR workflows wait for human approval
  ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token),
  [review output](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output)).
  Any loop that closes itself needs a deliberate, documented opt-in.

## 1. gh-aw orchestration

### 1.1 Triggers

Source: [gh-aw triggers](https://github.github.com/gh-aw/reference/triggers/).

| Need | Supported trigger | Status | Notes |
| --- | --- | --- | --- |
| Issue created or edited | `issues: types: [opened, edited, ...]` | GA/documented | Standard Actions syntax. |
| Label applied | `issues: types: [labeled]` with `names:`, or shorthand `on: issue labeled <name>` | GA/documented | `names:` filters compile to job `if:` conditions. |
| Label as one-shot command | `label_command:` | GA/documented | Removes the label by default so it can be re-applied. `remove_label: false` keeps it. This matters for a persistent state label like `creation:ready`. |
| Issue status change | `issues: types: [status_changed]` | **Preview** | Compiles; delivery depends on GitHub's preview availability. |
| Failed check or workflow | `workflow_run` with `workflows:`, `types: [completed]`, `conclusion: [failure, ...]` | GA/documented | `workflows` must be non-empty. Repository-ID and fork checks are injected. `branches:` is recommended. Artifacts from the producer are untrusted data. |
| Deployment failure | `deployment_status` with `state:` | GA/documented | Needs `deployments: read`. |
| Review feedback | `pull_request_review` and `pull_request_review_comment`, `issue_comment` (also fires for PR comments) | GA/documented | `max-stack:` filters stacked PRs for `pull_request` and `pull_request_review`. |
| External system | `repository_dispatch` | GA/documented | App senders must be allowlisted under `on.bots:`; PAT senders go through `on.roles:`. |
| Hosted gateway events | `on.gateway-dispatch` | **Experimental** | Cannot coexist with other triggers. Not needed for the Creation loop. |
| Schedule | `schedule:` fuzzy or cron | GA/documented | Minimum interval 5 minutes. |
| Manual | `workflow_dispatch` | GA/documented | |

Details that affect policy:

- The gh-aw page says GitHub requires a workflow file to be registered on the default
  branch before `workflow_dispatch` can run it
  ([triggers](https://github.github.com/gh-aw/reference/triggers/#dispatch-triggers-workflow_dispatch)).
  The same requirement for `workflow_run` was not checked here. **Unverified.**
- Fork and `names:` filters compile into job conditions, not trigger properties. A run
  still starts and is then skipped ([triggers](https://github.github.com/gh-aw/reference/triggers/#fork-filtering-forks)).
- A "labeled" trigger fires on every label addition. `label_command` auto-removal means
  the trigger will also see an `unlabeled` event for its own cleanup
  ([triggers](https://github.github.com/gh-aw/reference/triggers/#label-command-trigger-label_command)).
  Whether that extra event re-triggers other workflows is **unverified**.

### 1.2 Who can trigger: roles, bots, forks

Source: [gh-aw triggers](https://github.github.com/gh-aw/reference/triggers/#filtering-by-repository-access-roles-onroles-onskip-roles).

- `on.roles` is an exact-match allowlist. Default `[admin, maintainer, write]`. `all` opens
  the agent to any user and lets them inject prompts through issue content.
- Permission to trigger is "neither human approval through a protected environment nor
  proof that a comment, dispatch payload, or selected PR revision is safe."
- `on.bots` allowlists bot actors. Apps must be installed on the repo. The built-in
  Copilot identities (`Copilot`, `copilot-swe-agent`) are exempt from the collaborator
  lookup when explicitly allowlisted.
- `pull_request` and `pull_request_target` default to same-repository PRs only. `forks:`
  admits specific forks. Strict mode rejects `pull_request_target` combined with
  `roles: all|read`. "A trusted actor can label an attacker-controlled PR."
- Strict mode also rejects `roles: all` with threat detection disabled.

### 1.3 Safe outputs (write permissions)

Sources: [safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/),
[PR safe outputs](https://github.github.com/gh-aw/reference/safe-outputs-pull-requests/).

- The agent job is read-only by default. Writes are requested as structured output and
  executed by a separate permissioned job
  ([overview](https://github.github.com/gh-aw/introduction/overview/)).
- Relevant built-in outputs (all documented in the safe-outputs tables): `create-issue`,
  `update-issue`, `close-issue`, `link-sub-issue`, `add-comment`, `add-labels`,
  `remove-labels`, `assign-to-agent`, `assign-to-user`, `create-pull-request`,
  `push-to-pull-request-branch`, `submit-pull-request-review`,
  `reply-to-pull-request-review-comment`, `resolve-pull-request-review-thread`,
  `add-reviewer`, `dispatch-workflow`, `call-workflow`, `create-agent-session`,
  `approve-workflow-run`, `merge-pull-request`.
- `create-issue` supports `max`, `labels`, `assignees` (including `copilot`),
  `expires`, `group` (sub-issues), `close-older-issues`, `deduplicate-by-title`,
  `deduplicate-by-labels`, `blocked_by`, and issue `artifacts` of type `plan`
  ([safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/#issue-creation-create-issue)).
  Body must be 20 to 65,000 characters.
- `create-pull-request`: `draft: true` is enforced as policy and the agent cannot
  override it. Protected files are enforced by default. Default `max: 1` is a
  per-run quota. The org/repo/enterprise variable `GH_AW_POLICY_ALLOW_CREATE_PULL_REQUEST=false`
  disables it without recompiling
  ([PR safe outputs](https://github.github.com/gh-aw/reference/safe-outputs-pull-requests/#pull-request-creation-create-pull-request)).
- `merge-pull-request` is **experimental**. It refuses merges to the repository default
  branch. `allowed-base-branches` is required and must be a non-wildcard-only list.
  Gates: not draft, no conflicts, required checks, review decision, unresolved threads,
  labels, title prefix, source branch. `required-approvers` can demand a named human
  approval; PR authors, bots, and the merge identity cannot supply it
  ([PR safe outputs](https://github.github.com/gh-aw/reference/safe-outputs-pull-requests/#merge-pull-request-merge-pull-request)).
  This is directly relevant to the maturity dial: gh-aw's own merge output will not
  auto-merge to the default branch.
- Output dependencies: `depends-on` orders operations inside one processing pass only.
  `dispatch_workflow`, `dispatch_repository`, and custom outputs "cannot establish
  successful prerequisites," and there is no rollback
  ([safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/#output-dependencies)).
- `safe-outputs.authorization` can require an external authority's permission before
  outputs execute. Details live on a separate governance page I did not read:
  **unverified** beyond the one-line description.

### 1.4 Authentication and identity

Sources: [GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token),
[gh-aw Copilot cloud agent](https://github.github.com/gh-aw/reference/copilot-cloud-agent/),
[triggering CI](https://github.github.com/gh-aw/reference/triggering-ci/).

- Default writes use the job's `GITHUB_TOKEN`, a repo-scoped GitHub App installation
  token that expires with the job.
- Events created with `GITHUB_TOKEN` do not start new workflow runs. Exceptions:
  `workflow_dispatch` and `repository_dispatch` always do; `pull_request`
  `opened`/`synchronize`/`reopened` start runs in an **approval-required** state
  ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token#when-github_token-triggers-workflow-runs)).
  Other PR activity types (`labeled`, `edited`, `closed`) do not.
- gh-aw states that PRs created with the default token do not trigger CI, and documents
  an extra-empty-commit workaround using a PAT or GitHub App token
  (`github-token-for-extra-empty-commit`)
  ([triggering CI](https://github.github.com/gh-aw/reference/triggering-ci/)).
- Using a PAT or App token for writes changes the actor and bypasses the recursion guard.
  This is the mechanism by which a loop can self-trigger. Treat it as a deliberate
  decision, not a default.
- `assign-to-agent` and `create-agent-session` require a fine-grained PAT. gh-aw states
  "GitHub App installation tokens are rejected regardless of permissions." Fine-grained
  PAT needs metadata read and actions, contents, issues, pull-requests write
  ([gh-aw](https://github.github.com/gh-aw/reference/copilot-cloud-agent/#authentication)).
- `assign-to-agent` does a `GET /rate_limit` credential preflight. An auth failure skips
  all assignments and records a warning. It does not fail the step, so a green
  conclusion does not prove assignment happened
  ([gh-aw](https://github.github.com/gh-aw/reference/copilot-cloud-agent/#authentication)).

### 1.5 Workflow chaining and recursion

- `workflow_run` chains workflows after completion
  ([triggers](https://github.github.com/gh-aw/reference/triggers/#workflow-run-triggers-workflow_run)).
  Whether it fires when the upstream run was itself started by a `GITHUB_TOKEN`-created
  event follows the Actions rule above: the upstream run must exist first.
- `dispatch-workflow` (max 3, same-repo only) and `call-workflow` (max 1, same-repo only)
  chain gh-aw workflows
  ([safe outputs table](https://github.github.com/gh-aw/reference/safe-outputs/#security--agent-tasks)).
  `workflow_dispatch` and `repository_dispatch` bypass the `GITHUB_TOKEN` recursion guard
  ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token)).
  So dispatch chaining is the one documented path where automation can start more
  automation with no human in between.
- `request-continuation` can record remaining work and start one queue successor,
  approval-gated successor, or dispatched workflow (max 1)
  ([safe outputs table](https://github.github.com/gh-aw/reference/safe-outputs/#system-types-auto-enabled)).
  I did not read its detailed page. Depth limits and approval semantics: **unverified**.
- I found no documented global recursion-depth limit in the pages read. **Unverified**.

### 1.6 Deduplication, concurrency, budgets

Sources: [concurrency](https://github.github.com/gh-aw/reference/concurrency/),
[triggers](https://github.github.com/gh-aw/reference/triggers/),
[cost management](https://github.github.com/gh-aw/reference/cost-management/),
[docs.github.com](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows).

- Per-workflow concurrency group: issues use `gh-aw-<workflow>-<issue number>` without
  cancel-in-progress. PRs use `<pr number or ref>` and cancel outdated runs. Label-
  triggered runs include the label name. Generated groups emit `queue: max` by default
  so back-to-back triggers queue rather than drop.
- Per-engine group `gh-aw-<engine-id>`: only one agent job per engine across all
  workflows by default. This serialises all Creation-loop agent runs per engine. It is a
  throughput ceiling to account for.
- `lock-for-agent: true` locks the issue during the run. PR comments are silently
  skipped because PRs cannot be locked via the issues API.
- `on.cooldown` skips the agent until a duration has elapsed since the last run whose
  agent job started. Minimum 5 minutes. It fails open if run history cannot be queried.
- `skip-if-match` / `skip-if-no-match` take GitHub search queries to skip runs.
- Issue-output dedup: `deduplicate-by-title`, `deduplicate-by-labels`, `close-older-issues`
  (closes up to 10), `group-by-day`.
- `safe-outputs.concurrency-group` serialises the safe-output job.
- Budget: `max-ai-credits` caps inference for a single run. Default 1,000 AIC per run.
  1 AIC = $0.01. Estimates are best-effort. A daily AI Credits guardrail also exists and
  blocks agent startup when hit; I saw it referenced only in the steering section and
  did not read its page ([safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/#steering-issues-steer)).
  Per-episode and per-issue budgets: **unverified**.
- `gh aw logs` and `gh aw audit` report duration, tokens, and AIC per run.

### 1.7 Human notification and approval hooks

- `reaction:` and `status-comment:` post visible progress on the triggering item.
  `status-comment` must be set explicitly for non-command triggers
  ([triggers](https://github.github.com/gh-aw/reference/triggers/#reactions-reaction)).
- `steer: true` (**experimental**) creates a run-scoped issue so humans can comment
  mid-run.
- `add-comment`, `create-issue`, `add-reviewer`, `assign-to-user`, and
  `create-pull-request` (`reviewers`, `team-reviewers`) can notify people. Failed
  safe-output runs report via failure issues.
- `manual-approval:` is referenced as enforcing environment protection, unlike the
  `environment` input
  ([triggers](https://github.github.com/gh-aw/reference/triggers/#dispatch-triggers-workflow_dispatch)).
  Its page was not read. **Unverified** beyond that sentence.
- gh-aw cannot notify humans through channels outside GitHub except via custom safe-output
  jobs or connectors. Not verified in detail.

### 1.8 Maturity

- Safe-output merge is experimental (above). `on.gateway-dispatch`, `steer`, and
  `status_changed` are experimental or preview.
- Official GitHub docs describe gh-aw as a supported product with a Copilot-billing
  integration
  ([docs.github.com](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows)).
  I did not find a statement of a formal GA or SLA status on the pages read. **Unverified**.
  The compiled `.lock.yml` is generated, so gh-aw version changes can alter behaviour on
  recompile.

## 2. Copilot cloud agent execution

### 2.1 What it does

Sources: [Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github),
[risks and mitigations](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations).

- Starts from an assigned issue, a prompt, or an `@copilot` PR mention, then works in
  a cloud environment.
- One branch at a time and one pull request per task
  ([limitations](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github#copilot-work-limitations)).
- Two environments: GitHub Actions-based (single repository, 59 minute maximum, cannot be
  extended) and cloud sandbox (multi-repository in one org; no self-hosted runners or
  Actions setup steps). Starting October 28, 2026 the new "Copilot in the cloud"
  experience is available to paid plans, subject to org policy. The older and newer
  experiences coexist in the page I read, so **which environment a given API-assigned
  issue uses is unverified**.
- Default security checks: CodeQL, advisory-database check on new dependencies, secret
  scanning, plus a Copilot code review pass before completing the PR
  ([risks](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations#unvalidated-code-can-introduce-vulnerabilities)).
- Repositories must be hosted on GitHub. Without write access a session is read-only.

### 2.2 Starting work: assignment API

Source: [Use cloud agent via the API](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api).

- **Issues API (public preview):** GraphQL (`createIssue`, `updateIssue`,
  `addAssigneesToAssignable`, `replaceActorsForAssignable`) and REST (add assignees,
  create issue, update issue) accept `copilot-swe-agent[bot]` plus an optional
  `agent_assignment` (`target_repo`, `base_branch`, `custom_instructions`,
  `custom_agent`, `model`). GraphQL needs the header `GraphQL-Features: coding_agent_model_selection`.
- Auth for the issues API: "a user token, for example a personal access token or a GitHub
  App user-to-server token." Fine-grained PAT: metadata read; actions, contents, issues,
  pull requests write. Classic PAT: `repo`.
- Availability check: the repo's `suggestedActors(capabilities: [CAN_BE_ASSIGNED])`
  must list `copilot-swe-agent`.
- **Agent tasks API (public preview):** `POST /agents/repos/{owner}/{repo}/tasks`
  (`prompt`, `base_ref`, `model`, `create_pull_request`), plus list and get. States:
  `queued`, `in_progress`, `completed`, `failed`, `idle`, `waiting_for_user`,
  `timed_out`, `cancelled`. It "only supports user-to-server tokens";
  server-to-server tokens such as App installation tokens are not supported.
- The docs on the issues API do not say explicitly that installation tokens are
  rejected; they list user tokens as the supported kind. gh-aw says installation tokens
  are rejected. I treat the combination as "installation tokens are not a supported
  credential for assignment." Not tested.
- Assignment cadence limits, concurrent-task limits per repo, and rate limits for the
  assignment API: **unverified**; not found in the pages read.

### 2.3 Continuing on a PR

Sources: [review output](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output),
[risks](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations).

- Request changes by mentioning `@copilot` in a PR comment, or by pushing to the branch.
  When mentioned on an existing PR, Copilot has write access to that PR branch.
  Otherwise it can push only to a new `copilot/` branch.
- Only users with write access can trigger it. "Comments from users without write
  access are never presented to the agent."
- Hidden characters, such as HTML comments, are filtered from input before it reaches the
  agent.
- **Agent Merge** ("Watch and fix") watches a PR for failed Actions workflows and merge
  conflicts and starts work on them. It runs in an Actions-based environment. Not
  supported for stacked PRs or fork PRs. It needs the repository's "Enable automations"
  policy. Credits are billed to the user who enabled it. It does not enable auto-merge
  and "does not remove the need for human review"
  ([Agent Merge](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests)).
  Whether it can be enabled by API rather than the UI or per-user setting: **unverified**.
- **Copilot automations**: schedule, issue created, PR opened, PR synchronized, and issue
  status change (preview) triggers, with tool lists, model, and optional AI-credit
  limits. Private and internal repositories only. Shared automations act as Copilot;
  personal automations act as the creating user
  ([automations](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations)).
  This is an alternative orchestrator to gh-aw. I read only its overview.
  Its maturity label, its failed-check trigger, and whether it is available on
  the factory's repositories are **unverified**.

### 2.4 Approval and merge constraints

Sources: [risks](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations),
[review output](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output).

- Cloud agent PRs are drafts. It "cannot mark its pull requests as 'Ready for review'
  and cannot approve or merge a pull request."
- Actions workflows do not run on Copilot pushes until a user with write access clicks
  **Approve and run workflows**. An opt-in setting allows automatic runs. The setting
  lives in the repository's Copilot cloud agent settings; its API availability is
  **unverified**.
- The person who asked for the PR cannot approve it. When Copilot opens a PR under its own
  app identity, one extra approval is required if the repo already requires at least
  one. Enabled by default in rulesets; always applies to branch protection rules.
- Rulesets or branch protection can block Copilot from creating or updating PRs.
  Admins can grant a ruleset bypass to Copilot
  ([limitations](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github#repository-compatibility)).
- Commits are authored by Copilot with the requester as co-author, are signed, and link
  to the session log. Session logs and audit-log events are available to admins.
- Chains: an issue or PR opened by an automation could trigger another automation, but
  Actions workflows still require human approval, "which prevents workflows from running
  automatically as part of such a chain"
  ([risks](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations#automations-run-without-a-person-initiating-each-task)).
  This is stated for automations; the opt-in auto-run setting weakens it.

### 2.5 Billing and budgets

- The newer experience draws cloud and Actions compute from a monthly account allowance
  separate from AI credits
  ([Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)).
- Agent Merge bills the enabling user. Shared automations bill the org or repo owner;
  automations can carry AI-credit limits.
- A per-task or per-issue credit cap for an issue-assigned cloud agent run:
  **unverified**.

## 3. Untrusted input and forks

- Cloud agent ignores comments from users without write access
  ([risks](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations)).
  The issue body itself is passed to the agent, so any author whose issue gets assigned
  can steer it. Assignment requires a user with write access plus a token
  ([API](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api)),
  so the control point is whoever or whatever assigns.
- gh-aw: default roles `[admin, maintainer, write]`, same-repo-only PRs, threat
  detection on safe outputs, firewalled agent, secrets kept out of the agent runtime
  ([docs.github.com](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows),
  [triggers](https://github.github.com/gh-aw/reference/triggers/)).
- gh-aw warns that fork admission is "defense in depth, not proof of safe PR content" and
  that disabling checkout does not stop an agent reading malicious content
  ([triggers](https://github.github.com/gh-aw/reference/triggers/#fork-filtering-forks)).
- Agent Merge does not support fork PRs.
- `approve-workflow-run` (gh-aw) can approve Copilot or fork PR runs, but refuses
  `pull_request_target`, requires an external token or App, requires an explicit
  `allowed-workflows` list, and refuses runs that touch protected files
  ([PR safe outputs](https://github.github.com/gh-aw/reference/safe-outputs-pull-requests/#approve-workflow-run-approve-workflow-run)).
  It is the one documented way for a gh-aw workflow to release the Actions approval gate
  on a Copilot PR. Whether that is acceptable is a policy decision.

## Conflicts with existing DSF design

1. **App-token assignment.** ADR 0016 says DSF actions, including "assign", run under
   one DSF GitHub App with installation tokens and "No PATs." ADR 0019 says S7 assigns
   via GraphQL. The sources read here say the assignment APIs accept user tokens (PAT,
   OAuth, or App user-to-server), and gh-aw says installation tokens are rejected.
   If that holds, the App-installation-only model cannot assign Copilot. Needs a live
   test before relying on it (see questions).
2. **Label as trigger.** ADR 0019 says the label is no longer a trigger because S7
   assigns directly. gh-aw can still trigger on labels, but assignment itself is a
   separate API call with the credential constraint above.
3. **ADR 0016 "Coding members are personas, not executors."** Not a platform conflict.
   Cloud agent supports custom agents and custom instructions in the assignment input
   (`custom_agent`, `custom_instructions`), which may map to those personas.
   Unverified whether it fits.

## Implications and open questions by policy area

These are framing for the parent map. They are not decisions.

### Intake and readiness

- Fact: `label_command` consumes the label; `labeled` with `names:` does not. A
  `creation:ready` label meant as persistent state needs the latter or
  `remove_label: false`.
- Fact: issue-to-agent input includes the issue body. Readiness gates must complete before
  assignment because Copilot gets what the issue says at assignment time
  (`custom_instructions` is the only side channel documented).
- Question: should readiness be checked by a deterministic step (`on.steps`, `skip-if-*`)
  before an agent spends credits? gh-aw cost guidance recommends deterministic checks first
  ([cost management](https://github.github.com/gh-aw/reference/cost-management/)).
- Question: does issue edit after assignment reach the running session? **Unverified.**

### Authorization

- Fact: assignment needs a user-bound credential. Decide whose identity is acceptable
  (a dedicated machine user with a fine-grained PAT, or an App user-to-server token that
  needs interactive authorization and refresh).
- Fact: Copilot's PR requires an extra approval when attributed to the app, and the
  requester cannot approve. A single-person factory cannot self-approve if the same
  identity requested the work.
- Question: is a machine user with write access acceptable, given `on.roles` default
  semantics and that bot actors must be allowlisted?

### Lifecycle

- Fact: one branch, one PR per task. Draft PRs. Cloud agent cannot mark ready.
- Fact: Actions-based sessions stop at 59 minutes.
- Question: what is the policy for a task that hits the time limit? Task states include
  `timed_out` and `idle` via the agent tasks API (preview), but the issue-assignment path
  is not documented to expose them. **Unverified.**
- Question: who or what marks a Copilot PR ready for review? Not the agent. gh-aw has
  no listed "mark ready" safe output in the tables read. **Unverified.**

### Repair and review

- Fact: three distinct repair mechanisms exist. (a) human `@copilot` mention, (b) Agent
  Merge on failed workflows and conflicts (not forks or stacks), (c) gh-aw `workflow_run`
  on failure that then pushes or assigns.
- Fact: workflows on Copilot pushes need approval unless auto-run is enabled. Without
  that, a failed-check trigger may never see a run to fail.
- Fact: PRs and pushes created with `GITHUB_TOKEN` do not start CI normally; gh-aw
  documents a token-based workaround.
- Question: which mechanism owns repair, and what caps the number of repair attempts?
  No documented per-PR attempt limit was found. **Unverified.**
- Question: should advisory LLM review (ADR 0016) use `submit-pull-request-review`?
  gh-aw review comments are buffered and submitted together; whether a review from a
  bot token counts toward required approvals depends on identity and was not verified.

### Human escalation

- Fact: gh-aw can comment, assign users, add reviewers, open issues, and (experimental)
  steer. Cloud agent task state `waiting_for_user` exists in the preview tasks API.
- Question: what is the escalation channel outside GitHub? No native support found;
  would need a custom safe-output job or connector.
- Question: what proves a human, rather than a bot using a human token, approved?
  gh-aw's `required-approvers` excludes bot accounts and the merge identity, but says a
  human account's review is not proof a person made it.

### Maturity and merging

- Fact: gh-aw `merge-pull-request` refuses the default branch and is experimental.
  GitHub auto-merge is a separate feature and Agent Merge does not enable it
  ([Agent Merge](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests)).
- Fact: branch protection and rulesets still bind Copilot; the extra "unattributed
  Copilot PR" approval is on by default and can be turned off by an admin in rulesets.
- Question: a "high maturity auto-merge" level must either use native auto-merge with
  rulesets, or turn off the extra approval, or give a bypass. Each changes who can
  approve. This is a policy choice with a platform lever behind each option.

### Execution budgets

- Fact: gh-aw `max-ai-credits` is per run, default 1,000 AIC. Engine concurrency
  serialises agent jobs per engine. Cloud agent budgets are account-allowance based.
- Question: what unit does the factory budget in (credits, minutes, attempts, wall
  time)? No per-issue or per-episode cap was found for either layer.
  `gh aw logs` `.episodes[]` can aggregate runs sharing an `episode_id`, but only for
  runs that propagate one.

### Specification handoff

- Fact: the issue body and `agent_assignment.custom_instructions` are the documented
  inputs. gh-aw `create-issue` supports typed `plan` artifacts and `blocked_by`.
- Fact: repository custom instructions, skills, and `copilot-setup-steps.yml` shape the
  Actions-based environment
  ([Agent Merge](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests#customizing-agent-merges-environment)).
- Question: does cloud agent read issue artifacts or sub-issues when assigned?
  **Unverified.**
- Question: is the MCP grounding in ADR 0016 reachable from the cloud agent environment
  through repository MCP settings and the firewall allowlist? The docs say MCP servers
  and firewall allowlists exist; reachability for this design was not tested.

## Unverified items to test before policy relies on them

1. App user-to-server token (not installation) can assign Copilot on the target
   repo, and an installation token fails. Test on a scratch repo.
2. Whether API-assigned issues run in cloud sandbox or Actions-based environments.
3. Whether assigning an issue creates `assigned` events that trigger gh-aw workflows, and
   under which actor.
4. Whether Copilot pushes can be set to auto-run workflows through an API, not just the UI.
5. Per-repo concurrent task limits and assignment rate limits.
6. Maximum repair attempts or loop controls on Agent Merge.
7. Behaviour of `request-continuation` and `safe-outputs.authorization` (pages not read).
8. Whether `unlabeled` events from `label_command` auto-removal re-trigger other workflows.
9. gh-aw formal maturity level and compatibility guarantees across recompiles.

## Method and limits

- Fetched with a read-only web tool: docs.github.com Copilot and Actions pages, and
  github.github.com/gh-aw pages cited inline. Pages were long and several were
  truncated by the tool; the sections cited were read, others were not.
- Not read: gh-aw security architecture, governance, auth, threat-detection, `dispatch-workflow`
  detail, `request-continuation`, `manual-approval`, enterprise configuration; GitHub's
  agent-tasks REST page, cloud-agent settings page, firewall page, and Copilot code review
  page.
- No source code was read. No API call or live test was made. No repository contents were
  sent to any external site.
