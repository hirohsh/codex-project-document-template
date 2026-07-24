---
schema_version: "1.0"
plan_id: "{{REQUIRED:PLAN-YYYYMMDD-SLUG}}"
title: "{{REQUIRED:PLAN_TITLE}}"
status: "draft"
created: "{{REQUIRED:YYYY-MM-DD}}"
updated: "{{REQUIRED:YYYY-MM-DD}}"
owners:
  - "{{REQUIRED:OWNER}}"
baseline: "{{REQUIRED:GIT_SHA_OR_UNAVAILABLE_WITH_REASON}}"
work_type: "{{REQUIRED:PRODUCT_CHANGE_BUG_FIX_MAINTENANCE_DOCUMENTATION_OR_TOOLING}}"
parent_spec: "{{REQUIRED:CANONICAL_SPEC_PATH_OR_NOT_APPLICABLE}}"
spec_version: "{{REQUIRED:SPEC_ID_AND_VERSION_OR_NOT_APPLICABLE}}"
requirement_ids: []
acceptance_ids: []
test_ids: []
---

# {{REQUIRED:PLAN_TITLE}}

> この文書は生きた実装計画です。要件の意味、Scope、受入条件の正本ではありません。仕様変更が必要になった場合は、影響する要件ID、受入条件、変更理由を提示します。ユーザーから仕様変更として明示的な承認を得た後、`docs/INDEX.md` の `canonical_spec` が示す正本または対象機能仕様を更新します。実装結果に合わせて正本仕様を変更してはなりません。

## Document rules

Plan status:

`draft | active | blocked | completed | cancelled | superseded`

Work type:

`product-change | bug-fix | maintenance | documentation | tooling`

WORK status:

`pending | in_progress | completed | blocked | skipped`

- 製品変更またはバグ修正で対応するREQ、AC、TESTがある場合は、それぞれの配列へ追加する。
- 保守、文書、ツール作業など、対応する正本IDが存在しない場合は空配列を維持し、Scope contractにID対象外である理由を記載する。
- 架空のREQ、AC、TEST、STEPを作成してはならない。
- `updated` は、WORK状態、Decision、Discovery、Blocker、Verification、Scopeを変更した時に更新する。
- 原則として親エージェントだけがこのPLANを編集する。サブエージェントは読み取り専用として扱い、結果を親へ報告する。
- `not_applicable` は項目が適用されない場合に使用し、理由を記載する。
- `unknown` は現時点で不明な場合、`pending` は実施予定だが未実施の場合、`blocked` は依存関係により進行できない場合に使用する。

## Outcome

{{REQUIRED:OBSERVABLE_RESULT_WHEN_THIS_PLAN_IS_COMPLETE}}

## Scope contract

| 項目 | 内容 |
| --- | --- |
| 対象REQ / AC | {{REQUIRED:REQ_AND_AC_IDS_OR_NOT_APPLICABLE_WITH_REASON}} |
| In Scope | {{REQUIRED:WORK_INCLUDED}} |
| Non-goals | {{REQUIRED:WORK_EXCLUDED}} |
| 保持する制約 | {{REQUIRED:COMPATIBILITY_ARCHITECTURE_SAFETY}} |
| Done when | {{REQUIRED:TEST_GATE_AND_EVIDENCE}} |

## Baseline and current-state audit

- 基準コミット: `{{REQUIRED:GIT_SHA_OR_UNAVAILABLE_WITH_REASON}}`
- 作業開始時の状態: {{REQUIRED:CLEAN_DIRTY_AND_RELEVANT_EXISTING_CHANGES}}

| CHECK | コマンド | 結果 | Evidence | 備考 |
| --- | --- | --- | --- | --- |
| `BASE-001` | `{{REQUIRED:COMMAND}}` | {{REQUIRED:PASS_FAIL_BLOCKED_OR_NOT_APPLICABLE}} | {{REQUIRED:EVIDENCE}} | {{OPTIONAL:NOTES}} |

| 対象REQまたは対象領域 | 現状 | 根拠 | Gap |
| --- | --- | --- | --- |
| `{{REQUIRED:REQ_ID_OR_AREA}}` | {{REQUIRED:IMPLEMENTATION_STATUS}} | `{{REQUIRED:PATH_TEST_OR_COMMIT}}` | {{REQUIRED:MISSING_BEHAVIOR_OR_WORK}} |

変更前から存在する既知の失敗と、今回の変更によって発生した失敗を区別する。

## Implementation steps

各WORKは単独で確認できる大きさにする。

想定変更箇所以外の変更が必要になった場合は、理由と影響範囲を記録し、Scope contractとの整合性を確認してから変更する。Scopeを実質的に拡張する場合はユーザーへ確認する。

| WORK | 状態 | 目的 | 対象REQ / 領域 | Spec STEP / Gate | 依存WORK | 想定変更箇所 | 検証 | 完了条件 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `WORK-001` | pending | 現状照合とベースライン確認 | {{REQUIRED:REQ_IDS_OR_AREA}} | {{REQUIRED:SPEC_STEP_GATE_OR_NOT_APPLICABLE}} | none | 読み取りのみ | {{REQUIRED:BASELINE_CHECK}} | BaselineとGapが記録されている |
| `{{REQUIRED:WORK_ID}}` | pending | {{REQUIRED:WORK_OBJECTIVE}} | {{REQUIRED:REQ_IDS_OR_AREA}} | {{REQUIRED:SPEC_STEP_GATE_OR_NOT_APPLICABLE}} | {{REQUIRED:DEPENDENCY_WORK_IDS_OR_NONE}} | {{REQUIRED:LIKELY_PATHS}} | {{REQUIRED:TEST_OR_CHECK}} | {{REQUIRED:COMPLETION_CRITERIA}} |

