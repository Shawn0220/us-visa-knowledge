# 贡献指南

感谢你愿意为本知识库贡献信息！在提交之前请阅读以下规范。

## 基本原则

1. **宁可降低可靠性级别，不要虚报。** 不确定的信息标 `anecdotal`，推测标 `speculation`。
2. **一条文件只说一件事。** 不要把多个不相关的信息塞进同一个文件。
3. **必须有来源描述。** 不接受完全匿名的"听说"，至少要说明是论坛帖子、个人经历、私信等。
4. **过期信息不要删除，要标记。** 在 frontmatter 中加 `deprecated: true` 并注明替代条目。

## 文件命名

```
{topic-prefix}-{三位数字}.md
```

例如：`adm-003.md`、`strat-001.md`

前缀对照：
- `adm-` → administrative-review（行政审查）
- `strat-` → strategies（策略）
- `agency-` → agencies（机构）
- `visa-` → visa-types（签证类型）
- `time-` → timelines（时间线）

## 文件格式模板

```markdown
---
id: adm-001
topic: administrative-review
subtopic: dc-check-process
reliability: anecdotal
source-type: community-forum
date-context: "2025-01"
deprecated: false
contributor: "@your-github-handle"
---

## 核心陈述

[一句话说清楚这条信息在讲什么]

## 详细内容

[展开说明，可以有背景、细节]

## 原始来源

[说明信息来自哪里：论坛、个人经历、私信等]

## 注意事项

- [可能使这条信息失效的条件]
- [时效性说明]
```

## 提交流程

1. Fork 本仓库
2. 在对应 `topics/` 子目录下新建文件
3. 按格式填写
4. 提交 Pull Request，标题格式：`add: [简短描述]`

如有疑问，请开 Issue 讨论。
