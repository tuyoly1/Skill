# Skill 仓库

这个仓库存放当前可复用的 Codex skills，分为两类：

- `skills/custom/`
  当前自定义或业务相关的 skill
- `skills/system/`
  从本机 `.codex/skills/.system` 同步出来的系统 skill
- `技能用途说明/`
  按中文用途整理的单独说明文件，方便以后按需求快速查找

## 技能清单

| 中文用途 | 原始 skill 名 | 仓库路径 |
| --- | --- | --- |
| 定时签到自动化 | `scheduled-checkin-automation` | `skills/custom/scheduled-checkin-automation/` |
| IDKey 每日签到 | `idkey-daily-checkin` | `skills/custom/idkey-daily-checkin/` |
| Karpathy 编码守则 | `karpathy-guidelines` | `skills/custom/karpathy-guidelines/` |
| 图像生成 | `imagegen` | `skills/system/imagegen/` |
| OpenAI 官方文档 | `openai-docs` | `skills/system/openai-docs/` |
| 插件创建 | `plugin-creator` | `skills/system/plugin-creator/` |
| 技能创建 | `skill-creator` | `skills/system/skill-creator/` |
| 技能安装 | `skill-installer` | `skills/system/skill-installer/` |

## 说明

- 原始 skill 目录内容尽量保持不改名，方便直接回溯和同步。
- 中文说明文件只做用途索引，不替代各 skill 自带的 `SKILL.md`。
- 后续如果新增 skill，建议同时补一份对应的中文用途说明文件。

