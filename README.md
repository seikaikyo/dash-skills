# Dash Skills

**Claude Code Skills Collection**

[English](./README.en.md) | [日本語](./README.ja.md) | 正體中文

## 概述

集中管理 Claude Code 的 Skills -- 自建的技術棧規範 + 收錄的外部 Skills，搭配每日自動同步機制。

## 包含的 Skills

> 自建 20 個 (`skills/`) + 外部收錄 7 個 (`external/`)。外部 skill 每日從上游自動同步，`cloudflare-security-audit` 固定版本，審過才升級。

### 自建 Skills (`skills/`)

| Skill | 描述 |
|-------|------|
| **angular-primeng** | Angular 21 + PrimeNG 企業應用開發規範 (MES / ERP / 後台) |
| **fastapi-patterns** | FastAPI + SQLModel + Neon 後端開發規範 |
| **openspec** | 規格驅動開發 (SDD) 工作流程 |
| **security-reviewer** | 安全漏洞檢測與修復，對照 OWASP Top 10:2025、Agentic Applications 2026、GenAI LLM Top 10 2026 |
| **build-error-resolver** | 建構與 TypeScript 錯誤快速修復 |
| **refactor-cleaner** | 死代碼清理與重構整合 |
| **architecture-audit** | 架構文件稽核，比對 CLAUDE.md 與實際程式碼結構 |
| **cis-design-system** | CIS 企業識別設計規範建立與維護 |
| **quality-gate** | 前端品質閘門 (SEO / 無障礙 / 效能 / UI-UX) |
| **doubt-driven-development** | 非平凡決策的新鮮 context 對抗審查 (改寫自 tGD, Apache-2.0) |
| **interview-me** | 需求不明時的意圖萃取訪談 (改寫自 tGD, Apache-2.0) |
| **sketch** | 拋棄式 HTML mockup 比稿，2 到 3 個設計立場變體 (改寫自 tGD, Apache-2.0) |
| **security-scan** | 相依漏洞 / 機密 / SAST 三層外部掃描，結果對回 OWASP Top 10:2025 |
| **security-radar** | 資安套件情報雷達：每日自動掃描並收錄「有效 / 熱門 / 自身安全」的資安工具，附 OWASP Top 10:2025、Agentic Applications 2026、LLM Top 10 2026 三張涵蓋矩陣 |
| **humanizer-zh-tw** | 去除中文 AI 寫作痕跡的改寫工具 (強制套用) |
| **humanizer-en** | 去除英文 AI 寫作痕跡的改寫工具 |
| **interface-design** | 儀表板 / 後台 / 工具類介面的 craft-first 設計基礎與稽核 |
| **webapp-uat** | 對部署站做逐畫面 UAT (agent-browser、三尺寸 RWD、三語 i18n、console/network、Sentry) |
| **ui-ux-pro-max** | 50+ UI 風格 / 161 色彩 / 57 字型配對 (內化自 nextlevelbuilder/ui-ux-pro-max-skill, MIT) |
| **web-design-guidelines** | 前端 UI 程式碼審查，對照固定規則回報 file:line (無障礙 / 鍵盤 / 表單 / 動畫 / 效能) |

### 開發與部署

| Skill | 描述 | 來源 |
|-------|------|------|
| **vercel-optimize** | Vercel 成本與效能優化審查（以正式環境 metrics 為準） | vercel-labs/agent-skills |
| **agent-browser** | 瀏覽器自動化 CLI (200+ 指令) | vercel-labs/agent-browser |

### UI/UX 與設計

| Skill | 描述 | 來源 |
|-------|------|------|
| **frontend-design** | 反 AI 罐頭風格的前端設計 | anthropics/skills |

### 測試

| Skill | 描述 | 來源 |
|-------|------|------|
| **webapp-testing** | 用 Playwright 測試本地 web app | anthropics/skills |

### 資安 / 合規

| Skill | 描述 | 來源 |
|-------|------|------|
| **cloudflare-security-audit** | 多 agent 編排式滲透審計 (偵察 / 攻擊類別 / 驗證報告) | cloudflare/security-audit-skill |
| **gha-security-review** | GitHub Actions 工作流程資安審查 (pwn request / 表達式注入 / 憑證外流) | getsentry/skills |
| **secret-serialization** | 找金鑰經由序列化、log、錯誤回報外流 (Python / JS / TS) | getsentry/skills |

## pi.dev 配置 (`pi-agent/`)

除了 Claude Code skills，本 repo 也收錄 pi.dev coding agent 的個人工作配置,讀檔即生效。

| 檔案 | 作用 |
|------|------|
| `AGENTS.md` | 工作風格與工程紀律 |
| `APPEND_SYSTEM.md` | 核心行為約束(機密邊界 / 對外確認 / 誠實 / 簡潔) |
| `extensions/guardrails.ts` | 危險 git / 機敏檔 / emoji 攔截 |
| `settings.fragment.json` | 指向 skills 與 extensions |

安裝與位置說明見 [`pi-agent/README.md`](./pi-agent/README.md)。

## 安裝

```bash
git clone https://github.com/seikaikyo/dash-skills.git
cd dash-skills
./scripts/install.sh
```

## 自動同步

由 launchd 每天 06:00 在背景執行，輸出寫入 `~/Library/Logs/dash-skills-auto-update.log`：

```bash
cp scripts/launchd/com.dash.skills-auto-update.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.dash.skills-auto-update.plist
```

`~/.zshrc` 加下面這行，當天還沒跑完時開 terminal 會補觸發（立即返回，不佔前景）：

```bash
[ "$(cat ~/Documents/github/dash-skills/.last-update 2>/dev/null)" = "$(date +%Y-%m-%d)" ] || launchctl kickstart gui/$(id -u)/com.dash.skills-auto-update 2>/dev/null
```

每日自動：

- 從官方來源更新外部 skills SKILL.md
- agent-browser CLI 不自動升級：確認發版內容後手動執行 `npm install -g agent-browser@<版本>`
- 有變更自動 commit + push

## 技術棧總覽

| 層級 | 技術選擇 |
|------|---------|
| 前端（企業） | Angular 21 + PrimeNG |
| 前端（一般） | Vite + Vue 3 + PrimeVue |
| 後端 | FastAPI + SQLModel |
| 資料庫 | Neon PostgreSQL |
| 前端部署 | Vercel |
| 後端部署 | Render |

## 授權

- 自建 Skills：MIT License
- 外部 Skills：依各來源授權

## 作者

SeiKai Kyo (許正解)

## 致謝

外部 skill 來自各開源社群,授權依各來源。主要來源:

- [Anthropic](https://github.com/anthropics/skills) -- frontend-design, webapp-testing
- [Vercel Labs](https://github.com/vercel-labs) -- agent-browser, vercel-optimize
- [Cloudflare](https://github.com/cloudflare/security-audit-skill) -- cloudflare-security-audit
- [Sentry](https://github.com/getsentry/skills) -- gha-security-review, secret-serialization
- 自建 skill 中改寫或內化的來源：nextlevelbuilder/ui-ux-pro-max-skill (MIT)、everything-claude-code (MIT)、tGD (Apache-2.0)
