# 阅读（API19 / A4）4.0.24.1

> 本版仅同步服务端版本，无客户端代码改动。跟进 FnReader `4.0.21 → 4.0.24` 四个连续版本（`/api/m/*` 契约保持不变），A4 自有差异全部保留。

## 跟进的上游版本

- FnReader `v4.0.24`（Latest，tag/commit `d9fbf12`，2026-12-01T19:44:55Z）：`release(v4.0.24): 4.0.24 加书即预热目录`，文档提交 `b40b793`
- 中间版本 `v4.0.21`（`ff01181`）、`v4.0.22`（`bcf7c84`）、`v4.0.23`（`b3fe322`）

## 本版变更（客户端代码无改动）

- 版号 `4.0.24.1` / versionCode `4002401`，与 Pro 仓、`D:\iot\VERSION` 同步，按服务端 `4.0.24` 对齐
- 文档同步：`README.md`、`RELEASE_NOTES.md`、`docs/API19移植说明.md`、`docs/飞牛书库接入.md`、`docs/app回传接受规范.md`（§45）、应用内 `assets/updateLog.md` 顶部新段、`.github/prune-releases.json` → `{"keep":["v4.0.24.1"]}`
- A4 自有差异全部保留：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 服务端 4.0.21–4.0.24 变更摘要

- 4.0.21：P0/P1/P2 一批——更新包白名单与自动安装默认关闭、SSRF 校验、请求池与预取限流；目录 SWR + `tocAt`、段落级进度、失败章节重试、目录分页、键盘翻页、`POST /api/cache/book` 按书清缓存、外链图片走 `/api/image` 代理、登录令牌 timing-safe 比较 + IP 限流、进度改存 `progress.json`
- 4.0.22：修 `/api/health` 崩溃
- 4.0.23：网页书架「发起 TOC（大屏/客户端）」经 `POST /api/toc/remote` 下发 `toc` 任务
- 4.0.24：加书即预热目录，新建书时自动派 `toc` 任务（软总线优先，30s/90s/300s 退避，`local://`/`ebook://` 跳过）

## 契约核对结论

- `/api/m/toc`、`/api/m/content`、`/api/m/sync`、`/api/m/cover`、`/api/m/bus` 与 4.0.20 逐行比对完全一致
- `/api/m/books`、`/api/m/progress/batch` 响应字段未变，仅服务端内部改写入 `progress.json` 并对新建书预热目录
- `/api/toc` 新增的 `tocAt`/`stale` 仅作用于 Web 端，APK 不受影响
- 客户端已通告并处理 `toc` 任务（18s 超时、独立双线程队列），4.0.23/4.0.24 下发的目录任务可直接接住
- 封面契约沿用 4.0.20.1；`409 needToc` 目录保护沿用 4.0.18.1

## 产物

- `yuedu_app_4.0.24.1.apk`（armeabi-v7a，minSdk 19 / target 30，v1 + v2 双签，MultiDex）

## 校验

- `aapt2 dump badging`：包名 `io.legado.api19`、versionCode `4002401`、versionName `4.0.24.1`、ABI `armeabi-v7a`、sdk 19/30
- `apksigner verify`：v1 + v2 通过，证书 SHA-256 `81CE1C10…EF0F`（与历史包一致）
- 包内 `AndroidManifest.xml` 无 `debuggable`；包内 `assets/updateLog.md` 首条为 `**2026/12/02（4.0.24.1）**`
