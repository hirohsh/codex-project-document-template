---
schema_version: "1.0"
spec_id: "SPEC-001"
title: "{{REQUIRED:PROJECT_NAME}} project specification"
status: "draft"
version: "0.1.0"
last_updated: "{{REQUIRED:YYYY-MM-DD}}"
baseline: "{{REQUIRED:GIT_COMMIT_TAG_OR_UNKNOWN_WITH_REASON}}"
owners:
  - "{{REQUIRED:OWNER}}"
applies_to:
  - "{{REQUIRED:REPOSITORY_OR_COMPONENT}}"
source_of_truth: true
---

# {{REQUIRED:PROJECT_NAME}} project specification

> この文書は「目標の振る舞い」の正本です。`REQUIRED` 形式の記入欄を埋め、該当しない必須節には `該当なし: 理由` と書いてください。実装方法の進捗ログは、必要な場合のみ `docs/plans/` へ分離します。

<!-- section:codex-summary -->
## 0. Codex実行サマリー [必須]

Codexが最初に読む短いタスク契約です。詳細を複製せず、後続のIDを参照します。

| 項目 | 内容 |
| --- | --- |
| Goal | {{REQUIRED:USER_VISIBLE_OR_SYSTEM_OUTCOME}} |
| Context | {{REQUIRED:WHY_NOW_AND_RELEVANT_BASELINE}} |
| Constraints | {{REQUIRED:ARCHITECTURE_COMPATIBILITY_SAFETY_BOUNDARIES}} |
| Done when | {{REQUIRED:OBSERVABLE_COMPLETION_AND_VERIFICATION}} |
| 今回の対象 | {{REQUIRED:REQ_AND_AC_IDS}} |
| Non-goals | {{REQUIRED:NG_IDS}} |

### 0.1 必ず読む情報

- 本文の「3. スコープと境界」「6. 要件」「8. 受入条件」「9. テスト・検証計画」
- {{REQUIRED:ADDITIONAL_FILE_PATHS_OR_NONE}}

### 0.2 停止・確認が必要な条件

- 対象結果を変える仕様矛盾が見つかった
- Blockingな `Q-*` が対象要件へ影響する
- データ損失、公開、課金、権限変更、外部への送信が必要になる
- Non-goalsへ踏み込まないと受入条件を満たせない
- {{REQUIRED:PROJECT_SPECIFIC_STOP_CONDITION_OR_NONE}}

### 0.3 実装前に照合すること

- `baseline` と現在のコード差分
- 要件ごとの `Implemented / Partial / Not found / Cannot verify`
- 既存テストが示すAs-Isと、本仕様が示すTo-Beの差

<!-- section:document-role -->
## 1. 文書の位置づけ [必須]

### 1.1 Source of Truth

| 情報 | 正本 | 補足 |
| --- | --- | --- |
| 目標、スコープ、要件、受入条件 | この文書 | Approved以降の内容を規範とする |
| 作業規約、コマンド、完了報告 | `AGENTS.md` と `docs/INDEX.md` | 製品要件を重複させない |
| 現在の実装 | `baseline` 時点のコードとテスト | As-Isの証拠でありTo-Beではない |
| API・データ契約 | {{REQUIRED:PATH_OR_THIS_DOCUMENT}} | 競合時の優先順位を明記する |
| 実装進捗 | Active plan、または該当なし | 要件の意味を変更しない |
| 背景資料・例 | 参考資料 | 要件として扱わない |

### 1.2 矛盾時の扱い

現在のユーザー指示を最優先し、その次に適用範囲内の `AGENTS.md`、Approved仕様、合意済み契約・ADR、コードによるAs-Is証拠、Draft・参考資料の順で扱います。結果を変える矛盾は推測で解消せず、`Q-*` として記録します。

### 1.3 規範語

| 語 | 意味 |
| --- | --- |
| MUST | 今回の対象。満たさなければ完了ではない |
| SHOULD | 価値は高いが、今回実装するかをスコープで明示する |
| MAY | 任意。明示依頼なしに今回の範囲へ含めない |

### 1.4 文書状態

