# 阅读 Android 4 4.5.0.1（中继版本）

> 跟进 FnReader `v4.1.4`（`546d3b4`）与 `v5.0.0`（`d51494b`，服务端 `5.0.0`）。本版是中继版本：先把客户端更新能力落地，随后的 `5.0.0.1` 只叠版号对齐服务端，代码与本版相同。

## 本版改动

- 设置 → 接入 FnReader → 工具 新增「检查客户端更新」：查询 `GET /api/m/client/update?arch=a4`（只读、免令牌，A4 固定取 Android 4 那一包），显示服务端版本、本机版本、包名、体积、SHA256 与下载地址
- 「下载安装包」交给系统浏览器，App 内不自建 FileProvider、不申请安装权限；Android 4.4 老设备走系统浏览器同样可用
- 服务端配套 `GET /api/m/client/apk/<arch>` 下发三包（按架构缓存 6 小时，`checkedAt`），取不到包时 `fallback` 指向 GitHub Releases 原始资产；4.x 服务端无该端点，提示「服务端低于 5.0.0」并保持原行为
- 4.1.4 服务端修复 `safeUserDir`：显式允许根先放行再判 `/@app` 黑名单，fnOS `/volN/@appdata` 首次确认缓存位置不再被误拒（客户端无改动）
- A4 自有差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；架构固定 `a4`，不读 `Build.SUPPORTED_ABIS`（minSdk 19 下该字段不可用）
- `/api/m/*` 其余契约、软总线任务类型与超时、错误码均未变

## 版本与产物

- versionName `4.5.0.1` / versionCode `4000501`（与 Pro 共用，中继版本）
- `yuedu_app_4.5.0.1.apk`（armeabi-v7a，单包）
- 包名 `io.legado.api19`，minSdk 19 / targetSdk 30，v1 + v2 双签，无 debuggable
- 上一版 4.1.3.1：仅同步服务端 4.1.1–4.1.3，客户端零改动
- 下一版 5.0.0.1：代码与本版相同，只叠版号对齐服务端 `5.0.0`
