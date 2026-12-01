# 阅读（API19）4.0.16.1

同步 FnReader `v4.0.16`（tag `4e37042e`，2026-12-01T00:29:37Z）与 main `fee48296`（2026-12-01T01:06:02Z），与「阅读Pro」同版号。**本版有客户端代码改动：本地书墓碑双向同步与设备归属。**

## 本版内容

- 上游契约（`docs/APP同步接口.md` §20）：`localFile` / `local://` 本地书同步受删除墓碑约束，重复上报返回 `skippedDeleted`，恢复需 `force:true`；`x-device-id` 记为 `addedBy`
- 客户端改动（与 Pro 逐条对齐，保留 A4 自有差异）：
  - 新增远端墓碑 `fnReaderShelfRemoteDeleted`：网页端删掉的书不再被 App 推回
  - 本机墓碑按 `bookUrl` + 规范书名双重拦截，同名副本也无法顶回已删的书
  - 解析 `/api/m/books`、`/api/m/progress/batch` 的 `skippedDeleted`，同步摘要展示
  - 所有上报带 `X-Device-Id`（`AppConst.androidId`）
  - 设置页新增「恢复已删的书」：清墓碑 + `force:true` 重推
- 服务端其余改动（章节上限可配、`/api/m/bus`、设备 TTL）不影响本端
- 版本：服务端 `4.0.16` → 客户端 `4.0.16.1` / `4001601`
- 产物：`yuedu_app_4.0.16.1.apk`（armeabi-v7a，v1+v2 双签，minSdk 19）