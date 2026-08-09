# Organize Spoken Text

一个用于 Codex 的个人 Skill：轻度整理口述转写稿，清理无意义的语气词和重复连接词，重新分句、分段，但尽量保留说话人的原意、用词、语气、事实、例子和整体顺序。

## 它会做什么

- 删除不承载含义的“嗯”“呃”“啊”“那个”等语气词。
- 删除没有逻辑作用的重复“所以”“然后”“就是”“其实”等连接词。
- 补充标点，拆分过长句子，并按内容逻辑分段。
- 只在必要时调整相邻句子的顺序，或补充极少量连接词。
- 保留原意、个人语气、事实、数字、例子和不确定性。
- 不主动润色、扩写、总结，也不会把原话改成文章或短视频文案。

## 安装

### 方式一：克隆仓库后复制

```bash
git clone https://github.com/666888888666/organize-spoken-text.git
```

把整个仓库复制到个人 Codex Skills 目录，并保持文件夹名称为 `organize-spoken-text`：

- Windows：`%USERPROFILE%\.codex\skills\`
- macOS / Linux：`~/.codex/skills/`

安装后的文件结构应当是：

```text
~/.codex/skills/organize-spoken-text/
├── README.md
├── SKILL.md
└── agents/
    └── openai.yaml
```

复制完成后，新建一个 Codex 任务即可使用。

### 方式二：让 Codex 安装

也可以直接告诉 Codex：

```text
请从 https://github.com/666888888666/organize-spoken-text 安装 organize-spoken-text Skill。
```

## 调用

最简单的调用方式：

```text
$organize-spoken-text

请整理下面这段口述原话：
（粘贴你的口述转写稿）
```

也可以直接说：

```text
请只整理下面的口述原话，去掉无意义的语气词，重新分句分段，不要改写。
```

如果你明确要求“逐字稿”或“一字不差”，这个 Skill 会优先保留全部原话，不再做清理。
