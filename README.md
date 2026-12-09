# scale-ready

A Claude skill that interviews you about your app before you build it (or while it is growing) and writes a short plan so it does not fall over when real users arrive.

It asks plain questions: how many people will use it, when the busiest time is, whether money, stock or bookings are involved, whether anything updates live, what you need to search or report on, and what your team and budget look like. Then it recommends a database, when (and only when) to add caching, replicas, queues, search, analytics or sharding, how to keep money and bookings correct, how to change your data safely, and what failures to plan for. Every recommendation comes with the reason, the trade-off and the measured signal that says it is time for the next step.

It is built for engineers and for people building apps with AI tools who have never had to think about databases.

## What you get

A design doc with:
- what the skill knows and what it assumed
- a rough load estimate, with the arithmetic shown
- the recommended setup today, piece by piece, with why, trade-off and when to revisit
- the rules that keep money, stock and bookings correct
- habits for changing your data safely
- a growth plan in stages, each triggered by a measured signal (slow p95 response times, database CPU, replica lag, queue depth), not a guess
- what can go wrong, backups, what to watch, and what not to build yet
- the three things to do this week

## Install

Claude Code:

```bash
git clone https://github.com/SyedMuhammedAbbas/scale-ready.git
mkdir -p ~/.claude/skills
cp -R scale-ready/scale-ready ~/.claude/skills/
```

Start a new session and it is available. Claude uses it when you ask things like "what database should I use", "will my app scale", "plan the backend for this app", or you can ask for it by name: "use scale-ready on this project".

Claude apps (claude.ai, desktop): zip the inner `scale-ready` folder and upload it as a custom skill in Claude's settings.

## Example run

```text
You: I built a booking app for salons with Supabase. Use scale-ready.

Claude: A few quick questions (not sure? I'll use the default in brackets):
1. How many customers and salons now, and in 2 years? [2,000 customers now, 100,000 later]
2. When is it busiest, and how much busier than normal? [Friday evenings, about 10x]
3. Can two people try to book the same slot at the same moment? [yes]
4. Do customers pay inside the app? [deposit by card]

You: 1: 20 salons and 2,000 customers, hoping for 500 and 100,000. 2: Fridays and before Eid. 3: yes. 4: deposit.

Claude: (writes the plan)
In short: keep Supabase. The one thing that must be right from day one is
"one slot, one booking": make the database reject overlapping bookings,
not the app. Deposits use idempotency keys so a retry never charges twice.
Nothing else is needed until measured load says so...
```

Full worked examples: [booking app](scale-ready/references/examples/booking-app.md), [chat app](scale-ready/references/examples/chat-app.md). Test runs on three more projects (a handmade marketplace, a fitness tracker, a B2B invoicing app) are in [test-runs](test-runs/).

## How it decides

- One managed relational database first. One machine does more than most people expect.
- Every extra part is added only when a measured signal calls for it.
- Correctness first for money, stock and bookings: transactions, constraints, idempotency keys.
- One source of truth; caches, search indexes and analytics copies are rebuilt from it.
- Assume the network, machines and clocks will misbehave; plan for it.
- Data shape will change; old and new code must run side by side.

The decision rules live in [scale-ready/references/decisions](scale-ready/references/decisions), one file per topic.

## Inspiration and recommended reading

The thinking behind this skill comes from **Designing Data-Intensive Applications** by Martin Kleppmann (O'Reilly, 2017). Every topic file names the chapter it draws on. The skill is my own summary of decision rules in my own words; it is not a substitute for the book, and nothing from the book is copied here. If you build software that stores data, read it.

## Limits

- It gives a starting plan from rough numbers. Measure your real load and revisit.
- Product names are examples of a category. Check current limits and prices before choosing.
- It does not audit your code for security or replace a review by someone who will run the system.

## Licence

MIT, see [LICENSE](LICENSE).
