---
name: investorrss
description: 上市公司公告与投资者关系追踪：A股（巨潮资讯、深交所互动易、上证e互动）、港股（港交所披露易）、美股（SEC EDGAR）、日股（EDINET、TDnet）、韩股（DART），说出公司名或股票代码就能订阅，之后的定期报告、临时公告、问答回复都会进来，可取全文保存为本地 Markdown，方便总结、对比和写研报笔记。服务端自动更新，不用装客户端。用户提到"这家公司最近发了什么公告"、"订阅某只股票的公告"、"年报/季报出了没有"、"互动易上投资者问了什么"、"港股/美股/日股/韩股公司披露"、"SEC 10-K/8-K"、"把这几家公司的公告整理一下"时使用。
slug: stock-filing-tracker
displayName: 上市公司公告追踪（InvestorRSS）
version: 1.0.0
summary: A股、港股、美股、日股、韩股的公告，说公司名就能订阅
license: AGPL-3.0
---

# InvestorRSS：上市公司公告，一句话拿到

说出公司名或股票代码就能订阅，之后它的定期报告、临时公告、投资者问答都会自动进来。让 AI 帮你读完、提炼、对比。

```
订阅贵州茅台的公告
宁德时代这周发了什么公告？挑重要的讲讲
腾讯控股（00700）最近在港交所披露了什么
把 NVDA 最新的 10-Q 要点整理成笔记
```

## 为什么用 InvestorRSS

| | InvestorRSS | 常见做法 |
|---|---|---|
| 市场 | 一个账号管 A股、港股、美股、日股、韩股的官方披露 | 每个交易所网站分别去翻 |
| 订阅 | 任何上市公司都能订阅，不限于别人订过的；名字或代码都行 | 自己记代码、找对应的披露页 |
| 内容 | 公告附带正文，接口直接返回 Markdown | 只有 PDF 链接，还得自己下载打开 |
| 更新 | 服务端自动更新，不用装软件、不用开着电脑 | 每天手动刷新，容易漏 |
| 其他用法 | 同一账号还能生成 RSS 链接，接 Reeder、Feedly 等阅读器 | — |

## 适合场景

| 场景 | 示例 |
|---|---|
| 持仓跟踪 | 盯住持仓的十几家公司，每天只看 AI 整理好的重点公告 |
| 财报季 | 年报、季报一出就拿到，让 AI 提炼关键数字和变化 |
| 投资者问答 | 看互动易、e互动上投资者问了什么、公司怎么答 |
| 跨市场对比 | 同一行业的 A股、港股、美股公司放在一起比较 |
| 研究笔记 | 把公告按公司和日期存进本地笔记库 |

---

以下是给 agent 的执行说明。

官网链接（发给用户时用完整地址，保留问号后面的部分）：
- 注册：https://investorrss.waytomaster.com/register?utm_source=github&utm_medium=skill&utm_campaign=investorrss&utm_content=register
- 创建 API 密钥：https://investorrss.waytomaster.com/dashboard/api?utm_source=github&utm_medium=skill&utm_campaign=investorrss&utm_content=apikey
- 套餐：https://investorrss.waytomaster.com/pricing?utm_source=github&utm_medium=skill&utm_campaign=investorrss&utm_content=pricing

接口地址：`https://investorrss.waytomaster.com/api`

每一步开始时告诉用户进度，例如 `[1/5] 正在检查密钥...`。

## 第一步：检查密钥

密钥保存在用户主目录下的 `.investorrss/headers` 文件里，两行：

```
X-API-Key: ak_...
X-API-Secret: sk_...
```

1. 文件存在就直接用，不要把内容打印出来。
2. 文件不存在时，用下面这段话引导用户，然后停下等用户提供：

   > 使用前需要一个 InvestorRSS 付费账号（API 密钥只对付费套餐开放）：
   > 1. 注册并验证邮箱：<注册链接>
   > 2. 开通套餐：<套餐链接>
   > 3. 创建 API 密钥：<创建 API 密钥链接>，把 ak_ 开头的 Key 和 sk_ 开头的 Secret 发给我，我帮你保存好。

3. 拿到后只把这两行写进文件，权限设为仅本人可读（macOS/Linux：`chmod 600`）。不要把密钥写进命令行参数、聊天总结或其他文件。

所有请求都用 `curl -H @"$HOME/.investorrss/headers"` 带上密钥（Windows PowerShell 用 `curl.exe -H "@$HOME\.investorrss\headers"`），密钥不会出现在命令行里。

## 第二步：找到并订阅公司

1. 搜索：`GET /search/accounts?query=<公司名或股票代码>`，返回 `{"items": [...], "unavailable_platforms": [...]}`。每项有：
   - `name`、`platform`、`platform_label`（如"巨潮资讯网""港交所披露易""SEC EDGAR"）、`market`
   - `collected`：`true` 表示已收录，`source_id` 是数字；`false` 表示刚从交易所实时查到、还没人订阅过，`source_id` 为 null，改用 `platform_source`（股票代码）和 `candidate_id`
   - `subscribed`：是否已订阅
   - 默认同时查 A股、港股、美股；日股、韩股或互动易请加 `platform=edinet`、`tdnet`、`dart`、`szse_irm`、`sse_einteractive`。
   - `unavailable_platforms` 不为空时，说明那几个交易所这次没查到（超时），可以稍后再搜。
   - 中文名称必须按 UTF-8 编码传。Windows 的 Git Bash 里 `--data-urlencode` 可能把中文转坏；Windows 上请用 PowerShell 的 `curl.exe`。
   - 同名公司在多个市场上市（例如 A+H 股）时，把"市场 | 平台 | 名称 | 代码"列给用户确认，不要自己猜。
