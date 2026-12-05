# 移除沒在用的外部 skill，外部剩 7 個

- **type**: chore
- **建立日期**: 2026-12-05
- **status**: completed（2026-12-05）

## 背景

2026-12-05 使用者看了外部 skill 清單，說「沒用到的處理掉吧」、「你覺得有用的再留下來」，看過逐項清單後同意「照這個版本做」。

用量依據：掃過本機全部對話紀錄裡的 Skill 工具呼叫與斜線指令。24 個外部 skill 裡，直接呼叫過 repo 這一份的只有 agent-browser（5 次）與 cloudflare-security-audit（2 次）。docx、pptx、xlsx 有用過，但叫的是 claude.ai 同步下來的 `anthropic-skills:` 那一份，不是 repo 收錄的這一份。

## 留下的 7 個

| skill | 理由 |
|-------|------|
| agent-browser | 有用過；全域規則指定驗證、截圖一律用它 |
| cloudflare-security-audit | 有用過；沒有其他來源提供 |
| frontend-design | 全域規則列為手動 skill；claude.ai 與外掛都沒有同一份 |
| webapp-testing | 全域規則指定捲動、動畫、計時要用 Playwright 驗；沒有其他來源 |
| vercel-optimize | 自建的 fastapi-patterns 指向它做成本與效能審查；Vercel 外掛沒有同一份 |
| gha-security-review | 從 sentry-security-review 拆出。GitHub Actions 工作流程被利用的寫法（pwn request、表達式注入、透過 CI 的提示注入）；自建的 security-reviewer、security-scan 都沒涵蓋 |
| secret-serialization | 從 sentry-security-review 拆出。金鑰經 pydantic model_dump、repr、JSON.stringify、log、追蹤資料、錯誤回報外流；後端是 FastAPI 加 Sentry，現有 skill 沒涵蓋 |

## 移除的 19 個

| 類別 | skill | 理由 |
|------|-------|------|
| claude.ai 已內建同一份（`anthropic-skills:`） | algorithmic-art、brand-guidelines、canvas-design、doc-coauthoring、docx、internal-comms、mcp-builder、pdf、pptx、skill-creator、theme-factory、web-artifacts-builder、xlsx | 重複；實際使用時叫的都是內建那一份 |
| Claude Code 已內建 | claude-api | 官方文件 skills.md 列為隨附 skill；repo 這一份 12-03 起一直被閘門隔離 |
| 外掛已涵蓋 | neon-skills（Neon 外掛）、react-best-practices、deploy-to-vercel（Vercel 外掛） | 重複；neon-skills 也沒有頂層 SKILL.md，從沒載入過 |
| 整包載入不到 | sentry-security-review | 32 個子 skill 放在同一個目錄底下多一層，Claude Code 只讀 `~/.claude/skills/<名稱>/SKILL.md`（官方文件 skills.md:164），一個都沒載入過。有用的兩個改為獨立收錄，其餘多半是 Sentry 內部流程，或與自建 security-reviewer、內建 /security-review、/code-review 重疊 |
| 沒在用 | slack-gif-creator | 從沒用過，使用者確認沒用 |

doc-coauthoring 另有授權疑慮：上游沒有授權檔，也沒有標註授權。

## 變更內容

1. `git rm -r` 上面 19 個 `external/` 目錄。
2. 新增 `external/gha-security-review`、`external/secret-serialization`。內容取自 HEAD 裡已通過閘門的 sentry-security-review 對應子目錄，與上游 getsentry/skills main 逐檔 blob 雜湊相同（2026-12-05 比對），各附上游 LICENSE（Apache-2.0）。
3. `scripts/update-external.sh`：
   - 刪掉 18 個 skill 的同步函數、平行更新清單、指令分派、可用清單；`update_react_best_practices`、`update_neon_skills`、`update_sentry_security_review` 整段刪除。`_update_anthropic_skill`、`_update_vercel_agent_skill` 仍有留下的 skill 在用，保留。
   - 新增 `update_sentry_skills`：clone getsentry/skills，只把 `skills/gha-security-review`、`skills/secret-serialization` 各自複製成獨立目錄並附 LICENSE；沿用 `_src_dir_ok`、`_copy_plain` 與 SKILL.md 不可是連結的檢查。指令分派名稱 `sentry-skills`、`gha-security-review`、`secret-serialization`。
   - agent-browser 同步時多抓上游根目錄的 LICENSE（Apache-2.0），沿用 `_copy_plain`。
4. 三份 README：刪掉對應列與空掉的分類，資安分類加兩列，致謝刪 Neon、改 Anthropic、Vercel Labs、Sentry 的項目，外部數量 24 改 7。
5. `CLAUDE.md`：外部數量 24 改 7。
6. `.scanignore`：唯一的內容是 neon-skills 的檔案，整個刪除。
7. `pi-agent/settings.fragment.json`：刪掉已移除的路徑，加兩個新目錄。
8. 測試：
   - `scripts/tests/test_sync_hardening.py`：原本借 sentry-security-review 同步函數的兩個測試（固定檔名來源是連結時不讀、來源目錄是連結時拒絕）改用 `sentry-skills`，斷言不變；新增一個測試確認兩個 skill 各自成獨立目錄、附 LICENSE，其他子 skill 不會被抓進來。
   - `scripts/tests/test_pi_guardrails.mjs`：刪掉 neon-skills 的例外（目錄已不存在，條件變嚴不變鬆）。
9. 本機（不進 repo）：`gate-allow.tsv` 刪 3 行、`scan-incomplete-allow.tsv` 刪 118 行（皆屬移除項目），另把 sentry-security-review 底下 gha-security-review 的 3 行改掛到新名稱。改前的備份在當次 session 的暫存資料夾。掃描報告、基準與隔離複本留作紀錄。

## 影響範圍

- `external/` 從 24 個剩 7 個；每日同步要 clone 的上游從 7 個剩 5 個（anthropics/skills、vercel-labs/agent-skills、vercel-labs/agent-browser、cloudflare/security-audit-skill、getsentry/skills）。
- claude-api 不再同步，12-03 起每天被閘門隔離的問題一併消失。
- `~/.claude/skills` 裡 19 個連結變成死連結，下一次每日同步跑 `link.sh` 時清掉，並新增兩個新目錄的連結。
- 使用者要用 docx、pdf 這類功能時由 claude.ai 同步的 `anthropic-skills:` 版本提供；Neon、Vercel 部署由各自外掛提供。
- agent-browser 的 LICENSE 由下一次每日同步經閘門帶進來（沙箱內無法 clone GitHub，本次沒有手動放）。

## UI規格

無畫面變更。

## 測試計畫與結果

1. `bash -n scripts/update-external.sh` 通過。
2. `update-external.sh --list` 列 7 個；同步函數 6 個（sentry 一個函數抓兩個），平行清單與指令分派各 6 項，三者一致。
3. `grep` 確認 `scripts/`、README、`CLAUDE.md`、`pi-agent/` 不再提到移除的 skill。
4. 三份 README 與 `CLAUDE.md` 的外部數量為 7，等於 `ls external | wc -l`。
5. `test_gate.py` 10 項、`test_gate_structure.py` 28 項、`test_sync_hardening.py` 80 項全過；`node --test scripts/tests/test_pi_guardrails.mjs` 11 項全過。
6. 新目錄 17 個檔案的 `git hash-object` 與上游 tree 的 blob 雜湊逐一相同。
