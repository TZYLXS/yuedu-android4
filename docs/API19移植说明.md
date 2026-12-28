# API 19 移植说明

底座：`LegadoTeam/legado` tag `3.23.110211`（commit `56c3301dc441c23aaa75bac973943f7469c202be`）。
上游该 tag 是 `minSdk 21 / targetSdk 33 / AGP 8.1.2 / Kotlin 1.9.20 / Gradle 8.3`，本身不能直接降到 19，
下面 21 处改动就是全部差异，**业务逻辑代码没有动**。

## 一、构建脚本

| 文件 | 改动 | 原因 |
| --- | --- | --- |
| `app/build.gradle` | 去掉 `com.google.gms.google-services` 插件 | Firebase 移除后无 `google-services.json` 处理 |
| 同上 | 去掉 `apply from: 'download.gradle'` | 该脚本只在打包时下载 Cronet（见第三节） |
| 同上 | `def name = "legado"` → `def appName = "yuedu"`，`version = "1.0." + releaseTime()` | 产物命名 `yuedu_app_*`，版本号前缀区分移植版 |
| 同上 | 删除 `gitCommits = 'git rev-list HEAD --count'` | CI / 无 `.git` 环境下会直接构建失败 |
| 同上 | `versionCode 10000 + gitCommits` → `19001` | 同上；19001 也标明了 minSdk |
| 同上 | `signingConfigs` 固定为 `yuedu`（`keystore/yuedu.jks`），`v1SigningEnabled/v2SigningEnabled = true`，关闭 v3/v4 | **4.4 只认 v1 JAR 签名**，缺 v1 装不上 |
| 同上 | `minSdk 21` → `19`，`targetSdk 33` → `30` | 目标设备 4.4–5.1 |
| 同上 | `multiDexEnabled true` + `abiFilters 'armeabi-v7a'` | 老设备是 armv7；5 万方法数超 64K |
| 同上 | `applicationIdSuffix '.release' / '.debug'` 删除 | 老设备的包名要与其他机器上安装的一致 |
| 同上 | `minifyEnabled/shrinkResources` → `false` | 4.4 上混淆 + 资源压缩会带来额外的运行期风险，先关掉保稳定 |
| 同上 | `lint { abortOnError false; checkReleaseBuilds false }` | NewApi 只做报告，逐条按报告修 |
| 同上 | `archivesBaseName` / `outputFileName` 改用 `appName` | 与上面的重命名对齐 |
| 同上 | 注释掉 `cronetlib` fileTree、`protobuf-javalite` | Cronet 移除 |
| 同上 | 注释掉 `firebase-bom / analytics-ktx / perf-ktx` | Firebase 要求 API 21+，老设备无 GMS |
| 同上 | 新增 `androidx.multidex:multidex:2.0.1` | 4.4 没有原生 multidex |
| `modules/book/build.gradle` | `minSdk 21` → `19`，`targetSdk 33` → `30` | 否则清单合并直接报 `minSdkVersion 19 cannot be smaller than 21` |
| `modules/rhino1.7.3/build.gradle` | 同上 | 同上 |

## 二、源码

| 文件 | 改动 | 原因 |
| --- | --- | --- |
| `App.kt` | `Application` → `MultiDexApplication` | 4.4 上先装 multidex 再启动 |
| 删除 `app/src/main/java/io/legado/app/lib/cronet/`（11 个文件）与 `assets/cronet.json` | 整包移除 | Cronet 152 需要 API21+；`help/http/Cronet.kt` 是 `Class.forName` 反射 + `runCatching`，类不存在自然回退 OkHttp，无需改代码 |
| 新增 `help/http/Tls12SocketFactory.kt` | 包装 `SSLSocketFactory`，`SDK_INT < 21` 时把 `TLSv1.2` 补进 `enabledProtocols` | **4.4 支持 TLSv1.2 但默认不在启用列表**，OkHttp 4.x 不会自动打开，不处理则大部分 https 书源握手失败 |
| `help/http/HttpHelper.kt` | `.sslSocketFactory(Tls12SocketFactory.wrap(...), ...)` | 挂在 OkHttp 上 |
| `help/http/SSLHelper.kt` | `SSLContext.getInstance("SSL")` → `"TLS"` | 4.4 上 `SSL` 实例默认不带 TLS1.2 |
| `help/TTS.kt` | 新增 `TextToSpeech.speakCompat()`：21+ 走四参 `speak(text, mode, null, id)`，19 走三参 `speak(String, mode, HashMap)` + `KEY_PARAM_UTTERANCE_ID`；两处调用改成 `speakCompat` | 四参 `speak` 是 API21 新增，4.4 上会 `NoSuchMethodError` |
| `ui/file/HandleFileActivity.kt` | `HandleFileContract.DIR` 分支：`SDK_INT < 21` 时直接走内置 `FilePickerDialog`，否则用 SAF `selectDocTree.launch()` | `ACTION_OPEN_DOCUMENT_TREE` 是 API21 才有，4.4 上无法选目录 |
| `modules/book/.../PfdHelper.java` | `android.system.Os`（lseek/fstat/read）拆成 `@RequiresApi(21)` 方法，19 走 `FileInputStream.getChannel()`（position/size/read） | `android.system.Os` 21 才存在；这段是 epub 用 PFD 读取的路径 |
| `res/values/strings.xml` | `app_name` → `阅读` | 应用显示名 |
| `app/src/main/AndroidManifest.xml` | `<application>` 加 `extractNativeLibs="true"` / `usesCleartextTraffic="true"` | 4.4 不会自动解压 so；书源站点大量 http，需允许明文 |
| 同上 | 新增 `<uses-sdk tools:overrideLibrary="com.king.zxing,com.king.camera.scan,com.king.view.viewfinderview,androidx.media3.datasource.okhttp,me.zhanghai.android.libarchive" />` | 这 5 个库清单写 `minSdk 21`，不 override 清单合并过不了；它们只在扫码 / 音频 / 压缩包功能里用到，不影响启动与阅读 |

## 三、验证结果（本机构建）

```
BUILD SUCCESSFUL
app/build/outputs/apk/app/release/yuedu_app_1.0.26.110803.apk   18.6 MB

aapt2 dump badging:
  package: name='io.legado.app' versionCode='19001' versionName='1.0.26.110803'
  sdkVersion:'19'  targetSdkVersion:'30'
  application-label:'阅读'
  native-code: 'armeabi-v7a'

apksigner verify --verbose:
  Verifies
  Verified using v1 scheme (JAR signing): true
  Verified using v2 scheme (APK Signature Scheme v2): true

dex: classes.dex / classes2.dex / classes3.dex / classes4.dex / classes5.dex（5 个）
so : lib/armeabi-v7a/{libarchive-jni, libimage_processing_util_jni, librenderscript-toolkit}.so

lint -appRelease:
  [NewApi] 从 15 条（全部集中在 PfdHelper）修到 0 条
```

> 说明：`lintAppRelease` 在修完 PfdHelper 后复跑时会撞到 lint 自身的一个
> `InvalidProtocolBufferException`（Kotlin metadata 解析 bug，与代码无关），
> 因此最终以 `:modules:book:lintRelease` 的报告为准（`[NewApi]` 0 条）。

## 四、还没做的

- 没有真机复测（手上设备 adb 掉线）。`scripts/verify_device.bat` 可直接在接上 USB 的机器上跑安装 + 启动 + 抓日志。
- API 21 主题属性（`?attr/colorSurface` 之类）没有单独挪 `values-v21`：本 tag 的资源里不存在这类属性，无需处理。
- 4.4 上 `ExoPlayer` 音频、扫码、libarchive 三类功能不可用（见 README「已知限制」）。

## 5.2.0.1（versionCode 5020001）：跟进服务端 5.2.0 软总线优先 X86 与缓存任务页（A4）

