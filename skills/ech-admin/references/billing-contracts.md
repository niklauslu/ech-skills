# 合同、积分与应用

## 积分（个人池与组织池）

平台采用「个人积分池（底层 = `personal_owner_user_id = userId` 的个人组织）+ 组织积分池」分层，无双账本：

- **个人积分**：用于「容易学习」自助开通付费课（`ech learn buy <slug>`，强制扣个人池，忽略 `X-Org-Id`）；也可单向划拨给自己作为 `owner` 的启用组织。
- **组织积分**：由对公合同生效入池、后台调账、或所有者从个人积分划拨入池；用于 AI 创作 / 容易获客消耗（流水记操作人 `actor_user_id`）。

```bash
# 运营侧
ech admin credits show <组织ID> [--page 1] [--page-size 20]
ech admin credits adjust <组织ID> <数量或 --delta=数量> --note <原因>
ech admin credits user <用户ID> [--page 1] [--page-size 20]
ech admin credits user-adjust <用户ID> <数量或 --delta=数量> --note <原因>

# 用户侧
ech credits [--page 1] [--page-size 20]
ech org allocate <组织ID> --amount <正整数> [--note <备注>] [--ref <防重单号>]
```

- 流水类型：`topup`（充值）/ `adjust`（调整）/ `consume`（消费）/ `refund`（退款）/ `transfer_out`（划出）/ `transfer_in`（划入）。
- `credits.allocate` 一期仅支持「个人 → 组织」单向划拨，且操作人必须是目标组织的 `owner`（`admin` / `member` 会返回 403）。
- 课程自助开通扣费的 `feature` 为 `learn.course.purchase`，`note` 为课程标题，`refId` 同步记在 `learn_access_records.ledger_ref_id` 上。

## 合同（后台合同页）

```
ech admin contract list / get <ID>
ech admin contract create --org <组织ID> --name <名称> --start 2026-12-01 --end 2027-12-01 --items <JSON 数组>
ech admin contract update <ID> [--name --start --end --items <JSON>]     # 只改草稿；--items 给了就整份替换
ech admin contract activate <ID>      # 生效：明细里的积分项自动充入组织池
ech admin contract complete|terminate|void <ID>
ech admin contract deliver <ID> <明细ID> <0-100>       # 交付进度
ech admin contract doc add <合同ID> --kind <类型> --name <名称> (--file <路径> | --file-id <文件ID>) [--item <明细ID>]
ech admin contract doc remove <合同ID> --document-id <文档ID>
ech contract list / show <ID> / doc <ID> [--dir 目录]   # 客户侧只读
```

- 明细（`--items`）是 JSON 数组，两种元素：服务项（培训、实施等）与积分项；积分项在 `activate` 时入池。
- 状态语义：`void` 只针对没生效过的草稿；生效过的用 `terminate` 终止。
- 一份有期限的合同就是订阅，平台不单独建订阅表。
- 文档（正本 / 补充协议 / 附件 / 交付物）挂在合同或明细上，客户侧只读可下载。

## 应用与开通（已移除）

> **应用机制已于 2026-12-17 整体移除**（迁移 0028 删 `applications` / `app_registrations` / `app_grants`）：`ech admin app …` 命令组已删除，后台不再有应用页与开通。第三方接入的唯一通道是 OAuth 客户端（`ech admin oauth …`）。创作中心 studio 所有组织默认可用，扣积分由服务层 `credits.consume` 按功能名直扣，不要自己写鉴权或直接改余额表。

## 组织消费上限（已移除）

单应用消费上限随应用机制一并移除（2026-12-17）。以后需要就加组织级上限。
