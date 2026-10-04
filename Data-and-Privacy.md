# 数据与隐私

## 下次打开为什么还有记录

数据保存在本地 JSON 文件里。启动时直接读取保存的登录状态、扫描记录、Steam 库和最近一次操作结果；重新扫描或同步才更新官网状态。会话过期后重新登录即可。

| 运行方式 | 默认数据目录 |
| --- | --- |
| Windows EXE（完整版和 Edge 版） | `%LOCALAPPDATA%\HumbleKeyManager\data` |
| 源码版，从项目目录启动 | `.humble-bundle-keys/web/` |

两种 EXE 共用一个目录，更新程序时保留它。项目没有硬编码某个人的旧项目路径。

## 保存了哪些东西

| 文件 / 目录 | 内容 |
| --- | --- |
| `inventory.json` | 游戏记录、已刮取的 Key 和刮取时间 |
| `storage_state.json` | Humble 登录会话 |
| `steam-storage-state.json` | Steam 登录会话 |
| `steam.json` | Steam 库与激活结果，激活记录用 Key 摘要索引 |
| `hb-activations.json` | 按 HB 账户保存的本系统成功激活标记与本地账户信息 |
| `key-tags.json` | 按 HB 账户保存的标签和激活排除设置，不另存明文 Key |
| `key-availability.json` | 已确认过期、暂时缺货、需关联 Epic 账户等标记 |
| `operation-report.json` | 最近一次刮取汇总，不包含 Key 文本 |
| `orders-cache/`、`months-cache/` | 扫描缓存 |
| `scan.log` | 轮转诊断日志，不记录原始 Key、Cookie 或订单链接 |

历史刮取时间没有记录时显示「未知」，不会把扫描时间当作刮取时间。

## 备份和迁移

先退出程序，再备份整个数据目录。

从源码版迁到 EXE：把 `.humble-bundle-keys/web/` 内的文件复制到 `%LOCALAPPDATA%\HumbleKeyManager\data`。两种 EXE 之间切换不用搬数据。

源码版也可以用 `--data-dir "旧数据目录"` 指定位置，或在项目目录创建 `data-dir.local.txt`，只写一行数据目录的完整路径。双击 `start-web.cmd` 时会读取这个本机配置。

## 账户和本地会话

HB 标签和成功激活标记按账户分开保存。Steam 激活结果按目标 Steam 账户记录；切换 HB 账户后请重新扫描。

登录和扫描使用独立浏览器会话，不读取日常 Edge 的浏览记录，也不保存密码。服务只监听本机回环地址。

数据目录里有真实 Key 和登录会话，不要上传或分享。仓库和发布包不包含个人账户数据，相关文件已被 Git 忽略。CSV 导出是否包含 Key 由界面的「显示 Key」开关决定。
