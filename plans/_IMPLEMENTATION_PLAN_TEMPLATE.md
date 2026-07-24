---
schema_version: "1.0"
plan_id: "{{REQUIRED:PLAN-YYYYMMDD-SLUG}}"
title: "{{REQUIRED:PLAN_TITLE}}"
status: "draft | active | blocked | completed | cancelled | superseded"
created: "{{REQUIRED:YYYY-MM-DD}}"
updated: "{{REQUIRED:YYYY-MM-DD}}"
owners:
  - "{{REQUIRED:OWNER}}"
baseline: "{{REQUIRED:GIT_SHA_OR_UNAVAILABLE_WITH_REASON}}"
work_type: "{{REQUIRED:product-change|bug-fix|maintenance|documentation|tooling}}"
spec_version: "{{REQUIRED:SPEC_ID_AND_VERSION_OR_NOT_APPLICABLE}}"
requirement_ids: ["{{REQUIRED:REQ-001}}"]
---

`requirement_ids`に対応するIDが存在しない場合は空配列とし、
Scope contractにID対象外である理由を記載する。
架空の要件IDを作成してはならない。

`updated`は、WORK状態、Decision、Discovery、BlockerまたはVerification結果を
変更した時に更新する。

# {{REQUIRED:PLAN_TITLE}}

> この文書は生きた実装計画です。要件の意味、Scope、受入条件の正本ではありません。仕様変更が必要になった場合は、影響する要件ID、受入条件、変更理由を提示する。
ユーザーから仕様変更として明示的な承認を得た後、`docs/INDEX.md` の `canonical_spec` が示す正本または対象機能仕様を更新する。
実装結果に合わせて正本仕様を変更してはならない。

## Outcome

{{REQUIRED:OBSERVABLE_RESULT_WHEN_THIS_PLAN_IS_COMPLETE}}

## Scope contract

| 項目 | 内容 |
| --- | --- |
| 対象REQ / AC | {{REQUIRED:REQ_AND_AC_IDS}} |
| In Scope | {{REQUIRED:WORK_INCLUDED}} |
| Non-goals | {{REQUIRED:WORK_EXCLUDED}} |
| 保持する制約 | {{REQUIRED:COMPATIBILITY_ARCHITECTURE_SAFETY}} |
| Done when | {{REQUIRED:TEST_GATE_AND_EVIDENCE}} |

## Baseline and current-state audit

- 基準コミット: `{{REQUIRED:GIT_SHA}}`
- 作業開始時の状態: {{REQUIRED:CLEAN_DIRTY_AND_RELEVANT_EXISTING_CHANGES}}

| CHECK | コマンド | 結果 | Evidence | 備考 |
| --- | --- | --- | --- | --- |
| `BASE-001` | `{{REQUIRED:COMMAND}}` | {{REQUIRED:PASS_FAIL_BLOCKED}} | {{REQUIRED:EVIDENCE}} | {{OPTIONAL:NOTES}} |

| 対象REQ | 現状 | 根拠 | Gap |
| --- | --- | --- | --- |
| `{{REQUIRED:REQ_ID}}` | {{REQUIRED:IMPLEMENTATION_STATUS}} | `{{REQUIRED:PATH_OR_TEST}}` | {{REQUIRED:MISSING_BEHAVIOR}} |

## Implementation steps

各ステップは単独で確認できる大きさにします。

想定変更箇所以外の変更が必要になった場合は、理由と影響範囲を記録し、
Scope contractとの整合性を確認してから変更する。
Scopeを実質的に拡張する場合はユーザーへ確認する。

| WORK | 状態 | 目的 | 対象REQ | Spec STEP / Gate | 依存WORK | 想定変更箇所 | 検証 | 完了条件 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `WORK-001` | pending | 現状照合とベースライン確認 | {{REQUIRED:REQ_IDS}} | `STEP-001` | なし | 読み取りのみ | {{REQUIRED:BASELINE_CHECK}} | BaselineとGapが記録されている |
| `WORK-002` | pending | {{REQUIRED:SMALLEST_VERTICAL_SLICE}} | {{REQUIRED:REQ_IDS}} | {{REQUIRED:SPEC_STEP_OR_GATE}} | `WORK-001` | {{REQUIRED:LIKELY_PATHS}} | {{REQUIRED:TEST}} |...|
| `WORK-003` | pending | {{REQUIRED:ERROR_MIGRATION_OR_HARDENING}} | {{REQUIRED:REQ_IDS}} | {{REQUIRED:SPEC_STEP_OR_GATE}} | `WORK-002` | {{REQUIRED:LIKELY_PATHS}} | {{REQUIRED:TEST}} |...|

