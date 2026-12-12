<div align="center">

<img src="docs/icon.png" width="128" alt="VidNex" />

<h1>VidNex</h1>

<p><b>跨平台桌面播放器</b> · 聚合电视盒子订阅、豆瓣／TMDB 元数据与弹幕，libmpv 自渲染</p>

<p><sub>订阅由你自己导入，播放器只管播得稳、找得准。</sub></p>

<p>
  <a href="https://github.com/saikul0571/vidnex-releases/releases/latest"><img src="https://img.shields.io/github/v/release/saikul0571/vidnex-releases?label=version&color=ff4d6d" alt="version" /></a>
  <a href="https://github.com/saikul0571/vidnex-releases/releases"><img src="https://img.shields.io/github/downloads/saikul0571/vidnex-releases/total?label=downloads&color=2f9e44" alt="downloads" /></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-111111?logo=apple&logoColor=white" alt="macOS" />
  <img src="https://img.shields.io/badge/Windows-10%2021H2%2B-0078d4?logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Qt-6.9-41cd52?logo=qt&logoColor=white" alt="Qt" />
  <img src="https://img.shields.io/badge/license-Proprietary-6c757d" alt="license" />
</p>

<p>
  <a href="#下载"><b>下载安装</b></a> ·
  <a href="#截图">截图</a> ·
  <a href="#特性">特性</a> ·
  <a href="#常见问题">常见问题</a>
</p>

</div>

---

## 下载

从 **[最新版 Releases](https://github.com/saikul0571/vidnex-releases/releases/latest)** 下载对应包：

| 平台 | 文件 | 体积 |
|---|---|---|
| macOS 12+（Apple Silicon / Intel） | `VidNex-1.0.4.dmg` | 132.6 MiB |
| Windows 10 21H2+ / 11（x64） | `VidNex-1.0.4-setup.exe` | 106.7 MiB |

最新版的完整说明（这一版改了什么、校验值）见 **<a href="https://github.com/saikul0571/vidnex-releases/releases/latest">Releases 页面</a>**。

## 截图

<div align="center">
  <img src="docs/screenshots/home.png" alt="首页" />
  <br />
  <sub><b>首页</b> — Hero 轮播按类目混排（TMDB 趋势 / 电影 / 剧集 / 综艺），右侧是继续播放</sub>
</div>

<div align="center">
  <img src="docs/screenshots/detail.png" alt="详情页" />
  <br />
  <sub><b>详情页</b> — 横图铺满、简介就地展开、下方是相似推荐；播放源按需搜索</sub>
</div>

## 特性

#### 播放

- ⚡ **系统级硬解** — macOS VideoToolbox / Windows D3D11VA；libmpv 自渲染进 QML，ASS 弹幕轨由 libass 渲染
- 🔁 **续播与换源** — 按条目记忆音量／音轨／字幕，换源后自动回到原进度
- 💬 **弹幕** — dandanplay v2 协议，内置 danmu-api 随包运行，按集匹配、可屏蔽词
- 📺 **直播聚合** — M3U / TXT 导入，频道名归一聚合，XMLTV 与 DIYP 节目单（EPG）

#### 找片

- 🎭 **豆瓣 + TMDB 双元数据** — 侧栏五页与合集接口；海报优先 TMDB、封面优先豆瓣，缺图自动补齐
- 🎞 **首页轮播** — 按类目分名额混排（TMDB 趋势 / 电影 / 剧集 / 综艺）；缺横版的电影自动去 TMDB 补图，大图先取原图、3 秒没到再降档顶上
- 🩺 **源可运行性判定** — 每个源标注类型与不可用原因（如「需要 Java 运行时」），不假装能用；支持逐源体检与速度排序

#### 源与网络

- 📚 **订阅生态** — 单仓 / 多仓 / 本地文件 / 手动采集接口；四类源可跑：JSON、XML（苹果 CMS RSS）、XBPQ 规则、JS 脚本
- 🌐 **网络策略** — 直连优先，连不上才走系统代理；同一 host 成功后 10 分钟内优先代理，避免反复撞超时

#### 平台与维护

- 🖥️ **跨平台同一份代码** — macOS 12+ 与 Windows 10 21H2+，共用 C++／QML 主体，仅平台层分叉
- 🔄 **自己会更** — 启动静默检查、后台下载，下次启动再问装不装；更新说明直接显示在提示框里
- 🔍 **可诊断** — 启动耗时、首帧、卡顿、慢 SQL、硬解实况都进日志

## 常见问题

**macOS 提示「来自身份不明的开发者」，打不开？**
本版没有 Apple 开发者签名。在图标上**右键 →「打开」**，或执行一次：

```bash
xattr -dr com.apple.quarantine /Applications/VidNex.app
```

**Windows 安装时 SmartScreen 拦了？**
点「更多信息 → 仍要运行」。安装包未签名，这是预期行为。

**装过 1.0.3，怎么没提示更新？**
1.0.3 的安装包不含更新器，需要**手动下载 1.0.4 装一次**；从 1.0.4 起才能自动更新。

**首页大图有时是模糊的？**
首页大图依赖 TMDB 图床。网络不好时先出模糊占位图，3 秒内拿不到高清就保持模糊版，不会白屏。

**软件自带片源吗？**
不带。订阅、直播源都由你自己导入。

## 关于这个仓库

本仓库只放**安装包与更新清单**，源码不公开。

- 每个正式版本对应一个 Release（tag `vX.Y.Z`），资产包含安装包与 `latest.json`
- 客户端自动更新的清单地址：`https://gh-proxy.org/https://github.com/saikul0571/vidnex-releases/releases/latest/download/latest.json`

## 许可证与声明

本项目自有代码 **All rights reserved**，源码不公开。随包的第三方组件按其各自许可证分发，详见安装包内 `LICENSES/`。

本软件不内置、不提供、也不推荐任何片源。所有影片、直播与订阅内容均来自用户自行导入的配置，请自行确认其合法性并遵守当地平台服务条款。项目与任何内容提供方无关联。
