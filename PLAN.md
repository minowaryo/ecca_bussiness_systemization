# PLAN.md — 開発計画

最終更新: 2026-04-19

---

## フェーズ計画

| フェーズ | 内容 | ステータス |
|---|---|---|
| Phase 1 | 顧客データダッシュボード + Google Sheets 連携 | **進行中** |
| Phase 2 | WhatsApp Cloud API + AI 自動返信 | 未着手 |
| Phase 3 | 在庫管理 + 注文ライフサイクル統合 | 未着手 |

---

## 現在の作業：Gate 0 → Gate 1

### 完了
- [x] `docs/original-docs/` 一次資料の読み込み・要件整理
- [x] `docs/ai-context/project-summary.md` 記入
- [x] `docs/ai-context/glossary.md` 記入
- [x] `docs/product/requirements.md` 記入（Gate 1 レビュー待ち）

### 次のアクション
- [ ] `docs/product/requirements.md` — Ryo レビュー・承認（Gate 1）
- [ ] `docs/product/use-cases.md` — AI 叩き台生成（Gate 1 承認後）
- [ ] `/generate-mock` — 画面モック生成（Gate 1 承認後）
- [ ] `docs/product/use-cases.md` — 最終承認（Gate 2）
- [ ] `docs/architecture/data-model.md` — データモデル設計（Gate 2 承認後）
- [ ] `docs/adr/` — 技術選定 ADR 作成
- [ ] Gate 3 承認 → コード生成開始

---

## Phase 1 実装対象（Gate 3 通過後）

1. Laravel + Vue.js + MySQL プロジェクトセットアップ
2. 認証（管理者 / 一般ユーザー 2役割）
3. Google Sheets API 連携（既存シート読み取り）
4. 顧客データ統合ダッシュボード
5. カテゴリ別注文ビュー

---

## 完了条件（Phase 1 MVP）

- Ecca とチームメンバーが Web ブラウザから全顧客データを1画面で確認できる
- Google Sheets のデータが正しくインポートされている
- 認証が機能し、権限別に表示制御されている
