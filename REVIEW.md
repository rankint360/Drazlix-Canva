# Review of all 12 tool sets — 2026-12-04

Scope: inspect the implementation and handoff, run the existing 24 suites, review routes/mobile navigation and service boundaries, reproduce defects, fix them, add regression coverage, update records, synchronize GitHub and publish the existing private Site. No live account setup, external messages, purchases or paid model requests were exercised.

## Review coverage

| Set | Verified workflows | Boundary / remaining work |
| --- | --- | --- |
| 1 — design | Templates/pages/layers, dragging/history, uploads/drawing/collages, QR/chart/name/signature/palette/font/mockup tools, local drafts and exports | RGB/mockup previews; no CMYK/prepress or fulfillment |
| 2 — photos | Pixel adjustments, geometry, masks/backgrounds, overlays, SVG sanitization/tracing, editable sessions, Studio handoff and export; cancellation and newer-photo preservation | Local masking/repair/resampling are approximate; semantic editing needs a qualified image service |
| 3 — type/assets | Curved/warped/extruded lettering, six text animations, grids/decorative assets, GIF/Lottie/media playback, mixed audio and actual WebM export | Small credited media library, restricted Lottie support, bounded motion duration/resolution |
| 4 — AI + Code | Local recipes, layer separation/grab, brand/style/decorations, chart/activity/notes; 16 creative adapter fixtures; six sandboxed interactive recipes | Local recipes are not semantic models; arbitrary generated code is deliberately unsupported; live model qualification remains |
| 5 — video/audio | Timeline trim/split/reorder, speed/transforms/effects, motion, captions, Web Audio/Beat Sync, synthetic device recording, playable WebM/GIF/WAV and 14 adapter fixtures | Sequential composition; neural audio/video processing, transcription/dubbing and additional codecs require providers; native MP4 remains capability-dependent |
| 6 — Space | Slides/docs/boards, typed mixed blocks, notes/presenter/audience, PPTX/workbook/HTML/PNG/PDF export, local/remote merging, durable reference rooms, offline queue/recovery; explicit project links | Field/revision merge rather than text CRDT; no Office import/general word processing or managed survey service |
| 7 — writing/data | Revision recipes, CSV/formula parser/errors, statistics/charts, structured translation handoff, 14 service fixtures, cancellation/consent | No live language model or reconstructed translated media; no XLSX/multiple sheets/pivots |
| 8 — brand | Kits/assets/guidelines, locked templates/designs, assigned multi-approver reviews, release validation, durable role service, AI fixture/cancellation | Separate optional service/identity; no cross-editor DRM/custom font hosting or live brand generation |
| 9 — team/publish | Local/SSE editing/cursors, ACL/private listings/revocation, comments/tasks/mentions/history/conflicts, timezone planner/ICS, website/email/print exports and publishing fixtures | Planner is not live delivery; no hosted customer websites/email sending/print purchasing without providers |
| 10 — files | PDF overlays/organization/signature marks, Unicode/forms, qpdf protection/compression/flattening, workfiles, design/DOCX/PPTX/image bridges, native WebM and six conversion fixtures | Approximate reconstruction; visual signatures are not certificates; OCR/complex Office/layout/additional codecs require services |
| 11 — apps | Catalog search/install, local tool launching, consented YouTube embeds, image-to-Space handoff, manifest validation, gateway auth/CORS, six provider request formats | No live accounts or OAuth refresh; first-100 image imports, declarative extensions only; no YouTube metadata API or store billing/submission service |
| 12 — organization | Plan/content preview, size packs, collections, server RBAC/CAS/revocation/tenant binding, independent approvals, policies, audit and durable usage limits before provider calls | Single-writer optional service; no live billing/SSO/SCIM/MFA/stock licensing, new-user provisioning UI or unified identity across older services |

Existing per-suite tests exercise native browser behavior and actual local reference services. External provider responses are fixtures, not evidence of provider certification or a functioning live account. The review does not establish compatibility with every browser, codec, PDF, font, language or enterprise identity provider.

## Defects fixed