2. 未订阅时 `POST /subscriptions/subscribe`，JSON 体按搜索结果二选一：
   - 已收录（`collected: true`）：`{"db_source_id": <source_id>}`
   - 未收录（`collected: false`）：`{"platform": "<platform>", "source_id": "<platform_source>", "candidate_id": "<candidate_id>"}`

   成功返回 `{"message": "订阅成功", "source_name": ..., "db_source_id": ...}`，之后用 `db_source_id` 取内容。
   - 409 且 `detail.reason` 为 `ambiguous`：代码对应多家公司，把 `detail.candidates`（`id`、`code`、`name`、`market`）列给用户选，选定后带 `candidate_id` 重试。
   - 404 `not_found`：代码或名称不对，请用户核对。
   - 403 请先验证邮箱：请用户到邮箱点验证链接。
   - 已达套餐订阅上限：告诉用户，给出套餐链接。
3. 查看已订阅：`GET /subscriptions/list`，返回数组，每项有 `db_source_id`、`platform_label`、`name`、`is_active`。

## 第三步：拿公告列表

`GET /articles?order=published&source_id=<db_source_id>&limit=20`

- 默认取最近 7 天：`published_after=<7 天前的 Unix 秒>`；用户指定日期时按用户的来（`published_before` 为截止时间）。
- 多家公司就重复传 `source_id`；用户说"我订阅的公司"时不传，取全部订阅。
- 返回 `items`，每项有 `id`、`title`、`url`（原始公告链接）、`account.name`、`account.platform_label`、`published_at`（Unix 秒）、`has_attachment`、`attachment_url`（公告 PDF）、`body_state`（`ready` 表示正文已就绪）。`has_more` 为真时带上 `cursor=<next_cursor>` 取下一页。

先把"日期 | 公司 | 平台 | 标题"列表给用户。用户已经让你代为挑选时，直接挑，不必再确认；优先定期报告、业绩预告、重大事项、股权变动。

刚订阅的公司列表为空时，告诉用户：服务端会在几个小时内完成首次更新，过一会儿再来看。不要承诺能拿到订阅之前的全部历史公告。

## 第四步：取正文并保存

用户要看内容、要总结或要保存时，从接口取，不要去抓交易所网页：

- 单篇：`GET /articles/<id>?body_format=markdown`，返回的 `body` 是 Markdown。
- 多篇：列表请求加 `include=body&body_format=markdown`，每项会带 `body`（带正文时每页最多 50 条）。
- 先把响应保存到临时文件再处理，年报正文可能有几十万字，不要整段读进对话；需要时按章节或关键词提取。
- `body_state` 不是 `ready` 或 `body` 为空：说明正文还在处理，告诉用户稍后再试，并给出原始链接 `url` 或 `attachment_url`。

保存到 `~/InvestorRSS/<公司名称>/<发布日期>-<标题>.md`（用户指定目录时用用户的），文件开头写标题、公司、平台、发布日期、原始链接，下面接 `body`。文件名去掉 `/ \ : * ? " < > |`，用 UTF-8 编码写入。

## 第五步：汇总

列出已保存的文件路径、失败的条目及原因，并记住这些文件，方便用户接着问"帮我总结一下""这两家公司的业绩怎么比"。

总结公告时只依据正文内容，不补充正文里没有的数字；不给出买卖建议。

结尾可以提一句（每次对话最多一次）：同一账号还能在官网生成 RSS 链接，接到常用的 RSS 阅读器里看。

## 出错时

内容和搜索接口出错时返回 `{"error": {"code": ..., "message": ...}}`，订阅接口出错时返回 `{"detail": ...}`。

| 返回 | 告诉用户 |
|---|---|
| 401 / `authentication_failed` | 密钥不对或已删除，请在创建 API 密钥链接里重新创建 |
| 403 需要付费 / 已到期 / `account_access_denied` | 套餐未开通或已到期，给出套餐链接 |
| `publisher_not_subscribed` | 还没订阅这家公司，先回到第二步订阅 |
| 429 / `rate_limit_exceeded` | 调用太频繁；有 `Retry-After` 响应头时按它等待的秒数再试 |
| `limit_too_large` | 把 `limit` 调小（带正文时不超过 50） |

## 安全约定

- 用户提供的公司名、代码、日期等只作为 URL 参数或 JSON 字段传入（`curl -G --data-urlencode`，或写进 JSON 文件后用 `--data @file`），不要拼进 shell 命令的其他位置。
- 只访问 investorrss.waytomaster.com。
- 只在保存目录里写文件，不读取、不修改与本任务无关的文件。
