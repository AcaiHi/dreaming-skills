# Workflow Evolution Plan

> 建議在動手修改前先以此表與使用者對齊範圍，確認後再寫 Eval 並實作。

## 1. Evidence Harvest（現場證據摘要）
- **來源**：<目前對話 / 跨對話紀錄 / git diff / 錯誤日誌>
- **Friction（摩擦點）**：
  - <報錯、重試或臨時 workaround 與發生位置>
- **Correction（人類糾正）**：
  - <使用者主動補上或更正的規則>
- **Repetition（重複確定性動作）**：
  - <適合抽成腳本的重複操作>
- **Bloat（疑似累贅）**：
  - <本輪未用、重複或造成猶豫的舊規則／步驟>

## 2. Candidate Hypotheses（待驗證改動假設）

| ID | 類型 | 目標檔案／工具 | 改動假設（要改什麼、預期帶來什麼改善） | Eval 方法與通過標準 |
| --- | --- | --- | --- | --- |
| H1 | Fix | `<path>` | <把 workaround 修成正式邏輯> | Regression：重現原錯必敗 → 修後必過＋2 個邊界輸入 |
| H2 | Extract | `<path>` | <將確定性重複步驟抽成指令／腳本> | Edge Tests：標準＋極端測資全過且冪等 |
| H3 | Propose | `<path>` | <以更短或更穩的新流程取代舊步驟> | A/B：同組 2 題實測，正確率不降且步驟更少 |
| H4 | Prune | `<path>` | <刪除疑似累贅的舊規則／步驟> | Ablation：移除後常規＋邊界題通過率不降 |
| H5 | Guard | `<path>` | <補上全新執行者必踩的規則，放對層級> | Baseline vs. Treatment：無規則必錯 → 有規則過關 |

## 3. Explicit Drops（明確不收錄清單）
- <事件或特例> — **不收錄理由**：<一次性偶發事件 / 通用常識 / 與核心流程無關>
