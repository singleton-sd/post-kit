# Architecture overview

PostKit is a reusable, multi-tenant transactional email platform. Trusted
server-side consumers (backends, marketing sites, admin apps, server actions,
background jobs) call PostKit rather than talking to an email vendor
directly.

This page is the narrative entry point. Per
[`docs/github-source-of-truth.md`](../github-source-of-truth.md) section 1,
repository documentation is the authoritative store for this kind of
technical knowledge. For the full list of docs, see
[`docs/README.md`](../README.md).

Companion pages:

- [`request-lifecycle.md`](./request-lifecycle.md) — what happens inside a
  single `POST /emails/send` call.
- [`template-lifecycle.md`](./template-lifecycle.md) — how a template gets
  from a consumer repository into Blob Storage.
- [`multi-tenant-security.md`](./multi-tenant-security.md) — tenant
  resolution, environment separation, and the credential boundary.

## System shape

```text
Trusted consumer (server-side only)
        |
        |  @singleton-sd/post-kit-client
        |  POST {endpoint}/emails/send
        |  Authorization: Bearer <token>
        |  (MCP clients: POST {endpoint}/mcp — same Bearer map; see guides/mcp.md)
        v
PostKit Functions API — apps/api (Azure Functions, anonymous authLevel)
        |
        +--> ensureAppConfiguration()  App Configuration + Key Vault refs -> process.env
        |
        +--> TenantResolver (ApiKeyTenantResolver)
        |        token -> { tenantId, environment }   via TENANT_KEY_MAP
        |
        +--> TemplateStore (BlobTemplateStore, Azure Blob Storage)
        |        tenants/{tenantId}/{environment}/templates/{templateKey}/
        |          template.html + metadata.json
        |        list() discovers template keys for MCP / tooling
        |
        +--> TemplateApplicationService (shared REST + MCP)
        |        branding + request variables merge, required-variable check
        |        Handlebars.compile(subject) / Handlebars.compile(templateHtml)
        |
        v
@singleton-sd/post-kit-email  ->  EmailProvider
        |                            development (in-memory sink)
        |                            forward-email (live send)
        v
Forward Email  ->  per-tenant mail domains
```

Every response — success or failure — carries `X-Correlation-Id`, and every
error body carries `correlationId` plus a stable `PostKitErrorCode`. MCP tool
calls reuse the same template validation/render path; they never invoke the
email provider in iteration 1.

## Package ownership

| Workspace                  | npm name                            | Role                                                                                                                                      | Must not                                                                                                              |
| -------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `apps/api`                 | private (`@singleton-sd/post-kit-api`, not published) | HTTP surface on Azure Functions: `POST /emails/send`, `POST /contact`, `GET /health`, `POST /mcp` (stateless MCP adapter). Owns tenant resolution, template loading, rendering, and telemetry. | Be imported by packages; accept `tenantId` from a request body; read template *source* files (it loads compiled artifacts only). |
| `packages/post-kit-types`  | `@singleton-sd/post-kit-types`      | Shared contracts only: `SendRequest`/`SendResponse`, `PostKitErrorCode`, `PostKitErrorResponse`, `TenantContext`, `TenantEnvironment`, `TenantBranding`, template source/manifest types, `TEMPLATE_SCHEMA_VERSION`. | Contain runtime code — it has zero runtime dependencies and exports only types, type aliases, and one enum plus one const. |
| `packages/post-kit-client` | `@singleton-sd/post-kit-client`     | Thin typed `PostKitClient` for trusted server callers: builds `POST {endpoint}/emails/send` with a Bearer token, maps HTTP and network failures to `PostKitRequestError`, default 30s timeout. | Ship into browser bundles holding a long-lived API key; re-implement template logic.                                  |
| `packages/post-kit-compiler`| `@singleton-sd/post-kit-compiler`   | Compile a template source directory (`template.json`, `metadata.json`, `preview.json`) into a `CompiledTemplate`: metadata validation, preview-variable coverage, EmailBuilder.js HTML render, Handlebars validation render, SHA-256 content hash. | Talk to Azure or the network; substitute real variable values into the stored HTML (placeholders are preserved for send time). |
| `packages/post-kit-publisher`| `@singleton-sd/post-kit-publisher` | Compile a templates directory and upload artifacts to Blob Storage under the canonical tenant path. Exposes the `post-kit-publish` CLI. Fail-fast: if any template fails to compile, nothing is uploaded. | Accept unvalidated tenant/environment/template/storage-account values — all four go through `path-safety` assertions.  |
| `packages/post-kit-email`  | `@singleton-sd/post-kit-email`      | Provider abstraction and delivery: `EmailProvider`, `createEmailProvider`, `DevelopmentEmailProvider`, `ForwardEmailProvider`, header sanitisation, contact-email helpers, and Forward Email domain provisioning (`post-kit-email-provision`). | Know about tenants, templates, or HTTP request shapes.                                                                |
| `packages/post-kit-editor` | `@singleton-sd/post-kit-editor`     | React admin editor for Git-backed template source (`template.json`, `metadata.json`, `preview.json`) using EmailBuilder.js. Published for embedding in consumer admin UIs. | Act as a central multi-tenant CMS; talk to Azure or the PostKit API at send time.                                    |

