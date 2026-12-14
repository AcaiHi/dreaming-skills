# Skill & Workflow Evolution Plan

> 建議在動手修改或開出大版 GitHub Issue 前，先以此表對齊範圍與目標倉庫 `AGENTS.md` 初衷邊界，確認後再寫 Eval 並實作。

## 1. Evidence Harvest（現場與跨對話證據摘要）
- **來源**：<Mode A: parse-session 30-day scan + skill-lint | Mode B: agent-patch PR / agent-feedback Issue>
- **Friction（系統性摩擦點）**：
  - <報錯、重試或重複出現的臨時 workaround 與發生位置>
- **Correction（人類糾正）**：
  - <使用者主動補上或更正的隱性規則>
- **Repetition（重複確定性動作）**：
  - <適合抽成 Go CLI / 確定性檢核的重複操作>
- **Bloat（疑似累贅）**：
  - <長期未用、重複或造成猶豫的舊規則／步驟>

## 2. Mission Alignment & Candidate Hypotheses（初衷對齊與待驗證假設）

| ID | 類型 | 目標倉庫／檔案 | 符合 `AGENTS.md` 初衷？ | 改動假設（要改什麼、預期帶來什麼改善） | Eval 方法與通過標準 |
| --- | --- | --- | --- | --- | --- |
| H1 | Fix | `<repo/path>` | Yes / Deflect to Cookbook | <把驗證有效的繞路法修成正式邏輯> | Regression：重現原錯必敗 → 修後必過＋2 個邊界輸入 |
| H2 | Extract | `<repo/path>` | Yes | <將確定性重複步驟抽成指令／腳本> | Edge Tests：標準＋極端測資全過且冪等 |
| H3 | Propose | `<repo/path>` | Yes | <以更短或更穩的新流程取代舊步驟> | A/B：同組 2 題實測，正確率不降且步驟更少 |
| H4 | Prune | `<repo/path>` | Yes | <刪除疑似累贅的舊規則／步驟> | Ablation：移除後常規＋邊界題通過率不降 |
| H5 | Guard | `<repo/path>` | Yes / Deflect | <補上全新執行者必踩的規則，放對層級> | Baseline vs. Treatment：無規則必錯 → 有規則過關 |

## 3. Explicit Drops（明確不收錄清單）
- <事件或特例> — **不收錄理由**：<一次性偶發事件 / 通用常識 / 超出目標 AGENTS.md Non-Goals 邊界>
