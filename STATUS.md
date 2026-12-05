# Drazlix status

Last updated: **2026-12-04, America/Los_Angeles**. Start here, then read the append-only [Record Register](RECORD_REGISTER.md). Contributor rules are in [AGENTS.md](AGENTS.md).

## Current state

**All 12 areas have local tools and optional integration contracts; full Canva parity is not complete.** The hosted Site is owner-private; GitHub source is public. Native local workflows work without accounts. External AI, remote teams, publishing, paid stock, billing and enterprise identity require separately deployed/configured services; they are not automatically live because the UI exists.

The 0.15.0 creative workflows build is implemented locally. Final focused platform verification passed; GitHub push and private publication are blocked by a renewed connector transport failure. See [WORKFLOW-PLATFORM.md](WORKFLOW-PLATFORM.md) for delivered local capabilities and exact remaining engineering/external dependencies. The connector outage from R018 has recovered; version history confirmed the interrupted 0.14.0 deployment was not saved. This build includes those changes and will publish them together. The old deployment IDs below remain historical until new publication is verified.

- Canonical source: https://github.com/rankint360/Drazlix-Canva (`main`).
- Private app: https://drazlix-creative-studio.mah-malik-0485.chatgpt.site .
- Last published application source: `84d35396c81ce9d98fac943ac1f79a3f325600e2`.
- Last successful deployment: `appgdep_6b12efacd9508191a09c32abef87a758`.
- Saved version: `appgprj_6b10fa5695448191b492439fc7a8cea5~appgver_1a67dad412888191965fcc881d56c8b3`.
- Stack: static vanilla HTML/JS, SVG/Canvas, Web Audio, workers, IndexedDB and offline visual workspace; optional Node reference services. No managed account/backend is deployed.

## Local completion build

The prior 0.13.0 local-completion build passed 27 suites. The new default runner has 28; final 0.14.0 results follow. See [LOCAL-COMPLETION.md](LOCAL-COMPLETION.md) for delivered workflows, exact format/resource limits and the separate engineering/external-configuration backlog. Shared accounts/forms/audience workflows run with npm start, without API keys. Browser-only imports/data/video/recording work independently of external providers. The hosted static Site cannot run the bundled Node service by itself.

## What works and what remains

