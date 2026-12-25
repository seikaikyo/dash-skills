# Dash Skills

**Claude Code スキル集**

[English](./README.en.md) | **日本語** | [正體中文](./README.md)

## 概要

Claude Code のスキルを一元管理 -- 自作の技術スタック規範 + 厳選された外部スキル、毎日自動同期。

## 収録スキル

> 自作 20 個 (`skills/`) + 外部収録 7 個 (`external/`)。外部スキルは毎日上流から自動同期。`cloudflare-security-audit` はバージョンを固定し、確認後にのみ更新。

### 自作 (`skills/`)

| スキル | 説明 |
|--------|------|
| **angular-primeng** | Angular 21 + PrimeNG 企業アプリ開発規範 (MES / ERP / 管理画面) |
| **fastapi-patterns** | FastAPI + SQLModel + Neon バックエンド規範 |
| **openspec** | 仕様駆動開発 (SDD) ワークフロー |
| **security-reviewer** | 脆弱性検出と修復、OWASP Top 10:2025・Agentic Applications 2026・GenAI LLM Top 10 2026 に対応付け |
| **build-error-resolver** | ビルド・TypeScript エラー即修復 |
| **refactor-cleaner** | 不使用コード整理とリファクタ統合 |
| **architecture-audit** | ドキュメントと実コード構造の差分監査 (CLAUDE.md) |
| **cis-design-system** | CIS 企業アイデンティティ設計規範 |
| **quality-gate** | フロントエンド品質ゲート (SEO / a11y / 性能 / UI-UX) |
| **doubt-driven-development** | 非自明な意思決定への新規コンテキスト敵対レビュー (tGD より改作, Apache-2.0) |
| **interview-me** | 要件不明時の意図抽出インタビュー (tGD より改作, Apache-2.0) |
| **sketch** | 使い捨て HTML モックアップ比較、2〜3 のデザイン方針バリアント (tGD より改作, Apache-2.0) |
| **security-scan** | 依存脆弱性・シークレット・SAST の三層スキャン、OWASP Top 10:2025 に対応付け |
| **security-radar** | セキュリティパッケージレーダー：毎日自動スキャンし「有効 / 人気 / 自身が安全」なセキュリティツールを収録、OWASP Top 10:2025・Agentic Applications 2026・LLM Top 10 2026 の 3 つのカバレッジ行列付き |
| **humanizer-zh-tw** | 中国語 AI 文体の痕跡を除去する書き換えツール (強制適用) |
| **humanizer-en** | 英語 AI 文体の痕跡を除去する書き換えツール |
| **interface-design** | ダッシュボード / 管理画面 / ツール向け craft-first 設計基盤と監査 |
| **webapp-uat** | デプロイ済みサイトの画面単位 UAT (agent-browser、3 サイズ RWD、3 言語 i18n、console/network、Sentry) |
| **ui-ux-pro-max** | 50以上の UI スタイル / 161 パレット / 57 フォントペア (nextlevelbuilder/ui-ux-pro-max-skill より取り込み, MIT) |
| **web-design-guidelines** | フロントエンド UI コードレビュー、固定ルールに照らして file:line で報告 (a11y / キーボード / フォーム / アニメーション / 性能) |

### 開発・デプロイ

| スキル | 説明 | ソース |
|--------|------|--------|
| **vercel-optimize** | Vercel のコスト・性能最適化監査（本番メトリクス基準） | vercel-labs/agent-skills |
| **agent-browser** | ブラウザ自動化 CLI (200以上のコマンド) | vercel-labs/agent-browser |

### UI/UX・デザイン

| スキル | 説明 | ソース |
|--------|------|--------|
| **frontend-design** | AI っぽさを排除したフロントエンドデザイン | anthropics/skills |

### テスト

| スキル | 説明 | ソース |
|--------|------|--------|
| **webapp-testing** | Playwright でローカル web アプリをテスト | anthropics/skills |

### セキュリティ / コンプライアンス

| スキル | 説明 | ソース |
|--------|------|--------|
| **cloudflare-security-audit** | マルチエージェント編成型ペネトレーション監査 (偵察 / 攻撃クラス / 検証レポート) | cloudflare/security-audit-skill |
| **gha-security-review** | GitHub Actions ワークフローのセキュリティレビュー (pwn request / 式インジェクション / 認証情報窃取) | getsentry/skills |
| **secret-serialization** | シリアライズ・ログ・エラーレポート経由のシークレット漏洩検出 (Python / JS / TS) | getsentry/skills |

## pi.dev 設定 (`pi-agent/`)

Claude Code スキルに加え、本リポジトリは pi.dev コーディングエージェントの個人設定も収録(読み込みで即適用)。

| ファイル | 役割 |
|----------|------|
| `AGENTS.md` | 作業スタイルとエンジニアリング規範 |
| `APPEND_SYSTEM.md` | 中核の行動制約(機密境界 / 外部操作の確認 / 誠実 / 簡潔) |
| `extensions/guardrails.ts` | 危険な git / 機密ファイル / emoji のガード |
| `settings.fragment.json` | skills と extensions を指定 |

インストールと配置は [`pi-agent/README.md`](./pi-agent/README.md) を参照。

## インストール

```bash
git clone https://github.com/seikaikyo/dash-skills.git
cd dash-skills
./scripts/install.sh
```

## 自動同期

launchd で毎日 06:00 にバックグラウンド実行、ログは `~/Library/Logs/dash-skills-auto-update.log`：

```bash
cp scripts/launchd/com.dash.skills-auto-update.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.dash.skills-auto-update.plist
```

当日の実行が未完了なら terminal を開いた時に再実行させるため、`~/.zshrc` に追加（すぐ戻る）：

```bash
[ "$(cat ~/Documents/github/dash-skills/.last-update 2>/dev/null)" = "$(date +%Y-%m-%d)" ] || launchctl kickstart gui/$(id -u)/com.dash.skills-auto-update 2>/dev/null
```

毎日自動：外部スキルの更新、自動 commit + push。agent-browser CLI は自動更新しない：リリース内容を確認してから `npm install -g agent-browser@<バージョン>` を手動で実行する。

## ライセンス

- 自作スキル：MIT License
- 外部スキル：各ソースのライセンスに準拠

## 作者

SeiKai Kyo

## ソース

外部スキルは各オープンソースコミュニティ由来、ライセンスは各ソースに準拠。主なソース：

- [Anthropic](https://github.com/anthropics/skills) -- frontend-design, webapp-testing
- [Vercel Labs](https://github.com/vercel-labs) -- agent-browser, vercel-optimize
- [Cloudflare](https://github.com/cloudflare/security-audit-skill) -- cloudflare-security-audit
- [Sentry](https://github.com/getsentry/skills) -- gha-security-review, secret-serialization
- 自作スキルのうち改作・取り込み元：nextlevelbuilder/ui-ux-pro-max-skill (MIT)、everything-claude-code (MIT)、tGD (Apache-2.0)
