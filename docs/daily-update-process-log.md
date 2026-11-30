# Daily evening update (issue #13): process log

Not committed. Written for review.

All times are America/New_York (UTC-5) on 2026-11-25 unless marked otherwise. Times come from GitHub timestamps and git commit timestamps. Where a phase had no timestamp, the time is marked "approx." and based on the order of events in the session.

## Timeline

| # | Phase | Start | End | Length | Outcome |
|---|---|---|---|---|---|
| 0 | Repo setup: GitHub issue tracker, triage labels, agent models, two specialist agents | before 18:21 | 18:21 | approx. | Commit `d9c9741` |
| 1 | Grilling on issue #13 (4 rounds, 29 questions) | 18:12 (issue opened) | approx. 18:47 | approx. 35 min | Design settled |
| 2 | Spec (issue #14), drafted and published | approx. 18:40 | 18:48 | approx. 8 min | Issue #14 |
| 3 | Ticket breakdown (15 tickets, 3 waves), approved and published | approx. 18:49 | 18:53 | approx. 4 min | Issues #15–#29 |
| 4 | Tracking issue | 19:03 | 19:03 | instant | Issue #30 |
| 5 | Approved packages installed (`bullmq`, `pg`, `@openrouter/sdk`) | approx. 18:50 | 18:56 | approx. 6 min | Commit `8a59f95` |
| 6 | Wave 1 (tickets #15–#19): five parallel agents, one worktree each | approx. 18:57 | 19:04 | 4 to 7 min per agent | Squash-merged 19:04 |
| 7 | Wave 1 fixes (#15 date basis, retry, real-DB test; #16 dedup key, live migration) | 19:04 | 19:15 | approx. 11 min | Commits `3c3ea17`, `b6d96a9` |
| 8 | Draft PR #31 opened (base `main`, head `feat/daily-update-13`) | 19:05 | 19:05 | instant | PR #31, still a draft |
| 9 | Wave 2 (tickets #20–#25): six parallel agents | approx. 19:15 | 19:42 | agents took 2 to 25 min each | Merged 19:38 to 19:42 |
| 10 | Wave 3, pane (#26) and end-to-end job (#27) | approx. 19:45 | 20:02 | #26 took 3 min, #27 took 9 min | Merged 19:56 and 20:02 |
| 11 | Docs (#28) | approx. 20:05 | 20:06 | 1 min | Commit `2292ebf` |
| 12 | Verification: type-check, tests, lint; migration of local DB; dev server; browser check in Orca | 20:06 | approx. 20:12 | approx. 6 min | Pane works; output was the fallback template |
| 13 | Investigation: OpenRouter never used. Cause: 300-token cap too small for reasoning models | approx. 20:12 | approx. 20:13 | approx. 1 min | Fix `25a0195` |

The commit that merges each ticket is the squash commit, e.g. `ff5625b` for #17. See `git log --oneline` on `feat/daily-update-13`.

## Decisions made during grilling

Each decision has the reason it was made.

- **Delivery:** in-app pane only for v1. Email, WhatsApp, Telegram and SMS are deferred behind a `NotificationChannel` interface. Why: ship a first version fast, and keep message generation separate so later channels plug in without touching it.
- **Text:** written by an LLM through OpenRouter, with a template fallback. The model comes from `OPENROUTER_MODEL` and is never hardcoded. Why: the issue asked for text that reads as if a person wrote it, and the fallback keeps an update going out when the model fails.
- **Time:** 21:00 America/New_York, run by BullMQ's job scheduler on Postgres. No Redis. Why: the whole trail is in Eastern time, and Redis would add a second service to run. The "no Redis" part came from a correction: the agent said BullMQ needs Redis, and a docs link you pasted showed a Postgres backend.
- **Day:** device timestamps from midnight to 21:00 New York time. Late data is not counted. Why: pings can arrive days late, and counting by arrival time would put a late batch in the wrong day.
- **Distance:** the day's Strava activities summed, otherwise Garmin. No Strava sync in the job. Why: Strava is the better source, and a sync inside the evening job would make it slower and more fragile.
- **Stopping point:** nearest named highlight with a rough offset. No coordinates in the text. Why: privacy, and followers care about a landmark, not the exact kilometre.
- **Messages:** the day's inReach messages quoted word for word, poop-tagged ones excluded. Why: it carries Victor's own voice.
- **No-signal day:** still sends an update, saying it was a rest day or that there was no signal. Why: silence should never read as a problem.
- **Audience:** public pane, no login. Full history, newest first. No unread markers, no local storage, no live updates. Why: followers don't log in, and read state is left to each client, as with email.
- **Units and language:** English, km and °C. Why: it matches the app.
- **Scope:** default hike only, within its date range. Fully automatic, no approval step. Why: patchy signal would stall an approval step.
- **Queue:** BullMQ with the Postgres backend. A `notifications` table in Drizzle holds the history. Why: one database, and the table is the pane's source.

## Models and agents

| Role | Model | Notes |
|---|---|---|
| Orchestrator (this session) | Haiku 5.5, then Sonnet 5.5 after `/model` | Kept ticket and PR state on GitHub |
| Grilling | Opus 5.5 | One sub-agent, about 81k tokens |
| Implementation | Sonnet 5.5 | 14 sub-agents, one worktree each |
| Code review | none ran | AGENTS.md says Opus 5.5, but the `code-review` skill was never called |

Approximate tokens per implementation agent, as reported by the harness: #15 94k, #16 96k, #17 59k, #18 67k, #19 53k, #20 68k, #21 81k, #22 63k, #23 78k, #24 77k, #25 72k, #26 75k, #27 101k, #28 84k.

## Decisions made during implementation

- **Parallelism:** wave 1 and wave 2 each ran in one worktree per ticket, then were squash-merged into `feat/daily-update-13`.
- **Packages:** `bullmq`, `pg` and `@openrouter/sdk` were installed pinned after explicit approval.
- **Railway:** the OpenRouter variables go in `.railway/` as a separate PR from `main`. This is not yet done (see open items).
- **Retry:** undelivered updates are re-sent on the next run or at startup. There is no separate retry job.

## Issues found

1. **Wrong day basis (wave 1).** The first version used the UTC date. Fixed in `b6d96a9`.
2. **No retry for failed sends (wave 1).** Fixed with a `delivered` flag in `b6d96a9`. Retry still only happens on the next run.
3. **Fake database tests (wave 1).** The uniqueness test used an in-memory fake. Replaced with a real-database test that runs when `TEST_DATABASE_URL` is set.
4. **Silent fallback to template (verification).** The OpenRouter call returned no text, so every update used the template. Cause: `openrouter/free` routes to a reasoning model that uses the whole 300-token cap for thinking. Fixed in `25a0195` by raising the cap to 2000 and logging each failed attempt.
5. **Template wording.** "Nearest highlight: Camp Hill, about 0 km away" reads badly. Not yet fixed.
6. **Invented detail.** The LLM wrote "taking a rest day at Camp Hill" when the facts said no signal. This breaks the spec's rule against inventing details. Not yet fixed.
7. **Test gap.** Several seam tests were written with the code, not before it. The time-window SQL is not tested against a real database.
8. **Agent interruption.** The Orca restart stopped the two wave-3 agents. Both had left no changes, so they were restarted from the same commit.
9. **Local database.** The migration ran against the local `path_tracker` database, which holds real tracking data (188 points). Checked after the fact: the data is intact.
10. **No code review.** The `code-review` skill never ran, so no one reviewed the 15 tickets as a diff. Only type-check, lint, tests and one browser check ran.
11. **Wrong claim about BullMQ.** The grilling agent said BullMQ needs Redis. The docs page you pasted showed a Postgres backend. It was corrected, and it added `bullmq` and `pg` as packages.
12. **Docker and Node on the dev machine.** One agent ran `docker compose up` against an existing container and removed a volume it had created. Later the shell defaulted to Node 18 and crashed the API, and I started the API under Node 22. Neither is written down as a rule yet.

## Open items

- Run `code-review` (Opus 5.5) on PR #31 before it leaves draft.
- Decide how to split the PR: per ticket, per wave, or one PR (PR #31 is the only one for now).
- Railway: run `railway link`, then `railway config plan`, then open the `.railway/` PR (#19 branch `feat/daily-update-13-railway-vars`).
- Decide whether to tighten the prompt against invented details.
- Fix the template wording for highlights close to zero.
- Pick a fixed `OPENROUTER_MODEL` so output is consistent (the free router changes model between calls).
- Verify the time-window SQL against a real database.
- Lint warnings: 9 in the API, 68 in the web app. Not yet checked which are new.
- Docs: the retry behaviour is documented as it is. Review `docs/SYSTEM_DESIGN.md` and `docs/ARCHITECTURE.md` by eye.
