# AI × Healthcare Intelligence

**给关注医疗 AI 的人，每天一份能追溯到原文的中文简报。**

[复制每日订阅指令](prompts/daily.txt) · [阅读真实论文样刊](examples/brief.md) · [查看 Skill](skills/ai-healthcare-intelligence/SKILL.md) · [MIT](LICENSE)

一项研究发现，可使用 AI 的医生在模拟病例中的推理评分中位数为 76%，常规组为 74%。这项结果足以支持医院上线吗？

先看差异有多大、估计有多准，再看研究究竟测了什么。这个项目把这套读论文的方法用在每天的全球 AI 资讯里。每期最多五条，包含一条可验证的工作建议。证据不足时，允许空刊。

> **样刊节选**　50 名医生参加的随机试验中，两组诊断推理评分中位数相差 2 个百分点，估计差异的 95% 置信区间为 −4 到 8 个百分点。试验未直接测量患者处置。下一项实验可以记录医生看过 AI 建议后，哪些题改对了，哪些题反而改错了。[阅读来源与实验设计](examples/brief.md)

## 选择使用方式

### 我想每天收到简报

1. 打开 [每日订阅指令](prompts/daily.txt)，复制全文，发送给支持联网检索和定时任务的 ChatGPT。
2. 核对任务已启用、下次运行时间和时区。默认北京时间每天 08:00，在设置中选择推送或邮件。[官方任务说明](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt)
3. 仅想试读时，复制「每日编辑要求」及以下内容，开头加上「请按以下要求生成今天的简报」。

### 我使用支持 SKILL.md 的 Agent

下载本项目，将 [ai-healthcare-intelligence](skills/ai-healthcare-intelligence/) 整个目录复制到宿主的技能目录，保留 agents 和 references。启用联网搜索与网页读取。调度、通知和长期存储由宿主提供。本项目不运行后台服务。

在支持项目技能的 Codex 工作区，进入本仓库根目录后执行以下命令。若目标已存在，请先检查已有版本。

```sh
mkdir -p .agents/skills
test ! -e .agents/skills/ai-healthcare-intelligence && cp -R skills/ai-healthcare-intelligence .agents/skills/
```

在该工作区新开对话，试试下面任意一句。

| 用途 | 直接发送 |
|---|---|
| 每日简报 | 用 $ai-healthcare-intelligence 生成今天的简报。急诊预警优先，最多三条。 |
| 每周追踪 | 用 $ai-healthcare-intelligence 追踪过去七天的问诊 Agent 研究，关注危险信号遗漏与提前结束。 |
| 单篇精读 | 用 $ai-healthcare-intelligence 精读 DOI 10.1001/jamanetworkopen.2024.40969。如何验证 AI 改变了医生判断？ |
| 医学教育 | 用 $ai-healthcare-intelligence 查找最近一个月撤除 AI 辅助后仍评估学生独立表现的研究。 |

## 让下一期更贴合你的工作

复制[追踪清单](examples/watchlist.md)到私人笔记。写下你关心的问题、目前的判断，以及哪种证据会改变它。下次附上清单，让 Agent 对照旧结论。历史不可见时，只能在当期去重。

例如，若关心急诊预警，先确定分母是否包括系统漏掉的高风险患者，再区分医生看到提示、确认风险、开出医嘱和完成处置。[查看指标设计](skills/ai-healthcare-intelligence/references/evidence.md)

## 质量与贡献

欢迎提交公开来源、反例和改进建议。报告错误时请附原文链接、具体段落和建议修正，勿上传患者信息或内部材料。提交前可用以下问题检查结果。

- 同一论文有新闻和期刊两个版本，是否合并并优先链接原文？
- 只有厂商自测时，能否明确说明尚缺独立复现？
- 严格限定 24 小时且无更新时，能否返回空刊？断网时能否单独说明检索失败？

输出仅供研究与产品讨论。重要结论请自行核对原始证据，不用于个体诊疗。MIT 许可适用于项目原创内容，外部论文与图表权利归原作者所有。

---

**English** · An open Agent Skill for source-checked AI and healthcare briefs, weekly evidence tracking and paper reviews. Copy the skill folder into your agent’s skills directory and request an English briefing. Web access is required for current updates. Scheduling and persistent history depend on your host.
