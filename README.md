# 囊味回复skill

给 AI 的中文回复加上亲切、直爽、有画面感的新疆口语。聊天能轻松一点，讲专业问题时也能像当面说给你听。语气可以调浓调淡，事实、公式、操作步骤和结论照原意保留。

## 从 GitHub 一条命令安装

在终端运行下面这条命令。安装时选择你的 Agent，例如 Codex、Claude Code、Cursor、GitHub Copilot 或 Gemini CLI。

```bash
gh skill install zhiwenliu522-cmyk/nangwei-reply-skill xinjiang-reply-style --scope user
```

这条命令使用支持 `gh skill` 的 GitHub CLI，安装到当前用户的技能目录。自动化环境可以加 `--agent claude-code` 这样的参数，明确指定目标 Agent。[GitHub CLI 指南](https://cli.github.com/manual/gh_skill_install)

如果装了 Node.js，也可以用这一条命令从同一仓库安装。默认装到当前项目，需要跨项目使用时加 `-g`。[Skills CLI 指南](https://www.skills.sh/docs/cli)

```bash
npx skills add https://github.com/zhiwenliu522-cmyk/nangwei-reply-skill --skill xinjiang-reply-style
```

**[打开通用提示词](skills/xinjiang-reply-style/PROMPT.md)** · **[查看 Skill 定义](skills/xinjiang-reply-style/SKILL.md)**

## 能用来做什么

| 场景 | 怎么用 |
| --- | --- |
| 日常问答 | 正常提问，让 AI 用亲切、直爽的口语回答。 |
| 学习与技术解释 | 保留术语、公式、代码和推导，用短句讲清楚每一步。 |
| 文案润色 | 把待改文字发给 AI，只调整表达，保留原文的数字、条件和信息点。 |
| 对话与故事 | 让对白更顺口，用停顿、排比和场景细节带出节奏。 |

## 使用方法

### 普通 AI 聊天

适用于能接收文字指令并用中文作答的 AI。用 ChatGPT、Claude、Gemini、DeepSeek、通义千问、豆包、Kimi 或本地模型时，都可以从这个方式开始。

1. 打开[通用提示词](skills/xinjiang-reply-style/PROMPT.md)，复制全文。
2. 粘贴到新对话，再发你的问题。改写时，可以把原文或文件和改写要求一起发过去。
3. 想长期使用，并且你的平台提供自定义指令或角色设定，就把通用提示词保存到对应位置。想临时调淡、调浓，直接说「这条轻一点」或「这条用浓一点的疆味」。

通用版是一份纯文本指令，可以直接粘贴，不依赖插件或特定文件格式。各平台的指令优先级和模型表现会影响实际效果。

### 安装后在 Codex 中使用

启动新对话后，可以用 `$xinjiang-reply-style` 调用。有的 Agent 会自动匹配技能，也可以在任务里直接说「用囊味回复」。

```text
用 $xinjiang-reply-style 解释置信区间。语气轻一点，保留符号、条件和公式。
```

### 在 API、工作流或自建助手中使用

把 `PROMPT.md` 的正文放到你的平台用于长期指令的位置，例如系统指令、角色设定或工作流的固定前缀。把本次问题、原文和格式要求放在任务输入里。只提供普通文本输入的接口，可以把提示词和任务一并发送。

如果任务要求严格输出 JSON、CSV 或可执行代码，先保证格式和语法。需要口语风格时，把它用在格式允许的说明文字里。

## 效果示例

**日常改写**

原句　雨停后再出门。带上水和外套，沿河走一小段就回来。

囊味　哎，朋友，雨停了咱再出门嘛。水带上，外套也带上。河边呢，走一小段，咱就回来。

**专业解释**

原句　转化率等于支付人数除以访客数。访客数为 200、支付人数为 12 时，转化率是 6%。访客数为 0 时，比率未定义。

囊味　朋友，转化率这个数嘛，支付人数除以访客数。访客这边 200 人，支付这边 12 人，12 除以 200，6%。访客数要是 0 呢？这个比率就未定义。

## 许可证

本项目采用 [MIT License](LICENSE)。
