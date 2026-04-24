# reading-to-publish（Cursor Agent Skill）

将「阅读类材料 + 生活/个人感悟」综合转化为中文长文或 newsletter 的 Agent 技能。完整规则见根目录的 `SKILL.md`。

## 安装（Cursor / Cloud Code 环境）

1. 将本仓库克隆或下载到本机 skills 目录，例如：

   `~/.cursor/skills/reading-to-publish/`

2. 确保同目录下存在 `SKILL.md`（本仓库已包含）。

3. `reading-to-publish` 在成稿阶段会引用 **personal-voice-zh** 技能；若你还没装，请从 [personal-voice-zh-skill](https://github.com/Lufi000/personal-voice-zh-skill) 一并安装到 `~/.cursor/skills/personal-voice-zh/`。

## 可配置项

- `SKILL.md` 中的「默认输出目录」为作者本机路径；在其它环境使用时请改为你自己的 Obsidian/文稿目录。

## 协议

以仓库内内容为准；若你 fork 后修改路径或流程，请自行在 fork 中维护说明。
