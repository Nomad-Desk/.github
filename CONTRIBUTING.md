# Contributing to Nomad-Desk

## Branching Strategy

We use a trunk-based flow with short-lived feature branches:

```
main          ← production-ready, always deployable
├── feat/     ← new features (feat/auth-oauth, feat/booking-flow)
├── fix/      ← bug fixes (fix/refresh-token-rotation)
├── chore/    ← tooling, deps, non-functional (chore/update-prisma)
└── docs/     ← documentation only
```

- Branch from `main`, PR back to `main`
- Feature branches should be deleted after merge
- Direct commits to `main` are not allowed (except for admins doing hotfixes)

---

## Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]
```

**Types:** `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`

**Examples:**
```
feat(auth): add refresh token rotation with family tracking
fix(bookings): prevent double-booking on concurrent requests
docs(api): add contract signing endpoint to api-reference.md
chore(deps): upgrade prisma to 5.x
```

---

## Pull Request Guidelines

1. Keep PRs focused — one concern per PR
2. Write a clear description: what changed, why, and how to test it
3. Link to the related user story from `USER_STORIES.md` if applicable
4. All CI checks must pass before merge
5. At least one reviewer approval required

---

## Local Development Setup

See [master-backend/README.md](./master-backend/README.md) for full setup instructions.

Quick start:
```bash
cd master-backend
npm install
cp .env.example .env   # fill in required values
npx prisma migrate dev
npm run dev
```

---

## Code Style

- TypeScript strict mode is enforced
- Zod schemas at all external boundaries (request body, query params, env vars)
- No inline SQL — use Prisma ORM (raw queries only for geo/FTS where Prisma cannot express it)
- Error responses always use the typed error classes in `src/lib/errors.ts`
- Comments only where the WHY is non-obvious — not what the code does
