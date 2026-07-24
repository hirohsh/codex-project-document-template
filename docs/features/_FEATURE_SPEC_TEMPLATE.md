---
schema_version: "1.0"
feature_id: "{{REQUIRED:FEAT-001}}"
title: "{{REQUIRED:FEATURE_NAME}}"
status: "draft"
version: "0.1.0"
last_updated: "{{REQUIRED:YYYY-MM-DD}}"
owners:
  - "{{REQUIRED:OWNER}}"
parent_spec: "{{REQUIRED:CANONICAL_SPEC_PATH}}"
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

# {{REQUIRED:FEATURE_NAME}} feature specification

> この文書は、`parent_spec` が示す正本から独立してレビューする必要がある機能詳細だけを持ちます。`parent_spec` はリポジトリルート相対で `docs/INDEX.md` の `canonical_spec` と同じパスを記載します。プロジェクト全体の目的、優先度、REQ、AC、TESTを複製・再定義しません。新しいREQ、AC、TESTが必要なら、先に親仕様を更新します。

## Document rules

Feature status:

`draft | review | approved | implementing | verified | superseded`

- `applies_to` には `REQ:<ID>`、`AC:<ID>`、`PATH:<repository-relative-glob>`、`PHASE:<phase-name>`、`ALL` のいずれかを記載する。
- `last_updated` は、状態、Scope、振る舞い、契約、リスク、置換関係を変更した場合だけ更新する。
- Feature文書は親仕様に定義済みのREQ、AC、TESTを具体化してよいが、新しい必須要件、受入条件、検証ゲートを正本外で追加してはならない。
- 補足が親ACの意味を変える場合は、Feature文書ではなく親仕様を明示的な承認後に修正する。
- `RULE-*`、`CONTRACT-*`、`SCENARIO-*` はこのFeature文書内で一意とする。

値の意味:

- `none`: 項目は適用されるが、該当するものが存在しない
- `not_applicable`: 項目が適用されない。理由を記載する
- `unknown`: 現時点では不明で、調査または判断が必要
- `pending`: 実施予定だが未実施
- `blocked`: 依存関係または未決事項により進行できない

## 0. Codex実行サマリー

| 項目 | 内容 |
| --- | --- |
| Goal | {{REQUIRED:FEATURE_OUTCOME}} |
| Context | {{REQUIRED:RELATED_CODE_DOCS_AND_BASELINE}} |
| Constraints | {{REQUIRED:FEATURE_BOUNDARIES_AND_INVARIANTS}} |
| Done when | {{REQUIRED:AC_AND_TEST_IDS}} |
| Parent requirements | {{REQUIRED:REQ_IDS}} |

停止条件:

- 親仕様とこの文書の内容が矛盾する
- 対象外の親要件を変更する必要がある
- {{REQUIRED:FEATURE_SPECIFIC_STOP_CONDITION_OR_NONE}}

## 1. 責務とScope

### In Scope

- {{REQUIRED:FEATURE_CAPABILITY}}

### Non-goals

- {{REQUIRED:EXCLUDED_CAPABILITY}}

### 変更禁止

- {{REQUIRED:BEHAVIOR_CONTRACT_DATA_OR_COMPONENT_TO_PRESERVE}}

## 2. As-Is / To-Be

| 領域 | As-Is | 根拠 | To-Be | 関連要件 |
| --- | --- | --- | --- | --- |
| {{REQUIRED:AREA}} | {{REQUIRED:CURRENT_STATE}} | `{{REQUIRED:PATH_TEST_OR_COMMIT}}` | {{REQUIRED:TARGET_STATE}} | `{{REQUIRED:REQ_ID}}` |

## 3. ユーザーフロー・状態

### 主要フロー

1. {{REQUIRED:PRECONDITION_OR_ENTRY}}
2. {{REQUIRED:USER_OR_SYSTEM_ACTION}}
3. {{REQUIRED:DECISION_OR_TRANSITION}}
4. {{REQUIRED:OBSERVABLE_RESULT}}

### 状態マトリクス

該当しない状態行は削除してよい。適用され得るが未対応の状態は削除せず、期待動作または未対応理由を記載する。

| 状態 | 表示・出力 | 許可する操作 | 遷移 | 永続化 |
| --- | --- | --- | --- | --- |
| default | {{REQUIRED:CONTENT}} | {{REQUIRED:ACTIONS}} | {{REQUIRED:EVENT}} | {{REQUIRED:YES_NO_AND_TIMING}} |
| loading | {{REQUIRED:CONTENT_OR_NOT_APPLICABLE}} | {{REQUIRED:CANCEL_OR_NONE}} | {{REQUIRED:SUCCESS_TIMEOUT_ERROR}} | {{REQUIRED:RULE}} |
| empty | {{REQUIRED:CONTENT_OR_NOT_APPLICABLE}} | {{REQUIRED:RECOVERY}} | {{REQUIRED:EVENT}} | {{REQUIRED:RULE}} |
| error | {{REQUIRED:SAFE_MESSAGE}} | {{REQUIRED:RETRY_BACK_OR_NONE}} | {{REQUIRED:EVENT}} | {{REQUIRED:RULE}} |
| offline / denied | {{REQUIRED:DEGRADED_BEHAVIOR_OR_NOT_APPLICABLE}} | {{REQUIRED:RECOVERY}} | {{REQUIRED:EVENT}} | {{REQUIRED:RULE}} |

