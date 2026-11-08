# FlyingBird Worker 维护说明

## 当前路线

```text
Clash Verge -> flyingbird.yuangod.cc.cd -> Cloudflare Worker
-> FlyingBird 登录 -> 获取订阅 token -> 远程订阅响应
-> 签名校验和解密 -> 替换节点 DNS -> Clash YAML
```

本仓库只保留 Cloudflare Worker 版本，不再保留旧的本地运行流程或中间文件。

## 线上入口

主入口：

```text
https://flyingbird.yuangod.cc.cd/flyingbird?token=<ACCESS_TOKEN>
```

备用入口：

```text
https://flyingbird-sub.yuanzaai.workers.dev/flyingbird?token=<ACCESS_TOKEN>
```

`<ACCESS_TOKEN>` 本地保存在项目根目录的 `access-token.txt`，并通过 Cloudflare secret `ACCESS_TOKEN` 在线上校验。

## Worker Secrets

Worker 需要三个 secret：

```text
FB_EMAIL
FB_PASSWORD
ACCESS_TOKEN
```

重设 secret：

```powershell
wrangler secret put FB_EMAIL
wrangler secret put FB_PASSWORD
wrangler secret put ACCESS_TOKEN
```

`FB_EMAIL`、`FB_PASSWORD`、`ACCESS_TOKEN` 是 Worker 变量名，命令中保持原样。运行命令后，再按提示输入实际邮箱、密码或访问 token。

只切换上游账号时，保持 `ACCESS_TOKEN` 不变，只更新：

```powershell
wrangler secret put FB_EMAIL
wrangler secret put FB_PASSWORD
```

这样 Clash Verge 里的订阅链接保持不变。需要多个账号同时在线时，建议使用多个 Worker 名称和多个子域名分别部署，而不是让同一个 URL 在多个账号之间切换。

## 部署

`wrangler.toml` 中的 `API_TLS` 和 `SUBSCRIPTION_TLS` 分别绑定 API、订阅服务的客户端证书。证书及私钥通过 `wrangler mtls-certificate upload` 上传，配置中只保存返回的证书 ID。

在项目根目录运行：

```powershell
npm ci
wrangler deploy
```

部署后应看到：

```text
https://flyingbird-sub.yuanzaai.workers.dev
flyingbird.yuangod.cc.cd (custom domain)
```

## 实现要点

`worker.js` 的主要流程：

1. `/health` 返回健康检查 JSON。
2. `/flyingbird?token=...` 校验 `ACCESS_TOKEN`。
3. 通过 `API_TLS`，使用 `FB_EMAIL` 和 `FB_PASSWORD` 调用 `/v2/auth/token`。
4. 使用登录返回的 `auth_data` 调用 `/v2/feed/access-token`。
5. 通过 `SUBSCRIPTION_TLS`，用返回的 token 请求 `/v2/feed/download?access_key=...`。
6. 校验 APXS 封装的版本、profile 和 purpose，以及尾部 Ed25519 签名。
7. 使用 nonce 和 AAD 执行 AES-256-GCM 解密并校验 YAML。
8. 将 `dns.proxy-server-nameserver` 替换为 `https://dns.alidns.com/dns-query` 和 `https://doh.pub/dns-query`。
9. 转发 `subscription-userinfo`、`profile-update-interval` 和 `profile-web-page-url` 响应头。

如果上游客户端更新后返回格式变化，需要同步更新 Worker 逻辑并重新部署。
