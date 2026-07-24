---
schema_version: "1.0"
adr_id: "{{REQUIRED:ADR-0001}}"
title: "{{REQUIRED:DECISION_TITLE}}"
status: "proposed"
date: "{{REQUIRED:YYYY-MM-DD}}"
last_updated: "{{REQUIRED:YYYY-MM-DD}}"
owners:
  - "{{REQUIRED:OWNER}}"
parent_spec: "{{REQUIRED:CANONICAL_SPEC_PATH}}"
related_requirements: []
applies_to:
  - "{{REQUIRED:REQ_AC_PATH_PHASE_OR_ALL}}"
supersedes: []
superseded_by: null
---

# {{REQUIRED:ADR-0001}} — {{REQUIRED:DECISION_TITLE}}

> ADRは「何を作るか」ではなく、「複数案から何を選び、なぜ選んだか」を保存します。要件と受入条件は `parent_spec` が示す正本を参照し、この文書では複製・再定義しません。

## Document rules

ADR status:

`proposed | accepted | deprecated | superseded`

- 対応する製品要件が存在しない場合、`related_requirements` は空配列のままとする。
- ADRのために架空のREQを作成してはならない。
- `applies_to` には `REQ:<ID>`、`AC:<ID>`、`PATH:<repository-relative-glob>`、`PHASE:<phase-name>`、`ALL` のいずれかを記載する。
- 実装中の局所的な判断はExecPlanのDecision Logへ記録する。複数機能、複数リリース、または将来の実装方針へ継続的に影響する判断だけをADRとして残す。
- `last_updated` は、状態、決定内容、根拠、影響、置換関係を変更した場合だけ更新する。

値の意味:

- `none`: 項目は適用されるが、該当するものが存在しない
- `not_applicable`: 項目が適用されない。理由を記載する
- `unknown`: 現時点では不明で、調査または判断が必要
- `pending`: 実施予定だが未実施
- `blocked`: 依存関係または未決事項により進行できない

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

必要に応じて選択肢の行を追加または削除してよい。却下案も、再検討を避けるために判断可能な根拠とともに残す。

## Decision

{{REQUIRED:CHOSEN_OPTION_AND_PRECISE_BOUNDARY}}

選定理由:

{{REQUIRED:WHY_THIS_OPTION_BEST_FITS_THE_DRIVERS}}

決定に含まれない範囲:

- {{REQUIRED:OUT_OF_SCOPE_OR_NONE}}

## Consequences

### Positive

- {{REQUIRED:EXPECTED_BENEFIT}}

### Negative

- {{REQUIRED:COST_OR_TRADEOFF}}

### Neutral / follow-up

- {{REQUIRED:OPERATIONAL_OR_DOCUMENTATION_IMPACT}}

## Compatibility, migration, and rollback

- 互換性: {{REQUIRED:IMPACT_OR_NONE}}
- 移行: {{REQUIRED:PROCEDURE_OR_NOT_APPLICABLE}}
- ロールバック: {{REQUIRED:PROCEDURE_OR_FORWARD_FIX}}
- 元に戻せない変更: {{REQUIRED:NONE_OR_LIST}}
- 適用順序またはリリース制約: {{REQUIRED:RULE_OR_NONE}}

## Validation

| Evidence ID | 仮説・判断 | 方法 | 成功条件 | 結果 | Evidence |
| --- | --- | --- | --- | --- | --- |
| `EVIDENCE-001` | {{REQUIRED:CLAIM}} | {{REQUIRED:TEST_SPIKE_MEASUREMENT_OR_REVIEW}} | {{REQUIRED:THRESHOLD}} | pending | {{REQUIRED:PATH_SUMMARY_OR_PENDING}} |

検証が不要な決定では、行を削除せず `not_applicable` と理由を記載する。長大なログや秘密情報は本文へ保存しない。

## Related records

- Parent spec: `{{REQUIRED:PARENT_SPEC_PATH}}`
- Related ADRs: {{OPTIONAL:ADR_PATHS_OR_NONE}}
- Related Feature specs: {{OPTIONAL:FEATURE_PATHS_OR_NONE}}
- Related ExecPlans: {{OPTIONAL:PLAN_PATHS_OR_NONE}}
