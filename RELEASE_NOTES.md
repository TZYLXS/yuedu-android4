# 阅读 3.4.5.1（Android 4.0 版）

同步 FnReader `3.4.5`。**本版仅同步服务端版本，无客户端代码改动。**

## 上游变化

- FnReader `v3.4.5`（main `405a553`，2026-11-29T18:49:13Z）：TRE 远端解析接入（FnParse），服务端新增 treClientUrl / serviceBase / 令牌 / 超时回落与测试按钮；扫描下发解析、md 分片接收、无 toc 自动推导、按目录标题归章落库、卡死自动回落
- 同期并入 `v3.4.4`（`257928d`）：Markdown 阅读完善（本地 TXT 按标题分章、段落智能拼接、本地电子书 markdown、目录标题清理 `#`）

## 客户端说明

- `docs/APP同步接口.md` 与 3.4.3 版逐字节一致（48,212 B），`/api/m/*` 契约未变，本版无代码改动
- A4 自有差异（`/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` path 分支、`negativeButton` 文案）原样保留

## 产物

- `yuedu_app_3.4.5.1.apk`（armeabi-v7a，v1 + v2 双签）

包名 `io.legado.api19`，版号 `3.4.5.1` / versionCode `3400501`，minSdk 19 / targetSdk 30，无 debuggable。
