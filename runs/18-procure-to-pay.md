# Run log — 18-procure-to-pay

BreakthruSoftwareFactory run log ([`FACTORY.md`](../FACTORY.md)). Link evidence; write "unknown" rather than guess.

| Field | Value |
| --- | --- |
| App | 18, Procure-to-pay workflow |
| Spec | `specs/18-procure-to-pay.md` |
| Repo | https://github.com/BreakthruDevelopment/18-procure-to-pay |
| Live cloud | aws, us-east-2 — Lambda from a container image behind API Gateway |
| URL | https://app18.breakthruventures.ai — `/health`, `/api/health`, and a ready page at `/` |
| `apps.yaml` PR | [30-apps-infra#105](https://github.com/BreakthruDevelopment/30-apps-infra/pull/105) (2026-12-02, deploy) and [#106](https://github.com/BreakthruDevelopment/30-apps-infra/pull/106) (2026-12-03, re-pinned `sha-520b083`); deploy issue `30-apps-infra#97`, closed 2026-12-02 |
| Image tag | `sha-520b083` |
| Live smoke | **pass**, 2026-12-05, [run 47490278715](https://github.com/BreakthruDevelopment/18-procure-to-pay/actions/runs/47490278715) — `/health` `status: ok` / `replay: ok`, served `version` equal to the pinned tag, `/api/health` answering, a ready page at `/`, and a 404 on an unknown path |
| Catalog status | `done` |

**App 18 is done.** All four parts of the definition of done are in: a filled README, a live smoke that passed
on 2026-12-05, this log, and `status: done` in `catalog.yaml`.

The sections below are in two layers. **"Release: how the deploy was actually solved"** and everything from
**"Close-out"** onward were written at close-out on 2026-12-07. The 2026-11-23 sections are kept as written,
because the deploy problem they describe was real and the way it was resolved is the useful part of this app's
record — app 18 was the first Python app on infra built for Next.js containers, and 19 and 20 inherited the answer.

## Open PRs (as at 2026-11-23)

**None.** `#18` (18.7, batch) merged as `6a39d63`; `#19` (18.8, demo and smoke) merged as `e757f99`.

## Ready for Grok (as at 2026-11-23)

**Nothing.** `#8` was Grok's last slice here and it merged overnight. `#9` (18.10, README) is `grok`'s but stays
unlabelled while it waits on the deploy.

## Release: how the deploy was actually solved

Written 2026-12-07. The four findings below under "Release: blocked, and why" were all closed, by the route its
step 1 called "the first" — app 18 changed, not the shared stack:

| What | Where |
| --- | --- |
| A `lambda` Dockerfile stage on the AWS base image, `publish.yml` pushing `sha-<short commit>` for arm64, a `Lambda image` CI job invoking it through the runtime emulator, `tests/test_lambda_image.py` | `#23` (18.9, `85c8d31`), raised as `#22` |
| Follow-ups from that review | `#25` (18.12, `444d9b2`) |
| A check that the published image is pullable with no credentials | `#27` (`cadbe4d`) |
| Serving-module residuals from the `#25` reviews | `#28` (18.13, `520b083`) |
| `apps.yaml` entry, then re-pinned to current `main` | `30-apps-infra#105`, `#106` |
| README corrected once the smoke had actually run | `#30` (`0a650ea`) |

**The shared stack was not touched**, so apps 1, 5 and 9 were never put at risk — which is what the 2026-11-23
decision to stop was protecting. `30-apps-infra#97` closed on 2026-12-02 and the live smoke passed on 2026-12-05.

### Still open: `#29`, and it is a question rather than a defect

[`#29`](https://github.com/BreakthruDevelopment/18-procure-to-pay/pull/29) adds a `live-smoke.yml` workflow so the
check is **repeatable** after each deploy, rather than a thing someone runs by hand. The smoke it contains has already passed from its
branch — that is the run cited in the header above, and it stands whether or not the PR merges.

It is parked because **Codex raised a correct P1**: `.github/workflows/` is one of app 18's wave-1 foundation
paths, additions included (`AGENTS.md`, "Stack"), and `#29` has no issue behind it and no security-sensitive
`claude` slice naming it as owner. The builder agreed, corrected its own PR body, and left the thread unresolved
rather than resolving away the signal. It declined to open the owning issue itself, on the ground that authorising
one's own unrequested diff is the same error as signing one's own review.

**Worth deciding once, because it is a gap and not a one-off:** `#27` added `.github/workflows/verify-image.yml`
with no issue and no `security-sensitive` label and **was merged**. Either that slipped through and the rule wants
enforcing, or the rule is stricter than intended. `#29` waits on that call. The same shape is parked in app 17 as
`17-agent-container#33`/`#32`.

## Release: blocked, and why (as at 2026-11-23)

`30-apps-infra#97` (18.9, `claude`, security-sensitive) was labelled when `#8` merged, and I stopped rather than
open the `apps.yaml` PR. Four findings, [recorded in full on the issue](https://github.com/BreakthruDevelopment/30-apps-infra/issues/97):

1. **No image exists.** App 18's `main` has only `ci.yml` and `review-gate.yml`; a deployable app has `publish.yml`.
   `apps.yaml` needs an `image` and an immutable `sha-<commit>` tag that `deploy/aws.sh` copies from GHCR into ECR.
   `.github/workflows/` is one of app 18's wave-1 foundation paths, so adding it wants a `claude`
   security-sensitive foundation slice in the app repo.
2. **The image is a CLI; the stack expects an HTTP server.** `stacks/aws/main.tf:320-321` sets `AWS_LWA_PORT=3000`
   and a readiness path — the Lambda Web Adapter. App 18's Dockerfile ends `ENTRYPOINT ["p2p"]`. `health.py`'s
   `handler` is the right shape for a zip/handler Lambda, not for this stack's `package_type = "Image"` behind API
   Gateway.
3. **The deployer's health gate asks for `/api/health`** (`deploy/aws.sh:336`, `deploy/health.sh:13`); the spec and
   `scripts/smoke.sh` say `/health`. One has to move.
4. **The spec says the second AWS account**; `stacks/aws` is one stack, one provider, one shared RDS in the first.

**Why stopping was the right call rather than trying it:** `stacks/aws` is a single Terraform stack covering every
AWS app, applied whole from `main` every 10 minutes. An entry whose image is absent fails the image copy, and the
deployer sets `DEPLOY_STRICT_HEALTH=1`, so a speculative app 18 entry would put **apps 1, 5 and 9's deploys**
behind a failing run that retries three times and is then left alone.

Worth deciding once for the whole Python track: **app 17's deploy (17.7) was cut on 2026-11-22** as a library with
nothing to deploy. App 18 is not that — it has a real endpoint and the definition of done wants a live smoke — but
it is the second Python app that does not fit this infra, and 19 and 20 are coming.

## Who did what

Complete as at close-out. 15 merged PRs by head-branch prefix: **Claude Code 8** (`#10`, `#11`, `#16`, `#23`,
`#25`, `#27`, `#28`, `#30`) and **Grok Build 7** (`#12`, `#13`, `#14`, `#17`, `#18`, `#19`, `#21`). Grok built
nearly half, including the README.

| Role | Harness | PRs |
| --- | --- | --- |
| Planner | Claude Code | spec, issues `#1`–`#9`; backlog `#15`, `#22`, `#24`, `#26` raised out of reviews |
| Full-stack / AI builder | Claude Code (18.1, 18.2, 18.11), Grok Build (18.3–18.8) | `#10`, `#11`, `#16`; `#12`, `#13`, `#14`, `#17`, `#18`, `#19` |
| Serving and publish | Claude Code (18.9, 18.12, 18.13) | `#23`, `#25`, `#27`, `#28` |
| Reviewer | Claude Code on every PR. **Codex ran on all seven `security-sensitive` slices** and each ends `has_unresolved_findings: false`. Four carry formal PR reviews (`#11`, `#12`, `#13`, `#17`); `#10`, `#16` and `#23` carry only its `codex-review-state:v1` marker and receipts as issue comments. `#13` is the one with `has_any_findings: true`, since resolved. Codex also raised the `#29` P1 | marked `ready` on `#23`, `#25` (3 rounds), `#27` (2), `#28`, `#30` |
| DevOps | Claude Code | `30-apps-infra#105`, `#106`; live smoke run 47490278715 |
| Docs writer | Grok Build (README), Claude Code (corrected it after the smoke) | `#21`, `#30` |
| Launch drafts | not drafted — Grok Bot, Michael posts | — |

## Decisions taken 2026-11-23 (overnight Claude Code run)

1. **Fixed Grok's blocking defects on its own branches rather than handing the PRs back** — `#18`
   (`c74283b..4f3f9e8`) and `#19` (`2887b3f..1a68e7a`), both ordinary pushes. Grok Build runs only when Michael
   starts it and does not return to a failed PR, so a blocking verdict left alone strands the slice. Both reviews
   say plainly that the reviewer also wrote the fix.
2. **Neither PR labelled `security-sensitive`, and Codex's quota not spent on them.** The spec marks 18.1–18.6
   with an explicit sentence and omits one for 18.7 and 18.8, and both diffs match that reading: no new tool, no
   new write path, no schema change, no authorization surface. **Michael might have decided otherwise for 18.8**,
   which does add a new public surface in `GET /health` — though that surface gets its second review at 18.9,
   which is security-sensitive.
3. **Did not open the `apps.yaml` PR**, for the reasons under "Release". Opening one was the overnight brief's
   expectation; the facts did not support it.
4. **A wave-5 slice touched a wave-1 foundation path and I accepted it.** `#19` adds one line to
   `.github/workflows/ci.yml` wiring its own `scripts/smoke.sh` into the existing smoke step. It renames no job,
   adds no job, trigger, permission or secret, and a smoke script CI never runs is worse than the edit. Note the
   issue's own generated list of forbidden paths does not include `.github/workflows/` — only the spec prose does
   — so the builder followed its instructions as written. If we want that rule enforced where builders read it, it
   belongs in the issue template for this repo.
5. **Three non-blocking suggestions on each PR were recorded, not fixed**, to keep the diffs to the defect. All
   are shared with existing code rather than introduced by these slices.

## How to count Codex's reviews, because this log got it wrong twice

Worth recording, since two successive drafts of this file stated it wrongly in opposite directions. The trap
itself is already documented in [`roles/reviewer.md`](../roles/reviewer.md) ("Reading Codex's review"), which is
where a reviewer reads it — these drafts simply did not.

`gh api repos/<r>/pulls/<n>/reviews` **does not show all of Codex's work.** On `#10`, `#16` and `#23` it reports as
*issue comments* — a `codex-review-receipt:v1` and a `codex-review-state:v1` marker — and posts no formal review at
all, so a count of `/reviews` returns zero and reads as "Codex never looked". It did; `@codex review` was requested
on each. Check `/issues/<n>/comments` as well.

And read the **marker's fields**, never the receipt's prose. The receipt says "Didn't find any major issues" in a
cheerful voice whatever the state; `codex-review-state:v1` carries `status`, `has_any_findings` and
`has_unresolved_findings`. Those are the facts. `18-procure-to-pay#29` is the live demonstration: its receipt reads
"Didn't find any major issues" while its marker on the same head says `has_unresolved_findings: true` — and the
unresolved finding is the correct P1 that is keeping that PR open.

## Review findings worth keeping

Two blocking defects overnight, both in Grok's slices, both of the kind this track keeps hitting.

**`#18` (18.7) — a budget cut on the last document crashed the run.** The loop carried the budget's reason
whenever a document failed with the budget exhausted, including when that document was the last one, leaving
`stopped_early` set with no `not_reached` document behind it — which `BatchSummary` refuses. The pydantic error was
neither a `P2PError` nor an `OSError`, so it escaped both CLI handlers: a traceback instead of the summary and no
`batch_run` row for the whole run, in the one slice whose job is to always add up. The validator was right and the
loop was wrong, so the loop changed.

**`#19` (18.8) — neither guard on `GET /health` could fail**, which is the recurring defect in its purest form.
`/health` is app 18's entire live surface and the only thing the post-deploy smoke asserts. Three mutations each
left lint, mypy and all 408 tests green: gutting `_round_trip` to `return`; flipping its failure branch to report
`ok`; and the real bug underneath — **app 17's replay errors are not `P2PError`** (`ReplayExhausted` descends from
`RuntimeError`), so a short or malformed recording escaped as an unhandled Lambda error instead of the documented
500 body the smoke reads. Separately, `scripts/smoke.sh --url` asserted only that a `"version"` key was *present*,
never its value, so a deploy still serving the previous image passed the only live check app 18 has. Both fixed;
the script now reads the value and takes `--version sha-<commit>`, which 18.9 should pass.

**Grok's tests were otherwise good, and that is worth recording.** Nine injected defects across the two slices —
`already_advanced` counted as ok, the dotfile filter removed, the >25 refusal removed, `change_key` dropped,
abort-on-first-failure, a `batch_run` row recorded on a refusal, the demo honouring `P2P_DATABASE`, the escalation
scene dropped, redaction made a no-op — each made at least one test fail. And 18.8's demo genuinely derives its
outcomes from the seeded ERP rather than narrating its fixtures: recorded replies carry `confidence: 0.99` and the
demo prints `0.97`, recomputed in code; a flagged supplier's row comes back `ok` with no `change_key` because the
forcing rule blocked staging.

**`ci.yml`'s wheel-import hole is already closed in this repo** — `python -P -c` run from `/tmp`, plus a step that
builds an ERP database from the installed wheel. The overnight brief said it was still open; it is not.

One slice stopped and commented during the build, as the rules require: **18.6** needed a case-wide read the
wave-1 foundation does not expose and is forbidden to add, which became
[`#15`](https://github.com/BreakthruDevelopment/18-procure-to-pay/issues/15) (18.11) and was built as `#16`.

## Close-out (2026-12-07)

| Definition of done | State |
| --- | --- |
| Filled README (no template placeholder) | **yes** — `#21`, corrected by `#30` once the smoke had run |
| Live smoke pass after the latest deploy | **yes** — run 47490278715, 2026-12-05, against the tag `apps.yaml` still pins |
| Run log | **this file** |
| `catalog.yaml` `status: done` | **set in this PR** |

Gate table:

| Gate | Evidence |
| --- | --- |
| 1 Spec | `specs/18-procure-to-pay.md` |
| 2 Build | 15 merged PRs, `#10`–`#30`: Claude Code 8, Grok Build 7 |
| 3 Review | `Reviewer: claude-code` `ready` on `#23`, `#25`, `#27`, `#28`, `#30`; Codex on all seven `security-sensitive` slices, none left unresolved (see "Who did what") |
| 4 Release | `30-apps-infra#105`/`#106`, `sha-520b083`; live smoke **pass** 2026-12-05 |
| 5 Close-out | This log, `catalog.yaml` `done`. `#29` left open deliberately (above). Launch drafts not drafted |

**What this app is still waiting on, and it is not app 18's own work:** it pins app 17 at `v0.1.0`, which predates
the approval-record freeze (`17-agent-container#13`). `17-agent-container#27` tracks it; the fix is on app 17's
`main` and reaches nobody because no tag carries it, and tag creation is blocked in the agent environment. App 18's
staged-approval flow is one of the two consumers that fix was written for, so this is worth doing before the
portfolio is shown.

## First three steps tomorrow (as at 2026-11-23 — all three are done)

1. **Decide how a Python CLI serves one endpoint on this infra** (`30-apps-infra#97`). Either the image gains the
   Lambda Web Adapter and a minimal server on port 3000 returning `health_payload()` — app 18 then fits the
   existing stack unchanged — or the stack grows a per-app handler and health-path option. The first touches only
   app 18; the second touches shared infra every other app depends on. This is Michael's call because it changes
   what the spec promised, and it decides 19 and 20 as well.
2. **Open the foundation slice that adds `publish.yml`** to app 18 (`claude`, security-sensitive, copied from the
   template so the tag is multi-arch), since nothing can deploy without an image.
3. **Then the `apps.yaml` entry, the live smoke with `--version sha-<commit>`, and close-out** — `#9` (README),
   catalog status, this log and `BRIEFING.md`.

## What slipped or surprised us

Grok built six of the nine merged PRs here, more than on any app so far, and the work was good. The cost is that
Grok cannot answer a review, so every blocking finding on its PRs is Claude's to fix or the slice waits for
Michael — that is now the shape of this app's critical path, not a one-off.

The real surprise is the deploy. The track's definition of done assumes a containerised web app, and app 18 is a
command-line tool with one health endpoint. Nobody checked that against `stacks/aws` when the spec was written, so
"add it to `apps.yaml`" was carried as settled work through planning, the spec and the overnight brief, and only
turned out to be a design decision when someone tried to do it at one in the morning.
