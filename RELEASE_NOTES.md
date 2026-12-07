# 阅读（API19 / A4）4.1.3.1

> 仅同步 FnReader `v4.1.1`–`v4.1.3`（服务端 `4.1.3`，main `211d494`）：客户端代码零改动，A4 自有差异与联网契约均不变。

## 本版说明

- 上游三个版本均为服务端自身修复，`/api/m/*` 路径与参数、回传字段、软总线任务类型与超时、错误码未变
- `/api/m/content` 新增本地 md/电子书直返（`via`、`markdown`），服务于网页端阅读；A4 正文走本机书源，不使用该接口
- toc 合并改按客户端回传顺序、URL 主键去重，本地独有章按相邻位置插入；本端回传顺序与新口径一致，无需改码
- 重启后 toc 任务重挂、同书任务复用 `reused:true`、`deviceSecret` 宽限收紧均为服务端行为，本端密钥附带逻辑不变
- A4 自有差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；minSdk 19 / target 30 与 MultiDex 不变
- 因此本版不打包任何客户端代码改动，只升版号

## 版本与产物

- versionName `4.1.3.1` / versionCode `4010301`（与 Pro 共用，对齐服务端 `4.1.3`）
- `yuedu_app_4.1.3.1.apk`（armeabi-v7a，单包）
- 包名 `io.legado.api19`，v1 + v2 双签，无 debuggable
- 上一版 4.1.0.1：跟进服务端 4.1.0，并修 `ReaderProvider` 导出无权限（signature 级）