Packages must not reach into app internals. Public package APIs are explicit
and minimal — for example `post-kit-publisher` only exports `.`, so its
test-only client seam is unreachable from the published surface.

Public `@singleton-sd/post-kit-*` packages (including client and editor) are
on npmjs. `release.yml` commits version bumps and `CHANGELOG.md` to `main`
via the **singleton-release** GitHub App, then publishes via **Trusted
Publishing (OIDC)** (no `NPM_TOKEN`); maintainer checklist:
[`SETUP.md`](../../SETUP.md) §6.

## Not yet implemented

State these plainly rather than assuming them:

- **Additional delivery providers, per-tenant send rate limiting, recipient
  allowlisting, and signed webhooks** — not implemented; see
  [`multi-tenant-security.md`](./multi-tenant-security.md) and
  [#6](https://github.com/singleton-sd/post-kit/issues/6).
- **Tenant branding storage** — the send handler merges a `TenantBranding`
  object into template variables, but the default `resolveBranding`
  implementation returns `{}`. There is no branding store yet.

## Consumers

Consumers call PostKit from **trusted server-side** code. Browser code must
never contain long-lived PostKit credentials — a public form should POST to
the consumer's own server endpoint, which then calls PostKit with
`PostKitClient`.

No database is required. Compiled template content lives in Azure Blob
Storage outside the API deployment; template source is Git-backed in consumer
repositories and published by CI.

## Deployment

Target subscription **display name** `SSD Post Kit` (docs short name
`ssd-post-kit`), ID `9b6fc2b1-064a-4eb2-81fe-0aa8c7c751b5`, Entra tenant
`9a0e57d7-e58e-4e8b-814d-037cd7d9015c`. See [`SETUP.md`](../../SETUP.md) §5
and [#120](https://github.com/singleton-sd/post-kit/issues/120). Resource
group: `rg-postkit-prod-ae` (not legacy `rg-ssd-global`).

| Component         | Host                                     | Notes                                                          |
| ----------------- | ---------------------------------------- | -------------------------------------------------------------- |
| API               | Azure Function App `ssd-postkit-api-prod-ae` | Plan `ssd-postkit-plan-prod-ae` (Y1 Consumption)            |
| Storage           | `ssdpostkitstprodae`                     | Function App storage                                           |
| Template storage  | `TEMPLATE_STORAGE_ACCOUNT` / `TEMPLATE_STORAGE_CONTAINER` (default `templates`) | Read with `DefaultAzureCredential`         |
| Send idempotency  | `IDEMPOTENCY_STORAGE_ACCOUNT` (falls back to template account) / container `idempotency` | Blob ledger; see [`send-idempotency.md`](./send-idempotency.md) |
| Send timeout/retry | `SEND_PROVIDER_TIMEOUT_MS` / `SEND_MAX_ATTEMPTS` (idempotency-gated) | See [`send-timeout-retry.md`](./send-timeout-retry.md) |
| App configuration | `ssd-postkit-appcs-prod-ae`              | Free SKU (3/region/sub; 1k req/day; 10 MB); non-secret settings + Key Vault references |
| Secrets           | Key Vault `ssd-postkit-kv-prod-ae` | In `rg-postkit-prod-ae` on subscription `SSD Post Kit` |
| Packages          | npmjs public `@singleton-sd/post-kit-*`  | Trusted Publishing (OIDC) from `release.yml` — see [`SETUP.md`](../../SETUP.md) §6 |

CI is `Lint / test / build / verify` on every PR. Live email-domain branding
validation is a separate scheduled workflow (not required on PRs); see
[`docs/email-forward-email.md`](../email-forward-email.md). There are no PR
preview environments in v1. OIDC → Key Vault is the secrets path; GitHub
Secrets are forbidden. IDs and human gates: [`SETUP.md`](../../SETUP.md),
pipelines: [`docs/pr-pipelines.md`](../pr-pipelines.md).
