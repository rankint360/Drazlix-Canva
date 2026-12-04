# Brand Studio (set 8)

Open `/brand.html`. Brand Studio extends the earlier Studio brand-color tools with a dedicated library for kits, assets, reusable templates, policy-controlled designs and reviews. It has two separate modes:

- **Local library:** IndexedDB `drazlix-brand`, store `library`, key `local`. Local owner/approver identities are explicitly unverified workflow simulations. Export/import a library JSON for backup/transfer. Import never writes into a connected team library.
- **Team library:** connect the included reference HTTP service. Member identity/role comes from the session bearer token, not the UI/request body. One service instance has one central team library. It must be run/configured separately; no managed cloud/team/account service is deployed on the private static Site. Returning to local restores the separate local library. Reload clears connection credentials and returns to local mode.

## What is built

- Multiple Brand Kits with names, 2–8 named hex colors, heading/body system-font choices, voice/guidelines, approved logos and imagery. Raster uploads are decoded/re-encoded to PNG, scaled to at most 2048 px, with an 8 MB upload/40-megapixel input limit. A local Canvas monogram maker creates simple original logos; it is not a generative logo model. Asset download and Markdown guideline export are included.
- Four original one-page template recipes: social square, story, presentation slide and flyer. Reusable templates retain their kit, controls and locked element ids. Brand owners can change controls/locks, refresh a recipe from the latest kit, or save an edited design as a new reusable template.
- Typed text/shape/image designs, geometry/text/font/color editing, approved image insertion, text insertion and unlocked-element removal. Locked blocks retain content, position, styling and underlying logo asset. Palette/font controls can restrict choices. Images always come from the approved kit library. A required-logo rule and release-approval rule are independently configurable.
- Kit/template versions and design revisions. Saving an edit resets approval. Kit/template updates invalidate affected project reviews and require the design to be updated for the current versions. Reset from template is an explicit action; changed templates are not silently applied to existing designs.
- Assigned multi-approver workflow: draft → pending → approved or changes-requested. Authors cannot approve their own work. All assigned approvers must approve; a rejection requests changes. Comments, actor/timestamp logs and revision metadata are retained. Local logs are simulations; connected decisions are validated server-side.
- Release PNG and editable Space JSON. Brand Studio verifies compliance, saved state and required approval. Team release also checks the current server revision/policy at `/brand`, preventing a stale browser from releasing through this workflow. Exported copies and editing outside Brand Studio are not access-controlled or DRM protected; Space/Studio do not automatically inherit these Brand Studio controls.
- Local copy recipe and a separate `brand-design` AI connection. Connected generation sends the selected kit (including assets/guidelines), template and draft to the chosen service, then accepts only typed changes to unlocked blocks. It never evaluates provider markup/scripts. Preview/apply, policy validation, cancellation and stale-draft protection are included. No live model/provider is configured or qualified.

## Optional team service

Node.js 22+; no production dependencies. Configure `DRAZLIX_BRAND_MEMBERS` as a JSON array of records `{id,name,role,token}`. Roles are `owner`, `editor`, `approver`, `viewer`. Include an owner. Every id and token must be unique; tokens need at least 24 characters. Generate strong random tokens outside the repository; do not place real values in tracked examples, URLs or shell history shared with others.

Run `npm run brand:serve`. Default loopback endpoint: `http://127.0.0.1:8790/brand`.

Optional environment variables:

| Variable | Default / behavior |
| --- | --- |
| `DRAZLIX_BRAND_PORT` | 8790 |
| `DRAZLIX_BRAND_DIR` | `.brand-team` (ignored user data) |
| `DRAZLIX_BRAND_ORIGINS` | `http://127.0.0.1:8080,http://localhost:8080`; comma-separated exact origins |

For the hosted private Site, deploy this service behind your own HTTPS reverse proxy, add the exact Site origin to the allowlist, and provide each member's own token securely. The reference server binds loopback; the static Site does not run Node. Identity provisioning, token rotation/revocation, TLS, backups, storage encryption and service availability are deployment responsibilities. There is no email invitation/notification, SSO, per-kit team ACL or real-time push. Use Refresh to see colleagues' changes. `If-Match` library revisions reject conflicting writes with HTTP409; unsaved editor fields stay available after a failed write. Refresh explicitly warns that it replaces unsaved fields. Download an unapproved draft backup first if a conflicted write cannot be saved. Restore validates against the current kit/template and never imports approval authority; changed locks require manual reconciliation. No silent last-writer overwrite or unattended sync is used.

Owner can manage kits/templates and edit all designs. Editor can create/edit/submit their own designs. Approvers can decide only assigned pending reviews (not their own work). Viewer can read the shared library and release compliant/approved content but cannot mutate it. The server constructs owner ids, revisions, logs and decisions; client-provided role, status or audit fields cannot grant authority. All library members can read all shared assets/designs. Library export is a readable copy, not an access-control boundary.

Durable storage uses an atomic temporary-file/rename write to `brand-library.json`. The process serializes mutations and validates the entire resulting library before publishing it. Malformed persisted files cause an error instead of silently replacing data. Keep the ignored directory backed up and do not commit it. The response never includes member tokens. Local drafts do not persist remote team state or connection tokens.

## Data and limits

`drazlix-brand-1`: `kits`, `templates`, `projects`. Kits/templates carry versions; projects retain owner, source ids/versions, document, revision, assigned approvers, decisions, comments and audit events. Brand designs use the existing `drazlix-space-1` schema with a restricted one-page subset: 1–40 text/shape/image blocks, max 3000px per edge and 6 megapixels. Fonts are the seven installed system families already supported by Space; no custom WOFF/OTF/TTF upload or licensed font hosting is included.

Library: up to 12 kits, 40 templates, 60 projects, 28 MB JSON transfer budget, bounded node/depth validation. Kit: up to 12 PNG/JPEG/WebP embedded assets, 2.8 MB encoded per asset and 10 MB encoded in total. Raster uploads normalize to PNG; SVG logos must be rasterized before import. Large normalized images may need reducing further to fit the encoded-size cap. Templates/projects embed their used images, so practical capacity also depends on repeated media size, not only item counts. Projects: at most 10 approvers, 200 comments (2000 characters each), last 200 audit events. Prototype keys, duplicate ids, invalid geometry, unsupported block types, external asset URLs and unsafe image schemes are rejected.

## Verification

`brand-qa.cjs`: kits/colors/fonts/monogram/actual image upload, guidelines, templates, locked element and policy rejection, controlled design editing, local multi-role review/reset, actual PNG dimensions, approved-image/text insertion/removal, reusable template save, library persistence/import and mobile overflow.

`brand-service-qa.cjs`: real HTTP service, separate browser contexts, owner/editor/approver/viewer restrictions, author isolation/self-approval rejection, assigned unanimous/rejected review, kit-change invalidation, revision conflicts, current server release, durable restart, auth/origin rejection, connected AI fixture preview/apply, typed lock/unsafe-field rejection, cancellation even when an adapter ignores abort, credential clearing/no token in persistence.

No test calls a live model or proves an externally deployed service/SSO integration. Existing suite behavior remains under the combined regression runner.

## Remaining work

Deploy/configure the team service with production identity/TLS/storage/backup operations; connect and qualify a real brand-design provider. Add managed accounts/invitations, notifications, per-kit permissions, custom font-file licensing/hosting, richer multipage brand-template editing and optional integration of controls into other editors if required. Current sharing is one central library per configured service, and the hosted app remains owner-private. Prior model-dependent photo/video/writing tools still need their providers.
