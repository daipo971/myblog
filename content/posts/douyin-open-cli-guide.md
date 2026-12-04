---
title: "抖音官方 CLI 实测：让 AI 直接操作你的抖音账号"
date: 2026-12-04T17:40:00+08:00
lastmod: 2026-12-05T01:35:00+08:00
draft: false
categories: ["AI工具实测"]
tags: ["教程", "AI Agent", "行业动态", "自动化"]
description: "抖音开放平台上线官方 CLI 与配套 Skill：扫码授权后，AI Agent 可以查作品、提文本、搜热点、回评论、投稿，甚至管理 AI 分身。本文按官方安装指南与 Skill 文档逐项拆解命令全景、安装步骤、五大实操场景与使用边界。"
summary: "抖音官方下场做 Agent 工具了：douyin-open-cli 实验版上线，装好 CLI 和 Skill、扫码登录后，AI 就能查你的作品数据、提取视频文本、搜索、回评论、投稿，还能管 AI 分身。官方授权通道，和逆向野路子的风控完全不同。本文是命令全景加保姆级安装教程。"
showtoc: true
---

先给结论：**抖音开放平台上线了官方命令行工具 douyin-open-cli（官方定性为实验性客户端），配套一份给 AI Agent 用的 Skill。** 需要先提醒的是：2026 年 12 月 5 日，平台回收了这个 CLI 的投稿、搜索、评论等能力（详见文末「能力回收」一节），本文的实测结论以 12 月 4 日晚的实测为准，当前可用范围以更新记录为准。 装好之后用抖音扫码授权，你的 AI 助手（Claude Code、Codex 等支持 Skill 的 Agent）就能直接操作你的抖音账号：查作品和数据、提取视频文本、搜索、看评论和回评论、上传投稿，甚至创建和管理抖音 AI 分身。这是抖音官方第一次给 Agent 开正门——走的是开放平台授权，不是逆向接口，风控逻辑和市面上的野路子工具完全不同。

![插画：发光的终端窗口与手机扫码光线相连，周围漂浮视频卡片与聊天气泡，象征 AI 通过官方 CLI 操作抖音账号](/images/douyin-open-cli-guide/cover.webp)

本文的核对方式先交代清楚：安装命令、版本接口和命令全景来自官方安装指南与安装包内的 Skill 文档，安装包已按官方 SHA256 校验和验证一致。**2026 年 12 月 4 日晚，本文已升级为实测版**：在一台 Linux 云服务器上完成安装、扫码登录和全部只读命令的实测（账号为本站作者本人的抖音号），实测结果与官方文档不一致的地方以实测为准并已标注；视频上传与投稿均已实测成功（两集短视频经 CLI 投稿，平台返回新作品 ID 后进入审核）；评论发送未做实测。实测细节见下文「实测记录」一节。

## 这是什么：官方给 Agent 开的正门

理解这个工具，先分清三件事：

- **CLI 本体**（`douyin-open-cli`）：抖音开放接口的命令行客户端，macOS、Linux、Windows 全平台，Intel/AMD 与 ARM64 都支持。所有命令默认输出 JSON，天生是给程序和 Agent 读的。
- **配套 Skill**：安装时自动装到 `~/.agents/skills/douyin-open-cli/`，里面是给 AI 看的操作手册——什么时候读哪份参考、写操作要先确认、二维码必须展示给用户扫。它解决的是「Agent 知道怎么用这个 CLI」的问题。
- **授权方式**：抖音 App 扫码授权，走开放平台的正式权限体系。官方文档明确写了：当前是实验性客户端，能否访问由服务端渠道、应用权限和用户授权决定——申请了权限不等于正式获批。

和市面上流传的第三方抖音自动化工具（逆向 API、油猴脚本、浏览器自动化）相比，官方 CLI 的本质区别是**授权链路**：你的每一次操作都在抖音的权限系统里留痕、可撤销、按 scope 授权。对创作者来说，这意味着用它做数据查询和投稿辅助，不必担心「用了黑工具被封号」的老问题——当然，内容本身违规该封还是封，CLI 不改变平台规则。

## 第一步：安装（约 2 分钟）

**macOS / Linux** 打开终端，整段粘贴执行：

