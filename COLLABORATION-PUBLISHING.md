# Collaboration and publishing (set 9)

Open `/team.html`. This workspace combines shared design editing, per-project access, comments/tasks, history, planning and publishing preparation. It extends, rather than replaces, the set-6 Space room protocol and set-8 Brand Studio. Their existing schemas, services and controls remain intact.

## Built

- Live canvas for existing `drazlix-space-1` documents: page navigation, text/sticky editing, position/size editing, pointer dragging, automatic save, own-edit Undo/Redo, visible named collaborator cursors, shared project list, import/export and read-only access. Existing typed blocks and assets are preserved; this is a focused collaboration editor, not a replacement for every media/chart/typography control in the original editors.
- Local same-browser collaboration through BroadcastChannel and Web Locks; local role selection is explicitly unverified. Remote collaboration uses authenticated fetch-based Server-Sent Events, automatic reload/merge after changes, ephemeral presence and session-only bearer tokens. No token is placed in a URL/EventSource query.
- Three-way field merging via the existing Space engine. Non-overlapping fields merge; same-field conflicts preserve the pending draft as a recovery copy and load the current team version. This is revision/field collaboration, not character-level OT/CRDT. Undo uses inverse merges and refuses overlapping colleague edits. Save conflicts are not silently overwritten.
- Pending remote drafts are persisted in IndexedDB and restored only after reconnecting/authenticating and rechecking project access. Outbox keys include service origin, member and project. Recovery copies are separate from released history and can be downloaded. A previously authorized local copy cannot be remotely erased/DRM protected by this service.
- Per-project owner/editor/commenter/viewer access. Creator is the permanent project owner. Team admins can administer all projects. Only owner/admin can share or mark a shared template; editors can edit/restore/plan; commenters can comment/assign; viewers can read/export. A copied project link contains only a project id and never grants access by itself. Local roles are simulations; the service enforces authenticated roles.
- Comments anchored to pages/blocks, explicit teammate mentions, task assignee/due date, resolve/reopen and a per-project in-app inbox. Mentions/assignments are checked against project membership. Deleted anchors retain the comment and report the missing anchor. No email, push or external message is sent.
- Shared team templates: flag an accessible project as a template and create a separate owned copy from its current content. New copies do not inherit comments/tasks/planner/ACL/history authority. Brand Studio control metadata is not automatically enforced in this editor; its governed release workflow remains separate.
- Version snapshots on content saves and restores, named actor/timestamp, preview and restore-as-new-revision. Comments/tasks/sharing/planner stay current. Up to 20 versions within a 16 MB snapshot budget; oldest snapshots are pruned. It is content history, not an immutable compliance audit or permanent backup.
- Content Planner: channel/caption, IANA timezone/date conversion, explicit DST ambiguity/nonexistent-time rejection, preparation states, upcoming list, ICS calendar export and provider scheduling/cancellation entry points. Calendar export does not post. Planner persists with the project; saved page/email copy does too.
- Website/landing-page composer: title/subtitle/body/CTA/link/footer/accent, optional current-page artwork, responsive self-contained static HTML preview/export. Connected hosting has an explicit private/public audience request (private default), validated receipt, and unpublish action. No public website hosting account or custom domain is preconfigured for user-created pages. The Drazlix app itself continues to use the existing owner-private Site.
- Email design: table-based responsive HTML, preheader, CTA, optional artwork and unsent MIME/EML draft export. No email is sent. Embedded base64 image support varies by email client; use an ESP asset pipeline for production campaigns. Sender/recipient management, unsubscribe/recipient services and delivery are not implemented.
- Repurposing: contained proportional layout copies for square/story/banner/thumbnail dimensions; page PNG, standalone slide HTML, browser Print/PDF and editable Space JSON. Inspect wrapping and positioning after resize; there is no semantic adaptive-layout model.
- Print preparation: six physical-size presets (poster/flyer/business card/sticker/shirt print area/mug wrap), quantity, bleed/dimension manifest and actual 300 DPI PNG metadata. Artwork is rendered from the app SVG at output dimensions with contained fitting and background margins; raster sources do not gain detail. RGB proof, not certified CMYK/prepress/full-bleed production art. Confirm trim/safe areas/bleed/material specs with a printer. Provider checkout is optional; no quote, payment, order or fulfillment is performed by the app itself.

## Run the optional team service

