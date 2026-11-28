# Review Package

以下是为独立评审准备的 Skill 导航信息。
请通过 Skill Path 直接读取 Skill 目录下的文件进行评审。
你不应假设 Creator 的设计意图，只根据材料评审。

## Original Requirement

终审：在已修复HOST触发/无版本短稿/状态命名后，做不依赖运行的最严格静态终审。检查交叉一致性、frontmatter触发规范性、术语漂移、遗留不一致；模拟真实输入走查。只报告可静态确定的问题，不要求运行证据。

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
# Skill Review（Round 1）

## Overall Score

90 / 100

## Ship Decision

YES

- 未发现 P0、P1 或 Hard Gate 问题；现有问题均为非阻塞的输出契约与边界表述优化。

## Verdict

PASS

## P2 Issues

1. **[P2]** 将文件生成/下载能力设为一般交付诊断条件，超出了原始需求所需的核对结果交付。
   - 文件：`SKILL.md:80,89`；`references/evidence-and-discipline-rules.md:152`
   - 建议：明确对话中的 Markdown 六段报告本身就是正常交付；仅在用户实际要求生成、下载或重新取得文件而宿主不支持时，才标 `HOST-ARTIFACT-UNAVAILABLE`，避免纯对话使用产生多余警告。

2. **[P2]** 最低材料门要求“短稿原句及其版本”，但未说明用户直接粘贴无版本短稿时的缺省处理。
   - 文件：`SKILL.md:12,24-30`；`references/evidence-and-discipline-rules.md:134`
   - 建议：将版本记为“未提供”或“本次粘贴稿”，并继续不受影响的核对，避免不必要的追问或执行者处理方式分叉。

3. **[P2]** 推论状态名称在主流程与六段输出契约中不一致。
   - 文件：`SKILL.md:64`；`references/evidence-and-discipline-rules.md:90,136`
   - 建议：将参考文件六段契约中的“实际意见已记录”统一为既定状态值 `复核者意见已记录`。

## 独立挑战记录

①全文可读但未覆盖子主张→材料不足且不标 `CLAIM-READING-LIMITED`；②引号内非逐字转述→保留语义标签并指出引号问题；③混合请求→只对排除部分标 `CLAIM-SCOPE`，继续材料齐全窄切片。均通过。

## Recommended Changes

1. 限定 `HOST-ARTIFACT-UNAVAILABLE` 只在实际文件交付请求无法满足时触发。
2. 明确无版本短稿的缺省版本登记与继续处理规则。
3. 统一推论状态 `复核者意见已记录` 的命名。

```