`draft → review → approved → implementing → verified` を基本とします。置換した文書は `superseded` とし、後継IDを残します。`approved` 以降では、必須プレースホルダーと未解決のBlocking Questionを許可しません。

<!-- section:goals -->
## 2. 背景・目的・成功指標 [必須]

### 2.1 背景

{{REQUIRED:CURRENT_SITUATION_AND_WHY_THIS_WORK_IS_NEEDED}}

### 2.2 解決する問題

| ID | 対象ユーザー・システム | 問題 | 根拠 |
| --- | --- | --- | --- |
| `PROB-001` | {{REQUIRED:ACTOR}} | {{REQUIRED:PROBLEM_NOT_SOLUTION}} | {{REQUIRED:OBSERVATION_DATA_OR_SOURCE}} |

### 2.3 目標

| ID | 目標 | 成功指標 |
| --- | --- | --- |
| `GOAL-001` | {{REQUIRED:OUTCOME}} | `METRIC-001` |

### 2.4 成功指標

| ID | 指標 | 現在値 | 目標値 | 測定方法 | 判定時期 |
| --- | --- | --- | --- | --- | --- |
| `METRIC-001` | {{REQUIRED:MEASURABLE_SIGNAL}} | {{REQUIRED:BASELINE_OR_UNKNOWN}} | {{REQUIRED:TARGET_WITH_UNIT}} | {{REQUIRED:HOW_TO_MEASURE}} | {{REQUIRED:WHEN}} |

成功指標を取得できない場合は、代替となる観測可能な受入条件と、取得不能な理由を記載します。

<!-- section:scope -->
## 3. スコープと境界 [必須]

### 3.1 In Scope

| Scope ID | 今回作るもの | 対象要件 | フェーズ |
| --- | --- | --- | --- |
| `SCOPE-001` | {{REQUIRED:SMALLEST_END_TO_END_DELIVERABLE}} | `REQ-001`, `REQ-002` | {{REQUIRED:PHASE}} |

### 3.2 Non-goals / Out of Scope

| ID | 今回は作らないもの | 理由 | 再検討条件 |
| --- | --- | --- | --- |
| `NG-001` | {{REQUIRED:EXPLICITLY_EXCLUDED_CAPABILITY}} | {{REQUIRED:WHY_EXCLUDED}} | {{REQUIRED:TRIGGER_OR_FUTURE_PHASE}} |

### 3.3 変更してはいけないもの

- {{REQUIRED:BEHAVIOR_DATA_CONTRACT_OR_FILE_TO_PRESERVE}}
- ユーザーの明示承認なしに、公開、課金、本番データ変更、外部送信を行わない。

### 3.4 前提条件

| ID | 前提 | 確認方法 | 崩れた場合 |
| --- | --- | --- | --- |
| `ASM-001` | {{REQUIRED:ASSUMPTION}} | {{REQUIRED:CHECK}} | {{REQUIRED:ACTION}} |

<!-- section:current-target -->
## 4. 現状と目標状態 [必須]

現状説明には、コード、テスト、画面、ログ、コミットなどの根拠を付けます。作業開始時に再確認し、古い記述をそのまま事実として使いません。

| 領域 | As-Is | 根拠 | To-Be | 差分 | 関連要件 |
| --- | --- | --- | --- | --- | --- |
| {{REQUIRED:AREA}} | {{REQUIRED:CURRENT_BEHAVIOR}} | `{{REQUIRED:FILE_TEST_OR_COMMIT}}` | {{REQUIRED:TARGET_BEHAVIOR}} | {{REQUIRED:GAP}} | `REQ-001` |

### 4.1 既知の制約

- {{REQUIRED:CURRENT_TECHNICAL_OR_PRODUCT_CONSTRAINT}}

### 4.2 再確認が必要な現状

- {{REQUIRED:STALE_OR_UNVERIFIED_ASSUMPTION_OR_NONE}}

<!-- section:use-cases -->
## 5. ユースケース・業務ルール [条件付き必須]

該当しない場合: `該当なし: ユーザー操作や業務ルールを持たないため` のように理由を記載します。