Node.js 22+, `npm run team:serve`. Configure `DRAZLIX_TEAM_MEMBERS` as JSON records `{id,name,role,token}` with unique ids/tokens, roles `admin`/`member`, an admin, and tokens at least 24 characters. Generate and distribute strong tokens privately; never commit real member configuration. Per-project roles are stored separately in ACLs.

| Variable | Default |
| --- | --- |
| `DRAZLIX_TEAM_PORT` | 8793 |
| `DRAZLIX_TEAM_DIR` | `.team-space` (ignored user data) |
| `DRAZLIX_TEAM_ORIGINS` | `http://127.0.0.1:8080,http://localhost:8080` (exact comma-separated origins) |

The server binds loopback. For remote use, deploy behind HTTPS with SSE buffering disabled, add the exact app origin, configure identity/token lifecycle, encryption/backups/monitoring and capacity. No managed production team backend, SSO, invitations or background automation is deployed. The static Sites app does not run this Node server. Tokens remain in memory; reload returns to local mode, and queues require reauthentication. Local projects and remote queues/recoveries/receipts live in IndexedDB `drazlix-team`; tokens do not.

Reference service: private project listings, per-request project ACL checks (including historical content/presence), authenticated SSE subscriptions, access-revocation stream closure/UI clearing, atomic durable per-project JSON, serialized writes and compare-and-swap document/metadata revisions. All members are discoverable by name in the configured team, while private project names/content are omitted from unauthorized listings. Admin access to all projects is intentional. No public bearer-link sharing or arbitrary anonymous access is provided.

## Publishing provider adapter

See [contracts](dist/team-service-contract.txt). Separate service operations: `social-schedule`, `social-cancel`, `host-page`, `unpublish-page`, `print-checkout`. The browser sends only after explicit UI actions and confirms scheduling/publishing/cancellation/checkout requests. Provider secrets/authorization/job workers/account scopes stay on that service. Use idempotency keys, durable jobs and actual service receipts; never rely on a browser staying open for future delivery.

A scheduling receipt means the provider accepted a job, not that the post was delivered. Planner records are client-supplied provider receipts saved by an authorized editor; the collaboration service does not independently contact/verify a social network. Receipts persist separately before planner metadata writes, so a later revision conflict does not erase the accepted job id. Inspect/download recovery and receipt records before retrying an uncertain external action. Scheduling uses one entry id/time as its idempotency key; after cancelling, create a fresh planner entry for a new posting attempt if the provider retains cancelled keys.

Hosting receipt must match the requested audience, but enforcement is delegated to the selected provider. Print checkout returns a provider HTTPS URL; purchasing remains a separate user action. Fixtures prove adapter behavior, not actual social delivery, public hosting privacy, printer compatibility, payment or fulfillment. No live provider/account is configured.

## Limits

30 server projects; 4 MB document JSON; existing Space limits (40 pages, 200 blocks/page, supported assets/typed content); 20 versions/16 MB history budget; 200 comments at 2,000 chars; 100 planner entries; 50 configured members; 10 most recent recovery copies. Server requests/responses are bounded. Team documents can include speaker notes: editable JSON and trusted member access include them; standalone HTML omits notes by default through the existing export library. Downloaded copies are not revocable. The new Team workspace is not a separately cached offline app shell; queued edits can survive reload after the app is reachable again. Existing Space offline app caching remains available.

## Verification and remaining work

`team-qa.cjs`: real local edits/autosave/own Undo, same-browser live edits/cursors, mentions/tasks/inbox, version restore retaining metadata, template copies, timezone/DST/ICS, saved page copy, escaped website/email exports, true PNG pixel size/300 DPI density, proportional resize, persistence/mobile.

`team-service-qa.cjs`: authenticated server and isolated browser contexts, live SSE edits/cursors, private listings/role rejection/ACL revocation and UI clearing, historical read access, revision conflict/recovery, queued edit/reload/reauthentication, durable restart, all five publishing fixture operations and explicit receipts, session credential clearing. Includes an inherited-property member-id regression for ACL lookups.

Remaining: production identity/invitations/notifications/quotas and team-service deployment; live social account integrations and durable job/delivery webhooks; configured hosting/custom domains and email delivery/assets; a qualified print catalog/quotes/checkout/fulfillment; richer editor/semantic adaptive layouts and character-level CRDT if required. No managed services, paid orders, emails or real social posts were performed in this build.
