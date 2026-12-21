<h1 align="center">Alexandre Gaia da Silva</h1>

<p align="center">
  <strong>Full Stack Developer · Backend &amp; Distributed Systems</strong>
</p>

<p align="center">
  <a href="https://alexandregaia.me">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/alexandregaiaa/">LinkedIn</a> ·
  <a href="mailto:alexandregaia.dev@gmail.com">alexandregaia.dev@gmail.com</a>
</p>

---

I like to understand the problem before opening the editor. Who will use this? Where could it break? What does the first version actually need?

I built and maintained production SaaS applications at InfinityBase. Today I study Software Engineering at UniCesumar and build my own projects, from the interface to the infrastructure.

Based in Brazil · Portuguese (native) · English (fluent) · Open to full stack and backend roles

## Featured projects

- **[Bora](https://github.com/coder-gaia/BORA)** · [live demo](https://bora.alexandregaia.me/) (weekdays, 10 am to 10 pm BRT)<br>
  Real-time delivery dispatch for São Paulo in Java and Spring Boot. PostGIS and an embedded GraphHopper instance rank couriers by road travel time. Database constraints prevent double bookings across two API instances. The demo simulates 120 couriers.

- **[Pocket Lab](https://github.com/coder-gaia/gameboy-emulator)** · [live demo](https://pocketlab.alexandregaia.me/)<br>
  A Game Boy emulator that runs in the browser. CI checks its custom TypeScript core against 103 hardware test ROMs (Blargg, Mooneye, and dmg-acid2).

- **[Distributed Wagering Processor](https://github.com/coder-gaia/wagering-processor)**<br>
  A NestJS financial service that handles duplicate, out-of-order, and concurrent wagers across multiple instances. It uses per-wallet locking, an immutable ledger, and a transactional outbox. The project includes 236 tests.

- **[KURIO](https://github.com/coder-gaia/frontend-challenge-jungle)** · [live demo](https://kurio-sage.vercel.app/)<br>
  An NFT marketplace with a simulated REST and Socket.IO backend, idempotent checkout, and 56 Playwright end-to-end tests. A built-in Chaos Lab lets you trigger failures and see how the app responds.

- **[Faturei](https://github.com/coder-gaia/faturei)** · [live demo](https://faturei-nu.vercel.app/)<br>
  A financial management app for Brazilian solo entrepreneurs (MEI). It uses Supabase row-level security to isolate each user's data and applies Simples Nacional tax rules to financial projections.

More projects at [alexandregaia.me](https://alexandregaia.me).

## Open source contributions

- **[Recharts](https://github.com/recharts/recharts)** · [PR #8672](https://github.com/recharts/recharts/pull/8672) (Open)<br>
  Proposed `neckWidth` and `neckHeight` props to keep the last stage of a funnel chart readable when values drop sharply. Added 12 regression tests covering reversed funnels, zero values, and resizing without remounting.

- **[date-fns](https://github.com/date-fns/date-fns)** · [PR #4638](https://github.com/date-fns/date-fns/pull/4638) (Open)<br>
  Proposed a fix for a bug in `intervalToDuration` that could produce negative hours when an interval ended just short of a full month. Added regression tests for intervals ending on September 30 and February 29.

## Experience

**Full Stack Developer · InfinityBase** (Nov 2025 to May 2026)

- Built REST APIs with Node.js and Express, reducing backend integration response times by around 25%.
- Modeled data with Sequelize for an environmental management platform using PostgreSQL and MySQL.
- Built analytics dashboards in React and TypeScript and developed interfaces for monitoring telecom towers.
- Containerized services with Docker and added CI/CD checks to keep staging and production environments consistent.

## Stack

- **Backend** · TypeScript, Node.js, NestJS, Express, Java, Spring Boot
- **Data & infrastructure** · PostgreSQL, PostGIS, Prisma, Redis, Docker, AWS (SQS)
- **Frontend** · React, Vite, TanStack Query, Tailwind CSS
- **Testing** · Vitest, Playwright, JUnit, Testcontainers
