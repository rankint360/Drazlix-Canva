# Drazlix contributor and agent instructions

## Start each session

1. Read `README.md`, `STATUS.md`, and the latest entries in `RECORD_REGISTER.md`.
2. Inspect `git status`, current branch, remotes and recent commits. Fetch the canonical GitHub repository before editing. Preserve uncommitted user work and remote commits.
3. Confirm the requested scope. The next-build list is a proposed roadmap, not authorization for unrelated work, paid API use, sharing changes or destructive actions.

## Standing owner instruction: document and push every session

The owner explicitly requested: “Push each build and updates to this repo after each session.” The canonical repository is `https://github.com/rankint360/Drazlix-Canva`.

- After every build, fix or documentation session, append a dated entry to `RECORD_REGISTER.md` with request, concrete changes/files, verification, limitations, remaining work, and GitHub/deployment outcome.
- Update `STATUS.md` to reflect what actually works, what requires a provider, active work, and the next suggested steps. Distinguish tested behavior from intentions.
- Commit all intended project changes and these records, then push to the canonical repository without asking again for routine authorized synchronization. Respect branch protection; use a feature branch/PR if required and report that location.
- Before pushing, inspect the diff and ensure it contains no credentials, private user uploads, browser databases, temporary packages or generated QA output. Retain required source assets and license notices.
- Never force-push, rewrite published history, discard unrelated work, or change repository/Site visibility without explicit authorization.
- Verify the pushed branch SHA against local HEAD. Record blockers accurately if authentication, permissions, networking or branch policy prevents a push; never claim it succeeded.
- Instructions do not create an unattended background sync. A future agent must read and follow them; no scheduled automation is configured.

## Implementation and validation

- `dist/` is the deployable app and source. Preserve existing visual branding and browser-local behavior unless the owner requests changes.
- Do not present local recipes, color separation, resampling or nearby-pixel patches as generative/semantic AI. Live generation needs a connected server; keys belong on that server. Optional endpoint tokens remain session-only.
- Preserve schema-1 JSON import/export, local drafts, existing object types and Studio ↔ Photo handoff. Validate generated/imported content before applying it. Do not evaluate provider-supplied HTML or JavaScript.
- Run `npm run check` and the browser suites affected by a code change. `npm test` runs all current suites with a local server. Documentation-only changes need link/path and diff checks, not an unnecessary full browser rerun.
- Keep test output in `tests/artifacts/` (ignored). Add reusable tests when meaningful; do not commit user media or environment-specific credentials.

## Visual workspace and synchronization

- `drazlix-space-1` documents are separate from older Studio/video schemas. Preserve typed blocks, notes, chart data, reusable blocks, local project ids, and offline outbox baselines/revisions.
- `space-sw.js` caches static workspace/presenter assets only. Never cache authenticated room requests, tokens or user project data there. Retain offline reload and queue-recovery tests when changing these files.
- Remote collaboration is optional and not preconfigured on the hosted Site. `scripts/collaboration-server.cjs` is the reference service; `.local-sync` contains user room data and must remain ignored. Tokens come from the environment/page session, never source or exported links.
- Conflicts must preserve a recoverable copy. Do not replace the merge/outbox logic with silent last-writer overwrites. This is revision-based collaboration, not a character-level CRDT.
- Standalone HTML omits speaker notes by default; keep inclusion explicit. PPTX/editable project exports contain notes. Embedded exported forms remain viewer-session interactions. Hub shared Forms and live audience sessions use the bundled /local backend; never imply that static hosting runs it.

## Hosting

- GitHub is the canonical source handoff. Sites maintains a separate publication source and deployment workflow. Preserve both histories; do not replace one with an unrelated repository.
- Read the available Sites skill before hosted application edits. Reuse project `appgprj_6b10fa5695448191b492439fc7a8cea5` from `.openai/hosting.json`; never create a replacement Site for this project.
- Current Site is owner-private. Public GitHub source does not authorize public hosting.
- Publish hosted app changes through the Sites workflow when authorized by the task and skill, then record the exact source SHA, deployment/version identifiers and URL. Documentation-only GitHub work does not require redeploying unchanged app assets.
- Never persist or expose source-write credentials. If temporary remotes are removed by a publishing helper, re-add the token-free GitHub remote and verify it before session-end push.

