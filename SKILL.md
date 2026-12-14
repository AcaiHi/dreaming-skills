---
name: evolving-workflows
description: Evolves, simplifies, and hardens existing workflows, skills, SOPs, and automation scripts using post-task feedback, execution evidence, and empirical evaluations (baseline vs. treatment, ablation, A/B, and regression tests). Use after finishing a task or reviewing a past session when the user wants to turn lessons learned into scripts or rules, fix workflow bugs, propose better steps, prune bloated instructions, or verify workflow optimizations ("演化工作流", "流程優化", "收斂經驗", "結案優化", "刪除累贅", "eval 驗證流程", "retro", "workflow optimization"). Not for authoring a brand-new skill from scratch or static skill linting (use designing-skills).
---

# Evolving Workflows（演化工作流）

利用真實任務結束後的現場回饋與證據，透過「假設 → Eval 實測 → 憑證據去留」的閉環，持續強化、簡化並修剪既有工作流（包含 Skill、腳本與工具、SOP、檢查點）。本準則不綁定任何特定專案或外部工具。

核心鐵律：**No Eval, No Ship。** 不論是新增規則、修補腳本、Agent 主動提出更好的流程，或是刪除疑似累贅的步驟，在沒有經過 Eval 實證前都是未證實的假設，不得直接定案。

複製此進度清單並在回覆中逐項勾選：

```
Workflow evolution progress:
- [ ] 1. Harvest: 從現場證據抽取摩擦點、糾正點、重複動作與疑似累贅
- [ ] 2. Hypothesize: 整理改動假設與明確捨棄清單，請使用者確認範圍
- [ ] 3. Design Evals: 為每項核准假設配對對應的 Eval 案例與通過標準
- [ ] 4. Apply: 執行最小必要變更（維持通用層與任務層分離）
- [ ] 5. Fresh Eval: 在無本輪記憶的乾淨環境實測，記錄對照證據
- [ ] 6. Decide & Archive: 依證據保留或回滾，並將 Eval 案例留存為回歸題庫
```

## 1. Harvest（從現場取證）

只依據可查證的現場證據分析，不憑印象腦補。來源可以是目前對話尾端、跨對話紀錄、git diff、錯誤日誌或使用者口頭回饋；若工作環境已有日誌或對話剖析工具可優先使用，沒有則直接檢視原始紀錄與產出。

只抽取四類高訊號素材，過濾過程閒聊與雜訊：

1. **Friction（摩擦點）**：反覆重試、工具報錯、靠臨時 workaround 才勉強過關的環節。
2. **Correction（人類糾正）**：使用者主動打斷、更正或補充隱性規則的地方。
3. **Repetition（重複確定性動作）**：每次都靠人工或 LLM 手動執行，但規則固定、易出錯或高耗 Token 的步驟。
4. **Bloat（疑似累贅）**：本次全程未派上用場、彼此重複、過時，或造成執行者猶豫與繞路的舊規則或步驟。

## 2. Hypothesize（假設分流與捨棄閘門）

先不直接改檔案。依 [templates/evolution-plan.md](templates/evolution-plan.md) 產出精簡提案，將每項候選改動歸類為五種動作之一，並寫明「如何驗證它真的比較好」：

- **Fix（修補缺陷）**：把臨時 workaround 轉成既有腳本、工具或流程的正式修復。
- **Extract（腳本化／新功能）**：把確定性高、需精準計算或檢核的動作抽成可重跑腳本／CLI。
- **Propose（提出更優流程）**：Agent 主動檢視既有流程，提出步驟更短、錯誤率更低或介面更乾淨的替代路徑。
- **Prune（刪除累贅）**：點名疑似冗餘的舊規則、死步驟或過度防呆，申請以消融測試驗證是否可安全刪除。
- **Guard（補上防呆規則）**：僅收錄「全新執行者沒看到就必踩」的規則；維持**共通平台層**與**單一任務層**分離，新增前先檢查能否合併既有條目。

同時必須列出 **Explicit Drops（明確不收錄清單）**：一次性的環境偶發事故（如暫時性網路抖動、單一特例資料）直接明列排除理由，防止流程膨脹。

請使用者確認要推進的假設範圍後，再進入第 3 步。

## 3. Design Evals（先寫驗收題，再動手改）

每種改動對應不同的驗證方法，詳見 [reference/eval-playbook.md](reference/eval-playbook.md) 與紀錄格式 [templates/eval-record.json](templates/eval-record.json)：

| 改動類型 | Eval 方法 | 通過門檻（Ship Gate） |
| --- | --- | --- |
| **Guard（新增規則）** | Baseline vs. Treatment | 舊版必踩雷，新版於乾淨環境穩定過關 |
| **Prune（刪除累贅）** | Ablation（消融測試） | 拿掉該規則／步驟後，常規與邊界題通過率不降且更精簡；一旦失守即證明為必要護欄，立刻保留 |
| **Propose（更優流程）** | A/B Comparison | 舊流程 vs. 新流程跑同組真實情境，新流程在正確率不降的前提下於步驟數、穩定度或成本勝出 |
| **Fix / Extract（修補／腳本化）** | Regression & Edge Tests | 這次踩到的坑寫成可重跑測資，修前必敗、修後必過，且既有行為無退步 |

## 4. Apply（最小必要變更）

- 僅修改使用者核准的項目，不順手重構或格式化無關檔案。
- 寫進腳本的改動須自帶清楚的錯誤訊息與非零結束碼；寫進規則文件的改動須與既有結構對齊，不塞入時間敏感措辭或憑證。
- 若本輪同時調整腳本與說明文件，兩者同步更新，避免文件落後於工具。

## 5. Fresh Eval（乾淨環境實測）

- 規則、SOP 與流程類的 Eval **必須在沒有本輪對話記憶的乾淨上下文（fresh agent / clean session）執行**，嚴禁帶著剛踩坑的記憶自己幫自己打分數。
- 腳本與程式類的 Eval 必須以真實邊界輸入與非理想資料實跑，不得僅靠口頭推演或 mock 假設通過。
- 若在極長對話尾端進行演化，優先建議開啟乾淨新對話或派發無上下文子代理執行實測，避免歷史試錯雜訊污染判斷。

## 6. Decide & Archive（憑證據拍板與留存）

- 逐項對照 Eval 結果表（Baseline vs. Candidate）：
  - **Pass**：正式保留改動。
  - **Fail / Regression**：立即回滾該項變更（特別是 Prune 測試發現為必要護欄時，回滾並補註它防禦的失效模式），或修正假設重新驗證。
- 將本次設計的 Eval 案例依 [templates/eval-record.json](templates/eval-record.json) 留存於專案或工作流對應位置，作為下一次演化或瘦身時的回歸基準。
