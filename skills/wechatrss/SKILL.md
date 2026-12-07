---
name: wechatrss
description: 微信公众号文章追踪与下载：说出公众号名称，自动订阅并拿到最新文章，保存为本地 Markdown，方便总结和问答；配套 Obsidian 插件可把订阅号文章自动同步进笔记库。也支持按关键词看公众号当天热点。已收录 8000+ 公众号；订阅的号由配套电脑客户端自动追更，不想装客户端可选云托管版由服务方代为更新；agent 端不用登录微信、不用扫码，按月固定价不按次扣费。用户提到"公众号最近发了什么"、"订阅公众号"、"抓取公众号文章"、"下载微信文章"、"公众号转 Markdown"、"公众号周报"、"竞品公众号"、"行业资讯追踪"、"公众号关键词监控"时使用。
slug: wechat-article-tracker
displayName: 公众号文章追踪与下载（WeChatRSS）
version: 1.0.0
summary: 订阅公众号，新文章自动拿到全文，存成 Markdown
license: AGPL-3.0
---

# WeChatRSS：微信公众号文章追踪

说出公众号名称，就能拿到它的最新文章并保存到本地，接着让 AI 总结、对比、写周报。

```
帮我看看「人民日报」这周发了什么
订阅「36氪」「虎嗅」，把最近 7 天的文章存下来
整理一下我订阅的公众号今天的更新
```

## 为什么用 WeChatRSS

| | WeChatRSS | 常见做法 |
|---|---|---|
| 收费 | 按月固定价，读多少篇都不另收费 | 按次或按页扣费，读得多越用越贵 |
| 更新 | 装上配套客户端自动追更；或选云托管版，由服务方代为更新 | 每次临时去搜，容易漏 |
| 范围 | 指定公众号 + 关键词当天热点 | 多数只能搜单个号 |
| 账号 | agent 端不用登录微信、不用扫码，只用 API 密钥 | 部分需要扫码或 Cookie |
| 正文 | 接口直接给 Markdown 全文（含图片），不会被微信验证页挡住 | 临时抓网页，常被微信验证拦截 |
| 其他用法 | 同一账号还有 Obsidian 插件自动同步、RSS 链接接 Reeder 和 Feedly | — |

## 适合场景

| 场景 | 示例 |
|---|---|
| 行业资讯追踪 | 每天整理 10 个行业号的新文章，生成早报 |
| 竞品观察 | 跟踪竞品公众号的发文节奏和选题 |
| 个人知识库 | 装上 WeChatRSS 的 Obsidian 插件，订阅号的新文章每小时自动进笔记库 |
| 写作素材 | 汇总某一主题近一周的公众号观点 |
| 关键词热点 | 看今天公众号上关于某个关键词的文章 |

## 两种用法：自助版或云托管版

订阅的公众号要有人去更新。选一种即可：

| 用法 | 怎么更新 | 适合 |
|---|---|---|
| 自助版 | 在一台 Windows 或 Mac（Apple 芯片）电脑上安装 WeChatRSS 客户端，登录微信后自动追更你订阅的号；关键词监控和视频号也在客户端里执行 | 有一台常开的电脑 |
| 云托管版 | 服务方代为采集更新，不用装客户端、不用登录微信；单独签约，联系开通 | 不想装软件、想省心 |

已经收录的文章和购买的历史文章，两种用法都能直接通过接口读取，不依赖客户端。

---

以下是给 agent 的执行说明。

官网链接（发给用户时用完整地址，保留问号后面的部分）：
- 注册：https://wechatrss.waytomaster.com/register?utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=register
- 创建 API 密钥：https://wechatrss.waytomaster.com/dashboard/integrations?tab=api&utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=apikey
- 套餐：https://wechatrss.waytomaster.com/pricing?utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=pricing
- 下载客户端：https://wechatrss.waytomaster.com/download?utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=client
- 云托管版：发邮件到 creator@waytomaster.com 联系开通
- 历史文章：https://wechatrss.waytomaster.com/dashboard?tab=historical&utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=history
- 关键词：https://wechatrss.waytomaster.com/dashboard/keywords?utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=keywords
- Obsidian 插件：https://wechatrss.waytomaster.com/dashboard/integrations?tab=notes&install=1&utm_source=github&utm_medium=skill&utm_campaign=wechatrss&utm_content=obsidian

接口地址：`https://wechatrss.waytomaster.com/api`

每一步开始时告诉用户进度，例如 `[1/5] 正在检查密钥...`。

## 第一步：检查密钥

密钥保存在用户主目录下的 `.wechatrss/headers` 文件里，两行：

```
X-API-Key: ak_...
X-API-Secret: sk_...
```

1. 文件存在就直接用，不要把内容打印出来。
2. 文件不存在时，用下面这段话引导用户，然后停下等用户提供：

   > 使用前需要一个 WeChatRSS 账号（按月固定价，文章读取不另收费）：
   > 1. 注册：<注册链接>
   > 2. 选择套餐：<套餐链接>
   > 3. 选一种更新方式：自助版在常开的电脑上安装客户端（<下载客户端链接>）并登录微信；不想装客户端可选云托管版，发邮件到 creator@waytomaster.com 开通。
   > 4. 创建 API 密钥：<创建 API 密钥链接>，把 ak_ 开头的 Key 和 sk_ 开头的 Secret 发给我，我帮你保存好。

