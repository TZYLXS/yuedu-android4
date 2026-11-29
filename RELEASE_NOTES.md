# 阅读 3.4.3.1（Android 4.0 版）

同步 FnReader `3.4.3`：正文接口新增 Markdown 字段，客户端 `content` 任务同步回传 `markdown`。两仓共用版号 `3.4.3.1` / versionCode `3400301`。

## 上游变化
- FnReader `v3.4.3`（main `2c033cc`，2026-11-29T17:43:45Z）：阅读界面改 Markdown 排版（Aa 可关闭），`/api/content` 新增 `markdown`
- `docs/APP同步接口.md` §17.8：`paragraphs` 结构不变，新增 `markdown`

## 客户端改动
- `FnReaderRemote.content` 回传新增 `markdown`（非空行按空行拼接），与 Pro 同口径
- A4 自有差异（`/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` path 分支、`negativeButton` 文案）未动
- 双向兼容：老服务端忽略新字段，老客户端缺字段时服务端按 `paragraphs` 渲染

## 产物
- `yuedu_app_3.4.3.1.apk`（armeabi-v7a，v1 + v2 双签）

包名 `io.legado.api19`，minSdk 19 / targetSdk 30，DEX 5 个，无 debuggable。