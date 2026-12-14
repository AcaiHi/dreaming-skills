---
name: dreaming-skills
description: Evolves, simplifies, and hardens Agent Skills and workflows under No Eval, No Ship and the AGENTS.md Mission Alignment Gate via two modes: Mode A (Local Macro Overview using parse-session 30-day history and skill-lint multi-repo audits to open structured evolution Issues) and Mode B (AGY Remote Nightly Dreaming at 03:00 Asia/Taipei to review agent-patch Draft PRs and agent-feedback Issues, run Fresh Eval, verify designing-skills CI, and execute risk-tiered merges). Use when running macro skill audits, pruning bloated steps, processing nightly dreaming queues, or when the user asks "演化工作流", "大版總覽", "夜間做夢", "nightly dreaming", "dreaming-skills", "Prune", "retro", or "workflow optimization". Not for live daytime bug fixes or PR submission (use troubleshooting-skills), nor for authoring skills or static linting (use designing-skills).
---

# Dreaming Skills（技能夜間做夢與全局演化）

承接 `evolving-workflows` 的核心靈魂，以 **「假設 → 設計 Eval → 無記憶實測 → 憑證據去留」** 為骨幹，加入對照目標倉庫 `AGENTS.md` 與 `designing-skills` 規範的 **Mission Alignment Gate（初衷對齊閘門）**，並收斂為 **Mode A（本機大版全局總覽）** 與 **Mode B（AGY Remote 雲端夜間做夢）** 雙入口。

核心鐵律：**No Eval, No Ship（無實證不進主幹）。** 不論是把前線繞路法內建進 Skill、精修 Draft PR，或是刪除疑似累贅（Prune），未通過乾淨上下文 Fresh Eval 前不得定案。本套件必須全程保持 **`< 2 MiB` 且 `< 100` 個檔案**（不含二進位執行檔），以維持 AGY Remote 雲端上傳相容性。

複製此進度清單並在回覆中逐項勾選：

```text
Dreaming evolution progress:
- [ ] 1. Harvest / Triage: 彙整本機 30 天數據（Mode A）或白名單倉庫待辦單據（Mode B）
- [ ] 2. Trust & Mission Gate: 驗證提交者信任層級並對照 AGENTS.md 與 designing-skills 初衷邊界
- [ ] 3. Hypothesize & Design Evals: 產出演化假設與對應 Eval 案例（或 Explicit Drops）
- [ ] 4. Apply / Polish: 執行最小必要變更，補齊 -race 測試、雙語文件與 CHANGELOG.md
- [ ] 5. Fresh Eval & CI: 在無本輪記憶的新上下文實測，確認 designing-skills CI 全綠
- [ ] 6. Decide & Archive: 依風險分級合併發版或標記人工拍板，並留存 eval-record.json
```

---

## Mode A：本機大版全局總覽（Local Macro Overview）

適用於定期盤點跨對話系統性摩擦與多倉庫健康度（所有 CLI 皆透過 `PATH` 呼叫）：

1. **撈取 30 天跨對話證據**：執行 `parse-session scan --since 30d`（搭配 `parse-session grep "<關鍵詞>" --since 30d` 與 `parse-session dump <id>` 抽樣錯誤與繞路對話）找出跨專案反覆出現的卡點與重複手動步驟。
2. **全庫衛生與結構體檢**：對工作區內各公開開源 Skill 倉庫執行 `skill-lint check <repo> --profile oss-skill --strict`，盤點文件漂移、連結深度或紅線缺漏。
3. **四訊號分類與初衷對齊**：
   - **Friction（系統性摩擦）**：同一繞路法在多場對話反覆出現 → 候選 `Fix` / `Extract`。
   - **Correction（高頻糾正）**：人類多次打斷補充規則 → 候選 `Guard`（須先查目標 `AGENTS.md` 是否越界）。
   - **Repetition（重複確定性動作）**：每次耗 Token 重跑的固定格式或檢核 → 候選 `Extract`。
   - **Bloat（疑似累贅）**：長期未用、過時或與既有腳本重疊的指令 → 候選 `Prune`（須以 Ablation 驗證）。
   - 同步標註 **跨庫共性抽象**：若多個倉庫重複出現相同缺陷，提案抽至共用底座（如 `designing-skills`）。
4. **開出結構化大版 Issues**：依 [templates/evolution-plan.md](templates/evolution-plan.md) 整理候選假設、明確不收錄清單（Explicit Drops）與驗收基準，送出經 `skill-lint check --file <draft.md> --pii` 去敏後的結構化 GitHub Issue。

---

## Mode B：AGY Remote 雲端夜間做夢（03:00 Asia/Taipei）

適用於雲端排程自動巡檢或手動觸發（Run now），嚴格遵守以下雲端沙盒與安全邊界：

### 1. 雲端執行契約與快退機制
- **權限與分支紀律**：使用既設 `gh` OAuth 驗證；遠端預設阻擋直接推送 `main`，所有修復與精修一律透過特性分支（feature branch）與 Pull Request（`Closes #N`）推進。
- **工作區序列執行**：子代理統一使用 `inherit` 工作區**循序處理**單據，禁止在共享工作樹中平行改檔或並行重載測試。
- **白名單掃描與 0 件秒退**：僅掃描白名單內的自有公開 `AcaiHi/*` 倉庫，篩選帶有 `agent-patch` 標籤的 Draft PR 與 `agent-feedback` / 大版演化 Issue；若可處理待辦總數為 `0` 件，**立即結束並回報 0 件**，不空耗雲端額度。

