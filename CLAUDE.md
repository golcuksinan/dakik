# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

DAKIK ("Devamsızlık Takip") — a community-driven web app where Turkish university students track their own course absences. Students contribute course definitions to a shared pool, moderators approve them, and every student's absence log stays private to them.

`SPEC.md` is the product spec and the single source of truth. Read it before designing anything — it holds the domain rules and the reasoning behind them, none of which is derivable from code. Its "Açık Sorular" (§12) section lists what is still undecided; don't silently resolve those.

UI strings, labels, and the spec are in Turkish (`LANGUAGE_CODE = 'tr'`, `TIME_ZONE = 'Europe/Istanbul'`). Keep user-facing text Turkish; keep code, comments, and commit messages English.

## Status

No application code yet — the spec is settled, the tree is empty. Next step is `SPEC.md` §11 step 1 (identity and profile). If a section below describes something that isn't in the tree, it's planned, not built.

Update this section when the answer changes. A stale Status is worse than none: it makes a session confident about a tree it hasn't looked at.

## How to work

These bias toward caution over speed. For trivial tasks, use judgment.

### Think before coding

Don't assume. Don't hide confusion. Surface tradeoffs. Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### Simplicity first

Minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "would a senior engineer say this is overcomplicated?" If yes, simplify.

### Surgical changes

Touch only what you must. Clean up only your own mess.

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.

When your changes create orphans:

- Remove imports, variables, and functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

### Goal-driven execution

Define success criteria. Loop until verified. Transform tasks into verifiable goals:

