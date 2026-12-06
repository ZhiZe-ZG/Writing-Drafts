# 文稿仓库 Agent 指引

- 用户要求给短视频文稿标注关键词、逻辑重音或字幕高亮时，先完整读取 [logical-emphasis](ShortVideoScripts/logical-emphasis/SKILL.md)，再处理指定稿件。
- Codex 可从本仓库的 `.agents/skills/logical-emphasis` 发现此 Skill，也可以使用 `$logical-emphasis` 调用。正本在 `ShortVideoScripts/logical-emphasis/SKILL.md`。
- 读取本指引但没有发现 Skill 的 Agent，直接打开正本。不读取 `AGENTS.md` 或使用其他 Skill 目录的 Agent，请在任务提示里明确给出正本路径。没有文件访问权限的聊天助手需要同时收到 `SKILL.md` 和待标注文稿。
- 从相邻的 `Script-to-Video` 仓库开始工作时，可显式读取 `input/logical-emphasis/SKILL.md`。该路径经 `input/` 链接指向本仓库，需在本地保留两个仓库的相邻目录结构。

# Git 操作规则

- 可以修改代码、运行测试，以及使用 git status、git diff、git log 检查变更。
- 未经我明确要求，不得执行 git add、git commit、git push。
- 不得自动修改已有提交或重写 Git 历史。
- 完成任务后，将修改保留在工作区，说明修改内容、验证结果和待确认事项。
- “继续”“完成修改”“修复问题”等指令不代表授权提交。
- 由我检查后自行提交，或明确要求你提交。