```sh
tmp_dir="$(mktemp -d)"
curl --fail --location --proto '=https' --proto-redir '=https' \
  'https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.sh' \
  --output "$tmp_dir/install.sh" &&
sh "$tmp_dir/install.sh"
```

安装器会自动选版本，并把 CLI 装到 `~/.local/bin/douyin-open-cli`、Skill 装到 `~/.agents/skills/douyin-open-cli/`。装完先验证：

```sh
douyin-open-cli --version
```

能打印版本号（本文核对时最新为 1.0.6）即安装成功。如果提示命令找不到，是 PATH 没包含安装目录，执行下面这行，并把同一行写进你的 shell 配置文件（`~/.zshrc` 或 `~/.bashrc`）永久生效：

```sh
export PATH="$HOME/.local/bin:$PATH"
```

**Windows** 打开 PowerShell（5.1 或 7 均可，无需管理员权限、不需要 Node.js）：

```powershell
$installer = Join-Path $env:TEMP "douyin-open-cli-install.ps1"
Invoke-WebRequest -UseBasicParsing `
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.ps1" `
  -OutFile $installer
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -AddToPath
```

默认装到 `%LOCALAPPDATA%\douyin-open-cli\bin\`，`-AddToPath` 只追加用户级 PATH，装完**重新打开终端**再验证 `douyin-open-cli --version`。脚本被组织策略拦截时，走官方手动路径：从版本接口 `https://open.douyin.com/api/douyin/v1/cli/version/` 读 `latest_version`，下载对应 ZIP，按同目录的 `SHA256SUMS-<版本>` 校验后解压到新目录，再把包内 `skills/douyin-open-cli/` 放进你的 Agent 的 Skill 目录。

更新：macOS/Linux 用 `douyin-open-cli self update`（`--check` 只查不装）；Windows 暂不支持自升级，重新下载 `install.ps1` 加 `-Force` 执行，CLI 和 Skill 一起更新。

## 第二步：扫码登录

在终端直接登录（人类操作）：

```sh
douyin-open-cli auth login
```

终端会给出二维码（macOS 不会自动弹图片窗口，扫终端里的码或打开输出的 PNG），用抖音 App「扫一扫」确认授权。登录申请本版本全部默认权限；已有有效登录态且权限满足时直接复用，不会重复请码。

如果你是让 Agent 操作，流程是非阻塞的，Agent 会这样走：先 `auth login --begin` 拿到二维码图片，把图片直接发到聊天里等你扫，你扫完回复「已确认」，Agent 再 `auth login --complete` 核对结果。**注意官方的硬规矩**：二维码必须嵌在发给你的消息正文里，只说「扫下方二维码」不算数；`pending` 状态不等于登录成功，只有 complete 返回成功才算。

登录后验证状态：

```sh
douyin-open-cli auth status
```

看 `logged_in` 是否为真、`expires_at` 到期时间。**实测（2026-12-04）：二维码有效期约 10 分钟（19:15 生成、19:25 过期）；扫码确认后 access token 的到期时间是次日 01:16，约 6 小时**——比社区流传的「约 1 天」短，安排自动化任务时按 6 小时算更稳妥。业务命令在令牌过期时会先自动尝试续期，续不上才返回 `AUTH_REQUIRED`，这时重新扫码即可，不用先 logout。退出登录用 `auth logout`，会删本地登录态。

一个平台注意点：PC 设备 SDK 当前不支持 Linux arm64，这类环境下四个账号接口会报设备不可用；已有有效令牌时，不依赖这四个接口的业务命令仍可调用。

## 第三步：先跑通只读命令

登录后先用只读命令确认链路通了，全程无风险：

```sh
# 查自己最近 10 条作品
douyin-open-cli video list --count 10

# 查某条作品详情（ID 从上一步的返回里取）
douyin-open-cli video get --video-id ID

# 提取某条作品的文本（口播转文字）
douyin-open-cli video text --video-id ID

# 搜索：综合 / 视频 / 图文 / 用户
douyin-open-cli search video --keyword 美食 --count 5
douyin-open-cli search all --keyword 美食 --publish-time 7 --sort-type 1

# 查某条作品的评论（每页 1-50 条）
douyin-open-cli comment list --video-id ID --page-size 20 --page-token 0

# 查粉丝数和个人资料
douyin-open-cli user follower-count
douyin-open-cli user profile
```

