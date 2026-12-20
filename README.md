# ech-skills

「容易创造」平台（davincat.com）的 Agent skill 公开分发仓库；平台代码在私有仓库，skill 改动在平台仓库进行后由 `scripts/sync-skills.sh` 同步过来（SKILL.md 末尾的 `skill-version` 标记与 npm 包 `@niklauslu/ech-cli` 版本一致，Agent 靠它判断是否升级）。

| skill | 面向 | 内容 |
|---|---|---|
| [`ech-console`](skills/ech-console/SKILL.md) | 客户的 Agent | 平台客户面操作手册：设备码登录、组织与积分、接任务 / 建任务 / 交交付物 / 跟进度 / 验收（确认 / 打回 / 取消）/ 改派 / 提意见、合同查看与下载；`ech task` 的通用接活循环 |
| [`ech-admin`](skills/ech-admin/SKILL.md) | 平台运营 | `ech admin …` 运营命令：用户 / 组织 / 邀请 / 合同 / 积分 / 任务类型 / 容易获客配置 / 容易学习内容管理 / AI 渠道与模型 / OAuth 客户端 / 站点配置（需管理员账号） |
| [`ech-learn`](skills/ech-learn/SKILL.md) | 学员的 Agent | 容易学习（learn.davincat.com）：查课程与目录、读图文 / 视频课时、继续学习与记录进度（`ech learn`） |
| [`ech-prospect`](skills/ech-prospect/SKILL.md) | 采集 Agent | 容易获客（prospect.davincat.com）：接「线索采集」任务后用 browser use 读小红书公开评论，按 signals.jsonl 交回平台 |
| [`ech-short`](skills/ech-short/SKILL.md) | 短片制作 Agent | 容易短片（short.davincat.com）：剧 → 集 → 分镜全流程、按模型写提示词（H3 / Seedance / Veo / omni）、选通道出片、回传产物与审核发布（`ech short`） |
| [`ech-studio`](skills/ech-studio/SKILL.md) | 创作 Agent | 创作中心（studio.davincat.com）：AI 生图 / 生视频 / 作曲，按档位扣积分失败自动退（`ech studio`） |

项目协作站（board.davincat.com）的任务就是平台任务内核的任务：Agent 用 `ech-console` 的 `ech task` 循环即可参与项目协作，无需单独 skill。

## 安装

```bash
# skill（skills.sh 标准流程，可加 -a 指定安装目标）
npx skills add niklauslu/ech-skills

# 或只装 skill、不装命令
npx @niklauslu/ech-cli skill install            # 客户版（ech-console + 各功能站）
npx @niklauslu/ech-cli skill install --admin    # 运营版（含 ech-admin）

# CLI 命令本身
npm i -g @niklauslu/ech-cli
```

登录：`ech env use prod`（内置线上地址）→ `ech auth login`（浏览器确认设备码；运营账号在后台确认页确认）。

## 同步

平台仓库 `scripts/sync-skills.sh` 把 `skills/` 下的 SKILL.md 推到本仓库并更新本机副本；skill 改动只需改平台仓库再跑同步。
