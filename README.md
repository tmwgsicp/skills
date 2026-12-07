# Agent Skills

给 AI agent（Claude Code、Codex、Cursor、OpenClaw 等）用的 skill。装上以后，直接在对话里说"看看某公众号这周发了什么"，agent 就会按 skill 的说明去取数据、存成本地文件，再接着帮你总结。

| Skill | 能做什么 | 需要 |
|---|---|---|
| [wechatrss](skills/wechatrss/SKILL.md) | 说出公众号名称，订阅并拿到最新文章，保存为 Markdown；关键词当天热点 | [WeChatRSS](https://wechatrss.waytomaster.com/?utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=readme) 账号和 API 密钥 |

## 安装

Claude Code：

```
/plugin marketplace add tmwgsicp/skills
/plugin install wechatrss@tmwgsicp-skills
```

其他 agent：把 `skills/<名称>/` 整个文件夹复制到该 agent 的 skills 目录（例如 `~/.codex/skills/`、`~/.cursor/skills/`）。

## 安全

- 密钥只保存在本机 `~/.<产品>/headers` 文件里，请求时用 `curl -H @文件` 读取，不出现在命令行和对话里。
- 只访问对应产品的官网接口，只在你指定的保存目录里写文件。

## 许可

MIT
