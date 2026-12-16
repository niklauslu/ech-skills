# OAuth 客户端、站点配置、日志与文件

## OAuth 客户端（后台「OAuth 客户端」页）

独立应用接入平台登录（授权码 + PKCE），0.6 起平台对外提供统一 OAuth 2.1：

```
ech admin oauth list / show <ID>
ech admin oauth create --name <名称> --redirect <地址;地址2> --scopes openid,profile,org:read,apps:use \
    --type public|confidential [--first-party] [--app <应用ID>]
ech admin oauth update <ID> [--name --redirect <整组替换> --scopes <整组替换> --first-party --status active|disabled --app <应用ID|空串解除>]
ech admin oauth rotate-secret <ID>    # 机密客户端重置 secret；明文只显示一次
ech admin oauth delete <ID>
```

- 公开客户端（public）给纯前端应用（如 studio）；机密客户端（confidential）有自有后端，签发 client_secret。
- 回调地址精确匹配（协议、路径、末尾斜杠都要一致），不支持通配符。
- `--first-party` 只给自研应用勾：已登录用户静默同意；第三方必须展示授权确认页。
- 机密客户端的 secret 明文只在创建 / 重置时显示一次，库里只存哈希。

## 站点配置（后台「站点配置」页）

```
ech admin setting list
ech admin setting set <键@zh|@en=值>      # 双语言键：contact.email@zh=…；单语言键（如 contact.phone）不能带 @zh
                                          # 布尔直接 home.faq=false
ech admin content list [case|team|faq]
ech admin content add / update / remove / order
```

- 保存成功只代表数据进了库；**官网是构建时把配置打进去的，要重新构建并发布官网才对外生效**（只有开发服务器是现取）。
- 站点内容三组：客户案例 case、团队 team、常见问题 faq。

## 日志与文件

```
ech admin log list [--action <动作>] [--actor <ID>]     # 审计日志，只读
ech file upload <路径>                                  # 三步直传，输出文件 ID
ech admin files cleanup                                 # 手动触发清理（平时定时任务每天跑）
```

审计动作覆盖后台每个写操作（`user.create`、`oauth_client.update`、`ai_provider.update`、`studio_task.create` …），排查「谁改了什么」先查这里。
