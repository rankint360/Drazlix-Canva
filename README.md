# Drazlix Creative Studio

A static, browser-local graphic design suite with photo editing, typography, motion tools, presentations/documents/whiteboards, offline local creation, and optional AI/synchronization services. Earlier code and UI use **Dazlix**; the project and GitHub repository use **Drazlix**. Both names currently refer to this application. Do not rename public JavaScript globals without migrating their callers.

**Start the handoff with [STATUS.md](STATUS.md), then [RECORD_REGISTER.md](RECORD_REGISTER.md).** Future contributors must follow [AGENTS.md](AGENTS.md).

- Canonical source: https://github.com/rankint360/Drazlix-Canva
- Existing private Site: https://drazlix-creative-studio.mah-malik-0485.chatgpt.site
- Studio: `/studio.html`; photo editor: `/photo.html`; typography: `/studio.html?creative=type`; AI workspace: `/studio.html?ai=design`; video/audio: `/video.html`; interactive experiences: `/code.html`; slides/docs/boards: `/space.html`; writing/translation/sheets: `/words.html`; brand kits/templates/reviews: `/brand.html`; collaboration/planner/publishing: `/team.html`; PDF/files/conversion apps: `/files.html`.
- GitHub source visibility is public. The existing hosted Site remains owner-private; these are separate access policies.

## Run locally

Node.js 22+ is sufficient to serve the app. There is no compilation step, runtime package installation, backend, or provider key required for local tools.

```sh
npm start
```

Open http://127.0.0.1:8080. Alternatively, run `python -m http.server 8080 --directory dist`.

For browser QA:

```sh
npm install
npx playwright install chromium
npm run check
npm test
```

Run an affected subset with `npm test -- video-qa.cjs video-service-qa.cjs code-qa.cjs`. The tests start their own local server on port 8080; stop an existing preview first. To use an installed Microsoft Edge instead of downloaded Chromium, set `DRAZLIX_BROWSER_CHANNEL=msedge`. The twenty-nine suites use Playwright, Sharp and jsQR only as development dependencies. Test media and screenshots go to ignored `tests/artifacts/`. Model integration tests use fixtures, not paid services. Dependency versions are declared in `package.json` and pinned by `package-lock.json`; use `npm ci` for reproducible installs.

## What is included

| Build | Main functionality | Detailed notes |
| --- | --- | --- |
| Foundation | Branding, icons, responsive homepage, curated template previews | Record Register |
| 1 | 21 formats, 120 templates, editable pages/layers, drawing, collages, mockups, branding resources and generators | STATUS.md |
| 2 | Local photo geometry, adjustments, filters, masks, backgrounds, overlays, SVG tools and Studio round trip | [Photo notes](dist/PHOTO-README.txt) |
| 3 | Curved/warped/3D text, text motion, grids, 66 vector assets, 17 starter media assets, Lottie and WebM export | [Creative tools](CREATIVE-TOOLS.md) |
| 4 | AI workspace, local design recipes and transformations, charts, quizzes, notes, 16-operation generation adapter | [AI tools](AI-TOOLS.md) |
| 5 + completed Code item | Video/audio timeline editing, effects, recording, captions, exports, video service adapter and six interactive experience types | [Video and Code tools](VIDEO-TOOLS.md) |
| 6 | Presentations/templates/transitions/presenter/notes, visual documents, reusable blocks, whiteboards, mixed interactive content, offline drafts, optional revision-based collaboration and PPTX/PDF/HTML exports | [Visual workspace](SPACE-TOOLS.md) |
| 7 | Writing revisions/local recipes, connected drafting/translation/extraction/insights/formulas, CSV sheets, formula engine, statistics and chart exports | [Writing/data workspace](WRITING-DATA-TOOLS.md) |
| 8 | Brand kits/assets/guidelines, controlled reusable templates/designs, assigned reviews, release checks, optional authenticated central team service and brand-design AI adapter | [Brand Studio](BRAND-TOOLS.md) |
| 9 | Live team canvas/cursors, project permissions, comments/mentions/tasks, templates/history, content planner, website/email exports, repurposing/print proofs and optional publishing providers | [Collaboration & publishing](COLLABORATION-PUBLISHING.md) |
| 10 | PDF organization/overlays/signature marks, qpdf compression/AES-256 protection, PDF/design/image/document/PPTX and native video conversion, typed specialist adapters | [File utilities](FILE-UTILITIES.md) |
| 11 | App discovery/installation, local creative apps, declarative extensions, selected media import and optional provider gateway | [Apps and integrations](APPS-INTEGRATIONS.md) |
| 12 | Plan previews, original premium content, size packs, organization roles/approvals/policies and optional durable usage enforcement | [Organizations](ORGANIZATION.md) |

