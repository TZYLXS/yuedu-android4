# 阅读 4.0.7.1（Android 4.0 版）

同步 FnReader `v4.0.7`（main `c2daa33`），与阅读Pro 对齐。**本版仅同步服务端版本，无客户端代码改动。**

## 本版内容

- 上游 `v4.0.7` 合并 4.0.6：阅读页正文区动态 Markdown、目录空/书源失效保留外壳与「换源 / 重试 / 返回书架」
- `/api/m/search` 只调整返回顺序（同名/前缀优先、包含其次、稳定排序），字段与结构不变，客户端无需适配
- 服务端其余改动均在 Web UI，与客户端无关
- 保留 4.0.5.2 的传书格式白名单修复（跟服务端 `formats` 走，`nb` / `md` 可传）
- A4 自有差异（`openWebShelf` 的 `/app/legado-web`、`rawServer` 判 `/app/`、`serverBase` 的 path 分支、`negativeButton` 文案）未动

## 下载

- `yuedu_app_4.0.7.1.apk`（armeabi-v7a，v1 + v2 双签）

## 校验

包名 `io.legado.api19`，版号 `4.0.7.1` / versionCode `4000701`，minSdk 19 / targetSdk 30，无 debuggable。

## 说明

- 搜索排序变化只影响结果顺序，不影响客户端解析
- `.nb` 转 Markdown 仍需服务端 ≥4.0.5
- 本版无接口、字段、鉴权变化，已配对设备升级后配置不变