## Writing and data workspace

- Keep local recipes distinct from live model generation. `words-service.js` stores credentials in memory only; do not persist tokens or media originals in `drazlix-words`.
- The bounded formula parser must never use eval, Function, network functions or executable provider code. Preserve cycle/reference/error handling and CSV export escaping. Raw formula CSV is explicitly requested separately.
- Translation applies validated text segments to captured source paths. Preserve geometry/assets/timings and exact ids; do not claim image/PDF/video reconstruction when returning extracted/translated text. Original source provenance is session-only; reimport is required after reload for structured export.
- Retain preview/apply, cancellation and stale-result protection; run both words suites after modifying these workflows.

## Brand Studio

- `drazlix-brand-1` local and remote libraries stay separate. Never import local approval logs as authenticated team approvals; `.brand-team` is ignored user data.
- Keep role/identity checks in the server; never trust a browser-provided actor/status/audit field. Authors cannot self-approve; decisions belong to assigned reviewers and the current design/kit/template versions. Edits and upstream version changes reset review.
- Preserve locked block and underlying asset equality, palette/font/image/logo checks, typed generation, preview/cancellation/stale protection and server revision checks at release. Exported copies outside Brand Studio are not DRM protected.
- Session member/provider tokens must never enter IndexedDB, exports, URLs or tracked member configuration. Run both brand suites when changing these flows. No managed team backend/SSO or live brand-design provider is preconfigured.

## Team collaboration and publishing

- `team.html` uses a separate per-project ACL/SSE service. Keep its identity/token mapping, private listings, historical reads, presence and stream revocation checks server-side. Object keys must use own-property checks for ACL lookups; inherited names cannot grant access. Local role switching is unverified simulation.
- Serialize document saves and use revisions; keep three-way merge, inverse Undo, recoverable conflicts and service/member/project-scoped outbox. Reauthenticate before restoring queued remote edits. Never persist tokens in drafts, receipts, query links or exports. `.team-space` is ignored user data.
- Preserve content snapshots and restore-as-new-revision without rolling back sharing/comments/planner. Clear active private content/previews after revoked access; prior authorized downloaded copies are not remotely revocable.
- Calendar planning is not automatic delivery. Keep publishing/hosting/print actions explicit, provider idempotency and accepted-job receipts distinct from delivery/order completion. Hosting defaults private and requires a matching audience receipt. No email-send operation or paid order is authorized merely by generating a design/proof.
- Do not add unattended social posting or change Site visibility without explicit scope. Remote team/hosting/social/print services are not preconfigured; retain both team suites for these changes.

## File Studio and PDF utilities

- Preserve original documents. PDF overlays are not native text replacement/redaction, visual signatures are not certificate signatures, and reconstructed text/DOCX are approximate. Keep these distinctions in UI and records.
- Retain canonical AcroForms for unchanged single-source native exports. Refuse form page reorganization unless raster flattening is explicitly chosen; never silently create orphaned form widgets. XFA requires a specialized service.
- Local password protection/decryption uses qpdf WebAssembly. Never persist/log opening passwords or automatically send them to adapters. Worker jobs are bounded/cancellable; plaintext workfiles include document/signature data and must remain an explicit export.
- Service results are typed, size/magic checked and reviewed; never evaluate remote extension scripts/macros. Tokens remain session-only. Preserve explicit file-upload consent, cancellation and output-type checks.
- Vendored PDF resources/worker/WASM/fonts/notices are deployable source; keep the precise PDF ZIP ignore exception. Use npm run vendor:files from pinned dependencies when updating assets and retain licenses. Run both files suites and inspect rendered PDF outputs after meaningful PDF changes.


## Apps Marketplace

- Keep extension manifests declarative, typed and non-executable. Require reinstallation after a manifest change. Never forward a gateway member token to a different extension endpoint. Tokens are session-only.
- Provider secrets and channel authorization belong on the member-scoped gateway, never in static source. Keep explicit send/generate consent, request IDs, fixed provider URLs and selected-only Photos imports. Receipts are process-local; do not claim durable delivery or safe retries across restart.
- Run both apps suites when modifying marketplace/gateway flows. Real messages and paid generation require explicit authorization; fixtures are the development default. See APPS-INTEGRATIONS.md for remaining production work.


