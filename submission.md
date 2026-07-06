# Project 5: Mixtape Bug Hunt — Submission

## AI Usage

I used an AI assistant throughout this project, but as a reasoning and explanation
partner rather than a bug-finder. Being specific about where it helped and where I had to
take over:

**Where AI helped:**
- **Codebase orientation.** After reading the files myself, I used AI to sanity-check my
  summaries of each service's responsibility and to confirm the layering pattern
  (routes → services → models). This sped up writing the codebase map but didn't replace
  reading the code.
- **Explaining code I'd already located.** Once I had a suspicious function in front of
  me, I asked the AI to walk through its branches and name edge cases — e.g. "what inputs
  make this return the wrong value?" for `update_listening_streak()`. This was useful for
  articulating the branch behavior, but I only trusted it *after* isolating the function
  and running it myself across all seven weekdays.
- **Confirming language semantics.** I verified the Python `datetime.weekday()`
  convention (Mon=0 … Sun=6) — the fact that pinned Issue #1 to Sundays specifically. I
  double-checked this against the actual output rather than taking the explanation on
  faith.
- **Comparing two similar code paths.** For Issue #4, asking "what's the structural
  difference between `add_to_playlist()` and `rate_song()`" cleanly surfaced the missing
  `create_notification()` call.

**Where AI was incomplete or I had to verify myself:**
- **Issue #3 was the clearest example.** The code *looks* like a textbook join-fan-out
  duplicate bug (`outerjoin` on `song_tags`, no `DISTINCT`), and an AI reading the code
  cold would confidently call it a duplicate bug. But when I actually ran it, it did
  **not** reproduce — SQLAlchemy 2.0's ORM identity map de-duplicates full-entity results
  by primary key. I only found this by running the raw SQL (3 rows) vs. the ORM `.all()`
  (1 row) side by side. This is exactly the "plausible but wrong without full context"
  failure mode: reading the code alone points you at a real-looking cause that the
  runtime masks. Running it was the only way to know.
- **Every diagnosis was verified by execution**, not by explanation. I reproduced each
  bug with controlled inputs before touching code, and re-ran boundary cases (both sides
  of each threshold) plus the full `pytest` suite after each fix. The workflow was
  consistently: read → hypothesize → run to confirm → fix → run to verify.

Net: AI accelerated understanding and articulation, but the actual root-cause confidence
came from reproducing behavior in a Python shell against the seeded database.

## Milestone 1: Codebase Map

Mixtape is a social music app (Flask + SQLAlchemy) where friends share songs, build
collaborative playlists, rate songs, and track listening streaks. The app is organized
in three clear layers: **routes** (HTTP parsing + response formatting) → **services**
(all business logic) → **models** (SQLAlchemy ORM entities backed by SQLite).

### The data model (`models.py`)

Six ORM models plus three association tables:

| Entity | Purpose | Notable fields |
|--------|---------|----------------|
| `User` | A person on the app | `listening_streak`, `last_listened_at`, `friends` (self-referential M2M) |
| `Tag` | A genre/style label | `name` (unique) |
| `Song` | A shared song | `shared_by` (FK → User), `shared_at`, M2M `tags` |
| `ListeningEvent` | One "user listened to song" record | `user_id`, `song_id`, `listened_at` |
| `Rating` | A user's 1–5 score for a song | unique constraint on `(user_id, song_id)` — one rating per user per song |
| `Playlist` | A named collection of songs | `created_by`, `is_collaborative`, M2M `songs` |
| `Notification` | An in-app alert for a user | `notification_type`, `body`, `read` |

**Association tables (the interesting part):**
- `friendships` — symmetric M2M on `User`. Friendships are stored **bidirectionally**
  (seed data inserts both `(a,b)` and `(b,a)` rows), so friend lookups only need to
  query one direction.
- `song_tags` — plain M2M between `Song` and `Tag`. A song can have 0, 1, or many tags.
- `playlist_entries` — M2M between `Playlist` and `Song` **with extra columns**:
  `position` (explicit 1-based ordering — songs have a deliberate order, not just
  insertion order), `added_by`, and `added_at`. This is the join table that carries
  ordering data.