- 版本：服务端 `5.2.0` → 客户端 `5.2.0.1` / `5020001`（两仓共用）
- 上游：FnReader `v5.2.0`（`c99c685`，main 同提交），服务端 `5.1.3` → `5.2.0`；本版是 5.1.4～5.2.0 的累计提交
- 服务端 5.1.4：`remote.js` 的 `pending()` 对 Android 设备判断在线 X86，命中直接返回空队列，X86 全部离线才兜底；`busweights.js` 新增 `deviceKind` / `isAndroidDevice` / `hasX86Online`
- 服务端 5.1.5～5.1.10：Web UI 缓存任务页与 `GET /api/toc/tasks`（不属于 `/api/m/*`）、Kindle 主题入口、底部导航修复
- 客户端改动：`FnReaderConfigDialog.showBus()` 识别在线 X86 桌面设备后在面板加一行调度说明，避免把「没任务」当成连接故障
- A4 差异保留：`clientArch()=a4`、`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案
- 契约：`GET /api/m/remote/pending` 响应字段与其余 `/api/m/*` 契约未变，`bus-http.js` 未改
- 自检：badging 5.2.0.1（5020001）、apksigner 通过、无 debuggable、包内日志首条为本版

## 5.1.3.1（versionCode 5010301）：跟进服务端 5.1.2 安全加固与 5.1.3 客户端包定时刷新（A4）

- 版本：服务端 `5.1.3` → 客户端 `5.1.3.1` / `5010301`（两仓共用）
- 上游：FnReader `v5.1.2`（`8dac00b`）、`v5.1.3`（`acba6c8`，main 同提交），服务端 `5.1.1` → `5.1.3`
- 服务端 5.1.2：`realOrResolve` 叶子回溯 realpath、`dav.safeJoin` 改 `path.relative`、更新包安装前复制隔离、下载前 `R_OK`、局域网免登录收窄为 `!mutating`（写请求必须带令牌）
- 服务端 5.1.3：`client-apk.js` 增加 `startScheduler`（默认每 6 小时、`CLIENT_APK_REFRESH_HOURS` 可调），接口字段未变
- 客户端改动：`FnReaderRemote.explain()` 增加 401「仅允许局域网访问」分支，提示补令牌；A4 其余逻辑沿用 5.1.1.1
- A4 差异保留：`clientArch()=a4`、`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案
- 自检：badging 5.1.3.1（5010301）、apksigner 通过、无 debuggable、包内日志首条为本版

## 5.1.1.1（versionCode 5010101）：跟进服务端 5.1.1 客户端包异步下发（A4）

- 版本：服务端 `5.1.1` → 客户端 `5.1.1.1` / `5010101`（两仓共用）
- 服务端变更：5.1.0 出 x86 与 ARM64/x86 共存包、内置 Node22/26 双运行时（送审版同签名）；5.1.1 修 Node22 兜底启动，自动加 `--experimental-sqlite`
- 契约变更：`GET /api/m/client/update` 改为单飞下载 + 流式落盘 + 200MB 上限 + 30 分钟负缓存，首个响应带 `downloading=true` 无 `version`，需轮询；`GET /api/m/client/apk/a4` 未就绪由 404 `apk-unavailable` 改为 503 `apk-downloading`（带 `status`）
- 客户端改动：`ClientUpdate` 增 `fallback / cached / downloading / retryAfter`；`clientUpdate()` 短轮询（8 次 × 2.5s）；设置页 ok / pending / error 三态，未缓存时走 GitHub 直链；A4 保持 `clientArch()="a4"` 等自有差异
- 自检：badging 5.1.1.1（5010101）、apksigner 通过、无 debuggable、包内日志首条为本版

## 5.0.0.1（versionCode 5000001，叠版号）：接入 /api/m/client/update，客户端更新改走服务端

- 版本：服务端 `5.0.0` → 客户端 `5.0.0.1` / `5000001`（两仓共用，`D:\iot\VERSION` 同值），并补上未单独发版的 4.1.4；本版由 4.5.0.1 叠版号而来，代码与之相同
- 上游：FnReader tag `v4.1.4`（`546d3b4`）与 `v5.0.0`（`d51494b`，main 同提交）
- 契约新增：`GET /api/m/client/update`，只读免令牌；`?arch=a4` 取单项，不带 `arch` 返回 `{variants:[...]}`；单项字段 `arch/name/version/file/size/sha256/url/fallback/checkedAt`；下载走 `GET /api/m/client/apk/<arch>`（二进制，404 时 `code=arch|apk-unavailable`）
- 代码改动：`FnReaderRemote.clientUpdate()` 兼容单项与 variants 两种形态，404 视为「旧服务端」返回 null；设置页工具区新增「检查客户端更新」，显示服务端版本 / 本机版本 / 包名 / 体积 / SHA256 / 下载地址，「下载安装包」交给系统浏览器（不自建 FileProvider，不申请安装权限）
- 4.1.4 服务端修复：`safeUserDir()` 先放行显式允许根（自身数据目录、`dataDir/downloads`、`downloadDir`），再判 `/@app` 黑名单；fnOS `/volN/@appdata` 首次确认缓存位置不再被误拒，客户端无改动
- 自检：badging 5.0.0.1（5000001）、apksigner 通过、无 debuggable、包内日志首条为本版；三包体积与 SHA256 见 dist 与基线 §0.3.14

## 4.1.3.1（versionCode 4010301）：仅同步服务端 4.1.1–4.1.3，客户端零改动

- 版本：服务端 `4.1.3` → 客户端 `4.1.3.1` / `4010301`（与 Pro 共用，`D:\iot\VERSION` 同值）
- 上游：main `0817347 → 211d494`，新增 tag `v4.1.1`（`020ce1c`）、`v4.1.2`（`bfae22c`）、`v4.1.3`（`211d494`，与 main 同提交）
- 服务端变化：`/api/m/content` 对本地 md/电子书直返正文（`via`、`markdown`）；toc 合并按客户端回传顺序、URL 主键去重（忽略 `http(s)`、尾斜杠），本地独有章按相邻位置插入；重启后 toc 任务重挂；同书 toc 任务复用 `reused:true`；`deviceSecret` 宽限仅对未携带生效
- 契约核对：`/api/m/*` 路径与参数、回传字段、任务类型与超时、错误码均未变
- 客户端：零改动；A4 差异（`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案）全部保留
- 自检：badging 4.1.3.1（4010301）、apksigner 通过、无 debuggable、包内日志首条为本版；三包体积与 SHA256 见 dist 与基线 §0.3.13

## 4.1.0.1（versionCode 4010001）：跟随 FnReader 4.0.27 软总线设备密钥

- 版本：服务端 `4.0.27` → 客户端 `4.1.0.1` / `4010001`（与 Pro 共用，`D:\iot\VERSION` 同值）
- 上游：main `57d1f06 → 0817347`，新增 tag `v4.0.26`（`2d8e084`，网页端目录 100 章分段、书架搜索范围）与 `v4.0.27`（`dce4114`）、`v4.1.0`（`cf1b90b release(v4.1.0): batch enable, disabledSources, toc merge, offline lock, pdf sync skip, apk cache`）；main 到 `0817347`（`docs: 4.1.0 apk cache + sync fields`）
- 协议变更（deviceSecret）：首次 `GET /api/m/remote/pending` 即 hello，服务端为该设备生成 24 字节 hex 密钥并仅在首次响应返回 `deviceSecret`；此后 `pending`、`result` 均校验请求头 `X-Device-Secret`（`result` 的 deviceId 取 `body.deviceId || x-device-id`），响应另带 `deviceSecretRequired`、`legacySecret`
- 宽限与失败：设备无密钥按 legacy 放行；密钥不等时自 `secretAt` 起 `LEGADO_BUS_SECRET_GRACE_MS`（默认 7 天）内仍放行并置 `legacySecret`；超期返回 HTTP 401 `{"error":"设备密钥无效或缺失","code":"device-secret-required","needDeviceSecret":true}`
- 长轮询：`wait` 上限 30s（默认 10s）、`limit` 1–20（默认 5），由 `notifyWaiters()` 事件唤醒，不再 800ms 扫描；设备/任务/完成记录持久化到 `<dataDir>/bus-state.json`（0600、400ms 去抖、退出 flush）；总线 HTTP 拆到 `bus-http.js`；`DEVICE_STALE_MS` 由 24h 放宽到 7 天
- 客户端：`FnReaderRemote.Pending` 增 `deviceSecret`/`deviceSecretRequired`/`legacySecret`，`poll()`、`submit()` 增密钥并下发 `X-Device-Secret`；`FnReaderBridgeService` 领到即落盘 `fnReaderDeviceSecret`，检索结果、电子书、按需补章三处回传全带；401 且 `code` 含 `device-secret` 时提示到网页端「设置 → 软总线」删设备重连
- 4.1.0 协议（disabledSources）：`GET /api/m/sync` 增 `disabledSources`，客户端软总线派发前命中即跳过
- 4.1.0 协议（toc 缓存合并）：任务 payload 带 `chapters` 与 `mode:"cache-merge"`，客户端回传并集 `{chapters,normalized:true,merged:true}`，服务端按 `url`/`title` 去重后写回
- 4.1.0 协议（PDF）：`shelf` 不含本地 PDF，推 PDF 计入 `skippedPdf`；客户端推书与批量进度两处跳过 PDF
- 4.1.0 协议（APK 缓存）：新增 `/api/client/apk`、`/api/client/apk/info`，客户端本版未接 UI，仍从 GitHub Releases 安装
- 未跟进：`/api/content` 的 `p0`/`pn` 分段仍未接（4.0.19 起服务端支持），仍整章取
- 自检：badging 4.1.0.1（4010001）通过、apksigner 签名校验通过、无 debuggable、包内日志首条为本版；三包体积与 SHA256 见 dist 与基线 §0.3.11

## 4.0.25.1（versionCode 4002501）：跟随 FnReader 4.0.25 鉴权收紧，并收口封面源迁到豆瓣

- 版本：服务端 `4.0.25` → 客户端 `4.0.25.1` / `4002501`（与 Pro 共用，`D:\iot\VERSION` 同值）
- 上游：main `218bdcd → 3a5c126`，`5509d82`（空提交，tag `v4.0.25`）与 `3a5c126 docs: 4.0.25 title/security/libatomic`；代码树仅 `docs/API接口清单.md` +7/−1
- 服务端变化：`?token=` 查询串令牌只对 `/api/m/*` 旧客户端保留；静态页面加 `Content-Security-Policy: frame-ancestors 'self'`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: same-origin`；令牌不再出现在网页与配置接口查询串
- 契约核对：`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 未变；`/api/m/*` 路径参数、回传字段、超时、错误码未变
- 联网层：未改。`FnReaderRemote` 全走 `X-Api-Token`；仅 `/api/m/sources.json`、`/api/m/booksource` 用 `?token=`，属保留的过渡通道
- 封面源迁移：优书网 `api.yousuu.com` 停用 → 豆瓣 `book.douban.com/j/subject_suggest`（作者名模糊匹配、无命中取首条、`/s/public/`→`/l/public/`，带 `Referer`）；`BookCover` 旧 yousuu 缓存自动迁移、空串视为无封面；`AnalyzeUrl` 对 `doubanio.com` 补 Referer 规避 418
- A4 差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；minSdk 19 / target 30 与 MultiDex 不变
- 自检：badging（`io.legado.api19`、4002501、4.0.25.1、armeabi-v7a、sdk 19/30）、签名、无 debuggable、包内日志首条均通过
## 4.0.24.2（versionCode 4002402）：仅同步服务端发布签名工具链（客户端无改动）

- 版本：服务端仍 `4.0.24`，客户端 `4.0.24.1 → 4.0.24.2` / `4002402`（与 Pro 共用，`D:\iot\VERSION` 同值）；同一服务端版本不重复使用 4.0.24.1，按构建位递增
- 上游：main `b40b793 → 218bdcd`，新增 `ab2b0eb docs: signing and release checklist`、`218bdcd build: fnpack 1.3.4 signing, setup script, ignore dev key`；无新 tag，`v4.0.24` Release 于 2026-12-05T04:27:30Z 按新签名流程重发
- 服务端变化：`tools/build-fpk.sh` / `tools/build-debug.sh` 强制开发者证书签名（无证书默认拒绝打包，`FNREADER_ALLOW_UNSIGNED=1` 仅本地调试）；新增 `tools/setup-signing.sh` 与 `docs/签名与发布.md`；`.gitignore` 忽略开发私钥
- 客户端改动：**无**。`FnReaderConfigDialog.kt`、`FnReaderRemote.kt`、`FnReaderBridgeService.kt` 与 4.0.24.1 逐字节相同
- A4 差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；minSdk 19 / target 30 与 MultiDex 不变
- 契约核对：`server.js` 未改；`/api/m/*` 路径与参数、回传字段、鉴权、超时、错误码均未变；`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 无变化；`409 needToc` 语义不变
- 自检：badging（`io.legado.api19`、4002402、4.0.24.2、armeabi-v7a、sdk 19/30）、签名、无 debuggable、包内日志首条均通过
## 4.0.24.1（versionCode 4002401）：仅同步服务端版本（4.0.21–4.0.24，客户端无改动）

- 版本：服务端 `4.0.24` → 客户端 `4.0.24.1` / `4002401`（与 Pro 共用，`D:\iot\VERSION` 同值）
- 上游：`v4.0.24`（Latest，`d9fbf12`，2026-12-01T19:44:55Z）`release(v4.0.24): 4.0.24 加书即预热目录`，文档提交 `b40b793`；中间连发 `v4.0.21`（`ff01181`）、`v4.0.22`（`bcf7c84`）、`v4.0.23`（`b3fe322`）
- 服务端变化：4.0.21 的 P0/P1/P2（更新包白名单与自动安装默认关闭、SSRF、请求池与预取限流、目录 SWR、段落级进度、失败重试、目录分页、键盘翻页、`POST /api/cache/book`、`/api/image` 代理、登录令牌 timing-safe + IP 限流、进度改存 `progress.json`）；4.0.22 修 `/api/health` 崩溃；4.0.23 书架发起 TOC（下发 `toc` 任务）；4.0.24 加书即预热目录
- 客户端改动：**无**。`FnReaderRemote.kt`、`FnReaderAutoSync.kt`、`FnReaderBridgeService.kt` 与 4.0.20.1 一致；`toc` 任务已支持（18s 超时、独立双线程队列）
- A4 差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；minSdk 19 / target 30 与 MultiDex 不变
- 契约核对：`/api/m/toc`、`/api/m/content`、`/api/m/sync`、`/api/m/cover`、`/api/m/bus` 与 4.0.20 一致；`/api/m/books`、`/api/m/progress/batch` 响应字段未变；`409 needToc` 语义不变
- 自检：badging（`io.legado.api19`、4002401、4.0.24.1、armeabi-v7a、sdk 19/30）、签名、无 debuggable、包内日志首条均通过
## 4.0.20.1（versionCode 4002001）：跟进 4.0.20 封面契约（绝对 coverUrl + 封面接口加固）

- 版本：服务端 `4.0.20` → 客户端 `4.0.20.1` / `4002001`（与 Pro 共用，`D:\iot\VERSION` 同值）
- 上游：`v4.0.20`（`0552310`，2026-12-01T14:29:04Z），`release(v4.0.20): cover hardening + sync absolute cover`
- 契约变化：`/api/m/sync?full=1` 的 `shelf[].coverUrl` 改绝对地址（响应另带 `base`）；封面接口 `coverVer` 只收安全整数、JSON 与二进制两条路径统一 8 MB（`413 too-large`）、按魔数只收 png/jpeg/webp/gif（`400 cover-mime`）、书不在书架 `400 book-not-found` 不落盘、只删本书旧封面、`/api/covers` 加 `nosniff`
- 代码（与 Pro 同构）：`FnReaderAutoSync.absCover()` 归一封面地址（绝对透传、相对补 `serverBase`）+ 纠正本地历史相对地址；`FnReaderRemote.explain()` 补 413/400 三条封面错误码提示
- A4 自有差异保留：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；minSdk 19 / target 30 与 MultiDex 不变
- 自检：badging（`io.legado.api19`、4002001、4.0.20.1、armeabi-v7a、sdk 19/30）、签名、无 debuggable、包内日志首条均通过
## 4.0.19.1（versionCode 4001901）：仅同步服务端版本（4.0.19 单章分段 p0/pn）

- 版本：服务端 `4.0.19` → 客户端 `4.0.19.1` / `4001901`（与 Pro 共用，`D:\iot\VERSION` 同值）
- 上游：`v4.0.19`（`80072ea`，2026-12-01T10:59:07Z），改动集中在 `legado-web`：`server.js`（`/api/content` 分段）、`web/app.js`、`web/index.html`、`manifest`、三份更新日志
- 客户端改动：**无**。`FnReaderRemote.kt`、`FnReaderAutoSync.kt`、`ReadBookViewModel.kt` 与 4.0.18.1 一致
- A4 差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案
- 契约核对：`/api/content` 的 `p0`/`pn` 可选，不传即老行为；`/api/m/*` 全部未变，`409 needToc` 语义不变
- 自检：单包 badging / 签名（v1+v2）/ 无 debuggable / 包内日志首条均通过
## 4.0.18.1（versionCode 4001801）：目录 needToc 自动重试

- 上游：服务端 `v4.0.18`（tag `93272eb`，2026-12-01T10:36:59Z）——超长单章线性拼接、书源解析全下放 worker + 30 秒单任务超时、失败书 10 分钟冷却
- 契约：目录没解析好时 `/api/m/toc`、`/api/m/content`（含 `/api/m/legado/*`）由 `502` 改为 `409` + `{error,needToc:true,retryAfter}`
- 代码（与阅读Pro 同构）：`FnReaderRemote.probeToc` / `needTocText`（409 needToc 说人话）；`FnReaderAutoSync.handleLoadTocError` 在加载目录失败时探测服务端，按 `retryAfter`（3–600 秒）自动重试，目录已就绪则立刻重新加载；`ReadBookViewModel.loadChapterList` 接入该分支
- A4 差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案未动
- 版本：服务端 `4.0.18` → 客户端 `4.0.18.1` / `4001801`
## 4.0.17.1（versionCode 4001701）：手动换封面同步到服务端与 Web

- 上游：服务端 `v4.0.17`（tag `62fc680`，1122 已升级），按本端需求单实现封面版本化
- 契约：`POST /api/m/cover` 与 `/api/m/books` 内嵌 `coverData` 接受可选 `coverVer`；文件名 `sha1(bookUrl+"|"+coverVer)`；响应回 `coverVer`；`GET /api/books` 新增 `coverAt` / `coverSource`
- 代码（与阅读Pro 同构）：`FnReaderAutoSync.coverSourceOf`（`customCoverUrl` 优先）、`coverSig` 指纹与 `scheduleCoverPush`；`pushCovers` 与内嵌封面带 `coverVer`；补封面条件放宽为「服务端缺 或 本机换过」
- 版本：服务端 `4.0.17` → 客户端 `4.0.17.1` / `4001701`
## 4.0.16.1（versionCode 4001601）：本地书墓碑双向同步与设备归属

- 上游 `v4.0.16`（`4e37042e`，2026-12-01T00:29:37Z）与 main `fee48296`
- 契约：`docs/APP同步接口.md` §20 —— 本地书墓碑（`skippedDeleted` / `force:true`）与 `x-device-id` → `addedBy`
- 代码：与 Pro 逐条对齐（`FnReaderAutoSync` 墓碑方法、`pushBooks` / `pushProgress` 的 `force` 与 `skippedDeleted`、`FnReaderRemote.deviceHeaders`、配置页「恢复已删的书」），A4 自有差异（`/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` path 分支、negativeButton 文案）保持不动
- 版本：服务端 `4.0.16` → 客户端 `4.0.16.1` / `4001601`
## 4.0.15.1（versionCode 4001501）：仅同步服务端 4.0.14–4.0.15，无客户端代码改动

- 上游 `v4.0.14`（`79fb9f31`）、`v4.0.15`（`4d79f8fe`，main，2026-11-30T01:33:34Z），与 Pro 逐条对齐
- 改动全在 Web/服务端：墓碑宽松书名匹配（`normName`/`matchesName`/`removeByName`）、自动加书改用 `matchesName`、显式加书清同名墓碑、换源弹窗兼容事件对象
- 客户端判定：`docs/APP同步接口.md` 未变，`/api/m/*` 契约零变化 —— 本版无客户端代码改动
- 版本：服务端 `4.0.15` → 客户端 `4.0.15.1` / `4001501`
## 4.0.13.1（versionCode 4001301）：仅同步服务端 4.0.11–4.0.13，无客户端代码改动

- 上游 `v4.0.13`（`bb317e0d`，2026-11-30T01:07:58Z），以及其前的 `v4.0.12`（`6acfbf05`）与 `v4.0.11`（绑定收紧，未单独打 tag），与 Pro 逐条对齐
- `docs/APP同步接口.md` 未变 50,153 B，`/api/m/*` 契约零变化；本端不传 `bookUrl/tocHash/complete`，不受代理 md 绑定收紧影响
- 服务端修复集中在 `server.js`（墓碑、`localMd` 回退、`complete=0` 判定前移），`web/index.html` 与 `manifest` 仅 Web UI
- 版本：服务端 `4.0.13` → 客户端 `4.0.13.1` / `4001301`
- 产物：`dist/yuedu_app_4.0.13.1.apk`（armeabi-v7a，v1+v2 双签）
## 4.0.10.1（versionCode 4001001）：`.nb` 改由客户端本地转 Markdown

- 上游 `v4.0.10`（main `2a38f00`）与 Pro 逐条对齐；`v4.0.9`（`a513420e`）的代理 md 按 TOC 绑定、`v4.0.10` 的 `complete=0` 保护都只作用于带 `complete` 参数的代理上传，本端 `POST /api/m/ebook/upload` 不传该参数，契约零变化
- 客户端：新增 `app/src/main/java/io/legado/app/model/FnReaderNb.kt`（与 Pro 逐字节一致，4934 B），按上游 `nb.js` 同构解析 `FNBK1\0\0\0` magic + int32LE version + int32LE gzip 标志 + 40 字节 bookId + payload（gzip / 未压缩双支持），拼 `# 书名` / `> 来源` / `> 地址` / 逐章 `## 标题`
- 客户端：`FnReaderConfigDialog.startUploadEbook` 判定 `.nb` 后先本机转 md，再以 `<书名>.md` 走原上传；上传长度取 md 字节数；完成提示分流「已转 Markdown 上传」+「N 章 / M 字」
- 验证：与 Pro 共用同一份 gzip / 未压缩样本，输出与服务端 `nb.js` 基准逐字节一致（357 B / 4 章 / 47 字）
- 版本：服务端 `4.0.10` → 客户端 `4.0.10.1` / `4001001`
- 产物：`dist/yuedu_app_4.0.10.1.apk`（armeabi-v7a，v1+v2 双签）

## 4.0.8.1（versionCode 4000801）：跟进 4.0.8 传书改传整本 md

- 上游 `v4.0.8`（main `92ef5898`）与 Pro 逐条对齐；`docs/APP同步接口.md` 未变 50,870 B，`docs/电子书解析引擎接入.md` 新增「客户端直接上传 Markdown（替代 .nb，4.0.8+）」
- 客户端：`FnReaderRemote.postEbookFile` 按扩展名给 `Content-Type`（`.md/.markdown` → `text/markdown`）；`UPLOAD_MIMES` 补 `text/markdown`、`text/x-markdown`；入口文案改为「md 最稳，nb 由服务端转换」
- 客户端：完成提示按真实状态分支（`duplicate` → 未重复上传；`sha1` 空 → 未入库、建议改传 `.md`）
- 版本：服务端 `4.0.8` → 客户端 `4.0.8.1` / `4000801`
- 产物：`dist/yuedu_app_4.0.8.1.apk`（armeabi-v7a，v1+v2 双签）
## 4.0.7.1（versionCode 4000701）：仅同步服务端 4.0.7

- 上游 `v4.0.7`（main `c2daa33`）合并 4.0.6；`/api/m/search` 仅调整返回顺序、字段不变；服务端改动全在 Web UI
- 客户端无代码改动，与 Pro 同步版号；A4 自有差异未动
- 版本：服务端 `4.0.7` → 客户端 `4.0.7.1` / `4000701`
- 产物：`dist/yuedu_app_4.0.7.1.apk`（armeabi-v7a，v1+v2 双签）

## 4.0.5.2（versionCode 4000502）：传书格式改跟服务端 formats

- 上游未变（FnReader `v4.0.5` / main `b584ce3`，2026-11-29T21:45:30Z），与 Pro 逐条对齐
- 客户端：`FnReaderRemote` 改用 `allowedUploadExts(info)` 读服务端 `formats`，`LOCAL_UPLOAD_EXTS` 作回落；4.0.5.1 的 `.nb→md` 回显分支由此可达；A4 自有差异（`/app/legado-web`、`serverBase` path 分支、`negativeButton` 文案）未动
- 版本：服务端 `4.0.5`（未变）→ 客户端 `4.0.5.2` / `4000502`
- 产物：`dist/yuedu_app_4.0.5.2.apk`（armeabi-v7a，v1+v2 双签）

## 4.0.5.1（versionCode 5000001）：跟进 §18 鉴权与访问模式

- 上游 `v4.0.3` → `v4.0.4` → `v4.0.5`（main `b584ce3`，2026-11-29T21:45:30Z）；`docs/APP同步接口.md` 49,875 → 50,870 B，新增 §18「鉴权与访问模式（4.0.3+）」；`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 未变
- §18 要点：默认 `accessMode=wan` 必须登录、`lan` 仅私网免登录；`GET /api/config` 不再返回 `uploadToken`；上传令牌与读写令牌分离（`X-Upload-Token`）
- 客户端：与 Pro 逐条对齐——`FnReaderRemote.explain()` 401 登录门禁分支、传书 `.nb` 转 md 回显；A4 自有差异（`/app/legado-web`、`serverBase` path 分支、`negativeButton` 文案）保持不变
- 版本：服务端 `4.0.5` → 客户端 `4.0.5.1` / `5000001`
- 产物：`dist/yuedu_app_4.0.5.1.apk`（armeabi-v7a，v1+v2 双签）

## 4.0.2.1（versionCode 4000201）：跟进 §17.9 扫码接入

- 上游 `v4.0.0` → `v4.0.2`（main `05ea98587`）：二维码 payload 改为一次性 `pairToken`（10 分钟、单次、按 IP 限流），换令牌走 `POST /api/connect/pair`；`/api/bus` 增加服务端 `score`
- 客户端与 Pro 逐条对齐：设置 → 手机解析 新增「扫码接入」（复用 `ui/qrcode/QrCodeActivity`），`FnReaderRemote.pair()` 换令牌并区分 403 / 429 / 404；保留本端自有差异（`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案）
- 版本：服务端 `4.0.2` → 客户端 `4.0.2.1` / `4000201`
- 产物：`dist/yuedu_app_4.0.2.1.apk`（armeabi-v7a，v1+v2 双签）

## 3.4.8.1（versionCode 3400801）：同步服务端 3.4.8，仅升版无客户端改动

- 上游 `v3.4.8`（`0f5869b`）：软总线设备 TTL 清理（24 小时无心跳剔除）+ `POST /api/bus/device` 手动移除；TRE 自动发现纳入软总线设备候选（`windows/tre@ip:port`）
- 并入 `v3.4.7`（`478bd10`）：修电子书扫描误清理（扫描根目录位于 `downloads/ebook` 时不再误删重登记）
- 并入 `v3.4.6`（`f691550`）：设置页 Chrome 风格布局；TRE 自动发现（扫 8790 + 历史 + 手动优先），新增 `/api/tre/discover`
- 契约核查：`docs/APP同步接口.md` 逐字节未变，本版无客户端代码改动
- 版本：服务端 `3.4.8` → 客户端 `3.4.8.1` / `3400801`
- 产物：`dist/yuedu_app_3.4.8.1.apk`（armeabi-v7a，v1+v2 双签）

## 3.4.5.1（versionCode 3400501）：同步服务端 3.4.5，仅升版无客户端改动

- 上游 FnReader `v3.4.5`（main `405a553`，published 2026-11-29T18:49:13Z）：TRE 远端解析接入（服务端侧）；同期并入 `v3.4.4`（`257928d`）Markdown 阅读完善
- 契约核查：`docs/APP同步接口.md` 48,212 B 与 3.4.3 版逐字节一致，`/api/m/*` 未变，本版无代码改动，A4 自有差异（openWebShelf、rawServer、serverBase path 分支、negativeButton 文案）原样保留
- 版本：服务端 `3.4.5` → 客户端 `3.4.5.1` / `3400501`
- 产物：`dist/yuedu_app_3.4.5.1.apk`（armeabi-v7a，v1+v2 双签）
## 3.4.3.1（versionCode 3400301）：同步服务端 3.4.3，正文回传增补 markdown

- 上游 FnReader `v3.4.3`（main `2c033cc`，published 2026-11-29T17:43:45Z）：阅读界面改 Markdown 排版，`/api/content` 在 `paragraphs` 之外新增 `markdown`
- 协议新增 §17.8：`paragraphs` 保持 `{k:'p',t}` / `{k:'img',t}` 不变；`markdown` 为同一章 Markdown 拼接（段落空行，图片 `![原页](/api/…)`）；旧客户端忽略该字段不受影响
- 客户端改动：`FnReaderRemote.content` 回传新增 `markdown`（非空行按空行拼接），与 Pro 同口径；A4 自有差异（`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案）未动
- 版本：服务端 `3.4.3` → 客户端 `3.4.3.1` / `3400301`
- 范围说明：Markdown 渲染在服务端阅读页，客户端只补字段；API 19 设备排版不受影响
## 3.4.2.2（versionCode 3400202）：修「检查更新」永远提示已是最新

- 现象：旧版（3.2.0.1 / 3.3.5.1）点「检查更新」恒提示「已是最新版本」，而远端最新已是 `v3.4.2.1`
- 根因：`AppUpdateGitHub.versionCodeOf()` 次版本乘 `10000`，`build.gradle` 的 versionCode 次版本乘 `100000`（`3.4.2.1 → 3400201`），解析值恒小于当前 versionCode
- 修复：`大版本*1000000 + 次版本*100000 + 修订*100 + 构建`，与 `build.gradle` 同口径；A4 与 Pro 同步改，A4 自有差异（`/app/legado-web`、`rawServer`、`serverBase` path 分支、`negativeButton`）未动
- 验证：json-path 2.8.0 探针复算 `versionCodeOf("v3.4.2.1") = 3400201` > `3300501`（3.3.5.1），可正常提示更新
- 版本：服务端仍 `3.4.2`，客户端构建号 `3.4.2.2` / `3400202`；已装旧版需手动下载一次才能升上来

## 3.4.2.1（versionCode 3400201）：同步服务端 3.4.2，本地书绑定回执

- 上游 FnReader `v3.4.1`（main `fa03949`）；服务端实际运行 `3.4.2`，API 与 `3.4.1` 一致
- 协议新增 §17.2.2：`/api/m/books`、`/api/m/progress/batch` 接受 `localFile`/`fileName`，绑 `ebook://<sha1>` 或登记 pending，响应带 `bound`/`pending`
- 客户端改动：`pushBooks`/`pushProgress` 返回 `[added|updated, bound, pending]`，摘要新增「已绑定 N 本、待扫描 M 本」；A4 同步补上「本地书 N 本」摘要行
- A4 自有差异未动：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案
- 版本按「服务端版号 + 0.0.0.1」：`3.4.2` → `3.4.2.1` / `3400201`（3.4.0.1 为过渡版，已由 prune 清退）

## 3.3.5.1（versionCode 3300501）：同步服务端 3.3.5，书源分页与本地书回传

- 上游 FnReader `v3.3.5`（main `7adf7fe`）；`docs/APP同步接口.md` 新增 §17.2.1，`/api/m/*` 无新增必填字段
- 书源同步分页循环（`nextSince`/`truncated`），`pull` 改字段级合并，保留本地启用/分组/排序/响应时间
- 本地书（txt/epub/pdf）进度回传带 `localFile`/`fileName`，服务端扫 ebook 目录按文件名绑定
- A4 自有差异保持：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案
- 版本按「服务端版号 + 0.0.0.1」：`3.3.5` → `3.3.5.1` / `3300501`

## 3.2.0.1（versionCode 3200001）：同步服务端 3.2.0，菜单重设计与 E-Ink 崩溃修复

服务端 `3.1.4 → v3.2.0`（main `4392041`），客户端 `/api/m/*` 契约未变。本版与阅读Pro 同构，并保留 A4 自有差异：

- `docs/APP同步接口.md` 仅新增「多客户端 / 多书源并发合并（0.1.25+）」说明：同书按 workId 归并、章节取并集、同章不同正文保留 variants、`raw/<srcHash>/` 分开存放、响应字段 `sources/added/merged/duplicates/splitMismatch` 沿用现有契约；无新增客户端必填字段
- `docs/软总线路由与权重.md`、`docs/AI构建指南.md` 在 v3.2.0 未变化
- 服务端 3.2.0 主要变更：多源缓存合并、新增「书籍」页与本地 `.nb` 缓存清单、设置页重排、IPv6 独立成行、书源导入链接修复、增量哈希/流式导出/Python 池扩核、修复阅读接入详情 404
- 客户端本版：FnReader 同步通知分道、同步记录页、空书源过滤；配置菜单改分组列表（IP/TOKEN 弹框、TOC/TRE 滑动开关、单行动作与进度框）
- A4 修复：E-Ink 优化不再调用 `isScrollbarFadingEnabled=false`，改为直接关闭垂直/水平滚动条，避免无 drawable 的 `ScrollCache` 在首绘时对 null `ScrollBarDrawable` 调 `mutate()` 崩溃
- A4 保留 `openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支与 `negativeButton` 文案
- 版本按「服务端版号 + 0.0.0.1」：`3.2.0` → `3.2.0.1` / `3200001`

## 3.1.4.1（versionCode 3010401）：同步服务端 3.1.4，修复书源 404 永久跳过

服务端从 `3.0.10` 连发到 `v3.1.4`（tag/main `b230d8e`），客户端 `/api/m/*` 契约未变。本版与阅读Pro 同构，并保留 A4 自有差异：

- 3.1.0–3.1.4：TOC 规范化转 Python，兼容 Python 3.9 / `vendor39`；电子书扫描跳过 cache/covers/tmp；清理失效书架条目；`linkLocalEbooksToShelf` 在索引为空时先清幽灵书再补索引
- `docs/APP同步接口.md` blob 仍为 `f4b8c9f957a1d609eb0a231123fadaa196ec5644`；`docs/软总线路由与权重.md` 仅新增服务端回传解析容错说明，无新增客户端必填字段
- 客户端修复：`FnReaderAutoSync.runSources` 遇 404 改为 6 小时时间戳退避，成功同步后清除标记；旧值 `1` 自动按过期处理
- 新增 `docs/客户端书源反向同步.md`：`POST /api/m/sources`、`GET/POST /api/m/sources/sync`、5 分钟自动同步与验收步骤
- A4 保留 `openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支与 `negativeButton` 文案
- 版本按「服务端版号 + 0.0.0.1」：`3.1.4` → `3.1.4.1` / `3010401`

## 3.0.10.1（versionCode 3001001）：同步服务端 3.0.10，无客户端代码改动

服务端从 `3.0.8` 连发到 `v3.0.10`（tag `255c51c`）。本版与阅读Pro 同构，仅同步服务端版号：

- `3.0.9`：TXT 导出改用一次性独立 Python 进程，60s 硬超时，超 4000 章回 JS；stdin EPIPE 不再触发 uncaughtException
- `3.0.10`：启动脚本依次探测 `nodejs_v22/v24/v20/v26` 与系统 node，逐个 `node -v` 校验，跳过损坏运行时，修复全新安装启动失败
- `docs/APP同步接口.md` blob 仍为 `f4b8c9f957a1d609eb0a231123fadaa196ec5644`，`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 未变，`/api/m/*` 契约不变
- A4 的 6 类回传、软总线、封面/书源/缓存通道沿用 3.0.2.1
- 版本按「服务端版号 + 0.0.0.1」：`3.0.10` → `3.0.10.1` / `3001001`

## 3.0.8.1（versionCode 3000801）：同步服务端 3.0.8，无客户端代码改动

服务端从 `3.0.2` 连发到 `v3.0.8`（tag `eb15a61`）。本版与阅读Pro 同构，仅同步服务端版号：

- 书城兜底：缺封面/简介/评分自动补全（Web 端 `/api/books/enrich`）
- TXT 导出：单本/书架批量交 Python `export_txt`；导出全部改异步任务，新增 `/api/export/books-txt/status`
- TOC 客户端代理解析保持最高优先级；引擎探测带超时、Java/Python 后台启动
- `docs/APP同步接口.md` 与 `/api/m/*` 契约未变；A4 的 6 类回传、软总线、封面/书源/缓存通道沿用 3.0.2.1
- 版本按「服务端版号 + 0.0.0.1」：`3.0.8` → `3.0.8.1` / `3000801`

## 3.0.2.1（versionCode 3000201）：按 3.0.x 客户端适配清单补齐自动回传

服务端已到 `3.0.2`，本版与阅读Pro 同构，按 `3.0.x更新与客户端适配清单.md` 补齐自动化回传：

- 加书/改书：`Book.save()` 后 2 秒防抖 `POST /api/m/books`；
- 阅读进度：`ReadBook.saveRead()` 后 3 秒防抖 `POST /api/m/progress`，服务层每轮再按水位批量 `/progress/batch`；
- 封面：新增独立 `POST /api/m/cover`，`{bookUrl,mime,data:"data:image/...;base64,..."}`，单张 8 MB，404 自动停用；
- 书源：自动同步带本机快照与 `deleted` 队列，旧书源 `lastUpdateTime<=0` 自动补时间戳；
- 自动补书：本机有、服务端没有的书按书名归一化去重后回传，同名不同源跳过；
- 版本号按「服务端版号 + 0.0.0.1」对齐为 `3.0.2.1` / `3000201`。

## 2.6.30.1（versionCode 2063001）：软总线 2.6.19 / 上游 3.0.0 协议跟进

上游 `78231d1`（3.0.0）把软总线升级为「按类额度 + 超时建模」，本版有真实代码改动（与阅读Pro 同构）：

- `FnReaderRemote.Job` 增加 `timeoutMs`，`poll()` 上报 `cores` / `mem` / `inflight` / `supports`；
- `FnReaderBridgeService` 新增 `budgetOf(job)`，按服务端预算收手（留 500 ms、不低于 3 秒）；
  `cover` / `intro` 独立 7 秒预算，不再落默认 20 秒；
- A4 的并发值仍固定：`searchConcurrency=2`、`tocConcurrency=1`、`infoConcurrency=1`，
  上报 `inflight` 即三者之和；
- 版本号重定为 `2.6.30.1`（2063001），避免按旧规则算出 2.6.3.1 被判降级。

## 2.6.18.2（versionCode 2061802）：仅跟进文档，无代码改动

上游 `ecf0408..c3922a3` 只有两份文档提交（`6bfdbdc6`、`c3922a35`），修改 `AGENTS.md` 与 `docs/软总线调试APK.md`：

- `AGENTS.md` 新增上游环境专用的工具调用约定，不影响本客户端代码或接口。
- `docs/软总线调试APK.md` 新增 §6.3，明确 `GET /api/bus` 的设备字段 `id`、`name`、`model`、`version`、`lastSeen`、`handled`、`enabled`、`debug`、`online`、`idle`，以及顶层 `pending`、`recent`、`usage`；这些是面板⑦的只读信息，现有调用无需调整。
- 三份重点文档的 blob SHA 与 2.6.18 基线一致；`/api/m/*` 路径、字段、鉴权、任务类型、超时全部未变，A4 的 2 条检索线程与 E-ink 优化保持原样。
- 文档口径同步校正：`cover` / `intro` 没有独立 `timeoutOf` 分支，当前实际落 default **20 秒**；`bookinfo` 仍为 9 秒。本版只修正文档，不改代码。

## 2.6.18.1（versionCode 2061801）：跟进加权路由，新增 cover/intro 与幂等识别

服务端 2.6.17 / 2.6.18（`b639ec2..ecf040`）把软总线升级为加权路由，本版有真实代码改动；同时新增 E-ink 墨水屏优化。

- **2.6.17 机制**：任务分 `book`（search/toc/rank）、`content`（content/ebook）、`media`（cover/intro/bookinfo）三类；
  设备隐藏性能分 0–100（初始 50，成功 +4、失败 −8、>8s 再 −2，不对外暴露），高分（>=55）可领全部类、在途上限 3，
  低分（<55）只领 media、上限 2；无高分设备在线时自动放开全部任务。领取即锁定 30 秒；权重计算独立成纯函数 `busweights.js`，异常降级。
- **2.6.18 修复**：在途数按实际锁定任务重算，修掉 inflight 泄漏卡死设备；隐藏分从 `/api/bus` 移除，新增 `highScore`/`lowScore` 计数。

本端落实（`FnReaderRemote.kt` + `FnReaderBridgeService.kt`）：

- 新增 `cover` / `intro` 任务，payload 与 bookinfo 相同 `{bookUrl, source, name, author}`：抽出 `fetchMediaBook()`，
  bookinfo/cover/intro 共用同一次 `WebBook.getBookInfoAwait`；`cover()` 只回 `{coverUrl}`，`intro()` 回简介与元数据，
  拿不到的字段省略；不支持时服务端自动回退 bookinfo。
- `submit()` 识别幂等字符串态：`ok:"duplicate"`/`"stale"` 正常返回不重试，`ignored` 仍按调试设备失败抛出。
- 队列路由：`bookinfo`/`cover`/`intro` 统一进 info 队列；本端保持低性能机口径（检索 2 线程、简介 1 线程），超时不变（18/18/23/23/9 秒）。

E-ink 墨水屏优化（无厂商 SDK 依赖，通用方案）：

- 新增 `utils/EInkUtils.kt`：递归遍历视图，关闭 RecyclerView 项动画、所有可滚动 View 的过度滚动（边缘回弹光晕）与滚动条淡入淡出，
  ListView 缓存底色固定为白；用 tag 去重，可在全局布局回调里反复调用而不重复配置。
- 新增主题 `AppTheme.EInk` 与无动画窗口样式 `Animation.Activity.EInk`：窗口转场全部置空、白底、`colorControlHighlight` 透明（水波纹不可见）。
- `BaseActivity` 在 E-ink 模式固定该主题，注册全局布局监听并 `overridePendingTransition(0,0)`；`BaseDialogFragment` 关闭对话框窗口动画并同样递归处理。
- 入口：「我的 → 主题模式 → E-Ink 模式」（themeMode 值 3，复用既有开关，阅读页本就有独立的墨水屏底色/黑字/无翻页动画配置）。

## 2.6.16.1（versionCode 2061601）：仅跟进文档，无代码改动

服务端 2.6.14 / 2.6.15 / 2.6.16 三版（`737cd6e..b639ec2`）全是服务端侧改动，客户端契约零变化：

- **2.6.14**：开启「优先手机解析」后，章节正文也优先走软总线；`/api/bus` 新增 `usage` 统计
  （`phoneSearch` / `phoneToc` / `phoneContent` / `localToc` / `localContent`）
- **2.6.15**：修「开了手机代理仍优先本地」——搜索先问手机再跑本机
- **2.6.16**：规则引擎加递归保护，自我引用最多 200 层，超过返回 502「书源规则递归过深，已中止解析」

核对结果：`docs/APP同步接口.md` 与 `docs/更新日志.md` 本轮零改动，`remote.js` 未改 → `/api/m/*` 路径、字段、令牌、
任务类型、超时全部照旧；A4 的 2 条解析线程 / 1 条简介线程 / 1 条电子书线程设定不受影响。

本版客户端代码零改动，只同步版本号、updateLog 与文档。本机实测：MuMu 装包后连上 `http://IP:1122`，服务端在线。

## 2.6.13.1（versionCode 2061301）：跟进 2.6.13 调试设备识别扩展

服务端 2.6.13（`737cd6e`）把调试设备判定放宽：ID 追加 `busmon` / `monitor` / `mock` / `fake` / `e2e`，名称追加「监控」「测试机」；
同时修掉调试工具把真实书籍目录写成 `http://debug.local/...` 的问题。接口形状、任务类型、超时、令牌均未变，
A4 端与 Pro 逐条同构，**不动逻辑**，只对齐提示文案；A4 自有差异（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支）原样保留。

- **`FnReaderRemote.submit()`**：回传被忽略时抛出的失败原因改为「ID 含 bus-debug/busmon/monitor/mock/fake/e2e/debug，
  或名称含「调试」「监控」「测试机」」
- **`Pending` 的 KDoc**：同步写成 2.6.12 → 2.6.13 的判定演进
- `FnReaderBridgeService` 的通知文案保持不变
- **手机解析改多线程（本版新增）**：A4 面向上世纪的低性能机（典型 4 核 A53），改成三条真线程池——
  `parseDispatcher` 固定 **2 条**（再多只会互相抢 CPU 并触发站点限流），`infoDispatcher` 独占封面与简介 1 条，
  `ebookDispatcher` 独占整本解析；服务 `onDestroy` 时三者一起 `close()`
- 字段表与自测清单见 `docs/app回传接受规范.md` §16

## 2.6.12.1（versionCode 2061201）：跟进 2.6.12 调试设备契约，改了 2 个文件

服务端 2.6.12（`b85fb31`）给软总线加了「调试设备」判定：设备 ID 含 `bus-debug` / `debug`、或名称含「调试」即判为调试设备，
其回传一律丢弃；`pending` 响应新增 `debug` 字段，`result` 对调试设备返回 `{ok:true, accepted:false, ignored:true, reason}`。
A4 端与 Pro 同构落地，A4 自有差异（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支）原样保留。

- **`FnReaderRemote.poll()`**：返回类型 `List<Job>` → `Pending(jobs, debug)`，缺省 false，兼容 2.6.11 及更早服务端
- **`FnReaderRemote.submit()`**：响应 `ignored == true` 时抛 `RemoteException`（带 `reason` 与命中规则说明），不再静默当成功
- **`FnReaderBridgeService`**：轮询循环里 `pending.debug` 命中时通知栏一次性提示改设备 ID / 名称
- 默认设备标识不触碰规则：`deviceId = AppConst.androidId`、`deviceName = Build.MODEL`
- 其余契约未变：任务类型 `search` / `toc` / `content` / `rank` / `bookinfo`、超时 18 / 18 / 23 / 23 / 9 秒、
  `X-Api-Token` 与传书 `X-Upload-Token`（现取）；字段表与自测清单见 `docs/app回传接受规范.md` §15

## 2.6.10.1（versionCode 2061001）：仅跟进文档，无代码改动

服务端 2.6.9 / 2.6.10 只改网页设置页的地址展示：IPv4 与 IPv6 分行、IPv6 独立一行并可单独复制；
`docs/APP同步接口.md` 与 `docs/更新日志.md` 均未变，`server.js` 未动。本版代码与 2.6.8.1 一致，
4.0 版自有差异原样保留（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支）。

- **2.6.9**：`web/app.js`「其它地址」拆成 IPv4 / IPv6 两行，复制按钮同时复制两类
- **2.6.10**：IPv6 单独一行 + 独立复制按钮，IPv4 复制只复制 IPv4，并过滤 `::1` 回环
- 契约复核：任务类型、超时 18 / 18 / 23 / 23 / 9 秒、`X-Api-Token`、传书 `X-Upload-Token`（现取）全部未变

## 2.6.8.1（versionCode 2060801）：仅跟进文档，无代码改动

服务端 2.6.8 改 IPv4/IPv6 双栈监听、设置页多列公网 IPv6；`docs/APP同步接口.md` 零改动。本版代码与 2.6.7.1
完全一致，只改包元数据与文档（4.0 版自有差异照旧保留）。

- **2.6.8（本次跟进）**：服务端 `tcp.listen(PORT, '::')` 双栈；`/api/m/info` 多返回 `ipv6Lans`（公网 IPv6 列表）；
  网页「其它地址」与复制按钮带上 IPv6
- 新增 `docs/fnos-fpk-build.md`（FPK 打包指南，与客户端无关）
- 契约复核：任务类型、超时 18 / 18 / 23 / 23 / 9 秒、`X-Api-Token`、传书 `X-Upload-Token` 均未变

## 2.6.7.1（versionCode 2060701）：仅跟进文档，无代码改动

版本号按「服务端版号 + 0.0.0.1」对齐，一次覆盖服务端 2.0.6 – 2.6.7 的全部改动；代码与 2.4.4.1 完全一致，
4.0 版自有差异原样保留（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支）。

- **2.6.6 / 2.6.7（本次跟进）**：服务端 `docs/APP同步接口.md` 零改动（33802 B / `e04f3466…`），
  `docs/更新日志.txt` 新增这两段（`.md` 自 2.6.0 起服务端只写 `.txt`）
  - 2.6.6：净化规则（替换·屏蔽）对 `/api/m/content` 同样生效，App 正文与网页一致；返回字段不变
  - 2.6.7：网页端新增「离线缓存」页、`GET /api/ebook/export`、`GET /api/update/check`，App 侧无对应界面
- **2.4.4.1（上一版）**：面板 ⑧ 传书到飞牛，令牌每次现取
- **2.4.3**：目录先行 + 按章回传
- **2.0.6**：`ebook-parse` 软总线任务（EPUB / MOBI 交手机解析）
- 契约复核：任务类型仍为 `search` / `toc` / `content` / `rank` / `bookinfo`，超时 18 / 18 / 23 / 23 / 9 秒；
  鉴权与上行回传字段未变

## 2.0.5（versionCode 20005）：仅跟进文档，无代码改动

服务端 `docs/更新日志.md` 再新增 2.0.7 / 2.0.8 / 2.0.9 三段（都讲缓存目录去重），
`docs/APP同步接口.md` 无变化（`68e3f7954681`，29343 B）。

- **2.0.7**：`<下载目录>/cache` 下同一本书不再生成「书名 (2)(3)…」，重复同步复用原目录；启动时自动合并历史重复目录，新增 `/api/cache/dedupe`
- **2.0.8**：去重改为异步、只由 `/api/cache/dedupe` 触发，避免扫描大量目录卡住服务；重复同步复用原目录
- **2.0.9**：按「书名+作者」归并跨书源同名目录，合并改用 rename（同盘瞬时）；NAS 上 1641 个重复目录已清到 158 个

这三段全在服务端缓存落盘与目录去重，`/api/cache/dedupe` 由服务端自己调用，客户端不参与；
`shelf` / `search` / `toc` / `content` / `progress` / `sources/sync` / `cover` 与封面、书源上传的路径、
字段、鉴权、超时都没变，与阅读Pro 2.0.5 同构，4.0 版自有差异原样保留（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支），本版代码一行没改。

## 2.0.4（versionCode 20004）：仅跟进文档，无代码改动

服务端 `docs/更新日志.md` 再新增 2.0.5 / 2.0.6 两段（都在讲「加入书架后自动抓完整目录」），
`docs/APP同步接口.md` 无变化（`68e3f7954681`，29343 B）。

- **2.0.5**：加入书架后立即抓完整目录（强制 `refresh`、含分页），服务端后台补全并广播，按钮显示章数
- **2.0.6**：加入书架立即抓完整目录，有手机在线优先走软总线（能过反爬），无设备或失败自动回落本机解析；
  按钮与提示显示章数和来源

与阅读Pro 2.0.4 同构，4.0 版自有差异原样保留（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支）。
`toc` 任务同样是整本抓完才回（18 s），没有缓存，等同于服务端要求的 `refresh`，本版代码一行没改。

## 2.0.3（versionCode 20003）：仅跟进文档，无代码改动

服务端 `docs/更新日志.md` 新增 2.0.3 / 2.0.4（目录引擎分页上限 5 → 40 页、带循环检测、
没写 `nextTocUrl` 时按「下一页」兜底；Python 引擎目录同样分页），`docs/APP同步接口.md` 无变化。
分页与去重都在服务端做，客户端 `toc` 任务与超时（18 s）不变，本版代码一行没改，只更新版本号与日志。
实测（服务端 2.0.4）：单书源《群星之子逃婚录》从「只回 50 章」变成整本目录一次回完（末条「第3139章 白骨王座（三更）」）。

## 2.0.x（versionCode 20200 / 2.0.2）：书架去重、删除墓碑、软总线拆两条队列

与阅读Pro 2.0.2 同构，4.0 版自有差异原样保留（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
`negativeButton(requireContext().getString(R.string.cancel))`、`serverBase` 的 path 分支）。

- **2.0.0 – 2.0.1**：书架同名去重（优先留本地有 `.nb` 的那本）、删除墓碑（本地删掉的书不被服务端推回）、
  ⑧⑨ 缓存上传与书源同步转后台自动（每 5 分钟一轮）、启动页换「飞牛阅读」竖版毛笔字
- **2.0.2**：跟进 `docs/APP同步接口.md` §18「简介补全」（`bookinfo`）——`bookinfo` 走独立 `infoQueue` 单并发，
  `search` / `toc` / `content` / `rank` 走 `searchQueue` 2 并发；`bookinfo` 超时 23 s → **9 s**
  （对齐 §18.2「超时 10 秒」）；`FnReaderRemote.bookInfo()` 回传字段与 §18.1 逐项一致
- 实测（MuMu Android 12）：首启日志首条 `2026/11/10（2.0.2）`，面板 ①–⑤ 齐全、无 ⑧⑨ 残留

## 1.11（versionCode 20200）：lean LEDE 更新日志订阅 + 给 lean 许愿（GitHub）

与阅读Pro 1.11 同构的两项新能力（4.0 版自有差异原样保留：`openWebShelf` 拼 `/app/legado-web`、
`rawServer` 判 `/app/`、`negativeButton` 用 `getString(R.string.cancel)`、`serverBase` 的 path 分支）：

- **订阅**：`coolsnowwolf/lede` 没有 CHANGELOG，更新日志就是 master 提交历史；
  内置 `https://github.com/coolsnowwolf/lede/commits/master.atom`（分组「固件」、`customOrder=6`），
  `DefaultData.ensureBuiltinRssSources()` 只补缺失、不动用户增删
- **Atom 解析**：`RssParserDefault.kt` 补 `<entry>` 条目态、`<link href>`（`rel="alternate"`）、
  `<summary>`/`<content>`、`<updated>`/`<published>` 的 ISO 8601 → 本地 `yyyy-MM-dd HH:mm`、标题 `oneLine()`
- **许愿**：`model/GithubWish.kt` 四步（`/user` → fork（缺则建并轮询）→ 建分支写
  `wishlist/<时间>-<账号>.md` → `/pulls`），兜底 `/issues`；
  UI 是 `ui/config/GithubWishDialog.kt` + `dialog_github_wish.xml`，入口在「我的」页
- token 只存本机，不进备份；classic 勾 `public_repo`，细粒度需 `Contents` + `Pull requests` 读写，
  自动 fork 还要 `Repository creation`

## 1.10（versionCode 11000）：跟进服务端 1.11.3，无代码改动

- `docs/更新日志.md` 新增 **1.11.3（2026-11-10）**：服务端补 `applyReplaceRules`（正文净化）、`formatJs` 结果生效、脚本/测试目录名统一、日志写入 `docs`、README 版本自动同步，全是服务端 legado-py 侧修复
- `docs/APP同步接口.md` 本轮未变（27 458 B / SHA256 `7b46d6a625031f31…`），接口路径、回传字段、鉴权、软总线任务类型与超时都没动
- 因此 4.0 版与 1.9 代码完全一致，只改版本号（1.10 / 11000）与文档；4.0 自有差异（`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `getString(R.string.cancel)`、`serverBase` 的 path 分支）原样保留
- 实测（MuMu + FnReader 1.11.3）：首启日志首条 `2026/11/10（1.10）`，面板九项齐全，测试连接回显 1.11.3

## 1.9（versionCode 10900）：软总线支持 rank 代抓榜单

- 跟进 `docs/APP同步接口.md` §15 每日推荐（`GET /api/daily`）与 `docs/更新日志.md`（服务端 1.11.2）
- `model/FnReaderRemote.kt` 增加 `"rank"` 任务：抓 `payload.url` 榜单页，用 Jsoup 按起点 / 纵横 / 17K 三套选择器解析，
  回传 `{source,url,books:[…]}`；反爬页或 0 本回 `ok:false`，服务端自动降级
- `service/FnReaderBridgeService.kt` 的 `timeoutOf("rank")` = 23 秒
- §16 缓存同步、§17 书源双向同步（1.8 已实现）本版复核协议无差异，未改代码
- 版本号 1.9 / 10900，minSdk 19 不变；与阅读Pro 1.9 同一份实现

## 1.8（versionCode 10800）：origin / 缓存原文 / 书源时间戳修复

- 推书 `origin` 填书源真实 `bookSourceUrl`、`originName` 填源名；缺 origin 时按 `bookUrl` 的 host 匹配同宿主书源，再退按源名匹配，都不中才留空
- 搜索页 / 临时跳转不算详情页，跳过不推
- ⑧ 缓存补 `layout:"legado"` + `chapters[].file` + `chapters[].raw`（`.nb` 原文）+ `origin`
- 封面本机没有、或服务端封面仍是源站外链时就现下补推（Referer 先不带再退图片域名 / 书源地址，压过 gzip 的解一层）转 base64 一起推
- ⑨ 改/删书源都带 `lastUpdateTime`，本机删源推 `deleted`，服务端更进的版本 `pull` 回本地覆盖
- 版本号 1.8 / 10800，minSdk 19 不变；与阅读Pro 1.8 同一份实现

## 1.7（versionCode 10700）：与阅读Pro 同步的 FnReader 1.11.0 适配

4.0 版与 Pro 同构改造，差异只在原有分支上：

- 新增菜单 ⑧ 上传本机缓存到飞牛（`POST /api/m/cache`，传 `.nb` 原文，单本 > 30 MB 跳过）
- 新增菜单 ⑨ 书源双向同步（首次 `POST /api/m/sources` 合并，之后 `POST/GET /api/m/sources/sync` 按 `lastUpdateTime` 增量）
- `request()` 加可选读超时（缓存 60s / 书源合并 180s / 增量 120s）
- 4.0 版自有差异保持不动：`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、
  `negativeButton` 用 `requireContext().getString(R.string.cancel)`、`serverBase` 的 path 分支

## 5.3.0.1（versionCode 5030001）：仅同步服务端 5.3.0，无客户端代码改动

- 版本：服务端 `5.3.0` → 客户端 `5.3.0.1` / `5030001`（与阅读Pro 共用），上游 tag `v5.3.0`（`3819930`，main 同提交，上版 `v5.2.0` `c99c685`）
- 服务端改动（与客户端无关）：`store.js` 新增 `preferRemote`（默认 `false`）；`server.js` 搜索/目录/正文按该开关决定是否优先走软总线独立解析引擎，并对 `SOURCE_CHALLENGE` 按源冷却 30 分钟；`util.js` 新增 `isChallengeResponse`；新增安装向导与 `libatomic` 探测
- 契约：`/api/m/*` 未变，`bus-http.js` / `busweights.js` / `remote.js` 零改动，软总线任务类型与超时不变；`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 上游未改
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `cancel` 文案、`serverBase` 的 path 分支
- 自检（构建后核对）：badging `5.3.0.1`（`5030001`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条为本版

## 5.3.0.2（versionCode 5030002）：修复「检查客户端更新」下载鉴权，改走内置下载器

- 现象：在「接入 FnReader 服务器」里点「检查客户端更新」，查到新包后点「下载安装包」跳到了浏览器，页面上只显示 `{"error":"需要登录或令牌","needLogin":true}`（401）
- 根因：服务端 `GET /api/m/client/update` 返回的下载地址是相对路径 `/api/m/client/apk/a4`，客户端拼绝对地址后交给系统浏览器；浏览器不带 `X-Api-Token` 头，`accessMode=wan`（默认）下 `accessGate` 直接 401，返回体带 `needLogin:true`
- 修复：`FnReaderConfigDialog.downloadClientApk()` 改用 App 内置 `DownloadManager`，带 `X-Api-Token` 与 `X-Device-Id` 请求头（令牌不进 URL），下载落 `Android/data/io.legado.api19/files/Download/`，通知栏点击安装；`DownloadManager` 不可用或未填令牌时回退浏览器并补 `?token=`（服务端对 `/api/m/*` 保留该兼容）；GitHub `fallback` 直链不变
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `cancel` 文案、`serverBase` 的 path 分支
- 服务端契约：未变（上游 main 仍为 `3819930` / `v5.3.0`），本版为纯客户端缺陷修复
- 自检（构建后核对）：badging `5.3.0.2`（`5030002`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条 `**2026/12/16（5.3.0.2）**`

## 5.3.2.1（versionCode 5032001）：仅同步服务端 5.3.2，无客户端代码改动

- 版本：服务端 `5.3.2` → 客户端 `5.3.2.1` / `5032001`（与阅读Pro 共用），上游 tag `v5.3.2`（`c7322c9`，main 同提交）；上游同时把 `v5.3.0` / `v5.3.1` 重指到修复提交 `504cf23`
- 服务端改动（与客户端无关）：5.3.1 放宽 `/api/config` 的 `downloadDir` / `ebookDir` 到 `/vol1`–`/vol4` 下 `1000`、`/vol1/@appshare`、`/home`；5.3.2 送审包源码级剥离 `SPECIAL` 块并做语法校验、`cmd/install_callback` 追加 `runtime/node/lib`、`web/index.html` 版本戳 `5.3.2`
- 契约：`/api/m/*` 未变，`sync.js` 仅新增剥离标记与换行整理；`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 上游未改
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `cancel` 文案、`serverBase` 的 path 分支
- 客户端：无代码改动（沿用 5.3.0.2 的 `downloadClientApk()` 内置下载器与 `?token=` 兜底）
- 自检（构建后核对）：badging `5.3.2.1`（`5032001`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条 `**2026/12/16（5.3.2.1）**`
## 5.3.3.1（versionCode 5033001）：仅同步服务端 5.3.3，无客户端代码改动

- 版本：服务端 `5.3.3` → 客户端 `5.3.3.1` / `5033001`（与阅读Pro 共用），上游 tag `v5.3.3`（`760814e`，main 同提交，2026-12-18）
- 服务端改动（安全修复，与客户端无关）：默认只监听 IPv4（`0.0.0.0`）；新增 `ipv6Listen` 配置（默认 `false`，Web 端开关，开启后需重启应用，附公网暴露风险提示）；`store.js` 增加配置项与旧配置迁移，`web/app.js` / `web/index.html` 增加开关与提示，`manifest` 升到 `5.3.3`
- 字段取值变化（结构未变）：`ipv6Lans` 在 IPv6 监听关闭时返回空数组，开启后恢复 IPv6 地址列表；`lanIp` / `lanIps` / `directBase` 未变
- 契约：`/api/m/*` 未变；`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 上游本轮未改
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `cancel` 文案、`serverBase` 的 path 分支
- 客户端：无代码改动（沿用 5.3.0.2 的 `downloadClientApk()` 内置下载器与 `?token=` 兜底）
- 自检（构建后核对）：badging `5.3.3.1`（`5033001`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条 `**2026/12/19（5.3.3.1）**`

## 5.3.4.1（versionCode 5034001）：仅同步服务端 5.3.4，无客户端代码改动

- 版本：服务端 `5.3.4` → 客户端 `5.3.4.1` / `5034001`（与阅读Pro 共用），上游 tag `v5.3.4`（`b22a8b9`，main 同提交，2026-12-19）
- 服务端改动（设备密钥死锁修复，与客户端无关）：`remote.js` 在设备记录丢失/重建时优先沿用客户端本次携带的合法 `X-Device-Secret`（16–96 位 `A-Za-z0-9_-`），仅缺失或格式不符才签发新密钥并在 `pending` 响应回 `deviceSecret`；`bus-http.js` 只把该密钥传入 `hello()`，`pending` / `result` 响应字段与状态码零变化
- 契约：`/api/m/*` 未变；`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 上游本轮未改
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `cancel` 文案、`serverBase` 的 path 分支
- 客户端：无代码改动（沿用 5.3.0.2 的 `downloadClientApk()` 内置下载器与 `?token=` 兜底）
- 自检（构建后核对）：badging `5.3.4.1`（`5034001`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条 `**2026/12/19（5.3.4.1）**`

## 5.3.5.1（versionCode 5030501）：仅同步服务端 5.3.5，无客户端代码改动

- 版本：服务端 `5.3.5` → 客户端 `5.3.5.1` / `5030501`（与阅读Pro 共用），上游 tag `v5.3.5`（`6c6a24b`，main 同提交，2026-12-20）；`legado-web/manifest` 同时新增 `os_min_version=1.1.3100`
- 服务端改动（Web 端与内部实现，与客户端无关）：搜索页支持返回上一层并调整布局；「手机解析」更名为「外置解析」并区分结果「来自手机 / 来自引擎」；详情页起点样式调整；内置引擎增加章节数校验，避免 TOC 解析卡住
- 服务端附加字段（向后兼容）：`remote.js` 的 `complete()` 成功与失败分支都追加 `by: deviceId || ''`；`server.js` 新增 `viaSourceOf(deviceId, fallback='phone')`（设备列表 + `busweights.deviceKind`：`android → phone`，其它 `→ engine`），搜索 SSE 的 `result` 与 `books` 条目增发 `viaSource`；客户端不消费该字段，缺省行为不变
- 契约：`/api/m/*` 未变；`docs/APP同步接口.md`、`docs/软总线路由与权重.md`、`docs/AI构建指南.md` 上游本轮未改
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 拼 `/app/legado-web`、`rawServer` 判 `/app/`、`negativeButton` 用 `cancel` 文案、`serverBase` 的 path 分支
- 客户端：无代码改动（沿用 5.3.0.2 的 `downloadClientApk()` 内置下载器与 `?token=` 兜底）
- 自检（构建后核对）：badging `5.3.5.1`（`5030501`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条 `**2026/12/28（5.3.5.1）**`

## 5.3.5.2（versionCode 5030502）：新增视频/短剧源（bookSourceType=4）播放

- 与阅读Pro 同构：`BookSourceType.video=4`、`BookType.video=1024`，`Book.isVideo`/`upType()`/`getBookType()` 三处映射；新增 `VideoPlayActivity` 与 `activity_video_play.xml`，书架/详情/继续阅读/切源四入口接线，Manifest 注册。
- 播放：新增 `media3-ui`、`media3-exoplayer-hls`、`media3-exoplayer-rtsp`、`media3-datasource-rtmp`（1.1.1）；`ExoPlayerHelper` 按 scheme 分流 RTMP 与缓存 OkHttp 数据源，`🚧` 分隔的自定义头对 HLS 分片生效；支持上下集、进度落库、`#print` 调试章跳过。
- A4 自有差异保持：`clientArch()` 固定 `a4`、`openWebShelf` 的 `/app/legado-web` 前缀、`rawServer` 判 `/app/`、`serverBase` path 分支、`negativeButton` 文案。
- 运行时限制：media3 要求 API 21+，Android 4.4（API 19/20）视频入口不保证可用；minSdk 19 编译通过依赖既有 manifest `overrideLibrary` 处理，文本/图片/音频等原有功能不受影响。
- 契约：未改 `/api/m/*` 与 FnReader 同步，服务端仍对应 `5.3.5`。
- 自检（构建后核对）：badging `5.3.5.2`（`5030502`）、sdkVersion 19 / target 30、apksigner 通过、无 debuggable、包内 `assets/updateLog.md` 首条 `**2026/12/29（5.3.5.2）**`。