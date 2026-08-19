## PRD-15 — Developer Platform and Synthetic Sandbox (build spec)

> **v1.1, owner-directed V1 expansion 2026-08-03.** Higher-authority shared
> decisions and PRD-00–14 win. Anything underdetermined follows ED-11.

### 15.1 Purpose

Make PRD-14 integrable without private engineering support: generated
documentation, managed client onboarding, a PII-free sandbox, webhook testing,
reference clients and a conformance report. This is a developer product, not a
second claims runtime.

Package: `platform/developer_platform/`, public import `developer_platform`.

### 15.2 Surfaces

- versioned OpenAPI for `/external/v1` generated from executable FastAPI models;
- developer guide covering authentication, idempotency, cursors, errors,
  uploads, webhooks, retry/deduplication and versioning;
- authenticated staff integration console for client registration, scope and
  disclosure-profile assignment, endpoint activation, secret rotation,
  delivery inspection and dead-letter replay;
- synthetic sandbox using the same application code and schemas as production;
- webhook test-event sender using explicitly synthetic payloads;
- downloadable Postman collection plus typed Python and TypeScript reference
  clients generated from the pinned OpenAPI; and
- machine-readable conformance report per client implementation.

No public self-service signup exists in V1. A Pacha administrator creates the
managed-identity application and integration-client row after commercial,
security and data-processing approval.

### 15.3 Sandbox contract

Sandbox is `dev` or `staging`, never a mode inside `prod`. It uses synthetic
pack fixtures only, distinct identity audiences, distinct signing secrets,
distinct object storage and visually obvious `sandbox` identifiers. Production
PII, credentials, URLs, claim ids and documents cannot be copied into it.

The sandbox simulates:

- successful motor intimation and duplicate replay;
- document upload and malware-safe/malware-rejected outcomes;
- requirements updates;
- claim status progression;
- action-required events;
- webhook timeout, non-2xx, duplicate delivery and signature rotation; and
- terminal claim completion.

It does not simulate payment execution, bidder operations or a successful
vendor write. Projection examples are labelled fixtures.

### 15.4 Documentation conformance

CI generates OpenAPI and compares it to the committed artifact. Drift fails.
Every documented request/response example validates against the schema. Every
endpoint has one success, authentication, authorisation, validation,
idempotency and rate-limit example where applicable.

The documentation must state:

- all money is integer KES cents;
- all ids are opaque ULIDs;
- consumers must tolerate duplicate/out-of-order webhook delivery;
- no webhook order may be inferred across claims;
- unknown JSON fields are rejected;
- enum additions require a versioned compatibility decision;
- deprecation notice is at least the config-defined support window; and
- support and security-reporting contacts are owner-captured config.

### 15.5 Conformance suite

One command runs against a registered sandbox client and returns a signed JSON
and HTML report containing:

- OAuth audience/scope tests;
- idempotency and altered-replay tests;
- cursor continuation and expiry tests;
- webhook raw-byte signature, timestamp and deduplication tests;
- response-schema and Money-type tests;
- rate-limit/backoff behaviour;
- upload quarantine behaviour; and
- proof that forbidden PII sentinels never crossed the boundary.

The report is evidence, not production approval. Activation still requires the
PRD-14 identity/DPIA/client gates and owner sign-off.

### 15.6 Acceptance

1. A new engineer completes sandbox intimation, upload, status read and verified
   webhook receipt using only the published guide in under 60 minutes.
2. OpenAPI, examples, Postman and generated clients agree byte-for-byte on
   paths, field names and enums.
3. Production credentials and PII are rejected by sandbox configuration tests.
4. Webhook simulator produces duplicate, delayed and invalid-signature cases
   with no production event references.
5. Client secret rotation never displays secret bytes after the one managed
   identity/provider hand-off permitted by that provider.
6. A deliberately non-conformant reference receiver produces a failed report
   naming the exact contract violation.
7. Documentation sitemap, internal links and code samples pass CI; placeholder
   domains, typographical schema drift and stale API versions fail.