## Premium and organizations

- Local plan preview is not authenticated access or billing. Do not claim SSO/SCIM/MFA/stock licensing without implementation and qualification. Static original recipes are not DRM. Keep earlier local tools available.
- Organization identities/roles/plan/usage are server-owned. Protect independent approvals, last active owner, suspended access and CAS revisions. Run one org service writer per store; do not share its JSON directory across processes. Ignore .org-space user data.
- Bound Apps gateway must fail closed on organization checks and reserve usage before provider egress. Count uncertain provider outcomes; never automatically retry a reserved request across restart. Browser member tokens cannot call gateway-only routes; never expose orgToken in browser discovery or logs. Policies apply only to the bound gateway, not other services.
- Run both org and apps suites when changing entitlements/gateway binding; document remaining identity/billing/provisioning work in ORGANIZATION.md and STATUS.md.


## Common local workspace

- `scripts/local-service.cjs` holds local credentials, shared projects, Forms, audience rooms and multipage sites. `.local-suite/` is private ignored user data. Keep salted password hashes, HttpOnly sessions, Origin/Host validation, private-result authorization, revisions, last-owner guards and atomic rollback. One writer per directory.
- Common policies protect server-held records, not independently downloaded/local copies. Older remote services retain separate authorization; do not claim unified enterprise identity or SSO/SCIM. Never cache /local requests in the service worker.
- Preserve editable import warnings and bounds. PDF-compatible AI is approximate PDF reconstruction; legacy PostScript AI is unsupported. DeviceCMYK export is flattened generic conversion, not ICC press qualification.
- Run local-workflows-qa and local-service-qa for these changes; retain offline synchronization checks after service-worker changes. Vendor PSD from pinned ag-psd and preserve dependency license notices.


## Expanded workbook, accessibility and managed-project rules

- The safe spreadsheet parser must retain bounded/lazy evaluation, cross-sheet cycle handling and reference errors. Keep A–CV addressing, 10,000-row/32-sheet/200,000-cell/20 MB bounds and the paged grid; do not render a whole large workbook into the DOM. Preserve per-sheet formatting/views/pivot definitions and test XLSX round trips.
- Space language and a11y metadata are user content. Validate and preserve them through copies, persistence, HTML/SVG and editable export. Do not describe raster or untagged PDF output as accessible semantic export, or the contrast checker as WCAG certification.
- Managed common projects use server-owned permissions, assigned editors and revisions. Never restore historical ACLs along with content or silently overwrite stale versions. Authorization/policy failure must block managed pages and retain the prior local draft backup; native local/downloaded copies remain independent.
- Run engineering-qa plus affected native/server suites for these flows. Member suspension/role/password changes revoke sessions. Keep old remote services separate until their identity/ACL/quota integration is actually implemented and tested.


## Creative workflow platform

- Platform operations share the local service identity/policies and private .local-suite store. Preserve transactional rollback, CAS, input-bound bulk retry keys, component override/geometry/history checks, shared-folder read inheritance and recoverable trash. Never propagate changes to a design the updater cannot edit.
- Fonts require explicit rights declarations and bounded validated font data. Keep native families/weights, document embedding and current renderer/export limitations visible; do not commit uploaded fonts.
- Schedules are deterministic local template fill, not semantic AI. Retain persisted context/receipts, disabled-owner/policy checks, error disabling and one-writer operation. No paid/live-provider action follows merely from enabling a local job.
- Research import must keep public HTTPS DNS/IP/redirect pinning, size/time limits and text-only storage. Do not forward cookies/tokens or treat fetched source text as trusted instructions.
- API/MCP tokens are scoped, hashed, expiring and revocable. SDK code stays in an opaque-origin sandbox with CSP, source/nonce/grant checks and managed permission rechecks. Never evaluate extensions in the parent. Run platform-qa and affected local/Space/offline/review suites.
- Creator approvals require a different authenticated administrator; free installs do not constitute earnings. Keep live ads, semantic agents, payments/tax/payout services and public marketplace operations distinct from local draft/catalog workflows.
