---
name: postmortem-writing
description: "写复盘/事故报告：对事不对人，时间线、根因分析、影响范围、补救动作与负责人期限。用户说「写个复盘」时用。"
metadata:
  version: "today.1"
  today:
    category: work
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# postmortem-writing（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：线上事故后要写复盘
- **用**：项目翻车要写经验教训
- **用**：要建复盘模板
- **不用**：分派追责
- **不用**：写事故报告给监管

## 怎么做

1. 先写事实：影响（多久、谁受影响、损失）、时间线（精确到分，标时区）。
2. 根因：直接原因 + 深层原因（流程/监控/测试为什么没拦住）。
3. 写做得好与做得不足。
4. 列补救动作：每项有负责人、期限、验收方式。

## 规则

- 对事不对人，不写「某某粗心」。
- 时间线与数字要有出处。
- 每个动作可验收，不写「加强意识」。
