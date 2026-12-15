# 阅读（API19 版）5.3.0.1

> 对齐 FnReader `v5.3.0`（`3819930`，服务端 `legado-web/manifest` = `5.3.0`）。上一版 5.2.0.1 对齐 `v5.2.0`（`c99c685`）。

## 本版说明

- **本版仅同步服务端版本，无客户端代码改动**。5.3.0 的所有变化都在服务端 Web 侧与安装流程，`/api/m/*` 契约未变
- 服务端新增 `preferRemote` 开关（默认 `false`）：开启后搜索/目录/正文优先派发给软总线上的独立解析引擎，失败再回退本机；`remote.js` 零改动
- 服务端新增 `isChallengeResponse`：书源返回 Cloudflare/风控/人机验证页时抛内部错误码 `SOURCE_CHALLENGE`，并按该源冷却 30 分钟
- 服务端新增安装向导（`install-wizard.cjs`、`wizard/install`、`cmd/install_callback` 非阻塞回调）与 `libatomic` 探测
- 契约：`GET /api/m/remote/pending` 响应字段与其余 `/api/m/*` 路径、参数、回传字段、鉴权、超时、错误码、软总线任务类型全部未变，`bus-http.js` / `busweights.js` / `remote.js` 零改动
- `GET /api/m/client/update?arch=a4` 与 `GET /api/m/client/apk/a4` 字段与状态码未变
- A4 保持自有差异：`clientArch()` 固定 `a4`、`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 版本与产物

- versionName `5.3.0.1` / versionCode `5030001`（两仓共用，对齐服务端 `5.3.0`）
- `yuedu_app_5.3.0.1.apk`（armeabi-v7a 单包）
- 包名 `io.legado.api19`，minSdk 19 / targetSdk 30，v1 + v2 双签，MultiDex，无 debuggable
