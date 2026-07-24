---
index_schema: "1.0"
project: "{{REQUIRED:PROJECT_NAME}}"
index_status: "active"
last_updated: "{{REQUIRED:YYYY-MM-DD}}"
canonical_spec: "docs/PROJECT_SPEC.md"
---

# Project document index

このファイルは設計内容の正本ではなく、Codexが「何を・どの順で・どんな条件の時に読むか」を判断するための索引です。

`last_updated`は、INDEX自身のルーティング、状態、コマンド、
Document registryまたは製品フェーズを変更した場合だけ更新する。
INDEXを読んだだけ、または個別タスクを実行しただけでは更新しない。

## Current product state

| 項目 | 値 |
| --- | --- |
| 現在の承認済み製品フェーズ | `{{REQUIRED:PHASE_NAME}}` |
| 最新の製品全体検証記録 | `{{REQUIRED:PATH_OR_NONE}}` |

一回限りのタスク範囲、対象要件、ExecPlanのパスは、
現在のユーザー依頼または親エージェントの作業コンテキストで管理する。
並行タスク間で衝突するため、この共有INDEXにはActive taskまたはActive planを記録しない。

## Reading routes

### always_read

Codexは実装・設計監査・レビューの前に、次を順番に読みます。

1. frontmatterの `canonical_spec`

`AGENTS.md` は作業開始時に既に適用済みです。ここから読み直しません。

### read_if

| 条件 | 読む文書 | 読む目的 |
| --- | --- | --- |
| 1機能の詳細が正本仕様から分離されている | `docs/features/FEAT-*.md` | 親ACの具体化シナリオ、機能固有の状態・例外 |
| 技術選択の理由が実装判断へ影響する | `docs/decisions/ADR-*.md` | 決定、制約、却下案 |
| 完了判定や過去の実行証跡が必要 | `docs/verification/VERIFY-*.md` | 実行済み検証と未検証項目 |

ファイルが存在するという理由だけで全件を読みません。今回の要件ID、パス、`applies_to` に一致する文書だけを選びます。

### read_if selection rules

1. 最初にDocument registryの `Applies to` を確認する
2. 今回の要件ID、受入条件ID、対象パス、製品フェーズに一致する文書だけを候補にする
3. 候補文書のfrontmatterにある `applies_to` を確認する
4. 条件に一致した文書だけを本文まで読む
5. ディレクトリ内の全ファイルを、存在するという理由だけで読み込まない


## Source of truth

| 対象 | 正本 | 状態 | 備考 |
| --- | --- | --- | --- |
| 目標、スコープ、要件、受入条件 | `canonical_spec` | 正本frontmatterの状態に従う | REQ / AC / TESTはここだけで定義する |
| リポジトリ作業規約 | [AGENTS.md](../AGENTS.md) | `active` | 製品要件は置かない |
| 機能詳細 | 該当なし: まだ分割していない | `n/a` | 必要時に `docs/features/_FEATURE_SPEC_TEMPLATE.md` を使う |
| 技術判断 | 該当なし: まだ決定記録がない | `n/a` | 必要時に `docs/decisions/_ADR_TEMPLATE.md` を使う |
| 検証証跡 | 該当なし: 未実装 | `n/a` | 完了時に `docs/verification/_VERIFICATION_REPORT_TEMPLATE.md` を使う |

同じ内容を複数の正本へ複製しません。詳細文書へ分割した場合もREQ / AC / TESTは `canonical_spec` に残し、機能固有の説明だけをリンク先へ移します。

Feature文書は、canonical_specに定義済みのREQ、AC、TESTを具体化してよいが、
新しい必須要件、受入条件、検証ゲートを正本外で追加してはならない。

新しいREQ、AC、TESTが必要になった場合は、
先にcanonical_specへ一意なIDを付けて追加する。

## Status vocabularies

INDEX自身はfrontmatterの `index_status` に `active` または `archived` を使います。`canonical_spec` は次の `status` を使います。

| 状態 | 意味 | 実装判断 |
| --- | --- | --- |
| `draft` | 検討中。必須項目や未決事項が残り得る | 原則として調査・設計のみ。明示的なユーザー指示がある範囲だけ、仮定を記録して実装可能 |
| `review` | レビュー可能だが未承認 | 原則としてレビューと修正のみ。製品実装は開始しない |
| `approved` | 目標仕様として合意済み | Blocking Questionがなければ実装可能 |
| `implementing` | Approved仕様を実装中 | 要件はSpec、進捗は指定されたExecPlanを参照 |
| `verified` | 必須受入条件の検証完了 | Verificationへの参照を必須とする。仕様変更時は適切な状態へ戻す |
| `superseded` | 後継文書へ置換済み | 後継だけを正本として使う |

