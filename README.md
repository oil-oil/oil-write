<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="oil-write：采访式写作，让你的表达没有 AI 味儿">
</p>

让 AI 帮你写文章，读起来却不像你写的：观点是它编的，例子是它凑的，结构东一块西一块。oil-write 换了一种分工：AI 负责采访你、帮你理清全文的主心骨和叙事顺序，句子由你自己说。适合写有个人观点的文章、教程、实战复盘和长帖。

## 写出来有什么不同

| 直接让 AI 代写 | 用 oil-write |
| --- | --- |
| 「很多人在做 Agent 时都会遇到……」 | 只写你说过的经历和判断，不编读者的痛点 |
| 想到哪写到哪，部署、配置写得比核心还长 | 先定一句主心骨，核心占一半，旁支一两段带过 |
| 小标题是「工具设计与高效并行」 | 小标题是读者要回答的问题：「怎么让 Agent 更靠谱」 |
| 缺的地方 AI 自己补一句金句 | 缺的地方给你参考说法，你复述一遍才写进去 |

## 它怎么工作

1. **采访**：每次只问 1–2 个问题，顺着你的回答追问。它会站在读者的位置，把你没想起来的点问出来：这跟我有什么关系、第一步做什么、会卡在哪、要花多少钱。
2. **记原话**：你的每一轮回答逐字记进底稿，只追加不改写。语音输入的错字旁边标勘误。
3. **定主心骨和大纲**：一句话写出读者看完要记住什么，每一节回答什么问题、占多少篇幅、开头先放什么。扣不回主心骨的内容单独列出来，由你决定删掉还是另写一篇。
4. **参考说法 → 复述**：需要补话的地方，它只列事实、例子和数字，不写成品句子。你用自己的话说一遍，它再写进正文。
5. **成文**：用你的原话写正文，只删口头重复、改错字和语病。

每一步你确认了，才进入下一步。

## 安装

**让 Agent 安装**：把下面这句话发给你的 AI Agent。

```text
请帮我安装这个 Skill：https://github.com/oil-oil/oil-write
```

**命令安装**：

```bash
npx skills add oil-oil/oil-write
```

**手动安装**：把 `skills/oil-write/` 复制到你的 Agent 读取 Skill 的目录，例如：

```bash
git clone https://github.com/oil-oil/oil-write.git
cp -R oil-write/skills/oil-write ~/.claude/skills/oil-write
```

## 兼容性与边界

- **兼容性**：支持读取 `SKILL.md` 的 AI Agent，如 Claude Code、Codex。只依赖 Agent 读写本地文件的能力，没有脚本，也不依赖其他软件。
- **配置**：无需额外配置，不需要密钥。
- **数据**：oil-write 只是一份写作流程说明，不调用任何外部服务。你的原话和底稿保存在本地文件里，会不会发给模型服务商，取决于你用的 Agent 本身。
- **适用边界**：适合需要作者本人观点和经历的内容。纯资料整理、翻译或只润色已有成稿，用不上采访这一套。

## 使用

```text
用 oil-write 采访我，写一篇关于我怎么做独立开发的文章。
```

```text
我想写一篇 Cursor 和 Claude Code 的使用心得，用采访的方式帮我理清思路。
```

```text
这是我上次语音口述的内容，用 oil-write 帮我定主心骨和大纲。
```

语音输入很合适：你可以像聊天一样一口气讲，它负责记录、整理和追问。

## 和其他 Skill 的分工

| 你要做的事 | 用哪个 |
| --- | --- |
| 从零写一篇有自己观点的内容 | **oil-write** |
| 已经有成稿，只想把句子改通顺 | [oil-tone](https://github.com/oil-oil/oil-tone) |

oil-write 成文后，会交给 oil-tone 润色句子。没装 oil-tone 也能用，只是少了最后一步润色。

## 仓库结构

```text
oil-write/
├── assets/readme/
│   ├── hero.svg
│   └── case-oil-book.svg
├── skills/oil-write/
│   ├── references/
│   │   ├── interview.md   # 怎么采访、挖读者关心的点、底稿格式
│   │   └── outline.md     # 主心骨、叙事线和标题
│   └── SKILL.md
├── LICENSE
└── README.md
```

## 贡献

如果你发现某一类内容按这套流程写出来仍然不对劲，欢迎提 Issue 或 PR。请附上：

1. 你写的是什么类型的内容。
2. 哪一步出了问题（采访问偏了、大纲发散了、成文不像你）。
3. 你希望它怎么做。

---

## 延伸阅读：Oil Book

<p align="center">
  <a href="https://book.oiloil.org/?utm_source=github&utm_medium=readme&utm_campaign=oil-write">
    <img src="./assets/readme/case-oil-book.svg" width="100%" alt="Oil Book — AI 实战课程与精译专栏，包含免费基石长文与 Pro 体系化实战">
  </a>
</p>

这套采访式写作流程平时就用在同作者维护的 [**Oil Book**](https://book.oiloil.org/?utm_source=github&utm_medium=readme&utm_campaign=oil-write)（AI 实战课程与精译专栏，含免费基石长文与 Pro 体系化实战）的内容生产里。以下几篇与使用和制作 Skill、做内容创作最直接相关：

- [《从 0 到 1 了解什么是 Skill》](https://book.oiloil.org/articles/skill-guide?utm_source=github&utm_medium=readme&utm_campaign=oil-write) — Skill 的加载机制、常见类型与上手方式。
- [《如何从 0 到 1 写一个好用的 Skill》](https://book.oiloil.org/articles/skill-dev-guide?utm_source=github&utm_medium=readme&utm_campaign=oil-write) — 怎么把个人工作流沉淀成稳定可复用的 Skill。
- [《如何从 0 到 1 开始做自媒体》](https://book.oiloil.org/articles/how-to-start-self-media?utm_source=github&utm_medium=readme&utm_campaign=oil-write) — 从选题、写作到录屏发布的一整套内容创作流程。
