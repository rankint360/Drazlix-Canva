# Local completion work

Historical 0.13.0 baseline: this build completes concrete local workflows that were previously missing or represented only by limited editors. Run `npm start` and open `http://127.0.0.1:8080/hub.html`. The included service needs no third-party API or environment configuration for local use. Create the first owner and sign in; use separate browser contexts for independent participants.

The hosted static Site includes the new browser editors, importers and recording UI. Shared-account/forms/audience features require running the bundled Node service. This is a local service requirement, not a paid external API dependency. Cross-device/public access additionally needs a suitable HTTPS host.

## Delivered workflows

| Area | Working behavior | Deliberate limits |
| --- | --- | --- |
| Shared forms | Create forms, share respondent links, collect validated answers durably, close/reopen, owner/admin results and optional team visibility | Text/email/number/choice fields; link holders can submit while open; no email notifications/file upload field |
| Responses and data | Open response tables in Writing/Sheets; retain a form connector and explicitly refresh responses; replace a sheet from a revised local file | Current sheet engine limits still apply; large response sets require smaller exports/pagination work |
| Excel | Native local OOXML XLSX import/export, up to 12 worksheets, safe formula preservation, sheet selection/persistence | 200 rows × 26 columns per sheet and overall document-size cap; no macros, legacy XLS, native Excel formatting/date interpretation or full Excel formula compatibility |
| Filters/formatting | Contains/equality/numeric filters; persistent conditional highlight rules; underlying data remains intact | Rules apply to the current sheet; no full Excel formatting engine |
| Video | Opt-in independent start times, eight stacking tracks, separate transforms/scale/opacity, overlapping video/graphics, rendered audio mix and existing exports | Existing runtime codec/duration/embedded-media caps apply; legacy sequential projects retain their layout |
| Talking presentations | Record slide output with microphone and optional camera; download playable WebM with repaired duration; notes excluded | Ten-minute cap, browser recording permissions/codecs; slide widgets are posters and embedded media audio is not mixed into this recording |
| Audience sessions | Share slide copies without notes, synchronize slide position, collect questions, moderate visibility, launch polls and show vote counts across browsers | Bundled service, two-second polling, anonymous link participants; not an authenticated election system |
| PPTX | Local slide import into editable text, basic shapes, raster pictures, tables, supported first-series charts and notes | Groups, masters/themes, complex typography, rich effects and unsupported objects require review; warnings are shown; no claim of lossless Office parity |
| PSD | Local PSD v1 visible raster layers become independent editable image blocks; text becomes editable supported-font text | Resource caps; advanced blend/effect/mask/vector fidelity needs review; PSB is not supported |
| AI | PDF-compatible Illustrator documents import through the local PDF engine into editable page/text reconstruction | Not native Illustrator path fidelity; legacy PostScript AI interpretation remains unimplemented and is explicitly rejected |
| CMYK | Real DeviceCMYK raster PDF export from Space, Studio and File Studio; original editable designs remain intact | Generic conversion, flattened output, bounded raster resolution; no printer-specific ICC transform or press certification |
| Local website publishing | Create/edit/unpublish multipage text or design-image sites with navigation and persisted page-request counts | Hosted on the included local service; request counts include bots/reloads, not unique visitors; Internet domains/TLS need infrastructure |
| Common local identity | Password-based owner setup/login, member creation/roles/suspension, HttpOnly sessions shared across editor pages, role/policy checks on common server-held projects | Loopback default, one writer, local credentials; no external SSO/SCIM or automatic unification of the older independent remote services |
| Common shared projects | Shared/private copies, server-side editor/role policy, revision checks, shared export control, editor handoff and prior-draft backups | Controls apply to common server-held records; local/downloaded copies are independent, and existing remote Brand/Team services keep their own authorization |

## Local server operation

`scripts/local-service.cjs` is mounted under `/local/` by the normal preview server. `.local-suite/workspace.json` is private ignored user data. Passwords use salted scrypt hashes; session secrets are server-memory only and cookies are HttpOnly/SameSite Strict. Restart requires login again. Member suspension takes effect on the next server request. JSON writes use atomic replacement and restore prior in-memory state on write failure. Storage is capped at 128 MB; project/form/session limits are enforced.

Use the default loopback service on your own device. For an owned HTTPS reverse proxy, explicitly allow its hostname using `DRAZLIX_LOCAL_HOSTS`; preserve the original Host and Origin. Supply TLS, backups, filesystem permissions and suitable edge rate limits. Do not run multiple writers against the same JSON directory. This is not an enterprise identity/compliance deployment.

The shared project toolbar is opened with **Workspace** in each editor's tool rail. Native local drafts remain separate. Prior drafts are retained in the browser's shared-workspace backup store before cross-editor handoffs; use the Hub recovery action to download backups. Importing a Brand library keeps its approval history unverified and requires disconnecting the separate remote brand service.

## External configuration still required

- Live semantic image/design/writing/audio/video AI: model deployment/provider account, credentials, allowed models and budget, plus real-output qualification. Local recipes do not substitute for these capabilities.
- Actual social delivery, Gmail/email-service handoff: provider OAuth/app registration/scopes and appropriate delivery services. Existing adapter contracts do not establish a live account connection.
- Internet hosting/custom domains: infrastructure, TLS and DNS/domain ownership. Running the included service locally does not publish user sites to the Internet.
- Licensed stock, billing and physical print fulfillment: provider contracts/licenses, payment account/webhooks and supplier/shipping integrations.
- External SSO/SCIM: an identity provider and provisioning integration. The new local member lifecycle is real, but SAML/OIDC/SCIM protocols are not implemented by it; this is engineering **and** external configuration work, not configuration alone.

## Engineering still required independently of external accounts

Lossless Office/Illustrator/Photoshop compatibility, legacy PostScript AI interpretation, full rich-document pagination, broader spreadsheet scale/formats/formulas, advanced PSD/group/master/effect reconstruction, comprehensive accessibility authoring and unified enforcement across all older remote services are not completed by this build. These limits must remain visible rather than being mislabeled as credential blockers. No new licensed content or live generation was introduced.

## Validation

`tests/local-workflows-qa.cjs` covers real XLSX round trips, response collection→Sheets, conditional rules/filters, PPTX objects/notes, PSD layers, PDF-compatible AI text, actual DeviceCMYK streams, overlapping video pixels, microphone recording metadata and two-context audience voting/moderated Q&A. `tests/local-service-qa.cjs` covers credentials/cookies, CSRF, roles, private/shared records, revision conflicts, policies, suspension, validation and durable restart. Both are included with the earlier 25 suites in the default 27-suite runner. Final results and publication receipts belong in Record Register and STATUS.

PSD parsing uses pinned `ag-psd` 34.2.3's upstream browser bundle, with its MIT notice and bundled dependency licenses preserved in `dist/vendor/`. OOXML parsing uses the existing JSZip dependency. There is no runtime CDN dependency or new external API call.


## Subsequent 0.14.0 engineering

Spreadsheet limits and functionality, accessibility and managed cross-editor controls have advanced beyond this baseline. Consult [LOCAL-ENGINEERING.md](LOCAL-ENGINEERING.md) and current STATUS before using the earlier bounds or control descriptions above.
