# cloudflare-security-audit 固定上游版本

- **type**: fix
- **建立日期**: 2026-12-25
- **status**: completed（2026-12-25）

## 背景

上游改版頻繁，2026-12 到目前為止動到這個 skill 的 commit 有 64 個。新版檔案多，掃描器無法完整檢查其中一部分，要人工看過才能放行；放行又綁檔案內容，上游一改就失效。跟著最新版走，每次改版都會被隔離、都要重審。

## 變更內容

1. `scripts/update-external.sh`：改為只抓固定的 commit `ff8913c`（2026-12-17），也就是 2026-12-25 同步已通過閘門的那一版。抓不到時跳過，保留現有內容，並照舊列入同步失敗清單。
2. `CLAUDE.md` 與三份 README 註明這個 skill 是固定版本。

升級方式：看過上游差異後改腳本裡的 `ref`，下次同步照常經過閘門。

## 影響範圍

只有 cloudflare-security-audit 的抓取步驟。`external/` 內容不變，其他外部 skill 照舊每日同步，閘門規則不變。上游的修正不會自動進來，要定期看上游有沒有需要的更新。

## UI規格

無。

## 測試計畫

1. `scripts/tests/test_gate.py`、`scripts/tests/test_sync_hardening.py` 全數通過。
2. 新增兩個測試：同步抓的是完整的 commit 雜湊；抓不到固定的 commit 時保留現有內容。
3. 實際同步一次，`external/cloudflare-security-audit` 沒有差異。
