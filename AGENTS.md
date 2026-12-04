# Family-Reading-Codex project instructions

Family paper-book **Book Companion Panel** (overview, story review, question cards, background notes, and audio/companion aids). Keep changes surgical, simplest-that-works, and do first-line UI/browser QA yourself.

## Hard product boundaries

Never turn the panel into an ebook reader or a tracking/gamification system. **Do not add**:

- reading progress, current chapter, completion, check-in, streak, or reading-duration/history tracking (regardless of field names; technical metadata like audio duration or local build progress is fine if it never tracks child reading);
- charts, ranks, badges, leaderboards, user accounts, or gamified pressure;
- ebook-style full-text reading or OCR full text as the primary child-facing body.

## Source assets & static deployment

- Keep `source/` raw PDF/MP3 files untouched (never delete, move, rename, compress, overwrite, or copy raw PDFs into public publishing dirs); write derived assets outside `source/` and avoid hand-editing generated projections or `dist`/runtime outputs.
- Keep all runtime changes static GitHub Pages compatible: no server/DB/login/private service, subpath-safe asset paths, and zero runtime reliance on local author-only files.
- Run only the directly affected check or build once for runtime edits (for docs/metadata edits, inspect changed content directly). Keep personal-project simplicity: no unnecessary hashing, no unrelated full regressions, and no extra process/gate files.
