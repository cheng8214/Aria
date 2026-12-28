# Aria

> 用 Leno 写的粉色系桌面音乐播放器：搜索、试听、下载、歌单、评论、桌面歌词。
> Windows 单文件分发，解压即用，不需要安装任何运行时。

Aria 的客户端（Leno + SDL3）和服务端（[lenoAriaServer](https://gitee.com/cheng8214/lenoAriaServer)）全部是 Leno 代码，
没有 Electron / 浏览器内核，打包后就是一个 `aria.exe`。

## 界面预览

| 首页 · 继续收听 / 为你推荐 | 搜索结果 · 无损音质与下载 |
|:---:|:---:|
| ![首页](docs/screenshots/home.jpg) | ![搜索结果](docs/screenshots/search.png) |

| 发现 · 精选歌单 / 热门歌手 | 广场 · 热门下载 / 歌单广场 / 动态 |
|:---:|:---:|
| ![发现](docs/screenshots/discover.jpg) | ![广场](docs/screenshots/square.png) |

## 功能

- **音乐**：搜索、排行榜、发现、试听、下载（可选格式 / 歌词 / 封面 / 内嵌标签）
- **曲库**：首页「继续收听 / 为你推荐」、我喜欢、最近播放、本地音乐
- **歌单**：本地歌单、在线歌单详情、分享到广场、点赞与评论（支持回复）
- **歌词**：歌词页 + 桌面歌词（逐字、配色、锁定 / 点击穿透）
- **账号**：注册 / 登录（密保找回）、昵称签名头像、收藏与歌单同步、消息通知
- **界面**：自绘标题栏、粉色主题、自定义背景图 + 蒙版、播放列表 / 音量浮层、系统托盘
- **其他**：自动检查更新、下载目录与缓存目录可配

## 下载

- GitHub Releases：<https://github.com/cheng8214/Aria/releases>
- Gitee Releases：<https://gitee.com/cheng8214/Aria/releases>

系统要求：Windows 10 / 11 x64。下载 `aria.exe` 后放到任意可写目录，双击运行即可。

首次启动会弹出登录浮层，注册或登录后使用（账号用于同步收藏 / 歌单 / 评论 / 消息）。
服务端地址默认 `https://s4.v100.vip:5767`，本地调试可在「设置 → 服务器地址」改。

## 从源码运行 / 打包

需要 Leno 0.3.x（`leno.exe`）以及 `leno.toml` 里声明的模块包（LenoSDL3 / LenoWeb / LenoMusic /
LenoSqlite / LenoCrypto / LenoResult / LenoUUID / LenoHTTP / LenoCompress / LenoSys）。

```powershell
# 直接解释执行
leno.exe aria.leno

# 打包成单文件（产物 dist\aria.exe）
leno.exe -p --onefile aria.leno
```

## 配置与数据

| 位置 | 内容 |
|---|---|
| `cache/` | 试听音频、封面缓存、`library.json`（收藏 / 最近播放）、播放会话 |
| `cache/covers/` | 歌曲封面 / 歌单封面 |
| `account.json` | 登录凭据（含 token，**不要提交 / 分享**） |
| 设置 → 常规 | 下载线程数、缓存目录、最近播放条数、关闭行为、桌面歌词开关 |
| 设置 → 下载 | 优先格式、音质、歌词 / 封面 / 内嵌选项 |
| 设置 → 外观 | 背景图、蒙版透明度 |
| 设置 → 账号 | 服务端地址、登录态、退出登录 |

## 服务端

账号、歌单分享、评论、消息通知、客户端更新的服务端是独立仓库
**[lenoAriaServer](https://gitee.com/cheng8214/lenoAriaServer)**（LenoHTTP + LenoSqlite，
`server.exe` 单文件部署，数据在 `data/aria.db`）。

## 技术

- 语言：Leno（静态类型、字节码 VM、内置 HTTP / 线程 / SQLite / FFI）
- 界面：LenoSDL3（自绘控件：VBox / HBox / ScrollView / Table / TabControl / OverlayDialog …）
- 音频：LenoMusic（miniaudio）
- 网络：LenoWeb（酷我搜索 / 榜单 / 直链）与 LenoHTTP（账号服务端）
- 无第三方运行时依赖，单文件打包，资源内嵌

## 许可

[Apache License 2.0](LICENSE)。

本项目仅供个人学习与交流，不提供任何音频存储；曲库、封面等资源来自第三方公开接口，
版权归原平台与权利人所有，请勿用于商业用途或二次分发受版权保护的内容。