Applicability: {{REQUIRED:APPLICABLE_OR_NOT_APPLICABLE}}

Decision basis: {{REQUIRED:WHY_THIS_SECTION_APPLIES_OR_NOT}}

### 5.1 アクター

| Actor ID | アクター | 目的 | 権限・制約 |
| --- | --- | --- | --- |
| `ACTOR-001` | {{REQUIRED:ACTOR}} | {{REQUIRED:GOAL}} | {{REQUIRED:PERMISSIONS_AND_LIMITS}} |

### 5.2 主要シナリオ

| Use case ID | 事前条件 | 操作・イベント | 観測可能な結果 | 例外 |
| --- | --- | --- | --- | --- |
| `UC-001` | {{REQUIRED:PRECONDITION}} | {{REQUIRED:ACTION}} | {{REQUIRED:RESULT}} | {{REQUIRED:ERROR_OR_EDGE_PATH}} |

### 5.3 主要フロー

1. {{REQUIRED:FIRST_USER_OR_SYSTEM_EVENT}}
2. {{REQUIRED:NEXT_DECISION_OR_TRANSITION}}
3. {{REQUIRED:VISIBLE_OR_PERSISTED_RESULT}}

必要な場合はMermaid図を追加します。図だけに依存せず、入力、分岐、エラー、完了状態を文章または表でも定義します。

### 5.4 業務ルール・不変条件

| Rule ID | ルール | 適用範囲 | 違反時の扱い |
| --- | --- | --- | --- |
| `RULE-001` | {{REQUIRED:INVARIANT_OR_DOMAIN_RULE}} | {{REQUIRED:SCOPE}} | {{REQUIRED:FAILURE_BEHAVIOR}} |

<!-- section:requirements -->
## 6. 要件一覧 [必須]

1要件には1つの観測可能な振る舞いだけを書きます。将来候補はMAYとして混在させず、原則Non-goalsへ移します。

### 6.1 機能要件

| ID | 優先度 | 状態 | 要件 | 根拠 | 受入条件 |
| --- | --- | --- | --- | --- | --- |
| `REQ-001` | MUST | planned | {{REQUIRED:ONE_OBSERVABLE_BEHAVIOR}} | `PROB-001` | `AC-001` |

### 6.2 非機能要件

| ID | 分類 | 優先度 | 状態 | 数値・条件を含む要件 | 受入条件 |
| --- | --- | --- | --- | --- | --- |
| `REQ-002` | {{REQUIRED:PERFORMANCE_SECURITY_RELIABILITY_ACCESSIBILITY_PRIVACY_OR_OTHER}} | MUST | planned | {{REQUIRED:MEASURABLE_CONSTRAINT}} | `AC-002` |

### 6.3 要件詳細

#### REQ-001 — {{REQUIRED:SHORT_TITLE}}

- 対象: {{REQUIRED:ACTOR_COMPONENT_OR_DATA}}
- トリガー: {{REQUIRED:INPUT_EVENT_OR_PRECONDITION}}
- 振る舞い: {{REQUIRED:NORMATIVE_BEHAVIOR}}
- 成功時: {{REQUIRED:OBSERVABLE_POSTCONDITION}}
- 失敗時: {{REQUIRED:ERROR_STATE_AND_RECOVERY}}
- 境界値: {{REQUIRED:MIN_MAX_EMPTY_DUPLICATE_TIMEOUT_OR_NONE}}
- 保持する不変条件: `RULE-001`

#### REQ-002 — {{REQUIRED:SHORT_TITLE}}

- 測定条件: {{REQUIRED:ENVIRONMENT_DATASET_AND_TOOL}}
- 閾値: {{REQUIRED:VALUE_WITH_UNIT_AND_PERCENTILE_IF_RELEVANT}}
- 失敗判定: {{REQUIRED:HOW_FAILURE_IS_DETECTED}}

### 6.4 要件状態

| 状態 | 意味 |
| --- | --- |
| `planned` | 未実装 |
| `partial` | 一部実装。満たさないACがある |
| `implemented` | 実装済みだが全検証未完了 |
| `verified` | 対象ACの検証完了 |
| `retired` | 廃止。IDは再利用しない |

