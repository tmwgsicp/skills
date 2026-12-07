---
name: socialrss
description: 全网博主追更：B站、抖音、快手、小红书、微博、知乎、小宇宙、YouTube、TikTok、X 十个平台的创作者，发一个主页链接就能订阅，拿到新视频和新帖的字幕文案、AI 摘要和正文，保存为本地 Markdown，方便总结、对比和写周报。订阅的博主由配套电脑客户端自动追更，不想装客户端可选云托管版。按月固定价，不按次扣费。用户提到"这个博主最近发了什么"、"订阅 B 站/抖音/小红书/YouTube 博主"、"视频转文字"、"提取视频文案"、"播客文字稿"、"博主内容汇总"、"竞品账号追踪"、"把这些 UP 主的更新整理一下"时使用。
slug: creator-update-tracker
displayName: 全网博主追更与视频转文字（SocialRSS）
version: 1.0.0
summary: B站、抖音、小红书等 10 个平台的博主更新和视频文案
license: AGPL-3.0
---

# SocialRSS：十个平台的博主更新，一句话拿到

发一个博主主页链接，就能订阅它，之后它的新视频、新帖、新一期播客都会带着字幕文案和摘要进来。让 AI 帮你看完、总结、对比。

```
订阅这个 UP 主：https://space.bilibili.com/946974
我关注的博主这周都发了什么？挑重点讲讲
把这 5 个小红书博主最近的笔记存成 Markdown
这期小宇宙播客讲了什么，给我一份文字稿
```

## 为什么用 SocialRSS

| | SocialRSS | 常见做法 |
|---|---|---|
| 平台 | 一个账号管 B站、抖音、快手、小红书、微博、知乎、小宇宙、YouTube、TikTok、X | 每个平台单独找工具 |
| 内容 | 视频给字幕和语音转写文案，帖子给正文，接口直接返回 Markdown | 只拿到标题和链接，还得自己看视频 |
| 更新 | 装上配套客户端自动追更；或选云托管版，由服务方代为更新 | 每次临时去搜，容易漏 |
| 收费 | 按月固定价，读多少条都不另收费 | 按次或按分钟转写扣费 |
| 其他用法 | 同一账号还能生成 RSS 链接，接 Reeder、Feedly 等阅读器 | — |

## 适合场景

| 场景 | 示例 |
|---|---|
| 博主追更 | 关注 20 个 UP 主，每天只看 AI 整理好的重点 |
| 竞品观察 | 跟踪竞品账号在抖音、小红书的发布节奏和选题 |
| 视频转文字 | 把一期长视频或播客变成可搜索、可引用的文字稿 |
| 选题素材 | 汇总某个领域博主近一周的观点 |
| 个人知识库 | 把感兴趣的博主内容按日期存进本地笔记库 |

## 两种用法：自助版或云托管版

订阅的博主要有人去更新。选一种即可：

| 用法 | 怎么更新 | 适合 |
|---|---|---|
| 自助版 | 在一台电脑上安装 SocialRSS 客户端，开着就会自动追更你订阅的博主 | 有一台常开的电脑 |
| 云托管版 | 服务方代为更新，不用装客户端；单独开通，联系我们 | 不想装软件、想省心 |

已经收录的内容，两种用法都能直接通过接口读取，不依赖客户端。

---

以下是给 agent 的执行说明。

官网链接（发给用户时用完整地址，保留问号后面的部分）：
- 注册：https://socialrss.waytomaster.com/register?utm_source=github&utm_medium=skill&utm_campaign=socialrss&utm_content=register
- 创建 API 密钥：https://socialrss.waytomaster.com/dashboard/api?utm_source=github&utm_medium=skill&utm_campaign=socialrss&utm_content=apikey
- 套餐：https://socialrss.waytomaster.com/pricing?utm_source=github&utm_medium=skill&utm_campaign=socialrss&utm_content=pricing
- 下载客户端：https://socialrss.waytomaster.com/dashboard?utm_source=github&utm_medium=skill&utm_campaign=socialrss&utm_content=client
- 云托管版：发邮件到 creator@waytomaster.com 联系开通

接口地址：`https://socialrss.waytomaster.com/api`

每一步开始时告诉用户进度，例如 `[1/5] 正在检查密钥...`。

## 第一步：检查密钥

密钥保存在用户主目录下的 `.socialrss/headers` 文件里，两行：

```
X-API-Key: ak_...
X-API-Secret: sk_...
```

1. 文件存在就直接用，不要把内容打印出来。
2. 文件不存在时，用下面这段话引导用户，然后停下等用户提供：

   > 使用前需要一个 SocialRSS 账号（新注册有体验期，之后按月固定价）：
   > 1. 注册：<注册链接>
   > 2. 选一种更新方式：自助版在常开的电脑上下载并打开 SocialRSS 客户端（<下载客户端链接>），开着就会自动追更；不想装客户端可选云托管版，发邮件到 creator@waytomaster.com 开通。
   > 3. 创建 API 密钥：<创建 API 密钥链接>，把 ak_ 开头的 Key 和 sk_ 开头的 Secret 发给我，我帮你保存好。

3. 拿到后只把这两行写进文件，权限设为仅本人可读（macOS/Linux：`chmod 600`）。不要把密钥写进命令行参数、聊天总结或其他文件。

