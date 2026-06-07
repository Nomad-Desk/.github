# Nomad-Desk

> Long-term stays for remote workers — from a month to a year, anywhere in the world.

Nomad-Desk is a property rental marketplace purpose-built for digital nomads and location-independent professionals. Unlike short-stay platforms, every listing is designed for extended stays (28 days – 12 months) and rated for remote-work suitability.

---

## The Problem

Remote workers who want to stay somewhere for 1–6 months face a gap in the market:
- Short-term rental platforms (Airbnb) are priced for tourists and lack long-stay features.
- Traditional rental agencies require local presence, long bureaucratic processes, and 12-month leases.
- Co-living platforms are limited in geography and typically very expensive.

Nomad-Desk fills that gap with a marketplace that handles the full lifecycle: discovery, booking, digital contracts, milestone payments, and community storytelling.

---

## Product Areas

| Area | Description |
|---|---|
| **Auth** | Email + OAuth (Google, GitHub) login, RBAC (guest / host / admin) |
| **Listings & Booking** | Property listings with remote-work scoring, long-stay booking with digital contracts and monthly payment milestones |
| **Journey** | Storytelling feature — post travel diary entries, earn badges, view a personalized nomad dashboard |
| **Map** | Interactive property map with nearby POI (cafes, coworking spaces, gyms) and community events |
| **AI** *(planned)* | Property description generation, personalized recommendations, journey digest summarization |

---

## Repositories

| Repo | Purpose |
|---|---|
| [`master-backend`](./master-backend/) | HonoJS REST API (TypeScript, Prisma, PostgreSQL) |
| `web` *(planned)* | Next.js frontend |
| `mobile` *(planned)* | React Native app |

---

## Documentation

- [Product Brief](./PRODUCT_BRIEF.md) — problem, audience, solution one-pager
- [User Stories](./USER_STORIES.md) — acceptance criteria per feature
- [Feature Roadmap](./FEATURE_ROADMAP.md) — phased delivery plan
- [Architecture Decisions](./ADR/) — key technical choices and rationale
- [Contributing](./CONTRIBUTING.md) — branching strategy, PR guidelines
- [Security](./SECURITY.md) — responsible disclosure policy

---

## Target Audience

- **Guests** — remote workers, freelancers, digital nomads seeking stays of 1–12 months
- **Hosts** — property owners willing to rent mid-to-long term, typically at lower rates than short-term but higher than traditional leases
- **Admins** — platform operators managing listings, disputes, payouts, and KPIs

---

## Contact

Project lead: [utpal.kant@growhut.in](mailto:utpal.kant@growhut.in)
