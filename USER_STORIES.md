# User Stories — Nomad-Desk

## Auth

**US-A01** — As a new user, I can register with email and password so that I can access the platform.
- Acceptance: POST /auth/register returns 201 with accessToken and refreshToken; user record created with role=GUEST.

**US-A02** — As a registered user, I can log in with email and password so that I receive tokens to authenticate subsequent requests.
- Acceptance: POST /auth/login returns 200 with accessToken (15-min TTL) and refreshToken (30-day TTL).

**US-A03** — As an authenticated user, I can refresh my access token without logging in again so that my session stays active.
- Acceptance: POST /auth/refresh with valid refreshToken returns a new accessToken and rotated refreshToken. Old refresh token is invalidated.

**US-A04** — As a user, I can sign in with Google or GitHub so that I don't need to manage a password.
- Acceptance: OAuth flow redirects to provider, callback creates or links account, issues JWT tokens.

**US-A05** — As a user, I can log out so that my refresh token is revoked and cannot be reused.
- Acceptance: POST /auth/logout invalidates the provided refreshToken. Subsequent refresh attempts with that token return 401.

**US-A06** — As a user who forgot my password, I can request a reset link sent to my email.
- Acceptance: POST /auth/forgot-password sends an email with a time-limited (1h) reset link if the email exists.

---

## Listings (Properties)

**US-P01** — As a host, I can create a property listing so that guests can discover and book it.
- Acceptance: POST /properties returns 201 with the created property in DRAFT status.

**US-P02** — As a host, I can upload photos for my listing so that guests can see the space.
- Acceptance: POST /properties/:id/images accepts multipart/form-data, stores files in S3, returns image URLs.

**US-P03** — As a host, I can set blocked dates on my property so that guests cannot book those periods.
- Acceptance: PATCH /properties/:id/availability updates the availability JSON; overlapping booking requests are rejected.

**US-P04** — As a guest, I can search for properties by location, price, and stay duration so that I find options that match my needs.
- Acceptance: GET /search/properties accepts filters (lat/lng/radius, min/max price, min/max stay, amenities) and returns paginated results.

**US-P05** — As a guest, I can view a property detail page so that I understand what is included before booking.
- Acceptance: GET /properties/:id returns full property data including amenities, images, rules, monthly rate, and remote-work score.

---

## Booking

**US-B01** — As a guest, I can send a booking request to a host for a specific date range so that I can secure a long-term stay.
- Acceptance: POST /bookings with valid check_in, check_out (min 28 days apart), property_id. Returns 201 in PENDING status.

**US-B02** — As a host, I can approve or reject a booking request so that I control who stays at my property.
- Acceptance: PATCH /bookings/:id/approve transitions status to APPROVED and triggers contract creation. PATCH /bookings/:id/reject requires a reason.

**US-B03** — As a guest or host, I can cancel a booking and see the refund amount before confirming.
- Acceptance: GET /bookings/:id/cancellation-preview returns refund amount based on policy and days before check-in. PATCH /bookings/:id/cancel triggers refund processing.

**US-B04** — As a guest, I can view all my bookings in one place so that I can track their status.
- Acceptance: GET /bookings returns bookings scoped to the authenticated user's role (guest sees own bookings, host sees received bookings).

---

## Contracts

**US-C01** — As a host and guest, we each digitally sign the rental contract so that the agreement is legally binding.
- Acceptance: Contract is auto-created when booking is APPROVED. POST /contracts/:bookingId/sign records the signature. Status transitions to FULLY_SIGNED when both parties have signed.

**US-C02** — As a user, I can download my signed contract as a PDF for my records.
- Acceptance: GET /contracts/:bookingId/download returns a PDF file.

---

## Payments

**US-PM01** — As a guest, I can pay rent in monthly installments rather than all upfront.
- Acceptance: On booking approval, monthly milestones are created with due dates. Guest initiates payment per milestone via Razorpay.

**US-PM02** — As a host, I can see my upcoming payouts and earnings history.
- Acceptance: GET /payments/host/payouts returns paginated payout records. GET /payments/host/balance returns current pending amount.

**US-PM03** — As a platform, I collect a service fee on each milestone payment automatically.
- Acceptance: Each PaymentMilestone stores platformFeeCents and hostPayoutCents = amountCents - platformFeeCents. Fee percentage is set in server config.

---

## Journey

**US-J01** — As a guest, I can write a travel diary post about my stay so that I can document my experience.
- Acceptance: POST /journey/posts with title, content, images, mood_tags, visibility. Returns 201 with post data.

**US-J02** — As a guest, I can view a public feed of journey posts from other nomads so that I can get inspiration for destinations.
- Acceptance: GET /journey/posts returns public posts paginated, filterable by city and mood_tag.

**US-J03** — As a user, I can react to others' journey posts so that I can show appreciation.
- Acceptance: POST /journey/posts/:id/react with reaction_type (like | inspire | helpful). Idempotent — reacting again replaces prior reaction.

**US-J04** — As a guest, I earn badges for travel milestones so that I feel recognized for my nomadic lifestyle.
- Acceptance: Badge engine evaluates criteria on relevant events (post created, booking completed). Badges are awarded once and displayed on the user's profile.

**US-J05** — As a user, I have a personalized dashboard that shows me what's relevant to my role.
- Acceptance: GET /users/me/dashboard returns role-scoped data (see dashboard.service.ts for guest/host/admin structure).

---

## Map

**US-M01** — As a guest, I can see property listings on a map so that I understand their geographic distribution.
- Acceptance: GET /map/properties?north=&south=&east=&west= returns a GeoJSON FeatureCollection.

**US-M02** — As a guest, I can discover nearby cafes, coworking spaces, and gyms for a property I'm considering.
- Acceptance: GET /map/poi?property_id=&category= returns a list of nearby POIs from the configured provider.

**US-M03** — As a guest, I can see events happening near a property so that I can evaluate the community.
- Acceptance: GET /map/events?lat=&lng=&from_date=&to_date= returns nearby events from the configured provider.

---

## Admin

**US-AD01** — As an admin, I can approve or suspend property listings so that only quality listings appear on the platform.
- Acceptance: PATCH /admin/properties/:id/status with status=ACTIVE or SUSPENDED.

**US-AD02** — As an admin, I can view platform KPIs and revenue so that I can monitor business health.
- Acceptance: GET /admin/stats/platform and GET /admin/stats/revenue return aggregated metrics.