所有请求都用 `curl -H @"$HOME/.socialrss/headers"` 带上密钥（Windows PowerShell 用 `curl.exe -H "@$HOME\.socialrss\headers"`），密钥不会出现在命令行里。

## 第二步：找到并订阅博主

用户给了主页链接时，直接用链接订阅；只给了名字时先搜索。

1. 搜索：`GET /search/accounts?query=<博主名称>`，返回 `items`，每项有 `source_id`、`platform`、`platform_label`、`name`、`subscribed`。
   - 搜索只覆盖已收录的博主。搜不到不代表不存在：请用户打开该博主的主页，把浏览器地址栏的链接发给你。
   - 中文名称必须按 UTF-8 编码传。Windows 的 Git Bash 里 `--data-urlencode` 可能把中文转坏；Windows 上请用 PowerShell 的 `curl.exe`。
   - 多个平台有同名博主时，把"平台 | 名称"列给用户确认，不要自己猜。
2. 先用 `GET /subscriptions` 看是否已订阅：返回 `items`、`active_count`、`max_sources`、`remaining`。
3. 未订阅时 `POST /subscriptions`，JSON 体三选一：
   - `{"url": "<博主主页链接>"}`
   - `{"source_id": <搜索结果里的 source_id>}`
   - `{"platform": "<平台>", "account_id": "<平台内账号 ID>"}`，平台取值：bilibili、xiaohongshu、douyin、kuaishou、weibo、zhihu、xiaoyuzhou、youtube、tiktok、twitter

   成功返回 `{"message": "添加订阅成功", "subscription": {...}}`。
   - 已达套餐订阅上限：告诉用户当前上限（`max_sources`），给出套餐链接。
   - 体验已到期：给出套餐链接，说明开通后订阅自动恢复更新。

## 第三步：拿内容列表

`GET /articles?order=published&source_id=<source_id>&limit=20`

- 默认取最近 7 天：`published_after=<7 天前的 Unix 秒>`；用户指定日期时按用户的来（`published_before` 为截止时间）。
- 多个博主就重复传 `source_id`；用户说"我订阅的博主"时不传，取全部订阅。
- 返回 `items`，每项有 `id`、`title`、`url`（原始链接）、`account.name`、`account.platform_label`、`published_at`（Unix 秒）、`duration_sec`（视频时长）、`body_state`（`ready` 表示文案已就绪，`pending` 表示还在处理）。`has_more` 为真时带上 `cursor=<next_cursor>` 取下一页。

先把"日期 | 平台 | 博主 | 标题"列表给用户。用户已经让你代为挑选时，直接挑，不必再确认。

刚订阅的博主列表为空或很少时，告诉用户：新内容要靠更新方式进来，请确认电脑上的 SocialRSS 客户端开着（下载客户端链接），或已开通云托管版，过一会儿再来看。不要承诺能拿到订阅之前的全部历史内容。

## 第四步：取文案并保存

用户要看内容、要总结或要保存时，从接口取，不要去抓平台网页：

- 单条：`GET /articles/<id>?body_format=markdown`，返回的 `body` 是 Markdown（视频是字幕或转写文案，帖子是正文）。
- 多条：列表请求加 `include=body&body_format=markdown`，每项会带 `body`（带正文时每页最多 50 条）。
- 先把响应保存到临时文件再处理，长视频文案可能有几万字，不要整段读进对话。
- `body_state` 是 `pending` 或 `body` 为空：说明文案还在处理，告诉用户稍后再试，并给出原始链接 `url`。

保存到 `~/SocialRSS/<博主名称>/<发布日期>-<标题>.md`（用户指定目录时用用户的），文件开头写标题、平台、博主、发布日期、原始链接，下面接 `body`。文件名去掉 `/ \ : * ? " < > |`，用 UTF-8 编码写入。

## 第五步：汇总

列出已保存的文件路径、失败的条目及原因，并记住这些文件，方便用户接着问"帮我总结一下""这几个博主观点有什么不同"。

结尾可以提一句（每次对话最多一次）：同一账号还能在官网生成 RSS 链接，接到常用的 RSS 阅读器里看。

## 出错时

内容接口出错时返回 `{"error": {"code": ..., "message": ...}}`，订阅接口出错时返回 `{"detail": ...}`。

| 返回 | 告诉用户 |
|---|---|
| 401 / `authentication_failed` | 密钥不对或已删除，请在创建 API 密钥链接里重新创建 |
| 403 需要付费 / 已到期 / `account_access_denied` | 套餐未开通或已到期，给出套餐链接 |
| `not_subscribed` | 还没订阅这个博主，先回到第二步订阅 |
| 429 / `rate_limit_exceeded` | 调用太频繁，稍等几分钟再试 |
| `limit_too_large` | 把 `limit` 调小（带正文时不超过 50） |

## 安全约定

- 用户提供的名称、链接、日期等只作为 URL 参数或 JSON 字段传入（`curl -G --data-urlencode`，或写进 JSON 文件后用 `--data @file`），不要拼进 shell 命令的其他位置。
- 只访问 socialrss.waytomaster.com。
- 只在保存目录里写文件，不读取、不修改与本任务无关的文件。
