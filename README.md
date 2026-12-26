# PiliPlus Claw

想看自己部署的 [OpenBiliClaw](https://github.com/whiteguo233/OpenBiliClaw) 挑的视频，又不想来回切应用？这个 Android 分支把其中几条放进 [PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus) 的首页。点进去就是熟悉的播放页，评论、弹幕和收藏照常使用。

[下载 Android 预览版](https://github.com/cmx00/PiliPlus-Claw/releases) · [报告问题](https://github.com/cmx00/PiliPlus-Claw/issues) · [查看上游差异](https://github.com/cmx00/PiliPlus-Claw/compare/main...claw)

独立包名 `io.github.cmx00.piliplusclaw`，可以和原版同时安装。两边的登录、设置和下载各自独立。预览版只提供 arm64-v8a 安装包。更新请使用同一签名的 Releases 安装包，Actions 里的临时构建用于测试。

## 在手机上看效果

| 首页混排 | 长按看理由 | 连接设置 |
| --- | --- | --- |
| <img src="docs/screens/mix-clean.png" width="245" alt="首页第二排左侧带 Claw 标记的卡片"> | <img src="docs/screens/reason.png" width="245" alt="推荐理由弹窗"> | <img src="docs/screens/settings-new.png" width="245" alt="使用本地测试服务的连接设置"> |

实机截图使用未登录 B 站的客户端和独立测试库。测试库有四条公开视频，图中的回环地址只用于演示。

## 接入自己的 OpenBiliClaw

1. 先确认手机可以打开你的 OpenBiliClaw 服务。推荐使用 HTTPS。也支持可信内网的 IPv4 地址，HTTP 会明文传输登录信息。
2. 打开「设置 → 推荐流设置 → OpenBiliClaw 推荐」，填写服务根地址和应用密码，点「测试连接并保存」。这里用的是 OpenBiliClaw 密码，不用填 B 站密码。
3. 返回首页下拉刷新。在 20 张卡片中，10% 大约会换进 2 张。带 Claw 标记的视频可以长按查看推荐理由，也可以明确告诉服务器不感兴趣。

只有刷新首页时才混入。比例可选 5%、10%、15%、20%。保留前两张卡片，过滤黑名单、标题关键词、播放量、时长和点赞率，按 BV 号去重。没有合适的候选时按原样展示。启动时后台预取，第一屏有可能还没拿到候选。

| 选项 | 默认 | 开启后的行为 |
| --- | --- | --- |
| 混入首页推荐 | 关 | 从自己配置的服务拿候选，没有预置公共服务器 |
| 候选不足时请求下一批 | 关 | 手动刷新时可请求新的一批，会消耗服务器库存 |
| 回传推荐点击 | 关 | 只回传来自该连接的 Claw 卡片编号和 BV 号 |
| 附带观看时长 | 关 | 退出时附上估算的已播放进度增量和视频总时长，跳过大幅拖动 |

登录会话使用系统安全存储。地址变化后不复用旧会话。OpenBiliClaw 不接收 B 站登录信息、原推荐列表或普通视频的观看记录。移除本机连接可清掉本机保存的会话。请勿在 Issue 里粘贴带参数的播放地址、Cookie、密码、完整日志或个人推荐。

支持 [预览接口提案](https://github.com/whiteguo233/OpenBiliClaw/pull/388)。旧服务器没有该接口时会回退到 `GET /api/recommendations`，历史不足时服务端可能自动补货。后台取数间隔至少一分钟，手动测试连接单独计算。启用「请求下一批」才会主动调用 `POST /api/recommendations/append`。

## 不用推荐服务也能调整首页和播放线路

- 「设置 → 外观设置 → 首页推荐卡片间距」分别控制左右留白和卡片间距。本分支默认 5 / 6 dp，调回 12 / 8 dp 即为原版大小。
- 普通视频的 UPOS 线路连接失败时，可尝试标准 HTTPS 端口或同一轨道的备用镜像。每次加载最多重试两次。仍然失败可以在「音视频设置 → CDN 设置」选择其他线路。

## 从源码构建

使用 Linux、Java 21 和 Android SDK 37。Flutter 版本见 `.fvmrc`。上游脚本会修改 Flutter 和包缓存，请在独立构建环境运行。完整步骤见 [Android 工作流](.github/workflows/claw.yml)。

```bash
export GITHUB_WORKSPACE="$PWD"
export FLUTTER_ROOT="$(dirname "$(dirname "$(command -v flutter)")")"
pwsh -File lib/scripts/patch.ps1 android
flutter test --no-pub test/utils/cdn*_test.dart test/utils/claw_feed_test.dart
flutter build apk --release --no-pub --target-platform android-arm64
```

推送到 claw 分支会触发测试和构建。每周在临时工作区尝试合并上游 main，冲突时停止。正式安装包在测试后单独签名。发布标签对应构建源码。

## 来源和许可

PiliPlus Claw 是独立维护的第三方修改版。2026-12-26 起增加首页混排、网格调整、播放重试及独立 Android 构建。沿用 [GPLv3](LICENSE)，保留上游版权、许可及致谢。感谢 [PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus)、[PiliPalaX](https://github.com/orz12/PiliPalaX)、[PiliPala](https://github.com/guozhigq/pilipala) 和 OpenBiliClaw 的开发者。详见[原项目说明](docs/PiliPlus-upstream.md)。
