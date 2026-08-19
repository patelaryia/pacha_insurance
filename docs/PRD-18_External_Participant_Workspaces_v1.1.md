## PRD-18 — External Participant Workspaces (build spec)

> **v1.1, owner-directed V1 expansion 2026-08-03.** Higher-authority shared
> decisions and PRD-00–17 win. Anything underdetermined follows ED-11.

### 18.1 Purpose

Provide bounded, role-specific workspaces for claimants, brokers, assessors and
garages using PRD-14 and PRD-16. Each participant sees the minimum information
and actions needed for its claim role. This is not a canonical-claim viewer,
staff console, bidder portal or financial approval system.

Package: `platform/participant_workspaces/`, public import
`participant_workspaces`. External frontend is a separate bundle from the staff
console and shares only approved design-system primitives.

### 18.2 Access model

```sql
CREATE TABLE participant_access_grants (
  id TEXT PRIMARY KEY,
  claim_id TEXT NOT NULL REFERENCES claims(id),
  party_id TEXT NOT NULL REFERENCES parties(id),
  auth_subject TEXT NOT NULL,
  workspace_role TEXT NOT NULL,
  status TEXT NOT NULL,
  granted_by TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  expires_at TIMESTAMPTZ,
  revoked_at TIMESTAMPTZ,
  UNIQUE (claim_id, party_id, auth_subject, workspace_role),
  CONSTRAINT ck_participant_workspace_role
    CHECK (workspace_role IN ('claimant','broker','assessor','garage')),
  CONSTRAINT ck_participant_grant_status
    CHECK (status IN ('pending','active','revoked','expired'))
);
```

Grant creation requires an exact existing claim party and managed-identity
subject. Email/name similarity never creates a grant. Ambiguity becomes
`EXCEPTION{participant_identity_ambiguous}`. Revocation takes effect on the next
request and cancels open capture sessions for that grant.

Every route loads the grant first and then calls PRD-14 projections or existing
package public services. Workspaces never query claim tables directly.

### 18.3 Shared experience

All roles receive:

- public claim reference and plain-language status;
- role-appropriate next action and due date;
- requirements they are responsible for;
- their own submissions and rejection/re-capture reasons;
- responsible claims-handler contact channel; and
- a chronological external timeline built from allowlisted event projections.

No role receives KRA PIN, national/DL number, bank details, authority bands,
internal notes, review items, model rationale/confidence, audit ledger,
integration health, another vendor's commercial data or other-party contact
details unless an explicit higher-authority contract requires it.

### 18.4 Role contracts

**Claimant** may complete PRD-16 sessions, view public status/requirements and
download customer-addressed documents explicitly released through AR-3. It
cannot accept a settlement, change bank details, reopen, withdraw, approve or
decline in V1.

**Broker** may create an intimation, submit evidence for an authorised client,
view status/requirements and receive released broker communications. It cannot
see internal coverage reasoning, another broker's claims or exercise claim
authority.

**Assessor** may view its dispatch brief and allowlisted attachments, acknowledge
dispatch, ask a structured clarification and upload its report. It cannot see
competing assessors, reserve, savings ledger, approval note or settlement.

**Garage** may view a released authority/LPO addressed to it, report repair
milestones, complete PRD-16 repair-photo capture and upload its invoice. It
cannot see supplier prices, other garages, assessor reasoning, reserves or
payment approval/status beyond `invoice_received | invoice_query | handed_to_finance`.

Every external mutation is attributed to the grant/party/managed subject,
idempotent and passed to the owning PRD service. Participant actions never
write claim state directly and never bypass `execute_or_stage` for outbound or
side-effectful consequences.

### 18.5 Projection configuration

The motor pack contains one closed disclosure manifest per role and projection
version. Each row names source path/event, external label, transformation,
minimum verification and PII class. Startup refuses unknown paths, wildcard
paths, missing PII classes or manifests that include a hard-forbidden category.

Downloads use short-lived managed-object-store URLs issued only after each
authorisation check. URLs and document bytes never appear in Temporal history
or outbound webhook payloads. Download access is ledgered.

### 18.6 Communications and notifications

Email remains authoritative for customer-facing released communications in V1.
Workspace notifications are pointers such as “new action available”, not copies
of claim facts. Claim-party email still uses AR-3. Staff notification uses AR-5.
PRD-14 webhooks may notify an authorised broker system using its minimal schema.

There is no free-form participant chat in V1. Clarifications are structured and
become an attributed communication/timeline event to avoid an ungoverned second
mailbox.

### 18.7 Security and accessibility

- Managed external identity only; no local credentials or magic links.
- 404 for absent/revoked/wrong-role grants.
- CSP, frame-ancestor restriction, CSRF protection where applicable, secure
  cookies only if issued by the managed identity integration, and no third-party
  analytics on authenticated pages.
- WCAG 2.2 AA and low-bandwidth/mobile support.
- All projection and download access is logged by user, grant, claim and field or
  artifact reference.
- Participant routes are separately rate-limited from staff and integration APIs.

### 18.8 Acceptance

1. Four synthetic identities see exactly their role manifest; cross-role and
   cross-claim matrix tests return 404.
2. Claimant submits a missing document; broker sees the requirement update but
   cannot download claimant-only content unless its manifest permits it.
3. Assessor uploads a report and cannot enumerate competing assessor parties or
   savings/reserve data.
4. Garage reports completion and uploads invoice; this invokes PRD-10 services
   once under duplicate submission and exposes no payment approval controls.
5. Revocation terminates access and open capture sessions within one request
   cycle; previously issued download URL expires within the configured window.
6. Seeded forbidden PII and internal rationale never appear in HTML, API,
   browser logs, telemetry, webhook or accessibility tree.
7. Every participant mutation is attributable and replay-safe; no direct claim
   table mutation path exists.
8. Keyboard, screen-reader, 200% zoom and low-bandwidth scripts pass for every
   role's critical path.
9. No bidder, funds-transfer, approval-authority or autonomy-promotion route is
   present in generated OpenAPI or frontend bundles.
