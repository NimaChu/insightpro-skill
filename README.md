# insightpro-skill

通过 InsightPro 官方公网 API 查论文和方法、做研究选题与查新。技能可供能发 HTTPS 请求的 Agent 使用，无需下载本地文献数据库或配置 InsightPro API Key。

这是独立的社区技能。知识库与 API 由 Einsia 的 InsightPro 项目提供。[官方项目](https://github.com/Einsia/InsightPro) · [中文 API 指南](https://insightpro-api.einsia.ai/llms.txt?lang=zh)

## 安装

下载或克隆本仓库，把其中的 `insightpro-skill/` 文件夹放到客户端的技能目录，保留 `insightpro-skill/SKILL.md` 结构。

| 客户端 | 用户技能目录 |
| --- | --- |
| Codex、OpenCode | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |

开启新会话后，可以说「用 insightpro-skill 查新」。也可以让 Agent 直接读取本仓库的技能文件。[技能正文](insightpro-skill/SKILL.md)

## 示例

- 用 insightpro-skill 查 arXiv 2604.20122 并解释它的适用条件。
- 用 insightpro-skill 给时序异常检测找一个可验证的研究选题，对比最接近的工作。
- 用 insightpro-skill 查新「按工况切换自适应调整报警阈值」。指出已有先例、尚待核对的差异，并附上出处。
