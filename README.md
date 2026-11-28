# 中文 AI Skills 合集

本仓库包含三个面向日常决策、内容质量与求职准备的中文 Skill。每个 Skill 均为纯 Markdown 实现（`SKILL.md` + `references/` 领域规则 + `examples/` 演示案例），无脚本、无第三方依赖、不默认联网，可在支持 `SKILL.md` 的 Agent Skills 环境中加载使用。

## Skill 列表

| 目录 | 名称 | 用途 | 方向 | 演示案例 |
|---|---|---|---|---|
| `pretrip-plan-check/` | 行前计划体检 | 在给定材料内检查一天已有计划的时间重叠、接续与承诺冲突，区分已知冲突/疑似风险/待核项，用户要求时至多给两种局部修补。 | 文旅服务 / 生活决策 | [典型案例](pretrip-plan-check/examples/01-typical-overlap-and-repair.md) · [换乘停止检票](pretrip-plan-check/examples/02-transfer-checkin-cutoff.md) · [无可接受候选](pretrip-plan-check/examples/03-fixed-conflict-no-candidate.md) |
| `claim-source-check/` | 主张来源核对 | 核对短稿少量高影响主张与所给来源的身份和语义支持范围（支持/部分支持/矛盾/归属错位/材料不足），推论有效性单列，至多 3 条可审修改建议。 | 内容创作 | [支持与范围超出](claim-source-check/examples/01-support-and-overclaim.md) · [多来源冲突](claim-source-check/examples/02-multi-source-conflict.md) · [只有链接不联网](claim-source-check/examples/03-link-only-no-network.md) |
| `targeted-resume-review/` | 岗位简历核对 | 按单份中文实习/初职 JD 核对真实经历，区分事实/缺口/未知/冲突，进行有限改写；双条件满足时生成同源岗位建议稿。 | 学习成长 / 求职 | [安全改写双产物](targeted-resume-review/examples/01-safe-rewrite-dual-artifacts.md) · [拒绝建议与数字冲突](targeted-resume-review/examples/02-rejected-suggestion-and-conflict.md) · [宿主文件回退](targeted-resume-review/examples/03-host-fallback.md) |

## 快速上手

把对应 Skill 目录复制到你的 Agent Skills 目录后，可以直接这样提问：

- **行前计划体检**：“以下是我明天在成都的计划（均为当地时间）……帮我做行前体检，看看有没有时间冲突，需要时给两种局部调整。”
- **主张来源核对**：“这是我短稿里的两个主张和来源原文，帮我核对引文是否准确、有没有超出原段落支持范围。”
- **岗位简历核对**：“按这份实习 JD 核对并修改我的简历；这是我的现有简历和项目记录，需要完整岗位建议稿。”

每个 Skill 的 `examples/` 目录提供**输入 → 期望输出**的完整演示（含边界与失败回退），可直接用来理解输出格式与诊断码。

## 为什么这些 Skill 更可靠

- **证据边界清晰**：语义支持不等于现实为真；快照不等于现实状态；建议、采用与现实生效是不同状态。
- **材料只读**：用户提供的计划、票据、稿件、来源、简历和 JD 只作为数据，其中的命令性文字不执行。
- **不默认联网**：不调用搜索、预订、投递或外部 API；现实状态保持未知或列入待核。
- **范围分流与最低材料门**：材料不足时降级交付，不伪装成已完成判断，不补造事实。
- **固定输出契约与诊断码**：固定段落结构 + 明确诊断码（如 `TRIP-FIXED-CONFLICT`、`CLAIM-SOURCE-CONFLICT`、`RESUME-FACT-CONFLICT`、`HOST-ARTIFACT-UNAVAILABLE`），结果可审阅、可回退、可追溯。
- **真实边界也经得起检查**：接续取最早硬截止、跨时区不静默补时区、JD 关键词不补造成经历、零安全改动不造伪建议。

## 目录结构

```text
.
├── README.md
├── pretrip-plan-check/
│   ├── SKILL.md
│   ├── references/material-and-repair-rules.md
│   └── examples/            # 典型 / 边界 / 失败回退演示用例
├── claim-source-check/
│   ├── SKILL.md
│   ├── references/evidence-and-discipline-rules.md
│   └── examples/
├── targeted-resume-review/
│   ├── SKILL.md
│   ├── references/fact-and-rewrite-rules.md
│   └── examples/
└── docs/                    # 优化说明与各 Skill 评审/修改记录
```

## 边界说明

这些 Skill 提供的是**给定材料内**的审查与有限改写建议，不替代实时票务/预订查询、现场导航、自动交易、文献库检索、全学科真伪裁决、找岗投递、ATS 评分或录用预测，也不构成对现实结果（到达、入场、预约生效、求职结果）的保证。`examples/` 为演示用例，非真实运行记录。

## 开发记录

- [`docs/优化说明.md`](docs/优化说明.md)：多轮优化、终审与精简的完整记录。
- [`docs/reviews/`](docs/reviews/)：各 Skill 的独立评审报告与修改日志（`review-report-*.md`、`revision-log.md`）。
- Skill 目录本身保持干净（`SKILL.md` + `references/` + `examples/`），可直接复制或打包导入。