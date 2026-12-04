# Writing, translation and data tools (set 7)

Open `/words.html`. The workspace is browser-local, uses IndexedDB `drazlix-words` (`drafts`, key `active`), and exports `drazlix-words-1` JSON. Original translation source files are session-only; translated segments persist. Reimport the original after reload to export a translated editable source. No account/cloud sync, managed provider or service key is provisioned.

## Built

- Writing: draft editor, counts/read time, browser spellcheck, limited repeated-word/space/typo checks, local typo cleanup, extractive three-sentence summary, outline/caption/hashtag/description/username/script recipes. Preview/edit/apply, Undo/Redo (40 revisions), TXT/project export, persistent local draft, visual-document handoff.
- Connected writing: draft, summarize, rewrite, paraphrase, proofreading/grammar, caption, hashtag, description, username and script actions. Local recipes are not generative AI. Semantic rewriting, paraphrasing, tone-aware prose and complete grammar checks require a provider.
- Translation review: side-by-side source/target edits, language choice, provider translation with exact segment-id matching, TXT export. Imports TXT, SRT, Studio schema-1 JSON, Space `drazlix-space-1` JSON and `drazlix-video-1` JSON. Re-export changes supported text fields only; it retains original geometry/assets/timings. Speaker notes and interactive widget internals are intentionally excluded. Space fields include page titles/captions, text/sticky blocks, section title/body/items, chart labels and table cells. Studio text objects and video captions/overlays are supported. Review wrapping in the original editor; no automatic layout fitting is claimed.
- Image/PDF/video: explicit connected-extraction consent, reviewable extracted text, translation and text export. No local OCR, speech recognition, PDF reconstruction, image text replacement, video rendering or dubbing. Extraction returns text segments, not spatial/timed OCR metadata. To retain video subtitle timing, import SRT or editable video JSON.
- Sheets: single grid, cell/formula bar, keyboard selection/editing, rows/columns, value sorting (first row stays header), quoted CSV import/export, evaluated-values CSV with spreadsheet-injection escaping, opt-in raw-formula CSV, project persistence and history. No XLSX import/export, multiple sheets, shared spreadsheet backend, cell styling/format engine, pivot tables or full Excel compatibility.
- Formula engine: A1–Z200, numeric constants, parentheses, arithmetic `+ - * / ^`, ranges as function arguments, SUM/AVERAGE/MIN/MAX/COUNT/ROUND/ABS. Case-insensitive, bounded recursion/calculation, cycles and errors shown in cells. No eval, arbitrary code, external links, string formulas or network functions. References remain literal A1 after sorting. Function ranges ignore text/blanks for numeric aggregates; direct arithmetic with text is a value error. Local function/range builder; connected natural-language formula preview validated before apply.
- Insights/charts: numeric count, missing/error count, sum/mean/min/max per column, local bar/line SVG and real PNG exports, JSON summary, editable chart handoff to Space. Header excluded; total rows are included, not inferred. Charts use first 30 numeric rows; Space handoff uses first 20 (at least two), labels truncated to 80 characters and Space's ±1e12 bounds. AI insights receive the evaluated grid/question and return advisory plain text, never executable analysis code.

## Limits and safety

200 rows × 26 columns; 4,000 characters/cell; 100,000 draft characters; 1,000 translation segments × 10,000 characters; JSON draft ≤3 MB; editable translation source ≤3 MB; CSV ≤2 MB; media source ≤10 MB. Structured imports reject prototype keys, duplicate segment ids and excessive complexity. All displayed text is escaped. Chart SVG is app-generated. Media originals and credentials are not placed in the persisted workspace. Large embedded-media project JSON can exceed the translation source limit; use plain text/subtitles instead.

Connected adapter contract: [dist/words-service-contract.txt](dist/words-service-contract.txt). HTTPS (loopback HTTP for development), discovery, session-only bearer token, 3-minute cancellation, bounded streamed responses (2 MB), typed result checks, preview/apply and stale-workspace guard. Server must handle provider credentials, authorization, CORS, file inspection, quotas, timeouts and any provider-specific conversion. The client does not fetch arbitrary source URLs.

## Verification

`words-qa.cjs` verifies local writing/history, formula arithmetic/ranges/cycles/errors, CSV quoting/export, numeric summaries, SVG/real PNG, SRT timing, Space layout preservation, project reload/import, document/chart handoff and mobile overflow. `words-service-qa.cjs` uses a local authenticated HTTP fixture to exercise all 14 operations through the UI, extraction consent, result validation, cancellation, stale response rejection and credential clearing. Fixtures are not evidence of live model quality, OCR accuracy, translation accuracy or semantic statistical interpretation.

## Remains

Connect and qualify a real server/model for writing, grammar, multilingual translation, media extraction, insights and formulas. Reconstructed translated PDF/image/video output, OCR layout/timing metadata, managed cloud projects, spreadsheet collaboration, XLSX/multisheet support and advanced analysis remain unbuilt. Original provider-dependent features from sets 2–5 also remain unconfigured. No background synchronization is scheduled.


## 2026-12-04 — 0.14.0 follow-up

The earlier CSV-only/200×26 bounds above describe the initial build. Current local workbooks support up to 32 sheets, 10,000 rows × 100 columns per sheet, 200,000 stored cells per workbook, paged rendering, cross-sheet/lazy formulas, workbook management, basic style/date XLSX round trips, TSV paste and grouped pivot summaries. Shared response refresh is paged at 1,000 responses. Supported limits and remaining compatibility work are in [LOCAL-ENGINEERING.md](LOCAL-ENGINEERING.md).
