# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations, GraphQL on Strawberry, and JWT login with roles (Labs 4–9, "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
# Edit .env: set SECRET_KEY (generate with: python -c "import secrets; print(secrets.token_hex(32))")
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.

Demo users (teaching passwords; a real project never publishes them):

| E-mail | Role | Password |
|--------|------|----------|
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

`seed.sql` also clears `users`: after it, always run `python seed_users.py`.

---

## Access matrix

The codes come from `python try_access.py` (14 of 14 as expected).

| Request | Anonymous | Student | Administrator |
|---------|-----------|---------|---------------|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

---

## Open spots

Found by `scan_routes.py` and `scan_graphql.py`; not closed in this lab.

| Route or field | Verdict | How to close it |
|----------------|---------|-----------------|
| `GET /` | by design: health check, public | no need |
| `GET /courses` | by design: catalog is public | no need |
| `GET /courses/{id}` | by design: public course info | no need |
| `POST /courses/{id}/like` | hole: anonymous can inflate likes | CurrentUser, one like per user |
| `POST /students` | hole: anyone can create student profiles | AdminUser dependency |
| `GET /students/{id}` | hole: exposes email to anyone | CurrentUser + IsSelfOrAdmin |
| `GET /students/{id}/enrollments` | hole: exposes anyone's course list | CurrentUser + IsSelfOrAdmin |
| `GET /stats/courses` | by design: public statistics | no need |
| GraphQL `courses` | by design: public catalog | no need |
| GraphQL `course` | by design: public course info | no need |
| GraphQL `student` | hole: exposes student data via id | CurrentUser or IsAdmin |
| GraphQL `enrollments` | hole: exposes all enrollments | IsAdmin or filter by user |
| GraphQL `Course.enrollments` | hole: exposes enrollment counts | could restrict to admin |
| GraphQL `Student.enrollments` | hole: anyone can read via student query | fix Student query first |
| GraphQL `enroll` | hole: anonymous can enroll anyone | CurrentUser + owner check |
| GraphQL `likeCourse` | hole: anonymous can like | CurrentUser |

---

## Threat table

| Where | What can break | How it is covered | How I checked |
|-------|----------------|-------------------|---------------|
| The login form | brute-force password guessing; timing reveals registered emails | DUMMY_HASH ensures equal response time for known/unknown email; same error message | try_timing.py: medians within 2ms; try_auth.py: same message for wrong password and unknown email |
| Passwords and the key | leaked DB exposes passwords; hardcoded key signs any token | Argon2id hashes (64MB, 3 passes); SECRET_KEY from env, min 32 chars, no default | check_users.py: all hashes start with $argon2id$; experiment 1: missing key fails at startup |
| Token and role | forged token grants access; role change ignored until expiry | algorithms=["HS256"], issuer, require=["exp","sub","iss"]; role read from DB on every request | try_tokens.py: 9/9; experiment 3: disabled verification = 6 FAILs; experiment 4: role change instant |
| Permissions on objects | BOLA: student enrolls other students; scanner finds forgotten routes | can_access_student() in POST /enrollments; AdminUser on GET /enrollments | try_access.py: 14/14; scan_routes.py: 8 open routes found |
| Cookie and Next.js | XSS steals token from localStorage; CSRF; forged cookie bypasses proxy | httpOnly, secure, sameSite=lax cookie; two-level check: proxy.ts + verifySession() | experiment 7: forged cookie passes proxy but fails verifySession(); document.cookie is empty |
| Logout and lifetime | token valid 15min after logout | cookie deleted; token still valid until exp | experiment 8: copied token works after logout for up to 15min |

**Deliberately not closed:**

- **Login brute-force**: no attempt counter. A counter per email in the database works, but with multiple server processes each process has its own counter. A Redis-based counter or a dedicated rate-limiting proxy (nginx, Cloudflare) is the right solution. A per-email limit alone is dangerous: an attacker can lock out a legitimate user by deliberately triggering the limit on their address.
- **Token after logout**: the token lives up to 15 minutes after the browser deletes the cookie. To revoke it immediately: (a) add `token_version` to the users table, increment on logout-all, check on every request — costs one DB read per request; (b) keep a jti blacklist in Redis — costs one Redis lookup; (c) shorten the lifetime to 1–2 minutes and add a refresh token stored in the DB. For this project option (a) is the best balance.

---

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
|-----|------------|------------|-------|----------------|
| 1 | No SECRET_KEY; key shorter than 32 chars; two hashes of one password | `Field required` / `String should have at least 32 characters`; two different hash strings for same password | Pydantic Field(min_length=32) with no default; Argon2id uses a random salt | Restored valid SECRET_KEY; no fix needed for hashes (this is by design) |
| 2 | Login time with and without DUMMY_HASH | With: both medians ~98ms; Without: unknown email ~4ms, known ~97ms (25x difference) | Without DUMMY_HASH, unknown email returns before computing a hash | Restored the DUMMY_HASH verify call |
| 3 | Nine forged tokens; signature check disabled | 9/9 with check; with `verify_signature: False` — 6 FAILs including admin access via alg:none | PyJWT skips expiry, issuer, and signature when verify_signature=False | Restored the full jwt.decode() call |
| 4 | Role changed in DB while token is valid | After `UPDATE users SET role='student'`, same token gets 403 on /enrollments; after restoring to admin, same token gets 200 | Role is read from DB on every request, not cached in token | No fix needed — this is the intended behavior |
| 5 | Owner check removed from POST /enrollments | try_access.py: 13/14 — student can enroll other students (201 instead of 403) | can_access_student() check was commented out | Restored the check with git restore |
| 6 | Only students query closed, not email field; then field closed but not nullable | (a) student(id) and enrollments paths leak Daniyar's email; (b) closing non-nullable field nulls the whole student object | (a) Protection must be on the field, not on a single query path; (b) null propagation rule | (a) Added permission_classes to email field; (b) Added `| None` to email type |
| 7 | Forged cookie; account page without verifySession | (a) forged cookie passes proxy.ts, then API returns 401, redirect to /login; (b) without verifySession, forged cookie opens the page | proxy.ts only checks cookie existence; real check is verifySession() | Restored verifySession() call |
| 8 | Token after logout | Copied token works against /me for up to 15 minutes | Logout deletes the browser cookie but the token is stateless — server keeps no revocation list | No fix in this lab; see threat table |

---

## Decisions

- **Role is read from the database, not from the token.** This costs one extra SELECT per request but enables instant role revocation: changing a user's role in the database takes effect on the very next request, without waiting for the token to expire. The alternative (role in the token) is faster but means a demoted admin keeps their privileges for up to 15 minutes.

- **Closed GraphQL field allows null; permission sits on the field of the type, not on the root query.** A Student object is reachable via student(id), via enrollments → student, and via any future query. If the check sits only on the students root query, the other paths bypass it entirely. The field-level check fires on every path. The nullable type is required because if a non-null field is denied, GraphQL's null-propagation rule nulls the nearest nullable parent — without `| None`, a single denied email kills the entire student object.

- **proxy.ts checks only cookie existence; verifySession() stands next to the data.** proxy.ts is a fast optimistic check that saves a round-trip for clearly unauthenticated users. It cannot verify the token without calling the API. The real check in verifySession() presents the token to the API and gets back the actual user. Any page added in the future that forgets proxy.ts will still be protected because verifySession() is called explicitly in the page itself.