返回默认是 JSON。自己敲命令时看字段即可；交给 Agent 时，Agent 会按 Skill 的约定把结果翻成人话（比如「已开通：私聊、评论」），不直接把 JSON 甩给你。两个纪律官方写得很细：作品 ID、评论 ID 必须来自真实查询结果，不许按昵称或文案猜；翻页串行进行，只取任务需要的量。

## 第四步：让 Agent 干活（给它这三条指令）

装好 CLI 和 Skill 后，你不需要背命令，直接对 Agent 说人话。下面三条可以直接复制改：

**指令一：作品复盘**

> 用 douyin-open-cli 拉我最近 10 条作品的列表和文本，分析标题结构、口播开头和选题分布，给出下一条视频的选题建议。只读操作，不用确认。

Agent 会依次跑 `video list`、`video text`，把文本喂给自己分析。首次使用时它会先走扫码登录流程，把二维码发到聊天里等你扫。

**指令二：赛道扫描**

> 用 douyin-open-cli 搜「露营装备」最近 7 天的视频，取前 20 条，归纳现在大家都在拍什么角度、用什么标题句式，列出还没被占的选题空位。

对应 `search video --keyword 露营装备 --publish-time 7`，排序参数按需要选。

**指令三：评论运营（带确认）**

> 用 douyin-open-cli 拉我最新一条作品的评论，挑出值得回的 5 条，起草回复给我看，我确认后你再逐条发出。

这里 Agent 必须先展示草稿、等你确认，才会执行 `comment reply --video-id ID --comment-id ID --text '回复内容' --yes`。官方 Skill 把「写操作先确认」写成了死规矩：`--yes` 只是执行开关，不代替你对具体内容的点头；笼统的「帮我回评论」只授权起草，不授权发送。

## 第五步：投稿全流程

投稿分三步，每一步都是独立的写操作，顺序不能乱：

**第 1 步：上传视频**，拿到加密的 `video_id`（注意：这不是作品 ID，只是媒体 ID）：

```sh
douyin-open-cli video upload --file /绝对路径/视频.mp4 --yes
```

**第 2 步（可选）：上传自定义封面**，拿到 `image_id`（文件非空、不超过 300 MiB）：

```sh
douyin-open-cli video upload-image --file /绝对路径/封面.webp --yes
```

**第 3 步：正式投稿**。先把方案列给你确认——实际文件名、大小、时长、目标账号、最终文案、封面、可见范围——确认后再执行。快捷方式一条命令完成上传加投稿：

```sh
douyin-open-cli video publish --file /绝对路径/视频.mp4 --title '确认过的最终文案 #话题' --yes
```

需要精细控制（封面帧、可见范围、@用户）时用 JSON 方式，先把参数写进文件：

```json
{
  "video_id": "上传返回的加密媒体ID",
  "text": "确认过的标题 #话题",
  "cover_tsp": 2.3,
  "private_status": 0,
  "publish_way": 0
}
```

```sh
douyin-open-cli video publish --data @publish.json --yes
```

字段说明：`cover_tsp` 是用第几秒的帧做封面（单位秒）；自定义封面用 `custom_cover_image_url`，填的是第 2 步返回的 `image_id`，不是图片链接也不是本地路径；`private_status` 0 全部可见、1 自己可见、2 好友可见；`text` 是标题，可带话题和 @，总长不超过 1000 字，话题审核遵循抖音常规逻辑，官方特别提醒谨慎拟话题、避免强导流。

投稿成功的返回会给作品 ID 或链接；官方口径是说「投稿已提交」，是否已通过审核、已可见，要再用 `video list` 核对。**失败处理有讲究**：上传成功但投稿失败时保留已拿到的 `video_id`，不要重复上传；超时或结果不确定时先查作品列表核对，不要自动重发——重复投稿的清理成本比等一分钟高得多。拿不准参数时先 `--dry-run` 本地预览（只查本地，不保证服务端接受）。

## 第六步：AI 分身（可选，进阶）

分身是官方押注最重的功能，流程分四段：

