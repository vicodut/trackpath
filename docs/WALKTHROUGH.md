# WALKTHROUGH: Trackpath daily update

PR: https://github.com/vicodut/trackpath/pull/31

## At a glance: the workflow

Vague issue → grill-me → spec → tickets → parallel agents → squash into one branch → one PR.

Read it left to right: the first three steps define the work and the agents build it in parallel. On a real project a review loop follows until the PR is merged, and a recurring review remark becomes a written rule. In this run that review loop did not happen (see section 6).

In numbers: 4 grilling rounds and 29 questions, 1 spec, 15 tickets in 3 waves, and about 2 hours from the issue to the draft PR.

## 1. Context: what existed before

Trackpath was already in production on `main`. It is an Appalachian Trail hike tracker (NestJS API, React SPA, Drizzle, PostgreSQL, deployed on Railway). Everything already worked: Garmin and Strava tracking, weather, and statistics.

The original goal of the project was to let family and friends follow my hike. The gap: they had to open the app. I wanted a way to follow without logging in. That became the change for this exercise: an evening update for people following the hike.

Why this feature:

- It lets me ship a first version as in-app notifications.
- It forces a clean channel structure, so a V2 can plug in external providers (email, SMS, WhatsApp) without touching the message generation.

## 2. The starting point: a deliberately vague issue

Issue #13, titled "Trackpath daily notification". It is one general user story: "As someone following Victor's hike, I'd like to get a short update each evening." Three loose notes keep doors open:

- Content: distance, stopping point, tomorrow's weather, which tells the grill-me what data I want.
- Tone: it should feel written by a person, not a report. This implies an LLM.
- Medium: how people sign up and where they receive it is undecided, open to suggestion.

## 3. The grill-me phase

What it is: I ask Claude Code to interview me with many questions until the context and specification are precise. Its purpose is to create guardrails, a path that the rest of the work can follow.

What it changed: I had thought about the overall idea, but not in detail. The session turned a general intuition into precise decisions, for example the New York date basis and the template fallback when the LLM fails.

One example that changed the product, not just the code. I had in mind an exact GPS stopping point. Claude raised privacy. The result went further than privacy: a textual landmark (the nearest named shelter or highlight, with a rough offset, for example "near Camp Hill") fits the need better, since a follower does not care about the exact kilometre and it reads like a person wrote it. The first real output still said "about 0 km away" when the fix sat on the highlight, so the offset wording needs a rule for very small distances. I took the product manager role in this phase and made the decision.

Two things the grill-me also caught: the agent claimed BullMQ needs Redis, and a link I pasted to the BullMQ docs showed it has a Postgres backend. That correction changed the queue design, adding two packages (`bullmq` and `pg`) and no new service.

## 4. From grill-me to epic to tickets

Once the grill-me was good enough, everything went into one global spec, like an epic, then the epic was split into small tasks. I followed the flow proposed in Matt Pocock's skills (discussion to epic, epic to tickets), and chose which of his skills to use.

Tickets are first created along a logical flow, in dependency order, with blocking links on GitHub. No separate pass checked the tickets for collisions: I kept each ticket scoped to its own files instead, and wave 2 still produced merge conflicts in the notifications module, which were resolved by hand. Tasks are kept small so agents can work in parallel with different scopes: for example one backend and one frontend task together, or two backend tasks that do not touch each other. Order matters more than parallelism.

The result: tickets #15 to #29 as GitHub issues, all sub-issues of the spec (#14), with a tracking issue (#30).

## 5. Implementation with an orchestrator

To save tokens I used one orchestrator conversation, running on Sonnet or Haiku, that triggers sub-agents to do the work. Each ticket runs in its own worktree and branch, and the ticket is the contract the sub-agent starts from.

The orchestrator is stateless by design. All it keeps are the tickets and the PRs, and those live on GitHub, not in the conversation. So I can clear the orchestrator's context at any moment and restart it from the tracker, which saves tokens and avoids a long, drifting chat.

Model routing:

- Opus 5.5 for architecture, grill-me and review, the parts that need the most thinking.
- Lighter models for writing specs, writing tickets and implementing, because they format and execute decisions already taken in the discussion. This only works because the grill-me carries the reasoning.

## 6. Review

In this run there was no review step. The `code-review` skill never ran; I only ran the type-check, lint, the tests and a check of the pane in the browser. The workflow was the point, and two hours left little room. That check is also what found that the language model had never been used: every update came from the template fallback, because the 300-token cap was too small for a reasoning model. On a real project, each PR goes through three layers.

1. An Opus agent reviews the PR, with React or Next.js sub-agents when needed.
2. An implementation agent fixes the findings, in a loop.
3. I read it last and comment on GitHub. Recurring remarks become rules in `AGENTS.md` or the lint config.

## 7. If you give me a new constraint: add email

Same loop as for V1: a minimal new GitHub issue ("add email to the notification workflow"), then a grill-me, then epic, tickets and parallel agents.

Why the V1 is ready for it: there is a channel dispatcher and an in-app channel. Email becomes a second channel behind the same interface, without touching message generation. Failure handling exists already, with a limit: a row saved but not delivered stays undelivered and is re-sent when the same date runs again, for example at startup that day. Older undelivered rows are not retried, so a real second channel would need a proper retry job.

Grill-me questions I would expect: subscribe and unsubscribe, the sending provider, and what happens when sending fails.

## 8. What I would improve

- Add CI.
- Sharper acceptance criteria per ticket (two of the first four tickets needed a fix about ten minutes after merge).
- One acceptance criterion that calls the real model once, so an always-empty answer is caught before a manual check.
- A check on the model's text for invented details: compare names and numbers in the text with the facts. The model wrote "rest day at Camp Hill" when the facts said only "no signal".
- A metric on the template fallback rate. The `fallback` flag is already stored, so this is one query.
- A real review loop as described in section 6.
- Failing-test evidence per ticket: each agent pastes the red test run before it implements, so test-first is provable.
- Ticket-named branches (`ticket-15-notification-service`) instead of `worktree-agent-<id>`, and a list of the files each ticket touches, to cut merge conflicts.
- Written rules for agents: never touch existing Docker containers or volumes (use a named throwaway one), and check `node -v` is 22 before starting the API.
