# 阅读（API19 版）5.1.1.1

> 对齐 FnReader `v5.1.1`（`6be34f5`，服务端 `legado-web/manifest` = `5.1.1`）。上一版 5.0.0.1 对齐 `v5.0.0`（`d51494b`）。

## 本版说明

- 服务端 5.1.0 / 5.1.1：x86 与 ARM64/x86 共存包、内置 Node22/26 双运行时；修 Node22 兜底启动（自动加 `--experimental-sqlite`）
- 客户端契约同步：`GET /api/m/client/update` 改为异步状态（`downloading / cached / error / retryAfter`），首次查询需轮询
- `GET /api/m/client/apk/a4` 未就绪由 404 `apk-unavailable` 改为 503 `apk-downloading`，按 pending 提示并可用 `fallback` 走 GitHub
- A4 保持自有差异：`clientArch()` 固定 `a4`、`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案
- `/api/m/*` 其余契约、软总线任务类型与超时、错误码未变

## 版本与产物

- versionName `5.1.1.1` / versionCode `5010101`（两仓共用，对齐服务端 `5.1.1`）
- `yuedu_app_5.1.1.1.apk`（armeabi-v7a 单包）
- 包名 `io.legado.api19`，minSdk 19 / targetSdk 30，v1 + v2 双签，无 debuggable
