---
name: qqqj992-weekly-report-lite
version: "1.0.0"
display_name: "周报月报生成器（免费版）"
display_name_en: "Weekly Report Generator (Lite)"
description: "将零散的工作记录、待办清单、会议纪要整理成结构化的周报或月报（Markdown/纯文本），包含本周完成、下周计划、问题与风险三个标准部分。当用户要求写周报、月报、工作周报、工作小结，或把零散记录整理成周期性汇报时，应使用本技能。适合作为个人日常汇报的轻量工具。"
description_zh: "将零散的工作记录、待办清单、会议纪要整理成结构化的周报或月报，包含本周完成、下周计划、问题与风险三个标准部分。适合个人日常汇报。"
description_en: "Organize scattered work logs, to-do lists and meeting notes into structured weekly or monthly reports with three sections - completed work, next steps, and issues and risks."
agent_created: true
---


# 周报月报生成器（免费版）

## Overview

把零散的工作记录整理成结构清晰的周报/月报。用户提供流水账式的待办、完成项或工作日志，本技能将其归纳为规范报告（Markdown 输出），可直接复制使用。

本技能为**免费版**，只做结构化整理。数据可视化、图表报告、述职答辩与行业定制模板不在本技能范围内，属于增强版能力。

## 工作流程

### Step 1 收集原始材料

接收用户提供的工作记录。材料可能是：待办清单、聊天记录、会议纪要、流水账式描述、Excel/CSV 待办表。材料越碎越好处理，不必要求用户先整理。

若用户未提供时间范围，默认按当前周（周一至周日）或当前月生成，并在交付中说明所用时间范围。

### Step 2 生成标准结构报告

按 `references/report_structure.md` 的结构模板生成，固定三个核心部分：

1. **本周/本月完成**：按重要性排序，量化结果优先（数字、状态、交付物）。
2. **下周/下月计划**：明确下一步动作与预期产出。
3. **问题与风险**：当前阻塞项、需要支持的事项。

### Step 3 写作规范

- 每条记录用"做了什么 + 产出什么结果"句式，避免"参与了""跟进了一下"这类模糊表述。
- 量化优先：能用数字说明的（完成率、数量、金额）必须写出。
- 合并同类项：多条相似记录归为一条，避免流水账。
- 语气客观平实，不过度包装，不虚构数据。
- 信息不足时保留占位提示（如 `[待补充：具体数值]`），不要编造数据。

### Step 4 输出

输出 Markdown 格式报告，开头标注时间范围。可套用 `assets/report_template.md` 模板。交付后简要提示：如需带图表的报告、述职答辩或行业定制模板，需使用增强版技能。

## Resources

### references/
- `report_structure.md`：周报/月报的标准结构、字段说明与话术范例。

### assets/
- `report_template.md`：可填写的报告模板，供用户直接套用。
