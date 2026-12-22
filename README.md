<p align="center">
  <img src="assets/banner.png" width="100%" alt="AI × Healthcare Intelligence · 全球 AI 与医疗每日简报">
</p>

<p align="center">
  <strong>每天三分钟，看看哪些新证据值得改变你的判断。</strong><br>
  面向医疗产品经理、研究者和开发者的开源 Prompt 与 Agent Skill
</p>

<p align="center">
  <a href="prompts/daily.txt"><strong>☀️ 订阅简报</strong></a>　·　
  <a href="examples/brief.md"><strong>📰 阅读样刊</strong></a>　·　
  <a href="#安装-agent-skill"><strong>🛠️ 安装 Skill</strong></a>
</p>

## 早上 8 点，你会读到什么？

从全球大模型、Agent、医疗 AI 和数字医疗的最新进展中，每天精选 **最多 5 条**。每条都附原文、发布日期和证据局限。最后用一句「今日判断」点出变化，再选一篇值得精读的原文。

> **🗞️ 样刊摘选　｜　医生有了大模型，诊断推理评分提高了吗？**
>
> 在一项有 50 名医生参加的随机试验中，可使用大模型组的模拟病例推理评分中位数为 **76%**，常规资源组为 **74%**。估计差异为 2 个百分点，95% 置信区间为 −4 至 8 个百分点，未观察到统计学显著改善。
>
> **如果你在做医生工作台**　下一次试验可以让医生先独立作答，再查看 AI 建议。分别记录答错后改对、答对后改错的次数。只看总分，容易忽略这两种变化。
>
> [JAMA Network Open · 2024-10-28](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395/)　｜　[读完整样刊 →](examples/brief.md)

## 开始订阅

1. **复制**　打开 [每日简报 Prompt](prompts/daily.txt)，复制全文，发到自己的 ChatGPT 新对话。
2. **试读**　先看今天这期。想换个方向？告诉它「把下面这条偏好加入现有任务」。
3. **接收**　确认任务列表中显示每天 **北京时间 08:00** 运行，在「设置 → 通知」中开启推送或邮件。[定时任务说明](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt)

联网检索和定时推送由你的账号提供。只想试读一期时，复制 Prompt 中从「每日编辑要求」开始的部分，在开头加上「请按以下要求生成今天的简报」。

## 带着自己的问题读

我读到「急诊 AI 能提前识别高风险患者」时，总想再追问几句。医生什么时候看到了提示？有没有提前复评？患者又在什么时候真正得到处置？

这些问题决定了我会继续读哪篇论文，也决定了产品里该[记录哪些数据](skills/ai-healthcare-intelligence/references/evidence.md)。你也可以选一句，换成自己关心的问题。

| 关注方向 | 可以直接复制的偏好 |
| :--- | :--- |
| 🩺 医疗产品 | 优先看医院真实部署。预警提前后，患者等待处置的时间缩短了吗？ |
| ⚙️ 问诊 Agent | 模型少问了几轮，有没有漏掉危险信号？请一起报告延迟和成本。 |
| 🔬 临床研究 | 优先看有对照的前瞻性研究，保留阴性结果、绝对差异和随访时间。 |
| 🎓 医学教育 | 撤去 AI 辅助后，学生还能在陌生病例中独立完成推理吗？ |

<details>
<summary><strong>📌 一周后，看看哪些判断值得更新</strong></summary>

把[追踪清单](examples/watchlist.md)复制到私人笔记。写下你现在的判断，以及什么证据会让你改变想法。下周把清单交给 Agent，试试这句：

> 对照这份清单，回顾过去 7 天的研究。只列出会改变原判断的新证据，说明哪一点变了、还缺什么，并把更新后的清单发给我。

跨期追踪需要能读取历史记录或你提供的清单。请勿上传患者信息和机构内部资料。

</details>

## 安装 Agent Skill

使用支持 `SKILL.md` 的 Agent 时，将 [ai-healthcare-intelligence](skills/ai-healthcare-intelligence/) 整个文件夹放入技能目录。保留 `agents/` 和 `references/`，即可按需生成日报、每周专题或单篇精读。

<details>
<summary><strong>Codex 用户安装到当前项目</strong></summary>

先[下载并解压本仓库](https://github.com/yawen666/AI-Healthcare-Intelligence/archive/refs/heads/main.zip)，在解压后的仓库根目录运行以下命令。需要支持 POSIX shell 的终端。已有同名目录时，命令会停止，保留原版本。

```sh
(
  set -eu
  dest=".agents/skills/ai-healthcare-intelligence"
  if [ -e "$dest" ] || [ -L "$dest" ]; then
    echo "已存在同名技能，请先检查现有版本。"
    exit 1
  fi
  mkdir -p .agents/skills
  cp -R "skills/ai-healthcare-intelligence" "$dest"
)
```

在已启用该技能的工作区新开对话，任选一条试用。

```text
用 $ai-healthcare-intelligence 生成今天的简报。只看过去 24 小时，最多 3 条。
```

```text
用 $ai-healthcare-intelligence 做本周专题，追踪问诊 Agent 何时决定结束追问，比较各研究如何定义漏问。
```

```text
用 $ai-healthcare-intelligence 精读 DOI 10.1001/jamanetworkopen.2024.40969，分析研究设计能回答哪些人机协作问题。
```

</details>

<details>
<summary><strong>🔎 简报如何选题和核验？</strong></summary>

- **看原始来源。** 优先检索中英文论文、技术报告、产品文档和监管公告，标明预印本、厂商自测或仅可见摘要等限制。
- **看新增信息。** 默认先查过去 24 小时，必要时回溯 7 天并注明日期。同一事件合并报道，缺少可靠更新时可以空刊。
- **看实际测量的结果。** 区分离线测试、模拟实验、真实部署和患者结局。将研究发现与编辑提出的验证建议分开呈现。[查看证据与指标指南](skills/ai-healthcare-intelligence/references/evidence.md)

</details>

---

欢迎在 [Issues](https://github.com/yawen666/AI-Healthcare-Intelligence/issues) 分享你想长期追踪的问题。纠错时请附原文链接和相关段落。

[MIT License](LICENSE) · 内容供研究与产品讨论，重要结论请核对原文。
