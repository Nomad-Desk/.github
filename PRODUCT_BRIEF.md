# Product Brief — Nomad-Desk

## Problem

Remote workers who want to stay in a new city for 1–6 months have no good marketplace. Airbnb is optimized for 3-night stays and priced accordingly. Traditional rental agencies demand 12-month leases, in-person visits, and months of paperwork. Co-living spaces are expensive and geographically sparse.

The result: nomads stitch together rolling Airbnb stays at tourist prices, or navigate local rental markets in a language they don't speak, without legal protection.

---

## Audience

**Primary — Guests (Nomads)**
- Age 24–45, location-independent income (remote employee, freelancer, contractor)
- Stays 1–6 months, repeat annually across multiple cities
- Needs: reliable WiFi, workspace, a community to tap into, transparent pricing

**Secondary — Hosts**
- Property owners with furnished apartments/houses in nomad-popular cities
- Want stable mid-term tenants (less turnover than Airbnb, more flexibility than annual leases)
- Need: vetted guests, digital contracts, automated monthly payments, dispute protection

**Tertiary — Admins**
- Platform operators who manage listings, resolve disputes, approve hosts, and monitor KPIs

---

## Solution

Nomad-Desk is a marketplace with:

1. **Curated listings** — Every property is rated 1–5 for remote-work suitability (WiFi speed, desk setup, noise level, proximity to coworking).

2. **Long-stay booking flow** — Minimum 28-day bookings. Digital contract generated automatically. Monthly payment milestones instead of one large upfront payment. Cancellation policies calibrated to long stays.

3. **Journey** — A social/storytelling layer where guests document their stay (diary posts, photos, mood tags) and earn badges for travel milestones. Hosts see stay reviews integrated into their dashboard.

4. **Map & Discovery** — Interactive map view with nearby POI (cafes with reliable WiFi, gyms, supermarkets) and community events (meetups, workshops). Helps nomads evaluate a neighborhood before booking.

5. **AI (v2)** — Property description generation for hosts, personalized property recommendations for returning guests, journey post summarization into a "travel digest."

---

## Key Differentiators

| Feature | Airbnb | Traditional Agency | Nomad-Desk |
|---|---|---|---|
| Stay duration | 1–30 days | 12 months | 28 days – 12 months |
| Digital contract | No | Paper | Yes |
| Monthly payments | No | Bank transfer | Yes (Razorpay) |
| Remote-work score | No | No | Yes |
| Community/storytelling | No | No | Yes (Journey) |
| Nearby coworking/events | No | No | Yes (Map) |

---

## Success Metrics (MVP)

- 50 active listings at launch (across 5 cities)
- 20 bookings completed in first 3 months
- Average stay duration > 45 days
- Host satisfaction score > 4/5
- Guest return rate > 30% within 12 months

---

## Constraints

- MVP must run on AWS free tier (EC2 t3.micro + RDS PostgreSQL)
- India-first payment integration (Razorpay)
- Backend-only in v1; web frontend and mobile are subsequent milestones