| Set / entry point | Implemented and covered | Remaining / practical limits |
| --- | --- | --- |
| 1 — [Design Studio](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/studio.html) | 21 formats, 120 templates, editable pages/layers/history, uploads/drawing/collages/mockups, palettes/fonts, QR/signature/name/chart tools, local storage and PNG/SVG/JSON/ZIP/print exports | Generic flattened DeviceCMYK export added; no ICC press qualification or ordering |
| 2 — [Photo](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/photo.html) | Geometry/circle crop, brightness/color/effects, masks/backgrounds, repair, overlays/frames, SVG sanitization/geometric tracing, session and Studio round trip | Local masking/repair/resampling are approximate; semantic fill/removal/restoration/headshots require a qualified service |
| 3 — [Typography and assets](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/studio.html?creative=type) | Curved/warped/extruded/animated text, seven grids, 66 vector assets, 17 credited media items, GIF/Lottie/media playback and WebM | Small media catalog, restricted Lottie, bounded motion export; source-video sound omitted from Studio motion mix |
| 4 — [AI workspace](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/studio.html?ai=design) | Local layout/layer/grab/brand/style/decorate/chart/activity/notes recipes, proportional resize, 16-operation typed service adapter; cancellation and preview/apply | Local recipes are not semantic AI; no live model or GLB editor. Live image/video/3D/audio/voice/brand-from-URL/PDF require services |
| 4 Code completion — [Interactive builder](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/code.html) | Calculator, quiz, flashcards, poll, timer and checklist; safe typed specs, sandboxed preview, HTML export and connected operation | Six bounded types; no arbitrary executable model code or shared survey backend |
| 5 — [Video/audio](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/video.html) | Sequential or independent overlapping eight-track clips, trim/split/reorder/speed/transforms/effects/motion, titles/captions, audio mix/EQ/Beat Sync, device recording, actual WebM/GIF/WAV/PNG/project export; 14 adapter operations | Bounded browser multitrack rendering; no neural audio/video processing; transcription/dubbing/reels need providers; native MP4 depends on runtime codec support |
| 6 — [Slides, documents, whiteboards](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/space.html) | 11 templates, typed mixed blocks, notes/transitions/presenter, accessibility metadata/checker and HTML/SVG semantics, editable PPTX with charts/workbook/notes, HTML/PDF/PNG/SVG/JSON/ZIP, revision-based local/remote collaboration, offline queues/conflict recovery | Bounded canvas and field merge rather than text CRDT; Hub shared forms, talking recordings and live audience sessions added; supported PPTX/PSD/PDF-compatible AI import; no lossless Office fidelity/general word-processor pagination/managed remote account |
| 7 — [Writing, translation and data](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/words.html) | Text revisions/local recipes, 32-sheet XLSX/CSV with paged 10,000-row × 100-column sheets, cross-sheet formulas, basic style round trips, grouped pivot summaries, filters/conditional highlights, refreshable local-file/form connections, A1 formulas/cycle errors, statistics/charts, structured text translation handoffs, consent and 14 adapter operations | Limited local grammar; no live language model, full Excel formatting/legacy XLS or Excel PivotTable parity or reconstructed translated image/PDF/video |
| 8 — [Brand Studio](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/brand.html) | Kits/logos/colors/system fonts/imagery/guidelines, controlled templates/designs/locks, assigned independent reviews/release checks, role-authenticated durable service and AI adapter | Managed Hub revisions/assigned editors/policies added; Brand-local preview roles unverified; deploy the separate service for real team controls; no custom font hosting, notifications or cross-editor DRM |
| 9 — [Team and publishing](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/team.html) | Local/SSE editing/cursors, ACL/comments/mentions/tasks/history/templates/conflicts/queues, timezone planner/ICS, local multipage sites/navigation/request counts, website/email/print proofs and publishing adapters | Deploy team service; planner is not automatic delivery. No email sender, live social/hosting/print payment/fulfillment configured |
| 10 — [PDF and files](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/files.html) | PDF overlays/page organization/Unicode/forms, visual signatures, qpdf compression/AES-256 protection/password import, explicit flattening, workfiles, design/DOCX/PPTX/image bridges, native media conversions and six adapter operations | Approximate reconstruction, not native PDF text replacement/redaction. Visual marks are not certificate signatures; XFA/form-reorder restrictions. OCR/complex Office/additional codecs require services |
| 11 — [Apps marketplace](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/apps.html) | Search/install/local creative apps, reviewed declarative extensions, consented YouTube embeds, raster preview/download/Space handoff, member-scoped Drive/Photos/Slack/Teams/OpenAI/Imagen gateway | No live account/OAuth refresh qualification, YouTube metadata/downloading, store billing/review backend; first 100 images, not general Drive document import |
| 12 — [Plans and organization](https://drazlix-creative-studio.mah-malik-0485.chatgpt.site/organization.html) | Local plan preview, 24 original content items/size packs/collections; optional server roles/suspension/seats/CAS/independent approvals/audit, Enterprise gateway policies and durable monthly AI limits | Local preview is not paid entitlement. Deploy single-writer org service; local Hub member lifecycle added; billing/SSO/SCIM/MFA/domain verification/stock licensing/invitations/unified older-service identity are pending |

## Review fixes

- Normalize fractional/invalid Studio style/format links and wait for restored drafts before QR/mockup deep links.
- Honor explicit Space `project` links while preserving the older `id` alias.
- Reject canceled/late creative and photo adapter results; preserve newer photo edits. Bound streamed creative/organization responses.
- Isolate concurrent gateway connections, preserve request IDs when retrying an unchanged uncertain action, reject wrong extension output types, and show connection errors inside the modal while clearing token fields.
- Protect existing administrator roles with the documented owner-only check; retain independent approvals, revision conflicts, quota accounting and last-owner safeguards.
- Handle malformed/clean preview routes, file stream errors, HEAD/methods/MIME/UTF-8; remove unsupported YouTube metadata claims.
- Reconcile stale documentation instead of treating the earlier 20-suite/set-10 summary as current.

## Verification

All **28 suites passed in a combined Edge regression**, including the new engineering suite. Focused native, service, navigation/mobile and offline synchronization reruns passed. Coverage includes a 200,000-cell workbook boundary, cross-sheet/lazy formulas, actual XLSX style round trips, accessibility metadata/contrast/reading order/data-table semantics, all nine native managed load/save paths, backend ACL/CAS/history/export and read-only/revoked browser controls. Syntax/JSON and handoff links passed; npm audit found zero vulnerabilities. Inspected accessibility, managed-project and mobile screens. Fixtures use local users/media and simulated provider contracts; no live model, message, billing or external identity account was used. No full browser/device, Office fidelity or WCAG certification is claimed.

Run `npm run check` and `node tests/run.cjs`; set `DRAZLIX_BROWSER_CHANNEL=msedge` when using installed Edge. QA artifacts remain ignored. Suite mapping and findings: [REVIEW.md](REVIEW.md). Native PDF encryption/render checks from R012 remain historical evidence; this review does not claim a new live OCR/certificate qualification.

## Canva comparison

The 2026-12-04 source-linked comparison is in [CANVA-GAPS.md](CANVA-GAPS.md): 33 grouped gaps classified as missing, partial or needing a live connection. Newly identified gaps include data-driven Bulk Create/Autofill, synchronized brand components, custom fonts, accessibility authoring, Canva Grow-style ad operations, AI agent workflows, public SDK/API/MCP support, unified asset folders/trash and creator submissions. Existing partial editors and unconfigured services are recorded separately. This historical research baseline is supplemented by [LOCAL-COMPLETION.md](LOCAL-COMPLETION.md); its partial capabilities have advanced in this build. Remaining gap IDs are not automatically complete.

## Remaining priorities

1. Deploy the bundled workspace or optional HTTPS services with backups and TLS; configure one approved creative provider with credentials, budget and a real image/edit round trip.
2. Unify organization identity/ACL/quotas across legacy creative/photo/writing/Brand/Team/Space services. Current organization controls apply only to the bound Apps gateway; local tools and exported copies are independent.
3. Add production billing/plan provisioning, OAuth refresh, durable publishing assets/receipts and distributed storage. The organization JSON store supports one service writer.
4. Qualify licensed stock, complex Office/OCR/certificate services and additional codecs; add adaptive layouts, deeper multitrack controls, GLB viewing and marketplace submission/review as separately scoped work.
5. Broaden accessibility, browser/device/input/performance testing and resolve legacy Dazlix naming through a compatible migration.

No unattended synchronization or live provider is configured. Every session must update these records, push intended work and verify the remote SHA, per [AGENTS.md](AGENTS.md).

Detailed implementation notes: [photo](dist/PHOTO-README.txt), [typography/assets](CREATIVE-TOOLS.md), [AI](AI-TOOLS.md), [video/Code](VIDEO-TOOLS.md), [Space](SPACE-TOOLS.md), [writing/data](WRITING-DATA-TOOLS.md), [brand](BRAND-TOOLS.md), [team/publishing](COLLABORATION-PUBLISHING.md), [files](FILE-UTILITIES.md), [apps](APPS-INTEGRATIONS.md), [organization](ORGANIZATION.md).


## 0.14.0 build result

Spreadsheet scale/workbook/style/pivot tools, Space accessibility authoring/export semantics and common managed-project permissions/revisions/history/session controls are implemented. All 28 suites passed. GitHub build and progress records are pushed. Private publication and the final outage-note push are pending connector recovery. Remaining engineering and external configuration are distinct in LOCAL-ENGINEERING.md. Native local copies are independent; older remote services retain separate identities.


## Publication recovery handoff

The new Site source `47bdd60bb5430198451c151282284617124c1a2b` was pushed and packaged at `C:/Users/JV/Documents/Codex/2026-12-02/li/outputs/Drazlix-Local-Engineering-deploy.tar.gz`. All 178 browser assets match that source. The save-and-private-deploy call returned a transport error; no version or deployment ID was received. Repeated version-list checks and a GitHub connector read failed at https://chatgpt.com/backend-api/ps/mcp. Native Git confirms remote main is `17be56bd8c2e5da1af89efa16d1df0da80f4912e`; a noninteractive native push fallback could not obtain credentials through Windows Credential Manager. No private publication success is claimed.

When connectors recover, list the existing Site versions first and match source `47bdd60bb5430198451c151282284617124c1a2b` before retrying any save. Resume an existing saved version/deployment when present; otherwise use the retained unchanged archive and source. Preserve owner-only access. Then push these final local STATUS/Record Register notes and verify GitHub HEAD. The tested application and initial R018 progress/verification records are already on GitHub; these final recovery notes remain local pending synchronization.


## 0.15.0 active build

Implemented local Bulk Create, synchronized Space components, custom-font management/embedding, campaign drafts/imported analytics/packages, persistent context/public-page research/scheduled template filling, scoped APIs/MCP/Space SDK, shared asset folders/discovery/trash and independently reviewed workspace creator distribution. Accessibility authoring and its API audit are included with their existing Space/HTML/SVG limits. Focused new/native/server/navigation checks passed; a combined 29-suite run was started but its final result was unavailable. A clean complete rerun and publication remain pending. See WORKFLOW-PLATFORM.md before treating external launch, AI or payout operations as complete.


## Current handoff blocker

The 0.15.0 files and records are local and unpushed: GitHub create_tree failed twice at the connector HTTP transport endpoint. The last verified remote main remains 17be56bd8c2e5da1af89efa16d1df0da80f4912e until fetched again. Final platform-qa passed; focused native/offline/navigation checks passed; syntax/audit checks passed. Do not claim a complete combined 29-suite result or new deployment. WORKFLOW-PLATFORM.md records the implemented capabilities and pending external/engineering work. Resume full verification, remote inspection/push and owner-private Site publication when transport recovers.


## Latest synchronization retry

GitHub connectivity recovered on the latest retry. The 0.15.0 implementation and current records are being synchronized; verify the final remote commit from the session handoff. The private Site publication and confirmed combined 29-suite result remain pending; this push does not claim either.