### 2. Trust Gate（外部陌生貢獻者零執行隔離）
- 檢查 PR 作者或 Issue 提交者是否為倉庫擁有者本人（`AcaiHi`）。
- 若屬**外部陌生帳號**：**絕對禁止**執行該 PR 中的任何測試、建置腳本或程式碼，也不得將其合併。改為派發唯讀 `research` 子代理靜態檢視 Diff 與變更範圍，於 PR 留下審查摘要並貼上 `needs-maintainer` 標籤等待人工審核，隨即結束該單據。

### 3. Mission Alignment Gate（對照初衷防膨脹）
針對受信任來源的 Draft PR（含真實案例、解法、實戰效果與心得感想）與 Issue（含可重現繞路法），逐項對照目標倉庫的 **`AGENTS.md`（Scope & Non-Goals）** 與 **`designing-skills`** 規範：
- **符合核心邊界**：將驗證有效的繞路邏輯正式整合進核心 CLI 或 `SKILL.md`，或接手精修 Draft PR 內容。
- **偏離初衷或屬邊緣特例**：禁止把單一特例塞進核心程式或 `SKILL.md` 造成「溫水煮青蛙式膨脹」；改將解法收斂至 `examples/` 或 Cookbook 參考檔，或貼上 `needs-maintainer` 請維護者拍板，並記錄於 Explicit Drops。

### 4. 品質補完、Fresh Eval 與 CI 自動修補
- **補齊工程資產**：依目標倉庫語言規範補齊單元測試（Go 倉庫必跑 `go vet ./...` 與 `go test -race -count=1 ./...`）、更新雙語文件（`README.md` / `README.en.md`）與 `CHANGELOG.md`。
- **乾淨上下文 Fresh Eval**：派發沒有本輪修改記憶的獨立新上下文（Fresh Agent）依 [reference/eval-playbook.md](reference/eval-playbook.md) 實測目標情境，並依 [templates/eval-record.json](templates/eval-record.json) 留存結果於倉庫 `evals/eval-record.json`。
- **推分支觸發 CI**：推送至特性分支，等待 `AcaiHi/designing-skills` Reusable Workflow（`skill-hygiene.yml@v1`）與各平台測試完成；若 CI 紅燈，依報錯診斷並**自動修正一次後重推**，仍失敗則停止自動合併並貼 `needs-maintainer`。

### 5. 風險分級合併與發版（Risk-Tiered Merge）

| 風險條件與驗證結果 | 處置動作 | 附帶標籤與輸出 |
|---|---|---|
| **低風險常規升級**（無 Breaking Change、未觸及 Windows COM/UIA/Win32 橋接），且 CI 全綠 ＋ Fresh Eval 通過 | 執行 Squash Merge 合併進 `main`，並建立 SemVer Tag 觸發 Release workflow 發布跨平台執行檔與 `checksums.txt` | 產出晨間戰報（含 Issue/PR/Release 連結與實測摘要） |
| **高風險／破壞性變更／架構重構**，或 CI / Fresh Eval 仍有未決異常 | 不得自動合併；將 Draft PR 轉為 Ready PR 並附上完整測試與評估報告 | 貼上 `needs-maintainer` 等待人工維護者拍板 |
| **觸及 Windows COM / UIA / Win32 橋接實機行為** | 不得僅憑 Linux CI 合併；轉為 Ready PR 並列出 Windows 端到端待驗清單 | 同時貼上 `needs-maintainer` 與 `needs-windows-e2e` |

---

## 核心演化六步法與 Eval 方法對照

每次實質改動（不論源自 Mode A 或 Mode B）皆須遵守 `No Eval, No Ship` 對應驗證門檻，詳細實操見 [reference/eval-playbook.md](reference/eval-playbook.md)：

| 改動類型 | Eval 方法 | 通過門檻（Ship Gate） |
|---|---|---|
| **Guard（新增規則）** | Baseline vs. Treatment | 舊版無該規則時乾淨環境必踩雷；新版穩定過關 |
| **Prune（刪除累贅）** | Ablation（消融測試） | 移除目標規則後，常規題與邊界誘惑題通過率皆不降且步驟更精簡；一旦失守立即回滾並保留護欄 |
| **Propose（更優流程）** | A/B Comparison | 同組真實測題中，新流程在正確率不降的前提下於步驟數、穩定度或維護成本明確勝出 |
| **Fix / Extract（修補／腳本化）** | Regression & Edge Tests | 重現原踩坑的測資修前必敗、修後必過，並補測邊界輸入且現有測試無退步 |

## 決策與留存紅線

- **Pass**：僅在證據齊備時保留改動，並將 Eval 案例留存於目標倉庫 `evals/eval-record.json` 作為下次瘦身或升級的回歸題庫。
- **Fail / Regression**：立即回滾該項變更（若為 Prune 失敗，須補註該護欄防禦的失效模式），或修正假設重新驗證。
- **禁止自欺**：不得只改文件不跑乾淨環境實測，不得帶著本輪除錯記憶自行打分，不得在無對照證據下宣告優化完成。
