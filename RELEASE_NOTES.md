# 阅读 4.0.8.1（Android 4.0 版）

同步 FnReader `v4.0.8`（main `92ef5898`，2026-11-29T22:24:04Z），与阅读Pro 逐条对齐。本版跟进「传书改传整本 Markdown」的规范变化，并修正传书完成提示的误报。

## 本版内容

- 服务端把 `.md` 升为一等传书格式：裸 body 上传后扫描、按 `#/##` 分章入库
- 同名重传：同 size 返回 `duplicate:true`；不同 size 覆盖旧条目，不再产生「书名 (2).md」
- `.nb` 仍兼容（服务端转 md），4.0.8 官方推荐直接传整本 `.md`
- 客户端：传书 `Content-Type` 按扩展名给（`.md/.markdown` → `text/markdown`，其余 `application/octet-stream`）
- 客户端：`UPLOAD_MIMES` 补 `text/markdown` / `text/x-markdown`；入口文案改为「md 最稳，nb 由服务端转换」
- 客户端：完成提示按真实状态分支 —— `duplicate` 显示「未重复上传」；`sha1` 为空时提示「已接收但未入库，改传 .md 更稳」，不再谎报可直接阅读
- A4 自有差异（`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案）未动

## 下载

- `yuedu_app_4.0.8.1.apk`（armeabi-v7a，Android 4.4–5.1）

## 校验

包名 `io.legado.api19`，版号 `4.0.8.1` / versionCode `4000801`，minSdk 19 / targetSdk 30，v1+v2 双签，无 debuggable。

## 说明

- 传 `.md` 需服务端 ≥4.0.8 才有去重/覆盖
- `APP同步接口.md` 未变，其余契约不受影响
