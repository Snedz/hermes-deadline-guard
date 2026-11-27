# Deadline Guard idea plan

## Summary

**Owner review draft · 2026-11-27 · Recommendation: build a bounded pilot after approval.** Evolve the existing MIT Hermes plugin into a local Markdown deadline preflight for founders and small teams: tell the human what needs action next, and refuse to propose a submission without a receipt link. Keep the tracker, edits, and final submissions in human hands.

## Current state

- The public repo is a working Python 3.11+ stdlib plugin, not a greenfield app. The full local history has three commits: initial release (`df90876`), isolated Hermes capability-probe imports for v0.1.7 (`7d952f7`), and bytecode cleanup (`e79b9e9`). No `AGENTS.md`, formal specs, prior research/plan, or tracked CI workflow/build manifest was found in the public checkout. [README](../README.md), [install guide](../INSTALL.md), [demo](../DEMO.md), and [skill](../skills/deadline-guard/SKILL.md) are the existing product and workflow references; the bundled table is fictional.
- `plugin.yaml` declares Hermes `>=0.21.4`. `__init__.py` registers four tools, an optional daily blueprint, and a skill; `schemas.py` and `tools.py` define the tool interface; `parser.py` handles table, date, and proposal rules; `cron.py` prints a digest or installs a wrapper under `$HERMES_HOME/scripts/`. The proposal tool never edits the tracker. `demo_cli.py`, `install_smoke.py`, `export_public.py`, lints, and `tests/` cover the public packaging and demo.
- The release is already a [community Marketplace listing](https://hermes-agent.nousresearch.com/marketplace/deadline-guard), [pinned at `e79b9e9`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/deadline-guard.yaml) via [merged catalog PR #154112](https://github.com/NousResearch/hermes-agent/pull/154112). That PR reports validation on Hermes 0.23.0. The listing describes four urgency buckets; the pinned parser actually uses date-only overdue and three-day warnings plus a founder-step window based on calendar-date arithmetic. Market the behavior we verify, not the stronger listing language.
- Quick checks on Python 3.12.16: plain `python -m unittest` discovered **0** tests (exit 5); the documented `python3 -m unittest discover -s tests -v` ran **54**, **47 passed / 7 skipped** (public export omits the catalog draft and shell demo). `python3 install_smoke.py` passed (clean staged copy, unit/manifest/golden demo); `python3 export_public.py --check` passed; `python3 sync_lint.py` reported no catalog file. No separate build step. Hermes CLI and live cron were not available for this review.

## Research findings

**Problem and first users.** The useful moment isn't adding another due date: it's when an agent can prepare the work but a founder must approve, publish, or submit it, and “done” isn't trustworthy until someone has the confirmation. Start with Hermes-using solo founders and small release/launch teams who already maintain a Markdown tracker. Grant/reporting operators are adjacent, not the initial market: [Grants.gov](https://grants.gov/learn-grants/grants-101/post-award-phase) notes that reporting requirements, schedules, and systems vary by grant. This supports the general deadline problem, not demand for this plugin. No user interviews, adoption data, or willingness-to-pay evidence were available.

**Alternatives and pricing** (public USD prices checked 2026-11-27):

| Alternative | What it already provides | Implication |
|---|---|---|
| [Todoist](https://www.todoist.com/pricing) | Free reminders; dedicated deadlines and custom reminders on Pro ($5/month billed yearly or $7 monthly). | Pick this for personal reminders and task UI; do not compete on basic reminders. |
| [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) / [pricing](https://github.com/pricing) | Issue/PR-linked boards, custom fields, workflows, and Actions; GitHub Free is $0 and Team is $4/user/month. | Strong when GitHub is already the system of record. A receipt field plus a workflow can approximate the gate; avoid forcing a second tracker. |
| [GrantCue](https://www.grantcue.com/features/deadline-and-report-tracking) / [pricing](https://www.grantcue.com/pricing) | Grant schedules, compliance due dates, approvals and reminders; free for one user and ten tracked grants, Essentials $29/month on monthly billing. | Better for a complete grant lifecycle. Avoid grant-specific compliance or audit claims. |
| [Hermes cron](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron) plus a prompt/skill | Can already schedule reminders and send results; no-agent mode can deliver deterministic script output. | Reuse scheduling; differentiate on repeatable Markdown validation and the receipt rule, not chat summaries. |
| [Hackathon Judge](https://hermes-agent.nousresearch.com/marketplace/hackathon-judge) | Source-linked Hermes submission/catalog preflight. | Complementary for a competition entry, not a general deadline and human-handoff tracker. |

**Hackathon.** The repo explicitly identifies the Nous Hermes Agent Plugin Hackathon. The [official announcement](https://x.com/NousResearch/status/2118094256438936062) ([organizer's LinkedIn copy](https://www.linkedin.com/posts/nousresearch_the-hermes-agent-plugin-hackathon-starts-activity-7524166006303322112-snFJ)) says every plugin kind is eligible, with $20,000 in cash prizes. Open a catalog PR, post a working demo **under 90 seconds** on X tagging **@NousResearch**, and send both links through the [Typeform](https://form.typeform.com/to/FwJLvOln). The PR could still be open at entry time. Judging: usefulness, reliability, polish, creativity; preference for doing more than a prompt or skill. The announced deadline was **Nov 11, 2026 at 5 PM EST (22:00 UTC)** ([dated event listing](https://hacklist.io/hackathon/ace12ad6-caab-48e0-86f1-0ff90ce26657)); the form now shows closed. Catalog admission is verified; the demo post, form submission, and any result were not verified. This is a post-hackathon plan, not a late-entry plan.

**Platform.** The [Hermes plugin guide](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins) documents public registration APIs, local validation and isolated plugin doctor. [Catalog policy](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/README.md) requires exact SHA pins, human review, truthful disclosures, public extension APIs, and respect for approvals and unattended runs. [Blueprints](https://hermes-agent.nousresearch.com/docs/reference/automation-blueprints-catalog) require confirmation and are profile-scoped; disabling a plugin does not remove an already-created job. Hermes may deliver output to chat; “local tracker” is not a guarantee that report text will stay on the machine. Android/iOS and app-store policy are out of scope for this Hermes/Python pilot.

## Reuse candidates

GitHub repository and commit pages opened on 2026-11-27. Stars are a snapshot; activity is the latest commit shown on the default-branch history.

| Repository | License | Stars | Last activity | Exactly how to use it |
|---|---|---:|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | MIT | 266,613 | [2026-11-27](https://github.com/NousResearch/hermes-agent/commits/main/) | Run official install/validation and profile-scoped cron in the pilot; use `register_tool`/blueprints instead of writing a scheduler or forking the runtime. |
| [NousResearch/hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) | MIT | 824 | [2026-11-25](https://github.com/NousResearch/hermes-official-plugins/commits/main/) | Use as reference for native plugin layout and packaging; keep the community release in this repo. Do not vendor its runtime or assume each plugin shares the root license. |
| [executablebooks/markdown-it-py](https://github.com/executablebooks/markdown-it-py) | MIT | 1,405 | [2026-11-10](https://github.com/executablebooks/markdown-it-py/commits/master/) | Use the table rule as a development comparison for first-table boundaries and escaped pipes; consider consuming table tokens only if real trackers justify a dependency. |
| [scrapinghub/dateparser](https://github.com/scrapinghub/dateparser) | BSD-3-Clause | 2,867 | [2026-11-18](https://github.com/scrapinghub/dateparser/commits/master/) | Defer. If ambiguous external date strings recur, use it in an opt-in import preview with explicit locale/timezone and human confirmation before writing ISO dates, never to infer deadlines at scan time. |

No copyleft licenses among the selected candidates. Reuse the existing parser, fixtures, tool registration and smoke harness first; no new runtime packages for Milestone 1.

## Options considered

| Direction | Upside | Downside | Verdict |
|---|---|---|---|
| Keep current direction: maintain the hackathon plugin as shipped | Minimal work; preserves a listed demo and stdlib install. | Date, row and receipt edge cases make pilot results hard to trust; README/demo and catalog claims can drift. | Keep only if no pilot user is available. |
| Harden the local Markdown preflight and trial it on a real workflow | Reuses the working plugin, targets a specific failure, and makes the human handoff testable. | Requires a narrow input contract, runtime verification, and a pilot owner. | **Selected.** |
| Fold a portable preflight into an existing ops repo or GitHub Projects workflow | Fits teams with an established tracker; fewer separately maintained surfaces. | No owner-approved destination; risks duplicate sources of truth or losing the native Hermes workflow. | Revisit if pilot users prefer the existing ops tracker. |
| Build a hosted deadline/compliance dashboard with integrations | More collaboration and reporting surfaces. | Crowded alternatives; new identity, privacy, synchronization, and support burden without demand evidence. | Defer. |

## Final idea

**Deadline Guard: a read-only preflight for human-owned submissions.** For a configured Markdown tracker, produce an actionable deadline/founder queue and an unapplied status proposal. The founder owns approvals, submission, receipt verification, and edits. A syntactically acceptable link is a prerequisite for the tool's proposal; it is **not** evidence that the destination exists or that submission succeeded. Direct edits and external actions are outside the tool's enforcement.

Start with one repeatable workflow (for example, a release with a human publish/confirm step), one tracker, one Hermes profile, and one human operator. The advantage over a prompt is reproducible results on the same inputs; the advantage over a hosted task manager is no second system of record. Keep MIT, Python stdlib, and no product fee for the pilot; the operator supplies Hermes hosting/model access if used. No automatic edits or submissions, new network integration, hosted UI, billing, or compliance certification.

## Milestones

### Milestone 1 — Verify one real handoff end to end

**Estimate:** 2–3 engineering days after owner approval and access to an isolated Hermes profile, followed by a one-week pilot. Reuse the existing public fixture and demo for regression; use an owner-approved local tracker for the pilot. Keep tool names and the documented table columns compatible; document any intentional behavior change.

Acceptance criteria:

1. **Reliable input.** With fixture examples, scan the first supported pipe table only; handle an escaped pipe in a cell, and report unsupported/malformed input (including invalid calendar dates and missing required columns) with actionable diagnostics instead of a false clean result or raw exception. If no tracker is configured, identify the bundled fixture as demo data.
2. **Predictable time basis.** Document calendar-date semantics in Eastern time for the existing date-based format, not an exact hourly SLA. Under fixed dates, assert overdue/today/upcoming and founder-step-window boundaries; do not silently drop an open row whose founder step is already overdue. Align docs and output with verified behavior, including same-day cutoffs not enforced in this milestone.
3. **Human-owned proposal.** Prefer an exact item match; reject ambiguous partial or duplicate matches. A submitted-like proposal without an absolute HTTP(S) URL with a hostname is refused (including bare `https://`); a suitable fixture URL is accepted without any fetch. The proposal remains unapplied and the input file is unchanged in all cases.
4. **Trust boundary.** In the supported pilot flow, the agent reads only the owner-configured tracker (or bundled demo when unconfigured); agent-supplied paths cannot broaden that access. The scan/proposal do not invoke the network, use secrets or write files. Test missing/unreadable tracker behavior. Scheduling is operator opt-in, with a local-only target first, explicit script-write disclosure for script install, and documented pause/removal. Routine digest output does not include receipt URLs.
5. **Release-candidate verification.** Run the documented unit discovery, clean install smoke and export checks. Record the exact Hermes version tested and successful `hermes plugins install` / `hermes plugins validate --install-deps` in an isolated profile. Replay the fixture and trigger one locally delivered scheduled digest; compare its warnings and founder queue to the interactive tools, and verify no tracker edits. Update the install/runbook for the tested version. This does not require any catalog PR.
6. **Pilot exit gate.** Over one week, the operator reconciles results against the tracker and confirms one real human handoff was surfaced before its expected date, with no unexplained missing or wrong-row alerts. Record whether the digest changed the next action and whether setup was repeatable. If there is no real handoff or no pilot owner, do not treat a demo replay as validation; pause further build.

### Milestone 2 — Publish a validated maintenance release

Only if the pilot passes: tighten the public runbook and disclosures, record the supported Hermes version(s), and, with owner approval, propose a new catalog SHA for the verified release. Evaluate a durable human-entered receipt field only if the pilot shows real need for auditing manual edits.

### Milestone 3 — Expand only on evidence

Repeat with a second operator or workflow. If users already keep all work in GitHub Projects or one ops repo, assess a single-source integration or move instead of asking them to duplicate trackers. Add calendar/import formats or narrower time-of-day rules only if recurring pilot misses justify them.

## Risks

- **Low demand after the event:** A Marketplace entry is distribution, not usage. Cap work at Milestone 1 until a named maintainer and a real handoff exist.
- **False confidence:** Current validation only checks a URL prefix, the scan skips closed rows, and direct edits bypass the plugin. No attestation of submission or compliance. Make the proposal boundary explicit.
- **False clean or late alerts:** Simple parsing can combine multiple tables; date extraction discards time of day and invalid calendar values can fail. Use strict diagnostics and calendar-boundary fixtures rather than promise exact hourly cutoffs.
- **Path and delivery exposure:** Current per-call override can select any readable path, and cron can expose report text to its configured target. Limit agent-facing reads, keep report output minimal and local initially, and clean up profile jobs after the pilot.
- **Hermes drift:** Local smoke is not runtime or scheduler validation; older profiles may not support the blueprint and documented CLI syntax can change. Record the tested version and use the official CLI in an isolated profile.

## Open decisions for the owner

1. Which workflow, tracker, and operator will run the one-week pilot?
2. Are Eastern calendar dates adequate for that workflow, or does it require exact cutoff times?
3. Is a proposal-time receipt check enough, or is there a real need for an audit trail of manual edits?
4. Who will maintain the listing, and should a successful pilot lead to a catalog re-pin or stay internal?
5. Is there a canonical ops repo or GitHub Project the tracker must stay in?

## Recommendation

**Build Milestone 1 only after owner approval and a named pilot operator.** Keep the existing repo and listing; do not fund a standalone app or a second tracking system. If there is no repeatable pilot workflow or no measurable handoff improvement, pause while keeping the working MIT release available. Revisit a merge only if the owner identifies the canonical tracker and its maintainer wants to own the preflight.
