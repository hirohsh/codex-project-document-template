---
schema_version: "1.0"
verification_id: "{{REQUIRED:VERIFY-YYYYMMDD-SLUG}}"
title: "{{REQUIRED:VERIFICATION_TITLE}}"
status: "draft"
overall_result: "pending"
started_at: "{{REQUIRED:YYYY-MM-DD_HH-MM_TZ}}"
completed_at: null
last_updated: "{{REQUIRED:YYYY-MM-DD_HH-MM_TZ}}"
parent_spec: "{{REQUIRED:CANONICAL_SPEC_PATH}}"
spec_version: "{{REQUIRED:SPEC_ID_AND_VERSION}}"
commit: "{{REQUIRED:GIT_SHA_OR_WORKTREE_STATE}}"
environment: "{{REQUIRED:ENVIRONMENT_SUMMARY}}"
owners:
  - "{{REQUIRED:OWNER}}"
requirement_ids:
  - "{{REQUIRED:REQ-001}}"
acceptance_ids:
  - "{{REQUIRED:AC-001}}"
test_ids:
  - "{{REQUIRED:TEST-001}}"
applies_to:
  - "{{REQUIRED:REQ_AC_PATH_PHASE_OR_ALL}}"
supersedes: []
superseded_by: null
---

# {{REQUIRED:VERIFICATION_TITLE}}

> この文書は実行証跡です。予定は仕様書またはExecPlan、実際に実行した結果はここへ記録します。未実行、環境失敗、製品失敗、成功を区別します。

## Document rules

Document status:

`draft | in_progress | completed | superseded`

Overall result:

`pending | passed | failed | blocked | partial`

- 検証が失敗していても、必要な記録が完了していれば `status: completed`、`overall_result: failed` としてよい。
- `applies_to` には `REQ:<ID>`、`AC:<ID>`、`PATH:<repository-relative-glob>`、`PHASE:<phase-name>`、`ALL` のいずれかを記載する。
- `last_updated` は、実行結果、Evidence、Failure、Not run、Final dispositionを変更した場合に更新する。
- `completed_at` は文書を `completed` にした時点で設定する。
- 秘密情報、個人情報、トークン、署名鍵は記録しない。
- 長大なログ全文は本文へ貼らず、必要な要約、成果物のリポジトリ相対パス、ハッシュ、レポートへの参照を記録する。
- 一時ファイルや個人環境だけで有効なローカルパスを長期証跡として扱わない。

## Result summary

| 項目 | 件数・状態 |
| --- | --- |
| 対象要件 | {{REQUIRED:REQ_IDS}} |
| Passed AC | {{REQUIRED:COUNT_AND_IDS}} |
| Failed AC | {{REQUIRED:COUNT_AND_IDS}} |
| Blocked / not run AC | {{REQUIRED:COUNT_AND_IDS}} |
| Overall | {{REQUIRED:PASSED_FAILED_BLOCKED_OR_PARTIAL}} |

判定:

{{REQUIRED:WHAT_IS_VERIFIED_AND_WHAT_IS_NOT}}

## Environment

| 項目 | 値 |
| --- | --- |
| Commit / diff | `{{REQUIRED:GIT_SHA_OR_DIFF_REF}}` |
| OS / device | {{REQUIRED:VERSION}} |
| Runtime / toolchain | {{REQUIRED:VERSION}} |
| Configuration | {{REQUIRED:DEBUG_RELEASE_FLAGS}} |
| Test data | {{REQUIRED:FIXTURE_SIZE_SEED_ACCOUNT_OR_NONE}} |
| External services | {{REQUIRED:MOCK_SANDBOX_PRODUCTION_OR_NONE}} |

## Requirement coverage

| REQ | AC | TEST | Result | Evidence | Notes |
| --- | --- | --- | --- | --- | --- |
| `{{REQUIRED:REQ_ID}}` | `{{REQUIRED:AC_ID}}` | `{{REQUIRED:TEST_ID}}` | {{REQUIRED:PASS_FAIL_BLOCKED_OR_NOT_RUN}} | {{REQUIRED:OUTPUT_ARTIFACT_OR_SUMMARY}} | {{REQUIRED:NONE_OR_DETAIL}} |

## Automated checks

| Run ID | Command | Working directory | Started | Duration | Exit | Result summary | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `RUN-001` | `{{REQUIRED:EXACT_COMMAND}}` | `{{REQUIRED:PATH}}` | {{REQUIRED:TIMESTAMP_TZ}} | {{REQUIRED:DURATION_OR_UNKNOWN}} | {{REQUIRED:CODE}} | {{REQUIRED:ACTUAL_TEST_COUNT_OR_OUTPUT_SUMMARY}} | {{REQUIRED:LOG_REPORT_OR_INLINE_SUMMARY}} |

テスト件数や成功を報告する場合は、実際の出力を根拠にする。再実行で結果が変わった場合は、最後の結果だけでなく、失敗原因、修正内容、再実行条件を残す。

## Manual checks

| Run ID | AC | 手順 | 期待結果 | 実結果 | Environment / reviewer | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `MANUAL-RUN-001` | `{{REQUIRED:AC_ID}}` | {{REQUIRED:REPRODUCIBLE_STEPS}} | {{REQUIRED:EXPECTED}} | {{REQUIRED:ACTUAL}} | {{REQUIRED:DEVICE_ROLE_AND_VERSION}} | {{REQUIRED:PASS_FAIL_OR_BLOCKED}} |

## Failures

| Failure ID | Run / AC | Symptom | Origin | Product defect or environment | Root cause | Next action |
| --- | --- | --- | --- | --- | --- | --- |
| `FAIL-001` | {{REQUIRED:RUN_OR_AC_ID}} | {{REQUIRED:OBSERVED_FAILURE}} | {{REQUIRED:PRE_EXISTING_INTRODUCED_OR_UNKNOWN}} | {{REQUIRED:PRODUCT_ENVIRONMENT_OR_UNKNOWN}} | {{REQUIRED:CONFIRMED_CAUSE_OR_UNKNOWN}} | {{REQUIRED:ACTION_OWNER_GATE}} |

`Origin` は `pre_existing | introduced_by_change | unknown` のいずれかとする。

## Not run / cannot verify

| AC / TEST | 理由 | 代替証拠 | リスク | 完了責任者・Gate |
| --- | --- | --- | --- | --- |
| {{REQUIRED:NONE_OR_ID}} | {{REQUIRED:WHY}} | {{REQUIRED:AVAILABLE_EVIDENCE}} | {{REQUIRED:IMPACT}} | {{REQUIRED:OWNER_AND_WHEN}} |

## Regression and release gates

- 既知の回帰リスク: {{REQUIRED:NONE_OR_RISK_IDS}}
- 実機・ブラウザ・アクセシビリティ確認: {{REQUIRED:STATUS}}
- 署名・アーカイブ・配布確認: {{REQUIRED:STATUS_OR_NOT_APPLICABLE}}
- 本番移行・監視: {{REQUIRED:STATUS_OR_NOT_APPLICABLE}}
- ロールバック演習: {{REQUIRED:STATUS_OR_NOT_APPLICABLE}}

## Final disposition

- 仕様状態を `verified` にできる: {{REQUIRED:YES_OR_NO}}
- 今回完了した範囲: {{REQUIRED:REQ_AND_AC_IDS}}
- 完了していない必須項目: {{REQUIRED:NONE_OR_IDS}}
- 任意の改善・将来フェーズ: {{REQUIRED:NONE_OR_IDS}}
- 次に必要な判断または検証: {{REQUIRED:NONE_OR_ACTIONS}}
