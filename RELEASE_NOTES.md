# 阅读（API19）4.0.13.1

同步 FnReader `v4.0.13`（main `bb317e0d`，2026-11-30T01:07:58Z），与「阅读Pro」同版号。**本版仅同步服务端版本，无客户端代码改动。**

## 本版内容

- 服务端 4.0.11 / 4.0.12 / 4.0.13 三连发均为服务端内部修复：代理 md 的 `tocHash` 必填与 409 拒绝、`complete=0` 判定前移、删除电子书回退 `shelf.localMd`、自动加书与 pending 升级尊重删除墓碑。
- 客户端契约核对：`docs/APP同步接口.md` 未变（50,153 B），`/api/m/*` 契约零变化；本端不传 `bookUrl` / `tocHash` / `complete`，不受影响。
- `4.0.10.1` 起的 `.nb` 客户端本地转 Markdown 不变。
- 版本：服务端 `4.0.13` → 客户端 `4.0.13.1` / versionCode `4001301`。
- 产物：`yuedu_app_4.0.13.1.apk`（armeabi-v7a，v1 + v2 双签，minSdk 19 / targetSdk 30）