1. **创建**：`avatar create` 创建基础分身并配置人设，人设可自填，也可按已发布视频生成；首次创建会先弹法律协议链接，必须你明确同意后 Agent 才能调用 `avatar agreement confirm --agreed --yes`，不许自动确认。
2. **音色**：`avatar voice config` 拿录音文案 → 你录音 → `avatar voice create --audio-data @录音文件 --yes` 异步创建 → `avatar voice query` 查进度 → `avatar voice preview` 试听。克隆的是你本人的声音，走本人录音加协议流程。
3. **开通场景**：`avatar biz activate` 开通私聊、AI 聊天、评论三个场景；每个场景选运行方式——「官方托管」直接用抖音的服务，「自己写代码定制」用你自己的 Agent。`avatar biz runtime update` 可切换方式且保留开通状态，`avatar biz close` 关闭场景。
4. **自建 Agent（高代码）**：`high-code-avatar get` 拿模板或已发布代码包，改完打包 ZIP，`high-code-avatar code upload` 上传，`high-code-avatar publish start` 发布，`high-code-avatar publish status` 查到 `DEPLOYED` 才算部署完成。

## 实测记录（2026-12-04）

测试条件：2026 年 12 月 4 日 19:00–19:20，Linux x86_64 云服务器（美国机房 IP、无头环境），douyin-open-cli 1.0.6（发行包 SHA256 与官方 `SHA256SUMS-1.0.6` 一致），账号为作者本人的抖音号（昵称「欣淇ai」，0 粉、2 条作品），扫码在作者手机上完成。

| 项目 | 结果 |
| :--- | :--- |
| `--version` | 正常返回 1.0.6 |
| 未登录 `auth status` | 返回 `logged_in: false` 与全部待申请 scope 清单 |
| 未登录 `video list` | 干净地返回 `AUTH_REQUIRED` 并提示先运行 `auth login --begin`，不发网络请求 |
| `auth login --begin` | PC 设备 SDK 采集通过，二维码 PNG 正常生成；返回 `expires_at` 约 10 分钟后 |
| 扫码 + `auth login --complete` | 一次成功，`status: success`；access token 到期时间为次日 01:16（约 6 小时） |
| `video list --count 10` | 成功返回作品列表（`AwemeList`，含标题与文案） |
| `user profile` / `follower-count` | 成功返回昵称、简介与粉丝数 |
| `video get` | 成功，统计含点赞、评论、分享、收藏计数（播放量不在返回字段内） |
| `comment list` | 成功（该作品评论为 0） |
| `video text` | 接口成功；该作品无口播文本，返回空字符串 |
| `video upload` | 成功上传 54 秒竖屏样片（1.8 MB），返回加密 `video_id` |
| `video publish` | 两集投稿成功（`create_video` 返回 `error_code: 0` 与新作品 ID），投稿后作品进入平台审核，公开可见时间以审核为准 |

三个实测结论：

1. **海外机房 IP 不是硬拦截。** 设备 SDK 在无头云服务器上采集成功（终端有一行 `xrandr: not found` 警告，不影响登录），登录与全部只读调用未触发任何风控拦截或额外验证。但这只证明「能登、能读」：令牌长期从境外机房 IP 调用是否触发账号风控，官方文档没有口径，本文不打包票；重要账号更稳妥的做法是在自己的电脑上运行。
2. **令牌比想象中短，但能自动续。** access token 约 6 小时到期；2026-12-05 凌晨到期后实测：业务命令自动刷新成功，新令牌再续约 6 小时，无需重新扫码。refresh token 本身的总有效期官方未公布，长期自动化仍要预留偶尔重扫的可能。
3. **改资料做不到。** `user` 命令组全部只读（资料、粉丝数、关注、收藏、喜欢、互关），没有改头像、改昵称、改简介的命令，开放平台未开放这类接口——账号门面仍要在 App 里改。

投稿已于当晚实测完成：两集短视频（Excel 公式、周报）经 `video upload` + `video publish` 投稿成功，平台返回新作品 ID，作品随即进入审核队列，审核通过前作品列表暂不可见——这是抖音投稿的正常流程，与 CLI 无关。投稿参数有个实测坑：`--data` 不能与 `--video-id` 等字段参数混用，`video_id` 要写进 `--data` 的 JSON 里。评论发送（`comment create` / `reply`）未做实测，按官方规则逐条经账号本人确认后才发送。

## 排障速查

