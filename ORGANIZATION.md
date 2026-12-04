# Premium and organization features — set 12

Open `/organization.html`. This release adds Drazlix plan definitions, a content library and an optional organization control service. The static Site starts in **Local plan preview**. Selecting a preview plan does not upgrade an account, enable a subscription, or establish authenticated permissions. Existing free/local editing tools remain available.

## Drazlix entitlements

These are configurable Drazlix defaults, not a promise of Canva equivalence or a priced subscription:

| Entitlement | Free | Pro | Business | Enterprise |
| --- | --- | --- | --- | --- |
| Monthly connected Apps AI requests | 20 | 200 | 400 | 1,000 |
| Provisioned seats | 1 | 1 | 25 | 250 |
| Managed collections | 1 | 5 | 25 | 100 |
| Expanded original content / size packs | No | Yes | Yes | Yes |
| Team administration / independent review | No | No | Yes | Yes |
| Integration allowlist / link-sharing policy | No | No | No | Yes |

The new library contains 12 editable template variants and 12 original procedural raster artworks, six starter items and 18 premium items. It supplements the earlier Studio library. It is not a licensed commercial stock subscription. All new artwork is code-generated locally; no third-party images/fonts/media were copied. Templates create new editable Space projects; artworks download as PNG. Premium size packs contain three sizes: 1080×1080, 1080×1920, and 1920×1080. Template packs contain editable Space JSON; artwork packs contain PNGs. Proportional resizing may need layout refinement. Existing photo/AI/brand/team tools are linked from the console.

## Organization service

`npm run org:serve` starts loopback port 8798. Configure these server-only environment variables:

- `DRAZLIX_ORGANIZATIONS`: bootstrap array of `{id,name,plan,members:[{id,name,role}]}`. Each organization must include an owner. Roles: owner, admin, designer, reviewer, viewer. At first creation all configured members are active and must fit the plan's seat allowance. This bootstrap is only used for a new store; changing it does not overwrite existing organizations.
- `DRAZLIX_ORG_MEMBERS`: authentication array of `{id,orgId,token}`. Use unique randomly generated tokens of at least 24 characters. Provider gateway identities use a separate secret with the same member binding and `gateway:true`. Do not give gateway tokens to browser users.
- `DRAZLIX_ORG_ORIGINS`: exact comma-separated browser origins. Default `http://127.0.0.1:8080`.
- `DRAZLIX_ORG_PORT`: optional loopback port.

Configuration and credentials must stay outside source control. `.org-space/organizations.json` contains private organization state and is ignored. The durable JSON store uses synchronous read/clone/write/atomic rename within one service process. Run a single organization-service writer per directory; there is no distributed locking, database replication or high availability. Files are created with restrictive mode where the host supports it; configure Windows ACLs and encrypted storage yourself. Plan changes and new identity provisioning require an administrator-managed migration of the stopped service/store; no self-service upgrade or billing webhook is enabled.

Browser tokens are kept in memory and cleared on reload/disconnect. Requests are authorized against the token's configured organization/member; browser-supplied tenant/role/actor fields cannot change that binding. Connected data is cleared from view on failed access. Role changes, suspension, revision conflicts and last-owner protection are enforced server-side. Seat limits govern reactivation. Administrators cannot grant owner/admin privileges; owners can. Pending content requires a different authorized reviewer. Authenticated audit export retains the last 1,000 server events; it is not an immutable compliance archive.

Deploy behind your own HTTPS reverse proxy with managed secrets, rate limits, TLS and identity lifecycle controls. No managed organization backend is deployed with the static Site. SAML/OIDC SSO, SCIM, verified domains, MFA enforcement, billing, delegated invite emails, compliance certification and licensed stock integrations are **not implemented**. The UI identifies those states explicitly.

## Enforcing usage and policy in the Apps gateway

Start the organization service first. Set `DRAZLIX_ORG_URL` on `scripts/apps-gateway.cjs` to the organization service origin, and add `orgToken` to each `DRAZLIX_APPS_MEMBERS` member. This server-only secret must match a `gateway:true` identity bound to the appropriate organization and member. With an organization URL configured, a missing/unrecognized org token fails closed; it never falls back to a local preview plan. The gateway's browser member token and its server-only organization token are different credentials.

Before provider calls, the organization service checks membership, role, integration allowlist and sharing policy. Generation reserves one AI request atomically before provider execution. A completed request is marked completed. Failed/unknown provider outcomes remain counted as uncertain/reserved; they are not automatically refunded because the provider may have charged. Usage resets by UTC calendar month, across all generating members of the organization. Previous reservations remain durable; reusing an old request ID after gateway restart is rejected before a second provider call. In-process duplicate requests continue to reuse the Apps gateway receipt. No prompts, provider keys or generated media are stored in the organization ledger. Request IDs and actor IDs are stored.

Policies apply to this bound Apps gateway. They do not secure separate legacy adapters, local tools, downloaded content, existing Brand/Team services or arbitrary third-party sharing. Link-domain controls apply to explicitly shared HTTPS design links in Slack/Teams; they are not comprehensive DLP. Existing Brand and Team services retain their separate authorization/configuration. The console links to them without asserting unified identity or synchronized ACLs.

## API and files

POST JSON with bearer authorization to `/v1/org/read`, `/v1/org/change`, `/v1/org/content`. Read returns plan, entitlements, revision, permitted content, own/all membership according to role, policy, monthly usage and admin audit. Change requires the current `revision` and one action:

- `member`: provisioned `id`, `role`, `active`.
- `content`: catalog `itemId`, `title`, `collection` creates a draft.
- `review`: content `id`, `status` pending/approved/rejected with independent-review checks.
- `policy`: `allowedApps`, `externalSharing`, `domains` (Enterprise administrator only).

Content requests use catalog `itemId` and optional `feature:"size-pack"`; the service checks plan access before returning a recipe. Gateway-only routes `/v1/org/reserve` and `/v1/org/finish` cannot be called with a browser member token. The service authenticates the gateway identity's bound organization; it does not accept a tenant ID from the request.

The original recipe code ships in the public repository. UI plan restrictions and server recipe delivery are not DRM or a way to protect licensed third-party binaries. Use a protected asset service and appropriate licenses for future commercial stock. Local preview collection data is separate from connected organization records and cannot become an authenticated approval history.

Core files: `dist/org-core.js`, `organization.html/css/js`, `scripts/org-store.cjs`, `org-server.cjs`, `org-client.cjs`, and the optional organization hook in `scripts/apps-gateway.cjs`. No new dependencies.

## Validation and reference

Run `node tests/run.cjs org-qa.cjs org-service-qa.cjs apps-qa.cjs apps-service-qa.cjs` with `DRAZLIX_BROWSER_CHANNEL=msedge` where needed. Coverage includes local plan preview/persistence, catalog gating, editable project handoff, ZIP export, collection drafts, security disclosures, session clearing, responsive layout, server RBAC, independent approvals, revocation, tenant isolation, conflict protection, durable audit and quota denial before provider egress. Live billing/SSO/stock/AI accounts are not exercised.

Canva's current [plan comparison](https://www.canva.com/pricing/) and [Pro/Business/Enterprise overview](https://www.canva.com/learn/canva-pro-vs-canva-enterprise/) informed the feature categories. Canva's terms, prices, stock rights, AI allowances and exact entitlements belong to Canva and may change independently of this implementation.
