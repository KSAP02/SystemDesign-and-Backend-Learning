# Day 5: Authentication, authorization and API security

**Status:** ⬜ Not started · **Date:**
**Legend:** (+) = added to the original plan · ★ = essential (covered in the 90-min session) · unmarked = later backlog

## Today's session (90 min · essentials only · hard stop)

| Time | Block |
|---|---|
| 0:00–0:10 | Recall quiz on Day 4 |
| 0:10–0:25 | Authentication vs authorization; password hashing and salting |
| 0:25–0:45 | Sessions vs tokens; JWT structure and validation; access + refresh tokens |
| 0:45–1:00 | OAuth 2.0 and OpenID Connect (authorization code + PKCE) |
| 1:00–1:15 | RBAC, ownership checks, multi-tenant isolation; designing an auth flow |
| 1:15–1:30 | Design sketch: auth for a multi-tenant SaaS |

## Study checklist (5 topics)

Text in `code` is a YouTube search phrase: pick a short video (5–15 min). Change ⬜ to ✅ when a topic is done.

| Done | # | Topic | Subject | Watch | Read |
|---|---|---|---|---|---|
| ⬜ | 1 | Authentication vs authorization + password hashing | BE | `password hashing and salting explained bcrypt` | None |
| ⬜ | 2 | Sessions vs tokens + JWT + refresh tokens | BE | `ByteByteGo session vs JWT` | [jwt.io introduction](https://jwt.io/introduction) |
| ⬜ | 3 | OAuth 2.0 and OpenID Connect | BE | `OAuth 2.0 authorization code PKCE explained` | [ByteByteGo system-design-101](https://github.com/ByteByteGoHq/system-design-101): security section |
| ⬜ | 4 | RBAC + ownership checks | BE | `RBAC role based access control explained` | [OWASP API Security Top 10](https://owasp.org/API-Security/): object-level authorization |
| ⬜ | 5 | Auth flow design + multi-tenant isolation | SD | `multi-tenant architecture tenant isolation` | None |

Tick the ★ items below as they are covered. Everything **not** ★, the hands-on build and the full
design exercise are **Later (backlog)**, collected in `../../Backlog.md`: do them whenever there is spare time, after the 10 days if needed.

## Warm-up

- [ ] 10–15 min recall quiz on Day 4 (event loop, GIL, blocking, background jobs)

## Backend Engineering (implementation)

- [ ] ★ Authentication vs authorization
- [ ] ★ Password hashing and salting (bcrypt/argon2)
- [ ] ★ Session-based vs token-based authentication
- [ ] ★ JWT structure and validation (signature, `exp`, `iss`, `aud`)
- [ ] ★ Access tokens and refresh tokens
- [ ] ★ OAuth 2.0 and OpenID Connect: purpose and basic flows (authorization code + PKCE)
- [ ] ★ RBAC, permissions, resource-level ownership checks
- [ ] CORS and CSRF: what each protects against
- [ ] SQL injection and parameterized queries
- [ ] Input validation, secrets management
- [ ] (+) API keys for service clients; opaque tokens vs JWTs

## System Design (architecture)

- [ ] ★ Designing an authentication flow
- [ ] ★ Multi-tenant architecture and tenant isolation
- [ ] Identity provider vs application authorization
- [ ] Stateless token validation vs centralized sessions
- [ ] Enforcing authorization at API, service and data-access layers
- [ ] Trust boundaries and service-to-service authentication
- [ ] Security vs usability: token expiry and revocation

## Later: (+) Hands-on mini build: Papers API, step 5

- Register/login with hashed passwords; issue JWT access + refresh tokens
- `get_current_user` dependency; roles (viewer/editor/admin)
- Ownership check: users can only read papers they own or that are shared with them

## (+) Design exercise (15-min sketch in session; full version later)

Design auth for a multi-tenant SaaS: SSO via an identity provider, roles per workspace,
how every query is scoped to a tenant, and how to revoke access immediately.

## Expected understanding (self-check)

- [ ] Walk through registration → login → token → authenticated request
- [ ] Explain what a JWT contains and what must be validated
- [ ] Explain why OAuth 2.0 and JWT are not alternatives
- [ ] Design RBAC + ownership checks
- [ ] Explain how to stop one tenant/user reading another's data
- [ ] Name common API security risks and mitigations

## Videos & reading

_Videos: see the "Study checklist" table above._

### Reading (full list: `../../Resources.md`)

**Backend Engineering**

- [jwt.io introduction](https://jwt.io/introduction)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)

**System Design**

- [ByteByteGo system-design-101](https://github.com/ByteByteGoHq/system-design-101): security / authentication sections (OAuth, JWT, sessions)
- [Hello Interview: core concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts)

## Notes files (one per topic)

- [Authentication vs authorization + password hashing](learnings/01-authentication-and-password-hashing.md)
- [Sessions vs tokens + JWT + refresh tokens](learnings/02-sessions-tokens-jwt.md)
- [OAuth 2.0 and OpenID Connect](learnings/03-oauth-and-openid-connect.md)
- [RBAC + ownership checks](learnings/04-rbac-and-ownership-checks.md)
- [Auth flow design + multi-tenant isolation](learnings/05-auth-flow-and-multi-tenancy.md)
