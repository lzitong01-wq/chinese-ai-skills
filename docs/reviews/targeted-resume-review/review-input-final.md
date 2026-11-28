# Review Package

以下是为独立评审准备的 Skill 导航信息。
请通过 Skill Path 直接读取 Skill 目录下的文件进行评审。
你不应假设 Creator 的设计意图，只根据材料评审。

## Original Requirement

终审：对未修改版本做不依赖运行的最严格静态终审。检查交叉一致性（description/材料门/流程/输出契约/诊断码/references）、frontmatter触发规范性、术语漂移、R→F→W引用链与双产物同源规则的自洽性；模拟真实输入走查。只报告可静态确定的问题，不要求运行证据。

## Skill Path

```
/workspace/skills/targeted-resume-review
```

## Skill Directory Tree

```
├── references
│   └── fact-and-rewrite-rules.md
└── SKILL.md
```

## Previous Review Report

以下是上一轮评审的结果。已修复的问题请验证，未修复的问题请继续关注。

```markdown
# Skill Review（Round 1）

## Overall Score

92 / 100

## Ship Decision

YES

- 能力声明与原始需求一致，核心规则完整，未发现阻塞发布的问题。真实宿主中的端到端表现仍需补充验证，但现有文本没有将未验证事项伪装成已通过。

## Verdict

PASS

## P0 / P1 / P2 Issues

无。

## Suggestions

1. **[Suggestion]** 在不扩大原始设计边界的前提下，补充真实宿主端到端验证，覆盖自然语言输入、文件不可读、双条件岗位稿、零安全改写、建议拒绝及事实更正后的双产物一致性，并保留可检查的输出证据。

## 独立挑战记录

①只有 JD 和项目记录、无现有简历且用户明确请求完整岗位稿→可“无改前文本”记录安全建议并按双条件交付；②JD 独有工具词＋冲突日期＋共同支持行为→只映射工具要求、冻结冲突日期、共同行为保守处理；③更正后零安全改动→只更新审阅、保留旧版本、不生成空建议稿；④文件不可读/宿主不能交付→明确可读范围与宿主限制。均通过。

## Recommended Changes

无必须修改项；可按建议补充真实宿主验证，当前静态评审不要求重构或扩大能力范围。

```
