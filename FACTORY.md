# BreakthruSoftwareFactory

**BreakthruSoftwareFactory** is the official name of the process this repo runs: the agent team, the five daily
gates and the definition of done that turn one `catalog.yaml` entry into one live, documented app. It is not a
separate repo or product; the factory *is* this playbook (`AGENTS.md`, `roles/`, `runbooks/`, `catalog.yaml`,
`specs/`, `runs/`) applied to the repos tagged `30-apps-30-days`.

It was named and hardened on 2026-11-10, after apps 1–12 and before apps 13–30
([retrospective](runs/retro-01-12.md)).

## Who does what

Michael Parrott (Breakthru Ventures) owns the factory. He merges spec PRs (gate 1, scope approval), enters secrets
and owns branch protection. On app repos, any harness may squash-merge a PR once CI and the required review are green
on the current head; Claude Code also merges green deploy (`30-apps-infra`) and playbook (`ai-dev-os`) PRs under
Michael's standing instruction. The full rule is in [`AGENTS.md`](AGENTS.md).

| Role (`roles/`) | Default harness | Notes |
| --- | --- | --- |
| Planner | Claude Code | Specs and issues |
| Full-stack builder | Grok Build or Codex, by issue | Claude Code for template changes and security-critical slices; Grok Bot as backup |
| AI builder | Claude Code | |
| UI builder | Grok Build | Grok Bot as backup |
| Reviewer | Claude Code on every PR; Codex second review on security-sensitive PRs | Required: see gate 3 |
| DevOps | Claude Code | Deploys through `30-apps-infra` |
| Docs writer | Grok Build | Claude Code or Codex if Grok is out of usage |
| Ops monitor | Claude Code, scheduled task at 5:37 AM Central | Posts to the `Ops report (nightly)` issue |

- **Grok Bot** holds no secrets and never merges. When Grok Build is out of usage, it builds issues Michael pastes
  in (as `ui-builder` or `fullstack-builder`) on `grok/<task>` branches, opening PRs that pass the same gates as
  everyone else's. It also drafts launch posts (X, LinkedIn) and a two-minute demo script from what Michael pastes
  in; Michael posts.
- **Antigravity replaced Jules** as of 2026-11-09, and was itself **retired on 2026-11-20** without coming off
  trial. New work is planned to three harnesses only: Claude Code, Codex and Grok Build.
