# today-postmortem-writing

```yaml
skill: postmortem-writing
repo: https://github.com/AlibabaDamo888/today-postmortem-writing
for: Today (todayai.cn) local skill
category: work
what: "写复盘/事故报告：对事不对人，时间线、根因分析、影响范围、补救动作与负责人期限。"
use_when:
  - "线上事故后要写复盘"
  - "项目翻车要写经验教训"
  - "要建复盘模板"
not_for:
  - "分派追责"
  - "写事故报告给监管"
triggers:
  - "写个复盘"
  - "事故报告怎么写"
  - "这次故障怎么总结"
  - "无责复盘模板"
skill_path: ~/.today/skills/user/postmortem-writing/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-postmortem-writing.git ~/.today/skills/user/postmortem-writing
commands:
  - "读 references/upstream-skill.md 的完整流程（wshobson/agents）"
input: "事故/项目经过与记录"
output: "无责复盘文档"
runtime: "纯提示词"
upstream: https://github.com/wshobson/agents
upstream_stars: "44205"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wshobson/agents](https://github.com/wshobson/agents)（2026-12-28：44205 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-postmortem-writing.git ~/.today/skills/user/postmortem-writing
```

「上周那次宕机，帮我写份复盘」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/acceptance-examples.md
references/details.md
references/upstream-skill.md
```

## 致谢

- 上游：[wshobson/agents](https://github.com/wshobson/agents)

## 许可证

MIT，见 `LICENSE`。
