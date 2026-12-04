# Apps Marketplace — set 11

Open `/apps.html`. Four local creative apps launch Mockup Studio, QR Maker, TypeCraft and Photo Enhance. Search/category/install filters and reviewed extension manifests persist on this browser. Installation is a shortcut and permission review, not a paid subscription. Uninstalling removes the shortcut; provider account grants must also be revoked with that provider.

Google Drive lists/imports PNG, JPEG and WebP. Google Photos uses a Picker session, then lists/imports only images selected in that session. Imported/generated images are decoded, checked and previewed before download or explicit creation of a separate editable Space design. Existing designs are preserved. YouTube accepts a strict video ID or standard URL and creates a privacy-enhanced embed only after consent; no video downloading or API metadata lookup is implemented.

Slack and Teams use administrator-authorized channel lists and explicit message/link consent. The gateway sends to those channels only. OpenAI Images and Vertex Imagen generate one image per explicit request. Provider credentials, billing, scopes and access remain the customer's responsibility. No live account/provider is configured on the hosted static Site.

## Optional reference gateway

`npm run apps:serve` starts `scripts/apps-gateway.cjs` on loopback 8797. Run behind your own HTTPS reverse proxy for hosted use. Set `DRAZLIX_APPS_ORIGINS` to exact comma-separated frontend origins; default is `http://127.0.0.1:8080`. Set `DRAZLIX_APPS_MEMBERS` to a server-only JSON object mapping member keys to `{id, token, providers}`. Member tokens must have at least 24 characters and should be randomly generated. Never commit configuration or put provider keys in the page. The browser stores its gateway token in memory only; reload/disconnect clears it. Arbitrary extension endpoints cannot receive a gateway's token.

Provider entries:

- `drive` / `photos`: `{token}` with appropriately authorized Google OAuth access token. Photos requires Picker scope. Drive uses existing account access and does not request broad scopes itself.
- `slack`: `{token, channels:[{id,name}]}` with conversations explicitly authorized by an administrator and `chat:write` scope.
- `teams`: `{token, channels:[{id,name,teamId}]}` with delegated Graph channel-message permission and actual channel access. This is ordinary user-authorized messaging, not migration permissions.
- `openai`: `{token,model}` with an enabled `gpt-image-*` model. DALL·E 2/3 were retired; the adapter deliberately does not request them.
- `imagen`: `{token,project,location,model}` with a regional Vertex endpoint, enabled Imagen model and authorized Google access token.

No OAuth consent/refresh service, account provisioning, gateway hosting, durable receipts, managed secrets, moderation policy or provider certification is delivered. Expiring provider tokens must be replaced securely. Configure scopes/quotas and production egress restrictions before deployment. Idempotency receipts and Photos selections are process-memory only: do not automatically retry uncertain paid/send requests after a restart; reconcile provider receipts first. Requests have a 40-second provider timeout, bounded sizes, 30 requests/member/minute, fixed provider hosts and per-member provider access. Gateway error responses omit provider secrets. Fixture tests make no paid calls and send no actual messages.

## Gateway contract

POST `/v1/apps/{operation}`, JSON, `Authorization: Bearer <member-token>`. Responses use JSON. Discovery returns `{apps:[providerId]}`. Operations:

| Operation | Request fields besides `app` | Result |
| --- | --- | --- |
| capabilities | none | `apps` list |
| list | Photos `sessionId` when applicable | `items:[{id,name}]` (first 100) |
| picker | none | `sessionId,pickerUrl` |
| import | `id`, Photos `sessionId` | `image` data URL |
| destinations | none | `items:[{id,name}]` |
| share | `target,prompt,link,requestId` | `receipt` accepted request ID |
| generate | `prompt,requestId` | `image` data URL or extension `text` |

Sharing/generation request IDs are UUIDs. Repeated identical requests reuse the in-process promise/receipt; changed payloads with the same ID are rejected. Downloads are raster-only; no untrusted HTML/SVG/script is rendered. Provider status is accepted, not proof that a recipient read a message.

## Declarative extensions

Import a JSON file under 10 KB with `{schema:"drazlix-app-1",id:"ext-example",name:"Example",description:"Your workflow",endpoint:"https://your-server.example",terms:"https://your-server.example/terms",output:"image"}` (`output` may also be `text`). Review permissions, install, then connect directly to that extension endpoint using a token issued for it. Implement capabilities and generate routes above. Built-in IDs cannot be overridden. No remote executable code, iframe apps, extension store billing/review backend or arbitrary capability escalation is supported. A custom manifest is unverified; only metadata and a typed prompt workflow are supported.

## Verification and provider references

`node tests/run.cjs apps-qa.cjs apps-service-qa.cjs`, with `DRAZLIX_BROWSER_CHANNEL=msedge` where needed. QA covers marketplace persistence, filtering, responsive layout, QR deep link, YouTube consent, session clearing, invalid manifests/URLs/signatures, member auth/CORS, channel authorization, request deduplication and all six provider request shapes. External integrations are fixture-tested, not live-qualified.

- [Google Photos Picker sessions](https://developers.google.com/photos/picker/guides/sessions)
- [Google Photos selected items](https://developers.google.com/photos/picker/reference/rest/v1/mediaItems/list)
- [Drive download guide](https://developers.google.com/workspace/drive/api/guides/manage-downloads)
- [Slack message API](https://docs.slack.dev/reference/methods/chat.postMessage/)
- [Teams channel messages](https://learn.microsoft.com/en-us/graph/api/channel-post-messages?view=graph-rest-1.0)
- [YouTube privacy-enhanced embedding](https://support.google.com/youtube/answer/171780)
- [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)
- [Vertex Imagen API](https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/imagen-api)

## Review fixes (0.12.1)

Gateway connection attempts are isolated by epoch; errors appear inside the dialog and tokens clear after failure. Unchanged failed/uncertain actions reuse their request ID when retried. To deliberately request another operation, use Start a new request, reconcile any uncertain provider receipt/cost first, then confirm consent again. Concurrent workflow requests are blocked; extension outputs must match their manifest type. YouTube remains consented embedding only, without a metadata API.