## Task delegation

| WORK | Task file | Agent | Write scope | Parallel group | Status |
| --- | --- | --- | --- | --- | --- |
| `WORK-002` | `tasks/02-feature.md` | `implementer` | `Sources/Feature/**`, `Tests/Feature/**` | `PAR-001` | pending |
| `WORK-003` | `tasks/03-hardening.md` | `expert-implementer` | `Sources/Security/**` | none | pending |

状態: `pending | in_progress | completed | blocked | skipped`

## Progress log

完了事実だけでなく、次の作業者が判断を再現するために必要な情報を残します。生の長大なコマンド出力は検証記録へ分離します。

- `{{REQUIRED:YYYY-MM-DD_HH-MM_TZ}}` — Plan作成。Baseline: `{{REQUIRED:GIT_SHA}}`

## Discoveries

| ID | 発見 | 根拠 | 影響 | 反映先 |
| --- | --- | --- | --- | --- |
| `DISC-001` | {{REQUIRED:UNEXPECTED_FACT_OR_NONE}} | `{{REQUIRED:PATH_TEST_OR_OUTPUT}}` | {{REQUIRED:PLAN_SPEC_OR_RISK_IMPACT}} | {{REQUIRED:STEP_DEC_Q_OR_SPEC}} |

## Decisions made during implementation

| Decision ID | 判断 | 理由 | Spec / ADR更新 |
| --- | --- | --- | --- |
| `DEC-001` | {{REQUIRED:DECISION_OR_NONE}} | {{REQUIRED:RATIONALE}} | {{REQUIRED:PATH_OR_NOT_NEEDED_WITH_REASON}} |

## Verification gates

| CHECK | 親Spec Gate / AC | コマンド・手順 | 期待結果 | 実施時期 | Evidence |
| --- | --- | --- | --- | --- | --- |
| `CHECK-001` | {{REQUIRED:SPEC_GATE_AND_AC_IDS}} | `{{REQUIRED:COMMAND_OR_STEPS}}` | {{REQUIRED:RESULT}} | after `WORK-002` | pending |

## Failure recovery and rollback

- 作業途中の復旧点: {{REQUIRED:SAFE_CHECKPOINT}}
- 部分適用時の扱い: {{REQUIRED:RECOVERY}}
- データ変更のロールバック: {{REQUIRED:PROCEDURE_OR_NOT_APPLICABLE}}
- 中止条件: {{REQUIRED:FAILED_GATE_RISK_OR_BLOCKING_QUESTION}}

## Handoff

- 完了済みWORK: {{REQUIRED:NONE_OR_IDS}}
- 次のWORK: {{REQUIRED:ID_OR_NONE}}
- Blocker: {{REQUIRED:NONE_OR_Q_RISK_ID}}
- 未実行の検証: {{REQUIRED:NONE_OR_TEST_IDS}}
- 関連する作業ツリー変更: {{REQUIRED:PATHS_OR_NONE}}

## Open questions and blockers

| ID | 種別 | 内容 | 影響WORK | 判断者 | 状態 |
| --- | --- | --- | --- | --- | --- |
| `Q-001` | blocking-question | {{REQUIRED:QUESTION_OR_NONE}} | `WORK-002` | user | open |
| `RISK-001` | risk | {{REQUIRED:RISK_OR_NONE}} | `WORK-003` | parent | monitoring |

## Outcomes and retrospective

- 実際に完了した結果: {{REQUIRED:ACTUAL_OBSERVABLE_RESULT}}
- 対応したREQ / AC: {{REQUIRED:IDS_OR_NOT_APPLICABLE}}
- 計画との差分: {{REQUIRED:NONE_OR_VARIANCES}}
- 成功した検証: {{REQUIRED:CHECK_IDS}}
- 未実行または失敗した検証: {{REQUIRED:NONE_OR_CHECK_IDS_WITH_REASON}}
- 残存リスク: {{REQUIRED:NONE_OR_RISK_IDS}}
- 後続作業: {{REQUIRED:NONE_OR_FOLLOW_UPS}}
- 再利用できる知見: {{OPTIONAL:LEARNINGS}}