## 4. 機能固有ルール

| Rule ID | ルール | 境界値・例外 | 違反時 |
| --- | --- | --- | --- |
| `RULE-{{REQUIRED:FEATURE}}-001` | {{REQUIRED:NORMATIVE_RULE}} | {{REQUIRED:EDGE_CASE}} | {{REQUIRED:FAILURE_BEHAVIOR}} |

## 5. インターフェースとデータ

### Input / output

| Contract ID | Input | Output | Error | Versioning |
| --- | --- | --- | --- | --- |
| `CONTRACT-001` | {{REQUIRED:TYPE_OR_SCHEMA}} | {{REQUIRED:TYPE_OR_SCHEMA}} | {{REQUIRED:ERROR_MODEL}} | {{REQUIRED:COMPATIBILITY_RULE}} |

### Data

| Entity / Field | Type | Default | Validation | Owner / retention |
| --- | --- | --- | --- | --- |
| {{REQUIRED:FIELD}} | {{REQUIRED:TYPE}} | {{REQUIRED:DEFAULT_OR_NONE}} | {{REQUIRED:CONSTRAINT}} | {{REQUIRED:OWNER_AND_RETENTION}} |

### Side effects

- 保存: {{REQUIRED:WHEN_ATOMICITY_AND_FAILURE_RULE_OR_NONE}}
- 通信: {{REQUIRED:DESTINATION_RETRY_TIMEOUT_OR_NONE}}
- 通知・分析: {{REQUIRED:EVENT_AND_DATA_OR_NONE}}
- ログ: {{REQUIRED:NON_SECRET_SIGNAL_OR_NONE}}

## 6. アクセシビリティ・安全性

- 入力代替: {{REQUIRED:KEYBOARD_SCREEN_READER_OR_NOT_APPLICABLE}}
- フォーカス・読み上げ順: {{REQUIRED:RULE_OR_NOT_APPLICABLE}}
- 動き・点滅・音: {{REQUIRED:REDUCED_MOTION_AND_ALTERNATIVE_OR_NOT_APPLICABLE}}
- 認証・認可: {{REQUIRED:RULE_OR_NOT_APPLICABLE}}
- 個人情報・秘密情報: {{REQUIRED:MINIMIZATION_STORAGE_LOGGING_OR_NONE}}
- 悪用・競合・再送: {{REQUIRED:PROTECTION_OR_NONE_WITH_REASON}}

## 7. 親仕様の受入条件を具体化するシナリオ

ACの規範文は親仕様だけに置きます。ここでは、そのACを理解・実装するための例や機能固有状態を補足します。

| Parent AC | Scenario ID | 補足する状態・境界 | 期待結果への注記 |
| --- | --- | --- | --- |
| `{{REQUIRED:AC_ID}}` | `SCENARIO-001` | {{REQUIRED:FEATURE_SPECIFIC_CONTEXT}} | {{REQUIRED:EXPLANATION_WITHOUT_CHANGING_THE_AC}} |

## 8. 検証

| Parent TEST | 対象AC | 種別 | 機能固有のコマンド・手順 | 親TESTとの関係 |
| --- | --- | --- | --- | --- |
| `{{REQUIRED:TEST_ID}}` | `{{REQUIRED:AC_ID}}` | {{REQUIRED:TEST_TYPE}} | `{{REQUIRED:COMMAND_OR_STEPS}}` | {{REQUIRED:HOW_THIS_PROVES_THE_PARENT_TEST}} |

## 9. 移行・ロールバック

- 適用判定: {{REQUIRED:APPLICABLE_OR_NOT_WITH_REASON}}
- 既存状態の検出: {{REQUIRED:METHOD_OR_NONE}}
- 移行・安全な既定値: {{REQUIRED:PROCEDURE_OR_NOT_APPLICABLE}}
- 部分失敗・再実行: {{REQUIRED:RECOVERY_OR_NONE}}
- コードとデータのロールバック: {{REQUIRED:PROCEDURE_OR_FORWARD_FIX}}

## 10. リスク・未決事項

| ID | 種別 | 状態 | Blocking | 内容 | 影響 | 対応・暫定判断 | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `{{REQUIRED:RISK_OR_Q_ID}}` | {{REQUIRED:RISK_OR_QUESTION}} | {{REQUIRED:OPEN_RESOLVED_OR_ACTIVE}} | {{REQUIRED:YES_OR_NO}} | {{REQUIRED:DETAIL}} | {{REQUIRED:REQ_OR_SURFACE}} | {{REQUIRED:ACTION}} | {{REQUIRED:OWNER}} |

## 11. 親仕様との対応

| Parent REQ | Feature rule / contract | Parent AC | Parent TEST |
| --- | --- | --- | --- |
| `{{REQUIRED:REQ_ID}}` | `{{REQUIRED:RULE_OR_CONTRACT_ID}}` | `{{REQUIRED:AC_ID}}` | `{{REQUIRED:TEST_ID}}` |
