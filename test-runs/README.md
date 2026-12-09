# Test runs

Three sample projects run through the skill by a fresh agent that saw only the installed skill and the project description, with some answers pre-filled and others left blank so the skill had to state assumptions.

| Run | Project | What it exercised |
|---|---|---|
| [01](01-handmade-marketplace.md) | Handmade marketplace built with Lovable and Supabase | non-engineer founder, card payments, one-of-a-kind stock, search, photos |
| [02](02-fitness-tracker.md) | Fitness app with smartwatch data and coach dashboards | write-heavy time-series data, 2-year retention, EU data residency, health data |
| [03](03-b2b-invoicing.md) | Live B2B invoicing app on one server | multi-tenant growth, gapless invoice numbers, slow month-end reports, weak backups, "just decide" |

The runs found gaps in an earlier draft (round 1 when the description already answers it, early and partial answers, machine traffic peaks, gapless numbering, marketplace payouts, client-to-database backends, retry storms, residency of every copy, off-server backups, partner accounts over many tenants). Those were fixed and all three runs were repeated on the fixed skill; the files here are the repeat runs.
