# 任务：类型配置、记录与客户侧命令

## 任务类型（后台任务页「类型」页签）

```
ech admin task-type list
ech admin task-type create --name <名称> --desc <一句话> --guide-file <执行说明.md> --skills-file <技能说明.md> \
    --brief-template <诉求模板> --outputs '<JSON 数组>'      # outputs 必须带至少一项必交文本交付物（如 交付说明）
ech admin task-type update <ID> [--guide-file --skills-file --brief-template --outputs ...]
ech admin task-type delete <ID>       # 有任务（含已取消）用过的类型不能删
```

- 执行说明（guide）与技能说明（skills）都是 Markdown 文件：执行说明写适用场景、步骤、质量标准；技能说明写要什么能力、装什么工具、从哪装。
- 默认的「咨询」类型是迁移种进去的，不能删。
- 类型决定平台怎么拼提示词：执行说明 → 技能说明 → 用户诉求（模板）→ 资料 → 交付要求 → 意见。

## 任务记录（后台任务页「记录」页签）

```
ech admin task list / get <ID>        # 只读！后台不建任务、不评判
```

评判权在客户：确认完成、打回、取消都由发起人或组织 owner/admin 做，后台只看不评。

## 客户侧任务命令（前台「任务」功能）

```
ech task list [--all|--created|--assignee <ID>] / types / create [--assignee <ID>] / info <ID> [--detail]
ech task update <ID> / assign <ID> <成员ID> / status <ID> <状态> / pull / output / comment
```

- `list` 默认只列指派给当前用户的待办；`create` 默认指派给自己，可 `--assignee` 派给其他启用成员。
- `info` 默认输出平台组装好的完整提示词——给 Agent 接活用的就是它。
- 执行状态流转（in_progress / output / submitted）限接收人或组织 owner/admin；评判（done / returned / cancelled）限发起人或组织 owner/admin。
- 任务开始后内容锁定，只能提意见；重新提交输出覆盖上一次。

给客户 Agent 的完整接活手册在 `skills/ech-console/`（任务循环、提示词读法、交付规矩），那边是外部分发版。
