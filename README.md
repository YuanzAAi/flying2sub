# flying2sub

把 FlyingBird 账号转换为 Clash Verge 可直接订阅的远程链接，由 Cloudflare Worker 在线刷新并返回 Clash YAML。

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Clash Verge](https://img.shields.io/badge/Client-Clash%20Verge-2D8CFF)](#在-clash-verge-中使用)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

适合希望把订阅更新交给 Cloudflare Worker 处理、在 Clash Verge 中长期使用同一个订阅 URL 的场景。部署完成后，本地不需要常驻服务，也不需要定期运行脚本。

## 部署前提

部署前需准备 FlyingBird 账号，以及 API、订阅服务各自的 mTLS 客户端证书和配套私钥（PEM），仅有账号密码还不够。证书材料可从对应的官方 Windows 客户端安装包中获取：免安装解包后，定位并提取程序内置的两组证书及私钥，导出为 PEM，再按[配置 mTLS 证书](#5-配置-mtls-证书)上传到自己的 Cloudflare 账号。仓库不提供证书或私钥，`wrangler.toml` 中现有的 `certificate_id` 不能跨账号复用，须替换为上传后返回的 ID；Worker 通过 Cloudflare 的出站 mTLS 绑定连接上游，无需额外服务器。

## 工作原理

```mermaid
%%{init: {"sequence": {"diagramMarginX": 8, "diagramMarginY": 8, "actorMargin": 28, "messageMargin": 14, "mirrorActors": false}}}%%
sequenceDiagram
    autonumber
    participant CV as Clash Verge
    participant W as Cloudflare Worker
    participant FB as FlyingBird 服务

    CV->>W: GET /flyingbird<br/>token=ACCESS_TOKEN
    W->>W: 校验 ACCESS_TOKEN
    W->>FB: mTLS · POST /v2/auth/token<br/>仅在无有效 JWT 缓存时登录
    FB-->>W: auth_data（缓存 JWT）
    W->>FB: mTLS · 获取订阅 token<br/>GET /v2/feed/access-token<br/>Authorization: auth_data
    FB-->>W: 订阅 token
    W->>FB: mTLS · GET /v2/feed/download<br/>access_key=订阅 token
    FB-->>W: APXS 封装 + 订阅响应头
    W->>W: 校验 APXS 头 / Ed25519 签名<br/>AES-256-GCM 解密（nonce / AAD / tag）<br/>校验 Clash YAML<br/>节点 DNS 改用公共 DoH
    W-->>CV: Clash YAML + 订阅响应头<br/>流量 / 到期 / 更新间隔
```

## 特性

- **远程订阅**：Clash Verge 按普通远程订阅添加即可。
- **在线刷新**：每次订阅更新都会由 Worker 获取最新上游数据。
- **节点解析**：输出订阅的 `dns.proxy-server-nameserver` 使用阿里、腾讯 DoH（`https://dns.alidns.com/dns-query`、`https://doh.pub/dns-query`）。
- **链接稳定**：更换上游账号时，可以保持 Clash Verge 中的订阅 URL 不变。
- **凭据隔离**：账号邮箱、密码和访问 token 使用 Cloudflare Worker secrets 保存。
- **部署轻量**：项目只包含一个 Worker 入口和 Wrangler 配置。

## 快速开始

### 1. 准备环境

需要先准备：

- 一个 Cloudflare 账号，用于部署 Worker。
- Node.js 18+。
- Wrangler 4+。
- FlyingBird 账号及 API、订阅服务对应的客户端证书和私钥（PEM）。
- 自定义域名（可选）。没有域名也可以先使用 Cloudflare 默认的 `workers.dev` 地址。

安装 Wrangler：

```bash
npm install -g wrangler
```

登录 Cloudflare：

```bash
wrangler login
```

### 2. 克隆项目

```bash
git clone https://github.com/YuanzAAi/flying2sub.git
cd flying2sub
npm ci
```

### 3. 生成访问 token

这个 token 用来保护公开订阅地址。本地副本保存在 `access-token.txt`，线上副本保存在 Cloudflare secret。

```bash
openssl rand -base64 32 | tr '+/' '-_' | tr -d '=' > access-token.txt
```

### 4. 写入 Worker secrets

下面命令中的 `FB_EMAIL`、`FB_PASSWORD`、`ACCESS_TOKEN` 是变量名，不需要替换。执行命令后，Wrangler 会提示输入对应的值。

```bash
wrangler secret put FB_EMAIL
wrangler secret put FB_PASSWORD
wrangler secret put ACCESS_TOKEN
```

依次填写：

```text
FB_EMAIL     -> FlyingBird 登录邮箱
FB_PASSWORD  -> FlyingBird 登录密码
ACCESS_TOKEN -> access-token.txt 里的内容
```

### 5. 配置 mTLS 证书

将 API 和订阅服务的客户端证书分别上传到 Cloudflare：

```bash
wrangler mtls-certificate upload --cert /path/to/api-cert.pem --key /path/to/api-key.pem --name flyingbird-api
wrangler mtls-certificate upload --cert /path/to/subscription-cert.pem --key /path/to/subscription-key.pem --name flyingbird-subscription
```

把返回的证书 ID 分别填入 `wrangler.toml` 中 `API_TLS` 和 `SUBSCRIPTION_TLS` 的 `certificate_id`。证书和私钥不要放入仓库。

### 6. 部署 Worker

```bash
wrangler deploy
```

部署成功后，Wrangler 会输出 Worker 的访问地址。如果配置了自定义域名，也会显示对应域名。

## 配置自定义域名

`wrangler.toml` 中的 `routes` 用来绑定自定义域名：

```toml
routes = [
  { pattern = "sub.example.com", custom_domain = true }
]
```

改成自己的域名后重新部署：

```bash
wrangler deploy
```

如果暂时没有域名，可以保留 `workers_dev = true`，直接使用 Wrangler 输出的 `workers.dev` 地址。

## 在 Clash Verge 中使用

添加远程订阅，URL 填：

```text
https://sub.example.com/flyingbird?token=<ACCESS_TOKEN>
```

当前部署示例：

```text
https://flyingbird.yuangod.cc.cd/flyingbird?token=<ACCESS_TOKEN>
```

默认 `workers.dev` 地址也可使用：

```text
https://flyingbird-sub.yuanzaai.workers.dev/flyingbird?token=<ACCESS_TOKEN>
```

## 更换账号但保持订阅链接不变

保持 `ACCESS_TOKEN` 不变，只更新账号 secrets：

```bash
wrangler secret put FB_EMAIL
wrangler secret put FB_PASSWORD
```

Clash Verge 中的订阅 URL 会保持不变。多个账号同时使用时，为每个账号部署独立 Worker。

## 配置说明

`wrangler.toml` 中保存非敏感运行配置：

```toml
[vars]
API_BASE = "https://fbaxapi.apiv2.a047.com/v2"
SUBSCRIPTION_BASE = "https://fbaxsub.apiv2.a047.com/v2"
```

Cloudflare Worker secrets 保存：

```text
FB_EMAIL
FB_PASSWORD
ACCESS_TOKEN
```

查看已配置的 secrets：

```bash
wrangler secret list
```

## 验证部署

健康检查：

```bash
curl https://sub.example.com/health
```

预期返回：

```json
{
  "ok": true,
  "service": "flyingbird-sub"
}
```

订阅检查：

```bash
TOKEN="$(cat access-token.txt)"
curl -L "https://sub.example.com/flyingbird?token=${TOKEN}" | head
```

返回内容应为 `text/yaml`，并包含类似字段：

```yaml
proxies:
proxy-groups:
rules:
```

Worker 会透传上游提供的 `subscription-userinfo`、`profile-update-interval` 和 `profile-web-page-url` 响应头，供 Clash 客户端显示流量和到期信息。

## 常见问题

**403 `invalid access token`**

URL 中的 token 与 Worker secret `ACCESS_TOKEN` 不一致。重新设置：

```bash
wrangler secret put ACCESS_TOKEN
```

**自定义域名访问失败**

确认 `wrangler.toml` 中的 `routes` 是你要使用的域名，然后重新部署：

```bash
wrangler deploy
```

## 文件结构

```text
.
├── worker.js              # Cloudflare Worker 入口
├── wrangler.toml          # Worker 部署配置
├── package.json           # YAML 解析依赖
├── package-lock.json      # 依赖锁文件
├── README.md
├── docs/
│   └── flyingbird-lite.md # 维护说明
└── access-token.txt       # 本地访问 token，已在 .gitignore 中排除
```

## 凭据管理

- `FB_EMAIL`、`FB_PASSWORD` 和 `ACCESS_TOKEN` 通过 Cloudflare Worker secrets 管理。
- `access-token.txt` 仅用于本地保存订阅访问 token，默认已被 `.gitignore` 排除。
- 订阅链接泄露时，重新设置 `ACCESS_TOKEN` 即可让旧链接失效。
- 建议使用独立子域名部署这个 Worker，避免和已有业务共用根域名。

## License

MIT

## 认可社区

<a href="https://linux.do"><img src="https://cdn3.ldstatic.com/original/4X/d/1/4/d146c68151340881c884d95e0da4acdf369258c6.png" alt="LINUX DO" height="32"></a>
