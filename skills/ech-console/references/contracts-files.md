# 合同与文件

## 看合同（只读）

合同是平台和客户签的服务协议，改在后台，客户侧只读：

```
ech contract list
ech contract show <ID>
ech contract doc <ID> [--dir 目录]      下载这份合同的全部文档
```

合同状态：`draft`（草稿）、`active`（生效，积分已入池）、`completed`（完成）、`terminated`（终止）、`void`（废弃）。合同明细里的「积分」项在生效时充入组织积分池。

## 文件上传

```
ech file upload <路径>        输出文件 ID
```

三步直传已经包在里面，一般不用单独调；`ech task output --file`、`ech task create --file`、图生图的参考图都会自己传。

规矩：

- 用本地路径，不要用 `~` 或 `file://`（读不到会报错）。
- 文件归属当前组织（任务文件用途）；别混用别的组织传的文件 ID。
- 单个文件最大 100 MB（创作产物 200 MB）；平台收 pdf、txt、md、csv、zip、docx、xlsx、pptx、png、jpeg、webp 和 mp4。