- **命令找不到**：PATH 没生效。macOS/Linux 执行 `export PATH="$HOME/.local/bin:$PATH"` 并写进 shell 配置；Windows 确认用了 `-AddToPath` 并重开终端，或直接用完整路径调用。
- **刚登录又要求登录**：先比对 CLI 路径、版本、系统用户是否一致（换了安装目录或容器环境，登录态不在同一处），不要先 logout 清凭据。用 `auth status` 看是票据缺失、过期还是缺 scope。
- **`AUTH_REQUIRED`**：续期凭据失效，重新扫码。**`AUTH_REFRESH_FAILED`**：多为网络或服务临时故障，稍后重试，不要反复扫码。
- **`scope_insufficient`**：登录可能仍有效，只是当前任务缺某个权限；只有任务确实需要时才重新授权，无关的新权限不要求重登。
- **写操作超时、结果不确定**：先查实际状态（投稿查 `video list`、开通查 `avatar biz list`），确认没生效再决定是否重发，绝不盲目重试写入。
- **登录态安全**：macOS 存 Keychain、Windows 存注册表加 DPAPI、Linux 存用户文件；文件存储包含未加密凭据，不要同步网盘、不要发给别人；二维码只给本人扫，不公开传播。

## 边界与避坑

- **实验性定位**：官方原话是实验性客户端，接口可用性由服务端渠道和权限决定，今天能用的命令明天可能调整。把它当尝鲜和提效工具，别把生产流程全押上去。
- **账号门面改不了**：CLI 没有改头像、改昵称、改简介的命令（实测确认），这类操作仍要在抖音 App 里完成。
- **权限以授权为准**：登录申请的是本版本全部默认权限，但「申请过 scope」不等于正式授权成功，某些命令可能返回无权限，属正常现象。
- **别拿来批量营销**：官方通道不等于免封金牌。批量评论、私信引流这类行为在平台规则下照样违规，CLI 只是换了操作方式，不改变内容合规要求。账号风控的整体口径可以参考[Claude 新规 12 日生效：支付规避、多开、转售明文可封号](/posts/anthropic-openai-account-policy-update/)里各平台收紧的趋势。
- **与第三方工具的关系**：官方 CLI 出来后，逆向类工具的存在理由进一步变弱。官方通道能覆盖的（查数据、投稿、评论），优先走官方；官方没覆盖的，评估风险后再决定。

## 这意味着什么

抖音不是第一个给 Agent 开正门的平台，但它把门开得相当完整：CLI + Skill + 分身托管 + 自建 Agent 代码包，是一整套面向 Agent 生态的开放策略。这和微信 iLink 的思路一脉相承——[免翻墙！微信官方通道直连 AI 助手](/posts/2026-10-09-wechat-ilink-bridge/)是微信给个人 AI 助手留的官方通道，抖音这次是给创作者和开发者留的；海外那边，[Telegram 新闻流来了：Dictator 语音助理发布](/posts/telegram-dictator-news-feed/)走的也是「平台亲自下场做 AI 入口」的路线。平台方的算盘很清楚：与其让用户用逆向工具偷偷自动化，不如把能力收进官方授权体系，既可控又能沉淀生态。对创作者的直接影响是：**用 AI 管抖音账号这件事，从灰色地带走进了官方推荐路径**，接下来拼的是谁先把 Agent 工作流跑顺。

## 常见问题

**需要什么账号资格？**
普通抖音账号扫码即可登录；具体命令的可用范围由服务端渠道、应用权限和你的授权决定，实验版不保证全部开放。

**支持哪些 AI 工具？**
Skill 装到 `~/.agents/skills/` 标准目录，支持 Skill 机制的 Agent（如 Claude Code、Codex 等）都能加载；安装时也可指定其他 Skill 目录。

**登录一次能用多久？**
实测 access token 约 6 小时（2026-12-04 19:16 登录、次日 01:16 到期），以 `auth status` 的到期时间为准；令牌过期时业务命令会先自动续期，续不上才需要重新扫码。自动刷新已实测成功：到期后业务命令自动续期约 6 小时，无需重扫（2026-12-05 凌晨实测）；refresh token 总有效期官方未公布。

**海外服务器或云电脑能用吗？**
实测能登、能读：本文的实测就是在一台美国机房 IP 的 Linux 云服务器上完成的，设备 SDK 采集通过、扫码登录一次成功、只读命令全通。但官方文档未公布境外 IP 的风控口径，令牌长期异地调用存在不确定性；重要账号建议在自己的电脑上运行。

