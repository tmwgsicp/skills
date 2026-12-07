---
name: vibe-launch
description: 把 AI 写好的项目部署到你自己的服务器：一条命令接入服务器（自动配好 SSH 免密），识别项目类型给出部署命令，git 拉取部署、健康检查、看日志、回滚，顺带配域名和 HTTPS、装 Docker、国内网络体检。完全开源免费，纯本地运行，无账号无后端，目标服务器零安装。用户提到"部署到服务器"、"上线"、"发布到 VPS"、"部署到云服务器"、"配置域名 HTTPS"、"服务器装 Docker"、"项目挂了看日志"、"回滚上一版"、"多台服务器管理"时使用。
slug: ai-auto-deploy
displayName: AI 自动化部署（vibe-launch）
version: 1.0.0
summary: 把 AI 写的项目自动部署到你的服务器，配好域名和 HTTPS
license: AGPL-3.0
---

# vibe-launch：一句"部署"，项目就上线

AI 帮你把项目写完了，上线却还卡在 SSH、密钥、Docker、反代、证书上。vibe-launch 把这些收成几条命令，agent 照着跑就能把项目部署到你自己的服务器。

```
把这个项目部署到我的服务器 1.2.3.4
部署 myapp，看看健康检查过没过
给 myapp 配上域名 app.example.com，要 HTTPS
线上挂了，看看日志，不行就回滚到上一版
```

## 为什么用 vibe-launch

| | vibe-launch | 常见做法 |
|---|---|---|
| 接入服务器 | 一条命令自动生成专用密钥、装好免密 | 手搓 ssh-keygen、配 authorized_keys |
| 服务器端 | 零安装，用 SSH 直连 | 要装 agent 或面板 |
| 拉代码 | 自动配只读 deploy key 并加到 GitHub 仓库 | 手动到 GitHub 设置里加 key |
| 域名证书 | 写"域名 → 端口"即生效，自动选 Caddy 或已有 1Panel | 手写 Nginx 配置、申请证书 |
| 出问题 | 健康检查失败自动拉日志，一条命令回滚 | SSH 上去翻日志 |
| 成本 | 100% 开源免费，清单和密钥都在本机 | 托管平台按量计费 |

## 适合场景

| 场景 | 示例 |
|---|---|
| 第一次上线 | 买了台云服务器，把 AI 写的网站部署上去并接上域名 |
| 日常发布 | 改完代码，说一句"部署"就拉新代码、重启、检查健康 |
| 多项目多服务器 | 几个项目散在几台机器上，一份清单管住 |
| 事故处理 | 看日志、在容器里跑命令、回滚 |
| 国内服务器 | 体检 Docker Hub / GitHub 能不能连，配镜像加速 |

---

以下是给 agent 的执行说明。

项目主页：https://github.com/tmwgsicp/vibe-launch?utm_source=github&utm_medium=skill&utm_campaign=vibe-launch&utm_content=repo

每一步开始时告诉用户进度，例如 `[1/5] 正在检查 vibe-launch...`。

## 第一步：检查安装

1. 运行 `vl --version`。没有这个命令时执行 `npm install -g vibe-launch`（需要 Node 18 或以上；没有 Node 时请用户先装 Node）。
2. 版本低于 0.8.0 时先 `npm install -g vibe-launch@latest`。
3. 运行 `vl ls` 看已登记的服务器和项目。清单在 `~/.vibe-launch/`，不要手改。

支持 MCP 的客户端也可以改用 MCP（工具名与下文命令一一对应，如 `deploy_project`、`get_status`）：

```json
{ "mcpServers": { "vibe-launch": { "command": "npx", "args": ["-y", "vibe-launch", "mcp"] } } }
```

## 第二步：接入服务器（每台一次）

`vl ls` 里已有目标服务器就跳过。

- 用户能提供 root 密码时：`vl server add <别名> --host <IP> --user root --password <密码>`。密码只用这一次，用于装公钥，之后免密。请用户自己在终端里运行这条命令，或让用户确认后由你运行；不要把密码写进任何文件或总结。
- 用户拿不到密码（例如只有云控制台）时：`vl server add <别名> --host <IP> --auth manual`，把它生成的命令交给用户贴进云控制台执行。
- 已能用本机 SSH 密钥登录的服务器：不带 `--password`。

