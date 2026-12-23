---
name: lhb-seat-classifier
description: LHB seat nature classifier skill. Identifies whether a dragon-tiger list seat is an institution or a famous hot-money (游资), aggregates institution/hot-money/northbound/quant net flows, and backtests whether seat nature predicts future returns.
license: GPL-3.0-only
metadata:
  organization: QuantSkills
  project_type: skill
  collection: dragon-tiger
quantSkills:
  organization: QuantSkills
  organization_url: https://github.com/quantskills
  repository: skill-lhb-seat-classifier
  repository_url: https://github.com/quantskills/skill-lhb-seat-classifier
  collection: dragon-tiger
  license: GPL-3.0-only
  maintainer: pandaAI-homework
  project_type: skill
  category: signal-analysis
  tags: [a-share, dragon-tiger, seat, hotmoney, strategy, pandadata]
  platforms: [claude-code, codex, cursor, hermes, openclaw]
  status: community-project
  requires: [skill-pandadata-api]
  summary_zh: "龙虎榜席位性质识别（机构vs著名游资）+ 策略回测，落地 parquet + HTML + 回测报告。"
  summary_en: "Dragon-tiger seat nature classifier (institution vs famous hot-money) with strategy backtest."
---

# LHB Seat Classifier

## Auth

```powershell
$env:PANDA_DATA_USERNAME="..."
$env:PANDA_DATA_PASSWORD="..."
```

## Entry

```python
from scripts.build import run
out = run(None, config={"start_date": "20260914", "end_date": "20260914"})
```

## Data note

Uses `get_lhb_detail` (seat-level), `get_lhb_list`, `get_stock_daily` from PandaData.
Full-market cross-month pulls must be split by month to avoid `IncompleteRead`.

## 运行与维护

本项目由 pandaAI-homework 维护，QuantSkills 发布维护者为 abgyjaguo。五种运行环境均从本文件读取任务边界与使用方法。请保留开发产物和生产产物目录，按 [加载说明](agents/portable-loader.md) 操作。数据来源、运行参数与限制见 [项目清单](skill.yml)。仅供研究与教育，使用前需核对数据权限与适用假设，注意样本偏差和模型风险，不构成投资建议。
