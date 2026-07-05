# CLAUDE.md — Echo Library

PDF → audiobook web app ("Audible for your own PDFs") with highlights, notes, stats,
recommendations, and a Studio that generates podcasts/slide decks from any book.
Built for a non-technical owner; users are their neighbors/colleagues. Free, no accounts.

## Locations & deploy flow

| What | Where |
|---|---|
| Source of truth | `/Users/ymuadmin/Claude Code/audiobook/index.html` (the ENTIRE app — one file) |
| User's local copy | `/Users/ymuadmin/Desktop/Echo Library.html` |
| Repo | `github.com/programs-ux/echo-library` (gh CLI authed as `programs-ux`) |
| Live site | `https://programs-ux.github.io/echo-library/` (GitHub Pages, branch `main`, root) |
| Local preview | `http://localhost:3456/audiobook/` (preview server `lms` in `.claude/launch.json` serves the parent dir) |

**Every change ships to all three:**
```bash
cp index.html "/Users/ymuadmin/Desktop/Echo Library.html"
git add index.html && git commit && git push       # Pages deploys in ~1 min
# verify: curl -s https://programs-ux.github.io/echo-library/ | shasum  ==  shasum index.html
```
This folder is NOT part of the LMS project in the parent directory — the LMS `Desktop/LMS`
sync rule does not apply here.

## Hard constraints

- **One file, no build, no framework, no dependencies** except PDF.js from cdnjs
  (`3.11.174`; worker fetched as a blob when opened via `file://`).
- **No API keys / no paid services / no backend.** The page is public; any key embedded
  would be stolen. Everything (TTS, summarization, recommendations) must be free,
  client-side, and degrade gracefully offline. Dictionary = `api.dictionaryapi.dev`,
  discovery = `openlibrary.org/search.json` (Google Books was dropped: shared anonymous
  quota 429s). Both fail silently when offline.
- All user data (books, marks, position) lives in IndexedDB per origin — the file://,
  localhost, and github.io copies each have separate libraries. Nothing is uploaded.
- Owner is non-technical: user-facing copy is warm plain English; errors are toasts
  with advice, never silent failures or jargon.

## Architecture (index.html, top to bottom)

- **CSS** — design system on custom props: `:root` (light) / `[data-theme="dark"]`.
  Accent `--accent` orange, serif reader (Georgia), highlight colors `--hl-yellow/green/blue/pink`
  (muted variants in dark). Overlays: `.sheet` (bottom sheet), `.modal`, `.notebook`,
  `#mini-bar`, `.backdrop`. All colors via vars — never hardcode.
- **HTML shell** — header (brand, 📊 stats, theme toggle), `#view` (SPA container),
  hidden file input, `#overlays`, `#mini-bar`, `#toast`.
- **JS sections, in order:** PDF.js setup → IndexedDB (`echo_library_v1`, store `books`) →
  utils (`$`, `escapeHtml`, `toast`, `splitSentences`) → import (`joinTextItems`,
  `migrateSplitting`, `importPDF`, `handleFiles`) → theme → stats → background playback →
  player state + TTS engine → views (stats, recommendations, studio, library, player) →
  marks (sheets, mini-bar, dictionary, notebook) → event wiring (one delegated capture
  click listener switching on `data-action`) → init.
- **Render pattern:** `render*()` sets `#view.innerHTML`; full re-render, no diffing.
  All dynamic text through `escapeHtml()`. Buttons carry `data-action` (+ `data-*` args).

## Data model

Book record (IndexedDB): `{ id, title, numPages, sentences: [[text, page], …], cover
(jpeg dataURL or null), pos (sentence idx), bookmarks: [{i, at}], notes: [{i, text, at}],
highlights: {i: color}, wordMarks: [{id, i, start, end, color, note}], splitVer, lastAt,
addedAt }`. The PDF itself is NOT stored — only extracted text + cover.

localStorage: `echo_theme`, `echo_rate`, `echo_voice`, `echo_stats`
(`{days: {YYYY-MM-DD: sec}, books: {id: {sec, title, done}}, words}` — local dates, not UTC).

**Marks reference sentence indexes.** Any change to sentence splitting must bump
`SPLIT_VER` and extend `migrateSplitting()` (rebuilds sentences from per-page joined text,
remaps bookmark/note/highlight indexes + `pos` by text-prefix matching). Runs in `openBook`.

## Text pipeline (the quality-critical path)

1. `joinTextItems(items)` — joins PDF.js text fragments by x/y position (space only on
   real gaps or line breaks; de-hyphenates `emo-`+`tional` across lines). Never
   `join(' ')` — that split words like "Dr." into "D r.".
