# 阅读 3.4.8.1（Android 4.0 版）

同步 FnReader `3.4.8`。**本版仅同步服务端版本，无客户端代码改动。**

## 上游变化

- FnReader `v3.4.8`（main `0f5869b`，2026-11-29T19:28:06Z）：软总线设备 TTL 清理（24 小时无心跳自动剔除）+ `POST /api/bus/device` 手动移除；TRE 自动发现纳入已连上的软总线设备（`windows/tre@ip:port`）
- 并入 `v3.4.7`（`478bd10`）：修电子书扫描误清理（扫描根目录位于 `downloads/ebook` 时不再误删重登记）
- 并入 `v3.4.6`（`f691550`）：设置页 Chrome 风格布局；TRE 自动发现（扫 8790 + 历史 + 手动优先），新增 `/api/tre/discover`

## 客户端说明

- `docs/APP同步接口.md` 与 3.4.3 版逐字节一致（48,212 B），`/api/m/*` 契约未变，本版无代码改动
- `POST /api/bus/device`、`/api/tre/discover` 均为服务端/Web 端接口，客户端不调用
- A4 自有差异（`/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` path 分支、`negativeButton` 文案）原样保留

## 产物

- `yuedu_app_3.4.8.1.apk`（armeabi-v7a，v1 + v2 双签）

包名 `io.legado.api19`，版号 `3.4.8.1` / versionCode `3400801`，minSdk 19 / targetSdk 30，无 debuggable。
