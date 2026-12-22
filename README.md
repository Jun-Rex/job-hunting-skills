# 求职 Skill 合集

> 这里的 Skill 已经收进总仓库 **[Jun-Rex/rex-skills](https://github.com/Jun-Rex/rex-skills)**，以后在那边更新。一条命令就能装（要有 [Node.js](https://nodejs.org/) 22.20 以上）：
>
> ```bash
> npx skills add Jun-Rex/rex-skills -g --skill boss-greeting
> ```

Rex 给学员用的求职小工具，每个 Skill 是一个文件夹，里面一份 `SKILL.md`。

| Skill | 用来干什么 |
|---|---|
| [boss-greeting](skills/boss-greeting/SKILL.md) | 按你的简历和想投的岗位，写一条 BOSS 直聘打招呼消息，加一句已读不回的跟进 |

## 怎么用

**Claude Code**：把 `skills/boss-greeting` 整个文件夹复制到 `~/.claude/skills/` 下，然后对它说「用 boss-greeting 帮我写招呼语」，再把简历和岗位 JD 贴给它。

```bash
git clone https://github.com/Jun-Rex/job-hunting-skills.git
cp -r job-hunting-skills/skills/boss-greeting ~/.claude/skills/
```

**Codex**：同样把文件夹复制到 `~/.codex/skills/` 下。

**ChatGPT、豆包、Kimi 这类聊天 AI**：打开 [SKILL.md](skills/boss-greeting/SKILL.md)，把全文复制进对话，接着贴上你的简历和岗位 JD，说「按上面的要求帮我写」。

## 注意

- 只写你简历里真有的事，数字照实写。面试官会顺着招呼语里的每一句往下问。
- 每个岗位单独生成一条，别一条发到底。
- 挑 HR 头像上亮着小绿点（在线）的时候发，回复更快。
