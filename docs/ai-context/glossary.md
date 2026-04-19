# glossary.md — 用語集

> プロジェクト固有の用語・略語を定義します。
> AIと人間の共通言語にするために正確に記載してください。

## ビジネスドメイン用語

| 用語 | 説明 | 別名 |
|---|---|---|
| Ecca | このシステムのオーナー。インドネシアで靴・化粧品等を販売する個人ビジネスオーナー | - |
| WA | WhatsApp の略称。このプロジェクトで最も重要な顧客チャネル | WhatsApp |
| WA Line | WhatsApp の番号・回線。Ecca ビジネスでは2回線を運用 | WA #1 / WA #2 |
| WA Team | WhatsApp を担当する2名のチームメンバー | - |
| LINE Group | チーム内部連携に使う LINE グループ。顧客対応チャネルではない（内部のみ） | - |
| Close Book | Ecca が毎夜行う日次精算作業（LINE Group ↔ Google Sheets の照合・入金確認） | - |
| Escalation | AI が対応できない複雑・センシティブなケースを人間（Ecca/チーム）に引き継ぐこと | Human Takeover |
| First Reply | 顧客からの問い合わせに対する最初の返信。AI が自動送信する対象 | Auto Reply |

## 顧客チャネル

| チャネル | 担当 | 自動化可否 |
|---|---|---|
| Instagram DM | Ecca 本人（手動） | 不可（プライベートアカウントのため） |
| WhatsApp #1 | WA チームメンバー | 可（WhatsApp Cloud API 経由） |
| WhatsApp #2 | WA チームメンバー | 可（WhatsApp Cloud API 経由） |

## 商品カテゴリ

| カテゴリ | 説明 |
|---|---|
| Shoes | 靴・サンダル類 |
| Drugstore | 日用品・ドラッグストア商品 |
| Branded Item | ブランド品 |
| Food | 食品・食料品 |
| Souvenirs | お土産・雑貨 |

## サプライヤー区分

| 区分 | 担当 |
|---|---|
| Japan suppliers | Ecca 本人が管理 |
| Overseas suppliers（Turkey / Thailand / Singapore） | アシスタントが管理 |

## 問い合わせ分類（Inquiry Classification）

| 分類 | 説明 | 対応 |
|---|---|---|
| Price Inquiry | 価格確認 | AI 自動返信 |
| Stock Check | 在庫確認 | AI 自動返信 |
| Shipping | 配送方法・追跡 | AI 自動返信 |
| Order | 注文処理 | AI 自動返信（基本）→ 複雑なら Escalation |
| Complaint | クレーム・返品 | 即 Escalation |
| VIP / Sensitive | VIP 顧客・センシティブな内容 | 即 Escalation |

## 技術用語（プロジェクト固有の使い方）

| 用語 | このプロジェクトでの意味 |
|---|---|
| Action | 単一責務のビジネス操作クラス（`app/Actions/`） |
| Service | 複数Actionを束ねる上位サービスクラス（`app/Services/`） |
| ADR | Architecture Decision Record（意思決定記録） |
| Gate | Laravel認可の仕組み（Policy経由で呼ぶ） |
| RCID | Requirement Change ID（要件変更ID・トレーサビリティ用） |
| Inertia.js | Laravel とフロントフレームワークをサーバー駆動でつなぐアダプター |
| Pinia | Vue 3 公式推奨の状態管理ライブラリ |
| Composable | `use~` 命名の関数。Composition API のロジックを再利用可能な形で切り出したもの |
| Page コンポーネント | Inertia のルートに対応する `Pages/` 配下の `.vue` ファイル |
| Webhook | WhatsApp Cloud API からの着信メッセージ通知エンドポイント |

## 略語

| 略語 | 正式名称 |
|---|---|
| WA | WhatsApp |
| BA | Business Analyst |
| ADR | Architecture Decision Record |
| PII | Personally Identifiable Information（個人識別情報） |
| ERD | Entity Relationship Diagram |
| MVP | Minimum Viable Product |
| WA Cloud API | WhatsApp Business Cloud API（Meta 提供） |

## ステータス定義（Order）

| ステータス | 意味 |
|---|---|
| pending | 注文受付済み・未確認 |
| confirmed | Ecca / チームが確認済み |
| processing | 発送準備中 |
| shipped | 配送済み |
| delivered | 着荷確認済み |
| cancelled | キャンセル |
