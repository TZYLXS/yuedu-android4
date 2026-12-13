# 阅读（API19 版）5.1.3.1

> 对齐 FnReader `v5.1.3`（`acba6c8`，服务端 `legado-web/manifest` = `5.1.3`）。上一版 5.1.1.1 对齐 `v5.1.1`（`6be34f5`）。

## 本版说明

- 服务端 5.1.2：路径安全加固（叶子路径回溯 realpath、WebDAV 目录边界、更新包安装前复制隔离、下载前读权限检查），局域网免登录收窄为仅非写请求
- 服务端 5.1.3：客户端 APK 增加内置定时刷新，默认每 6 小时检查 GitHub 最新版，版本变化才重新缓存（`CLIENT_APK_REFRESH_HOURS` 可调）
- 客户端契约同步：局域网下 `POST /api/m/*` 回传必须带令牌，否则 401 `仅允许局域网访问`；本端把该 401 翻成「请填访问令牌」提示
- `GET /api/m/client/update?arch=a4` 与 `GET /api/m/client/apk/a4` 字段与状态码未变
- A4 保持自有差异：`clientArch()` 固定 `a4`、`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 版本与产物

- versionName `5.1.3.1` / versionCode `5010301`（两仓共用，对齐服务端 `5.1.3`）
- `yuedu_app_5.1.3.1.apk`（armeabi-v7a 单包）
- 包名 `io.legado.api19`，minSdk 19 / targetSdk 30，v1 + v2 双签，无 debuggable
