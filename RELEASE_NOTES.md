# 阅读（API19）4.0.18.1

同步 FnReader `v4.0.18`（tag `93272eb`，2026-12-01T10:36:59Z），与「阅读Pro」同版号。**本版有客户端代码改动：目录接口 409 `needToc` 的自动重试（与 Pro 同构）。**

## 本版内容

- 上游 4.0.18 变化（服务端）：
  - 超长单章不再卡死：`paragraphsToMarkdown` 由 O(n²) 改为线性拼接
  - 书源解析全部下放 worker，单任务 30 秒超时，卡住即重建 worker
  - `/api/m/toc`、`/api/m/content`（含 `/api/m/legado/*`）在目录未就绪或上次解析失败（10 分钟冷却）时返回 `409` + `{error,needToc:true,retryAfter}`，原先是 `502`
- 客户端改动：
  - `FnReaderRemote` 新增 `TocProbe` 与 `probeToc`（`GET /api/m/toc` 探测一次），`needTocText` 把 409 needToc 翻成人话并接入 `explain`
  - `FnReaderAutoSync.handleLoadTocError`：打开飞牛书「加载目录失败」时先探测服务端，`needToc` 按 `retryAfter`（3–600 秒）自动重试，目录已就绪则立即重新加载
  - `ReadBookViewModel.loadChapterList` 失败分支接入该处理，非飞牛书或未配置服务器时保持原提示
  - A4 自有差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案未动
- 契约零变化的部分：`/api/m/cover` 的 `coverVer`、书架/进度、软总线任务类型与超时、鉴权均未改
- 文档：`README.md`、`docs/API19移植说明.md`、`docs/飞牛书库接入.md`、`docs/app回传接受规范.md`（新增 §42）、应用内 `updateLog.md` 已同步
- 版本：服务端 `4.0.18` → 客户端 `4.0.18.1` / versionCode `4001801`
- 产物：`yuedu_app_4.0.18.1.apk`（armeabi-v7a，v1+v2 双签，minSdk 19）