接入后可以跑 `vl doctor <别名>` 体检内存和网络。新服务器没有 Docker 时 `vl docker-install <别名>`；国内服务器拉镜像失败时 `vl docker-mirror <别名>`。

## 第三步：登记项目

已登记的项目跳过，直接第四步。

1. 代码在 GitHub 上：先登记目录，再让服务器能拉代码：
   ```
   vl project add <项目> --server <别名> --dir /opt/<项目> --deploy "git pull"
   vl setup-git <项目> --repo <用户名>/<仓库>
   ```
   `setup-git` 需要 GitHub 授权：本机已登录 `gh` 时自动使用；否则请用户运行 `vl auth`，在浏览器里点一下授权。
   代码不在 git 上时，改用 `vl push <项目>` 把本地文件夹上传到服务器目录。
2. 识别项目类型：`vl suggest <别名> /opt/<项目> --name <项目> --port <端口>`，它会给出推荐的部署命令、端口和健康检查地址。
3. 用推荐结果重新登记（同名会覆盖）：
   ```
   vl project add <项目> --server <别名> --dir /opt/<项目> \
     --deploy "<suggest 给出的命令>" --containers <容器名> \
     --health http://127.0.0.1:<端口>/
   ```
   要配域名时一起加 `--proxy-domain <域名> --proxy-upstream 127.0.0.1:<端口>`。

把登记内容（服务器、目录、部署命令）念给用户确认后再部署。

## 第四步：部署并确认

1. 先 `vl deploy <项目> --dry-run` 看执行计划。
2. `vl deploy <项目>`。它会拉代码、执行部署命令、跑健康检查；失败时会带出容器日志尾部。
3. `vl status <项目>` 确认版本、容器和健康检查。
4. 配了域名的项目：每台服务器第一次先 `vl proxy setup <别名>`，再 `vl proxy apply <项目>`。域名还没指向服务器时，提醒用户在域名服务商处加一条 A 记录指向服务器 IP（用 Cloudflare 的可用 `vl dns point <域名> <别名>`）。

## 第五步：日常运维

| 用户说 | 命令 |
|---|---|
| 部署 / 发布新版本 | `vl deploy <项目>` |
| 只重启不拉代码 | `vl restart <项目>`（只重启某个容器：`--only <容器>`） |
| 看状态 | `vl status`（全部）或 `vl status <项目>` |
| 在服务器上跑命令 | `vl run <项目> "<命令>"`；进容器：`vl run <项目> --container <容器> "<命令>"` |
| 改环境变量 | `vl env <项目> set KEY=VAL --restart`（改前自动备份） |
| 回滚 | `vl rollback <项目>` |
| 看问题和建议 | `vl advise` |
| 看操作记录 | `vl log` |
| 打开可视化操作台 | `vl ui`（本机浏览器，localhost:7777） |

## 出错时

| 现象 | 处理 |
|---|---|
| SSH 连不上 | 确认 IP、端口、安全组放行 22；云服务器刚建好时等一两分钟再试 |
| `setup-git` 授权失败 | 请用户运行 `vl auth` 重新授权，或确认对仓库有管理员权限 |
| 拉镜像超时 | `vl doctor <别名>` 看网络，国内服务器 `vl docker-mirror <别名>` |
| 健康检查失败 | 读 `vl deploy` 带出的日志尾部，修好后再部署；线上急需恢复时回滚 |
| `proxy setup` 停下说 80/443 被占 | 告诉用户哪个程序占着端口，由用户决定是否停掉，不要自行停服务 |

## 安全约定

- 回滚、改环境变量、删容器、在服务器上跑会改数据的命令，先说清后果，等用户确认再执行。不要用 `-y` 跳过确认，除非用户明确要求。
- 不打印、不转述服务器密码、私钥、`.env` 内容和 GitHub 令牌。
- 只操作用户指定的服务器和项目；不要关闭防火墙、不要开放数据库公网端口。需要本地连数据库时用 `vl tunnel <别名> --service pg`。
