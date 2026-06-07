# Security Policy — Nomad-Desk

## Supported Versions

As we are in early development, only the latest version on `main` receives security fixes.

## Reporting a Vulnerability

If you discover a security vulnerability, please do NOT open a public GitHub issue.

**Contact:** [utpal.kant@growhut.in](mailto:utpal.kant@growhut.in)

Include in your report:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fix (optional)

We aim to acknowledge reports within 48 hours and provide an initial assessment within 7 days.

## Security Practices

- JWT access tokens expire after 15 minutes
- Refresh tokens use family-based rotation — any reuse of a revoked token invalidates the entire family
- Passwords are hashed with bcrypt (cost factor 12)
- Razorpay webhook signatures are verified via HMAC-SHA256 before processing
- All external inputs are validated with Zod schemas before reaching the service layer
- SQL injection is prevented by using Prisma ORM for all database access; raw queries are parameterized
- CORS is restricted to known origins in production
- Rate limiting is applied on auth endpoints to prevent brute-force attacks
