---
schema_version: "1.0"
adr_id: "{{REQUIRED:ADR-0001}}"
title: "{{REQUIRED:DECISION_TITLE}}"
status: "proposed"
date: "{{REQUIRED:YYYY-MM-DD}}"
owners:
  - "{{REQUIRED:OWNER}}"
related_requirements:
  - "{{REQUIRED:REQ-001}}"
supersedes: []
superseded_by: null
---

# {{REQUIRED:ADR-0001}} — {{REQUIRED:DECISION_TITLE}}

> ADRは「何を作るか」ではなく、「複数案から何を選び、なぜ選んだか」を保存します。要件と受入条件は[INDEX](../INDEX.md)の `canonical_spec` を正本とします。

## Status

`proposed | accepted | deprecated | superseded`

## Context

{{REQUIRED:PROBLEM_CONSTRAINTS_AND_WHY_A_DECISION_IS_NEEDED}}

確認済みの根拠:

- `{{REQUIRED:CODE_DOC_TEST_METRIC_OR_INCIDENT}}`

未確認の仮定:

- {{REQUIRED:ASSUMPTION_OR_NONE}}

## Decision drivers

優先順に並べます。

1. {{REQUIRED:DRIVER}}
2. {{REQUIRED:DRIVER}}
3. {{REQUIRED:DRIVER}}

## Considered options

| Option | 概要 | 利点 | 欠点・リスク | 制約適合 | 検証方法 |
| --- | --- | --- | --- | --- | --- |
| A | {{REQUIRED:OPTION}} | {{REQUIRED:PROS}} | {{REQUIRED:CONS}} | {{REQUIRED:YES_NO_OR_PARTIAL}} | {{REQUIRED:EVIDENCE}} |
| B | {{REQUIRED:OPTION}} | {{REQUIRED:PROS}} | {{REQUIRED:CONS}} | {{REQUIRED:YES_NO_OR_PARTIAL}} | {{REQUIRED:EVIDENCE}} |

## Decision

{{REQUIRED:CHOSEN_OPTION_AND_PRECISE_BOUNDARY}}

選定理由:

{{REQUIRED:WHY_THIS_OPTION_BEST_FITS_THE_DRIVERS}}

## Consequences

### Positive

- {{REQUIRED:EXPECTED_BENEFIT}}

### Negative

- {{REQUIRED:COST_OR_TRADEOFF}}

### Neutral / follow-up

- {{REQUIRED:OPERATIONAL_OR_DOCUMENTATION_IMPACT}}

## Compatibility, migration, and rollback

- 互換性: {{REQUIRED:IMPACT_OR_NONE}}
- 移行: {{REQUIRED:PROCEDURE_OR_NONE}}
- ロールバック: {{REQUIRED:PROCEDURE_OR_FORWARD_FIX}}
- 元に戻せない変更: {{REQUIRED:NONE_OR_LIST}}

## Validation

| Evidence ID | 仮説・判断 | 方法 | 成功条件 | 結果 |
| --- | --- | --- | --- | --- |
| `EVIDENCE-001` | {{REQUIRED:CLAIM}} | {{REQUIRED:TEST_SPIKE_MEASUREMENT_OR_REVIEW}} | {{REQUIRED:THRESHOLD}} | pending |

## Related records

- Parent spec: [INDEXのcanonical_spec](../INDEX.md)
- Related ADR: {{OPTIONAL:ADR_PATH_OR_NONE}}
- Replaces: {{REQUIRED:NONE_OR_ADR_ID}}
