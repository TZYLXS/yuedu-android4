# 阅读（API19）4.0.10.1

同步 FnReader `v4.0.10`（main `2a38f00`，2026-11-29T23:13:20Z），与「阅读Pro」同版号。本版唯一实质改动：**把 `.nb` 转 Markdown 挪到客户端本地做**，服务端只收成品 `.md`。

## 本版内容

- 传书面板选中 `.nb` 时，由本机 `FnReaderNb` 按上游 `nb.js` 同构规则解析：`FNBK1\0\0\0` 8 字节 magic + int32LE version + int32LE gzip 标志 + 40 字节 bookId + payload，gzip 与未压缩 payload 都支持，段落兼容 `paras` / `paragraphs` / `text` 三种写法。
- 拼装规则与服务端一致：`# 书名` / `> 来源：…` / `> 地址：…`，每章 `## 标题` + 段落；输出以 `<书名>.md` 上传，服务端不再走 nb 分支。
- 完成提示区分路径：`.nb` 显示「已转 Markdown 上传」并附「N 章 / M 字」，其余格式仍「已传」；上传大小取转换后的 md 字节数，规避媒体库元数据长度不符的老问题。
- 实测：同一份 nb 样本（gzip 392 B 与未压缩 552 B）上传后，客户端转出的 md 与服务端 `nb.js` 基准**逐字节一致**（357 B / 4 章 / 47 字），服务端入库 `chapters=4`、`status=complete`。
- 上游 4.0.9 的「代理 md 按 TOC 绑定」与 4.0.10 的「`complete=0` 不覆盖完整版本」只作用于带 `complete` 参数的代理上传，本端不传该参数，行为不变。

## 版本

- versionCode `4001001` / versionName `4.0.10.1`（与阅读Pro 共用版号）
- 产物：`yuedu_app_4.0.10.1.apk`（armeabi-v7a，v1 + v2 双签，minSdk 19 / targetSdk 30）