## Task delegation

サブエージェントへ委任しない場合、このセクションは削除してよい。

| WORK | Task file | Agent | Write scope | Prohibited scope | Parallel group | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `{{REQUIRED:WORK_ID}}` | `{{REQUIRED:TASK_FILE}}` | `{{REQUIRED:AGENT_NAME}}` | `{{REQUIRED:WRITE_SCOPE}}` | `{{REQUIRED:PROHIBITED_SCOPE}}` | {{REQUIRED:PARALLEL_GROUP_OR_NONE}} | pending |

## Execution agents

確認できないモデル名または推論強度を推測しない。確認できない場合は `unknown` または `not_exposed` と記録する。

| Role | Agent | Model | Reasoning effort | Assigned WORK | Result |
| --- | --- | --- | --- | --- | --- |
| parent | parent | {{REQUIRED:MODEL_OR_UNKNOWN}} | {{REQUIRED:EFFORT_OR_NOT_EXPOSED}} | orchestration | active |
| {{REQUIRED:ROLE}} | {{REQUIRED:AGENT_NAME}} | {{REQUIRED:MODEL_OR_UNKNOWN}} | {{REQUIRED:EFFORT_OR_NOT_EXPOSED}} | `{{REQUIRED:WORK_IDS}}` | pending |

## Progress log

完了事実だけでなく、次の作業者が判断を再現するために必要な情報を残す。生の長大なコマンド出力は検証記録へ分離する。

- `{{REQUIRED:YYYY-MM-DD_HH-MM_TZ}}` — Plan作成。Baseline: `{{REQUIRED:GIT_SHA_OR_UNAVAILABLE_WITH_REASON}}`

## Discoveries

| ID | 発見 | 根拠 | 影響 | 反映先 |
| --- | --- | --- | --- | --- |
| `DISC-001` | {{REQUIRED:UNEXPECTED_FACT_OR_NONE}} | `{{REQUIRED:PATH_TEST_OR_OUTPUT}}` | {{REQUIRED:PLAN_SPEC_OR_RISK_IMPACT}} | {{REQUIRED:WORK_DEC_Q_ADR_OR_SPEC}} |

## Decisions made during implementation

| Decision ID | 判断 | 理由 | Spec / ADR更新 |
| --- | --- | --- | --- |
| `DEC-001` | {{REQUIRED:DECISION_OR_NONE}} | {{REQUIRED:RATIONALE}} | {{REQUIRED:PATH_OR_NOT_NEEDED_WITH_REASON}} |

複数機能または将来の実装方針へ継続的に影響する判断は、必要に応じてADRへ昇格する。

## Verification gates

| CHECK | 親Spec Gate / AC | コマンド・手順 | 期待結果 | 実施時期 | Result | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| `CHECK-001` | {{REQUIRED:SPEC_GATE_AC_OR_NOT_APPLICABLE}} | `{{REQUIRED:COMMAND_OR_STEPS}}` | {{REQUIRED:RESULT}} | {{REQUIRED:WHEN}} | pending | pending |

必須のVerification Gateがすべて成功するまで、対象WORKまたはPlanを完了扱いにしない。失敗、部分完了、ブロック、中断が発生した時点でもPLANを更新する。

## Failure recovery and rollback

- 作業途中の復旧点: {{REQUIRED:SAFE_CHECKPOINT}}
- 部分適用時の扱い: {{REQUIRED:RECOVERY}}
- データ変更のロールバック: {{REQUIRED:PROCEDURE_OR_NOT_APPLICABLE}}
- 中止条件: {{REQUIRED:FAILED_GATE_RISK_OR_BLOCKING_QUESTION}}

## Open questions and blockers

該当項目がない場合は `none` と記録するか、表の例示行を削除してよい。

| ID | 種別 | 内容 | 影響WORK | 判断者 | 状態 |
| --- | --- | --- | --- | --- | --- |
| `{{REQUIRED:Q_OR_RISK_ID}}` | {{REQUIRED:BLOCKING_QUESTION_ASSUMPTION_RISK_OR_EXTERNAL_DEPENDENCY}} | {{REQUIRED:CONTENT}} | `{{REQUIRED:WORK_ID_OR_NONE}}` | {{REQUIRED:DECISION_OWNER}} | {{REQUIRED:STATUS}} |

## Handoff

- 完了済みWORK: {{REQUIRED:NONE_OR_IDS}}
- 次のWORK: {{REQUIRED:ID_OR_NONE}}
- Blocker: {{REQUIRED:NONE_OR_Q_RISK_ID}}
- 未実行の検証: {{REQUIRED:NONE_OR_CHECK_AND_TEST_IDS}}
- 関連する作業ツリー変更: {{REQUIRED:PATHS_OR_NONE}}

## Outcomes and retrospective

このセクションはPlanを `completed`、`cancelled` または `superseded` に変更する時に確定する。`draft`、`active`、`blocked` の間は未確定項目を `pending` としてよい。

- 実際に完了した結果: {{REQUIRED:ACTUAL_OBSERVABLE_RESULT_OR_PENDING}}
- 対応したREQ / AC: {{REQUIRED:IDS_OR_NOT_APPLICABLE}}
- 計画との差分: {{REQUIRED:NONE_PENDING_OR_VARIANCES}}
- 成功した検証: {{REQUIRED:CHECK_IDS_OR_PENDING}}
- 未実行または失敗した検証: {{REQUIRED:NONE_PENDING_OR_CHECK_IDS_WITH_REASON}}
- 残存リスク: {{REQUIRED:NONE_PENDING_OR_RISK_IDS}}
- 後続作業: {{REQUIRED:NONE_PENDING_OR_FOLLOW_UPS}}
- 再利用できる知見: {{OPTIONAL:LEARNINGS}}
