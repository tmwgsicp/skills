<div align="center">

# tmwgsicp/skills

### 让你的 AI agent 会追公众号、追博主、盯公司公告、会部署上线

**装上就能用 | 一句话触发 | Claude Code、Codex、Cursor、Trae、CodeBuddy、通义 Qwen Code、Kimi CLI 通用**

[![GitHub stars](https://img.shields.io/github/stars/tmwgsicp/skills?style=for-the-badge&logo=github)](https://github.com/tmwgsicp/skills/stargazers)
[![License](https://img.shields.io/badge/License-AGPL%203.0-blue?style=for-the-badge)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-purple?style=for-the-badge)]()

</div>

---

## 装上之后，你可以直接这样说

```
帮我看看「36氪」这周发了什么，挑 5 篇重点总结
订阅这个 UP 主 https://space.bilibili.com/946974，把最近的视频文案存下来
我关注的抖音和小红书博主今天都更新了什么？
宁德时代这周发了什么公告？挑重要的讲讲
把这个项目部署到我的服务器 1.2.3.4，配上域名 app.example.com
```

agent 会自己去取数据、存成本地 Markdown，再接着帮你总结、对比、写周报；或者一步步把项目部署上线。不用写代码，不用记命令。

## 有哪些 skill

| Skill | 一句话 | 亮点 | 费用 |
|---|---|---|---|
| [**公众号文章追踪与下载（WeChatRSS）**](skills/wechatrss/SKILL.md)<br>`wechatrss` | 微信公众号文章追踪与下载 | 已收录 8000+ 公众号；接口直接给 Markdown 全文含图片；不用登录微信、不用扫码；支持关键词当天热点 | [WeChatRSS](https://wechatrss.waytomaster.com/?utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=readme) 账号，按月固定价，读多少篇都不另收费 |
| [**全网博主追更与视频转文字（SocialRSS）**](skills/socialrss/SKILL.md)<br>`socialrss` | 十个平台的博主追更 | B站、抖音、快手、小红书、微博、知乎、小宇宙、YouTube、TikTok、X；视频给字幕和转写文案，帖子给正文；粘主页链接就能订阅 | [SocialRSS](https://socialrss.waytomaster.com/?utm_source=github&utm_medium=skill&utm_campaign=socialrss&utm_content=readme) 账号，新注册有体验期，之后按月固定价 |
| [**上市公司公告追踪（InvestorRSS）**](skills/investorrss/SKILL.md)<br>`investorrss` | 上市公司公告与投资者关系追踪 | A股、港股、美股、日股、韩股官方披露；任何上市公司都能订阅，名字或代码都行；公告给正文；服务端自动更新，不用装客户端 | [InvestorRSS](https://investorrss.waytomaster.com/?utm_source=github&utm_medium=skill&utm_campaign=investorrss&utm_content=readme) 付费账号，按月固定价 |
| [**AI 自动化部署（vibe-launch）**](skills/vibe-launch/SKILL.md)<br>`vibe-launch` | 把 AI 写的项目部署到你自己的服务器 | 一条命令接入服务器免密；自动识别项目类型；git 部署、健康检查、回滚；域名 HTTPS 自动配；国内网络体检 | [开源免费](https://github.com/tmwgsicp/vibe-launch?utm_source=github&utm_medium=skill&utm_campaign=vibe-launch&utm_content=readme)，纯本地，无账号 |

> **WeChatRSS 和 SocialRSS 两种用法任选**：自助版在一台常开的电脑上装配套客户端，自动追更你订阅的号和博主；不想装客户端，可开通云托管版，由服务方代为更新（发邮件到 creator@waytomaster.com）。已收录的内容两种用法都能直接读取。

## 典型用法

**内容研究**：每天早上让 agent 拉一遍你订阅的公众号和博主，生成一份"今天值得看的 10 条"。

**财报季**：持仓公司的年报、季报一出就拿到，让 agent 提炼关键数字和变化。

**竞品观察**：同时盯住竞品的公众号、抖音、小红书账号，按周对比他们的选题和发布节奏。

**视频转文字**：一期一小时的播客或长视频，直接拿到文字稿，可以搜索、引用、做笔记。

**个人知识库**：把关注的内容按日期存成 Markdown，丢进 Obsidian 或任何笔记软件。

**从写到上线**：AI 帮你写完项目，再让它用 vibe-launch 部署到你的云服务器，配好域名和 HTTPS。

## 安装

### Claude Code（一条命令）

```
/plugin marketplace add tmwgsicp/skills
/plugin install wechatrss@tmwgsicp-skills
/plugin install socialrss@tmwgsicp-skills
/plugin install investorrss@tmwgsicp-skills
/plugin install vibe-launch@tmwgsicp-skills
```

按需装，装一个也行。

### 其他 agent（国内外通用）

skill 用的是通用的 `SKILL.md` 格式，不绑定某一家。把 `skills/<名称>/` 整个文件夹复制到你用的 agent 的 skills 目录即可：

| Agent | 放到这个目录 |
|---|---|
| Trae 国内版 | `~/.trae-cn/skills/` |
| 腾讯 CodeBuddy / WorkBuddy | `~/.codebuddy/skills/` |
| 通义 Qwen Code | `~/.qwen/skills/` |
| Kimi CLI | `~/.config/agents/skills/` 或 `~/.kimi/skills/` |
| Codex | `~/.codex/skills/` |
| Cursor、OpenClaw、Gemini CLI 等 | 见该工具的 skills 说明 |

Windows 上 `~` 指 `C:\Users\<你的用户名>`。装好后重开 agent，说一句"帮我看看某公众号这周发了什么"试试。

也可以用通用安装命令 `npx skills add tmwgsicp/skills`，按提示选 skill 和你用的 agent。

不支持 skill 的 agent，也可以把 `SKILL.md` 的内容直接贴进对话，效果一样。

## 安全

- 密钥只保存在你本机 `~/.<产品>/headers` 文件里，请求时用 `curl -H @文件` 读取，不出现在命令行和对话里。
- 每个 skill 只访问自己产品的官网接口，只在你指定的保存目录里写文件。
- vibe-launch 的服务器清单和专用密钥都在你本机 `~/.vibe-launch/`，回滚、改配置等操作执行前会先问你。

## 联系方式

<table>
  <tr>
    <td align="center">
      <img src="assets/qrcode/wechat.jpg" width="200"><br>
      <b>个人微信</b><br>
      <em>技术交流 · 商务合作</em>
    </td>
  </tr>
</table>

- 问题反馈：[GitHub Issues](https://github.com/tmwgsicp/skills/issues)
- 觉得有用，点个 Star，新 skill 上线第一时间看到。

## 许可

[AGPL-3.0](LICENSE)