- **Labels are the start signal:** `claude`, `codex`, `grok` (and historically `antigravity`), added only once an issue's dependencies
  are closed ([below](#waves-and-the-start-signal)). Grok Build is a CLI on Michael's Mac, run by
  `scripts/run-harness.sh` ([runbook](runbooks/harnesses-on-mac.md)).
- **Usage limits:** relabel the issues to another harness that can take the role. Never buy credits.

## The five gates

Every app passes all five, in order. A gate is passed when its evidence is in GitHub, not when someone says so.

| # | Gate | What happens | Passed when |
| --- | --- | --- | --- |
| 1 | **Spec** | The planner writes `specs/NN-slug.md` (from `templates/spec.md`) with its slices in waves, wave 1 being the foundation (below). Once the spec is merged, `scripts/open-issues.py` opens one issue per slice: a role in the title, a `Planned harness:` line, `## Dependencies` as full issue URLs, and a Codex second-review note where the slice is security-sensitive. Only dependency-free issues get their harness label. | Michael has approved the scope (he merges the spec PR) and the issues exist. |
| 2 | **Build** | `scripts/release-labels.py` adds each issue's planned harness label once every dependency is done, i.e. completed or merged (Claude after each merge, the ops monitor nightly). Each harness opens PRs from `<harness>/<task>` branches. Only the wave 1 slice touches the schema, migrations, auth and access rules; a builder whose data layer isn't on `main` stops and comments. | CI is green on the PR: lint, types, tests, build, smoke (`Lint, test, build, smoke`). |
| 3 | **Review** | Required. Claude Code (reviewer role) reviews every PR; Codex also reviews PRs labelled `security-sensitive`. Each posts a GitHub PR review ending in the reviewer marker (below). Once this gate and gate 2 are green on the current head, any harness may squash-merge an **app-repo** PR ([`AGENTS.md`](AGENTS.md)). | The `Reviewer sign-off` check is green on the head commit. **No merge without it.** |
| 4 | **Release** | DevOps adds or bumps the app in `30-apps-infra` `apps.yaml` (a PR Claude Code merges once its checks and plan are clean), the deploy runs, and DevOps runs `scripts/smoke.sh` against the live URL. | Live smoke passes at `https://appN.breakthruventures.ai` and `/api/health` answers. |
| 5 | **Close-out** | Run log written (`runs/NN-slug.md`), `catalog.yaml` status and `BRIEFING.md` "Where things stand" updated, README filled. Grok Bot drafts the X and LinkedIn posts and the two-minute demo script; Michael posts. | The definition of done below is met. |

### Waves and the start signal

Added 2026-11-14 after the app 13 incident below.

- **Waves.** A spec's Issues section groups slices into waves. **Wave 1 is the foundation**: schema, migrations,
  roles, access rules and auth config, always `claude` and `security-sensitive`. <!-- wave1:begin -->
The paths the pre-push guard enforces, and what each is: `src/lib/db/` (the Drizzle schema and its generated SQL); `drizzle/` (the committed migrations); `drizzle.config.ts` (how they are generated); `src/lib/auth/` (where role and permission code lives); `src/lib/access.ts` (the per-row access rules); `src/lib/access/` (the same, once they outgrow one file); `src/proxy.ts` (in front of every request); `src/middleware.ts` (likewise); `p2p/core/` (a Python-track repo's data layer and access rules); `kit/core/` (the same, in app 19); `erp/` (the simulated ERP's schema and seed); `contracts/` (a contract frozen from another app). One list, `WAVE1_PATHS` in `scripts/issuelib.py`, mirrored by `WAVE1_RE` in `scripts/run-harness.sh`. A repo has only one of these groups. A spec may protect more than the guard can express: today app 17's `agent_container/core/`, where a later slice may add files but not edit them. That distinction is why the path is outside the guard and must stay outside it: `wave1_files` matches on path prefix and `git diff --name-only` lists an addition exactly like an edit, so adding the path would refuse slice 17.5's push and strand its branch. This paragraph is generated by `scripts/sync-wave1-docs.py`; edit the list and the notes in those files, not here.
<!-- wave1:end -->
  No slice outside wave 1 creates or edits a foundation path unless a **security-sensitive `claude` slice** is
  named as its owner (e.g. of a CSP in `src/proxy.ts`). **Grok Build and Codex never touch a path that is in
  `WAVE1_PATHS`, whatever a spec says** — a spec cannot hand one to them, and the runner refuses such a branch
  regardless of labels, so a slice written that way would simply be undeliverable. The single exception is a
  foundation path deliberately left *outside* the guard — today only app 17's `agent_container/core/` — where a
  non-security-sensitive slice may **add** files and still may not edit existing ones; 17.5 adding `core/log.py`
  is that case. If a later slice needs a schema change, the spec gives that change its own foundation slice, or
  the builder stops and comments on the issue. Later waves list their
  dependencies as before, and every slice not planned for `claude` depends, directly or not, on wave 1.
- **Planned harness vs start signal.** Every issue body has a `Planned harness: <name>` line (the owner) and a
  `## Dependencies` section of full issue URLs (or `None`). The harness label is the start signal
  and appears only when every dependency is done: an issue closed as completed (not "not planned" or a duplicate),
  or a merged PR. `scripts/open-issues.py` opens a spec's issues that way (it
  checks the wave rules first, never duplicates an issue, and has `--dry-run`); `scripts/release-labels.py` adds the
  planned label as dependencies close, once per issue. Claude runs it after every merge into an app repo or
  `30-apps-infra`; the ops monitor runs it nightly. It leaves alone an issue labelled `hold`, and one whose label
  was taken away after its release (by a person or the runner; `open-issues.py` records a release when it labels at
  creation), so a removal sticks until a person adds the label back.
- **The Mac runner fails closed.** `scripts/run-harness.sh` won't claim an issue without a `## Dependencies`
  section, with a bare `#N` or `repo#N` there, or without a `Planned harness:` line naming its harness. Before
  pushing, it refuses every branch that changes a path in `WAVE1_PATHS`, whatever the issue's labels (every owner
  of one is a `claude` slice, and a spec may not name another harness): the branch stays on the Mac and the issue gets a comment naming the files. That check
  compares with the `main` commit recorded before the harness ran (not the clone's `origin/main`, which the harness
  could move), and holds the push if the branch doesn't build on that commit or git can't list its changes. A
  harness that finds its data layer missing writes `.harness/blocked.md` instead of committing; the runner posts it
  quoted (no HTML comments or @mentions), removes the harness label and adds `hold`. Between runs it trusts a clone
  only if origin is the repo's https URL and `.git/config` holds nothing outside a short allow list (checked again
  straight after every harness run); its own git calls ignore the clone's hooks and fsmonitor. It skips issues
  labelled `hold`.
