# 阅读（API19 版）5.3.2.1

> 仅同步服务端版本：跟进 FnReader `v5.3.2`（`c7322c9`），客户端代码零改动。

## 本版说明

- **本版仅同步服务端版本，无客户端代码改动**：上游 `legado-web/manifest` 由 `5.3.0` 升到 `5.3.2`，`/api/m/*` 契约、软总线任务类型、鉴权与错误码全部未变
- 服务端 5.3.1：`/api/config` 的 `downloadDir` / `ebookDir` 允许自定义到 fnOS 的 `/vol1`–`/vol4` 下 `1000` 目录、`/vol1/@appshare` 与 `/home`；安装向导升级检测到已有自定义 `downloadDir` 就沿用
- 服务端 5.3.2：送审包改为源码级剥离 `SPECIAL` 块并做语法校验（`tools/strip-special.js`、`tools/assert-review.js`）；`cmd/install_callback` 追加 `runtime/node/lib` 兼容路径；Web 版本戳同步 `5.3.2`
- 客户端：行为与 5.3.0.2 完全一致，A4 侧 `clientArch()` 仍固定 `a4`
- 上游另把 `v5.3.0` / `v5.3.1` 两个 tag 重指到修复提交 `504cf23`，`v5.3.2` = `c7322c9`

## 版本与产物

- versionName `5.3.2.1` / versionCode `5032001`（与阅读Pro 共用，对齐服务端 `5.3.2`）
- `yuedu_app_5.3.2.1.apk`（armeabi-v7a 单包）
- 包名 `io.legado.api19`，minSdk 19 / targetSdk 30，v1 + v2 双签，MultiDex，无 debuggable