**Pattern:** Timestamps default to `datetime.now(timezone.utc)`. IDs are UUID strings.
`Song.tags` and `Playlist.songs` use `lazy="subquery"`; `User.friends` uses
`lazy="dynamic"` (so `.friends` is a query, not a list).

### The routes layer (`routes/`)

Thin HTTP adapters registered as blueprints in `app.py` under URL prefixes. Each route
parses input, delegates immediately to a service, formats JSON, and maps `ValueError`
to a 400/404. No business logic lives here.

- **`songs.py`** (`/songs`) — `GET /search?q=`, `GET /<id>`, `POST /<id>/rate`,
  `POST /<id>/listen`.
- **`playlists.py`** (`/playlists`) — `POST /`, `GET /<id>`, `GET /<id>/songs`,
  `POST /<id>/songs`.
- **`users.py`** (`/users`) — `GET /<id>`, `GET /<id>/streak`,
  `GET /<id>/notifications`, `POST /notifications/<id>/read`.
- **`feed.py`** (`/feed`) — `GET /<id>/listening-now`, `GET /<id>/activity`.

### The services layer (`services/`)

Where all the logic (and all five bugs) lives.

- **`streak_service.py`** — Records listening events and maintains the consecutive-day
  streak. `record_listening_event()` creates the event then calls
  `update_listening_streak()`, which compares today's date to `last_listened_at.date()`
  and increments, holds, or resets the streak.
- **`feed_service.py`** — `get_friends_listening_now()` returns friends active within a
  `RECENT_THRESHOLD` window, deduplicated to the most recent song per friend.
  `get_activity_feed()` returns the most recent N events regardless of recency.
- **`search_service.py`** — `search_songs()` matches title/artist (case-insensitive) and
  returns song dicts with their tags.
- **`notification_service.py`** — `create_notification()` is the primitive.
  `add_to_playlist()` adds a song to a playlist and notifies the original sharer.
  `rate_song()` upserts a rating. Plus `get_notifications()` / `mark_as_read()`.
- **`playlist_service.py`** — `create_playlist()`, `get_playlist_songs()` (ordered by
  `position`), `get_playlist()`, `get_user_playlists()`.

### The application factory (`app.py`)

`create_app()` builds the Flask app, configures SQLite (`mixtape.db`), initializes
`db`, registers the four blueprints under their prefixes, and calls `db.create_all()`.
`db` is a module-level `SQLAlchemy()` instance imported everywhere else.

### `seed_data.py`

Drops and recreates all tables, then populates 5 users (with bidirectional
friendships), 10 tags, 25 songs (deliberately including songs with 0, 1, and 3+ tags),
listening events (both recent and 1–14 days old), pre-set streaks, playlists with
positioned songs, and an existing `song_added_to_playlist` notification. The comments
call out that the seed data is designed to *expose* specific issues (e.g. multi-tag
songs for the search bug, recent vs. old events for the feed bug).

---

### Data flow trace #1 — Adding a song to a playlist triggers a notification

This is the sharing→notification chain the brief asks about:

1. Client sends `POST /playlists/<playlist_id>/songs` with JSON `{song_id, added_by}`.
2. `routes/playlists.py :: add_song()` parses the body, validates both fields are
   present, and calls `add_to_playlist(playlist_id, song_id, added_by)`.
3. `notification_service.add_to_playlist()`:
   - Loads the `Song`, adding `User` (adder), and `Playlist` — raising `ValueError`
     (→ 400) if any is missing.
   - Appends the song to `playlist.songs` (if not already present) and commits.
   - **If the adder is not the original sharer** (`song.shared_by != added_by_user_id`),
     calls `create_notification()` with type `song_added_to_playlist` and a body naming
     the adder, song, and playlist.
4. `create_notification()` inserts a `Notification` row for `song.shared_by` and commits.
5. The sharer later sees it via `GET /users/<sharer_id>/notifications` →
   `get_notifications()`.