<!-- section:contracts -->
## 7. インターフェース・データ契約 [条件付き必須]

Applicability: {{REQUIRED:APPLICABLE_OR_NOT_APPLICABLE}}

Decision basis: {{REQUIRED:WHY_THIS_SECTION_APPLIES_OR_NOT}}

### 7.1 UI・操作状態

| Surface ID | 状態 | 表示・操作 | 遷移条件 | 関連要件 |
| --- | --- | --- | --- | --- |
| `UI-001` | default | {{REQUIRED:VISIBLE_CONTENT_AND_ACTIONS}} | {{REQUIRED:EVENT}} | `REQ-001` |
| `UI-001` | loading | {{REQUIRED:LOADING_BEHAVIOR_OR_NOT_APPLICABLE}} | {{REQUIRED:SUCCESS_TIMEOUT_CANCEL}} | `REQ-001` |
| `UI-001` | empty | {{REQUIRED:EMPTY_STATE_OR_NOT_APPLICABLE}} | {{REQUIRED:RECOVERY_ACTION}} | `REQ-001` |
| `UI-001` | error | {{REQUIRED:ERROR_MESSAGE_AND_RECOVERY}} | {{REQUIRED:RETRY_OR_EXIT}} | `REQ-001` |
| `UI-001` | permission denied | {{REQUIRED:DENIAL_BEHAVIOR_OR_NOT_APPLICABLE}} | {{REQUIRED:RECOVERY_ACTION}} | `REQ-001` |

キーボード、スクリーンリーダー、Reduced Motion、コントラスト、タッチ以外の代替入力など、対象プラットフォームで必要な操作も文章で定義します。

### 7.2 入出力・API

| Contract ID | 入力 | 出力 | エラー | 互換性 | 正本 |
| --- | --- | --- | --- | --- | --- |
| `API-001` | {{REQUIRED:TYPE_SCHEMA_OR_NOT_APPLICABLE}} | {{REQUIRED:TYPE_SCHEMA}} | {{REQUIRED:ERROR_CODES}} | {{REQUIRED:VERSIONING_RULE}} | {{REQUIRED:PATH_OR_THIS_SECTION}} |

### 7.3 状態遷移

| From | Event | Guard | To | Side effect | Failure |
| --- | --- | --- | --- | --- | --- |
| {{REQUIRED:STATE}} | {{REQUIRED:EVENT}} | {{REQUIRED:CONDITION}} | {{REQUIRED:NEXT_STATE}} | {{REQUIRED:PERSISTENCE_OR_EXTERNAL_EFFECT}} | {{REQUIRED:ATOMICITY_AND_RECOVERY}} |

### 7.4 データモデル・永続化

| Entity / Field | 型 | 必須 | 既定値 | 制約 | 保存期間・所有者 |
| --- | --- | --- | --- | --- | --- |
| {{REQUIRED:ENTITY_FIELD}} | {{REQUIRED:TYPE}} | yes | {{REQUIRED:DEFAULT_OR_NONE}} | {{REQUIRED:VALIDATION}} | {{REQUIRED:RETENTION_AND_OWNER}} |

### 7.5 エラー・境界値

| Case ID | 条件 | 期待する振る舞い | ユーザー表示 | ログ・監視 |
| --- | --- | --- | --- | --- |
| `EDGE-001` | {{REQUIRED:EMPTY_INVALID_DUPLICATE_TIMEOUT_OFFLINE_OR_OTHER}} | {{REQUIRED:SAFE_BEHAVIOR}} | {{REQUIRED:MESSAGE_OR_NONE}} | {{REQUIRED:NON_SECRET_SIGNAL}} |

### 7.6 外部依存・セキュリティ・プライバシー

