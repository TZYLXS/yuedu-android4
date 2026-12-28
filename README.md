# 阅读 · Legado Android 4.4–5.1 移植版

> 交流群：778213624/339426057/1063542188

把 [Legado（阅读）](https://github.com/gedoor/legado) 降到老安卓设备能用的版本：
**minSdk 19 / targetSdk 30，单包覆盖 Android 4.4 – 5.1（API 19–22）**，
保留主体功能（书架、书源、搜索、阅读、TTS、备份、WebDAV），并可直接接飞牛 fnOS 的
[FnReader](https://github.com/TZYLXS/FnReader) 书库。

- 底座：`LegadoTeam/legado` tag `3.23.110211`（commit `56c3301dc441c23aaa75bac973943f7469c202be`）
- 应用名：**阅读**（包名仍为 `io.legado.app`，会和官方版冲突，安装前先卸载官方版）
- 产物：`dist/yuedu_app_<version>.apk`（当前 `yuedu_app_5.3.5.2.apk`），v1 + v2 双签，armeabi-v7a，MultiDex
- 用途：老平板 / 老手机当纯阅读器
- 当前版本：`5.3.5.2`（versionCode `5030502`，对齐 FnReader `5.3.5`），本版新增视频/短剧源（`bookSourceType=4`）播放：HLS/RTSP/RTMP、自定义播放头、上下集与进度记忆；`/api/m/*` 契约不变

## 兼容性

| 项 | 值 |
| --- | --- |
| minSdkVersion | 19（Android 4.4） |
| targetSdkVersion | 30 |
| compileSdkVersion | 34 |
| versionCode | 5030502（5.3.5.2） |
| versionName | `5.3.5.2` |
| 签名 | v1 (JAR) + v2，`apksigner verify` 通过 |
| ABI | armeabi-v7a |
| DEX | 5 个（`multiDexEnabled true` + `MultiDexApplication`） |

已构建产物的校验结果：

```
package: name='io.legado.api19' versionCode='5030502' versionName='5.3.5.2'   # 见下文本版体积
sdkVersion:'19'
targetSdkVersion:'30'
application-label:'阅读'
native-code: 'armeabi-v7a'
Verifies / v1: true / v2: true
```

## 2.0 主线：书架去重、删除墓碑、软总线两条队列

- **书架同名去重**：同名（不同书源）只留一本，优先保留本地已有 `.nb` 缓存的那本，别的副本进度先并过去再删
- **删除墓碑**：手动删掉的书不会被自动同步补回来，服务端再推同一本直接跳过
- **⑧⑨ 转后台**：缓存上传与书源双向同步连上服务端就每 5 分钟自动跑一轮，面板里不再有这两个按钮
- **软总线三条线程池**（2.0.2 起，2.6.13.1 改为真线程池）：`bookinfo`（简介/封面补全）独占 1 条线程；
  search/toc/content/rank 走解析线程池，低配机（4 核 A53）固定 **2 条**并行，不再串行排队；电子书整本解析独占 1 条线程
- **`bookinfo` 超时 9 秒**（2.0.2）：对齐服务端 `docs/APP同步接口.md` §18.2 的「超时 10 秒」
- **目录分页**（2.0.3，仅跟进文档）：服务端 2.0.3/2.0.4 目录引擎分页上限 5→40、无 `nextTocUrl` 时按「下一页」兜底，客户端不改代码；实测同一本单书源从 50 章变成整本目录一次回完
- **加书架即抓完整目录**（2.0.5/2.0.6，仅跟进文档）：服务端加入书架后立刻强制 refresh 抓全量目录（含分页），有手机在线优先走软总线，无设备或失败回落本机解析；客户端 `toc` 本来就每次现抓整本，不改代码
- **缓存目录去重**（2.0.7/2.0.8/2.0.9，仅跟进文档）：服务端合并 `<下载目录>/cache` 里同一本书的重复目录、新增 `/api/cache/dedupe` 异步清理（跨书源按「书名+作者」归并），客户端不改代码
- **`ebook-parse` 软总线任务**（2.0.6）：EPUB / MOBI 整本交手机解析，回传 `fnreader.ebook.v1` JSON 分片；PDF / TXT 仍由服务端解析
- **目录先行 + 按章回传**（2.4.3）：先只回目录，正文按章按需补齐
- **传书到飞牛**（2.4.4.1）：面板 ⑧ 选本机 pdf / mobi / azw3 / epub / txt 直推，令牌每次现取
- **正文净化对齐**（2.6.6，仅跟进文档）：服务端「替换·屏蔽」规则也作用于 `/api/m/content`，返回字段不变，客户端不改代码
- **网页端新入口**（2.6.7，仅跟进文档）：离线缓存页、`/api/ebook/export`、`/api/update/check` 都只在网页端用，客户端不改代码
- **IPv6 双栈**（2.6.8，仅跟进文档）：服务端改 `tcp.listen(PORT, '::')` 双栈监听、设置页多列公网 IPv6，`/api/m/info` 多一个 `ipv6Lans` 数组；客户端不改代码
- **调试设备识别**（2.6.12 / 2.6.13）：服务端把 ID 含 `bus-debug` / `busmon` / `monitor` / `mock` / `fake` / `e2e` / `debug`、或名称含「调试」「监控」「测试机」的设备判为调试设备，其回传一律丢弃（2.6.13 放宽判定，修掉调试工具把真实书籍目录写成 `http://debug.local/...`）；`pending` 新增 `debug` 标记、`result` 返回 `ignored:true`。本版客户端提示文案已按新规则同步：命中时通知栏提示改设备 ID / 名称，被忽略按明确失败记录
- **加权路由与封面/简介拆分**（2.6.17 / 2.6.18）：任务分 `book`/`content`/`media` 三类，服务端按隐藏性能分路由、领取锁定 30 秒、在途上限高分 3/低分 2、结果幂等（`duplicate`/`stale`）；2.6.18 修在途泄漏。本端已支持拆分任务 `cover`/`intro`，`submit()` 识别 duplicate/stale 不重试
- **E-ink 墨水屏优化**（2.6.18.1，面向文石/墨案/海信/汉王等常见安卓墨水屏，无厂商 SDK 依赖）：「我的 → 主题模式」选「E-Ink 模式」后，
  关闭 Activity/对话框转场、列表项动画、水波纹、滚动条淡变与边缘回弹，白底黑字，减少残影与全屏刷新；新增 `utils/EInkUtils.kt` 与 `AppTheme.EInk` 主题
- **软总线设备字段说明**（2.6.18.2，仅跟进文档）：上游补充 `/api/bus` 设备字段与调试快照，客户端契约零变化、代码未改
- **软总线按类额度 / 超时建模**（2.6.19 / 上游 3.0.0）：`pending` 下发 `timeoutMs`/`serverTime`，客户端上报 `cores`/`mem`/`inflight`/`supports`；本端按预算收手，封面/简介 7s、bookinfo 9s、默认 20s，老服务端自动回落
- 启动页换成「飞牛阅读」竖版毛笔字；版本号与阅读Pro 同步（5.0.0.1 / 5000001，按服务端 5.0.0 对齐）。本版 5.0.0.1 跟进 FnReader `v4.1.4`（`546d3b4`）与 `v5.0.0`（`d51494b`，main 同提交），服务端升到 `5.0.0`：新增 `GET /api/m/client/update`（只读、免令牌，A4 固定带 `?arch=a4` 取 Android 4 那一包，不带 `arch` 返回 `{variants:[...]}`，字段 `arch/name/version/file/size/sha256/url/fallback/checkedAt`）与服务端取包地址 `GET /api/m/client/apk/a4`（404 时 `code=arch|apk-unavailable`，服务端取不到时 `fallback` 指向 GitHub 原始资产）；设置页新增「检查客户端更新」，展示服务端版本、本机版本、包名、体积、SHA256 与下载地址，「下载安装包」交给系统浏览器，不自建 FileProvider 与安装权限；4.x 服务端没有该端点，只提示「服务端低于 5.0.0」并保持原行为。同时补上未单独发版的 4.1.4：`safeUserDir` 先放行显式允许根再判 `/@app` 黑名单，fnOS `/volN/@appdata` 首次确认缓存位置不再被误拒，全在服务端。上一版 4.1.3.1 仅同步服务端 4.1.1–4.1.3（`/api/m/content` 本地正文直返、toc 合并按回传顺序与 URL 主键去重、重启后 toc 任务重挂、`deviceSecret` 宽限收紧），`/api/m/*` 契约未变，客户端代码零改动。上一版 4.1.0.1 跟随 FnReader 4.1.0（tag `cf1b90b`，main `0817347`）：`/api/m/sync` 新增 `disabledSources`，软总线派发前跳过停用书源；`toc` 任务改为目录缓存合并回传（payload 带 `chapters` 与 `mode=cache-merge`，客户端回传并集 `merged:true`）；本地 PDF 不再跨端同步（`skippedPdf`）；服务端新增 `/api/client/apk`、`/api/client/apk/info` 缓存客户端 APK（本版未接 UI，仍从 GitHub Releases 安装）。4.0.27 的设备密钥认证软总线新增设备密钥认证——首次领任务时服务端签发 `deviceSecret` 且只回一次，客户端落盘后领任务与回传结果都带 `X-Device-Secret`，7 天宽限期过后缺失或密钥不符返回 401 `device-secret-required`，届时本端提示到网页端「设置 → 软总线」删设备重连；状态持久化、事件驱动长轮询、`bus-http.js` 解绑与 4.0.26 的目录分段/书架搜索范围均在服务端与网页端，`/api/m/*` 其余契约未变。上一版 4.0.25.1 跟随 FnReader 4.0.25（tag `5509d82`，main `3a5c126`，仅 `docs/API接口清单.md` +7/−1）：`?token=` 查询串令牌收紧到只对 `/api/m/*` 旧客户端保留，静态页面加 CSP `frame-ancestors 'self'` 与 `nosniff`、`Referrer-Policy`，令牌不入查询串；本端联网层走 `X-Api-Token`，仅 `sources.json`、`booksource` 两个 `/api/m/*` 接口用 `?token=`，兼容收紧，未改联网代码。同时收口封面源迁移：优书网封面停用 → 豆瓣 `subject_suggest`（作者名模糊匹配、无命中取首条、`/s/public/` 换 `/l/public/`、带 `Referer`），旧 yousuu 缓存自动迁移，`doubanio.com` 图床补 Referer 规避 418。封面契约沿用 4.0.20.1，`409 needToc` 沿用 4.0.18.1。

## lean LEDE 更新日志与许愿（1.11 引入，仍在）

`coolsnowwolf/lede` 没有独立 CHANGELOG，它的「更新日志」就是 master 的提交历史，本版把这条源内置成订阅：

- 订阅 `https://github.com/coolsnowwolf/lede/commits/master.atom`（分组「固件」），
  「订阅」里直接看最近提交；「我的 → lean LEDE 更新日志」是快捷入口
- 内置 RSS 解析器补 Atom 支持（`<entry>` / `<link href>` / `<summary>` / `<updated>` ISO 时间），
  否则这种源解析出 0 条
- 「我的 → 给 lean 许愿（GitHub）」：输入框 + 提交，登录后一键 fork lede、建分支、写
  `wishlist/<时间>-<账号>.md` 并向上游开 PR；也可「改发 Issue」
- token 只存本机 SharedPreferences，不进备份；classic token 勾 `public_repo`，
  细粒度 token 需 `Contents` + `Pull requests` 读写，自动 fork 还要 `Repository creation`

## 接入 FnReader（我的 → FnReader 服务器，①–⑧）

服务端 FnReader 2.0.x 起，面板八项与阅读Pro 一致；缓存上传、书源同步已改自动，不再占按钮：

| 项 | 干什么 | 接口 |
| --- | --- | --- |
| ① | 导入书源 | `GET /api/m/sources.json` |
| ② | 全部同步到飞牛书架（新书自动建、重名跳过、封面一起回传） | `POST /api/m/books` + `/api/m/progress/batch` + `/api/m/cover` |
| ③ | 打开飞牛阅读网页 | 内置浏览器（4.0 版地址拼 `/app/legado-web`） |
| ④ | 接入手册 | 内置三份文档 |
| ⑤ | 手机解析待命 | `/api/m/remote/pending` + `/api/m/remote/result` |
| ⑥ | 接入书源桥（一个「飞牛书库」源读完所有） | 服务端生成的单品书源，`/api/m/legado/*` |
| ⑦ | 查看软总线（哪台设备在代理解析） | `GET /api/bus` |
| ⑧ | 传书到飞牛（本机电子书直推，令牌每次现取） | `GET /api/ebook/upload` + `POST /api/m/ebook/upload?name=…` |

后台自动动作（连上即开启，每 5 分钟一轮）：

- **缓存上传**：`POST /api/m/cache`，传 `.nb` 原文，服务端转码落 `cache/<书名>/`；单次上限 30 MB
- **书源双向同步**：首次 `POST /api/m/sources` 合并，之后按 `lastUpdateTime` 增量；不推「全量 + since=0」
  （服务端会当整库快照删源，见 `docs/app回传接受规范.md` §9）

软总线任务类型与超时（手机侧执行）：

| 类型 | 干什么 | 超时 |
| --- | --- | --- |
| `search` | 本机书源搜索，限流时用本机书架同源同名兜底 | 18 s |
| `toc` | 本机书源抓目录 | 18 s |
| `content` | 本机书源抓正文 | 23 s |
| `rank` | 本机书源抓榜单 | 23 s |
| `bookinfo` | 详情规则补简介/封面/作者/分类/字数/最新章节/章数 | 9 s（服务端等 10 s） |
| `cover` | 2.6.17 拆分任务，只回 `coverUrl`；不支持时服务端回退 bookinfo | 20 s（当前 default；服务端等 8 s） |
| `intro` | 2.6.17 拆分任务，只回简介与元数据 | 20 s（当前 default；服务端等 8 s） |

## 与上游的差异

改动都是「降级适配」，业务代码零改动。逐条说明见 [docs/API19移植说明.md](docs/API19移植说明.md)，概览：

- **构建**：`minSdk 19`、`targetSdk 30`、去掉 `versionCode` 对 git 的依赖、固定 v1+v2 签名、限定 32 位 ABI、lint 不阻断构建、`modules/*` 的 minSdk 同步下调
- **裁剪**：移除 Cronet（`lib/cronet/` 整包 + `cronet.json` + `download.gradle`）、移除 Firebase
- **网络**：新增 `Tls12SocketFactory`（4.4 支持 TLSv1.2 但默认不启用，OkHttp 3.x 不会自动打开），`SSLContext` 由 `SSL` 改 `TLS`，Cronet 缺失自动回退 OkHttp
- **框架 API**：TTS 四参 `speak` → `speakCompat`；`ACTION_OPEN_DOCUMENT_TREE` 在 4.4 回退内置文件夹选择器；`android.system.Os`（epub 的 PFD 读取）加 `FileInputStream` 回退
- **清单**：补 `extractNativeLibs` / `usesCleartextTraffic`；对 5 个「清单写 21、实际可用」的三方库做 `tools:overrideLibrary`

## 构建

需要 JDK 17、Android SDK（platform 34 + build-tools 34.0.0）、Gradle 8.3（wrapper 自动下载）。

```bash
# 1) 指向本机 SDK
echo "sdk.dir=/path/to/android-sdk" > local.properties

# 2) 生成自己的签名（仓库不含私钥）
keytool -genkeypair -keystore keystore/yuedu.jks -alias yuedu \
  -keyalg RSA -keysize 2048 -validity 36500 \
  -storepass yuedu2026 -keypass yuedu2026 \
  -dname "CN=FnReader YueDu, OU=Reader, O=FnReader, L=CN, ST=CN, C=CN" -storetype JKS

# 3) 打包
./gradlew :app:assembleAppRelease
# 产物：app/build/outputs/apk/app/release/yuedu_app_<version>.apk
```

签名密码写在 `app/build.gradle` 的 `signingConfigs.yuedu` 里（默认 `yuedu2026`）。

国内网络拉不到 `services.gradle.org` 时，把 `gradle/wrapper/gradle-wrapper.properties` 的
`distributionUrl` 换成 `https\://mirrors.cloud.tencent.com/gradle/gradle-8.3-bin.zip` 即可。

## 装上以后

1. 安装：`adb install -r dist/yuedu_app_*.apk`
2. 导入书源：我的 → 书源管理 → 网络导入（或直接打开 `legado://import/...` 链接）
3. 接飞牛书库：见 [docs/飞牛书库接入.md](docs/飞牛书库接入.md)

## 已知限制（4.4 上可能用不了的功能）

下面这些功能的三方库最低要求 API 21，已用 `tools:overrideLibrary` 放行，
**不影响启动和阅读**，只有真的用到时才会失败：

| 功能 | 原因 |
| --- | --- |
| 用 ExoPlayer 播放音频 / 朗读音频文件 | media3 1.1.1 要求 21+ |
| 扫二维码导入书源 | zxing-lite / camera-scan 要求 21+ |
| zip / epub 压缩包解析（libarchive 路径） | `me.zhanghai.android.libarchive` 要求 21+ |

普通书源阅读（网页 / JSON 书源）、单文件 TXT / EPUB、备份恢复、WebDAV、系统 TTS 朗读均可用。

## 免责

本项目只为让旧设备继续读书，不内置、不捆绑任何书源；书源由使用者自行导入，内容与版权责任自负。
上游项目 [gedoor/legado](https://github.com/gedoor/legado)，遵循其 GPL-3.0 许可；上游 README 见
[docs/上游README.md](docs/上游README.md)。
