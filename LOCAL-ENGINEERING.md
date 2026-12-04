# Local engineering update — 0.14.0

This build advances the three requested priorities without third-party services. Run `npm start`; shared projects use the bundled local workspace. The owner-private static Site serves browser tools but does not run the Node backend.

## Spreadsheets

- Up to 32 worksheets, 10,000 rows and 100 columns (A–CV) per worksheet, 200,000 stored cells per workbook and 20 MB per compact Words document (40 MB editable JSON file-import cap, to allow pretty-printed exports). Revision stacks are capped at 40 MB. These are bounded product limits, not Excel parity. The 100-row × 12-column grid window limits DOM work; cell-address navigation and keyboard arrows retain logical coordinates and one cell in the tab sequence.
- Add, duplicate, rename and delete sheets; Undo/Redo and browser persistence. Rename updates explicit references and pivot source names. Deleting a referenced sheet yields `#REF!`; a retained local draft can be restored with Undo.
- Cross-sheet and quoted-sheet references, absolute-reference syntax, arithmetic, comparisons, concatenation, boolean values, lazy IF/IFERROR, SUM/AVERAGE/COUNT/COUNTA/MIN/MAX/ROUND/ABS, AND/OR/NOT, CONCAT/LEN/UPPER/LOWER/TRIM and SUMIF/COUNTIF. Calculation budgets, cycles, invalid references and unsupported functions return errors. No eval, macros, executable provider code or network functions.
- Tab-separated table paste at the selected cell; per-sheet value filters and conditional highlights; numeric, percentage and Excel-serial date display; cell text/fill colors and bold.
- XLSX supports A–CV and the expanded sheet bounds. Basic colors, solid fills, bold and supported number/date formats round-trip through OOXML styles. Numeric cells export as numeric values; formulas remain formulas. The 1900/1904 date-system flag is retained. Complex custom formatting, themes, merged cells, Excel shared/array formulas, charts, macros and legacy binary XLS are not losslessly supported.
- Grouped Sum/Count/Average pivot summaries create a normal sheet with a refreshable source definition. Refresh is explicit; summaries are not full Excel PivotTables. Source formulas referencing other sheets and advanced filtering/relationships require further pivot work.

CSV and local-file/form refresh remain available. Hub response tables and linked Sheets refresh use explicit 1,000-response pages so large forms do not overflow a single sheet. Import limits fail visibly; there is no external data connector account or background refresh service. Filters and formatting are local workbook features, not provider operations.

## Accessibility

All main suite pages have a keyboard-accessible Accessibility dialog, visible focus treatment, a skip link when a main region exists, and reduced-motion preference support. Preferences affect editor motion in this browser; they do not rewrite exported animations.

Space has a design-authoring panel for document language, object text alternatives, decorative marking, heading levels and reading order. Metadata survives typed document validation, persistence and editable project export. HTML uses supported language/heading/image and data-table semantics and logical DOM reading order while retaining visual stacking. SVG includes supported labels/decorative attributes and page labels. Raster exports do not preserve semantics; the current PDF path is not a tagged accessible-PDF export.

The checker reports missing alternatives on image/chart/drawing/model/video blocks and text contrast against declared solid backgrounds, using 4.5:1 normal-text and 3:1 large-text thresholds. Transparency, overlap, text in images, media captions, meaningful descriptions, keyboard interaction and screen-reader behavior require human review. It is not WCAG certification, automatic remediation or a full accessibility audit. Studio/Photo/Video do not yet have the same design-semantic authoring as Space.

## Unified local shared-project controls

One local account/session and member directory serve all nine common editors: Studio, Photo, Video, Space, Words, Brand, Team, Files and Code. This is a concrete shared-project workflow, not a new identity provider.

- Open managed projects from the Hub. Editors fetch the authorized latest server copy, retain a prior-draft backup, show account/role, save new revisions to the same project and reject stale writes.
- Project owners/admins choose workspace visibility and assigned editors. Viewers cannot edit even when assigned accidentally; only active editable members can be assigned. Sharing changes use revisions and immediately affect server access.
- Common read, edit, export, history and restore endpoints enforce identity, project visibility, enabled-editor policy and roles on the server. Export returns the saved server version only when permitted.
- Managed editor pages recheck access every two seconds and on workspace actions. They block native editing in read-only mode and hide/inert the managed workspace when authorization is lost, disabled or unavailable. A server outage fails closed for managed access. Backend enforcement remains authoritative; browser controls are not DRM.
- Up to ten prior content versions, capped at 20 MB per project's history, can be restored as a new content revision. Restore keeps current sharing/ACL settings. Large histories may retain fewer than ten versions.
- Password changes verify the current password, use a fresh salted scrypt hash and revoke all sessions for that user. Role/active changes revoke affected member sessions, including after later reactivation.
- Hub provides access/version management and password-change UI. Native local tools remain available outside managed-project mode. Downloaded or already stored local copies are independent and cannot be remotely revoked.

The old separate remote Brand, Team, Space, organization and provider services still retain their own authorization protocols. Common managed copies do not turn local simulated approvals into authenticated remote approvals, and opening a Brand/Team copy requires disconnecting its separate remote service. Converging those older services on one identity/ACL/quota model remains engineering, not a missing credential.

## Validation and remaining work

`tests/engineering-qa.cjs` adds browser checks for larger paged sheets, lazy/cross-sheet formulas, workbook rename/pivot/style persistence and actual XLSX round trips; accessibility contrast/metadata/reading order/export semantics/reduced motion; nine-editor backend permission/revision/history/export checks and native managed loading/saving. It tests revocation and password rotation using local fixtures. The default runner now has 28 suites. Final results and publication receipts are recorded in Record Register and STATUS.

Remaining local engineering includes broader Excel compatibility and formula/reference-edit semantics, accessibility authoring across the other editors and tagged PDF, convergence of older service identities/quotas, custom font/component management, rich-document pagination and deeper Office/Illustrator/Photoshop fidelity. Lossless interoperability and full WCAG conformance are not claimed. External dependencies remain the providers/accounts/infrastructure listed in [LOCAL-COMPLETION.md](LOCAL-COMPLETION.md).
