# ech-skills

「容易创造」平台的 Agent skill（公开分发仓库；平台代码在私有仓库）。

| skill | 面向 | 内容 |
|---|---|---|
| [`ech-agent`](skills/ech-agent/SKILL.md) | 客户的 Agent | 任务循环、交交付物、看合同；`ech` 命令的客户侧用法 |
| [`ech-admin`](skills/ech-admin/SKILL.md) | 平台运营 | 环境配置、设备码授权、`ech admin …` 运营命令（需要管理员账号） |

## 安装

```bash
# skill（配合 skills.sh 标准流程）
npx skills add niklauslu/ech-skills

# 或只装 skill、不装命令
npx @niklauslu/ech-cli skill install            # 客户版
npx @niklauslu/ech-cli skill install --admin    # 运营版

# CLI 命令本身
npm i -g @niklauslu/ech-cli
```

登录：`ech env use prod`（内置线上地址）→ `ech auth login`（浏览器确认设备码，运营账号用后台确认页）。

## 同步

平台仓库 `scripts/sync-skills.sh` 把最新的 SKILL.md 推到本仓库；skill 改动只需改平台仓库再跑同步。
