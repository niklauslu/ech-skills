# signals.jsonl 字段定义

每行一条 JSON，UTF-8，不要包成数组，不要加 Markdown 代码块。字段缺失留空字符串或省略，**绝不编造**。

## 字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `platform` | `"xhs"` \| `"douyin"` | 是 | 首发只做 `xhs` |
| `sourceUrl` | string | 是 | 笔记 / 视频的完整公开链接，含 `xsec_token` 等参数原样保留 |
| `content` | string | 是 | 评论原话，**一字不改**，含表情符号原样保留 |
| `noteTitle` | string | 否 | 笔记标题 |
| `authorNick` | string | 否 | 评论者昵称（平台打码后的样子即可） |
| `publishedAt` | string | 否 | 页面显示的时间，相对时间如「3 小时前」「昨天」也可，原样抄 |
| `ipRegion` | string | 否 | IP 属地，如「湖北」 |
| `likeCount` | integer | 否 | 点赞数，读不到就留空 |

## 示例

```json
{"platform":"xhs","sourceUrl":"https://www.xiaohongshu.com/explore/xxx?xsec_token=abc","noteTitle":"武汉全包报价","authorNick":"小***王","content":"这周能安排量房吗？想比较一下全包价格。","publishedAt":"3小时前","ipRegion":"湖北","likeCount":3}
{"platform":"xhs","sourceUrl":"https://www.xiaohongshu.com/explore/yyy?xsec_token=def","noteTitle":"装修避坑","content":"同问，有靠谱的推荐吗","publishedAt":"昨天","ipRegion":"武汉"}
```

## 常见错误（会被打回）

- ❌ 包成 JSON 数组：`[{...},{...}]` —— 必须是每行一个独立对象。
- ❌ 加了 ```json 代码块标记 —— 文件里只能是纯 JSON 行。
- ❌ `content` 空着 —— 没有原话的行直接不采。
- ❌ `likeCount` 写成 `"3"` 字符串 —— 必须是数字 `3`。
- ❌ 自己补时间、补属地 —— 页面没显示就留空。
- ❌ 把手机号 / 微信单独抽成字段 —— 只留在 `content` 原话里。
- ❌ 一行里套换行导致 JSON 断裂 —— 换行用 `\n` 转义。

## 校验

平台收到后会逐行 zod 校验：合法行入库，非法行记入统计；**全都不合法时整条任务被打回**，你能看到「退回原因」。
