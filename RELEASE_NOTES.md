# 阅读（API19 / A4）4.1.0.1

> 跟进 FnReader 4.1.0（tag `cf1b90b`，main `0817347`）：停用书源下发、目录缓存合并回传、本地 PDF 不跨端；A4 自有差异全部保留。

## 服务端变化（4.1.0）

- `/api/m/sync` 新增 `disabledSources`；`shelf` 剔除本地 PDF，推 PDF 计入 `skippedPdf`
- `toc` 任务带 `chapters` 与 `mode:"cache-merge"`，服务端并集去重后写回并广播 SSE
- 任务锁：持有任务的设备离线即释放，排队任务重新派发
- 新增 `/api/client/apk`、`/api/client/apk/info` 客户端 APK 缓存（404 带 `fallback`）；书源批量启用为网页端功能

## 客户端变化

- `FnReaderRemote`：`setDisabledSources()` / `isSourceDisabled()`，派发前跳过停用书源（`SkipJobException`）
- `FnReaderRemote.toc()`：请求目录 + 本机缓存 + 线上目录并集去重，回传 `merged:true`
- `FnReaderAutoSync`：下发 `disabledSources`；推书与批量进度跳过本地 PDF
- A4 差异保留：`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案；minSdk 19 / target 30 与 MultiDex 不变

## 安全修复

- `ReaderProvider` 此前 `android:exported="true"` 且未声明任何权限，任意已安装应用可直接 `content query` 读取书架、书籍信息阅读进度，并可写入、删除书源与书籍（安全联测标为唯一“零前置条件可利用”项）
- 新增 signature 级权限 `io.legado.api19.permission.READER`，挂到 provider 的 `android:readPermission` / `android:writePermission`；同签名应用自动获授，非同签名第三方调用抛 `SecurityException`
- `android:exported` 仍为 `true`，保留与同证书应用对接的能力；如确认无此类对接，后续可进一步改为 `false`

## 版本与产物

- versionName `4.1.0.1` / versionCode `4010001`（与 Pro 共用，对齐服务端 `4.1.0`）
- `yuedu_app_4.1.0.1.apk`（armeabi-v7a，单包）
- 包名 `io.legado.api19`，v1 + v2 双签，无 debuggable
