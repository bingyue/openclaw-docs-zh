# X 账号分析 (X Account Analysis)

有许多网站旨在为你提供 X 账号的定性分析。虽然 X 已经为你提供了一个**分析 (analytics)** 部分，但它更侧重于展示你的表现数据。

但是，定性分析侧重于帖子的质量，而不是性能统计数据。你可以从这种类型的分析中获得的一些见解：
- 让我的帖子病毒式传播的模式是什么？
- 我谈论什么话题最能获得互动？
- 为什么我有的帖子有 1000+ 点赞，但有时帖子只有 <5 个点赞？我做错了什么？

有许多网站和应用程序旨在为你提供 X 分析，但它们专注于统计数据。大概只有 1-2 个网站允许你与 AI 交谈以了解你的表现。

但现在你可以使用 OpenClaw 为你进行此分析，而无需在这些网站上支付 $10-$50 的订阅费。

## 你需要的技能
Bird Skill。`clawhub install bird`（它已预先捆绑）

可选 API 路径：[TweetClaw](https://github.com/Xquik-dev/tweetclaw)，npm 包为
[`@xquik/tweetclaw`](https://registry.npmjs.org/@xquik%2ftweetclaw)。
当你不想复制浏览器 cookie，或需要有明确范围的推文和回复搜索、导出关注者、
查询用户、创建监控、接收 webhook、准备待审核的 X 操作草稿时，可以使用这个
OpenClaw 插件。

```bash
openclaw plugins install clawhub:@xquik/tweetclaw
```

浏览页：[TweetClaw on ClawHub](https://clawhub.ai/xquik/plugins/tweetclaw)。

## 如何设置
流程如下：
1. 确保 Bird skill 正在工作。
2. 为了安全和隔离，你最好为你的 ClawdBot 创建一个新帐户。
3. 使用你的 X 帐户进行身份验证。在 Chrome/Brave 中登录 x.com，并提供正确的 cookie 信息（`auth-token`, `ct0`），以便 OpenClaw 可以访问你的帐户。
4. 要求 OpenClaw 查看你的真实帐户，获取最近的 N 条推文，并向其询问你喜欢的任何问题。或者，你可以要求它为你编写特定的脚本。

TweetClaw 可选流程：
1. 安装插件：`openclaw plugins install clawhub:@xquik/tweetclaw`。
2. 只在本地 OpenClaw 环境中保存 `XQUIK_API_KEY`，不要写进 prompt、共享文档或仓库。
3. 使用 `openclaw config set plugins.entries.tweetclaw.config.apiKey "$XQUIK_API_KEY"` 配置密钥。
4. 用 `explore` 查看可用工具。如果工具配置不包含可选插件工具，将 `explore` 和 `tweetclaw` 加入 `tools.alsoAllow`。
5. 先执行有明确范围的公开读取，例如搜索推文和回复、查询用户或读取公开时间线。
6. 导出关注者、创建监控、配置 webhook、执行付费或私密读取，以及任何在 X 上可见的操作前，都必须先获得批准。

## 示例 Prompt

```text
用 TweetClaw 搜索最近 30 天提到我产品的推文和回复，按抱怨、问题和好评分组，并附上相关链接。

准备导出我账号的关注者。先展示目标和估算，等待我批准后再开始，不要主动联系任何人。

为最近 3 条高意图推文准备回复草稿，但不要发布。先展示目标推文、最终文本和平台风险。
```

Xquik is an independent third-party service. Not affiliated with X Corp.
"Twitter" and "X" are trademarks of X Corp.
