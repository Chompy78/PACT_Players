# PACT_Players

## Ultimate goal

Players can easily find what their characters have learned, up to the latest session, with nothing given away
early.

**Project level: Open.** The four action levels apply as they are. The levels are explained on the Autogoal
risk levels page in the home-server-setup project.

Action levels: 1 just do it, 2 do it and tell John, 3 ready for John's yes, 4 John does it. The stricter of
the action level and the project level wins.

Check every task, plan and decision brief against this goal. Flag work that does not help reach it, so John
can park or drop it. Agreed by John, 26 December 2026.

## Purpose

This is a [Quartz](https://quartz.jzhao.xyz/) digital-garden site. Player-facing
content (handouts, images, lore) lives under `content/`, written as
Obsidian-flavored Markdown (`[[wikilinks]]`, `![[embeds]]`).

## Content structure

- `content/Amble_Campaign/` — campaign-wide reference material (world map,
  house rules, roster). Named after the campaign's home village so it sorts
  above the arcs in Quartz's alphabetically-sorted explorer sidebar without
  needing a numeric prefix (was `00_Campaign/` until 2026-08-08; renamed for a
  more meaningful name — see `D-2026-08-08-restructure-story-so-far-top-level`
  in `DECISIONS.md`). If this folder is ever renamed again, check its sort
  position stays above `ArcNN_name` and `The_Story_So_Far`.
- `content/The_Story_So_Far/` — the campaign told as connected prose short
  stories, one per session, grouped into per-arc subfolders that reuse the
  `ArcNN_name` convention below (e.g. `The_Story_So_Far/Arc01_prelude/`).
  Deliberately separate from each arc's `Chapter_N` folders, which are
  player-facing handout galleries, not prose — see
  `D-2026-08-08-story-so-far-section` in `DECISIONS.md`.
- `content/ArcNN_name/` — one folder per arc, e.g. `Arc01_prelude`,
  `Arc02_among_strangers`. Rename the folder's `name` suffix once an arc gets
  its real title (keep the `ArcNN_` numeric prefix for sort order).
- `content/ArcNN_name/Chapter_N/` — chapter-specific handouts and images.
- Arc-wide handouts (apply to the whole arc, not one chapter) go directly
  under `content/ArcNN_name/` as loose files, or grouped into category
  subfolders once there are enough of them (e.g. `NPCs/`, `Maps/`, `Misc/`).
  No wrapper folder — category folders sit as siblings to the `Chapter_N/`
  folders. Deliberate choice: Quartz's Explorer sidebar sorts folders
  alphabetically, and `Chapter_N` sorts before `M`/`N`-ish names, keeping
  chapters listed first. **Category folder names must sort alphabetically
  after "Chapter"** (i.e. avoid names starting with A or B, like "Artifacts"
  or "Bestiary") or they'll jump ahead of the chapters in the sidebar.
- Folder/file naming: no spaces — use underscores (e.g. `Chapter_1`, not
  `session 1`). Spaces cause messy URL-encoding in the built site.
- **Image filenames are the one exception — avoid underscores in them.** Quartz's wikilink embed
  parser misreads underscore patterns in an image filename as Markdown emphasis and silently fails to
  render the embed (upstream bug, jackyzha0/quartz#2305). Hyphens or spaces are safe for images
  (`funeral-notice.png`, `market (1).png`); underscores are not. **This one is auto-corrected** — the
  auto-handout Action renames underscores to hyphens for any newly added image before it ever creates a
  stub page, so an underscore-named upload gets silently fixed rather than silently broken. Still worth
  naming images with hyphens/spaces from the start, since the auto-fix only runs for images that go
  through the auto-handout pipeline. Also avoid accented/non-ASCII characters (known to crash the
  Quartz builder entirely, jackyzha0/quartz#386) and `@` in filenames (breaks under the GFM plugin,
  jackyzha0/quartz#2172) — those two aren't auto-fixed (no safe automatic replacement), so
  `check-filenames.yml` still fails loudly on them and needs a manual rename.
- Every folder should have an `index.md` that links to what's inside it —
  this doubles as the page players see and mirrors the Explorer sidebar.

## Publishing

Pushing to `main` triggers `.github/workflows/deploy-pages.yml`, which runs
`quartz build` and deploys to GitHub Pages automatically. There's no
separate manual deploy step — a push to `main` **is** the deploy.

## Keeping a page hidden or protected

- **To actually hide a page from the built site**, its frontmatter needs `draft: true` — that's the
  literal field Quartz's `RemoveDrafts` plugin checks (already enabled in `quartz.config.yaml`). A
  custom field like `status: draft` does **nothing** on its own; it's fine to keep alongside `draft:
  true` for your own tracking, but `draft: true` is the field that actually removes the page from the
  build. Verified directly: a page with only `status: draft` (no `draft: true`) still built and
  deployed — see `D-2026-07-21-fix-draft-frontmatter-field` in `DECISIONS.md`.
- **This repo is a public GitHub repo** — anything pushed to `main`, `draft: true` or not, is visible in
  the git history to anyone who looks. `draft: true` only controls what the *built site* serves; it's
  not access control.
- **For content that genuinely needs to stay hidden even from someone browsing the repo** (real spoilers,
  GM-only notes that must live here for some reason), use the `encrypted-pages` plugin — already
  installed and enabled in `quartz.config.yaml`. Add a `password: <some-password>` field to that page's
  frontmatter (the field name is configurable via that plugin's `passwordField` option, currently
  `password`) and Quartz encrypts the page client-side, only decryptable with that password. Share the
  password out-of-band (not in another public file).

## Merge policy

- Changes confined to `content/` (new/edited `.md` files, images, renames,
  folder restructuring) — merge straight to `main` without asking for
  confirmation first. These are low-risk, easily reverted, and don't affect
  how the site builds.
- Changes touching `quartz.config.yaml`, `.github/workflows/`,
  `package.json`, or anything under `quartz/` (the generator itself) —
  confirm with the user before merging to `main`. These affect the build/
  deploy process for everyone, not just page content.

## Technical Access ≠ Scope

Any AI session without real technical permission-scoping (i.e. most sessions — Claude Code with enforced
deny-rules is the exception) should not read or edit files belonging to a different project than this one,
unless explicitly asked. Checking another project's rules or adding something there on request is fine;
doing it unprompted isn't. Confirmed via direct testing (28 July 2026, Home AI Server) that a session with
broad, non-enforced access will cross into another project's files if asked, seeing no rule against it —
see AI_templates' `D-2026-07-28-technical-access-not-scope`.

## Log as you go

This is a light port of `chompy78/PACT`'s documentation pattern — **no Effort/Risk system, no
`AGENTS.md`**, and `TASKS.md` is a plain two-section list (`## Open`, `## Done / not needed`), not
PACT's tagged task-board format. This file stays the only "how to work here" doc. What's added is a
memory layer (durable record of *what* changed and *why*) plus an open-work list — content/structure
decisions (like the folder-sort-order rule above) are otherwise easy to forget the reasoning behind, and
open work otherwise lives nowhere durable.

- **`TASKS.md`** — small maintenance/publishing tasks for this repo, not part of the published site.
  Two sections, `## Open` and `## Done / not needed` — an item can sit in "Done / not needed" as a
  record rather than being deleted outright, unlike PACT's strict graduate-to-CHANGELOG rule (useful
  here since some "done" items are really "confirmed, no action needed" notes worth keeping visible).
  **Work related to the PACT Player Agent that lives outside this repo (home-server, Open WebUI, etc.)
  is tracked on the separate `AI_home_server` project's own `TASK_BOARD.md` instead — don't duplicate
  it here.**
- **`CHANGELOG.md`** — one line per session/change, newest on top. Not backfilled past 2026-07-21 (this
  repo already has substantial git history that better speaks for itself via `git log` than a
  reconstructed changelog would).
- **`DECISIONS.md`** — the *why* behind a non-obvious choice — a content-structure rule, a merge-policy
  carve-out, anything a future session would otherwise have to re-derive from scratch. `Context →
  Options → Decision → Why → Status`, newest on top, `D-<YYYY-MM-DD>-<slug>` IDs.
- **`sessions/<date>-<topic>.md`** — the discussion, when a session involved a real judgment call or
  pivot worth preserving. Most sessions won't need one — a banner resize or a typo fix doesn't. (Root-
  level `sessions/`, not `docs/sessions/` — `docs/` here is Quartz's own vendored upstream documentation,
  not a place for this project's own notes.)
- **Commit style:** this repo uses plain, descriptive commit messages (`Match Arc01 banner width to
  homepage (750px)`), not PACT's Conventional-Commits `type(scope): summary` format. Follow the existing
  style, don't import PACT's.

Four skills were ported/added, adapted for this repo (`pick-task`/`run-task`/`sweep-tasks` were
deliberately **not** added — see below):
- **`/add-task`** — format a task description and append it to `TASKS.md`'s `## Open` section. No
  Effort/Risk tags.
- **`/close-session`** — writes `CHANGELOG.md`/`DECISIONS.md`/a session note, graduates finished
  `TASKS.md` items (move to `## Done / not needed`), proposes a commit, and runs it once you approve.
  Checks this file's own merge-policy distinction (content-only vs. build/config) rather than a code
  test gate.
- **`/cold-plan-review`** — draft a plan for external cold review before a risky change. Mainly useful
  for the build/config category this file already flags as needing confirmation.
- **`/log-lesson`** — mine a session for lessons general to AI-assisted coding (not specific to this
  repo), draft candidates for the shared `chompy78/ai-lessons-learned` repo.

**How to work a task — just ask directly.** There's no `/pick-task`/`/run-task` here: `TASKS.md` is
short and its items are one-off human-judgment calls (e.g. "decide when this recap goes player-facing"),
not a queue of independently-safe work to automate. Say something like "let's do the recap status flip"
or "what's next in TASKS.md, let's do it" — read `TASKS.md`, confirm which item if it's ambiguous, do
the work, then `/close-session` logs and graduates it. If this file ever grows into a real backlog of
independently-executable items, that's the signal to reconsider porting `pick-task`/`run-task` after
all — see PACT's own versions as the worked example.