### Data flow trace #2 — A user rates a song

1. `POST /songs/<song_id>/rate` with `{user_id, score}`.
2. `routes/songs.py :: rate()` validates presence, casts `score` to int, calls
   `rate_song(user_id, song_id, int(score))`.
3. `notification_service.rate_song()` validates `1 ≤ score ≤ 5`, loads song and rater,
   then **upserts**: if a `Rating` already exists for `(user_id, song_id)` it updates the
   score, otherwise it creates a new one. Commits and returns the `Rating`.
4. Route returns `rating.to_dict()` with 201.

> Note the naming quirk: rating logic lives in `notification_service.py`, not a
> dedicated rating service. There is no separate rating model beyond `Rating`, and the
> rating flow currently produces no notification — worth remembering when I look at the
> issues.

### Patterns I noticed

- **Strict layering.** Every route is a thin adapter; every piece of real logic is a
  service function. Services talk to models via the shared `db` session.
- **Services raise `ValueError` for "not found"**, and routes translate that into HTTP
  4xx. This is the uniform error convention.
- **The seed data is adversarial by design** — it deliberately includes the edge cases
  (multi-tag songs, old vs. recent events, users who listened today/yesterday/never)
  that the five issues hinge on. Reading `seed_data.py` doubles as reading the test
  fixtures.
- **Timezone-aware UTC everywhere**, but `last_listened_at` read back from SQLite can be
  naive — `update_listening_streak()` explicitly re-attaches `timezone.utc` to guard
  against that.

---

## The Five Open Issues (read, not yet fixed)

| # | Title | Service | First-glance hypothesis |
|---|-------|---------|-------------------------|
| 1 | Listening streak keeps resetting | `streak_service.py` | The `today.weekday() != 6` condition in the "listened yesterday" branch resets the streak on Sundays. |
| 2 | Friends Listening Now shows people from yesterday | `feed_service.py` | `RECENT_THRESHOLD` is 24 hours — far too wide for a "listening *now*" window (should be minutes). |
| 3 | Same song shows up twice in search | `search_service.py` | The `outerjoin` on `song_tags` fans out one row per tag; multi-tag songs are duplicated with no `DISTINCT`/dedup. |
| 4 | Notified on playlist-add but not on rating | `notification_service.py` | `rate_song()` never calls `create_notification()`, unlike `add_to_playlist()`. |
| 5 | Last song in a playlist never shows up | `playlist_service.py` | `get_playlist_songs()` returns `songs[:-1]`, dropping the final element. |

**Plan:** All five are one-liner-ish logic bugs with clear seed-data repro. I'll fix at
least three. Strongest, most self-contained candidates to tackle first: **#5**
(off-by-one slice), **#4** (missing notification call), and **#3** (search dedup) — each
has an obvious correct behavior and existing tests/seed data to verify against. #1 and #2
are good backups (#1 in particular is a clean "boundary condition" fix that matches the
example commit message in the README).

---

## Milestone 2 & 3: Reproduction, Root Cause Analysis & Fixes

**Chosen three: #5, #4, #1.** I originally planned #3, but it did not reproduce on this
environment (details below) — following the brief's guidance ("if you can't reproduce a
bug after a genuine attempt, try a different one"), I pivoted to **#1**.

All reproductions/verifications were run against a freshly seeded DB
(`python seed_data.py`) by exercising the service functions directly inside an
`app.app_context()` — faster and more controllable than firing HTTP requests. The full
suite (`pytest tests/`, 13 tests) passes after all three fixes.

---

### Issue #5 — The last song in a playlist never shows up

- **How I reproduced it:** Seeded the DB, then called `get_playlist_songs()` for the
  "Late Night Vibes" playlist. The `playlist_entries` join table has **7** rows for that
  playlist (positions 1–7), but the function returned only **6** songs — the song at
  position 7 ("Free Throws") was missing. Verified against ground truth by counting rows
  directly in `playlist_entries`. Reproduced across all three seeded playlists.