Generative image/video/audio/3D and semantic AI editing **require a connected service**. The app does not include or silently simulate a live model. The video/Code operations use their own [service contract](dist/video-service-contract.txt). See [creative service contract](dist/ai-service-contract.txt) and [photo service contract](dist/photo-ai-contract.txt).

## Source map

| Files | Responsibility |
| --- | --- |
| `dist/index.html`, `style.css`, `app.js`, `templates.json` | Homepage and curated directions |
| `dist/studio.html`, `studio.js`, `studio.css` | SVG canvas, history, layer editing, document validation, IndexedDB, import/export |
| `dist/studio-data.js`, `studio-tools.js` | Formats, templates, palettes, generators and mockups |
| `dist/studio-photo.js` | Selected-image Studio ↔ Photo handoff |
| `dist/photo*.js`, `photo.html`, `photo.css` | Photo UI, pixel engine, worker and service adapter |
| `dist/creative-{assets,type,media,ui}.js`, `creative.css`, `creative-media.json` | Editable typography, decorative assets, motion/media and credits |
| `dist/ai-{engine,service,ui}.js`, `ai.css` | Local transformations, session-only provider adapter, AI workspace |
| `dist/video*.js`, `video.html`, `video.css` | Sequential timeline, Canvas rendering, Web Audio mix, recording, captions, export and service adapter |
| `dist/code*.js`, `code.html`, `code.css` | Safe interactive specification, recipe/AI builder, sandboxed preview and HTML export |
| `dist/space*.js`, `space.html`, `space.css`, `present.*` | Visual workspace, templates, exports, presenter/audience view, storage, offline cache and sync client |
| `dist/words*.js`, `words.html`, `words.css` | Writing/translation UI, bounded formula/CSV/chart engine, IndexedDB draft and session-only writing service adapter |
| `dist/brand*.js`, `brand.html`, `brand.css`, `scripts/brand-server.cjs` | Brand library/controls/reviews/exports, typed generation adapter and optional durable authenticated team service |
| `dist/team*.js`, `team.html/css`, `publishing-engine.js`, `scripts/team-server.cjs` | Live collaboration/ACL/history/outbox, planning and publishing UI/exports, SSE reference service and provider adapter |
| `dist/files*.js`, `files.html/css`, `file-converters.js`, `vendor/pdf/` | PDF viewer/editor/worker, conversion and typed service adapter; bundled local libraries |
| `scripts/vendor-files.cjs` | Rebuild pinned PDF/codec/font/CMap source assets and notices |
| `scripts/collaboration-server.cjs` | Optional authenticated, durable local/HTTPS-compatible room synchronization service |
| `dist/assets/`, `dist/vendor/` | Branding, original media, credited stock samples and licensed libraries |
| `scripts/`, `tests/` | Static preview, syntax checks and browser regression suites |
| `.openai/hosting.json` | Existing Sites identity and static output (`dist`) |

The application is vanilla HTML/CSS/JavaScript. Studio uses schema-1 JSON documents with pages and typed objects, rendered through SVG. Photos use Canvas and a worker. Documents and uploads use IndexedDB (`dazlix-studio`, `dazlix-photo`, `drazlix-video`, `drazlix-space`); there is no preconfigured managed cloud synchronization. The new visual workspace provides same-browser collaboration and an optional reference sync server; older tools retain their existing local-only behavior. Keep export/import and local draft compatibility when changing the schema.

## Optional visual-workspace collaboration

The app works locally without this service. For remote rooms, follow [SPACE-TOOLS.md](SPACE-TOOLS.md) and the [sync protocol](dist/space-sync-contract.txt), set a random `DRAZLIX_SYNC_TOKEN`, then run `npm run sync:serve`. The reference service listens on loopback port 8787, persists ignored `.local-sync` room files, and requires an allowed Origin/token. No hosted endpoint or user-account system is provisioned. Network recovery resumes a configured room queue; after reloading, enter the session token again.

