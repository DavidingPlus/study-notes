---
title: "基于 BRC 打通网页 ChatGPT 聊天和本地 Codex 工作环境"
slug: "b7387f06"
published: 2026-12-15 15:03:11
updated: 2026-12-16 19:30:00
category: "一些技巧"
draft: false
lang: zh_CN
---

## 前言

最近使用 ChatGPT 和 Codex 进行辅助开发时，我发现两者各有优势。

ChatGPT 的 Chat 模式适合讨论技术方案、分析算法、理解项目架构以及进行可视化讲解；Codex 则更适合在本地项目中执行代码修改、构建、测试等工程任务。

但 Chat 模式存在一个限制：默认无法直接读取我电脑上的项目源码。如果每次讨论都要手动复制代码或上传文件，那么在跨文件分析和反复迭代时，整个过程就会变得比较繁琐。

因此，我希望建立一套尽可能简单的工作流：**ChatGPT 负责分析与设计，Codex 负责实现与验证，两者围绕同一份本地源码展开工作。**

经过一系列技术选型，最终选择了开源项目 [Better Remote Commander](https://github.com/shahidx0x/better-remote-commander)，以下简称 BRC。

本文记录从方案探索到服务端部署、本地设备接入、ChatGPT MCP 配置以及实际使用验证的完整过程。

<!-- more -->

## 需求分析与技术选型

### 目标

我对这套方案的要求主要有以下几点：

- ChatGPT 能够主动读取、搜索和分析本地项目源码，不需要频繁手动上传文件。
- 一套服务端能够接入多台本地设备，而不是每台电脑都部署独立的 MCP Server。
- 尽可能使用免费、开源、自托管的工具，并复用现有云服务器与域名。
- 不依赖额外的文件同步或虚拟局域网，尽可能减少部署组件。
- 能够限定允许访问的项目目录，日常使用以读取和分析为主。

### 前期探索

最开始考虑使用 Filesystem MCP Server，让 ChatGPT 直接访问本地文件系统。但 ChatGPT 的远程 MCP 客户端需要能够访问 MCP 服务，本机的 localhost 地址并不能直接满足这一要求。

随后尝试使用 Cloudflare Tunnel，将本地 MCP Server 暴露到公网，并使用自有子域名完成访问。这个方案本身是可行的，我也完成了隧道与域名的连通性测试。不过，随着需求逐渐明确，我希望一套服务端能够管理多台不同的开发设备，而不是为每台设备分别维护隧道和 MCP 配置。

期间还尝试过 MCPHub，希望将多个 MCP 工具聚合到统一入口。最终考虑到部署复杂度和长期维护成本，没有将它保留在正式架构中。

真正的转折点在于：我已经有一台公网云服务器，为什么还需要额外的隧道来暴露部署在公网服务器上的服务？如果能够让本地电脑主动连接公网服务，那么本地没有公网 IP 的问题也就解决了。

### 最终选择 BRC

BRC 原生采用 Relay + Agent 架构，支持远程 MCP、OAuth 2.0、设备配对、多设备管理以及项目文件和终端相关工具。它采用 MIT 开源协议。

将 Relay 部署在公网服务器，每台需要接入的电脑只运行一个 Agent，ChatGPT 则始终连接同一个 MCP 地址。这与我的需求非常契合。

| 组件 | 最终方案 |
| --- | --- |
| Cloudflare DNS | 保留，用于域名解析 |
| Cloudflare Tunnel / cloudflared | 不再作为正式链路的一部分 |
| MCPHub | 不使用 |
| FRP / Tailscale | 不需要 |
| Docker Compose | 用于部署 Relay |
| 1Panel / OpenResty | 用于 HTTPS 反向代理 |
| BRC Relay | 统一的远程 MCP 服务端 |
| BRC Agent | 本地设备接入及工具执行 |

## 整体架构

### 网络拓扑

```mermaid
flowchart TD
    Chat["ChatGPT Chat / MCP Client"]
    DNS["Cloudflare DNS：mcp.davidingplus.cn"]
    subgraph VPS["公网 Linux 云服务器"]
        Proxy["1Panel / OpenResty :443"]
        Relay["BRC Relay / Docker :3000"]
        Data[("持久化数据")]
        Proxy -->|127.0.0.1:8765| Relay
        Relay --- Data
    end
    subgraph Desktop["寝室台式电脑 · Windows"]
        Agent["BRC Agent"]
        Workspace["D:\\Workspace"]
        Agent --> Workspace
    end
    Future["其他开发设备 / Agent"]
    Chat -->|HTTPS / MCP / OAuth| Proxy
    DNS -.域名解析.-> Proxy
    Agent -->|主动建立 WSS 长连接| Proxy
    Future -.后续扩展.-> Proxy
```

网络链路可以概括为：ChatGPT 通过 HTTPS 访问服务器上的 MCP 接口；本地 Agent 主动与同一个公网域名建立 WebSocket 连接；Relay 在两者之间进行工具请求的路由和结果转发。

Cloudflare DNS 负责解析域名，而不是必经的数据转发节点。若启用 Cloudflare 的代理功能，数据才会额外经过其代理网络；本文不依赖 Cloudflare Tunnel。

| 组件 | 主要职责 |
| --- | --- |
| ChatGPT | MCP Client，理解用户需求并发起工具调用 |
| OpenResty | TLS 终止、HTTP 与 WebSocket 反向代理 |
| BRC Relay | 认证、设备管理、工具请求路由和审计 |
| BRC Agent | 在目标设备上执行文件搜索、读取等操作 |
| Workspace | 本地项目源码目录 |

这套架构的优势是 Relay 只需要部署一次，以后增加设备时，只需要安装 Agent 并完成配对。本地电脑无需公网 IP，也无需开放入站端口。

### 工具调用流程

```mermaid
sequenceDiagram
    participant C as ChatGPT
    participant R as BRC Relay
    participant A as BRC Agent
    participant F as 本地项目
    Note over A,R: Agent 已主动建立连接
    C->>R: MCP 工具请求（设备 ID、路径、操作）
    R->>A: 转发工具请求
    A->>F: 搜索或读取源码
    F-->>A: 文件内容
    A-->>R: 工具执行结果
    R-->>C: MCP Tool Result
    Note over C: 根据返回内容分析项目并回答
```

ChatGPT 不会直接挂载本地磁盘，也不需要预先同步整个项目。它根据当前问题按需调用工具，取得相关源码后再进行分析。

## 服务端部署

### 环境准备

本次部署复用了现有的 Linux 云服务器及 1Panel 环境。

| 项目 | 配置 |
| --- | --- |
| 容器运行时 | Docker |
| 容器编排 | Docker Compose |
| 反向代理 | 1Panel / OpenResty |
| 域名 | `mcp.davidingplus.cn` |
| DNS | Cloudflare |
| 宿主机 Relay 端口 | `127.0.0.1:8765` |
| 容器 Relay 端口 | `3000` |

下文使用我的实际域名与路径作为示例，其他读者部署时替换为自己的值即可。

### 创建部署目录

```bash
mkdir -p /root/DavidingPlus/better-remote-commander
cd /root/DavidingPlus/better-remote-commander
mkdir -p data
```

目录组织如下：

```text
better-remote-commander/
├── docker-compose.yml
├── .env
└── data/
```

其中 `.env` 用于保存环境变量，`data/` 用于持久化 Relay 数据。

### Docker 镜像

官方 Relay 镜像：

```text
ghcr.io/shahidx0x/better-remote-commander/relay
```

我实际部署时使用的是自己的阿里云容器镜像仓库：

```text
crpi-96fmgk5153fcd5gd.cn-chengdu.personal.cr.aliyuncs.com/images-davidingplus/relay:latest
```

其他读者可直接使用官方镜像，无需依赖我的镜像仓库。若自建镜像仓库需要认证，应先执行对应的 `docker login`。长期部署建议选择经过验证的固定版本或镜像 digest，避免 `latest` 自动引入不兼容升级。

### Docker Compose

创建 `docker-compose.yml`：

```yaml
services:
  relay:
    image: crpi-96fmgk5153fcd5gd.cn-chengdu.personal.cr.aliyuncs.com/images-davidingplus/relay:latest
    container_name: better-remote-commander
    user: "0:0"
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "127.0.0.1:8765:3000"
    volumes:
      - ./data:/data

networks:
  default:
    name: better-remote-commander
    driver: bridge
```

这份配置根据部署记录重建，容器名、重启策略和网络名等可按实际环境调整，并不是从生产服务器直接导出的配置。

其中最重要的是端口映射：

```yaml
ports:
  - "127.0.0.1:8765:3000"
```

这样 Relay 不会直接通过宿主机的公网地址暴露 8765 端口，而是统一由 OpenResty 提供 HTTPS 入口。

本次部署采用了 `user: "0:0"`。这不意味着 Relay 必须使用 root；如果使用默认用户能够正常访问持久化目录，应优先采用更低权限的运行方式，并按镜像要求设置数据目录权限。

### 环境变量

按照官方 [.env.example](https://github.com/shahidx0x/better-remote-commander/blob/main/.env.example) 创建 `.env`：

```dotenv
PUBLIC_URL=https://mcp.davidingplus.cn
TRUST_PROXY=true

BRC_ADMIN_USER=admin
BRC_ADMIN_PASSWORD=your-strong-password
BRC_SESSION_SECRET=your-random-session-secret

LOG_LEVEL=info
```

| 变量 | 说明 |
| --- | --- |
| `PUBLIC_URL` | 外部 HTTPS 地址，用于 OAuth issuer 和重定向校验，不带末尾斜杠 |
| `TRUST_PROXY` | 在可信的反向代理后运行时启用 |
| `BRC_ADMIN_USER` | 管理员用户名 |
| `BRC_ADMIN_PASSWORD` | 管理员密码 |
| `BRC_SESSION_SECRET` | 会话签名密钥 |
| `LOG_LEVEL` | 日志级别 |

可以使用 OpenSSL 生成随机密钥：

```bash
openssl rand -hex 32
```

将生成的结果填入 `BRC_SESSION_SECRET`，同时设置高强度管理员密码，并限制配置文件权限：

```bash
chmod 600 .env
```

不要将实际密码、会话密钥、设备令牌或 OAuth 凭据提交到 Git 仓库。本文中的值均为示例占位符。

### 启动与验证

```bash
docker compose pull
docker compose up -d
docker compose ps
```

查看日志：

```bash
docker compose logs -f relay
```

在云服务器本地验证健康检查接口：

```bash
curl -fsS http://127.0.0.1:8765/health
```

输出如下：

![image-20261215151002472](https://cdn.davidingplus.cn/images/2026/12/15/image-20261215151002472.png)

当容器正常运行且健康检查成功后，便可以开始配置公网入口。

## 配置公网访问

### Cloudflare DNS

在 Cloudflare 控制台中创建一条 DNS 记录（其他 DNS 代理同理配置）：

| 配置项 | 值 |
| --- | --- |
| Type | A |
| Name | `mcp` |
| IPv4 address | 云服务器公网 IPv4 |
| TTL | Auto |

如果只需要 DNS 解析，可以选择 DNS only。若启用代理模式，则需要确保 Cloudflare 的 TLS 模式、WebSocket 支持及源站证书配置正确；不应采用会导致源站明文访问的 Flexible 模式。

这里不再需要创建 Cloudflare Tunnel，也不需要运行 `cloudflared`。

### 1Panel 反向代理

在 1Panel 的网站管理中创建反向代理网站，使用以下参数：

| 配置项 | 值 |
| --- | --- |
| 主域名 | `mcp.davidingplus.cn` |
| 代理目标 | `http://127.0.0.1:8765` |
| HTTPS | 开启，配置有效证书 |
| WebSocket | 开启 |
| 代理缓存 | 关闭 |
| 响应缓冲 | 关闭 |

确保服务器安全组和防火墙允许必要的 HTTP/HTTPS 访问，不要额外向公网开放 8765 端口。

OpenResty 必须正确转发 WebSocket Upgrade 请求，同时允许 MCP 长连接或流式响应。以下是通用 Nginx 配置示例，并非 1Panel 当前运行配置的逐字导出。若 1Panel 已生成等效设置，不需要重复添加。

在 `http` 上下文中声明：

```nginx
map $http_upgrade $brc_connection_upgrade {
    default upgrade;
    ''      close;
}
```

在对应 HTTPS 虚拟主机的代理 `location` 中配置：

```nginx
location / {
    proxy_pass http://127.0.0.1:8765;
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $brc_connection_upgrade;

    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

注意 `map` 不能放在 `server` 或 `location` 内部。如果使用容器化的 OpenResty 且不共享宿主机网络，`127.0.0.1` 可能指向 OpenResty 自己的容器；此时应根据 1Panel 的网络模式调整 upstream，并继续避免公开 Relay 端口。

### 验证公网接口

```bash
curl -fsS https://mcp.davidingplus.cn/health
```

输出如下：

![image-20261215151232963](https://cdn.davidingplus.cn/images/2026/12/15/image-20261215151232963.png)

随后打开管理后台：

```text
https://mcp.davidingplus.cn/admin
```

输入账号密码登录后，界面类似如下：

![image-20261215151342619](https://cdn.davidingplus.cn/images/2026/12/15/image-20261215151342619.png)

使用之前设置的管理员账户登录。管理后台可以查看配对设备、在线状态及工具调用审计记录。

至此，Relay 已经具备公网 HTTPS 入口。下一步就是让本地设备主动接入。

## 本地 Windows 设备接入

### 安装 Agent

根据官方文档，BRC 需要 Node.js 22.13 或更高版本。

我现在在 Windows 上使用 Scoop 安装 NVM for Windows，再通过 NVM 管理 Node.js，而不是直接通过 Scoop 安装某个固定版本的 Node.js。这样可以按项目需要切换 Node.js 版本。

如果尚未安装 NVM，可以参考如下命令（已有环境不需要重复安装）：

```powershell
scoop install nvm
nvm install 22.24.0
nvm use 22.24.0
```

确认 Node.js 和 npm 可用后，再全局安装 BRC Agent：

```powershell
node --version
npm --version
nvm default
npm install -g brc-agent
npm ls -g brc-agent --depth=0
```

我目前实际查询到的版本和安装位置如下：

```text
Node.js: v22.24.0
npm: 10.9.9
D:\Scoop\persist\nvm\nodejs\v22.24.0
`-- brc-agent@2.0.18
```

通过 NVM 切换 Node.js 版本后，全局 npm 包及命令的可用性可能随版本变化。如果找不到 `brc-agent`，先检查 `node --version`、`npm config get prefix` 和 `npm ls -g brc-agent --depth=0`，必要时在当前 Node.js 版本下重新安装。

另外，我使用的 NVM for Windows Community Edition v2.0.1 在 Scoop 安装路径下会提示 `NVM4101`：该路径不属于其官方支持的默认安装布局。当前 Node.js 和 Agent 可以正常使用，但这不代表该布局受到官方支持；新安装时可参考 [NVM for Windows 文档](https://docs.nvm-windows.com) 选择受支持的安装方式。

若希望复现 BRC 版本，可使用 `npm install -g brc-agent@2.0.18`，同时确保 Relay 版本兼容。后续升级时应关注官方版本说明。

### 启动 Agent

我希望 ChatGPT 只接触本地的开发项目目录，因此采用如下命令：

```powershell
$RelayUrl = "https://mcp.davidingplus.cn"
$DeviceName = "寝室台式电脑"
$AllowedDir = "D:\Workspace"

brc-agent --relay $RelayUrl --name $DeviceName --allow-dir $AllowedDir --no-plugins
```

如果 PowerShell 对 npm 生成的 `.ps1` 启动脚本有限制，可以显式使用 `brc-agent.cmd`。

| 参数 | 作用 |
| --- | --- |
| `--relay` | 指定公网 Relay 基础地址，不附加 `/mcp` |
| `--name` | 设置便于辨识的设备名称 |
| `--allow-dir` | 指定允许访问的目录 |
| `--no-plugins` | 禁用额外 Agent 插件 |

BRC 原本可以加载浏览器自动化、桌面控制及其他扩展插件，但我当前的需求只是项目源码分析，因此不需要这些附加能力。

需要注意，设备显示名称与 Agent 的启动名称可能受到既有配对记录影响，应以管理后台实际显示的设备名称为准。

### 设备配对

第一次启动时，Agent 会提供配对码并引导打开设备验证页面：

```text
https://mcp.davidingplus.cn/device/verify
```

```mermaid
sequenceDiagram
    participant A as 本地 Agent
    participant R as Relay
    participant B as 浏览器
    A->>R: 请求设备配对
    R-->>A: 返回配对码
    B->>R: 管理员登录并批准配对
    R-->>A: 配对成功
    A->>R: 建立 WebSocket 连接
    Note over A,R: 设备在线，可接收工具调用
```

批准配对后，返回 `/admin` 页面确认设备在线。本次实际测试已经完成 Windows 设备配对。

Agent 进程需要保持运行，电脑也必须处于可联网状态。如果电脑关机、休眠或 Agent 退出，则 ChatGPT 无法继续访问这台设备。

### 集成到 Windows Terminal

为了方便日常启动，我希望直接在 Windows Terminal 中创建一个 Profile，而不是额外维护 PowerShell 脚本。

一般都是通过界面添加，输入命令：

```powershell
powershell.exe -Command "$RelayUrl = 'https://mcp.davidingplus.cn'; $DeviceName = '寝室台式电脑'; $AllowedDir = 'D:\Workspace'; brc-agent --relay $RelayUrl --name $DeviceName --allow-dir $AllowedDir --no-plugins"
```

类似如下：

![image-20261216192431434](https://cdn.davidingplus.cn/images/2026/12/16/image-20261216192431434.png)

如需独立的 Profile GUID，可通过 PowerShell 执行 `[guid]::NewGuid()` 生成，再添加 `guid` 字段。这里直接在 Terminal 配置中保存启动命令，不需要额外脚本文件。

## 本地 Linux / WSL Ubuntu 设备接入

除了 Windows 原生环境，我还在同一台寝室台式电脑的 WSL Ubuntu 中维护 Linux 开发项目。Windows 和 WSL 虽然运行在同一台物理电脑上，但对于 BRC 来说，可以分别注册成两个独立的 Agent 设备，使用各自的文件系统路径和 shell。

### 安装与启动 Agent

在 WSL Ubuntu 的终端中执行以下命令，首先确保 Linux 环境自身已经安装兼容版本的 Node.js 和 npm，不依赖 Windows 侧的全局 npm 包：

```bash
node --version
npm --version
npm install -g brc-agent
npm ls -g brc-agent --depth=0
```

启动命令与 Windows 版本基本一致，只需改成 Bash 变量语法以及 Linux 路径。以我的 WSL 环境为例，可以将其封装到 brc-agent.sh 中：

```bash
RelayUrl="https://mcp.davidingplus.cn"
DeviceName="寝室台式电脑 Wsl Ubuntu"
AllowedDir="/home/lzx0626/DavidingPlus"

brc-agent --relay "$RelayUrl" --name "$DeviceName" --allow-dir "$AllowedDir" --no-plugins
```

这里不需要附加 `/mcp`，也不需要 `.cmd` 后缀。首次启动时按照 Agent 的提示在浏览器中完成配对，已经配对的设备正常启动后即可重新连接。以上命令按实际设备名和项目目录整理，Linux 侧的 Node.js 与 Agent 安装版本不在此处假定为与 Windows 相同。

### Windows 与 WSL 独立接入

```mermaid
flowchart TD
    Chat["ChatGPT / MCP Client"] --> Relay["BRC Relay"]
    subgraph PC["寝室台式电脑"]
        Win["Windows Agent"] --> WinDir["D:\\Workspace"]
        WSL["WSL Ubuntu Agent"] --> LinuxDir["/home/lzx0626/DavidingPlus"]
    end
    Win -->|WSS| Relay
    WSL -->|WSS| Relay
```

| Agent 设备名称 | 运行环境 | 允许访问的项目目录 |
| --- | --- | --- |
| 寝室台式电脑 | Windows | `D:\Workspace` |
| 寝室台式电脑 Wsl Ubuntu | Linux / WSL Ubuntu | `/home/lzx0626/DavidingPlus` |

这样，ChatGPT 不必通过 Windows 路径间接访问 WSL 文件系统，而是直接将工具请求发送给运行在 WSL 内的 Agent。两端的在线状态分别由各自 Agent 进程决定。

### 实际读取验证

我已经在 ChatGPT 中成功执行过以下请求：

> 用 BRC 读取一下寝室台式电脑 Wsl Ubuntu 上 `/home/lzx0626/DavidingPlus` 的一级目录，不要修改任何文件。

对应的 Linux 只读查询命令为：

```bash
cd /home/lzx0626/DavidingPlus
find . -mindepth 1 -maxdepth 1 -type d -printf '%f\n'
```

此前实际查询返回了 13 个一级目录，没有修改任何文件。需要注意，WSL Agent 必须保持运行，关闭发行版或结束 Agent 进程后，对应设备会变为离线；Windows Agent 可以继续独立工作。

### 集成到 Windows Terminal

同理，输入命令，这里我把 brc-agent.sh 脚本放在了 ~/ 目录下，按照具体位置修改。

```shell
C:\Windows\system32\wsl.exe -d Ubuntu -- exec $SHELL -ic 'source ~/brc-agent.sh'
```

类似如下：

![image-20261216192554717](https://cdn.davidingplus.cn/images/2026/12/16/image-20261216192554717.png)

## ChatGPT MCP 应用配置

### 创建自定义应用

在支持自定义远程 MCP 应用的 ChatGPT 账户中，打开设置中的 Apps（应用）相关页面，启用开发者模式，并创建自定义应用。

不同套餐、账户和界面版本的入口可能有所不同，实际以自己的账户界面为准。

界面类似如下：

<img src="https://cdn.davidingplus.cn/images/2026/12/15/image-20261215151821231.png" alt="image-20261215151821231" style="zoom:67%;" />

填入以下配置：

| 配置项 | 内容 |
| --- | --- |
| Name | Better Remote Commander |
| Description | 访问本地开发设备上的项目文件，支持源码搜索、读取与项目结构分析。 |
| MCP Server URL | `https://mcp.davidingplus.cn/mcp` |
| Authentication | OAuth |

BRC 支持 OAuth 2.0 动态客户端注册及 PKCE。根据页面提示完成登录及授权即可，不需要把实际管理员密码写进应用描述或提示词。

容易混淆的几个地址如下：

| 使用者 | URL |
| --- | --- |
| BRC Agent | `https://mcp.davidingplus.cn` |
| ChatGPT MCP Client | `https://mcp.davidingplus.cn/mcp` |
| 管理后台 | `https://mcp.davidingplus.cn/admin` |
| 设备配对 | `https://mcp.davidingplus.cn/device/verify` |
| 健康检查 | `https://mcp.davidingplus.cn/health` |

### BRC 工具能力

BRC 2.0.18 的完整访问连接在兼容设备在线时可以暴露以下主要工具，具体以 ChatGPT 实际发现的工具及当前授权为准。

| 工具 | 用途 |
| --- | --- |
| `list_devices` | 查询设备列表及在线状态 |
| `project_context` | 获取项目概况及相关配置 |
| `search` | 搜索文件、文本或符号 |
| `read_files` | 按文件或行范围读取源码 |
| `git` | Git 仓库及变更信息 |
| `run_command` | 执行终端命令 |
| `edit_files` | 编辑文件 |
| `jobs` | 管理长时间运行的任务 |
| `checks` | 管理项目检查 |
| `worktrees` | 管理 Git Worktree |

在我的工作流中，最重要的是前四个工具。ChatGPT 的主要任务是获取上下文、分析项目和讨论设计，而不是替代 Codex 执行代码修改。

## 实际使用与验证

### 查询已接入设备

在 ChatGPT 对话中选择 Better Remote Commander 应用，然后输入：

> 请使用 BRC 查询当前已连接的设备列表及其在线状态。

此前已经成功获取在线的 Windows 设备。首次配对名称为 `DavidingPlus`，后续启动命令中使用了更直观的“寝室台式电脑”。现在也已配对独立的“寝室台式电脑 Wsl Ubuntu”设备，查询时应以设备列表中的名称、设备 ID 和实际在线状态为准。

### 读取本地目录

输入：

> 请使用 BRC 查询 D:\Workspace 下的一级目录，不要修改任何文件。

此前通过 BRC 已成功查询本地 Workspace 的一级目录。其中包括 `algorithm`、`blog` 和 `mleague-assistant` 等项目。

等价的本地只读 PowerShell 命令为：

```powershell
Get-ChildItem -LiteralPath 'D:\Workspace' -Directory -Force |
    Sort-Object Name |
    Select-Object -ExpandProperty Name
```

之后也针对 `D:\Workspace\algorithm`、`D:\Workspace\blog` 等目录进行了查询尝试。

### 分析完整项目

在目录访问成功后，就可以进一步提出源码分析需求。例如：

> 请使用 BRC 阅读 D:\Workspace\blog 项目的源码，分析项目目录结构及整体架构。仅执行读取和搜索操作。

合理的工具使用顺序如下：

```mermaid
flowchart TD
    A["用户提出项目分析需求"] --> B["list_devices：确定设备"]
    B --> C["project_context：了解项目"]
    C --> D["search：定位关键模块"]
    D --> E["read_files：读取具体实现"]
    E --> F["ChatGPT：分析结构与架构"]
    E -.需要更多上下文.-> D
```

此前已经通过 BRC 成功对本地 blog 项目进行源码及结构分析。这是整个搭建过程中最关键的一步，因为它证明 ChatGPT 可以获取真实的项目上下文，而不只是知道本地有哪些文件。

对于算法学习，也可以使用类似的提示词：

> 请读取寝室台式电脑上 algorithm 项目中的跳跃游戏这道题，结合我的代码分析具体算法思路，并通过图解说明，不要修改任何文件。

这是一个预期使用场景，并不意味着该题的读取已经在所有 ChatGPT 会话中验证成功。

## ChatGPT 与 Codex 协同开发

BRC 的价值不仅是让 ChatGPT 能够访问本地文件，更重要的是让 ChatGPT 与 Codex 在不同的职责下围绕同一个项目开展工作。

```mermaid
flowchart LR
    User["开发者"] --> Chat["ChatGPT：讨论与设计"]
    Chat -->|生成实施提示词| Codex["Codex：实现与测试"]
    Codex -->|修改代码| Project["本地项目"]
    Project -->|BRC 按需读取| Chat
```

例如，我希望给现有博客新增某项功能时，可以先让 ChatGPT 通过 BRC 了解现有架构，讨论设计方案、代码复用与边界情况。方案确定后，再让 ChatGPT 生成一份适合 Codex 的实施提示词，由 Codex 完成具体修改和测试。

待 Codex 实现完成，ChatGPT 又可以通过 BRC 读取当前源码，结合之前的方案判断实现是否符合预期。

整个过程中，源码始终以本地项目作为工作源，不需要建立第二份文件同步副本。ChatGPT 获取的是按需发送的工具结果，而非一个永久挂载的本地磁盘。

### 避免 Codex 通过 BRC 访问本地文件

在实际使用中，我发现了一个容易被忽略的问题：网页 ChatGPT 需要通过 BRC 访问本地源码，但本地运行的 Codex 本身已经可以通过原生文件系统和终端工具读取项目。如果 Codex 同时能够调用 BRC MCP，它有时仍会选择 BRC 来访问当前本来就可以直接读取的文件。

这会导致一次本来可以在本机完成的操作，经由公网 Relay 再回到本机 Agent，增加网络延迟、工具调用开销以及对 Agent 在线状态的依赖。更重要的是，这不符合我给 ChatGPT 与 Codex 划分的职责。

```mermaid
flowchart TD
    Chat["网页 ChatGPT"] -->|远程 MCP| Relay["公网 BRC Relay"]
    Relay --> Agent["本地 BRC Agent"]
    Agent --> Project["本地项目源码"]
    Codex["本地 Codex"] -->|原生文件系统 / Shell| Project
    Codex -.不应默认绕行.-> Relay
```

我的解决办法是在 Codex 的全局 `AGENTS.md` 中明确工具选择原则，而不是在每个项目的 `AGENTS.md` 里重复写同样的规则，也不需要直接禁用 BRC 应用。

### 配置全局 AGENTS.md

默认情况下，Codex 的全局指令文件位于 `~/.codex/AGENTS.md`（如果设置了 `CODEX_HOME`，则使用对应目录）。在 Windows PowerShell 中通常对应：

```text
%USERPROFILE%\.codex\AGENTS.md
```

在 Linux / WSL Ubuntu 中通常对应：

```text
~/.codex/AGENTS.md
```

Windows 和 WSL 的用户目录相互独立。如果两边都运行 Codex，需要分别检查各自的全局指令文件。在已有文件中追加规则即可，不要覆盖已有的 RTK、CodeGraph 或其他全局配置。

下面是我在 Windows 全局 `AGENTS.md` 中实际采用的规则：

```markdown
## Local Filesystem Access

- Always use native filesystem and shell tools for files and directories accessible from the current execution environment.
- Do not use Better Remote Commander (BRC) or other remote filesystem MCP tools to access locally accessible files.
- Use BRC only when the user explicitly requests it or explicitly requests access to a remote device that cannot be accessed locally.
- If local filesystem access fails, report the reason instead of automatically falling back to BRC.
```

这几条规则的含义如下：

| 场景 | 工具选择 |
| --- | --- |
| Codex 访问当前执行环境可直接访问的项目 | 原生文件系统和 Shell |
| 用户明确要求使用 BRC | 使用 BRC |
| 用户明确要求访问当前环境无法直接访问的远程设备 | 使用 BRC |
| 原生文件系统访问失败 | 报告原因，不自动回退到 BRC |

修改后开启新的 Codex 会话，使其重新加载全局指令。可以让 Codex 查询当前项目的一级目录，并检查工具调用记录：正常情况下应直接使用本地文件系统或终端，而不是先调用 BRC 查询设备再访问当前项目。

这种方式属于行为指令，不是 MCP 工具权限隔离；如果需要强制禁止 Codex 调用 BRC，仍需在相应客户端关闭该 MCP 工具或限制其权限。这里保留 BRC 的目的是在明确需要远程设备时仍可使用。

## 安全性与权限控制

BRC 支持文件编辑和终端执行，因此不能只将它视为一个普通的只读文件浏览器。以下几点尤其重要：

- 网络：使用 HTTPS，Relay 端口仅绑定回环地址，Agent 不开放入站端口。
- 认证：使用高强度管理员密码和随机会话密钥，通过 OAuth 认证和设备配对管理访问。
- 文件：通过 `--allow-dir` 缩小常规路径工具的访问范围，不开放整个磁盘。
- 插件：通过 `--no-plugins` 禁用不需要的额外能力。
- 审计：定期检查 Relay 的审计记录，暂停或移除不再使用的设备及授权客户端。

**特别注意：`--allow-dir` 不是操作系统级沙箱，`--no-plugins` 也不是只读模式。** 终端命令可能具有启动 Agent 的操作系统账户权限，仅在提示词中写“不要修改文件”不能形成可靠的技术隔离。

如果只需要源码阅读，应优先使用 BRC 所支持的只读访问方式（官方文档提到 read-only private links），并检查该方式能否用于当前 ChatGPT 客户端；本次没有验证这种只读授权方式。也可以通过低权限操作系统账户、文件 ACL 和工具权限限制进一步降低风险。

对于不希望被 AI 读取的 `.env`、私钥、生产配置、个人文件或公司敏感源码，应从可访问范围和系统权限层面进行隔离。

另外，自托管 Relay 并不意味着整个 AI 系统完全本地化。被读取的源码仍可能作为 MCP 工具结果发送给 ChatGPT，因此必须考虑源码保密要求及服务的数据处理规则。

## 常见问题与后续扩展

### ChatGPT 只显示 list_devices

此前某些会话出现过只暴露 `list_devices`、无法调用其他项目工具的现象。尚未确定唯一根因，可按以下顺序排查：

1. 确认 Agent 当前在线，并与 Relay 完成配对。
2. 检查 Relay 和 Agent 的版本是否兼容。官方 2.0.18 升级说明要求从 2.0.17 或更早版本升级时同步升级两端。
3. 确认 OAuth 授权范围及应用工具发现结果。
4. 在 ChatGPT 中刷新或重新连接应用，检查是否可以发现完整工具列表。
5. 查看 Relay 日志及 Agent 日志，判断请求是否到达目标设备。

如果当前仅暴露设备查询能力，就不能声称当前会话已经具备源码读取权限。应以实际工具调用结果为准。

### Agent 无法连接 Relay

先检查公网健康接口：

```powershell
curl.exe -I https://mcp.davidingplus.cn/health
```

如果使用 `-I` 得到异常状态，可进一步使用普通 GET 请求检查（部分服务未实现 HEAD）：

```powershell
curl.exe https://mcp.davidingplus.cn/health
```

再检查域名解析、证书、代理目标、WebSocket Upgrade、设备配对以及 Agent 日志。HTTPS 健康接口正常并不一定代表 WebSocket 正常，因此仍需在管理后台确认设备在线。

### 增加新的开发设备

后续接入其他 Windows、macOS 或 Linux 设备，不需要重新部署 Relay 或创建新的 ChatGPT 应用。

只需安装兼容版本的 Agent，指定相同的 Relay 地址、不同的设备名称以及各自的项目目录，并完成配对。

例如，Linux 或 macOS 设备可以使用如下命令（路径与名称按需替换）：

```bash
npm install -g brc-agent
brc-agent --relay https://mcp.davidingplus.cn \
  --name "开发笔记本" \
  --allow-dir "$HOME/Workspace" \
  --no-plugins
```

ChatGPT 可以通过设备列表确定设备 ID，然后将工具请求发送到目标设备。

```mermaid
flowchart TD
    Chat["ChatGPT / 一个 MCP 应用"] --> Relay["BRC Relay / 一个公网入口"]
    Desktop["寝室台式电脑"] --> Relay
    Laptop["个人笔记本 · 后续接入"] -.-> Relay
    WSL["寝室台式电脑 Wsl Ubuntu"] --> Relay
    Linux["其他 Linux 开发机 · 后续接入"] -.-> Relay
```

官方还提供 `--install-service` 等启动方式，是否设置自动启动可根据需要决定。本次实际采用的是手动启动 Agent，并计划集成至 Windows Terminal。

## 总结

本次搭建最终只需要一个公网 Relay 服务和各设备上的 Agent。服务端复用了现有云服务器、域名及 1Panel，不需要额外采购服务器或订阅远程 MCP 服务。BRC 和 Agent 本身是开源软件，但 ChatGPT 自定义 MCP 的可用性仍取决于账户能力，域名和服务器也存在原有成本。

相比前期尝试的 Cloudflare Tunnel 和 MCPHub，最终方案更贴合我的实际需求：单一公网域名、单一 ChatGPT 应用、可接入多台设备，且本地不需要额外配置公网访问。

目前已经验证了 Windows Agent 配对、设备查询、本地目录读取、本地 blog 项目的源码分析，以及独立的 WSL Ubuntu Agent 接入和一级目录读取。另外，我在 Codex 全局 `AGENTS.md` 中明确了本地优先、BRC 按需使用的规则，避免不必要的远程工具绕行。严格只读授权、其他设备接入、不同版本的长期兼容性，以及规则在不同 Codex 会话中的执行情况，仍应以实际测试为准。

最终，我想实现的并不是让 ChatGPT 取代 Codex，而是让它们各司其职：

**ChatGPT 负责理解与设计，Codex 负责实现与验证，BRC 负责打通 ChatGPT 与本地项目之间的上下文。**

## 参考资料

- [Better Remote Commander 官方仓库](https://github.com/shahidx0x/better-remote-commander)
- [BRC 环境变量示例](https://github.com/shahidx0x/better-remote-commander/blob/main/.env.example)
- [BRC 官方 Docker Compose 配置](https://github.com/shahidx0x/better-remote-commander/blob/main/docker-compose.yml)
- [BRC 安全说明](https://github.com/shahidx0x/better-remote-commander/blob/main/SECURITY.md)
- [BRC Releases](https://github.com/shahidx0x/better-remote-commander/releases)
- [brc-agent npm 包](https://www.npmjs.com/package/brc-agent)
- [NVM for Windows 文档](https://docs.nvm-windows.com)
- [Codex AGENTS.md 指南](https://developers.openai.com/codex/guides/agents-md)