- **Prerequisites that aren't issues** (a Day 0 step such as `D4`) go in `## Dependencies` as plain text.
  `open-issues.py` opens such an issue with `hold` and no harness label; **Claude removes `hold` when the step is
  done**, and `release-labels.py` then adds the label once the issue dependencies are done too.
- **Follow-up, not built yet:** an app-repo CI check that fails when a PR not labelled `security-sensitive` changes
  the foundation paths. The runner only guards Grok Build on the Mac; that check would also cover
  Codex, Grok Bot and people.
- **Migrations.** A builder rebases on `main` before its PR and regenerates its migration if another merged first:
  never two `drizzle/NNNN_*` files with the same number.

**Incident, 2026-11-14 (app 13).** The issue-opening step labelled every app 13 issue at once, including Grok's
UI issues whose dependency (13.1, the data layer, `claude`) was still open. Their `## Dependencies` used bare `#1`,
which the runner's dependency check couldn't see (it read only full URLs), so the Mac runner started them. Grok
invented its own schema, migrations, RBAC and session code in `13-field-service` PRs #9 and #10, each adding a
different `drizzle/0004_*`, and started #6. The PRs are held, and Michael suspended Grok and Antigravity until the
data layers are complete. Labels came off every issue with open dependencies, and dependency references were
rewritten as full URLs. The rules above close each gap: the label waits for the dependencies, the runner refuses
what it can't check, and no branch outside wave 1 can push foundation files.

### Gate 3 in detail: the reviewer marker

