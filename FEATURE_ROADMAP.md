# Feature Roadmap — Nomad-Desk

## Phase 0 — Foundation (Current)

Backend skeleton, documentation, and auth. No frontend yet.

- [x] Project structure and documentation
- [x] HonoJS + Prisma + PostgreSQL setup
- [x] JWT authentication (register, login, refresh, logout)
- [x] OAuth (Google, GitHub)
- [x] Role system (GUEST / HOST / ADMIN)
- [ ] Email verification flow
- [ ] Password reset flow

---

## Phase 1 — MVP (Backend Complete)

Core marketplace functionality. All APIs complete and tested.

**Listings**
- [ ] Property CRUD (host)
- [ ] Image upload to S3
- [ ] Availability calendar management
- [ ] Remote-work score (host-set manually)
- [ ] Property search: geo-radius, price range, stay duration, amenities

**Booking**
- [ ] Booking request flow (guest → host review → approve/reject)
- [ ] Booking state machine (pending → active → completed/cancelled)
- [ ] Overlap detection (prevent double-booking)
- [ ] Minimum 28-day stay enforcement

**Contracts**
- [ ] Auto-generated rental contract on booking approval
- [ ] Digital signature (host + guest)
- [ ] Contract amendment flow

**Payments**
- [ ] Monthly milestone schedule generation
- [ ] Razorpay order creation per milestone
- [ ] Razorpay webhook verification and payment status update
- [ ] Security deposit: hold, release, dispute
- [ ] Host payout tracking

**Cancellation**
- [ ] Three policies: flexible, moderate, strict
- [ ] Refund calculation preview endpoint
- [ ] Partial refunds on active milestones

---

## Phase 2 — Journey & Community

**Journey Posts**
- [ ] Create / edit / delete travel diary posts
- [ ] Image uploads per post
- [ ] Mood tags and visibility controls (private / connections / public)
- [ ] Public feed by city and mood tag

**Reactions**
- [ ] Like / Inspire / Helpful reactions on posts
- [ ] Reaction notifications

**Badges**
- [ ] Badge catalog (seeded in DB)
- [ ] Badge engine: evaluates criteria on relevant events
- [ ] Initial badge set: First Journey, Globe Trotter, Long Hauler, Community Builder, Homebody

**Dashboard**
- [ ] Guest dashboard: active stay, journey stats, badges, next payment, recommendations
- [ ] Host dashboard: occupancy, pending requests, next payout, property performance
- [ ] Admin dashboard: platform KPIs, revenue, new signups, flagged listings

---

## Phase 3 — Map & Discovery

**Property Map**
- [ ] GeoJSON endpoint for viewport bounding box
- [ ] Server-side clustering for low zoom levels

**POI Nearby**
- [ ] Configurable provider: Google Places / Mapbox / Overpass (OSM)
- [ ] Categories: cafe, coworking, gym, supermarket, pharmacy
- [ ] 24h result caching in DB

**Events Nearby**
- [ ] Integration: Eventbrite or Meetup API
- [ ] Filter by date range and radius

**Geocoding**
- [ ] Forward (address → coordinates)
- [ ] Reverse (coordinates → address label)
- [ ] Used for property address validation and display labels

---

## Phase 4 — AI Features *(Stakeholder discussion pending)*

Proposed features (subject to change):

- [ ] Property description generator: host inputs attributes, AI writes a compelling listing
- [ ] Remote-work suitability scorer: AI derives score from listing text and amenities
- [ ] Personalized recommendations: suggest properties based on past stays and preferences
- [ ] Journey digest: monthly summary of travel posts in a readable narrative format
- [ ] Conversational search: natural language property search assistant

*This phase will be scoped after stakeholder alignment on provider (OpenAI / Claude / open-source) and data privacy requirements.*

---

## Phase 5 — Frontend (Web)

- [ ] Next.js web application
- [ ] Property search and map view
- [ ] Booking flow and contract signing UI
- [ ] Journey post creation and feed
- [ ] Guest and host dashboards

---

## Phase 6 — Mobile

- [ ] React Native app (iOS + Android)
- [ ] Push notifications (FCM)
- [ ] Offline journey post drafting
