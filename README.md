# 台股訊號研究作品集｜Taiwan Equity Signal Research Portfolio

以台股日線訊號研究為主軸的公開作品集，記錄從資料處理、訊號驗證、個案稽核到結果整理的研究流程。

<p align="center">
  <img src="assets/images/research_workflow_overview.svg" alt="Research Workflow Overview" width="860"/>
</p>

---

## 這份作品集展示什麼

| 能力面向 | 說明 |
|---|---|
| **研究流程設計** | 將市場想法拆成多個可驗證的研究階段，系統化推進 |
| **驗證與修正** | 逐項診斷規則副作用，不以首版回測結果為終點 |
| **資料稽核** | 跨資料來源比對、除權還原污染追查、邊界個案逐一核實 |
| **問題拆解** | 能區分「資料問題」與「邏輯問題」，避免用錯誤的方式修正對的規則 |
| **成果整理** | 將研究輸出整理成可供討論與回頭檢討的 Excel / 報表形式 |

---

## 精選材料

**台股訊號研究**
- [`docs/project_overview.md`](docs/project_overview.md) — 研究框架與整體流程說明
- [`docs/data_audit_case_studies.md`](docs/data_audit_case_studies.md) — 降敏後的資料稽核案例（三案）
- [`examples/strategy_pseudocode.md`](examples/strategy_pseudocode.md) — 研究流程的簡化 pseudocode
- [`docs/portfolio_summary.md`](docs/portfolio_summary.md) — 作品集能力摘要

**產業研究輸出**
- [AI 算力基礎建設全景報告 2026](docs/industry_ai_infra_2026/README.md) — HBM／CXL 記憶體與高速傳輸基礎建設的產業鏈分析

---

## 研究流程與稽核案例

整體流程從日線資料處理出發，經過候選訊號篩選、規則驗證、個案稽核，最後進行進場後路徑分析與報表輸出：

```
資料準備與清理
    ↓
候選訊號初篩
    ↓
規則驗證（跨資料來源比對 / 條件副作用診斷）
    ↓
個案稽核（異常案例逐一追查）
    ↓
進場後路徑分析
    ↓
報表輸出與研究討論
```

研究過程中實際追查出以下三類問題：

- **均線口徑污染**：除權調整導致歷史窗口出現口徑混合，候選訊號被撤銷
- **跨來源價格差異**：訊號方向本身可能成立，但絕對數值需以可信來源覆蓋；說明「資料錯 ≠ 邏輯錯」
- **條件觸發過敏**：臨界個案顯示觸發條件的敏感度設定影響判斷結果，帶出條件校準的改善方向

完整案例說明見 [`docs/data_audit_case_studies.md`](docs/data_audit_case_studies.md)。

---

## 產業研究輸出｜Industry Research Note

<p align="center">
  <img src="assets/images/industry_ai_infra_cover.svg" alt="AI 算力基礎建設全景報告 2026" width="860"/>
</p>

**[AI 算力基礎建設全景報告 2026](docs/industry_ai_infra_2026/README.md)**  
涵蓋 HBM／HBF 記憶體架構、CXL 高速傳輸基礎建設與 ASIC vs Nvidia 競爭格局，從技術底層建構 AI 硬體的產業鏈投資研究敘事。

[報告簡介與章節架構](docs/industry_ai_infra_2026/README.md)　·　[HTML 報告全文](docs/industry_ai_infra_2026/index.html)

---

## 檔案說明

```
tw_strategy_lab_public_portfolio_repo/
├── README.md
├── docs/
│   ├── project_overview.md            ← 研究框架與流程概述
│   ├── data_audit_case_studies.md     ← 降敏後的資料稽核案例
│   ├── repo_boundaries.md             ← 公開版邊界說明
│   ├── portfolio_summary.md           ← 作品集能力摘要
│   └── industry_ai_infra_2026/
│       ├── README.md                  ← 產業研究報告簡介
│       └── index.html                 ← AI 算力基礎建設全景報告全文
├── examples/
│   └── strategy_pseudocode.md         ← 簡化版研究流程 pseudocode
└── assets/images/
    ├── research_workflow_overview.svg  ← 研究流程圖
    └── industry_ai_infra_cover.svg    ← 產業研究報告封面卡片
```

---

## 公開版邊界

這份公開版刻意不包含：精確進出場門檻、可執行的訊號產生程式、關鍵參數值、完整股票池與 universe 邏輯，以及原始私有資料或完整輸出結果。

公開版的目的是展示研究流程與能力，而非散佈策略成品。
