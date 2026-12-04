# Drazlix Presentations, Visual Documents and Whiteboards — set 6

Open `/space.html` (slides), `/space.html?mode=document` (visual documents), or `/space.html?mode=whiteboard`. The shared editor supports mixed content and local saving; `/present.html` is launched from its Present button.

## Creation and editing

- Four original six-slide deck templates, four visual document templates, and three whiteboard templates. These are 11 template generators, not a licensed external slide catalog.
- Shared typed blocks for text, shapes, sticky notes, reusable sections (hero, quote, metrics, steps, columns), uploaded images/video/audio, charts, tables, connectors, freehand strokes, interactive experiences, forms and projected 3D primitives.
- Pointer movement/resizing, multi-selection, layer ordering, duplication, precise geometry/font/color fields, bounded Undo/Redo, reusable block storage, page duplication/reordering/removal and editable JSON import/export.
- Visual documents render pages as a continuous scroll. Increase canvas/page height for longer scrollable designs. Reports/proposals/plans/updates retain editable blocks. This is a visual document editor, not a Word-style automatic pagination engine or a DOCX editor.
- Whiteboards provide a larger bounded canvas, pan/zoom, grid/snap guides, sticky notes, drawing and attached connectors. It is not an unbounded infinite canvas.
- Charts have editable literal data and bar/line/donut modes; tables have editable cells. Bar magnitude/signed labels and donut absolute magnitudes are explained in the inspector.

## Presenting

Each page has a transition (none/fade/slide/zoom), speaker notes and a manual audience caption. Presenter view shows current/next page, speaker notes, note font controls, elapsed timer, jump/navigation, blackout, captions and fullscreen. The audience window is separate and synchronizes through BroadcastChannel in the same browser/origin. It does not show the presenter dashboard. Use Refresh in presenter view to load saved edits made after presentation launch; explicit refresh restarts live widgets. Ordinary navigation/caption/blackout changes retain visited widget state.

Interactive quiz/poll/calculator blocks execute in audience/HTML view. Forms collect responses in each viewer session and let the viewer download those responses as JSON; no shared form backend is provided. These forms are not presented as a hosted survey/response-aggregation service. Code specs remain bounded, app-generated runtimes; arbitrary generated scripts are not evaluated.

3D blocks project editable cube/pyramid/sphere geometry and can be rotated in audience/HTML view. They are not a GLB scene viewer, 3D model importer or editable 3D asset pipeline. The existing set-4 downloadable GLB capability remains provider-dependent.

## Export

- PowerPoint/PPTX: native editable text, shapes, tables, charts (with embedded data workbook), media and speaker notes. Reusable sections are decomposed into native shapes/text. Interactive/drawing/3D blocks become static snapshots. Web transition animation and interactive controls do not transfer to PowerPoint. Media playback depends on the destination PowerPoint platform/codecs. There is no PPTX import in this release.
- HTML: self-contained slideshow with web transitions, media, interactions, captions and keyboard controls. Speaker notes are omitted by default; an explicit checkbox includes them. No sync token or endpoint credentials are exported.
- Browser print / Save as PDF: static pages with matching aspect ratio, document-width paper and no presenter notes. Interactive/media blocks use static representations. The print preview opens separately; PDF saving uses browser print facilities.
- PNG/SVG current page, all-page PNG ZIP, and editable project JSON (including notes and embedded media). Raster export longest edge <=4096 px. SVG preserves native vectors where possible and embeds raster/media poster content.

PPTX uses bundled PptxGenJS 4.0.1 and JSZip, with license notices retained in `dist/vendor`. The indirect image-size dependency is overridden to a patched version in the development lockfile; no remote code/CDN is required at runtime.

## Collaboration and offline behavior

Same-origin browser tabs edit the same project through BroadcastChannel and local IndexedDB. Independently edited fields/elements merge; conflicting edits are copied to local Projects. Undo preserves unrelated colleague edits.

A working reference sync service is supplied in `scripts/collaboration-server.cjs`. It adds authenticated revision-based room reads/writes, presence, optimistic concurrency, durable room JSON files, offline queues and reconnect handling. The static private Site does not have a preconfigured hosted collaboration endpoint/account/database. Run the reference service locally or deploy a compatible HTTPS service before using remote rooms.

Local setup, PowerShell:

```powershell
$env:DRAZLIX_SYNC_TOKEN = (node -e "process.stdout.write(require('crypto').randomBytes(32).toString('hex'))")
npm run sync:serve
```

In the workspace Collaborate panel, enter `http://127.0.0.1:8787`, a room name, and the same token. For the hosted Site, use a reachable HTTPS endpoint with the exact Site origin allowed by the service. Exchange the token separately from the copyable room link. The reference service's one token grants trusted access to its rooms; individual accounts, per-room permissions and production deployment/operations are not configured by this build.

The workspace/presenter and local export libraries are cached after a successful first load. Drafts and queued room changes persist locally. Network reconnection retries automatically while the configured page remains open. After reloading, enter the session token and rejoin the room to resume its queue. Credentials are never stored. There is no unattended synchronization after closing the app, and no end-to-end encryption layer. See [the full protocol](dist/space-sync-contract.txt).

## Practical limits and storage

- Schema `drazlix-space-1`, separate from older Studio/video documents.
- 40 pages, 200 blocks/page, 30 assets, 64 MB encoded media per project. Uploads <=25 MB; image/video dimensions <=8192 px; imported JSON <=80 MB. Canvas 300–8000 px. Browser memory/quota can impose lower limits.
- IndexedDB `drazlix-space` stores projects, reusable blocks and pending room outboxes. Local storage holds the last-open project id only. Tokens stay in memory. Service Worker caches static app assets only, not room requests or user project contents.
- The optional server stores `.local-sync/*.json` by default (ignored by Git). Its token comes from the environment. Remote service requests are bounded and origin/auth/revision checked.
- Existing Studio/Photo/Video/Code formats and AI provider contracts remain available. A native DOCX exporter, PPTX importer, character-level OT/CRDT, managed cloud accounts, shared survey collection and full GLB rendering remain unbuilt.

## Verification

The three new browser suites cover original templates/SVG validation, pointer edits and reusable blocks, documents/scroll height/data/table/media/3D/forms, whiteboard connectors/drawing and local reload; actual PPTX text/chart/workbook/notes structures, HTML/PNG/PDF exports and HTML note opt-in; presenter/audience navigation/timer/blackout/captions and a real quiz click; same-browser merging/Undo/conflict copies, real HTTP collaboration between independent browser contexts, offline reload and resumed queues, offline creation then synchronization, token/origin/revision rejection and durable server files. The original nine suites remain in the default runner. No external AI model or managed cloud backend is used in these tests.