**能定时发布吗？**
投稿走 `video publish` 的确认流程；官方文档未把定时列为默认能力，是否支持以你账号实际返回的参数为准，投稿前用 `--dry-run` 预览请求结构。

**AI 分身的两种运行方式选哪个？**
想快速开通选官方托管；想深度定制人设逻辑和回复策略，选自己写代码定制（拿模板、上传 ZIP、发布部署）。场景开通状态在切换时保留。

**Windows 为什么不能自升级？**
官方说明 Windows 暂不支持 `self update`，重新下载最新 `install.ps1` 执行即可，CLI 和 Skill 一起更新。

## 参考来源

- 抖音开放 CLI 安装指南（官方）：https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md
- 版本接口（官方，核对时返回 1.0.6）：https://open.douyin.com/api/douyin/v1/cli/version/
- 安装包内 Skill 文档（skills/douyin-open-cli/SKILL.md 及 references/，随 1.0.6 发行包，SHA256 与官方校验清单一致）
- 抖音开放平台小程序 CLI Skill 指南（官方生态背景）：https://developer.open-douyin.com/docs/resource/zh-CN/mini-app/develop/dev-tools/developer-instrument/development-assistance/cli-skill

## 能力回收（2026-12-05）

12 月 5 日凌晨，投稿通道突然失效：`video upload`、`video upload-image` 返回错误码 28001056「该能力 API 已下线，不再支持调用」，粉丝数与搜索接口同样返回该错误。随后升级到官方最新版 1.0.12 后发现，新版 CLI 直接移除了投稿、搜索、评论、分身等命令组，`video` 只剩 `list`、`text`、`parse`，`user` 只剩 `favorites`。

**当前实测可用的只剩只读能力**：查作品列表与数据、提取视频文本、查收藏。12 月 4 日晚经 CLI 投稿的两集短视频不受影响，仍在账号上正常播放并产生数据（投稿后约 8 小时，第 1 集点赞 16、收藏 17）。新投稿目前只能回到抖音 App 手动发布；实验性客户端的能力增删由平台决定，恢复与否、恢复哪些，没有官方公告。

这件事的教训很直白：**实验版工具的能力清单随时会变，工作流不要押在单一通道上**。投稿走 App、数据复盘走 CLI 只读，是当前实测可行的组合。

## 更新记录

- 2026-12-04：首发。依据官方安装指南、1.0.6 发行包内 Skill 文档与版本接口核对撰写；登录后表现以官方文档为准，未做账号登录实测。
- 2026-12-04 晚：升级为实测版。新增「实测记录」一节（安装、扫码登录、全部只读命令实测与三条结论）；登录有效期改为实测约 6 小时；FAQ 新增海外服务器实测问答；边界一节补入「改头像/改简介做不到」；标题改为实测版。投稿与评论发送尚未实测，样片投稿后补记。
- 2026-12-04 夜：补记视频上传实测成功（返回加密 video_id）；样片已嵌入 Excel 教程文，抖音投稿由作者自行完成，CLI 投稿未实测。
- 2026-12-04 夜（续）：投稿实测完成——两集短视频经 CLI 投稿成功（平台返回新作品 ID 后进入审核）；实测记录表补投稿行与 `--data` 混用坑；两集视频版同步嵌入本站 Excel 与周报教程文。
- 2026-12-05 凌晨：令牌自动刷新实测成功（到期后业务命令自动续期约 6 小时，无需重扫）；实测结论 2 与 FAQ 同步更新。
- 2026-12-05 上午：平台回收投稿、搜索、评论等能力（接口返回 28001056，1.0.12 移除相应命令），新增「能力回收」一节；结论段同步标注当前可用范围。

## 核验说明

- 核对日期：2026-12-05。官方来源：抖音开放 CLI 安装指南、版本接口（12 月 4 日返回 latest_version 1.0.6，12 月 5 日返回 1.0.12）、发行包 SHA256SUMS-1.0.6 校验一致后读取的 Skill 文档。实测部分：2026-12-04 19:00–19:20 在 Linux x86_64 云服务器（美国机房 IP）以作者本人账号完成安装、扫码登录与只读命令实测，二维码约 10 分钟过期、access token 约 6 小时到期均为实测值；自动刷新与投稿、评论发送尚未实测，已在文中标明。其余命令与流程出自官方文档原文。
- 署名：欣淇