- 外部依存: {{REQUIRED:SERVICE_LIBRARY_VERSION_OR_NONE}}
- 認証・認可: {{REQUIRED:MODEL_OR_NOT_APPLICABLE}}
- 収集データ: {{REQUIRED:DATA_MINIMIZATION_RETENTION_OR_NONE}}
- 秘密情報: {{REQUIRED:STORAGE_AND_LOGGING_RULE_OR_NONE}}
- 脅威・悪用ケース: {{REQUIRED:RELEVANT_CASE_OR_NONE_WITH_REASON}}

<!-- section:acceptance -->
## 8. 受入条件とDefinition of Done [必須]

受入条件は利用者または外部から観測できる結果、検証はそれを証明する方法として分離します。

### 8.1 受入条件

| ID | 対象要件 | Given | When | Then |
| --- | --- | --- | --- | --- |
| `AC-001` | `REQ-001` | {{REQUIRED:PRECONDITION}} | {{REQUIRED:ACTION_OR_EVENT}} | {{REQUIRED:MEASURABLE_OBSERVABLE_RESULT}} |
| `AC-002` | `REQ-002` | {{REQUIRED:MEASUREMENT_ENVIRONMENT}} | {{REQUIRED:MEASUREMENT_ACTION}} | {{REQUIRED:THRESHOLD_AND_ALLOWED_VARIANCE}} |

### 8.2 Definition of Done

- [ ] すべてのMUST要件が `implemented` 以上である
- [ ] すべてのMUST要件のACに成功したTESTがある
- [ ] 正常系、主要な異常系、境界値、互換性を検証した
- [ ] 仕様、コード、テスト、ユーザー向け文言が整合している
- [ ] 移行・ロールバックの適用有無を確認した
- [ ] 実行した検証と未実行項目を証跡へ記録した
- [ ] `python3 scripts/validate_docs.py --strict` が成功した
- [ ] {{REQUIRED:PROJECT_SPECIFIC_DONE_CONDITION}}

### 8.3 完了に含めないもの

- `NG-001`
- {{REQUIRED:FUTURE_PHASE_RELEASE_GATE_OR_OPTIONAL_IMPROVEMENT}}

<!-- section:verification -->
## 9. テスト・検証計画 [必須]

### 9.1 受入条件との対応

| ID | 対象AC | 種別 | コマンド・手順 | 期待結果 | 証跡 |
| --- | --- | --- | --- | --- | --- |
| `TEST-001` | `AC-001` | {{REQUIRED:TEST_TYPE}} | `{{REQUIRED:EXACT_COMMAND_OR_STEPS}}` | {{REQUIRED:EXIT_STATUS_COUNT_OR_OBSERVABLE_RESULT}} | {{REQUIRED:PASS_COLON_REPORT_PATH_OR_PENDING}} |
| `TEST-002` | `AC-002` | {{REQUIRED:TEST_TYPE}} | `{{REQUIRED:EXACT_COMMAND_OR_STEPS}}` | {{REQUIRED:THRESHOLD}} | {{REQUIRED:PASS_COLON_REPORT_PATH_OR_PENDING}} |

`status: verified` へ進める時は、対象MUST要件の証跡を `pass: <検証記録パスまたは再現可能な結果要約>` の形式へ更新します。`pass` だけでは証跡になりません。

### 9.2 実行環境・テストデータ

| 項目 | 値 |
| --- | --- |
| OS / device / runtime | {{REQUIRED:VERSION_OR_MATRIX}} |
| データセット | {{REQUIRED:FIXTURE_SIZE_SEED_OR_SAMPLE}} |
| 外部サービス | {{REQUIRED:MOCK_SANDBOX_OR_NONE}} |
| 基準コミット | {{REQUIRED:GIT_SHA}} |

### 9.3 ベースライン検証

- 変更前コマンド: `{{REQUIRED:COMMAND}}`
- 期待結果: {{REQUIRED:EXPECTED_RESULT}}
- 既知の失敗: {{REQUIRED:NONE_OR_ISSUE_WITH_EVIDENCE}}

### 9.4 手動確認

| Manual ID | 対象AC | 手順 | 期待結果 | 実施者・環境 |
| --- | --- | --- | --- | --- |
| `MANUAL-001` | `AC-001` | {{REQUIRED:REPRODUCIBLE_STEPS_OR_NOT_APPLICABLE}} | {{REQUIRED:VISIBLE_RESULT}} | {{REQUIRED:ROLE_AND_ENVIRONMENT}} |

