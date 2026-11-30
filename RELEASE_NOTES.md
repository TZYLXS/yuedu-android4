# 阅读（API19）4.0.15.1

同步 FnReader `v4.0.15`（main `4d79f8fe`，2026-11-30T01:33:34Z），与「阅读Pro」同版号。**本版仅同步服务端版本，无客户端代码改动。**

## 本版内容

- 上游 `v4.0.14` / `v4.0.15` 两版均为 Web/服务端内部逻辑：
  - `v4.0.14`：换源弹窗空书名 / Undefined 修复，`openSwitchSource` 只把带 `bookUrl` 与 `name` 的对象当书，避免误用事件对象
  - `v4.0.15`：删除墓碑改宽松书名匹配（`normName` 去空白/标点/书名号/前缀/扩展名并小写），`matchesName` 用于自动加书判断，网页显式加书时 `removeByName` 清同名墓碑
- 客户端契约核对：`docs/APP同步接口.md` 未在变更清单内，`/api/m/*` 契约零变化；本端不传 `bookUrl` / `tocHash` / `complete`，不受影响。
- `4.0.10.1` 起的 `.nb` 客户端本地转 Markdown 不变。
- 版本：服务端 `4.0.15` → 客户端 `4.0.15.1` / versionCode `4001501`。
- 产物：`yuedu_app_4.0.15.1.apk`（armeabi-v7a，v1 + v2 双签，minSdk 19 / targetSdk 30）
