# 每日同步推送前先接上遠端，沒推成功的隔天再推

- **type**: fix
- **建立日期**: 2026-12-22
- **session**: 161d67a4
- **status**: completed（2026-12-22）

## 背景

2026-12-22 06:00 的同步 commit 推送失敗。當時遠端多了別處合併的 commit，本機落後，推送前檢查用 `@{push}..HEAD` 算變更檔案，把遠端改過的檔案也算進來而擋下。腳本原本只在訊息含 non-fast-forward 時才 rebase，這次的失敗訊息不同，所以沒有接手。紀錄檔裡同類的推送失敗共 7 次。

## 變更內容

`scripts/auto-update.sh`：

1. 推送前先 `git fetch`，落後就 rebase 到 `origin/main`；有衝突就 abort 並寫進紀錄。
2. 本機有還沒推的 commit 時，當天沒有新變更也會再推一次。
3. `GITGUARDIAN_API_KEY` 在開頭存成腳本內的變數並從環境移除，抓上游與掃描外部內容的子程式不再繼承。

## 影響範圍

只有每日同步的提交與推送步驟。同步、遮蔽、閘門的流程與判斷不變。

## UI規格

無。

## 測試計畫

1. `scripts/tests/test_gate.py`、`scripts/tests/test_sync_hardening.py` 全數通過。
2. 在落後遠端、又有未推 commit 的實際狀態下由排程跑一次，確認先 rebase 再推送成功。
