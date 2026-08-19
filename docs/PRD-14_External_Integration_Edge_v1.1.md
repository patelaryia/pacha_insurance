## PRD-14 — External Integration Edge (build spec)

> **v1.1, owner-directed V1 expansion 2026-08-03.** Section 0, Section 0.5 and
> PRD-00–13 remain higher authority. Anything underdetermined follows ED-11.

### 14.1 Purpose

Expose a safe, versioned B2B boundary for claim intimation, document intake,
status/requirements reads, incremental synchronisation and outbound events.
External clients use the existing Pacha claim core; this PRD creates no parallel
claim model and no direct external-system write path.

Package: `platform/integration_edge/`, public import `integration_edge`.

### 14.2 Deployment and tenancy boundary

V1 is one insurer deployment. Multiple registered integration clients may act
for that insurer, but there is no shared-row multi-tenant SaaS model. A client
can see only claims it created or claims explicitly granted to it. Cross-client
access is forbidden even when both clients know the same registration plate or
claim number.

Authentication is OAuth 2.0/OIDC through an owner-approved managed identity
provider. Pacha validates issuer, audience, expiry, subject and scopes; it does
not issue passwords, API keys, refresh tokens or sessions. Production routes
remain disabled until the identity provider and claims mapping pass the DPIA
and staging gate.

### 14.3 Data model

```sql
CREATE TABLE integration_clients (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  auth_subject TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL,
  scopes JSONB NOT NULL,
  disclosure_profile TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  disabled_at TIMESTAMPTZ,
  CONSTRAINT ck_integration_clients_status
    CHECK (status IN ('pending','active','disabled'))
);

CREATE TABLE integration_claim_grants (
  id TEXT PRIMARY KEY,
  client_id TEXT NOT NULL REFERENCES integration_clients(id),
  claim_id TEXT NOT NULL REFERENCES claims(id),
  reason TEXT NOT NULL,
  granted_by TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ,
  UNIQUE (client_id, claim_id)
);

CREATE TABLE integration_requests (
  id TEXT PRIMARY KEY,
  client_id TEXT NOT NULL REFERENCES integration_clients(id),
  idempotency_key TEXT NOT NULL,
  operation TEXT NOT NULL,
  request_hash TEXT NOT NULL,
  response_status INT,
  response_ref TEXT,
  created_at TIMESTAMPTZ NOT NULL,
  completed_at TIMESTAMPTZ,
  UNIQUE (client_id, idempotency_key)
);

CREATE TABLE webhook_endpoints (
  id TEXT PRIMARY KEY,
  client_id TEXT NOT NULL REFERENCES integration_clients(id),
  url TEXT NOT NULL,
  status TEXT NOT NULL,
  event_types JSONB NOT NULL,
  signing_secret_ref TEXT NOT NULL,
  previous_secret_ref TEXT,
  previous_secret_expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL,
  CONSTRAINT ck_webhook_endpoints_status
    CHECK (status IN ('pending','active','paused','disabled'))
);

CREATE TABLE webhook_deliveries (
  id TEXT PRIMARY KEY,
  endpoint_id TEXT NOT NULL REFERENCES webhook_endpoints(id),
  event_id TEXT NOT NULL REFERENCES events(id),
  event_type TEXT NOT NULL,
  schema_version INT NOT NULL,
  payload_hash TEXT NOT NULL,
  status TEXT NOT NULL,
  attempts INT NOT NULL DEFAULT 0,
  next_attempt_at TIMESTAMPTZ,
  last_http_status INT,
  last_error_code TEXT,
  created_at TIMESTAMPTZ NOT NULL,
  delivered_at TIMESTAMPTZ,
  UNIQUE (endpoint_id, event_id, schema_version),
  CONSTRAINT ck_webhook_deliveries_status
    CHECK (status IN ('queued','staged','delivering','delivered','failed','dead_letter'))
);
```

Secrets live only in the approved managed secret store. Tables retain secret
references, never secret bytes.

### 14.4 API contract

Base path: `/external/v1`. JSON rejects unknown fields. Mutation requests require
`Idempotency-Key`; replay with the same body returns the recorded response and
replay with a different body returns `409 IDEMPOTENCY_KEY_REUSED`.

