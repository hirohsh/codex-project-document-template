# Codex Project Document Template

Codexに「何を作るか」だけでなく、**どこまで作るか・何を変えないか・何をもって完了とするか**まで一貫して渡すための設計書テンプレートです。

このリポジトリは、次の4層に情報を分けます。

1. `AGENTS.md`: リポジトリ全体で繰り返し使う作業ルール
2. `docs/INDEX.md`: 正本、文書状態、読む順番を示すルーター
3. `canonical_spec`（初期値は `docs/PROJECT_SPEC.md`）: 目標・境界・要件・受入条件の正本
4. 必要時に作る補助成果物
   - 機能仕様: 正本要件の機能固有の具体化
   - ADR: 長期保存する技術判断
   - ExecPlan: 一回限りの実装進行と引き継ぎ
   - 検証記録: 長期保存する完了証跡

最初から大量の文書へ分割しません。小〜中規模では `canonical_spec` を1つだけ正本にし、独立して変更される情報や条件付きでしか読まない情報だけを分離します。

## 構成

```text
.
├── AGENTS.md
├── README.md
├── .agent
│   └── PLANS.md
├── .codex
│   ├── config.toml
│   └── agents
│       ├── implementer.toml
│       └── expert-implementer.toml
├── docs
│   ├── INDEX.md
│   ├── PROJECT_SPEC.md
│   ├── decisions
│   │   └── _ADR_TEMPLATE.md
│   ├── features
│   │   └── _FEATURE_SPEC_TEMPLATE.md
│   └── verification
│       └── _VERIFICATION_REPORT_TEMPLATE.md
└── plans
    ├── _IMPLEMENTATION_PLAN_TEMPLATE.md
    └── <task-slug>
        ├── PLAN.md
        └── tasks
            └── <task-number>-<task-name>.md
```     


## 文書を分ける基準

次のいずれかに該当した時だけ、補助テンプレートを使います。

- 1機能の状態遷移や例外が大きく、単独でレビューしたい
- 複数案から選んだ技術判断と理由を長期保存したい
- 数日にまたがる実装で、進捗や発見事項を引き継ぎたい
- テスト出力や手動確認の証跡を、要件本文と分離したい
- - 正本が600〜800行を超えることを目安として、ほとんどの作業で不要な独立章が増えた

行数だけを理由に分割しません。
独立した変更頻度、読む条件、レビュー担当、ライフサイクルが異なる情報を分離します。

| 目的 | テンプレート | 正本にする情報 |
| --- | --- | --- |
| 機能の詳細 | [機能仕様](docs/features/_FEATURE_SPEC_TEMPLATE.md) | 振る舞い、状態、例外。REQ / AC / TESTは親仕様を参照 |
| 設計判断 | [ADR](docs/decisions/_ADR_TEMPLATE.md) | 選択肢、決定、理由、影響 |
| 実装の進行管理 | [実装計画](plans/_IMPLEMENTATION_PLAN_TEMPLATE.md) | 作業順序、進捗、発見事項、実装中の判断、検証結果。製品要件の正本にはしない |
| 完了証跡 | [検証記録](docs/verification/_VERIFICATION_REPORT_TEMPLATE.md) | 実行結果、未検証項目、要件カバレッジ |

同じ要件を複数ファイルへコピーせず、安定IDで参照してください。REQ / AC / TESTは常に `canonical_spec` が正本です。実装計画は進め方と進捗の記録であり、要件や高水準Gateの正本ではありません。

一回限りのExecPlanと個別タスクは `plans/` で管理し、
`docs/INDEX.md` のDocument registryには登録しません。

## ID規則

| 種類 | 形式 | スコープ | 用途 |
| --- | --- | --- | --- |
| 要件 | `REQ-001` | canonical_spec全体 | 1つの観測可能な振る舞い |
| 受入条件 | `AC-001` | canonical_spec全体 | Given / When / Thenで表す完了条件 |
| 検証 | `TEST-001` | canonical_spec全体 | 自動テストまたは具体的な手動確認 |
| 仕様上の実装段階 | `STEP-001` | canonical_spec全体 | 必要な順序制約と高水準Gate |
| Plan内の作業 | `WORK-001` | 各ExecPlan内 | 進捗を持つ戦術的な作業単位 |
| Plan内の発見 | `DISC-001` | 各ExecPlan内 | 実装中に判明した事実 |
| Plan内の検証 | `CHECK-001` | 各ExecPlan内 | ExecPlanで実行する検証ゲート |
| 実装中の判断 | `DEC-001` | 各ExecPlan内 | 実装中に行った局所的な判断 |
| 未決事項 | `Q-001` | 定義した文書内 | 回答が必要な問い |
| リスク | `RISK-001` | 定義した文書内 | 発生条件と軽減策を持つリスク |

採番済みIDは意味を変えたり再利用したりしません。廃止時は削除せず、状態を `retired` にして後継IDを示します。

REQ / AC / TEST / STEPは、canonical_spec内で一意とし、廃止後も再利用しません。

WORK / DISC / CHECK / DECは、各ExecPlan内で一意とします。
異なるExecPlan間では同じ番号を使用できますが、参照時はPlan IDと組み合わせます。

例: `PLAN-20260724-USER-AUTH / WORK-002`

ExecPlanのDECは実装中の局所判断です。
複数機能へ継続的に影響する技術判断はADRへ昇格します。

`docs/`には複数タスクから参照する長期的な製品情報と証跡を置き、
`plans/`には特定タスクの実行中だけ更新する作業状態を置きます。