### 9.5 現環境で検証できない項目

| 対象 | 理由 | 代替証拠 | 完了責任者・時期 |
| --- | --- | --- | --- |
| {{REQUIRED:NONE_OR_AC_TEST_ID}} | {{REQUIRED:WHY}} | {{REQUIRED:AVAILABLE_EVIDENCE}} | {{REQUIRED:OWNER_AND_GATE}} |

<!-- section:migration -->
## 10. 移行・互換性・ロールバック [必須]

Applicability: {{REQUIRED:APPLICABLE_OR_NOT_APPLICABLE}}

Decision basis: {{REQUIRED:WHY_THIS_SECTION_APPLIES_OR_NOT}}

### 10.1 適用判定

{{REQUIRED:APPLICABLE_OR_NOT_APPLICABLE_WITH_REASON}}

### 10.2 互換性

| 対象 | 現行 | 変更後 | 互換期間 | 非互換時の扱い |
| --- | --- | --- | --- | --- |
| {{REQUIRED:DATA_API_CLIENT_CONFIG_OR_NONE}} | {{REQUIRED:CURRENT_VERSION}} | {{REQUIRED:TARGET_VERSION}} | {{REQUIRED:DURATION_OR_NONE}} | {{REQUIRED:ERROR_OR_MIGRATION_PATH}} |

### 10.3 移行

- 旧状態の検出: {{REQUIRED:HOW_TO_DETECT}}
- 変換手順: {{REQUIRED:ORDER_AND_ATOMICITY}}
- 既存ユーザー向け既定値: {{REQUIRED:SAFE_DEFAULTS}}
- 再実行: {{REQUIRED:IDEMPOTENCY_RULE}}
- 部分失敗: {{REQUIRED:RECOVERY}}
- 事前バックアップ: {{REQUIRED:METHOD_RETENTION_AND_VALIDATION}}

### 10.4 ロールバック

- 開始条件: {{REQUIRED:SIGNAL_OR_THRESHOLD}}
- コードの切り戻し: {{REQUIRED:PROCEDURE}}
- データの切り戻し: {{REQUIRED:PROCEDURE_OR_FORWARD_FIX}}
- 確認方法: {{REQUIRED:VALIDATION}}
- 元に戻せない変更: {{REQUIRED:NONE_OR_EXPLICIT_LIST}}

<!-- section:implementation -->
## 11. 実装順序 [必須]

各STEPは独立してビルド・検証できる高水準の段階にします。詳細な進捗管理が必要な場合は `docs/plans/_IMPLEMENTATION_PLAN_TEMPLATE.md` からActive planを作成し、ここでは要件、順序制約、フェーズゲートだけを正本として残します。

| ID | 目的 | 対象要件 | 依存 | 想定変更箇所 | 検証 | 完了ゲート |
| --- | --- | --- | --- | --- | --- | --- |
| `STEP-001` | 現状照合とベースライン確認 | 全体 | なし | 読み取りのみ | ベースラインコマンド | 差分と既知の失敗を記録 |
| `STEP-002` | {{REQUIRED:SMALLEST_END_TO_END_SLICE}} | `REQ-001` | `STEP-001` | {{REQUIRED:LIKELY_PATHS_NOT_FIXED_IMPLEMENTATION}} | `TEST-001` | `AC-001` を満たす |
| `STEP-003` | {{REQUIRED:EDGE_MIGRATION_OR_HARDENING}} | `REQ-002` | `STEP-002` | {{REQUIRED:LIKELY_PATHS}} | `TEST-002` | `AC-002` を満たす |

### 11.1 フェーズゲート

| Gate ID | 開始条件 | 完了条件 | 次へ進めない条件 |
| --- | --- | --- | --- |
| `GATE-001` | `STEP-001` 完了 | {{REQUIRED:VERIFIED_VERTICAL_SLICE}} | {{REQUIRED:BLOCKER_OR_FAILED_TEST}} |

