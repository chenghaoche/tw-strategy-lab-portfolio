這份 repo 是我在準備券商自營部 / 市場研究 / 投資研究實習方向時，所整理的公開版研究作品集，用來展示我在台股訊號研究、資料驗證與研究輸出上的實作能力。
# 台股訊號研究作品集｜Taiwan Equity Signal Research Workflow

> **作品集公開版 / Portfolio Edition**  
> 這個 repository 主要用來展示我在 **台股市場研究、投資研究實習、自營部研究助理方向** 所累積的研究流程、資料稽核能力、規則驗證習慣與成果呈現方式。  
> This public version intentionally **does not** include proprietary trading rules, exact thresholds, executable screening scripts, private datasets, or production alpha logic.

## 這個專案想呈現什麼

這份公開版不是要展示「一套可直接拿去交易的完整策略」，而是要展示我在研究過程中具備的能力：

- 將台股日線研究拆成 **多階段 workflow** 來做系統化分析
- 針對候選訊號做 **逐案驗證**，而不是只看第一版回測結果
- 比對不同資料來源，追查為什麼同一檔股票 / 同一天會出現不同結論
- 把研究流程從「候選 setup → 驗證 → 後續 MFE 檢查 → 匯出報表」整理成可重複使用的架構
- 將結果整理成 **Excel / dashboard 形式**，方便研究討論與後續檢討

## 公開版的範圍（Scope of the public version）

這份 repo 主要展示：

- **市場研究流程 / research process**
- **debug 與驗證紀律 / debugging discipline**
- **資料品質稽核方法 / data audit methodology**
- **結果整理與視覺化呈現 / reporting & visualization workflow**

這份公開版**不是**用來公開完整策略，也不是用來提供 production-ready 的選股腳本。

## 公開版刻意隱藏的內容（Redactions）

以下內容在公開版中刻意省略：

- 精確進出場門檻（exact entry / exit thresholds）
- 可直接執行的訊號產生程式（executable screening code）
- 關鍵參數值與 state transition 細節（proprietary parameter values）
- 完整股票池與完整研究 universe 邏輯
- 原始私有資料、資料供應商細節、完整輸出結果
- 足以還原策略 edge 的完整規則組合

## 這份作品集比較適合誰看

如果你是：
- 券商自營部 / 投資事業處主管
- 市場研究 / 投資研究實習面試官
- 對研究流程與資料驗證能力有興趣的主管

你可以從這份 repo 看到：

- 我如何把一個市場想法轉成可驗證的研究流程
- 我如何處理資料口徑不一致、除權還原污染、個案誤判等問題
- 我是否具備將研究輸出整理成可討論、可檢討材料的能力

## Repository map

- `docs/project_overview.md` — 專案定位、研究框架與流程概述
- `docs/data_audit_case_studies.md` — 降敏後的資料稽核案例
- `docs/repo_boundaries.md` — 公開版與私有版的邊界說明
- `docs/portfolio_summary.md` — 這份作品集希望傳達的能力摘要
- `examples/strategy_pseudocode.md` — 不暴露核心邏輯的簡化 pseudocode

## Underlying private project (not included here)

私有版專案中實際使用到的工具包括：
- Python
- pandas
- parquet / local data audit
- yfinance（資料交叉檢查用途）
- Excel reporting
- state-machine style lifecycle modeling
- signal validation / diagnostic scripts

## Usage note

這份 repo 是**作品集展示用途**，不是完整策略開源專案。  
The public version is designed to demonstrate **research discipline, validation thinking, and market-data awareness** — not to distribute a production trading strategy.
