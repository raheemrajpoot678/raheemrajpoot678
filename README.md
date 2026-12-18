# Abdul Raheem

I build booking, payment and financial data APIs. I’m a software engineer at Mozsai with 4+ years in SaaS and fintech. I work mainly in TypeScript and Python, with PostgreSQL and Redis.

[Portfolio](https://abdul-raheem-dev.vercel.app/) · [Engineering notes](https://abdul-raheem-dev.vercel.app/writing) · [LinkedIn](https://www.linkedin.com/in/abdul-raheem-developer) · [Email](mailto:raheemrajpoot678@gmail.com)

## Code to explore

**[Halden](https://github.com/raheemrajpoot678/halden-store)** is a full-stack store built with Next.js, TypeScript, PostgreSQL and Stripe. What happens if two shoppers try to buy the last item? Start with [where checkout reserves stock](https://github.com/raheemrajpoot678/halden-store/blob/main/src/lib/checkout.ts#L72-L94), then see [how a cancelled checkout releases it](https://github.com/raheemrajpoot678/halden-store/blob/main/src/lib/checkout.ts#L39-L63).

**[Backend examples](https://github.com/raheemrajpoot678/backend-examples)** contains four experiments you can run locally with fictional data. Start with the payment example. It runs offline with Python and SQLite.

| Walkthrough | Source |
| --- | --- |
| [What if a payment succeeds but the worker loses the response?](https://abdul-raheem-dev.vercel.app/writing/stripe-payment-retries) | [Python](https://github.com/raheemrajpoot678/backend-examples/blob/main/retry.py) |
| [Can two customers book overlapping appointments?](https://abdul-raheem-dev.vercel.app/writing/postgres-double-bookings) | [PostgreSQL](https://github.com/raheemrajpoot678/backend-examples/blob/main/bookings.sql) |
| [When does a cache hide a corrected dividend date?](https://abdul-raheem-dev.vercel.app/writing/redis-calendar-cache) | [TypeScript and Redis](https://github.com/raheemrajpoot678/backend-examples/blob/main/calendar.ts) |
| [How do you reschedule a series without losing meeting history?](https://abdul-raheem-dev.vercel.app/writing/recurring-meeting-history) | [Python and SQLite](https://github.com/raheemrajpoot678/backend-examples/blob/main/meetings.py) |

## Selected client work

- **[Services marketplace](https://abdul-raheem-dev.vercel.app/projects/marketplace-payments)** · On a team supporting 400+ providers and 2,000+ customers, I work on booking conflicts, Stripe Connect payouts and payment reconciliation.
- **[CarePilotMN](https://abdul-raheem-dev.vercel.app/projects/carepilotmn)** · As the sole developer, I built the caregiver clock-in flow, visit verification API and dashboard for reviewing timesheets.
- **[HeyDividend](https://abdul-raheem-dev.vercel.app/projects/heydividend)** · I helped build a Redis cache for the dividend calendar. In an offline test, the first search called two data feeds. A repeat search within ten minutes called neither.

Based in Lahore, Pakistan (UTC+5). [Open to remote roles and contracts of 20+ hours a week](https://abdul-raheem-dev.vercel.app/work-with-me).
