# Canva comparison and Drazlix feature gaps

Reviewed **2026-12-04** against Canva's public product/help pages and Drazlix build `dd0bc82849682841f92ab1fc1008c061067353c2`, its completed all-12 review, STATUS.md and relevant engine code. This is a product gap inventory, not authorization to build every item.

The largest gap is a unified, operated platform: Drazlix has useful local editors and optional reference services, while many Canva workflows combine cloud identity, shared assets, live models, publishing and organization controls. Having a card, adapter contract, local recipe or passing provider fixture does not establish feature parity.

**Missing** means no equivalent workflow was identified in the reviewed implementation. **Partial** means a working subset exists. **Connection** means an entry point/reference adapter exists but the hosted app has no configured, qualified live service. These are grouped capability gaps, not a count of Canva's individual marketing feature names. Canva availability can vary by plan, region and rollout; the AI 2.0 announcement explicitly described a research preview. Prices and exact plan quotas are not copied into Drazlix's entitlements.

## New capabilities beyond the original 12-set checklist

| ID | Missing capability to add | Drazlix state | Canva evidence |
| --- | --- | --- | --- |
| G01 | Bulk Create / Autofill: bind text, image, video and chart fields to rows; generate personalized batches | Missing. Three-size ZIP packs resize originals; they do not merge data into designs | [Bulk Create](https://www.canva.com/help/bulk-create/), [Autofill](https://www.canva.com/help/autofill/) |
| G02 | Synchronized brand components: reusable elements whose changes propagate into their uses | Missing. Saved templates, copied blocks and locked elements are not linked component instances | [Brand System](https://www.canva.com/business/features/brand/) |
| G03 | Custom brand-font uploads and managed font families/weights | Missing. Editors currently use supported system fonts; PDF overlay font resources are a separate utility | [Uploaded fonts](https://www.canva.com/help/upload-fonts/) |
| G04 | Accessibility authoring: contrast/typography checks, alt-text editing, semantic structure and reading-order controls for supported exports | Missing as an integrated design workflow. Responsive pages and accessible UI labels do not replace document accessibility tools | [PDF accessibility features](https://www.canva.com/help/pdf-accessibility-features/) |
| G05 | Ad campaign workspace: creative variants, cross-channel launch, live campaign management and performance feedback | Missing. Social calendar and print/publishing adapters do not implement ad buying or optimization | [Canva Grow](https://www.canva.com/canva-grow/) |
| G06 | AI agent workflows: persistent creative context, research, connected-workplace context and scheduled background tasks | Missing. Local keyword/layout recipes and manual service requests have no agent/memory/scheduler layer | [AI 2.0 announcement](https://www.canva.com/newsroom/news/canva-create-2026-ai/) — introduced as research preview |
| G07 | External developer platform: design/asset/export APIs, in-editor app SDK, Autofill endpoints and an AI-assistant/MCP interface | Missing. Declarative extension manifests and internal service protocols are not a public developer platform | [Developer tools](https://www.canva.com/help/canva-api/) |
| G08 | Shared folder organization, searchable cross-editor assets and recoverable trash | Missing as a unified workflow. There are separate project stores and collections; deletion/recovery differs by editor | [Project organization](https://www.canva.com/help/organize-your-designs/), [Trash recovery](https://www.canva.com/help/deleted-designs/) |
| G09 | Creator submissions and a reviewed template distribution/royalty program | Missing. Original starter templates and app install shortcuts are not a creator marketplace | [Template Creator program](https://www.canva.com/creators/templates/) |

## Capabilities that exist in limited form

| ID | Capability gap | What Drazlix has / what is missing | Canva evidence |
| --- | --- | --- | --- |
| G10 | Unified cloud workspace and cross-device work | Partial: local drafts, separate schemas and optional team services. Missing operated account login/invitations, common storage/search/permissions and connected content types under one workspace | [Visual Suite](https://www.canva.com/visual-suite/) |
| G11 | Forms with shared response collection | Partial: typed forms/quizzes and local viewer-session responses. Missing hosted submission storage, shared results, Sheets linkage and response notifications | [Forms](https://www.canva.com/forms/), [forms and quizzes](https://www.canva.com/help/polls-quizzes/) |
| G12 | Spreadsheet depth and Excel interoperability | Partial: bounded single CSV grid, formulas, sorting and statistics. Missing Excel import, conditional-formatting rules, value filters and broader formatting controls | [Sheets](https://www.canva.com/sheets/), [conditional formatting](https://www.canva.com/help/format-cells-with-conditional-formatting/), [filters](https://www.canva.com/en_gb/help/filter-sheets/) |
| G13 | Data connectors and linked visualizations | Partial: literal-data charts and snapshots. Missing external data connectors, refreshable data-linked visuals and a broader chart-selection workflow | [Sheets data connectors/charts](https://www.canva.com/sheets/) |
| G14 | Native multilayer video composition | Partial: sequential video clips plus audio/effects. Missing independent overlapping video/graphic tracks and a full multitrack compositor | [Video editor](https://www.canva.com/video-editor/), [multitrack help](https://www.canva.com/help/creating-and-editing-videos/) |
| G15 | Professional design-file imports | Partial: PDF reconstruction, raster/SVG and own editable JSON. Missing native editable PPTX, AI and PSD import workflows | [Upload/import formats](https://www.canva.com/help/upload-formats-requirements/), [AI/PSD imports](https://www.canva.com/en_gb/help/ai-import/) |
| G16 | Print color management | Partial: physical dimensions, bleed and print proofs. Missing CMYK PDF export and color-profile choice; RGB proofs alone do not provide that | [Download types](https://www.canva.com/help/download-file-types/) |
| G17 | Presentation recording and live audience participation | Partial: presenter/audience windows, notes and local interactions. Missing integrated talking-presentation recording/share and session-based audience Q&A | [Talking presentations](https://www.canva.com/help/talking-presentations/), [Canva Live](https://www.canva.com/help/canva-live/) |
| G18 | Managed multipage websites | Partial: HTML website/landing-page export plus hosting contract. Missing an operated publishing/domain workflow, navigation management, visitor analytics and website-specific access controls | [Website builder](https://www.canva.com/website-builder/) |
| G19 | Email platform handoff | Partial: HTML/EML design export. Missing direct Gmail/ESP publishing integrations and provider-specific testing/handoff | [Gmail export](https://www.canva.com/help/send-canva-email-via-gmail/), [Mailchimp export](https://www.canva.com/help/upload-canva-email-into-mailchimp/) |
| G20 | Licensed stock and template breadth | Partial: curated original/credited starter content. Missing searchable licensed photo/video/music/font libraries and their entitlement/rights lifecycle | [Visual Suite content library](https://www.canva.com/visual-suite/), [plan comparison](https://www.canva.com/pricing/) |
| G21 | Open-ended interactive generation | Partial: six safe Code recipe types. Missing broader prompt-generated interactive applications and data-backed dashboards; these need an appropriate sandbox and service rather than arbitrary script evaluation | [Visual Suite Code](https://www.canva.com/visual-suite/), [AI 2.0 / Code workflows](https://www.canva.com/newsroom/news/canva-create-2026-ai/) |
| G22 | Semantic image-to-editable-layer conversion | Partial/Connection: flat-color separation and local cutouts plus adapter operations. Missing semantic object/background reconstruction and editable-text recovery from flattened imagery | [Magic Layers](https://www.canva.com/magic-layers/) |
| G23 | Layout-preserving translation of whole designs/media | Partial/Connection: extracted/structured text segments, SRT and editable-project text round trips. Missing full image/PDF/video reconstruction and a qualified end-to-end translated design workflow | [Translate](https://www.canva.com/translate/), [feature directory](https://www.canva.com/features/) |
| G24 | Organization-wide brand governance | Partial: checks/locks/approvals inside Brand Studio and separate org controls. Missing common brand enforcement and identity across all editors and publishing flows | [Brand System](https://www.canva.com/business/features/brand/), [security controls](https://www.canva.com/business/features/security-sso/) |

## Connection and operational gaps

These must not be described as features that merely need another button. Some require provider implementation/qualification as well as deployment, secrets and OAuth.

| ID | Capability not live in Drazlix | Existing foundation / missing work | Canva evidence |
| --- | --- | --- | --- |
| G25 | Conversational design and image/graphic/3D generation | Local design recipes and typed creative/Apps adapters exist; no hosted live model, semantic conversational editing, qualified 3D output/viewing or durable generation pipeline | [Canva AI](https://www.canva.com/canva-ai/), [feature directory](https://www.canva.com/features/) |
| G26 | Neural photo edits | Photo adapter exposes fill/expand/object replacement/restoration/text removal/headshot/anime operations; local approximations are not these model capabilities | [Feature directory](https://www.canva.com/features/) |
| G27 | Generated video/audio and semantic processing | Video/creative adapters exist; no live image-to-video, generated music/sound/voice, automatic transcription/dubbing, neural isolation or long-video repurposing | [Video/audio feature directory](https://www.canva.com/features/) |
| G28 | Semantic writing/grammar/data assistance | Writing/translation/insight/formula adapter contracts exist; local recipes and bounded formulas are not an open-ended language/data model | [Sheets AI features](https://www.canva.com/sheets/), [Visual Suite](https://www.canva.com/visual-suite/) |
| G29 | Actual social scheduling and analytics | Planner/ICS and schedule/cancel contracts exist; missing OAuth account connection, durable execution/retry receipts and live insights dashboards | [Content Planner](https://www.canva.com/help/content-planner/), [planner insights](https://www.canva.com/design-school/resources/master-the-canva-content-planner/) |
| G30 | Print ordering and fulfillment | Print previews/specifications and checkout contract exist; no product pricing/order/payment/shipping integration | [Canva Print](https://www.canva.com/print/) |
| G31 | Live third-party asset/collaboration integrations | Drive/Photos/Slack/Teams gateway code and fixtures exist; missing deployed OAuth consent/refresh, account lifecycle and real-account qualification. Import is currently image-focused/first-100 | [Apps](https://www.canva.com/apps/), [integration features](https://www.canva.com/business/features/apps-integrations/) |
| G32 | Enterprise identity and provisioning | Basic authenticated roles/quotas are implemented in the optional org service; SSO, SCIM, verified-domain/MFA integration, user invitations and unified lifecycle are absent | [Security and SSO](https://www.canva.com/business/features/security-sso/) |
| G33 | Paid subscription lifecycle | Local plan previews and provisioned entitlements exist; checkout, recurring billing, invoices and automated upgrade/downgrade entitlements do not | [Plan comparison](https://www.canva.com/pricing/) |

## Boundaries and exclusions

- Canva's public pages advertise these workflows; this review did not test a logged-in Canva account or certify every plan/region/preview entitlement.
- Drazlix's offline Space editing, presenter view, comments/tasks/history, QR tools, local photo controls and many PDF utilities already exist. They should not be relabeled completely missing.
- OAuth deployment and cloud operations are gaps in the delivered product, even where fixture-tested code exists. Conversely, no live credential can turn a limited recipe engine into semantic AI without a compatible service.
- Do not assume specialist certificate signing, advanced PDF redaction, full Excel parity, arbitrary 3D editing or a specific codec is a core Canva feature without additional evidence. Drazlix may lack them, but that alone does not establish a Canva comparison gap.
- Canva's launches also promote **Affinity and Cavalry**. These are adjacent professional design/motion products, not evidence that their entire toolsets run inside Canva's core editor. Treat ecosystem parity as a separate roadmap. [Latest launches](https://www.canva.com/launches/).

## Suggested next builds

Priority is a Drazlix product judgment, not a Canva requirement:

1. **Cloud foundation and one real AI workflow** — shared identity, projects/assets, managed permissions, durable jobs/usage; qualify one image-generation/editing route with owner-approved credentials and budget.
2. **Bulk Create and shared Forms** — data-field binding, row-based previews/batch jobs, hosted response collection and connected Sheets results. These add distinct workflows beyond the original checklist.
3. **Reusable brand components, custom fonts and accessibility authoring** — linked components, licensed font management, contrast/alt-text/reading-order checks.
4. **Unified publishing** — real website/domain management, social delivery/analytics and email-provider handoff.
5. **Deeper editors and enterprise operation** — multitrack video, file import fidelity, spreadsheet/data connectors, SSO/provisioning/billing and stock licensing.

No application behavior was changed for this comparison. The 25-suite application review remains recorded under R015; this research update uses documentation/link checks rather than claiming another application test run.


## 2026-12-04 implementation follow-up

This file is the research baseline. The subsequent 0.13.0 build adds durable local shared Forms/results-to-Sheets, XLSX sheets/filters/conditional highlights/local refresh, overlapping video tracks, talking recording/audience sessions, supported editable PPTX/PSD/PDF-compatible AI imports, generic flattened DeviceCMYK PDF, common local accounts/projects and local multipage publication/counts. See [LOCAL-COMPLETION.md](LOCAL-COMPLETION.md) and [STATUS.md](STATUS.md) for current supported limits. These updates do not imply lossless imports, cloud hosting, live AI, external delivery or enterprise identity are complete.


The 0.14.0 local engineering follow-up adds larger paged workbooks, safe cross-sheet formulas, basic style/date XLSX round trips, pivot summaries, Space accessibility authoring/semantics and managed common-project ACL/revision/history/session enforcement across nine editors. See [LOCAL-ENGINEERING.md](LOCAL-ENGINEERING.md). This does not close all Excel/accessibility/legacy-service convergence or interoperability gaps.


## 2026-12-04 — Creative workflows implementation

The nine additional categories now have local implementations/first-version coverage described in [WORKFLOW-PLATFORM.md](WORKFLOW-PLATFORM.md): Bulk Create, linked components, licensed fonts, accessibility audit/authoring, draft advertising/reporting, persistent template automation/research, developer APIs/MCP/SDK, shared folders/trash and creator review/free distribution. Live ad delivery, semantic model-driven agents, commercial sales/payouts and broader native-editor/developer/accessibility fidelity remain distinct pending work. This historical comparison is not a claim of full Canva parity.
