# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy 2.1, PostgreSQL, Alembic and GraphQL on Strawberry as a second entrance (Labs 4–8, "Advanced Web Technologies").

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
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.
The password `change-me` is for training; real projects don't commit passwords.

---

## What changed in the API

- **REST errors** are now in the Problem Details format (RFC 9457): content type `application/problem+json`, a `type` field with the error kind URL, and a `title`. The rules live in `services.py`; `problem.py` translates service error codes into HTTP responses.
- **`/graphql`** is a new address alongside REST. GraphiQL is an in-browser editor with hints and schema docs — open it in a browser. A regular client sends POST with `{"query": "..."}`.
- **Mutations and `userErrors`**: a rule error (duplicate enrollment, unknown course) arrives in `data.enroll.userErrors`, not in `errors`. An error in the query text arrives in `errors` with status 200.
- **`X-SQL-Queries` header**: every response (REST and GraphQL) carries the number of SQL queries the server made. Used for measuring and detecting N+1.
- **Protection**: query depth ≤ 5, aliases ≤ 10, `limit` must be 1–100, `id` must be a valid integer, internal error texts are hidden (`Unexpected error.`). Introspection is controlled by `GRAPHQL_INTROSPECTION` in `.env`.
- **New routes**: `GET /students/{id}` returns a student, `GET /students/{id}/enrollments` returns their enrollments with course titles.

---

## Example queries

The "My courses" query (Variables panel: `{"id": "2"}`):

```graphql
query MyCourses($id: ID!) {
  student(id: $id) {
    name
    enrollments {
      id
      course { title credits level }
    }
  }
}
```

The `enroll` mutation — first call succeeds, second returns `userErrors`:

```graphql
mutation Enroll($input: EnrollInput!) {
  enroll(input: $input) {
    enrollment { id enrolledAt course { title } }
    userErrors { code message }
  }
}
```

Answer on a repeated enrollment:
```json
{
  "data": {
    "enroll": {
      "enrollment": null,
      "userErrors": [{ "code": "ALREADY_ENROLLED", "message": "Student is already enrolled in this course" }]
    }
  }
}
```

---

## REST vs GraphQL comparison

The "My courses" screen of student 2; numbers from `measure.py`, starting data.

| Criterion | REST | GraphQL | Source |
|-----------|------|---------|--------|
| Requests and rounds per screen | 5 requests, 2 rounds | 1 request, 1 round | `measure.py`, step 8 |
| Bytes in the responses | 1145 bytes | 339 bytes | `measure.py`, step 8 |
| SQL queries per screen | 5 | 3 | `measure.py`, `X-SQL-Queries` |
| SQL growth with more students | grows with number of courses (1 per course) | stays at 3 (DataLoaders batch) | `try_n_plus_1.py`, experiments 4–5 |
| Error in the query text | 404 or 422 with clear message | status 200, `errors` key, `data: null` — must check `errors` | experiments 1 and 8 |
| Expected rule error (repeated enrollment) | 409, `application/problem+json`, `type .../already-enrolled` | 200, `userErrors[0].code = ALREADY_ENROLLED` | steps 1 and 4 |
| HTTP cache | each REST endpoint can be cached by URL and headers | single POST `/graphql` — not cacheable by default | lecture section 14 |
| Protection from expensive queries | route-level limits (page_size) | depth ≤ 5, aliases ≤ 10, argument checks, MaskErrors | experiments 6 and 7 |

**Conclusion.** REST works better for simple, well-defined screens where the data shape is fixed — like the course list or a single course. GraphQL pays off for complex nested screens like "My courses": one request instead of five, 3× less data, and no over-fetching. As the number of students grows, REST makes more SQL queries (one per course), while GraphQL with DataLoaders stays at 3 regardless.

---

## Experiment log

| # | Experiment | What I saw | Cause | How I fixed it |
|---|------------|------------|-------|----------------|
| 1 | Typo `titel` in field name; argument `is_elective` in snake_case | Status 200, `errors` key, `data: null`; `Did you mean 'title'` hint | Engine checks query against schema before execution and rejects unknown fields/args | Fixed typo to `title`; used camelCase `isElective` |
| 2 | Removed `\| None` from `course` query, asked for nonexistent course | `Cannot return null for non-nullable field Query.course` — whole `data` became null | Schema promised the field is never null (`!`), null propagated up and killed the whole response | Put `\| None` back — optional field returns null only for that field |
| 3 | Mutation sent with GET method | HTTP 400, plain text: `mutations are not allowed when using GET` | GET is a safe method by HTTP convention — mutations must use POST | Sent mutation with POST |
| 4 | Loaded 20 students with `more_students.sql`, ran `try_n_plus_1.py` | With 3 students: 7 and 7 queries; with 20 students: 27 and 24 queries | Lazy loading — one DB query per object in the list (N+1) | Added DataLoaders in step 6 |
| 5 | Broken batch function (returned rows unsorted, wrong count) | First query: `WrongNumberOfResultsReturned`; second: wrong courses shown silently | Batch function returned 6 rows for 3 keys (wrong length), or rows in wrong order (silent data corruption) | Restored `groups` dict that matches rows to keys by value |
| 6 | Six dangerous queries without protection then with it | Without: DB errors leaked to client, cycle and 12 aliases executed; With: short safe errors, 0 DB calls for flood | No limits on depth, aliases, or arguments; MaskErrors hides internal details | Added `QueryDepthLimiter`, `MaxAliasesLimiter`, `check_limit`, `parse_id`, `MaskErrors` |
| 7 | `GRAPHQL_INTROSPECTION=false`, sent `__schema` query and typo query | `__schema` rejected; `Did you mean` hint still worked for typos | DisableIntrospection blocks schema map but field names are still visible from error hints | Turned introspection back on after experiment |
| 8 | Typo in page query; removed `errors` check in `gql`; stopped API | Typo → `GraphQLRequestError` with clear message; no check → `TypeError: Cannot destructure null`; API stopped → `fetch failed` | Status 200 doesn't mean success in GraphQL — must check `errors` key; without it `data: null` crashes the page | Restored error check in `gql` |

---

## Decisions

- **Rules in `services.py`, not in both layers.** If the same rule (e.g. duplicate email) were checked in both REST and GraphQL separately, the two copies would diverge over time. One service raises `ServiceError` with a code; `problem.py` translates it to Problem Details for REST, and the GraphQL resolver puts it in `userErrors`. Adding a new error only requires adding the code to `services.py` and its translation to `problem.py`.

- **Loaders created per request in `Context`.** A DataLoader caches results by key for the lifetime of one request — that is intentional. A single loader for the whole app would serve stale data to new requests and leak one user's data to another. The batch function matches rows to keys by value (via the `groups` dict) because the database can return rows in any order; matching by position gives wrong results when the order differs.

- **Two-layer protection: `check_limit`/`parse_id` + `MaskErrors`.** `check_limit` and `parse_id` describe the legitimate contract and give the client a clear message (`limit must be between 1 and 100`, `Invalid ID: 'abc'`). `MaskErrors` handles everything else — unexpected DB errors, bugs — and hides the details with `Unexpected error.` The two layers complement each other: one helps the client fix their query, the other protects server internals.