Feature、ADR、Plan、Verificationは各テンプレートで定義した専用の `status` 語彙を使います。Document registryのStatusは、登録先文書のfrontmatterにある `status` と一致させます。

## Working commands

Codexはここに書かれたコマンドを、特記がない限りリポジトリルートから実行します。
未置換のプレースホルダーおよび `not_applicable` をコマンドとして実行しません。

| 目的 | コマンド | 期待結果 |
| --- | --- | --- |
| セットアップ | `{{REQUIRED:SETUP_COMMAND_OR_not_applicable}}` | `{{REQUIRED:EXPECTED_RESULT_OR_REASON}}` |
| ビルド | `{{REQUIRED:BUILD_COMMAND_OR_not_applicable}}` | `{{REQUIRED:EXPECTED_RESULT_OR_REASON}}` |
| 単体テスト | `{{REQUIRED:UNIT_TEST_COMMAND_OR_not_applicable}}` | `{{REQUIRED:EXPECTED_RESULT_OR_REASON}}` |
| 結合・UIテスト | `{{REQUIRED:INTEGRATION_TEST_COMMAND_OR_not_applicable}}` | `{{REQUIRED:EXPECTED_RESULT_OR_REASON}}` |
| Lint / format / type check | `{{REQUIRED:STATIC_CHECK_COMMAND_OR_not_applicable}}` | `{{REQUIRED:EXPECTED_RESULT_OR_REASON}}` |

コマンドが存在しない場合は、コマンド欄に正確に `not_applicable` と記載し、
期待結果欄に理由を記載する。

すべてのコマンドは、特記がない限りリポジトリルートから実行する。

- セットアップは、依存関係が不足している場合、環境構築が依頼された場合、
  または検証に必要な場合だけ実行する。
- ビルド、テスト、静的検査、文書検査は、変更範囲とAGENTS.mdの検証規則に従って実行する。
- `{{...}}`を含む未置換の値、および`not_applicable`はコマンドとして実行しない。
- 実行前に、破壊的操作、外部サービスへの書き込み、課金、認証情報の変更を含まないことを確認する。

<!-- section:document-registry -->
## Document registry

長期保存する正本仕様、Feature文書、ADR、Verification文書を新規作成したら、この表へ追加します。
一回限りのExecPlan、個別タスクおよびテンプレート自体は登録しません。
`canonical_spec` とPathはリポジトリルート相対で記載し、Document IDとStatusを各文書のfrontmatterへ一致させます。

`最新の製品全体検証記録`にパスを記載する場合、
そのVerification文書はDocument registryにも登録されていなければならない。

該当する検証記録がない場合は、正確に `none` と記載する。

| Document ID | Path | Status | Role | Applies to | Supersedes |
| --- | --- | --- | --- | --- | --- |
| `SPEC-001` | `docs/PROJECT_SPEC.md` | `draft` | Project source of truth | `ALL` | なし |

`Applies to`には、次のいずれかをカンマ区切りで記載する。

- `REQ:<ID>`
- `AC:<ID>`
- `PATH:<repository-relative-glob>`
- `PHASE:<phase-name>`
- `ALL`

## Document registry rules

- Document IDはリポジトリ内で一意とし、再利用しない
- Pathはリポジトリルート相対とする
- Statusは登録先文書のfrontmatterと完全一致させる
- `superseded`文書には後継Document IDまたはPathを必ず記載する
- テンプレート自体はregistryへ登録しない
- 一回限りの `plans/<task-slug>/PLAN.md` とその個別タスクはregistryへ登録しない
- 文書を削除する場合は、参照元と後継文書を先に確認する

<!-- section:document-registry-end -->
## Maintenance checklist

- 現在の製品フェーズ、最新の製品全体検証記録が最新か
- `canonical_spec`とDocument registryのPath・ID・Statusが登録先文書と一致するか
- `approved`文書に未置換の必須プレースホルダーやBlocking Questionがないか
- `always_read`が短く、正本だけを指しているか
- `read_if`の条件と`Applies to`が具体的か
- `superseded`文書から後継文書へ辿れるか
- Working commandsが現在の環境で実行可能か
- ローカルリンクが有効か
- 最新の製品全体検証記録がDocument registryへ登録されているか
