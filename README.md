# Ahmed Rizq

Backend developer. Node.js and TypeScript, PostgreSQL, MongoDB, Redis.

I build the server side of booking and multi-tenant products: APIs, data models, background jobs, and the tests around the rules that must never break. The repos pinned below are the ones worth reading.

| Project | What it is | Stack |
| --- | --- | --- |
| [Reservio](https://github.com/ELiSiSi/multi-business-booking-platform) | Multi-tenant booking platform with OpenAPI docs and CI | Fastify, PostgreSQL, Redis, BullMQ |
| [Loyalty engine](https://github.com/ELiSiSi/multi-tenant-loyalty-platform) | Multi-tenant points ledger with double-entry accounting, live demo | Fastify, MongoDB, Docker |
| [Rehletna Stay](https://github.com/ELiSiSi/rentspace-backend) | Property availability and booking backend | NestJS, Fastify, Prisma, Redis |
| [Tour booking API](https://github.com/ELiSiSi/enterprise-tour-booking-api) | Tours, bookings, Stripe payments, email queue | Express, MongoDB, Stripe |
| [Design patterns](https://github.com/ELiSiSi/Design-Patterns) | Design patterns in TypeScript for a hotel-supplier integration, with the trade-offs written up | TypeScript |

How I build: one module per domain, Postgres as the only source of truth, Redis as cache only, tests around the rules that cannot break (double booking, ledger balance), Docker Compose so it runs with one command.

## What I care about in code

- Correctness where it is expensive to be wrong: double bookings, ledger balances, payment state.
- The database is the source of truth; caches and queues never decide anything on their own.
- One module per domain, so a change stays in one place.
- Tests around the rules that must never break, not around getters.
- A README a stranger can run: Docker Compose, one command, no missing steps.

Open to junior backend roles and paid internships, on-site in Egypt or remote.

Email: ahmedrizqelsisi@gmail.com
LinkedIn: https://www.linkedin.com/in/ahmed-rizq-elsisi
