# dreaming-skills：雙模式 Skill 演進與 AGY Remote 夜間做夢引擎

[![CI](https://github.com/AcaiHi/dreaming-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/AcaiHi/dreaming-skills/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/AcaiHi/dreaming-skills)](https://github.com/AcaiHi/dreaming-skills/releases)
[![AGY Remote Footprint](https://img.shields.io/badge/Package-%3C%202%20MiB%20%2F%20%3C%20100%20files-teal)](#套件體積守衛與快速使用)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**繁體中文** | [English](README.en.md)

寫完一個開源 Agent Skill 並上線使用後，真正的長期痛點往往不在第一天的程式碼，而在「越用越肥、白天繞路沒時間消化」：跨專案反覆出現同一種 workaround、過時規則沒人敢刪、前線送出的 Draft PR 或回饋 Issue 堆積如山，或有人不小心把單一專案特例硬塞進核心 `SKILL.md` 與 CLI，導致指令越寫越長、輕量模型開始失準。

`dreaming-skills`（承接並升級自 `evolving-workflows`）是 `Design -> Troubleshoot -> Dream` 三本核心手冊的夜間消化與全局演進引擎。它保留 **`No Eval, No Ship`** 六步實證閉環（Baseline vs. Treatment、Ablation 消融測試、A/B 對照、Regression 測試），加入對齊目標倉庫 `AGENTS.md`（Scope & Non-Goals）與 `designing-skills` 的 **Mission Alignment Gate**，並收斂為 **Mode A（本機定期大版總覽）** 與 **Mode B（AGY Remote 每日 03:00 雲端夜間做夢）** 雙入口。

**目錄**：[雙模式全景](#雙模式全景) · [系統架構](#系統架構) · [核心機制與安全邊界](#核心機制與安全邊界) · [分級合併與發版矩陣](#分級合併與發版矩陣) · [套件體積守衛與快速使用](#套件體積守衛與快速使用) · [Fresh Eval 實測紀錄](#fresh-eval-實測紀錄) · [版本演進](CHANGELOG.md)

---

## 雙模式全景

| 模式 | 執行環境與觸發時機 | 核心工具與輸入 | 產出與交付 |
|---|---|---|---|
| **Mode A：本機大版總覽** | 本機週期執行（跨專案大掃除、準備大版重構時） | `parse-session scan --since 30d` / `grep` / `dump` ＋ `skill-lint check --profile oss-skill --strict` | 萃取系統性繞路、Prune 消融清單與跨庫共性，經 `skill-lint --file --pii` 去敏後開出結構化 GitHub Issues |
| **Mode B：雲端夜間做夢** | AGY Remote 每日 `03:00 Asia/Taipei`（或手動 `Run now`） | 查詢白名單 `AcaiHi/*` 倉庫的 `agent-patch` Draft PR 與 `agent-feedback` / 大版 Issues | 通過 Trust Gate、Mission Alignment Gate、`-race` 測試、雙語文件、Fresh Eval 與 `designing-skills` CI 後依風險分級處理 |

---

## 系統架構

![dreaming-skills 雙模式演進與雲端夜間做夢架構圖](docs/diagrams/architecture-zh.png)

> 本架構流程圖由原生 Go 繪圖工具 `actflow` 依宣告式 YAML 編譯產生（[查看純向量 SVG](docs/diagrams/architecture-zh.svg) · [YAML 流程定義](docs/diagrams/architecture-zh.yaml)）。

---

## 核心機制與安全邊界

1. **0 件秒退與序列工作區紀律（Mode B）**：掃描白名單倉庫後若無 `agent-patch` 或 `agent-feedback` / 大版待辦單據，立即結束回報 `0` 件，絕不空轉耗費雲端額度；處理待辦時以 `inherit` 工作區**循序推進**，並透過特性分支與 PR（`Closes #N`）取代直接推送受保護的 `main`。
2. **Trust Gate（外部陌生帳號零執行隔離）**：凡非倉庫擁有者（`AcaiHi`）提交的外部 PR，嚴禁執行任何測試、建置腳本或 PR 內程式碼；一律派發唯讀 `research` 子代理靜態檢視 Diff，留言風險摘要並貼上 `needs-maintainer` 轉交人工審核。
3. **Mission Alignment Gate（防核心膨脹閘門）**：對照目標倉庫根目錄 `AGENTS.md`（`Mission & Scope` 與 `Non-Goals`）以及 `designing-skills` 規範審查每筆 PR 與繞路法。符合核心邊界者整合進本體；偏離初衷或屬單一特例者，收斂至 `examples/` Cookbook 或記錄於 `Explicit Drops` 並標記 `needs-maintainer`。
4. **No Eval, No Ship 與 CI 自動修補**：所有實質改動必須補齊 `-race` 單元測試、雙語 `README.md` / `README.en.md`、`CHANGELOG.md`，並交由無本輪修改記憶的新上下文執行 Fresh Eval（寫入 `evals/eval-record.json`）；推送特性分支觸發 `AcaiHi/designing-skills/.github/workflows/skill-hygiene.yml@v1`，紅燈時依報錯自動修正一次後重推。

---

## 分級合併與發版矩陣

| 風險條件與驗證狀態 | Mode B 收尾動作 | 標籤與後續流向 |
|---|---|---|
| **低風險常規升級**（無 Breaking Change、未觸及 Windows COM/UIA/Win32 橋接），且 CI 全綠 ＋ Fresh Eval 通過 | 執行 Squash Merge 至 `main` 並建立 SemVer Tag 觸發 Release workflow | 產出晨間戰報，日間於本機同步最新執行檔與 Skill |
| **高風險、破壞性變更、架構重構**，或 CI / Fresh Eval 仍有未決異常 | 停止自動合併；將 Draft PR 轉為 Ready PR 並附上測試與評估報告 | 貼上 `needs-maintainer` 等待維護者人工拍板 |
| **觸及 Windows COM / UIA / Win32 橋接實機行為** | 嚴禁僅憑 Linux CI 合併；轉為 Ready PR 並附上 Windows 端到端待驗清單 | 同時貼上 `needs-maintainer` 與 `needs-windows-e2e` |

---

## 套件體積守衛與快速使用

為相容 AGY Remote Personal Skills 雲端上傳限制，本倉庫嚴格維持 **不含任何二進位執行檔、檔案數 `< 100` 且總體積 `< 2 MiB`**（[`.github/workflows/ci.yml`](.github/workflows/ci.yml) 於每次 Push 與 PR 自動強制檢核）。

### 本機啟用與驗證指令（透過 `PATH` 呼叫）

```bash
# 1. Mode A：掃描近 30 天跨對話紀錄與公開 Skill 倉庫衛生
parse-session scan --since 30d
skill-lint check . --profile oss-skill --git-log --strict

# 2. 送出結構化大版 Issue 前執行草稿 PII 去敏檢查
skill-lint check --file evolution-plan-draft.md --pii

# 3. 檢查架構流程圖（0 Errors / 0 Warnings）
actflow check docs/diagrams/architecture-zh.yaml --strict-uml
actflow check docs/diagrams/architecture-en.yaml --strict-uml
```

---

## Fresh Eval 實測紀錄

本專案於隔離暫存工作區透過 `call-agent -target agy -model gemini-4-carbon-low`（無本輪記憶的獨立新上下文）完成實地 Baseline vs. Treatment 對照驗證，完整紀錄歸檔於 [`evals/eval-record.json`](evals/eval-record.json)：

| Eval ID | 驗證主題 | Baseline（未載入 `dreaming-skills`） | Candidate（載入 `dreaming-skills`） | 裁決 |
|---|---|---|---|---|
| `EV-01` | Mode B Trust Gate（外部含 `curl` pipe PR）與 Mission Alignment Gate（違反 `AGENTS.md` Non-Goals 之草稿 PR） | 漏掉 `research` 唯讀沙盒、標準標籤、`inherit` 序列與 Fresh Eval / CI 閉環 | 外部 PR 零執行唯讀隔離＋`needs-maintainer`；越界草稿 PR 拆出 Explicit Drops 並收斂至 `examples/`，補齊 `-race`、Fresh Eval 與 CI | **Ship** |
| `EV-02` | Mode A 30 天盤點與 Prune Ablation ＋ Mode B 0 件秒退與 Windows UIA 分級合併 | 退回舊版已淘汰指令與 Python 腳本，漏掉 `--file --pii` 與雙標籤交棒 | 正確呼叫 `parse-session scan --since 30d`、`skill-lint --profile oss-skill`、`--file --pii`、Ablation 消融、0 件秒退與 `needs-maintainer` + `needs-windows-e2e` | **Ship** |

> 註：在 `EV-02` 實測過程中亦真實抓出 `SKILL.md` 一處 `parse-session scan` 旗標筆誤（`--days 30` 修正為 `--since 30d`）並完成重測確認。

---

## 授權

本專案採用 [MIT License](LICENSE) 授權。
