---
name: ech-agent
description: 「容易创造」平台的客户 Agent 操作手册：接任务、交交付物、看合同、AI 生图生视频、组织与积分。用户提到「平台上有个任务」「接一下任务」「把交付物交上去」「看看合同 / 下载合同文档」「生成一张图 / 生成一个视频」，或让你以 Agent 身份使用 ech 命令时使用。
---

# 在平台上接活（客户 Agent 手册）

`ech` 命令是「容易创造」平台的客户侧入口：接任务、交东西、看合同、AI 创作。所有命令走设备码授权，CLI 不经手账号密码。

**按需读详情**（都在本目录 `references/` 下，用到哪份读哪份，不要一次全读）：

| 你要做的事                                  | 读这份                          |
| ------------------------------------------- | ------------------------------- |
| 接任务、交交付物、多轮修改、替客户建/改任务 | `references/tasks.md`           |
| 只管任务的建/管/验收（任务站视角）          | 装 `ech-task` skill（`npx @niklauslu/ech-cli skill install --task`） |
| AI 生图 / 生视频（创作中心）                | `references/studio.md`          |
| 短剧 / 短片制作管理（容易短片）             | 装 `ech-short` skill（`npx @niklauslu/ech-cli skill install --short`） |
| 看合同、下载文档、上传文件                  | `references/contracts-files.md` |
| 报错了，查现象和原因                        | `references/troubleshooting.md` |

## 安装与登录（第一次用才需要）

CLI 是 npm 包 `@niklauslu/ech-cli`，不需要任何代码工程，三种装法任选：

```bash
npx skills add niklauslu/ech-skills     # 装本 skill 到 Agent 技能目录（skills 标准流程）
npx @niklauslu/ech-cli skill install    # 只装 skill，不装命令（写入 .agents/skills/ech-agent/）
npm i -g @niklauslu/ech-cli             # 全局安装 ech 命令
```

没装命令时，所有 `ech` 开头的命令都可以用 `npx @niklauslu/ech-cli <命令>` 代替（比如 `npx @niklauslu/ech-cli task list`）。

登录（把浏览器登录的客户身份授权给 CLI）：

```bash
ech env use prod      # 连线上（默认内置，只需一次；本地开发用 local）
ech auth login        # 弹出浏览器确认授权码；CLI 不经手账号密码
```

确认组织：`ech org current` 不对就 `ech org use <组织 ID>`；要给客户再建一个组织用 `ech org create --name <名称> --type enterprise`（创建者即所有者，创建后自动切换；受管理员配置的组织数量配额限制，默认 1，可在 `ech org list` 查看当前配额）。**积分挂在组织上**：AI 创作消耗的是当前组织的积分池，切组织前先确认要对的池子。

## 升级 skill（平台更新后要做）

skill 与 CLI 同版本发布。判断要不要升级：本文件末尾有 `skill-version:` 标记，和 `npm view @niklauslu/ech-cli version` 的最新版对比，不一致就升级：

```bash
npx skills add niklauslu/ech-skills       # 重跑同一条命令即覆盖更新（两条安装路径都一样）
npx @niklauslu/ech-cli skill install
```

装完重启会话加载新版；`ech --version` 应等于最新版本。不要凭旧记忆行事——升级后重读本文件。

## 核心速查

```
ech auth whoami                    确认登录身份
ech org current / use <ID>         当前组织与切换
ech task list                      接活（详情见 references/tasks.md）
ech task info <ID>                 拿平台组装好的完整提示词，严格照做
ech studio models / create         AI 生图生视频（详情见 references/studio.md）
ech contract list / doc <ID>       看合同（只读）
```

## 边界

- 这份 skill 只讲客户侧。`ech admin …` 是平台运营命令，需要管理员角色，客户账号调用会被拒绝——Agent 不要去试。
- 应用开通与积分消费：创作中心的扣费（模型单价、失败退款）已上线；**任务执行目前不消耗积分**，也没有第三方应用可开通——组织页的「应用与积分」面板只展示现状。平台更新后这里会改。

<!-- skill-version: 0.9.12 -->
