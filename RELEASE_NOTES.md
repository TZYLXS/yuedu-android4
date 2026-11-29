# 阅读 4.0.2.1（Android 4.0 版）

跟进 FnReader `4.0.2`（含 `4.0.0` / `4.0.1`）。**本版新增「扫码接入」，协议按 §17.9 改为一次性配对码换令牌。**

## 上游变化

- FnReader `v4.0.2`（main `05ea98587`，2026-11-29T20:34:25Z）：TRE 派发白名单移除 md（本地 `mdToChapters` 秒级解析），md/TXT 分章跳过书首书名与元信息
- `v4.0.1`：扫码安全加固——二维码不含 apiToken，改一次性配对码（10 分钟、单次、按 IP 限流），新增 `POST /api/connect/pair`
- `v4.0.0`：设置页 Chrome 风格卡片布局；TRE 并入手机接入；设备列表显示服务端评分；扫码接入二维码（`/api/connect/qr`，`fnreader-connect` 协议）

## 协议与文档

- `docs/APP同步接口.md` 48,212 → 49,875 B，新增 §17.9：payload 带 `pairToken`，扫码后 `POST {base}/api/connect/pair` 换 apiToken
- `docs/软总线路由与权重.md` 6,886 → 7,111 B：`/api/bus` 返回设备 `score`
- `/api/m/*` 契约未变，§17.8 `markdown` 回传照旧

## 客户端改动

- 与 Pro 逐条对齐：设置 → 手机解析 新增「扫码接入」（内置 `ui/qrcode/QrCodeActivity`），`FnReaderRemote.pair()` 换令牌，`403` / `429` / `404` 分别提示过期复用、限流、服务端版本过低
- 老二维码（带 `token`）直接写入，纯地址二维码只填地址；令牌为空时不发 `X-Api-Token`
- 本端自有差异原样保留：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 产物

- `yuedu_app_4.0.2.1.apk`（armeabi-v7a，v1 + v2 双签）

包名 `io.legado.api19`，版号 `4.0.2.1` / versionCode `4000201`，minSdk 19 / targetSdk 30，无 debuggable。
