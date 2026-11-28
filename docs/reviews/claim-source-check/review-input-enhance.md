# Review Package

以下是为独立评审准备的 Skill 导航信息。
请通过 Skill Path 直接读取 Skill 目录下的文件进行评审。
你不应假设 Creator 的设计意图，只根据材料评审。

## Original Requirement

正向提分评审：找出真实缺陷与可提升点（不重复已修复问题、不要求运行证据），并建议最值得补充的 3 个 examples 演示场景。保持原设计边界。

## Skill Path

```
/workspace/skills/claim-source-check
```

## Skill Directory Tree

```
├── references
│   └── evidence-and-discipline-rules.md
└── SKILL.md
```

## Previous Review Report

以下是上一轮评审的结果。已修复的问题请验证，未修复的问题请继续关注。

```markdown
# Skill Review（终审 Round 2）

## Overall Score

92 / 100

## Ship Decision

YES — 无 P0/P1；剩余为局部口径与触发可发现性质量项。

## Verdict

PASS

## P2 Issues

1. **[P2] 混合请求的“版本齐全”条件与无版本登记规则冲突**
   - 文件：`SKILL.md:20,26,36`；`references/evidence-and-discipline-rules.md:134,141`
   - 走查反例：用户同时要求“联网全库核查”与依据无版本粘贴短稿+版本未知来源核对指定主张；普通路径允许登记继续，混合窄切片却要求“版本……齐全”，同一输入无唯一流程结果。
   - 建议：统一为“原句、可读来源和对应关系可登记，版本按最低材料门登记，允许明确记为未提供/未知”。
2. **[P2] “批量文献库处理”与 `CLAIM-SCOPE` 诊断码清单未对应**
   - 文件：`SKILL.md:3,18-20`；`references/evidence-and-discipline-rules.md:141,150`
   - 建议：明确批量文献库处理使用 `CLAIM-SCOPE`，主流程与诊断码表同一口径。
3. **[P2] description 缺少自然语言触发短语**：补“核对引文、检查来源支持、核对引用准确性”等。

## 走查结论

- 粘贴短稿（无版本）+来源全文：通过，登记“本次粘贴稿（版本未提供）”，语义“支持”，推论“本次未审”。
- 只有链接且不联网：通过，`CLAIM-SOURCE-MISSING`，有限身份+缺料清单，不标 READING-LIMITED。
- 联网全库核查+自动发布：通过，`CLAIM-SCOPE` 纯分流。
- 正常核对+要求下载文件但宿主不支持：通过，HOST 码与六段回退一致。
- 上一轮 HOST/状态命名/无版本登记修复无回归；五类标签与判定优先级、归属错位与 ATTRIBUTION-MISMATCH 对应一致。

```
