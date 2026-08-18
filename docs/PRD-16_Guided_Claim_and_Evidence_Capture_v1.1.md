## PRD-16 — Guided Claim and Evidence Capture (build spec)

> **v1.1, owner-directed V1 expansion 2026-08-03.** Higher-authority shared
> decisions and PRD-00–15 win. Anything underdetermined follows ED-11.

### 16.1 Purpose

Give claimants and brokers a mobile-first, resumable path to submit structured
intimation facts, documents and complete motor-photo sets. The capture kit feeds
PRD-14 and the existing document/intake pipeline; it is not a general claimant
portal and does not decide coverage or claim outcome.

Package: `platform/capture_kit/`, public import `capture_kit`. Frontend route:
`/capture/{session_id}` in a separately built external bundle, not the staff
console bundle.

### 16.2 Identity and session boundary

The actor authenticates through the owner-approved managed external identity
provider. The URL's session ULID is a locator, not a credential. Pacha builds no
magic-link token, password, OTP or session store. A session is bound to exactly
one claim or one not-yet-created intimation, one integration client and one
managed identity subject. Mismatch returns 404 and creates a security event.

Session expiry, maximum upload size/count and resend/recovery process are pack
configuration. Expiry does not delete already accepted immutable evidence.

### 16.3 Data model

```sql
CREATE TABLE capture_sessions (
  id TEXT PRIMARY KEY,
  client_id TEXT NOT NULL REFERENCES integration_clients(id),
  claim_id TEXT REFERENCES claims(id),
  intimation_request_id TEXT REFERENCES integration_requests(id),
  auth_subject TEXT NOT NULL,
  purpose TEXT NOT NULL,
  status TEXT NOT NULL,
  checklist_version TEXT NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  submitted_at TIMESTAMPTZ,
  CONSTRAINT ck_capture_sessions_purpose
    CHECK (purpose IN ('intimation','claim_documents','vehicle_photos','repair_completion')),
  CONSTRAINT ck_capture_sessions_status
    CHECK (status IN ('open','submitted','expired','revoked')),
  CONSTRAINT ck_capture_sessions_subject
    CHECK ((claim_id IS NOT NULL) <> (intimation_request_id IS NOT NULL))
);

CREATE TABLE capture_items (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL REFERENCES capture_sessions(id),
  item_key TEXT NOT NULL,
  kind TEXT NOT NULL,
  status TEXT NOT NULL,
  rejection_code TEXT,
  value_ref TEXT,
  created_at TIMESTAMPTZ NOT NULL,
  submitted_at TIMESTAMPTZ,
  UNIQUE (session_id, item_key),
  CONSTRAINT ck_capture_items_kind
    CHECK (kind IN ('field','document','photo','attestation')),
  CONSTRAINT ck_capture_items_status
    CHECK (status IN ('required','in_progress','quarantined','accepted','rejected','waived'))
);

CREATE TABLE capture_uploads (
  id TEXT PRIMARY KEY,
  capture_item_id TEXT NOT NULL REFERENCES capture_items(id),
  blob_key TEXT NOT NULL UNIQUE,
  sha256 TEXT NOT NULL,
  mime TEXT NOT NULL,
  byte_size BIGINT NOT NULL,
  malware_status TEXT NOT NULL,
  quality_status TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  accepted_at TIMESTAMPTZ,
  CONSTRAINT ck_capture_uploads_malware
    CHECK (malware_status IN ('pending','safe','malicious','failed')),
  CONSTRAINT ck_capture_uploads_quality
    CHECK (quality_status IN ('pending','accepted','rejected'))
);
```

Rows are immutable except the narrow status transitions named above. Accepted
uploads become ordinary PRD-00 documents through one idempotent bridge and then
cannot be altered.

### 16.4 Capture contract

The motor pack owns the capture checklist, labels, help text, allowed MIME types
and required views. V1 vehicle views are
`front | rear | left | right | dashboard | vin_plate | registration_plate |
damage_closeup`. Intimation requires the same core facts as PRD-14; conditional
documents come from the PRD-06 items registry, never a duplicated checklist.

Structured party submissions append claim fields with
`source_type='party_attested'`, `verification_state='submitted'` and
`source_ref={capture_session_id,capture_item_id,auth_subject_hash}`. This is
provenance, not human verification. It cannot supersede `human_verified`; a
conflict creates `EXCEPTION{party_submission_conflict}`.

Photographs retain immutable originals. Browser-generated resizing is only a
preview; server-side derivatives are linked to the original hash. Capture
metadata stores declared view and client timestamp, but client EXIF/location is
not trusted as claim fact. Exact duplicates are detected by hash; near-duplicate
detection may request re-capture but may not accuse fraud.

### 16.5 Quality and accessibility

Before submission the kit checks presence, supported format, file integrity,
minimum resolution, blur, darkness/overexposure and required-view completeness.
Thresholds are pack data. Failed quality gives a specific re-capture message
and preserves no derived claim fact. Network interruption resumes by upload id
and byte range without duplicating evidence.

The experience supports WCAG 2.2 AA, keyboard navigation, screen readers,
200% text zoom, plain British English and the pack's supported locale. Camera
capture always has file-upload fallback. Consent text and privacy notice are
versioned artifacts; submission records their exact versions.

### 16.6 Submission flow

```text
managed identity -> session check -> capture -> quarantine -> malware safe
-> quality accepted -> submit attestation -> PRD-14 command/document bridge
-> PRD-05/06 normal intake and checklist flow
```

Submission is atomic at the session level: missing required items returns the
remaining list and creates no partial intimation. Documents already uploaded
remain quarantined/accepted for resume. Repeated submit returns the original
result. Terminal claims accept evidence plus a timeline note and follow PRD-05's
terminal-state rules; capture never reopens them.

### 16.7 Acceptance

1. A claimant completes a synthetic intimation and four-view photo set on a
   low-bandwidth mobile profile; interruption/resume creates no duplicates.
2. Missing rear view blocks submit and identifies only the missing item.
3. Blurred/too-dark fixtures request re-capture; threshold boundary fixtures are
   deterministic.
4. Malicious and scan-failed uploads never enter PRD-01.
5. An authenticated subject/client/session mismatch returns 404 and leaks no
   claim existence.
6. Repeated submit creates one intimation, one document per accepted upload and
   one set of field versions.
7. A party submission cannot overwrite a human-verified field; the conflict is
   visible and evidence is retained.
8. Seeded EXIF location is never committed as loss location.
9. WCAG automated checks plus keyboard/screen-reader manual script pass on all
   critical paths.
10. Capture-to-acknowledgement remains below the PRD-05 15-minute target.