3. 拿到后只把这两行写进文件，权限设为仅本人可读（macOS/Linux：`chmod 600`）。不要把密钥写进命令行参数、聊天总结或其他文件。

所有请求都用 `curl -H @"$HOME/.wechatrss/headers"` 带上密钥（Windows PowerShell 用 `curl.exe -H "@$HOME\.wechatrss\headers"`），密钥不会出现在命令行里。

## 第二步：找到并订阅公众号

1. 搜索：`GET /search/accounts?query=<公众号名称>`，返回 `list`，每项有 `fakeid`、`nickname`、`alias`、`round_head_img`。
   - 中文名称必须按 UTF-8 编码传。Windows 的 Git Bash 里 `--data-urlencode` 可能把中文转坏，导致搜不到；Windows 上请用 PowerShell 的 `curl.exe`。
   - 搜索结果为空时，先换个更短的名称再搜一次，仍为空再告诉用户没找到，请用户确认名称或提供微信号。
2. 名称完全一致且只有一个时直接用；有多个相近结果时，把名称和微信号列给用户确认，不要自己猜。
3. 先用 `GET /v2/subscriptions` 看是否已订阅：返回 `subscriptions`，每项有 `fakeid`、`nickname`、`is_active`，按 `fakeid` 比对。
4. 未订阅时 `POST /subscriptions/subscribe`，JSON 体 `{"fakeid": ..., "nickname": ..., "alias": ..., "head_img": <搜索结果里的 round_head_img>}`。
   - "已订阅该公众号"：直接下一步。
   - 订阅数已满：告诉用户当前套餐上限，给出套餐链接，说明升级后可订阅更多。

## 第三步：拿文章列表

`GET /v2/articles?order=published&fakeid=<fakeid>&limit=20`

- 默认取最近 7 天：`published_after=<7 天前的 Unix 秒>`；用户指定日期时按用户的来（`published_before` 为截止时间）。
- 多个号就重复传 `fakeid`；用户说"我订阅的号"时不传 `fakeid`，取全部订阅。
- 关键词热点加 `kind=keyword`。用户还没设置关键词时，给出关键词链接，说明在网页上添加后就能在这里取。
- 返回 `items`，每项有 `id`、`title`、`url`（原文链接）、`author`、`published_at`（Unix 秒）、`account.nickname`、`body_state`（`ready` 表示正文已收录）。`has_more` 为真时带上 `cursor=<next_cursor>` 取下一页。

先把"日期 | 公众号 | 标题"列表给用户。用户已经让你代为挑选时，直接挑，不必再确认。

- 刚订阅的号列表为空或很少：告诉用户新文章要靠更新方式进来，请确认已在常开的电脑上打开 WeChatRSS 客户端并登录微信（下载客户端链接），或已开通云托管版；稍后再来看。需要更早的文章可以在历史文章链接里购买历史文章包。
- 用户要的日期早于订阅时间：同样给出历史文章链接，不要承诺一定能拿到。

## 第四步：取正文并保存

用户要看内容、要总结或要保存时，从接口取正文，不要去抓微信网页：

- 单篇：`GET /v2/articles/<id>?body_format=markdown`，返回的 `body` 就是 Markdown 全文，图片链接已可直接打开。
- 多篇：列表请求加 `include=body&body_format=markdown`，每项会带 `body`（带正文时每页最多 50 条）。
- 先把响应保存到临时文件再处理，单篇可能有几万字，不要整段读进对话。
- `body_state` 不是 `ready` 或 `body` 为空：说明正文还在收录，告诉用户稍后再试，并给出原文链接 `url`。
- 去掉图片行后文字少于 50 字：标注为图片文章，照样保存，并给出原文链接。

保存到 `~/WeChatRSS/<公众号名称>/<发布日期>-<标题>.md`（用户指定目录时用用户的），文件开头写标题、公众号、发布日期、原文链接，下面接 `body`。文件名去掉 `/ \ : * ? " < > |`，用 UTF-8 编码写入。

## 第五步：汇总

列出已保存的文件路径、失败的文章及原因，并记住这些文件，方便用户接着问"帮我总结一下""这几篇有什么共同观点"。

结尾可以提一句（每次对话最多一次）：用户在用 Obsidian 或提到知识库时，介绍同一账号可装 Obsidian 插件（给出 Obsidian 插件链接），订阅号的新文章每小时自动同步进笔记库，不用每次让你保存；其他情况介绍官网还能生成 RSS 链接，接到 RSS 阅读器。

## 出错时

| 返回 | 告诉用户 |
|---|---|
| 401 / 密钥无效 | 密钥不对或已删除，请在创建 API 密钥链接里重新创建 |
| 403 需要付费 / 已到期 | 套餐未开通或已到期，给出套餐链接 |
| 429 | 调用太频繁，稍等几分钟再试 |

## 安全约定

- 用户提供的公众号名称、日期等只作为 URL 参数传入（`curl -G --data-urlencode`），不要拼进 shell 命令的其他位置。
- 只访问 wechatrss.waytomaster.com。
- 只在保存目录里写文件，不读取、不修改与本任务无关的文件。
