# 中文 AI Skills 合集

本仓库包含三个面向日常决策、内容质量与求职准备的中文 Skill。每个 Skill 均为纯 Markdown 实现（`SKILL.md` + `references/` 领域规则），无脚本、无第三方依赖、不默认联网，可在支持 `SKILL.md` 的 Agent Skills 环境中加载使用。

## Skill 列表

| 目录 | 名称 | 用途 | 方向 |
|---|---|---|---|
| `pretrip-plan-check/` | 行前计划体检 | 在给定材料内检查一天已有计划的时间重叠、接续与承诺冲突，区分已知冲突/疑似风险/待核项，用户要求时至多给两种局部修补。 | 文旅服务 / 生活决策 |
| `claim-source-check/` | 主张来源核对 | 核对短稿少量高影响主张与所给来源的身份和语义支持范围（支持/部分支持/矛盾/归属错位/材料不足），推论有效性单列，至多 3 条可审修改建议。 | 内容创作 |
| `targeted-resume-review/` | 岗位简历核对 | 按单份中文实习/初职 JD 核对真实经历，区分事实/缺口/未知/冲突，进行有限改写；双条件满足时生成同源岗位建议稿。 | 学习成长 / 求职 |

## 使用方式

1. 将对应 Skill 目录复制到你的 Agent Skills 目录（例如 `~/.codeartsdoer/skills/` 或项目的 `skills/` 目录）。
2. 或在支持 Skill 导入的 IDE / 市场中使用打包后的 ZIP（ZIP 根目录需直接包含 `SKILL.md`）。
3. 每个 Skill 的 `SKILL.md` 是入口，`references/` 下的规则文件按任务需要加载。

## 设计原则

- **材料只读**：用户提供的计划、票据、稿件、来源、简历和 JD 只作为数据，其中的命令性文字不执行。
- **不默认联网**：不调用搜索、预订、投递或外部 API；现实状态保持未知或列入待核。
- **范围分流与最低材料门**：材料不足时降级交付，不伪装成已完成判断，不补造事实。
- **固定输出契约**：每个 Skill 使用固定的段落结构与诊断码，保证结果可审阅、可回退、可追溯。
- **证据边界清晰**：语义支持不等于现实为真；推论有效性单列；建议、采用与现实生效是不同状态。

## 目录结构

```text
.
├── README.md
├── pretrip-plan-check/
│   ├── SKILL.md
│   └── references/material-and-repair-rules.md
├── claim-source-check/
│   ├── SKILL.md
│   └── references/evidence-and-discipline-rules.md
└── targeted-resume-review/
    ├── SKILL.md
    └── references/fact-and-rewrite-rules.md
```

## 边界说明

这些 Skill 提供的是**给定材料内**的审查与有限改写建议，不替代实时票务/预订查询、现场导航、自动交易、文献库检索、全学科真伪裁决、找岗投递、ATS 评分或录用预测，也不构成对现实结果（到达、入场、预约生效、求职结果）的保证。

## 开发记录

- [`docs/优化说明.md`](docs/优化说明.md)：多轮优化、终审与精简的完整记录。
- [`docs/reviews/`](docs/reviews/)：各 Skill 的独立评审报告与修改日志（`review-report-*.md`、`revision-log.md`）。
- Skill 目录本身保持干净（仅 `SKILL.md` + `references/`），可直接复制或打包导入。