| Method and path | Required scope | Contract |
|---|---|---|
| `POST /intimations` | `claims:intimate` | Create one motor intimation and client grant |
| `POST /intimations/{id}/documents` | `documents:write` | Create quarantined upload intent/attachment |
| `GET /claims/{id}/status` | `claims:read` | External status projection only |
| `GET /claims/{id}/requirements` | `claims:read` | Outstanding/received checklist projection |
| `GET /claims` | `claims:read` | Cursor-based client-granted incremental sync |
| `GET /events` | `events:read` | Cursor-based minimal event replay |

`POST /intimations` accepts client reference, policy number, loss date/time,
loss location/narrative, vehicle registration and party contact refs. It does
not accept approval, reserve, settlement, bank, authority or claim-status
values. Amounts, when a later version admits them, are integer KES cents only.

The command invokes PRD-05's intake flow at S1 with `channel='partner_api'`,
then joins S2–S8. Duplicate open/closed-claim checks remain identical to email
intake. A client reference is unique per client; ambiguity never creates two
claims.

### 14.5 External projections

Public claim status is a deliberately smaller enum:

`received | awaiting_information | under_review | assessment | approved |
repair | settlement | completed | declined | withdrawn | action_required`

The mapping from the internal FSM lives in the motor pack and is total: every
internal state maps to exactly one public state. `blocked_reasons` are exposed
only as registered plain-language external reason codes; internal exception,
model, authority and staff details are not returned.

Requirements responses contain only item id, external label, state, due date,
submission channel and rejection reason code. They never expose internal model
confidence or another party's document.

### 14.6 Outbound event contract

Allowlisted V1 types:

- `claim.received@1`
- `claim.status_changed@1`
- `claim.requirements_updated@1`
- `claim.action_required@1`
- `assessment.completed@1`
- `repair.status_changed@1`
- `claim.completed@1`

Envelope:

```json
{
  "id": "event ULID",
  "type": "claim.status_changed",
  "version": 1,
  "occurred_at": "UTC RFC3339",
  "subject_id": "claim ULID",
  "sequence": 42,
  "data": {}
}
```

Payload builders are closed, versioned and disclosure-profile aware. No generic
event-to-JSON serialiser may send event payloads externally. Bank details,
national/KRA/DL identifiers, document bodies/URLs, internal rationale, audit
ledger content and Temporal identifiers are forbidden.

Deliveries send `Pacha-Event-Id`, `Pacha-Timestamp` and
`Pacha-Signature: v1=<HMAC-SHA256(raw_timestamp_dot_body)>`. Consumers are told
to compare in constant time and deduplicate on event id. Timeout, retry cadence,
attempt cap and dead-letter age are config data. A receiver must acknowledge
quickly; delivery never waits for receiver business processing.

Every delivery passes `execute_or_stage` under
`integration.webhook_delivery` (launch L1, max L4). Technical retry is legal
only for a delivery whose receiver returned a proven non-2xx/timeout before any
business acknowledgement; duplicate delivery is expected and safe because the
event id is stable.

### 14.7 Security and operational rules

- Rate limits are per client and config-driven; excess returns `429` with no
  partial mutation.
- Cursor tokens are opaque, signed by a managed KMS key and contain no PII.
- Logs record client, operation, status, latency and refs—not request bodies.
- Uploads follow ED-3 quarantine and malware scanning before PRD-01 ingestion.
- Endpoint URLs require HTTPS and an owner-approved domain; redirect following
  is disabled to prevent SSRF.
- Client disable/revocation takes effect on the next request and pauses pending
  webhook deliveries.
- No external API can resolve review items, promote autonomy, approve/decline a
  claim, move money or call projection adapters.

### 14.8 Acceptance

1. Duplicate intimation with the same client/idempotency key produces one claim;
   altered replay returns 409.
2. A client cannot read a known claim ULID without a live grant (404, not 403).
3. Every internal FSM state maps to one public state; CI rejects incomplete or
   duplicate mappings.
4. An upload is unavailable to PRD-01 until the managed malware-safe result.
5. A webhook payload contains only the registered schema; seeded PII sentinels
   across forbidden fields never appear in body, headers, logs or errors.
6. Duplicate webhook delivery retains one stable event id and receiver-side
   deduplication produces one effect.
7. Signature rotation accepts the current secret and time-bounded previous
   secret; stale timestamps fail.
8. Dead-letter replay is ledgered and uses the original event/schema version.
9. A disabled client loses read/write access and pending delivery within one
   request/event cycle.
10. OpenAPI, runbook, grader map and synthetic integration tests satisfy ED-7.
