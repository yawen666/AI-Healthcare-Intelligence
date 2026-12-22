<p align="center">
  <img src="assets/banner.png" width="100%" alt="AI × Healthcare Intelligence · 全球 AI 与医疗每日简报">
</p>

<p align="center">
  <strong>每天三分钟，读懂全球 AI 与医疗新进展。</strong><br>
  直接读一份通览，或带着自己的问题，定制一份简报。
</p>

<p align="center">
  <a href="prompts/daily.txt"><strong>☀️ 复制 Prompt</strong></a>　·　
  <a href="examples/brief.md"><strong>📰 阅读样刊</strong></a>　·　
  <a href="#安装-agent-skill"><strong>🛠️ 安装 Skill</strong></a>
</p>

## 第一次用，从这里开始

把 [每日简报 Prompt](prompts/daily.txt) 全文复制给能联网的 AI 助手，就能试读一期。默认从全球 AI 技术与应用、医疗研究和数字健康产业中精选 **最多 5 条**，每条附原文、发布日期和证据局限。

想让简报更贴近你的需要？加一句 **「我最近在关注什么，读完想做什么」** 就够了。

| 你想做什么 | 可以直接加上这句话 |
| :--- | :--- |
| 🌱 看懂新概念 | 我刚开始了解 AI。每天选两条，用生活中的例子解释新术语。 |
| 🛠️ 选技术方案 | 只看开源 Agent 工具，比较运行成本、许可和复现条件。 |
| 🔬 准备读书会 | 优先选有对照的医疗 AI 研究，保留阴性结果，给一个讨论问题。 |
| 🩺 了解临床应用 | 只看已经在医院使用的工具，写清谁在用、改变了哪一步。 |
| 🌏 跟踪行业 | 关注欧洲数字健康市场，区分产品获批、医院试点和付费采购。 |

**想每天收到？** 在支持定时任务的平台上，试读后告诉助手「请按这份简报的要求，每天早上 8 点按东京时间发送。」把时间和时区换成自己的，确认任务已创建并开启通知。[查看 ChatGPT 定时任务说明](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt)

## 同一篇论文，你会追问什么？

> **医生有了大模型，诊断推理评分提高了吗？**
>
> 50 名医生参加了一项随机试验。模拟病例推理评分中位数，可使用大模型组为 **76%**，常规资源组为 **74%**。差异未达到统计学显著水平。试验没有测量真实患者的结局。
>
> **刚入门**　模型自己答题表现好，医生用上它就一定会做得更好吗？
>
> **做研究**　这次试验能排除多大幅度的改善？
>
> **做产品**　医生看过 AI 建议后，有多少次从错改对，又有多少次从对改错？
>
> [JAMA Network Open · 2024-10-28](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2825395/)　｜　[读完整样刊 →](examples/brief.md)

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
用 $ai-healthcare-intelligence 做本周专题，比较本周开源模型的使用门槛和许可变化。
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

[MIT License](LICENSE) · 内容供学习与讨论，重要结论请核对原文。
