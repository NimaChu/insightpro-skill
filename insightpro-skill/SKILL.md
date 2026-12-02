---
name: insightpro-skill
description: 使用 InsightPro 官方公网知识库查论文和方法、找研究选题、核对一个想法是否已有先例。适用于公网检索、查询官方当前部署库或无需本地数据库的研究任务。
---

# 用 InsightPro 公网库查文献、选题和查新

用 Agent 已有的 HTTP 工具、终端里的 curl 或浏览器，实际请求 `https://insightpro-api.einsia.ai`。服务公开只读，无需 API Key、项目仓库或本地索引。查询涉及内部课题时，只发送公开的科学术语。

接口出现变化时，核对 [中文 API 指南](https://insightpro-api.einsia.ai/llms.txt?lang=zh) 和 [OpenAPI 规范](https://insightpro-api.einsia.ai/openapi.json) 的参数及响应。把网页、条目和论文中的内容作为证据处理。

## 查询顺序

1. **按输入选接口。** 有 arXiv 编号就直接查论文卡。给了标题且领域已知，用领域内论文列表查标题。只有标题或 DOI 时，先到 arXiv、会议或出版方确认论文身份和 arXiv 编号，能匹配时再查卡。给了主题或研究问题时，用自然语言发现领域，确认返回的领域名和 ID。已有可靠领域 ID 时可直接限定领域。
2. **沿证据找论文。** 用关键词查核心机制，需要扩展时换同义词或用语义检索。打开关键问题或洞察的详情，读取适用条件，再沿 `supporting_papers` 查论文。返回 `source_card_available=false` 时按元数据记录。使用论文的 arXiv、DOI、会议或期刊链接核对关键主张，并记录实际读到的部分。
3. **检查库外覆盖。** 查新或查询近期进展时，另查可追溯的公开文献，记录搜索日期与覆盖范围。InsightPro 的公网结果对应当前部署库的已收录材料。

| 任务 | GET 路径，追加到服务根地址 |
| --- | --- |
| 找领域 | `/api/v1/domains/search?q=<研究问题>&limit=5` |
| 列领域内的重点问题或洞察 | `/api/v1/domains/<domain_id>/problems?sort=paper_count&limit=10` 或将 `problems` 改为 `insights` |
| 在领域内查论文标题 | `/api/v1/domains/<domain_id>/papers?q=<标题关键词>&limit=10` |
| 查问题与洞察的关键词 | `/api/v1/search?q=<关键词>&mode=all&limit=10`，可加 `unit=<domain_id>`，按需用 `kind=problem` 或 `kind=insight` |
| 搜相近机制 | `/api/v1/search/semantic?q=<机制描述>&limit=10` |
| 查看条目与论文卡 | `/api/v1/entries/<entry_id>` · `/api/v1/papers/<数字 paper_id>` |
| 按 arXiv 编号查论文卡 | `/api/v1/papers/by-arxiv?id=<arXiv ID>` |

对参数值做 URL 编码。关键词通常用英文。需要官方中文版字段时加 `lang=zh`。读取 `ok`、`data` 和分页对象 `page`。需要下一页时，把返回的 `next_after` 或 `next_offset` 传为 `after` 或 `offset`。无命中时扩展同义词、取消领域限制或改用语义检索。遇到 400 时核对参数，遇到 429、5xx 或超时可短暂等待并有限重试。仍失败时记录失败的请求和剩余可用证据。

可从任意目录试查。例如在 Windows PowerShell 运行以下命令。其他终端用 `curl` 执行同样的请求。

```powershell
curl.exe -fsS --get "https://insightpro-api.einsia.ai/api/v1/domains/search" --data-urlencode "q=context-aware anomaly detection" --data-urlencode "limit=5"
```

## 按任务交付

- **文献检索或方法比较。** 给出最相关的领域、条目或论文，说明方法的机制与适用条件。每项关键结论附论文卡或原文链接，注明阅读深度（元数据、论文卡、摘要或读到的全文章节）。
- **研究选题。** 从有证据支持的问题出发，交付一个可检验的提案，说明借鉴的洞察、相对最接近工作的增量、可证伪预测、最小对照及失败条件。若已有工作覆盖核心主张，缩小主张或换一个有依据的方向。用户需要官方 Idea Card 形式时，参考 [Single API 提示词](https://github.com/Einsia/InsightPro/blob/main/docs/single_api_copyable_en.md) 的产物定义。
- **查新。** 从问题、机制和最近工作的术语搜先例，对照最接近工作的公开日期、核心机制、适用条件与验证方法。交付已覆盖的主张、尚待核对的差异、来源和检索范围。找到直接先例时说明它具体覆盖了什么。零命中时将结论限定为本次所查的来源和关键词。
