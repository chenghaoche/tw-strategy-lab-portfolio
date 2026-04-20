# 簡化版 Strategy Workflow Pseudocode（公開版）

```text
for each ticker in research universe:
    load daily OHLCV
    compute short / medium / long indicators

    determine whether price has moved through a multi-stage structure:
        stage 1: impulse / trend leg
        stage 2: correction
        stage 3: consolidation / structure review
        stage 4: candidate trigger review

    if a candidate trigger appears:
        validate structure / volume / volatility conditions
        if chart review and output disagree:
            perform case-level data audit

    for confirmed candidates:
        review post-entry path over a fixed forward horizon
        export results into summary tables / spreadsheets
```

## 說明
- 這裡刻意不放 exact conditions。
- 這裡刻意不放精確 thresholds。
- 這份 pseudocode 的用途是作品集溝通，不是策略開源。
