# project-summary.md — プロジェクト全体要約

> AIが最初に読むファイルです。3〜5分で全体像を把握できるように保ちます。
> 詳細は各 `docs/` ファイルを参照してください。

## プロジェクト概要

| 項目 | 内容 |
|---|---|
| プロジェクト名 | Ecca Business Systemization |
| 目的 | Ecca のインドネシア小規模ビジネス（靴・化粧品販売）の業務を自動化・効率化する |
| 対象ユーザー | Ecca（オーナー・管理者）、WA チームメンバー × 2（一般ユーザー） |
| フェーズ | Phase 1 MVP（顧客データダッシュボード） |

## ビジネス背景

- Instagram（プライベートアカウント）と WhatsApp（2番号）で顧客対応
- Shopify で注文管理（既存システム・置き換えなし）
- **最大の課題**: 膨大な WA メッセージへの手動対応、顧客データの分散管理

## 技術スタック

| 層 | 技術 |
|---|---|
| Backend | Laravel 12 |
| DB | MySQL 8 |
| Frontend | Vue.js 3 + Inertia.js |
| Auth | Laravel Sanctum |
| Queue | Laravel Horizon + Redis |
| External API | WhatsApp Cloud API（Meta）、Claude API（Anthropic）、Google Sheets API |

## 主要ドメイン

| ドメイン | 説明 | 主なモデル |
|---|---|---|
| users | システムユーザー管理・認証（Ecca / チームメンバー） | User, Role |
| customers | 顧客情報（名前・住所・電話・WA番号） | Customer |
| orders | 注文管理（カテゴリ別・ステータス管理） | Order, OrderItem |
| conversations | WA 会話履歴・メッセージ管理 | Conversation, Message |
| inventory | 商品カテゴリ・在庫状況 | Product, Category |

## ディレクトリ構成（概要）

```
app/
  Http/Controllers/   - コントローラ（薄く保つ）
  Services/           - ビジネスロジック
  Actions/            - 単一責務アクションクラス
  Models/             - Eloquent モデル
  Policies/           - 認可ポリシー
docs/                 - 設計ドキュメント全体
.claude/              - Claude Code 用ルール・コマンド
```

詳細は `docs/ai-context/module-map.md` を参照。

## 開発フェーズ概要

| フェーズ | 内容 | ステータス |
|---|---|---|
| Phase 1 | 顧客データダッシュボード + Google Sheets 連携 | **現在対象** |
| Phase 2 | WhatsApp Cloud API + AI 自動返信 | 未着手 |
| Phase 3 | 在庫管理 + 注文ライフサイクル統合 | 未着手 |

## 現在のフォーカス

**Phase 1**: Gate 0（ai-context 記入）→ Gate 1（requirements.md 承認）→ Gate 2（use-cases.md 承認）

次のアクション: `docs/product/requirements.md` レビュー → `docs/product/use-cases.md` 作成

## 読む順序（AIへの案内）

1. このファイル（概要把握）
2. `docs/ai-context/glossary.md`（用語把握）
3. `docs/product/requirements.md`（要件把握）
4. タスクに応じた詳細ドキュメント（CLAUDE.md の対応表を参照）
