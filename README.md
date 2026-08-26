# Compass

Compass is an AI-assisted support platform for students in virtual and hybrid
K-12 learning environments. It gives students a private, one-tap way to
signal confusion during a live lesson, and gives teachers a real-time
dashboard to see who needs help before the lesson ends, instead of days
later, when a quiz score finally reveals the gap.

**Live demo:** https://compass-frontend-9scf.onrender.com
(backend API: https://compass-api-mpft.onrender.com)

## Why this is different

More than half of teachers say they can't reliably tell whether a student is
learning or needed help during remote instruction, because the everyday
in-person cues: body language, hesitation, who's avoiding the question,
mostly disappear on a screen. The students who lose the most from that gap
are also the students most likely to already be underserved: low-income
students, students with disabilities, English language learners, and
students in under-resourced schools are simultaneously more likely to be
placed in remote-heavy instruction and more likely to fall further behind
once they are.

The data virtual learning already generates: logins, time on task, where a
student gets stuck, is richer than what a teacher can observe by eye.
**Our position:** the bottleneck was never whether that signal exists, it's
that almost nothing turns it into a fast, fair response. So Compass is built
around three things:

- A private, real-time way for a student to say "I'm lost" without
  classmates ever knowing.
- A teacher dashboard that surfaces that signal, live, instead of after the
  fact.
- An AI tutor built to guide a student toward understanding with questions,
  not hand them the answer.

It's also built vendor-neutral on purpose. Compass targets Title I districts
using varied tools (Google Meet as much as Zoom), so it's a **standalone
app**, not a Zoom-embedded extension — and it has to work for the in-person
half of a hybrid day too, when no video window exists in the room at all.

## Core features (MVP)

- ✅ **Teacher setup flow** — create a class (with a shareable join code),
  create a lesson under it, and run it live.
- ✅ **Student — private "I'm lost" signal** — a one-tap, anonymous-to-classmates
  confusion signal during a live lesson; the teacher is notified immediately.
- ✅ **Teacher — real-time dashboard** — live view of which students have
  signaled confusion for the active lesson, with acknowledge/resolve
  controls.
- ✅ **AI tutor** — built and live, running on Google Gemini (see "Beyond
  MVP" below).

## Beyond MVP (built)

- **Real video lessons** — Daily.co rooms are provisioned when a lesson goes
  live and embedded directly in both the student's lesson view and the
  teacher's in-call view, not just stubbed server-side. A background
  scheduler auto-ends an abandoned `live` lesson after 15 minutes of no
  participant activity, so a forgotten room doesn't sit open.
- **Lesson recordings + transcription** — Daily's recording webhook triggers
  a transcription job (Groq Whisper) that chunks the transcript for later
  review.
- **Scout, the AI tutor** — a full Claude/ChatGPT-style chat interface,
  wired to a real backend that persists every session and message, renders
  replies through markdown + LaTeX, and is prompted specifically for
  Socratic guiding questions rather than direct answers.
- **Full CRUD on confusion signals**, not just create + resolve — including
  an `acknowledged` state between open and resolved, an opaque public ID so
  signal volume can't be inferred from sequential database IDs, and an
  explicit audit pass on the anonymity boundary (the teacher always sees who
  sent a signal; classmates never do, at the API layer, not just the UI).
- **Google sign-in**, linked to an existing password account by verified
  email rather than failing or duplicating it.
- **Class materials** — teacher-managed reading list per class, with
  drag-and-order reordering.
- **A private confirmation toast** the instant a student's signal is sent,
  so the tap itself feels acknowledged even before a teacher responds.
- **Post-lesson reflection UI** — a tap-first "what clicked / what was
  tricky" check-in with an optional handoff into Scout on whatever topic the
  student struggled with. Frontend only for now — see
  [Next steps](#next-steps).
- **A wellbeing corner** (journal, a breathing/meditation exercise) and a
  **companion creature** that grows as a student uses the app (Scout chats,
  journal entries, daily check-ins), plus a same-day-visit streak counter.
  All of this lives entirely in the browser's `localStorage` — on-device
  only, nothing persisted to the database yet.

Not in this build at all yet: adaptive practice / skill-standing on the
dashboard (the `skillSnapshot` field is real and correctly shaped, but
nothing writes a student's `mastery_level`, so it's always an empty list —
by design until adaptive practice exists), and question submission/routing/
clustering.

## Tech stack

| Layer         | Choices                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------- |
| Backend       | Python, FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic                                         |
| Database      | PostgreSQL                                                                                      |
| Frontend      | React (Vite), React Router, `react-markdown` + KaTeX for Scout's replies                        |
| Real-time     | Native FastAPI WebSockets (one channel per lesson)                                              |
| Video         | Daily.co (with a fake, network-free implementation for local dev/tests)                         |
| Transcription | Groq Whisper                                                                                    |
| AI tutor      | Google Gemini, behind a provider-agnostic `TutorService`                                        |
| Auth          | passlib (bcrypt) session tokens; Google OAuth via `google-auth`                                 |
| Scheduling    | APScheduler, in-process, for lesson auto-end                                                    |
| Testing       | pytest (backend, 20+ test modules); Vitest + Testing Library (frontend)                         |
| Deploy        | Render (Docker-free — native Python + static builders, see `render.yaml`)                       |

## Project structure

```
├── app/
│   ├── main.py          # FastAPI application entry point, router registration
│   ├── auth/             # Password + Google OAuth verification
│   ├── models/            # SQLAlchemy models (database tables)
│   ├── schemas/            # Pydantic request/response shapes
│   ├── routers/             # API endpoints grouped by resource
│   ├── services/             # Business logic (lessons, signals, video, tutor, transcription…)
│   └── websockets/             # Per-lesson connection manager + broadcaster
├── alembic/               # Database migrations
├── tests/                  # pytest suite, mirrors app/ structure
└── frontend/
    └── src/
        ├── pages/          # One file per route (teacher dashboard, student lesson, Scout, wellbeing…)
        ├── components/     # Shared UI, including components/wellbeing/
        ├── api/            # Thin fetch wrappers, one per backend resource
        └── lib/             # localStorage-backed client state (companion, streaks, journal)
```

## Running it locally

Two terminals, from the repo root:

```bash
# 1. Backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in DATABASE_URL at minimum; leave *_PROVIDER=stub for local dev
alembic upgrade head
uvicorn app.main:app --reload --port 8000

# 2. Frontend
cd frontend
npm install                 # first time only
npm run dev                 # serves http://localhost:5173, proxies /api to :8000
```

Open http://localhost:5173, register a teacher account and a student
account, and create a class from the teacher side to join from the student
side.

**Tests:**

```bash
pytest                      # backend — uses respx/httpx to fake Daily, Groq, Gemini
cd frontend && npm test     # frontend — Vitest + Testing Library
```

With every `*_PROVIDER` left as `stub` and `GEMINI_API_KEY`/`GOOGLE_OAUTH_CLIENT_ID`
left blank, the app runs fully offline — video, transcription, the AI tutor,
and Google sign-in all fall back to fake, network-free implementations
rather than failing.

## Next steps

- **Wire up post-lesson reflections.** The frontend (`LessonReflection.jsx`,
  `api/reflections.js`) already calls `POST /api/lessons/:lessonId/reflections`
  — the model, schema, router, and migration for it don't exist yet, so this
  call currently 404s. This is the most concrete next task in the repo.
- **Question submission, routing, and clustering** (Sprint 3's other MVP-adjacent
  piece) — students asking questions during a live lesson, grouped by
  similarity for the teacher to answer once instead of N times. No backend
  exists for this yet.
- **Write skill-mastery data somewhere.** Once any form of adaptive practice
  exists, `current_skills` needs something writing to it so the dashboard's
  `skillSnapshot` stops being permanently empty.
- **Move the wellbeing/companion/streak layer off localStorage** if it's
  meant to survive a new device or count toward anything server-side —
  right now none of it is backed by a database table.
- **Harden the transcription pipeline.** It runs as a synchronous FastAPI
  `BackgroundTask` by design (capstone-scale choice over a real task queue),
  but a process crash mid-job leaves a recording's `status` stuck at
  `transcribing` forever — no reconciliation job exists to find and retry
  those.
- **Move the lesson auto-end scheduler out of in-process APScheduler**
  before running more than one API instance — right now it's one scheduler
  per instance with no shared lock.
- Rate limiting and object storage for uploads are still open, per the
  original build notes.

## Deploy to Render

`render.yaml` defines two services — `compass-api` (Python web service,
runs `alembic upgrade head` then Uvicorn) and `compass-frontend` (static
build of the Vite app, with a rewrite rule so client-side routes like
`/login` don't 404 on refresh).

1. Push to GitHub, then in Render: **New → Blueprint**, pick the repo.
2. Render provisions `compass-db` (managed Postgres) and both services.
3. Set `CORS_ORIGINS` on the API and `VITE_API_URL` on the frontend once
   each service's URL is known (they reference each other).
4. Optional: set `DAILY_API_KEY` + `DAILY_WEBHOOK_SECRET` for real video,
   `GROQ_API_KEY` for real transcription, `GEMINI_API_KEY` for a real tutor,
   `GOOGLE_OAUTH_CLIENT_ID` for Google sign-in. Any left blank keeps that
   feature's fake, network-free fallback instead of erroring.
5. First deploy runs migrations and builds the schema automatically.

---

## API contract, schema, and known deviations

The sections below are the detailed reference — full endpoint list,
WebSocket message shapes, and every place the implementation deviated from
the original written spec — kept for anyone (grader, teammate) who needs the
exact contract rather than the summary above.

### Auth

| Method & Path             | Description                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/auth/register` | Create a student or teacher account.                                                                                                                                                                                                                                                                                                                                                                                |
| `POST /api/auth/login`    | Exchange username/password for a session token.                                                                                                                                                                                                                                                                                                                                                                     |
| `POST /api/auth/logout`   | Invalidate the current session token.                                                                                                                                                                                                                                                                                                                                                                               |
| `GET /api/auth/me`        | Fetch the authenticated user's profile.                                                                                                                                                                                                                                                                                                                                                                             |
| `PATCH /api/auth/me`      | Update name/email.                                                                                                                                                                                                                                                                                                                                                                                                  |
| `POST /api/auth/google`   | "Continue with Google": verifies a Google ID token server-side, then logs into an existing account (matched by `googleSub`, or linked by verified email if a password account already exists) or creates a new one. `role` (student\|teacher) is required on every call — never inferred from Google data, same as the existing role-select step. Returns the same `TokenResponse` shape as `POST /api/auth/login`. |

### Classes & Enrollments (setup flow)

| Method & Path                  | Description                                                                                  |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| `POST /api/classes`            | Teacher creates a class; server generates a shareable join code.                             |
| `GET /api/classes`             | Lists the logged-in teacher's own classes.                                                   |
| `GET /api/classes/:classId`    | Class details; includes the enrolled roster if the requester is the owning teacher.          |
| `PATCH /api/classes/:classId`  | Teacher renames the class or adjusts its alert threshold.                                    |
| `DELETE /api/classes/:classId` | Teacher deletes the class (cascades to its enrollments and lessons).                         |
| `POST /api/enrollments`        | Student joins a class by join code.                                                          |
| `GET /api/enrollments`         | Lists the logged-in student's own enrollments (student-scoped mirror of `GET /api/classes`). |

Classes has full Create/Read/Update/Delete — this is the resource satisfying
the "at least one resource with full CRUD" requirement. Signals (below) also
has all four, independently.

### Lessons

| Method & Path                            | Description                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/lessons`                      | Teacher creates a lesson under a class (`scheduled`).                                                                                                                                                                                                                                                                                                                                                                            |
| `GET /api/lessons/:lessonId`             | Lesson metadata — used to confirm a lesson is live before opening a socket.                                                                                                                                                                                                                                                                                                                                                      |
| `PATCH /api/lessons/:lessonId`           | Transition status: `scheduled → live → ended`. Going live provisions a video room; ending tears it down (deletes the Daily room, which force-disconnects any remaining participants) and closes the lesson's WebSocket connections. A background scheduler auto-ends `live` lessons the same way after `LESSON_INACTIVITY_TIMEOUT_MINUTES` (default 15) of no Daily participant activity, so an abandoned room doesn't sit open. |
| `GET /api/lessons/:lessonId/video-token` | Join token for the lesson's video room.                                                                                                                                                                                                                                                                                                                                                                                          |
| `GET /api/students/me/live-lessons`      | Live lessons for classes the requesting student is enrolled in — lets a student join directly from a "live now" list instead of typing a lesson id.                                                                                                                                                                                                                                                                              |

### Materials

| Method & Path                                   | Description                                                                                                                                                      |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/classes/:classId/materials`          | Teacher adds a material under a free-text unit label; metadata only (name/unit), no file storage.                                                                |
| `GET /api/classes/:classId/materials`           | Lists active materials for the class, ordered by unit then position. Readable by the owning teacher and any student enrolled in the class.                       |
| `PATCH /api/materials/:materialId`              | Teacher renames a material.                                                                                                                                      |
| `DELETE /api/materials/:materialId`             | Soft-delete (`is_active = false`); no hard-delete endpoint.                                                                                                      |
| `PATCH /api/classes/:classId/materials/reorder` | Teacher reorders one unit's materials; body is `{ unit, materialIds }` with every active id in that unit, new order. `409` if the id list doesn't exactly match. |

### Confusion Signals (the "I'm lost" feature)

| Method & Path                                     | Description                                                                                                                                                                                 |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/lessons/:lessonId/signals`             | Student sends a signal on a live lesson they're enrolled in. `201 { signalId, lessonId, createdAt, status }`.                                                                               |
| `GET /api/lessons/:lessonId/signals/:signalId`    | Teacher-only, single-signal read.                                                                                                                                                           |
| `PATCH /api/lessons/:lessonId/signals/:signalId`  | Teacher marks `acknowledged` or `resolved`.                                                                                                                                                 |
| `DELETE /api/lessons/:lessonId/signals/:signalId` | Teacher deletes a signal.                                                                                                                                                                   |
| `GET /api/lessons/:lessonId/dashboard`            | Teacher-only snapshot: open signal count, open (or, with `?since=`, recently changed) signals, and skill snapshot. Used on initial dashboard load — the socket keeps it current after that. |

Every endpoint returns `401` (not authenticated), `403` (wrong role/not the
owner/not enrolled), and `404` (not found) as applicable, in addition to the
success shape listed.

### AI Tutor

| Method & Path             | Description                                                                                                                                                                                                                                                                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/tutor/message` | Student-only. Sends a message to the Socratic AI tutor; optionally pass `lessonId` to link the conversation to a lesson. Finds or creates the student's `tutor_sessions` row, persists both the student's message and the tutor's reply as `tutor_messages`, and returns `{ sessionId, reply }`. `404` if `lessonId` doesn't reference a real lesson. |

This is the AI-tutor half of Sprint 3 only — question routing/clustering
(`questions`, `question_clusters`) is a separate, later step and isn't wired
to any endpoint yet.

### WebSocket Channel

`WS /ws/lessons/:lessonId` — one channel per lesson; both the student's
lesson view and the teacher's dashboard connect for the duration of a live
lesson.

- **Connect:** token passed as `?token=<sessionToken>` (a WS handshake can't
  carry a custom header reliably). Server validates the token and the
  caller's enrollment/ownership of `lessonId` before accepting; closes with
  `4401` (not authenticated), `4403` (not enrolled / not the assigned
  teacher), or `4409` (lesson isn't `live`) otherwise.
- **Client → server:** the only message is a heartbeat, `{ "type": "ping" }`;
  server replies `{ "type": "pong" }`. Signals themselves are still POSTed
  over REST so they're durably written first — never sent over the socket
  directly.
- **Server → client**, all shaped `{ type, data }`:
  - `signal.created` — to the teacher's connection, the instant a student's
    POST succeeds.
  - `signal.updated` — to the teacher's connection, on a status change via
    PATCH.
  - `signal.ack` — to the originating student's connection only, confirming
    their signal was received.
  - `lesson.started` / `lesson.ended` — broadcast to everyone connected to
    the lesson.
- **Disconnection:** the server closes every connection for a lesson with
  code `1000` the moment its status transitions to `ended`. Clients should
  reconnect with backoff on unexpected drops and re-fetch
  `GET /api/lessons/:lessonId/dashboard` to resync any broadcasts missed
  while disconnected.

### Known deviations from the original contract

- The dashboard's per-signal entries and the PATCH response include the
  student's identity (`studentId`, `studentName`) to the teacher. The
  original contract's `{ signalId, createdAt, status }` shape predates a
  later, explicit team decision that the teacher always sees who sent a
  signal — anonymity is from classmates only, never from the teacher.
- Classes/Enrollments/Lessons/Auth aren't in the original API Contract
  section at all (it only documented the signals/dashboard/WS slice) —
  they're included above since they're real and load-bearing for the setup
  flow.
- `skill.updated` (documented in the original WS contract) isn't fired by
  anything yet, since nothing writes skill data — see the skill-standing
  note earlier in this README.
- Transcription runs as a synchronous FastAPI `BackgroundTask` (a deliberate
  capstone-scale choice over a real task queue), triggered by the Daily
  recording webhook. Known gap: a process crash/restart mid-job leaves that
  recording's `status` stuck at `transcribing` — the job's own exception
  handling only covers in-process failures, not restarts, and no
  reconciliation job exists to find and retry stuck recordings.
- The inactivity auto-end scheduler (APScheduler, in-process) checks every
  60 seconds and relies on `lessons.last_activity_at`, which is bumped only
  by Daily's `participant.joined`/`participant.left` webhooks (plus a
  baseline set when a lesson goes live). If the Daily webhook is ever
  misconfigured to not send those two event types, a genuinely-abandoned
  room won't auto-end. Also in-process only: horizontally scaling to
  multiple API instances would need this moved to a single shared job (e.g.
  via a lock), not one scheduler per instance.
- `POST /api/auth/google` design decision beyond the original ask, flagging
  explicitly: if the verified Google email matches an existing _password_
  account (same role), that account is linked (its `googleSub` gets set) and
  the sign-in logs into it, rather than failing on the `email` unique
  constraint or silently creating a duplicate. Only trusts Google's email
  for this if the token's `email_verified` claim is `true`. `googleSub` is
  scoped per-role (students/teachers tables each have their own unique
  constraint) — the same Google account can independently become a student
  account and a teacher account, mirroring how username/email are already
  scoped per-role rather than globally unique across both tables.
- The AI tutor's system prompt tells the model to redirect a student to a
  teacher/counselor/trusted adult if they express distress, but no mechanism
  notifies a teacher when that happens — it's a silent client-side redirect
  only. This needs a product decision (a dashboard signal? a separate alert
  flow?) before it's built; intentionally parked, not an oversight.

### Schema Design

Reflects the actual current tables; differences from the original schema
draft are called out inline.

**`teachers`** — `teacher_id` PK, `username` (unique), `name`, `email`
(unique), `password_hash`, `is_active`, `created_at`.

**`students`** — same shape as `teachers`, plus `consent_status` (a hook for
a future parental-consent flow; not yet wired to any endpoint).

**`classes`** — `class_id` PK, `teacher_id` FK → teachers, `name`,
`join_code` (unique, auto-generated, shareable), `alert_threshold` (per-class
mastery cutoff behind the dashboard's below-threshold count), `created_at`.

**`enrollments`** — `enrollment_id` PK, `student_id` FK, `class_id` FK,
`enrolled_at`; unique on `(student_id, class_id)`.

**`lessons`** — `lesson_id` PK, `class_id` FK, `title`, `scheduled_at`,
`started_at`, `ended_at`, `status` (`scheduled | live | ended` — **changed
from the original draft's boolean `is_live`**, since a lesson needs a real
lifecycle, not just on/off), `video_room_id`, `video_provider` (vendor-neutral,
so switching video vendors isn't a schema change).

**`confusion_signals`** — `signal_id` PK, `public_id` (opaque UUID exposed to
clients instead of the sequential PK, so consecutive signals can't be diffed
to infer platform-wide volume), `student_id` FK, `lesson_id` FK, `status`
(`open | acknowledged | resolved` — **changed from the original draft's
boolean `is_resolved`**, to support an acknowledged state before resolution),
`created_at`, `updated_at`.

**`current_skills`** — `skill_id` PK, `student_id` FK (nullable, `SET NULL`
on delete so historical class averages survive an account deletion),
`class_id` FK, `topic_id` FK → `skill_topics`, `mastery_level` (0–1),
`updated_at`. **Changed from the original draft:** `skill_topic` is now a
normalized `skill_topics` table (`topic_id`, `name`) instead of free text,
and mastery is scoped per-class as well as per-student, so the same topic in
two classes tracks independently.

**`sessions`** — `session_id` PK, `token` (unique, the bearer credential),
`user_id` (polymorphic — a student or teacher id depending on `role`),
`role`, `created_at`, `expires_at`.

**`tutor_sessions`** — `session_id` PK, `student_id` FK (nullable, `SET
NULL` on delete), `lesson_id` FK (nullable, `SET NULL` on delete),
`started_at`.

**`tutor_messages`** — `message_id` PK, `session_id` FK (`CASCADE` on
delete), `sender` (`student | ai`), `message_text`, `created_at`.

**Modeled, not yet wired to any endpoint** (support the deferred
question-clustering feature): `questions`, `question_clusters`.

**Architectural notes carried over from the original design:**

- There is no `dashboard` table — it's a live query joining
  `confusion_signals` and `current_skills`, filtered by the active lesson.
- Anonymity from classmates is enforced at the API layer, never the schema —
  the teacher's queries always resolve `student_id` to a name.
- Teachers and Students remain separate tables rather than a merged `users`
  table, since their role-specific concerns don't overlap enough to warrant
  one.
