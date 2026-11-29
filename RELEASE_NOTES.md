# 阅读 4.0.5.1（Android 4.0 版）

跟进 FnReader `v4.0.3` → `v4.0.4` → `v4.0.5`（main `b584ce3`，2026-11-29T21:45:30Z）。

## 本版内容

- 与 Pro 逐条对齐：协议新增 §18「鉴权与访问模式（4.0.3+）」——服务端默认广域网模式必须登录，除 `/api/health`、`/api/login`、`/api/connect/pair` 外所有 `/api/*` 都要令牌或登录 cookie；`lan` 模式仅私网免登录
- 鉴权链路核对：App 按 `X-Api-Token` 头鉴权，传书令牌每次 `GET /api/ebook/upload` 现取并按 `X-Upload-Token` 发送、401 `upload-token` 自动重取，不读 `/api/config` 的 `uploadToken`——接口与字段未变
- 401 登录门禁专门提示：wan 门禁开着而 App 没令牌时提示去网页登录取令牌或用「扫码接入」，不再笼统报「令牌不对」
- 传书 `.nb`：服务端 4.0.5 内置 `.nb → Markdown` 转换，上传完成后状态里回显转换出来的 `.md` 文件名
- 服务端同期（客户端契约不变）：4.0.4 `/api/m/ebook/part` 接受 TRE 令牌、TRE 配置归入「引擎与解析」并支持令牌有效期；4.0.3 安全加固（API 门禁、配置白名单、目录根校验、SSRF/CORS 收紧）
- A4 自有差异保持不变：`openWebShelf` 走 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案

## 下载

- `yuedu_app_4.0.5.1.apk`（armeabi-v7a，v1 + v2 双签）

适用 Android 4.4–5.1（API 19–22），minSdk 19 / targetSdk 30。

## 校验

包名 `io.legado.api19`，版号 `4.0.5.1` / versionCode `4000501`，无 debuggable。

## 说明

- 4.0.3+ 的登录门禁需要服务端 `4.0.3` 及以上；老服务端行为不变
- 传书支持格式由服务端 `GET /api/ebook/upload` 返回的 `formats` 决定，`4.0.5` 起包含 `nb`