| Issue | Reproduction / result | Fix |
| --- | --- | --- |
| Studio crashes on fractional template style | `?format=social&style=1.5` selected an undefined palette | Normalize variants to finite integers before indexing; unknown format links retain a valid template panel |
| Deep-linked tools open before draft initialization | Mockup could render the initial default design instead of the restored draft | Expose Studio's readiness promise and wait before QR/mockup launching |
| Explicit Space project links ignored | `?project=A` opened last active project B | Accept `project` plus the older `id` alias; test uses two saved projects with conflicting active selection |
| Cancellation could accept a late creative result | A custom adapter ignored its abort signal and returned success | Race generation against cancellation, reject late results and invalidate old connections; bound streamed creative responses |
| Photo disconnect/new edits could be overwritten | A delayed image result arrived after disconnect or after a newer source/edit | Abort/race photo requests, expose a cancel button, reject disconnected results and compare source/edit revisions before applying |
| Concurrent gateway connections interfere | First connection failure disconnected the already successful second connection | Scope connection cleanup by epoch |
| Repeated uncertain paid/send request got a fresh ID | Retry after a gateway error used a second UUID | Reuse the ID for an unchanged action until a validated response; block concurrent workflow requests and discard stale image previews |
| Extension declared output not enforced | Text-only manifest could return an image | Validate output against its declared type before display |
| Gateway connection errors hidden behind modal | Only page-level status changed, leaving the dialog unexplained | Show the error inside the dialog and clear credential fields after failed attempts |
| Existing admin role could be changed by an admin | Admin demoted an existing admin despite owner-only privileged-role policy | Check both the current and requested privileged roles server-side |
| Organization failures lacked useful feedback | A specific validation failure became a generic refusal | Display bounded server error text safely; stream-limit organization responses |
| Preview path could throw / clean URLs differed from hosting | NUL-encoded URL caused an unchecked filesystem error; `/apps` returned 404 | Reject malformed paths, support clean `.html` aliases, handle file stream errors/HEAD/methods and set MIME/UTF-8 correctly |
| YouTube card overclaimed metadata lookup | Catalog advertised details although only embedding existed | Match description/permissions to the implemented consented embed |
| Handoff summaries contradicted latest builds | README/STATUS still described 20 suites and set 10 | Consolidate current all-12 coverage and remaining-work inventory; historical receipts stay in the append-only Register |

## Regression evidence

`tests/review-qa.cjs` adds malformed/clean route checks, finite style handling, explicit-project loading, adapter-ignore-abort cases, newer-photo preservation, concurrent gateway isolation, visible connection errors, uncertain-request ID reuse, and a navigation/mobile sweep across all suite pages. `org-service-qa.cjs` now checks administrator-to-administrator demotion denial. The original 24 suites remain in the default runner, with review coverage as suite 25. A combined run exposed an immediate quiz-scoring assertion race; diagnostic output showed the correct score, and that test now waits with a bounded timeout for the actual expected frame text rather than reading immediately after a click.

Run with `DRAZLIX_BROWSER_CHANNEL=msedge` where installed: `node tests/run.cjs`. Screenshots, fixture data and JSON link reports remain in ignored `tests/artifacts/`.

## Prioritized remaining work

1. Deploy and operate the optional services with real identity/account lifecycle, managed secrets, HTTPS and backups. Configure one approved creative provider and qualify real end-to-end output with an agreed budget. The static Site alone cannot supply accounts, AI, scheduled publishing or print fulfillment.
2. Unify organization membership/ACL and quotas across Brand, Team, Space and legacy generation services. Current organization policy applies only to its bound Apps gateway; local tools and exported copies remain independent.
3. Implement production billing/entitlement provisioning, OAuth refresh, durable publishing receipts/assets and distributed storage where needed. Current org JSON state has one writer; Apps receipts are process-local except durable organization generation reservations.
4. Add licensed stock providers, marketplace submission/review, broader asset pagination/formats, live OCR/certificate signing/Office fidelity, multitrack media/extra codecs and more adaptive layouts as separately scoped work.
5. Broaden accessibility, browser/device/input-format and performance qualification beyond the current Chromium/Edge fixtures. Resolve the legacy Dazlix/Drazlix naming through a deliberate migration.

Verification result: all 25 suites passed. The final combined attempt passed all original 24 suites, then the added review suite exposed an early connection-dialog readiness check. Its setup now waits for the visible connected state; the targeted review rerun passed on unchanged application code. Focused AI/provider/photo runs, syntax/JSON/handoff/link/encoding/credential-pattern checks and zero-vulnerability npm audit passed. Connection-error screenshot inspected. Exact GitHub/private publication receipts are recorded under R015 in RECORD_REGISTER.md and in STATUS.md.
