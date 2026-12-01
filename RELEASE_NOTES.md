# 阅读（API19）4.0.17.1

同步 FnReader `v4.0.17`（tag `62fc680`，1122 已升级），与「阅读Pro」同版号。**本版有客户端代码改动：手动换封面同步到服务端与 Web（与 Pro 同构）。**

## 本版内容

- 原先断在三处，本版逐个补齐：
  - 采集层只读 `coverUrl`，而 App 内手动换封面写的是 `customCoverUrl` —— 现在 `coverSourceOf` 按 `customCoverUrl` 优先取值，`localCoverData`、`hasCover`、手动「同步书架」全部同源
  - 已同步过的书只进进度分支，补封面又被「服务端封面含 `/api/covers/` 就判不用修」挡住 —— 现在补封面条件放宽为「服务端缺 或 本机封面指纹变了」，新增 `coverSig`（本地文件 `size:mtime`、在线地址取 URL）
  - 换封面不触发同步 —— 新增 `scheduleCoverPush`（2 秒去抖，只打 `POST /api/m/cover`），接到换封面、编辑保存、自动搜封面三处
- 服务端 4.0.17 契约：
  - `POST /api/m/cover` 与 `/api/m/books` 内嵌 `coverData` 接受可选 `coverVer`；文件名 `sha1(bookUrl+"|"+coverVer)`，每次换封面都是新文件名，绕开 `/api/covers/` 的 7 天缓存
  - 响应 `{ok,coverUrl,size,book,coverVer}`；换封面后删除旧 `/api/covers/<file>`
  - 广播 `{type:"cover",bookUrl,coverUrl,coverVer}`，Web 书架自动重绘；`GET /api/books` 新增 `coverAt` / `coverSource`
- 文档：`README.md`、`docs/API19移植说明.md`、`docs/飞牛书库接入.md`（新增第九节）、`docs/app回传接受规范.md`（新增 §41）、应用内 `updateLog.md` 已同步
- 版本：服务端 `4.0.17` → 客户端 `4.0.17.1` / versionCode `4001701`
- 产物：`yuedu_app_4.0.17.1.apk`（armeabi-v7a，v1+v2 双签，minSdk 19）