## Optional centralized brand team

Brand Studio works locally; its local identities are unverified workflow simulations. Configure `DRAZLIX_BRAND_MEMBERS`, then run `npm run brand:serve` for the reference shared library with member roles, locked controls, assigned approvals and revision-checked release. See [BRAND-TOOLS.md](BRAND-TOOLS.md) and the [contracts](dist/brand-service-contract.txt). No managed brand backend, SSO or AI model is deployed; remote use requires your own HTTPS service/origin configuration. Tokens are session-only.

## Optional team collaboration and publishing

Open `/team.html`; local role selection is an unverified workflow simulation. `npm run team:serve` with `DRAZLIX_TEAM_MEMBERS` provides authenticated per-project permissions, private listings, SSE live events/cursors, comments/tasks and durable version history. See [COLLABORATION-PUBLISHING.md](COLLABORATION-PUBLISHING.md) and the [contract](dist/team-service-contract.txt). Remote use requires separately configured HTTPS hosting/identity. Planner/website/email/print preparation work locally; live social scheduling, page hosting and print checkout require your publishing adapter. No actual posts, emails, public pages or purchases were performed.

## Original source history

`history/sites-source.bundle` preserves the complete seven-commit pre-GitHub Sites history, ending at `4ca295d`. It is source history, not a deployment archive or credential file. Verify with `git bundle verify history/sites-source.bundle`. To inspect it separately: `git clone history/sites-source.bundle ../drazlix-sites-history`. Do not replace the current GitHub checkout with that historical clone.

## Update and publish

Update the Record Register and Status on every session. Commit source, documentation and relevant verification together, then push to the canonical GitHub repository as authorized by the owner. Fetch first, preserve remote work, and never force-push. Check remote `main` against the pushed local SHA before reporting success.

GitHub synchronization does not deploy the Site. For hosted application changes, follow the available Sites skill: reuse `.openai/hosting.json`, retain the private audience, use its credential/source helper, publish the exact verified source, and record the deployment result. Never store temporary Sites credentials in Git or a remote URL.

All original media and vendor notices are retained. Media credits are in `dist/creative-media.json`; detailed rights and practical limits are in `CREATIVE-TOOLS.md`. No blanket license is asserted for the entire repository.

## Apps and integrations

Open `/apps.html` for set 11. Local creative apps work immediately; external accounts require a configured optional gateway. Read [APPS-INTEGRATIONS.md](APPS-INTEGRATIONS.md) for setup, extension contracts, provider limits and verification.

## Premium and organization features

Open `/organization.html` for plan previews, the original content library, size packs, member administration, approvals, policy and usage. Real permissions/usage are enforced by an optional organization service and its Apps gateway binding. See [ORGANIZATION.md](ORGANIZATION.md) for configuration, contracts and remaining billing/identity/stock integration work.

## Local completion workflows

Run npm start and open `/hub.html` to initialize the shared local workspace. XLSX data controls, multitrack video, talking presentations/audience sessions, PPTX/PSD/PDF-compatible AI import and CMYK export are covered in [LOCAL-COMPLETION.md](LOCAL-COMPLETION.md). The default runner now has 27 suites.


## Local engineering 0.14.0

Expanded workbooks, Space accessibility authoring and unified local managed-project controls: [LOCAL-ENGINEERING.md](LOCAL-ENGINEERING.md). Use the Hub to open a managed project and save shared revisions, assign editors or restore content versions. These local service workflows need npm start, without third-party credentials. The default regression runner has 28 suites.


## Creative workflows 0.15.0

Use `/workflows.html` for Bulk Create, synchronized components, custom fonts, the shared library/trash, campaign drafts/reports, persistent research and scheduled template creation, developer tokens and the workspace creator catalog. Run the bundled service with npm start. [Supported workflows and limits](WORKFLOW-PLATFORM.md) · [API/MCP/SDK guide](dist/developer-api.html). The full runner now has 29 suites. Live ads, semantic AI and commercial payouts are not configured or claimed.
