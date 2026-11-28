# Review Package

以下是为独立评审准备的 Skill 导航信息。
请通过 Skill Path 直接读取 Skill 目录下的文件进行评审。
你不应假设 Creator 的设计意图，只根据材料评审。

## Original Requirement

正向提分评审：找出真实缺陷与可提升点（不重复已修复问题、不要求运行证据），并建议最值得补充的 3 个 examples 演示场景。保持原设计边界。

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
# Skill Review（终审 Round 2）

## Overall Score

94 / 100

## Ship Decision

YES — 核心流程、事实安全边界和双产物契约可静态走通；两项 P2 文档一致性问题不阻塞发布。

## Verdict

PASS

## P2 Issues

1. **[P2] 缺口五分类被“未提供相关经历”替代表述打破**
   - 文件：`SKILL.md:35`；`references/fact-and-rewrite-rules.md:59-71`
   - 说明：映射表与五分类只允许资格缺口/表述缺口/未知/冲突/无缺口，第 71 行却允许偏好或职责无证据时标“未知”或“未提供相关经历”，后者未定义为分类之一，同一输入可出现不同缺口标签。
   - 建议：缺口类型统一为“未知”，“未提供相关经历”限定为支持范围解释。
2. **[P2] 对话回退的同级标题无法表达建议稿内部结构**
   - 文件：`SKILL.md:77`；`references/fact-and-rewrite-rules.md:173-176,182`
   - 说明：回退要求 `## 岗位核对与改写审阅`、`## 岗位版简历建议稿` 两个分节，建议稿内部正文/索引/提醒也固定 `##`，Markdown 层级上内部标题会变成同级分节而非“建议稿内”。
   - 建议：回退模式下建议稿内部标题降为更低一级。

## Suggestions

1. description 可补“按 JD 改简历”“根据岗位核对简历”“实习简历定向修改”等自然原话（已有有效触发场景，属可选增强）。

## 交叉一致性与走查结论

- description↔材料门↔四段流程、七类证据状态、六字段、R→F/W→R,F/正文段落→W,F 引用链、双条件岗位稿↔零安全改写、双产物同源↔事实更正、团队成果两条件、诊断码↔异常处理：全部通过。
- 走查：happy path（双产物+团队结果留审阅）、只有 JD（材料清单）、身份不明（IDENTITY-AMBIGUOUS 澄清）、零安全改写（无伪 W 无空分节）、ATS/自动投递（RESUME-SCOPE 分流）均无歧义；偏好无证据场景暴露 P2-1 标签歧义。

```