- **How I found the root cause:** Navigation path — started at the route the README
  names for viewing a playlist: `routes/playlists.py :: get_songs()` (handles
  `GET /playlists/<id>/songs`). It delegates straight to
  `playlist_service.get_playlist_songs()`. Reading that function top-down: it loads the
  playlist, builds a correctly-ordered query (`join playlist_entries … order_by position
  asc`), then returns a list comprehension. The query was obviously right (I confirmed
  the ordering by counting), so the defect had to be in the return statement. The moment
  of certainty: the return slices `songs[:-1]` — the query already returns exactly the
  right rows in the right order, so the slice can only remove a correct element.
- **The root cause:** The final line was
  `return [song.to_dict() for song in songs[:-1]]`. `songs` is the fully-correct,
  position-ordered list; the `[:-1]` slice discards its last element. Because the songs
  are ordered ascending by `position`, the dropped element is always the
  highest-position (last) song. Any non-empty playlist loses its last song; a 1-song
  playlist returns empty. The docstring even says "This function returns all songs in the
  playlist," so the slice directly contradicts the intended contract.
- **Fix and side-effect check:** Changed `songs[:-1]` → `songs`
  ([playlist_service.py:66](services/playlist_service.py#L66)). Boundary check on both
  sides: verified all three playlists now return the full count *and* preserve ascending
  order (last titles are the position-7 songs). Confirmed the ordering clause is
  untouched, so order is unaffected. Ran `tests/test_playlists.py` — passes. This is the
  only consumer of the ordered list; `get_playlist()` (metadata only) doesn't touch songs.

---

### Issue #4 — Notified on playlist-add but not on rating

- **How I reproduced it:** Took a song shared by `simone` ("Crown Heights Anthem"),
  counted the sharer's notifications (0), then had a *different* user (`nova`) call
  `rate_song(nova, song, 5)`. Sharer's count stayed at **0**. As a control, calling
  `add_to_playlist()` on the same song by the same non-sharer created **1** notification —
  proving the notification plumbing works and only the rating path is missing it.
- **How I found the root cause:** Navigation path — the README maps rating to
  `POST /songs/<id>/rate` → `routes/songs.py :: rate()` → `notification_service.rate_song()`.
  Reading `rate_song()`: it validates the score, loads song + rater, upserts the `Rating`,
  commits, and returns — with no notification call anywhere. I then read the sibling
  function in the *same file*, `add_to_playlist()`, which the issue says works. The
  structural diff was the tell: `add_to_playlist()` ends with an
  `if song.shared_by != added_by_user_id: create_notification(...)` block; `rate_song()`
  has no equivalent. Both functions live in `notification_service.py` and both act on a
  song's sharer, so the working one is a direct template for the missing step.
- **The root cause:** `rate_song()` never calls `create_notification()`. It persists the
  rating and returns, so the song's original sharer is never told their song was rated.
  The notification *type* `song_rated` is even referenced in `create_notification`'s
  docstring as an expected type, confirming the notification was intended but never wired
  up. This is a missing-step bug, not a wrong-comparison bug.
- **Fix and side-effect check:** After the rating commits, added a guarded
  `create_notification(user_id=song.shared_by, notification_type="song_rated", body=…)`
  call ([notification_service.py:108-115](services/notification_service.py#L108-L115)),
  mirroring `add_to_playlist()`'s pattern exactly — including the
  `if song.shared_by != user_id` guard so a user rating **their own** song is not
  notified. Placed it *after* the existing `db.session.commit()` so the rating is durable
  before the (separately-committing) notification is created. Side-effect checks:
  verified a non-sharer rating produces exactly 1 `song_rated` notification with a correct
  body, and a self-rating produces **0** (guard works). Also confirmed the upsert path
  still works — re-rating updates the score — and the function still returns the `Rating`
  object the route serializes. `add_to_playlist` behavior is unchanged.

---

### Issue #3 — Same song shows up twice in search  ❌ could NOT reproduce (pivoted away)

- **What I tried:** Searched terms matching the deliberately-seeded 3-tag songs
  (`search("Crown")` → "Crown Heights Anthem", tags rap/hip-hop/boom bap), plus
  single-tag and multi-match queries. Every result set was already de-duplicated (1 row
  for Crown, no repeats for any query).
- **How I investigated / why it doesn't reproduce here:** Navigation path — `GET
  /songs/search` → `routes/songs.py :: search()` → `search_service.search_songs()`. The
  query does `.outerjoin(song_tags, …)` with no `DISTINCT`, which looks like a classic
  join-fan-out duplicate bug. To confirm the mechanism I ran the **raw** joined statement
  and it did return **3 rows** for the 3-tag song — the fan-out is real at the SQL level.
  But the service calls `.all()` on a full-entity `Query`, and **SQLAlchemy 2.0's ORM
  identity map automatically de-duplicates full-entity results by primary key**,
  collapsing those 3 rows back to 1. So the latent bug is masked on SQLAlchemy 2.0.51
  (this env). It would surface on a code path selecting columns/tuples instead of the
  mapped entity, or on an ORM version without identity-map dedup — consistent with the
  issue's "inconsistent duplicates" phrasing. Genuine attempt made; pivoted to #1.

---

### Issue #1 — Listening streak keeps resetting (only on Sundays)

- **How I reproduced it:** Constructed a user with `listening_streak=5` and
  `last_listened_at` set to exactly one calendar day before `now`, then called
  `update_listening_streak(user, now)` for several `now` values:
  - `now = Sat 2026-07-04`, listened Fri → streak 5 → **6** ✅
  - `now = Sun 2026-07-05`, listened Sat → streak 5 → **1** ❌ (wrongly reset)
  - `now = Mon 2026-07-06`, listened Sun → streak 5 → **6** ✅
  Only Sunday misbehaved, matching the "intermittent" nature of the report.
- **How I found the root cause:** Navigation path — the README maps listening to
  `POST /songs/<id>/listen` → `routes/songs.py :: listen()` →
  `streak_service.record_listening_event()`, which creates the event then calls
  `update_listening_streak(user, now)`. I read `update_listening_streak()` top-down and
  wrote down each branch: `last_listened_at is None` → 1; `days_since_last == 0` →
  no-op; `days_since_last == 1 and today.weekday() != 6` → increment; `else` → reset to
  1. The `and today.weekday() != 6` clause on the increment branch stood out as having no
  reason to exist. I confirmed by isolating the function and sweeping `now` across all
  seven weekdays — the increment worked every day *except* when `today.weekday() == 6`.
  I double-checked (as suggested) that Python's `datetime.weekday()` returns 6 for Sunday
  (Mon=0…Sun=6), which nailed the exact day the branch skips.
- **The root cause:** The "listened yesterday" branch was
  `elif days_since_last == 1 and today.weekday() != 6:`. `datetime.weekday()` returns 6
  for Sunday, so on Sundays the `!= 6` half of the condition is false, the whole `elif`
  fails, and control falls through to the `else` branch which resets the streak to 1 —
  even though the user listened yesterday and the streak should increment. There is no
  business rule that streaks shouldn't grow on Sundays; the `weekday() != 6` clause is a
  spurious condition. Every consecutive-day streak that crossed into a Sunday was silently
  reset to 1.
- **Fix and side-effect check:** Removed the spurious clause, so the branch is now just
  `elif days_since_last == 1:`
  ([streak_service.py:73](services/streak_service.py#L73)). Boundary check on both sides
  of the day-gap logic: swept `now` across all seven weekdays (streak 5 → 6 every day
  including Sunday), verified a **2-day gap still resets to 1** (mid-week reset behavior
  preserved), and verified a **same-day** second listen leaves the streak unchanged
  (`days_since_last == 0` no-op). Ran `tests/test_streaks.py` — passes. No other code
  reads `weekday()` in this service, so the removal is self-contained.