The reviewer posts its findings as a pull request **review** (type *Comment*: every harness works as the same
GitHub account, and GitHub doesn't let an account approve its own PR). The review body ends with:

```
Reviewer: claude-code
Verdict: ready
```

Codex uses `Reviewer: codex`. `Verdict: blocking` means changes are needed. The
[`Review gate`](.github/workflows/review-gate.yml) workflow turns that into the `Reviewer sign-off` check:

- it needs the newest `claude-code` review to be on the PR's **current head commit** with `Verdict: ready`;
- if the PR is labelled `security-sensitive`, it needs the same from `codex`: either a review marked `Reviewer: codex` / `Verdict: ready`, or Codex's own GitHub review (comment `@codex review`) reporting no unresolved findings on the head commit, since Codex's app doesn't write the marker lines;
- a push after review fails the check until the reviewer reviews again.

This is a status check, not a human-approval count: required approvals stay at **0**. On app repos, a green
`Reviewer sign-off` plus green CI on the current head is what allows a harness to squash-merge; it is not a
substitute for those checks. Never bypass branch protection or use an admin merge. Because all agents share one
account, the marker guards against skipped reviews by mistake, not against that account. Michael's merge remains
the control for spec PRs; he can stop or reverse any other merge or deploy.

The planner marks a slice security-sensitive in the spec and issue (auth, roles and access, payments, tenancy, file
upload, tokens or secrets handling, AI tool use that writes data). The builder or reviewer adds the
`security-sensitive` label to the PR. `create-app-repos.py` creates the label (red, "Needs a Codex second review")
on every repo it creates or completes. For repos made before that, `python3 scripts/create-app-repos.py
--labels-only` adds it to apps 01–12 (one-off, by hand, with `REPO_CREATOR_TOKEN` set; it touches labels only).

After a marked review, the gate's `pull_request_review` run re-runs the PR's earlier `pull_request` run for the same
commit, so the required check turns green without anyone clicking re-run. App repos' caller workflow must grant
`actions: write` for that ([`runbooks/daily.md`](runbooks/daily.md#review-gate-turning-it-on)).

## Definition of done

An app is **done** only when all four hold, each with a link in its run log:

1. **Filled README.** The app repo's README follows `templates/app-readme.md`: the template's "What this app does"
   placeholder is gone, the live URL is real, and the demo script is there. No README still reads "30 Apps Template".
2. **Live smoke.** `scripts/smoke.sh` passed against the live URL after the latest deploy, and `/api/health`
   answers with the deployed image tag.
3. **Run log.** `runs/NN-slug.md` exists, from `templates/run-log.md`: who did what, review findings, deploy, smoke
   result, what slipped.
4. **Catalog status.** `catalog.yaml` says `status: done` for the app, and `BRIEFING.md` "Where things stand" agrees.

### Catalog status values

| Status | Meaning |
| --- | --- |
| `planned` | In the catalog; no repo or spec work yet |
| `building` | Repo exists and issues or PRs are in flight; not in `apps.yaml` yet |
| `deployed` | In `30-apps-infra` `apps.yaml` and answering `/api/health` at its domain; close-out not finished |
| `done` | Meets the definition of done above |

The `Check` workflow refuses an unknown status and refuses `done` without a run log.

### An app with no deployable surface (Michael's call, 2026-12-07)

A repo that ships **no deployable surface** — a library the other apps import, rather than an application with
pages, a database or an HTTP endpoint — cannot clear conditions 1 and 2 as written: it has no live URL to put in
its README and nothing deployed to smoke. For such an app, and only such an app:

- **Condition 1** is met by a README that says plainly there is no deployed surface and shows how to run the thing,
  instead of linking a live URL.
- **Condition 2** is met by the **CI smoke on `main`** in place of a live smoke. The run log must record that it was
  the CI smoke **and what that smoke actually exercises** — a smoke that imports the source tree rather than the
  built artifact does not count, which is not hypothetical: until `17-agent-container` PR #17 landed, both of that
  job's `python -c` steps imported the checkout rather than the wheel, and a wheel whose `core/__init__.py` raised
  `ImportError` passed with exit 0.

**Nothing else relaxes.** An app with a web surface keeps the live-smoke bar exactly as written. Raised as
[`ai-dev-os#69`](https://github.com/BreakthruDevelopment/ai-dev-os/issues/69) out of app 17's close-out, and
deliberately not drafted by the app that wanted the exemption.

**Who is eligible today: app 17 only.** It is a Python library — no pages, no database, no auth — and 17.7, the one
deployable thing in it, was cut on 2026-11-22 (`30-apps-infra#96`, closed as not planned). Apps 18, 19 and 20 all
have a deployable surface and all deploy, so none of them is eligible. App 20 in particular **is** deployed and
still owes a live smoke
([`20-discovery-workbench#81`](https://github.com/BreakthruDevelopment/20-discovery-workbench/issues/81)); this
carve-out does not excuse it, and "the session's network cannot reach the host" is not the same thing as "there is
nothing to reach".

**Known gap in this rule, tracked as [`ai-dev-os#80`](https://github.com/BreakthruDevelopment/ai-dev-os/issues/80).**
Eligibility turns on what a repo **ships today**, not on what its spec promised, so an app could in principle become
eligible by cutting its deploy slice late — which is how app 17 reached it. Tightening the test to spec time would
retroactively disqualify the only app the rule was written for, so the loose version stands and `#80` holds the
options. **Do not read the gap as permission:** a late cut is Michael's to make, and `30-apps-infra#96`'s closing
comment records 17.7's cut as his. Note that is the comment's own word and not something GitHub can confirm — every
harness acts as the `BreakthruDevelopment` account, so `closed_by` cannot tell a person from an agent here. That
limitation is itself why `#80` is open rather than settled.

## Branch protection, as it stands (checked 2026-11-13)

From the live rulesets (`gh api repos/BreakthruDevelopment/<repo>/rulesets` and `/rulesets/<id>`). Every ruleset
below is `protect-main`, active on the default branch: no deletion, no force push, PR required with 0 approvals,
plus the required checks listed.

| Repos | Required checks on `main` |
| --- | --- |
| `ai-dev-os` | `check` and `Reviewer sign-off` |
| `30-apps-infra` | `Validate aws`, `Validate azure`, `Validate gcp`, `Validate oci` |
| `30-apps-template`, `01`–`12` app repos | `Lint, test, build, smoke` and `review / Reviewer sign-off` (template and 01–04 added by Michael 2026-11-14) |

For the remaining repos, the recommended ruleset is in
[`runbooks/daily.md`](runbooks/daily.md#review-gate-turning-it-on).