2. `splitSentences(text)` — sentence split that protects decimals (`2.0`, `3.14`),
   abbreviations (Dr./Mr./U.S./e.g./i.e./initials) via `\u0001` placeholder
   (**explicit escape — never a literal control char in source**), then chunks >220 chars
   at commas/spaces (speech engines choke on long utterances).
   Bug history: "Emotional Intelligence 2.0" once read as "two … oh".

## TTS engine (Web Speech API)

- `voiceScore()` ranks voices: Premium > Enhanced > Natural/Neural > Siri > Google;
  novelty voices (Zarvox, Bells…) get −200 so "Auto — most natural" never picks them.
  Empty `echo_voice` = auto (`bestVoice()`); menu stars top 3.
- Prosody: default rate 0.9; `shapeUtterance` lifts pitch on `?`, energy on `!`, lowers
  headings; `gapAfter` inserts breathing pauses (400ms sentence / 800 heading / 700 page
  turn, scaled by rate). One utterance per sentence; chained in `onend`.
- Cancellation safety: `player.session` counter — every cancel/jump bumps it; stale
  utterance callbacks compare their captured session and bail. Same pattern in `studio`.
- Background/lock-screen: silent 10s looping WAV (generated in JS) keeps the audio session
  alive + powers Media Session (play/pause/skip handlers, book title + cover artwork);
  screen Wake Lock while playing (re-acquired on visibilitychange). iOS Safari still
  suspends TTS on hard lock — that's an Apple platform limit, not a bug.

## Feature map

- **Marks:** tap sentence → bottom sheet (highlight colors / listen from here / note /
  bookmark). Select text → `#mini-bar` (word/phrase highlight, note, 📖 dictionary for
  single words; definition saveable into the mark's note). Offsets computed by
  `textOffsetIn` walking text nodes, skipping `.mark-ind` emoji markers. 📓 Notebook
  panel lists everything, jump/edit/delete. Mini-bar has `mousedown` preventDefault so
  clicks don't collapse the selection.
- **Stats (📊):** time tracked from real utterance durations in `onend` (`addListenTime`,
  ignores >120s outliers); streak, 7-day bars, words heard, per-book time, finished flags.
- **Recommendations:** "✨ For you" = continue-listening (by `lastAt`) + unstarted books
  ranked by title-keyword overlap with listened books; "🔎 Because you're listening to…"
  = Open Library search seeded by most-listened title, filtered against library.
- **Studio (🎙️ in player):** `keyBeats(book, segs, per)` = extractive summarization
  (doc word-frequency scoring, segmented across the book's arc, headings detected).
  Podcast = scripted two-host dialogue (Maya/Leo, `pickHostVoices` picks two distinct
  voices, pitch 1.06/0.94) with transcript + player. Slides = title/sections/takeaways
  deck; in-app viewer (arrow keys), per-slide narration, `downloadSlides()` emits a
  standalone HTML deck (keyboard nav + print CSS).
- Import extras: drag-drop, dedup-safe, cover render races a 10s timeout (a wedged
  canvas must never block import), scanned-image PDFs get a friendly toast.

## Testing

- Globals are intentionally exposed (plain script, no modules) — drive everything via
  `preview_eval`: `window._echoImport(arrayBuffer, filename)`, `_echoRenderLibrary()`,
  `openBook(id)`, `player`, `studio`, `stats`, `addWordMark(...)`, `keyBeats(...)`.
- Test PDFs: `printf "text" > t.txt && fold -s -w 70 t.txt > f.txt && cupsfilter f.txt > t.pdf`
  (macOS built-in; `fold -s` matters — cupsfilter wraps mid-word otherwise, which fakes
  extraction bugs).
- Headless preview quirks: speech never actually finishes (`onend` doesn't fire → chaining
  and stats can't be observed — check `speechSynthesis.speaking` instead) and PDF.js canvas
  render may hang (hence the cover timeout). Both work in real browsers.
- Verify checklist per change: no console errors, light+dark, mobile (375px) + desktop,
  reload persistence (IndexedDB), and live-site shasum matches local after push.

## Known traps

- `stopPlaybackAndLeave()` nulls `player.book` — capture the reference first
  (see `openStudio`). Leaving any view goes through `stopSpeechIfLeavingPlayer()`
  which also resets `studio`.
- `renderReaderPage` re-renders on page change only (`player.renderedPage`);
  `refreshReader()` = re-render + `updatePlayerUI()` after any mark change.
- Quiz-free zone: `.sent` click = action sheet; "listen from here" (old tap-to-jump) is
  inside the sheet. Clicks during active text selection must be ignored (`sel.isCollapsed`).
- GitHub Pages deploy lags ~40–90s; always hash-compare rather than assume.
- The owner's phone workflow: Desktop file for personal use, link for sharing — remind
  them libraries don't sync between the two (separate origins).