### 11.2 並列実装

- 並列可能: {{REQUIRED:INDEPENDENT_SCOPES_OR_NONE}}
- 同時編集禁止: {{REQUIRED:SHARED_FILES_DATA_OR_NONE}}

<!-- section:risks-decisions -->
## 12. リスクと設計判断 [条件付き必須]

Applicability: {{REQUIRED:APPLICABLE_OR_NOT_APPLICABLE}}

Decision basis: {{REQUIRED:WHY_THIS_SECTION_APPLIES_OR_NOT}}

### 12.1 リスク

| ID | 発生条件 | 影響 | 可能性 | 軽減策 | 検知方法 | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| `RISK-001` | {{REQUIRED:TRIGGER}} | {{REQUIRED:IMPACT}} | {{REQUIRED:LOW_MEDIUM_OR_HIGH}} | {{REQUIRED:MITIGATION}} | {{REQUIRED:SIGNAL}} | {{REQUIRED:OWNER}} |

### 12.2 決定事項

| ID | 決定 | 理由 | 影響 | 詳細ADR |
| --- | --- | --- | --- | --- |
| `DEC-001` | {{REQUIRED:DECISION}} | {{REQUIRED:RATIONALE}} | {{REQUIRED:CONSEQUENCE}} | 該当なし / `docs/decisions/ADR-*.md` |

### 12.3 却下した代替案

| 案 | 却下理由 | 再検討条件 |
| --- | --- | --- |
| {{REQUIRED:ALTERNATIVE}} | {{REQUIRED:TRADEOFF}} | {{REQUIRED:TRIGGER}} |

<!-- section:open-questions -->
## 13. 未決事項・仮定 [必須]

未決事項を曖昧な未定表現だけで済ませず、影響と進行可否を明示します。回答済みの問いは削除せず、`resolved` にして `DEC-*` へ紐づけます。

| ID | 状態 | Blocking | 問い | 影響範囲 | 暫定判断 | Owner / 期限 |
| --- | --- | --- | --- | --- | --- | --- |
| `Q-001` | open | {{REQUIRED:YES_OR_NO}} | {{REQUIRED:QUESTION}} | {{REQUIRED:REQ_STEP_OR_DECISION}} | {{REQUIRED:SAFE_TEMPORARY_RULE_OR_NONE}} | {{REQUIRED:OWNER_AND_DATE}} |

### 13.1 仮定の検証

| 仮定ID | 確認方法 | 期限 | 結果を反映する場所 |
| --- | --- | --- | --- |
| `ASM-001` | {{REQUIRED:CHECK}} | {{REQUIRED:DATE_OR_GATE}} | {{REQUIRED:REQ_DEC_OR_SCOPE_ID}} |

<!-- section:traceability -->
## 14. トレーサビリティ [必須]

正本仕様を `verified` にする時は、MUST要件の証跡も `pass: <検証記録パスまたは再現可能な結果要約>` とします。

| 要件 | Scope | 受入条件 | 検証 | 実装STEP | 証跡 |
| --- | --- | --- | --- | --- | --- |
| `REQ-001` | `SCOPE-001` | `AC-001` | `TEST-001` | `STEP-002` | pending |
| `REQ-002` | `SCOPE-001` | `AC-002` | `TEST-002` | `STEP-003` | pending |

<!-- section:references -->
## 15. 参考資料・変更履歴 [節は必須・参考資料の内容は任意]

### 15.1 参考資料

| 資料 | 参照理由 | 規範性 |
| --- | --- | --- |
| {{OPTIONAL:PATH_OR_URL}} | {{OPTIONAL:WHAT_DECISION_IT_SUPPORTS}} | normative / informative |

外部リンクだけに判断を依存させず、必要な結論と参照理由を本文へ残します。生ログや長い調査結果は別ファイルへ置きます。

### 15.2 変更履歴

| 日付 | Version | 変更 | 対象ID | Author |
| --- | --- | --- | --- | --- |
| {{REQUIRED:YYYY-MM-DD}} | 0.1.0 | 初稿 | 全体 | {{REQUIRED:OWNER}} |
