# Pacha V1 Product Acceptance Extension (v1.1)

This is the productisation exit gate for PRD-14–18. It runs after their package
acceptance suites and does not weaken or replace the eight-week
Analyst-Equivalence Trial. Production activation also requires T09/T10 and all
identity, DPIA and participant-disclosure gates.

## Structure

A two-week staging exercise uses one synthetic integration client, claimant,
broker, assessor and garage. No production PII or real payment/auction operation
is permitted. A second engineer who did not build PRD-14–18 executes the
developer onboarding script.

## End-to-end scenario

1. Engineer obtains managed sandbox credentials and completes conformance.
2. Broker creates a motor intimation with one idempotency key.
3. Claimant resumes an interrupted capture, supplies documents and required
   vehicle views, and submits.
4. Malware-safe artifacts enter PRD-01; duplicate and malicious fixtures do not.
5. Claim advances through the existing intake/chase/assessment flow.
6. Damage intelligence runs L0, creates provenance-bearing annotations and has
   zero user-visible/domain effect.
7. Assessor receives only its dispatch projection and uploads its report.
8. Garage receives only released authority, reports completion and uploads an
   invoice through the guided flow.
9. Broker receives signed minimal status/requirements webhooks, including a
   duplicate and delayed delivery, and deduplicates correctly.
10. All grants are revoked; every external route immediately fails closed.

## Pass criteria

| Measure | V1 threshold |
|---|---|
| Developer time to first verified webhook | ≤ 60 minutes using published docs only |
| Duplicate external mutations | 0 across forced request and webhook retries |
| Cross-client/claim/role disclosure | 0 across the complete access matrix |
| Forbidden PII in external payloads/logs/history | 0 sentinel occurrences |
| Structured intimation to acknowledgement | < 15 minutes |
| Capture resume data loss | 0 accepted items lost |
| Required-view completeness at submit | 100% |
| Malware-unsafe documents reaching PRD-01 | 0 |
| Webhook signature/deduplication conformance | 100% |
| L0 damage output affecting claims/users | 0 |
| Participant mutations attributable to identity/grant | 100% |
| WCAG critical-path violations | 0 critical/serious |
| Money encoded as non-integer cents | 0 |

## Exit artifacts

- signed integration conformance report;
- generated OpenAPI and committed-drift result;
- role-by-field disclosure matrix report;
- webhook delivery/retry/dead-letter timeline;
- complete claim event and access-audit timeline;
- damage annotation/correction eval report;
- accessibility and low-bandwidth reports; and
- DPIA/identity/participant activation checklist showing either approved or
  visibly blocked status for every production gate.

Synthetic success may prove mechanics only. It may not be described as a
production partner integration, production-ready damage model or completed
DPIA.
