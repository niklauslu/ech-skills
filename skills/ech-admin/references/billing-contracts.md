# 合同、积分与应用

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

## 应用与开通（后台应用页）

```
ech admin app list / create --slug <标识> --name <名称> [--access all|granted] [--billing free|one_time|metered] [--price N]
ech admin app update <ID> [...] / delete <ID>
ech admin app grants <应用ID>                          # 开通列表
ech admin app grant <应用ID> --org <组织ID> [--expires 2027-06-30]    # 不给到期 = 永久
ech admin app revoke <应用ID> --org <组织ID>
```

- 0.4 起合同与任务是平台自带功能（`/api/tasks`、`/api/contracts`），不再进 applications；0.7 起平台应用多了一个「创作中心 studio」（对所有组织开放，按模型单价扣积分）。
- 默认应用与 studio 不能删除、不能改开放范围。
- 应用接口的三步不能省：取当前组织 → `services.apps.usable` → 扣积分只用 `services.apps.spend`（见 `docs/APP-GUIDE.md`）。直接改余额表会绕过上限与防重。

## 组织消费上限

组织在客户前台自己设（每月或总量），后台也能改：后台组织详情的应用面板里有上限编辑；扣费时先查上限再扣，免得扣了又退。