- "Add validation" → "write tests for invalid inputs, then make them pass"
- "Fix the bug" → "write a test that reproduces it, then make it pass"
- "Refactor X" → "ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [step] → verify: [check]
2. [step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

### On this project specifically

- **Product before schema.** Settle what the student does before how it is stored. `SPEC.md` §4 (concepts) and §6 (flow) are the source; models derive from them, never the reverse.
- **Don't invent domain facts.** When a decision depends on how Turkish universities actually behave — curriculum structure, attendance rules, what an OBS screen shows — find out instead of assuming. Several decisions in the spec were settled by fetching a real course catalog and counting; the numbers and their sources are recorded there.
- **A design that needs knowledge we cannot have is disqualified** (§3). Prefer deleting the concept over adding a field to model the unknown — the same instinct as "Simplicity first", applied to design. That reasoning is why there is no elective taxonomy, no absence unit, and no private-vs-public course type.
- **Proposals are not decisions.** Anything the user has not confirmed goes to §12 marked as a proposal. Never write an unconfirmed choice into the spec as settled fact.
- The standing success criterion for any scoped view is the 404 test under "Load-bearing rules". Write it first; it is the cheapest reproduction of the bug class this project fears most.

## Load-bearing rules

These five decide the shape of the models. Each one was argued at length; none is obvious from reading code.

1. **Shared and personal are never the same object** (§4). A `Takip` is the student's own row — its own course name, its own `hak`, its own absence records. Accepting a pooled course **copies** those values into a shadow; it never references them. Catalog edits do not reach existing followers. There is no "private course" type: an unlinked `Takip` is what "private" means.
2. **`hak` and the course name live on the `Takip`, not the catalog.** The catalog's values are defaults, copied at accept time. This is what makes "hak is not binding" a structural guarantee instead of a rule someone has to remember.
3. **A course's scope is the scope of the moderator who approves it** (§7.1) — university / faculty / department. This is what stops `TKD 102` from being duplicated once per department.
4. **Authorization is the only line of defense** — primary keys are sequential and guessable. Two non-negotiables:
   - Never fetch a scoped object by `pk` alone. Filter in `get_queryset()` so the object is **unreachable**, not merely un-rendered. A plain `DetailView` over an unfiltered catalog queryset lets any logged-in student read any course in any university — that is the bug class this exists to prevent.
   - Takip and absence queries always filter by `request.user`. No exceptions for moderators or admins. Concretely: **do not register those models in Django admin** — the default would violate the rule.

   Every scoped view gets a test asserting an out-of-scope user gets a 404.
5. **The `Takip` → catalog FK is `SET NULL`. Never `CASCADE`.** Deleting a catalog course must never delete a student's takip or their absence records. Worst case a shadow degrades to an unlinked takip and the student loses nothing. Catalog rows are deleted outright — there is no soft delete.

## Traps

Natural-looking implementations that are wrong here:

- **Absences are counted, not scheduled.** There is no unit — not weeks, not hours. One mark is one "I didn't go" (§4.1). A weekly-checkbox grid is the wrong UI: a course meeting twice a week needs two marks in one week, so marking is an **increment**, not a toggle.
- **Only mandatory courses are suggested.** Electives are found by search, never pushed — a department can have 400+ electives of which a student takes one (§4.2). Search is not scope-limited; scope decides what gets suggested, not what may be seen.
- **No file uploads anywhere.** Document and note sharing were considered and excluded (§8). Don't add an upload surface.
- **The catalog carries no schedule and no academic term.** Day/time is optional and personal (§4.3); terms exist only on the takip (§6.6).

## Naming

`SPEC.md` reasons in Turkish domain terms; the code is English. Use this mapping rather than inventing a translation per session.

| SPEC.md | Code |
|---|---|
| Katalog dersi | `Course` |
| Takip | `TrackedCourse` |
| Bağsız takip / gölge | a `TrackedCourse` with `course` null / non-null |
| Devamsızlık kaydı, işaret | `AbsenceMark` |
| Hak (devamsızlık hakkı) | `TrackedCourse.allowance`, `Course.suggested_allowance` |
| "Kaç hakkım kaldı" | `TrackedCourse.remaining` (derived) |
| Öneri — havuza gönderme | `CourseSubmission` |
| Öneri — öğrenciye gösterme | `Course` queryset, not a model |
| Havuz | a queryset over `Course`, not a model |
| Kapsam | `scope` — university / faculty / department |
| Duyuru | `Announcement` |
| Şikâyet, düzeltme önerisi | `Report` |
| Yaptırım bayrağı | `Profile.submission_ban_until` |
| Dönem / yarıyıl | `Term` / `Course.semester` |
| Yetki verilişi | `AuthorityGrant` |
| Denetim kaydı | `AuditLog` |

Two deliberate choices:

- **Not `Enrollment`** for `TrackedCourse` — it implies official registration, which DAKIK explicitly is not (§1.2).
- **Not `absences`** for `allowance` — the field holds how many absences are *permitted*, not how many occurred. Naming it after the thing it limits inverts its meaning, and it is the one number the whole app is built around. `suggested_allowance` on `Course` also carries §4's "not binding" rule in the name itself.

## Stack

Decided deliberately; don't substitute without asking. Rationale is in `SPEC.md` §8.

- **Django 5.x + PostgreSQL** — Postgres in development too. SQLite/Postgres drift hides errors until deploy.
- **Server-rendered templates + HTMX** — no SPA. Cascading university→faculty→department selects use `hx-get`.
- **django-allauth with email verification** — fake signups would undermine moderation.
- **`BigAutoField` primary keys**, **Resend** for email, **Docker Compose** (web + postgres), **ruff**, **pytest-django**, **pre-commit**, **Conventional Commits**.

## Conventions

- Business logic that spans models (catalog merge, moderation escalation, authority delegation, scope change) belongs in a **service layer**, not in views or model `save()`. Raising a validation error from `save()` surfaces as a 500 — validate in forms and services instead.
- **No `sys.path` manipulation.** Injecting an app directory into `sys.path` creates an `apps.courses` vs `courses` import duality where the same module loads twice under two names. One import form, always.
- Migrations are committed. Run `makemigrations` after model edits and commit the result with them.

## Mobile constraint

The site is meant to be wrapped in a mobile WebView later (site → PWA → Capacitor). Keep CSS mobile-first with touch-friendly targets, and keep the PWA manifest/service worker working. If social login is ever added via allauth, its flow must open in the system browser — Google blocks OAuth inside embedded WebViews (`disallowed_useragent`).

App Store review implications are in `SPEC.md` §10.

## Keeping the docs true

- `SPEC.md` owns *what* and *why*; this file owns *how*. On conflict the spec wins on product questions, this file on code questions.
- Update the spec in the same change that changes the behaviour. Code drifting ahead of the spec is how a spec stops being read.
- **Remove, don't annotate.** When something leaves the product, delete it — don't leave "we removed X because Y" notes behind. The spec describes what is, not what was.
- This file holds only what the code cannot tell you. When a rule becomes derivable — the stack lands in `pyproject.toml`, a convention becomes a ruff rule — delete it here. This file loads into every session; length is a real cost.
