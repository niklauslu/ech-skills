# 运行方式、凭据、代授权、e2e 与踩坑（仓库内部）

## 运行方式

开发期直接跑源码（无需构建）：

```sh
pnpm --filter @ech/cli dev <命令…>
# 或者构建后：
pnpm --filter @ech/cli build && node apps/cli/dist/index.mjs <命令…>
```

本机全局 `ech`（~/bin/ech shim）指向 apps/cli/dist——**改 CLI 源码后必须重建 dist，否则新命令打 help**。

## 环境与凭据

- 环境配置存在 `$ECH_CONFIG_DIR/config.json`（默认 `~/.ech/`），权限 0600。指向本地接口：

```sh
export ECH_CONFIG_DIR=/tmp/ech-cli-test
cat > $ECH_CONFIG_DIR/config.json <<'JSON'
{"current":"local","envs":{"local":{"apiUrl":"http://localhost:27801"}}}
JSON
```

- 双凭据槽：`credentials`（客户）与 `adminCredentials`（管理员），见 SKILL.md。
- 改密后旧会话与 CLI 凭据全部作废（sessionVersion +1）；CLI 下次命令会自动用 refresh token 换新，refresh 失败就重新 `ech auth login`。
- CLI 子命令名与后台页面词汇一致（`whoami` 不是 `me`）。

## 代授权（脚本里给 CLI 登录，不开浏览器）

```sh
# 1. 起 login 并取授权码
ech auth login > /tmp/login.txt 2>&1 &
CODE=$(grep -oE '[A-Z0-9-]{6,}' /tmp/login.txt | head -1)
# 2. 用一个已登录会话的 Cookie 批准它（前后台站点要对上：客户码用前台 Cookie，管理员码用后台 Cookie）
curl -s -b /tmp/cookies.jar -H 'content-type: application/json' \
  -d "{\"userCode\":\"$CODE\"}" http://localhost:27801/api/auth/device/authorize
```

授权码几分钟内有效、一次性；过期会报「授权码不存在或已过期」，重跑 login 即可。

## 独立 e2e（不碰用户正在跑的 27801–27803）

用户自己开着 `pnpm dev`（接口 27801、前台 27802、官网 27803、后台 27804）。要真实联调就另起一套，全程不占那四个端口：

1. `git worktree add ../<name> -b <branch> origin/main`，`pnpm install --prefer-offline`。
2. 把主目录的 `apps/api/.dev.vars` 复制过去（不入库）。worktree 有独立的 `.cloudflare/state`（独立本地库）：`pnpm db:migrate:local`，然后 `admin:create`。
3. 起接口：`apps/api` 下 `cf dev --port 27901`。
4. 起页面：`VITE_API_PROXY=http://localhost:27901 npx vite --port 2790x --strictPort`（27902 前台 / 27903 官网 / 27904 后台）。
5. CLI 用上面的 `ECH_CONFIG_DIR` 指到 27901。
6. **测完立刻停**：`pkill -f "cf dev --port 27901"`、各 `vite --port 2790x`；合并后 `git worktree remove --force` 并删分支。

浏览器自动化用 playwright-core（`~/.npm/_npx/` 下已有一份），登录表单的选择器不要写 `input` 裸选择器（外观切换的 radio 会先匹配到）。

## 已踩过的坑（不要重蹈）

- **新页面一定要在浏览器里看一遍**：`vue-tsc` 不查 vue-router 的路径。应用路由曾写成 `apps/sample`（少了开头的 `/`），类型检查全过，运行时整个前台白屏。
- **citty 把负数当选项**：`adjust 1 -500 --note x` 这种写法，位置参数里拿不到 `-500`，`--` 之后连 `--note` 也不解析。`ech admin credits adjust` 因此从 `rawArgs` 里取数量和原因；别的命令要收负数位置参数，照它做。
- **位置参数要写 `type: "positional"` 并用 `positional(args)` 取**：写成 `type: "string", required` 就变成必须 `--id`，和文档写的 `<应用 ID>` 对不上（`admin app grant/revoke` 出过）。
- **citty 把全部位置参数放进 `args._`**，第一个另外再给一份带名字的。写命令解析时只认 `args._`（`admin content order` 和 `admin setting set` 栽过）。
- **zsh 不对变量做分词**：`node $CLI org list` 会把两个词当成一个命令名报 Unknown command。循环里用 `${=var}` 或 `xargs`。
- **积分「本期已用」的负号要写在 SQL 里**：`sum(-${column})`（文本）而不是 `sum(${-column})`（JS 先对列对象取负得到 NaN，求和恒为 0，上限永远不触发）。
- **Hono 路由的条件挂载会毁掉链式类型**：需要「仅开发环境」的接口时照样注册路由，在中间件里按 `c.env.RUNTIME_ENV` 返回 404。
- **admin:create 输出的密码行首有缩进**——脚本截取时先检查长度是不是 0（空字符串是截取失败的典型症状）。
