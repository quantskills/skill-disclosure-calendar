---
name: disclosure-calendar
description: A-share disclosure calendar and earnings-forecast consistency audit skill using Pandadata disclosure dates, fina forecast and performance.
license: GPL-3.0-only
metadata:
  organization: QuantSkills
  project_type: skill
  collection: disclosure-calendar
quantSkills:
  organization: QuantSkills
  organization_url: https://github.com/quantskills
  repository: skill-disclosure-calendar
  repository_url: https://github.com/quantskills/skill-disclosure-calendar
  collection: corporate-action
  license: GPL-3.0-only
  maintainer: pandaAI-homework
  project_type: skill
  category: monitor
  tags: [a-share, disclosure, forecast, pandadata]
  platforms: [claude-code, codex, cursor, hermes, openclaw]
  status: community-project
  requires: [skill-pandadata-api]
  summary_zh: "A股披露日历与预告一致性审计。"
  summary_en: "A-share disclosure calendar and forecast consistency audit."
---

# Disclosure Calendar

```python
from scripts.build import run
out = run({"start_date": "20250101", "end_date": "20250630"})
```

Interfaces: `get_stock_disclosure_date`, `get_fina_forecast`, `get_fina_performance`.

## 运行与维护

本项目由 pandaAI-homework 维护，QuantSkills 发布维护者为 abgyjaguo。五种运行环境均从本文件读取任务边界与使用方法。请保留开发产物和生产产物目录，按 [加载说明](agents/portable-loader.md) 操作。数据来源、运行参数与限制见 [项目清单](skill.yml)。仅供研究与教育，使用前需核对数据权限与适用假设，注意样本偏差和模型风险，不构成投资建议。
