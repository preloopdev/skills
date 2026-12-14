---
name: preloop-secure
description: 'Audit and harden GitHub Actions CI security on preloop — long-lived tokens and PATs, dangerous triggers and pwn requests, script/template injection, secret scoping and bindings, signing keys, artifact and cache poisoning, action pinning and actions.lock, OIDC trust, workflow-command abuse, runner hijack. Use when the user asks to secure CI, review workflow security, audit PATs or GitHub tokens, fix zizmor findings, lock down secrets, set fork or deny policies, or harden a preloop organization. Triggers: "secure my CI", "audit workflows", "audit my PATs", "GitHub token audit", "zizmor findings", "pull_request_target", "secret bindings", "actions.lock", "cache poisoning", "signing keys in CI", "harden preloop".'
---

# preloop-secure

Audit a repository's GitHub Actions posture against the known CI/CD attack
classes, map every finding to the preloop control that closes it, and apply the
fix — workflow edits, secret bindings, organization policy — then verify on a real
run.

Attack surface reference: the GitHub Actions cheat sheet
(`0xn3va.gitbook.io/cheat-sheets/ci-cd/github/actions`) and the zizmor audit
taxonomy (`docs.zizmor.sh/audits`). Every rule below maps to one of those two.

## Non-negotiables

- **Never gate on a control that is not enabled.** `execution_protection` ships
  in `evaluate` (log-only); `token_permissions_ceiling` is inactive unless it
  has been configured. Read the effective policy from the API (see
  [Organization policy](#organization-policy-check-dont-assume)) before
  claiming a control covers a finding; if it is opt-in, enabling it is part of
  the fix, not an assumption.
- **`pull_request` does not require approval for all outside collaborators by
  default** — only first-time contributors. A contributor badge is not review.
- **`github.event.*`, `github.head_ref`, `env`, and `steps/needs.*.outputs` are
  attacker-controlled when an outsider can influence them.** Any `${{ }}`
  interpolation of these inside `run:` or a `script:` block is a template
  injection candidate, regardless of quoting style.
- **`head.ref` checks out a branch; `head.sha` checks out the reviewed commit.**
  Any trust gate (label, approval, comment) followed by a `head.ref` checkout is
  bypassable — the attacker pushes after the gate.
- **Fork pull requests must never write shared state.** On preloop this means
  no stored secrets, no OIDC token, cache read-only — do not weaken it.
- **A masked value is only masked if the platform knows it.** Secrets fetched at
  runtime need `::add-mask::` before they touch the log; preloop masking covers
  raw, base64, hex and percent-encoded forms, but nothing it was never told.
- **Never print a credential.** List secrets, tokens and keys by name, scope,
  owner and last use. Never echo, log or copy a value; an audit that leaks
  what it inventories is a new finding.
- **Revoking a credential can delete keys made with it.** Revoking an OAuth
  app's authorization (the `gh` CLI included) or a PAT deletes the SSH and
  deploy keys created through it. Recreate any key still needed in the web UI
  before revoking, and ask the user before revoking anything a consumer still
  depends on.
- **Report evidence, not vibes.** For every finding: the file, the line, the
  trigger that makes it reachable, and whether a base-branch clone of the repo
  is affected (a vulnerable `pull_request_target` in a non-default branch runs
  its own branch's copy — patching only `main` does not fix it).

## Audit sequence

Run the categories in order — each finding feeds the next (a dangerous trigger
makes every downstream injection reachable).

### 0. Credentials and tokens

A stolen long-lived token is how most of these attacks start: a token that can
push a branch can add a workflow, and that workflow gets the secrets.

- Inventory every PAT (classic and fine-grained), OAuth and GitHub App
  authorization, deploy key, and App private key held as a secret. Flag no
  expiry, broad scopes (`repo`, `workflow`, `admin:*`), `workflows` write on
  fine-grained tokens, and tokens with no identifiable consumer.
- The `gh` CLI's OAuth token (`gho_…`) is not listed under PATs and does not
  expire unless the login is `gh auth login --expiring`. Set
  `gh config set expiring_credentials enabled` so future logins expire too.
- Hunt stray copies: shell rc and secrets files, `~/.git-credentials`, git
  remote URLs with an embedded token, `~/.docker/config.json`, `.npmrc`,
  `hosts.yml` on servers, and old agent session logs. A server should never
  hold a person's token.
- Bot accounts with PATs: the usual reason is that pushes made with
  `GITHUB_TOKEN` don't trigger workflows. A GitHub App installation token
  (`actions/create-github-app-token`, scoped to the repos it needs) triggers
  them, expires in an hour, and can't roam the org. Its private key is itself
  long-lived: keep it in an environment secret, not a repository secret.
- GitHub Packages registries (npm, Maven/Gradle, NuGet, RubyGems) accept only
  classic PATs, and npm needs one even for public packages. Inside Actions use
  `GITHUB_TOKEN` and grant the repo access in the package's settings ("Manage
  Actions access"); outside Actions keep the PAT `read:packages` with a short
  expiry.

### 1. Triggers and trust boundary

- `pull_request_target`, `issue_comment`, `workflow_run` run with write
  `GITHUB_TOKEN` and secrets on base-repo trust. Flag every one that checks out
  or executes PR-controlled content (`ref:`/`ref.sha`/`` refs/pull/N/merge ``,
  `git fetch`/`merge` of `head_ref`, downloading and running PR artifacts).
- `workflow_run` consumers: untrusted data still crosses through
  `github.event.workflow_run.*` context and downloaded artifacts. Both must be
  validated, never interpolated or executed.
- Check `branches:`/`branches-ignore` filters on every dangerous trigger —
  unfiltered `pull_request_target` also runs copies living in non-default
  branches.
- `workflow_dispatch`/`repository_dispatch` with secret or token inputs: inputs
  land in logs unless masked.
- Label/approval/`if:` gates: flag `github.event.pull_request.head.ref`
  checkouts behind them (see non-negotiables). `head.sha` or a reviewed merge
  SHA is the only safe ref.
- Any branch can add a workflow. With push access (a stolen token is enough),
  a new `on: push` workflow on a throwaway branch reads every repository and
  organization secret. A job's `environment:` does not gate repository-level
  secrets; only environment secrets with deployment-branch rules and required
  reviewers do. On preloop, a push-style run on an unprotected, non-default
  branch whose workflow (or any local reusable workflow it calls) differs from
  the default branch's copy is downgraded to untrusted: no secrets, no OIDC,
  read-only `GITHUB_TOKEN`, with the withheld reason recorded on the run.

### 2. Script and template injection

- `${{ }}` inside `run:` is evaluated *before* the shell runs — quoting does not
  help. Move untrusted values through `env:` instead.
- `actions/github-script` `script:` + `${{ }}` = JS injection;
  `octokit/graphql-action` `query:` = GraphQL injection; `octokit/request-action`
  `route:` = request injection. Pass values via `env`/inputs, read them inside
  the script.
- `stop-commands`/`add-mask` injection: an attacker who controls logged text can
  stop command processing. On preloop, `::add-path::`/`::set-env::` are gated —
  do not enable `ACTIONS_ALLOW_UNSECURE_COMMANDS`.
- Deprecated commands: `set-env`, `add-path`, `set-output`, `save-state` — the
  env-file equivalents (`$GITHUB_ENV`, `$GITHUB_OUTPUT`) are the safe path.
- The env files are only safe with trusted values. Writing an untrusted value
  to `$GITHUB_ENV` or `$GITHUB_PATH` (a branch name, PR title, artifact
  contents) lets a newline inject `LD_PRELOAD`, `NODE_OPTIONS`, `BASH_ENV` or a
  `PATH` entry for every later step. Validate first, or use a random heredoc
  delimiter for multiline values.

### 3. Secrets

- Never put a secret in a `${{ }}` that feeds `run:`/`script:` directly —
  deliver via `env:` and read inside the process.
- Reusable workflows: `jobs.<id>.secrets` bundles stringified secrets; if the
  callee re-splits them the parts are unmasked. Prefer OIDC or individually
  mapped secrets over packed `creds` strings.
- Scope every secret. On preloop, bind by ref glob, workflow path, job key and
  caller chain:

  ```sh
  plp ci secrets scope DEPLOY_KEY --repo org/repo \
    --branch 'refs/heads/main' --workflow deploy.yml --job deploy
  ```

  Conditions inside one binding AND; bindings OR across. No bindings =
  unrestricted — every production secret should carry at least one.
- Production environment secrets: environment approvals are human-only on
  preloop, so gating deploy secrets on `env + branch + job` is enforceable.
- Signing and release keys (code-signing PEMs, GPG keys, release App keys,
  publish tokens) are the highest-value secrets. A key stored as a repository
  secret is readable by any branch workflow. Keep signing in a KMS or HSM key
  the job can use but never export, reached through OIDC bound to a release
  environment, or go keyless (Sigstore `cosign` and build attestations). Treat
  a key that was ever a repository secret as exposed: rotate rather than
  import it.
- Audit for literals: `grep -rIEn '(SECRET|TOKEN|KEY|PASSWORD)[^:]*:' .github/`
  plus `git log -p .github/workflows` — values committed then "deleted" still
  leak; they need rotation, not removal.

### 4. Actions and supply chain

- Pin every `uses:` to a commit SHA (`@sha`, 40 hex). Tags are mutable.
- Enforce with `.github/workflows/actions.lock` — on preloop the lock records
  the resolved SHAs, and a workflow whose actions drift from it loses its
  OIDC token.
- A top-level SHA pin does not pin what the action pulls in. The lockfile
  expands composite actions' own `uses:`, but not a reusable workflow's
  actions, `docker://` images, local action contents, or `${{ }}`-computed
  refs. Pin images by digest and review those references on their own.
- Package installs must use the lockfile: `npm ci`, `pnpm install
  --frozen-lockfile`, `yarn install --immutable`, `cargo --locked`,
  `pip install --require-hashes`, `uv sync --locked`. A floating install in a
  job with secrets runs whatever the registry serves that day.
- Typosquatting/unclaimed namespaces, composite actions running arbitrary
  shell, JavaScript actions with attacker-reachable inputs, Docker actions
  pulling mutable images — each is a distinct finding class (zizmor:
  `unpinned-uses`, `typosquat-uses`, `impostor-commit`, `unpinned-images`,
  `known-vulnerable-actions`).
- Run `zizmor .github/workflows --persona auditor` where available; feed its
  output through this same map instead of re-deriving severity.

### 5. Cache and artifacts

- Cache scope: entries are namespaced per repository **and ref** on preloop;
  forks read and cannot write; low-trust writes land in scoped keys that cannot
  shadow base. A workflow that writes cache from PR content on a base-branch
  ref is the classic poison — find `actions/cache` save steps reachable from
  `pull_request_target` + PR checkout.
- Caches feeding release jobs: a cache a lower-trust workflow can write and a
  release or deploy job restores is a path into signed output. Release jobs
  should not restore shared caches, or only restore keys written by trusted
  refs.
- `actions/checkout` persists credentials by default
  (`persist-credentials: true`) so later steps can push. Every later step,
  third-party actions included, can read that token. Since checkout v6 it
  lives under `$RUNNER_TEMP` rather than `.git/config`, so a `.git` upload no
  longer leaks it, but it is still readable for the rest of the job. Set
  `persist-credentials: false` unless a later step really pushes or fetches,
  and give that step its own scoped token.
- Never upload the workspace or `.git` as an artifact: older checkouts and
  tools write credentials into it.
- Artifacts are mutable across runs: anything downloaded from another run
  (dawidd6/action-download-artifact, `gh run download`, `gh api`
  artifacts_url, `listWorkflowRunArtifacts`) must be validated — checksum,
  signature, or at minimum never executed directly.
- On preloop, artifacts and logs are scanned for exfiltration at finalize
  (512 MiB budget, a match is refused) — that catches leaks, not logic; the
  workflow still shouldn't run downloaded binaries.

### 6. OIDC and cloud trust

- `permissions: id-token: write` is required for OIDC; audit every job that has
  it. The cloud-side trust must pin `aud` + `sub` (repo + environment/branch),
  or any repo minting the right claims can assume the role.
- preloop OIDC tokens live 300 s and are bound to the repo's immutable numeric
  ID plus `actions.lock`; forks get none.

### 7. GITHUB_TOKEN and permissions

- Default `permissions:` should be `permissions: {}` or `contents: read` at the
  top level; grant write only per-job where needed.
- A workflow without `permissions:` inherits the repository default. Orgs and
  repositories created before February 2023 still default `GITHUB_TOKEN` to
  read/write unless someone changed the setting; check it rather than assume.
- `token_permissions_ceiling` (organization policy) caps what any workflow
  can request — `GET /api/v1/policies/token-ceiling` to read the effective
  ceiling. Not configured = no cap; the workflow's YAML is all that binds it.
- `pull-requests: write` + `issues: write` + `contents: write` on a job that
  runs PR content = maintainer impersonation (approve/merge/comment).

### 8. Runners

- Self-hosted runners are the biggest trust break: any workflow can reach the
  host. Non-ephemeral runners persist state across jobs — a malicious job
  implants a poisoned runner image or tooling cache.
- Registration-token disclosure lets an attacker register a runner and take
  jobs (code + secrets). Treat registration tokens as secrets; rotate on
  exposure.
- preloop's managed pool is the mitigation story: one job per microVM,
  destroyed at end, claimed warm from a paused pool — no shared daemon, no
  residue. Recommend managed runners for anything handling secrets; keep
  GitHub self-hosted runners for low-trust, secret-free work.

## Organization policy (check, don't assume)

`execution_protection` and `token_permissions_ceiling` live on the preloop
organization, not in your repo. Read them with the API:

```text
GET /api/v1/policies/execution-protection   # mode + deny rules
GET /api/v1/policies/token-ceiling          # effective permission ceiling
GET /api/v1/policies/namespace              # cache/namespace isolation rules
```

Both are opt-in and off by default — `evaluate` only logs. If a finding's fix
is one of these policies, the user's org-admin session flips it, or it stays
a reported gap. It is never "covered because the feature exists."

Also: fork PRs fail closed after 24 h without
`POST /api/v1/runs/{id}/approve-fork` — an approval gate the org controls,
not workflow YAML.

## Output format

One finding per row, ordered by reachability × impact:

| # | Severity | File:line | Attack class | Why it is exploitable | Fix applied |
|---|----------|-----------|--------------|-----------------------|-------------|

Then a posture delta: which organization controls the audit enabled (`enforce`,
ceiling, bindings, approval), and what remains open with the reason.

## Verify

- A fix is verified when a real run exercises it: submit the workflow
  (`plp ci run`) and confirm the hardened path behaves —
  a denied event is skipped and logged, a bound secret does not reach an
  unbound job, a drifted action loses its OIDC token.
- `plp ci secrets list` to confirm bindings landed; the audit log records
  the secret-release decision per job.
- Re-run `zizmor`/`actionlint` after edits; do not report a finding as fixed
  from the diff alone.
- A dirty retry inside a paused VM proves the mechanism, not the shipped
  state — the final claim needs a clean run.
