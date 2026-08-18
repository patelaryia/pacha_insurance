## PRD-17 — Evidence-Native Motor Damage Intelligence (build spec)

> **v1.1, owner-directed V1 expansion 2026-08-03.** Higher-authority shared
> decisions and PRD-00–16 win. Anything underdetermined follows ED-11.

### 17.1 Purpose

Turn accepted motor photographs into quality signals and immutable,
provenance-bearing damage suggestions that improve assessment routing and the
officer evidence view. V1 does not estimate repair cost, decide liability,
detect fraud, approve/decline claims or replace a physical assessor.

Package: `agents/damage_intelligence/`, public import `damage_intelligence`.

### 17.2 Data model

```sql
CREATE TABLE damage_assessments (
  id TEXT PRIMARY KEY,
  claim_id TEXT NOT NULL REFERENCES claims(id),
  trigger_event TEXT NOT NULL REFERENCES events(id),
  model_id TEXT NOT NULL,
  model_version TEXT NOT NULL,
  prompt_version TEXT,
  ontology_version TEXT NOT NULL,
  status TEXT NOT NULL,
  input_hash TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  completed_at TIMESTAMPTZ,
  UNIQUE (claim_id, input_hash, model_version, ontology_version),
  CONSTRAINT ck_damage_assessments_status
    CHECK (status IN ('pending','running','completed','insufficient','failed','blocked'))
);

CREATE TABLE damage_images (
  id TEXT PRIMARY KEY,
  assessment_id TEXT NOT NULL REFERENCES damage_assessments(id),
  document_id TEXT NOT NULL REFERENCES documents(id),
  declared_view TEXT NOT NULL,
  quality JSONB NOT NULL,
  annotated_artifact_ref TEXT,
  created_at TIMESTAMPTZ NOT NULL,
  UNIQUE (assessment_id, document_id)
);

CREATE TABLE damage_annotations (
  id TEXT PRIMARY KEY,
  damage_image_id TEXT NOT NULL REFERENCES damage_images(id),
  vehicle_part TEXT NOT NULL,
  damage_type TEXT NOT NULL,
  severity TEXT NOT NULL,
  confidence NUMERIC(5,4) NOT NULL,
  bbox_ppm JSONB NOT NULL,
  status TEXT NOT NULL,
  corrected_vehicle_part TEXT,
  corrected_damage_type TEXT,
  corrected_severity TEXT,
  corrected_by TEXT,
  created_at TIMESTAMPTZ NOT NULL,
  corrected_at TIMESTAMPTZ,
  CONSTRAINT ck_damage_annotations_severity
    CHECK (severity IN ('minor','moderate','severe','unknown')),
  CONSTRAINT ck_damage_annotations_status
    CHECK (status IN ('shadow','proposed','confirmed','rejected')),
  CONSTRAINT ck_damage_annotations_confidence
    CHECK (confidence >= 0 AND confidence <= 1)
);
```

`bbox_ppm` is `[x_min,y_min,x_max,y_max]` integer parts-per-million in the
original image coordinate space, each 0–1,000,000. This avoids float geometry
and resolves deterministically to PRD-01 `vision_bbox` citations.

### 17.3 Pipeline

```text
D1 collect       accepted PRD-16/PRD-01 motor photos, original hashes only
D2 completeness  required-view and quality evaluation
D3 annotate      governed MODEL_HEAVY vision call with closed ontology
D4 validate      schema, bbox, confidence and image-reference checks
D5 persist       immutable assessment/images/annotations + annotated derivative
D6 compare       PRD-03 correction/evaluation capture
D7 surface       only at permitted autonomy level
```

Temporal receives assessment/document ids, hashes and statuses only. Activities
load image bytes from the authorised store. Model inputs/outputs use the AR-4
wrapper; exact model, budget, image resolution and thresholds are pack config.
Until the damage corpus and cost budget are captured, the live-model step is
`blocked_on_inputs`; fixture/stub mechanics may still be built and tested.

The ontology is a closed versioned pack artifact containing vehicle parts,
damage types and severity rubric. Unknown output maps to `unknown` or fails the
schema; code never coerces it to the nearest class.

### 17.4 Governance

Capabilities:

| capability | launch | max in V1 | rule |
|---|---:|---:|---|
| `damage.image_quality` | L2 | L4 | deterministic re-capture recommendation |
| `damage.annotation` | L0 | L1 | model output; promotion requires owner amendment |

At L0 annotations are retained only in the protected eval projection and have
no user-visible, rule, reserve, approval-note or external-API effect. L1 may
show a clearly labelled suggestion for officer confirmation. Confirmed
annotations may append registered `damage.*` claim fields only with the exact
annotation and `vision_bbox` citation. Rejected/corrected annotations become
PRD-03 test cases.

Promotion from L0 requires, at minimum: owner-approved labelled corpus;
stratification by vehicle view, lighting, device, vehicle colour and damage
class; captured per-class floors; zero critical privacy/provenance failures;
and Claims Manager sign-off. No aggregate accuracy metric may hide a weak
damage class.

### 17.5 Hard exclusions

Damage output cannot:

- create or change a claim status;
- assert accident cause, fraud, liability or coverage;
- calculate repair cost, reserve, payable or settlement;
- select an assessor/garage/supplier;
- declare total loss or waive physical inspection;
- overwrite party/human-verified facts; or
- cross PRD-14/18 externally before confirmation and disclosure approval.

### 17.6 Acceptance

1. Four-view synthetic set produces image-linked annotations whose bbox resolves
   to the exact original and whose annotated derivative visually matches.
2. Missing/low-quality views yield `insufficient`; no damage absence is inferred.
3. Invalid bbox, unknown ontology value or unreferenced image blocks the output.
4. Duplicate trigger/input hash produces one assessment.
5. L0 run produces zero user-visible, rule, claim-field, webhook or pack effects.
6. Officer correction produces an immutable correction and PRD-03 test case;
   original output remains unchanged.
7. A seeded model rationale containing PII is redacted and never appears in
   Temporal history, events, logs or external projections.
8. Per-class evaluation report refuses an aggregate pass while any captured
   critical class floor fails.
9. No Money value or repair estimate exists in the package's public output.
