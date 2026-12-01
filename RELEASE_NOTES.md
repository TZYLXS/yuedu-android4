# 阅读（API19 / A4）4.0.19.1

> 本版仅同步服务端版本，无客户端代码改动。

## 跟进的上游版本

- FnReader `v4.0.19`（commit `80072ea`，2026-12-01T10:59:07Z）：Web 端 `/api/content` 支持 `p0`/`pn` 分段下发，修「超长单章打开后浏览器卡死」
- 前序 `v4.0.18`（`93272eb`，main 后续 `995b4eb`）：书源解析全下放 worker + 目录空时 `409 needToc`，A4 已在 4.0.18.1 跟进

## 本版变更

- 客户端代码零改动：`FnReaderRemote.kt`、`FnReaderAutoSync.kt`、`ReadBookViewModel.kt` 与 4.0.18.1 完全一致
- 版号 `4.0.19.1` / versionCode `4001901`，与 Pro 仓、`D:\iot\VERSION` 同步
- 文档同步：`README.md`、`RELEASE_NOTES.md`、`docs/API19移植说明.md`、`docs/飞牛书库接入.md`、`docs/app回传接受规范.md`（§43）、应用内 `assets/updateLog.md` 顶部新段、`.github/prune-releases.json` → `{"keep":["v4.0.19.1"]}`
- A4 自有差异全部保留：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 服务端 4.0.19 的契约核对结论

- `/api/content` 新增可选 `p0`/`pn`：单段默认 800 段或约 12 万字，响应补 `paraTotal`/`paraStart`/`paraCount`/`hasMore`/`nextPara`，不传参数时行为与 4.0.18 一致
- `/api/m/toc`、`/api/m/content`、`/api/m/legado/toc|content`、`/api/m/refreshToc` 未改，`409` + `{needToc,retryAfter}` 语义不变
- 结论：A4 无需改动，4.0.18.1 的目录 409 自动重试继续有效

## 产物

- `yuedu_app_4.0.19.1.apk`（armeabi-v7a，minSdk 19 / target 30，v1 + v2 双签，MultiDex）

## 校验

- `aapt2 dump badging`：包名 `io.legado.api19`、versionCode `4001901`、versionName `4.0.19.1`、minSdk 19 / targetSdk 30、ABI `armeabi-v7a`
- `apksigner verify`：v1 + v2 通过，证书 SHA-256 `81CE1C10…EF0F`（与历史包一致）
- 包内 `AndroidManifest.xml` 无 `debuggable`；包内 `assets/updateLog.md` 首条为 `**2026/12/01（4.0.19.1）**`
