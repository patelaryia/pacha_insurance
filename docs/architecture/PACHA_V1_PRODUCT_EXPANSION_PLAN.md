# Pacha V1 product expansion plan

**Status:** owner-directed build expansion

**Decision date:** 2026-08-03

**Scope:** productise the completed Pacha claims core for external integration and
high-quality motor evidence capture without weakening Pacha's controls.

## 1. Decision

Pacha V1 includes five additional PRDs:

1. **PRD-14 — External Integration Edge:** a governed B2B claims API,
   idempotency, incremental synchronisation and signed outbound webhooks.
2. **PRD-15 — Developer Platform and Synthetic Sandbox:** public OpenAPI,
   integration console, synthetic sandbox, webhook simulator and conformance
   suite.
3. **PRD-16 — Guided Claim and Evidence Capture:** managed-identity external
   capture sessions for structured intimation, documents and guided motor
   photographs.
4. **PRD-17 — Evidence-Native Motor Damage Intelligence:** quality checks and
   provenance-bearing damage annotations, launched in shadow mode and governed
   by PRD-03.
5. **PRD-18 — Participant Workspaces:** bounded claimant, broker, assessor and
   garage projections and actions; no canonical-claim dump and no financial
   approval surface.

These are part of V1, not backlog ideas. Their combined exit gate is
`Pacha_V1_Product_Acceptance_Extension_v1.1.md`.

## 2. Why these PRDs exist

Public insurance-platform documentation reviewed on 2026-08-03 demonstrates
that integration packaging materially reduces adoption friction: structured
claim intake, sandbox/production separation, embedded capture, asynchronous
assessment results, webhooks, incremental sync and participant-specific views.
Pacha will adopt those product patterns while retaining its stronger internal
constitution: append-only facts, evidence citations, Money in integer cents,
hard autonomy ceilings, human financial authority, zero silent divergence and
no payment execution.

The public reference points used for the recommendation were:

- Curacel Auto claim creation and guided vehicle assessment;
- Curacel Auto widget and asynchronous assessment webhook flow;
- Curacel Health insurer/provider claims and incremental sync;
- Curacel Grow claims and event delivery; and
- Curacel's sandbox/production developer model.

This plan reverse-engineers observable product contracts only. It does not copy
source code, proprietary models, confidential data, branding or undocumented
implementation details.

## 3. Build sequence

The approved Temporal migration remains first and uninterrupted:

```text
T04 -> T05 -> T06 -> T07 -> T08
```

The complete post-T08 V1 sequence is:

```text
PRD-10 -> PRD-11 -> PRD-12 -> PRD-14 -> PRD-15 -> PRD-16 -> PRD-17 -> PRD-18
```

PRD-13 remains continuous pack work throughout. T09/T10 remain the production
go-live gate and may be prepared alongside the PRDs, but no external surface is
production-enabled until the relevant T09/T10 evidence and its own PRD
activation gates pass.

Rationale for completing PRD-10–12 first: external users must not be invited
into an incomplete repair/settlement lifecycle. Rationale for PRD-14 before the
other new PRDs: every external UI and sandbox depends on one versioned API,
identity, disclosure and webhook boundary.

## 4. Architectural boundary

```text
external actor/system
  -> managed identity
  -> PRD-14 Integration Edge
  -> existing PRD-00 claim core and event spine
  -> existing Temporal Workflows / COP / execute_or_stage
  -> bounded PRD-14 webhook projection
```

PRD-16 and PRD-18 are clients of PRD-14. They do not write claim tables
directly. PRD-17 writes its own immutable evidence records and may append
claim-field versions only through the PRD-00 public interface with resolved
`vision_bbox` provenance.

## 5. V1 scope boundaries

V1 explicitly includes:

- one insurer deployment with multiple registered integration clients;
- broker/insurer API intake and sync;
- claimant/broker guided upload and vehicle-photo capture;
- shadow damage annotation with human correction capture;
- claimant, broker, assessor and garage bounded workspaces; and
- synthetic developer onboarding and conformance evidence.

V1 explicitly excludes:

- multi-tenant SaaS row sharing or cross-insurer data access;
- wallets, premium collection, payout rails or payment execution;
- bidder identity, bidder portal, KYC or auction execution;
- custom passwords, magic-link authentication, tokens or session management;
- automated claim approval, decline, liability, fraud or repair-cost decisions
  from damage-model output;
- exposing the Canonical Claim Object, audit ledger or internal model rationale
  to an external participant; and
- a generic workflow builder or generic customer portal framework.

## 6. Activation gates and unresolved decisions

Implementation builds fail-closed slots for these decisions. Production
activation is blocked until each is captured and owner-approved:

1. managed external identity provider, tenant and client-registration process;
2. Mayfair-approved external participants and exact field-disclosure matrix;
3. broker/claimant invitation and support/recovery process;
4. webhook domain allowlisting and key-rotation operating procedure;
5. damage-image consent wording, retention and DPIA amendment;
6. damage ontology, labelled corpus, accuracy floors and model/cost budget; and
7. whether external V1 is enabled during the Mayfair analyst-equivalence trial
   or immediately after it.

Until captured, the code exposes no production route for the affected feature.
