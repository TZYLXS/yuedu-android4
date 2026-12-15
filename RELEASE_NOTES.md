# 阅读（API19 版）5.3.0.2

> 纯客户端缺陷修复版：修复「检查客户端更新」下载被服务端鉴权拦成 `needLogin` 的问题。服务端契约未变，上游仍为 FnReader `v5.3.0`（`3819930`）。

## 本版说明

- **修复「检查客户端更新」下载鉴权**：旧实现把 `/api/m/client/apk/a4` 直接丢给系统浏览器；浏览器不带 `X-Api-Token`，服务端默认 `accessMode=wan` 时 `accessGate` 返回 401 `{"error":"需要登录或令牌","needLogin":true}`，表现就是「跳到网站要求登录或令牌」
- **改走 App 内置下载器**：新增 `FnReaderConfigDialog.downloadClientApk()`，用 `DownloadManager` 带 `X-Api-Token` 与 `X-Device-Id` 请求头下载，令牌只走请求头不进 URL，落 App 外部文件目录的 `Download/`，通知栏点一下即可安装
- **兜底**：`DownloadManager` 被系统禁用或未填令牌时回退浏览器，并给 `/api/m/*` 地址补 `?token=`（服务端仍保留查询参数令牌兼容）；GitHub `fallback` 直链不变
- **服务端零变化**：`GET /api/m/client/update?arch=a4`、`GET /api/m/client/apk/a4` 字段与鉴权规则未改，其余 `/api/m/*` 通道与软总线任务类型、超时不变
- A4 保持自有差异：`clientArch()` 固定 `a4`、`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 版本与产物

- versionName `5.3.0.2` / versionCode `5030002`（两仓共用，仍对齐服务端 `5.3.0`）
- `yuedu_app_5.3.0.2.apk`（armeabi-v7a 单包）
- 包名 `io.legado.api19`，minSdk 19 / targetSdk 30，v1 + v2 双签，MultiDex，无 debuggable
