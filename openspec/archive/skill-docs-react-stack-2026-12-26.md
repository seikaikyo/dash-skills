---
title: 四個自建 skill 的說明改成 React 與單檔提案的做法
type: docs
session: 0fad4c59
status: completed
---

# 四個自建 skill 的說明改成 React 與單檔提案的做法

## 變更內容
- architecture-audit：路由數改數 Next.js App Router 的 page.tsx，範例路徑一起換。
- openspec：單檔提案用 git mv 歸檔，範本補 session 與 UI規格 欄位。
- security-radar：技術棧說明改成 Next.js / React 為主，保留既有 Nuxt 3 站。
- web-design-guidelines：審查範圍加入 tsx，觸控目標下限從 24×24 改 28×28 CSS px。

## 影響範圍
只有 skills/ 底下四個 SKILL.md 的文字，沒有程式與同步流程的改動。

## UI規格
無。

## 測試計畫
1. 看過完整差異，確認只動這四個檔。
2. gitleaks 掃過要推送的提交，沒有金鑰。
