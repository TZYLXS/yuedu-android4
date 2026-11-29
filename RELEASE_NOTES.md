# 阅读 4.0.5.2（Android 4.0 版）

本版不跟进新上游版本（FnReader 仍为 `v4.0.5`，main `b584ce3`），修传书格式白名单写死的问题，与阅读Pro 逐条对齐。

## 本版内容

- 修 `FnReaderRemote.uploadEbook()` 扩展名校验：写死的 `UPLOAD_EXTS` 换成 `allowedUploadExts(info)`，优先读服务端 `GET /api/ebook/upload` 返回的 `formats`（`4.0.3` 起含 `md`、`4.0.5` 起含 `nb`），为空回落本地清单 `LOCAL_UPLOAD_EXTS`
- 拒绝提示改动态拼接，不再硬写固定格式清单
- 4.0.5.1 的 `.nb→md` 回显分支由此可达：上传 `.nb` 后服务端转 Markdown，状态里显示 `.md` 文件名
- A4 自有差异（`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案）未动

## 下载

- `yuedu_app_4.0.5.2.apk`（armeabi-v7a，v1 + v2 双签）

## 校验

包名 `io.legado.api19`，版号 `4.0.5.2` / versionCode `4000502`，minSdk 19 / targetSdk 30，无 debuggable。

## 说明

- `.nb` 要服务端 `4.0.5` 及以上才会转 Markdown；更老的服务端返回 400 `code:"nb-convert"` 或直接拒收
- API 19 设备传大文件仍受内存限制，单文件上限由服务端 `maxMB` 下发
- 本版无接口、字段、鉴权变化，已配对设备升级后配置不变

