# MCPanel · 逐风工作室

> 一个初中生课余独立开发的 Minecraft 服务器开服面板：在 Linux 服务器上装一下，就能用网页多开服务器、调内存、改参数、备份和切换存档。

![status](https://img.shields.io/badge/status-v1.1.2%20released-green) ![license](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)

> ✅ **v1.1.2 基础版已发布**（见 [Releases](./releases)）。当前发行包仅含编译后的 Linux x64 程序、部署脚本与文档，**不含源码、Windows 桌面客户端与付费内容**。

## 支持这个项目

免费版会一直能用，不赞助也不影响使用。如果觉得项目有意思，欢迎来爱发电看看：

- 爱发电主页：**[https://afdian.com/a/Windchaser_Studio](https://afdian.com/a/Windchaser_Studio)**
- 作者：逐风工作室（个人创作者，一名喜欢折腾 Minecraft 服务器和嵌入式的初三学生）

## 问题反馈

使用中遇到**任何报错、异常或建议**，欢迎发邮件告诉我（建议附上报错截图、系统版本和复现步骤， logs 里请先删掉密钥等敏感信息）：

- 邮箱：**[2586402820@qq.com](mailto:2586402820@qq.com)**

## 这是什么

MCPanel 想做的事很简单：让开 MC 服务器这件事，不用从"先学三天 Linux"开始。

- **一键开服**：在服务器上跑一个安装脚本，自动生成 HTTPS 证书、安全入口并配好开机自启
- **官方源安装**：Paper / Purpur / Fabric / Quilt / Forge / NeoForge / Vanilla，多镜像测速选最快、断点续传
- **多开与内存调配**：网页管理多个实例，独立端口、内存、JVM 参数，不用天天敲命令
- **参数与存档**：改 `server.properties`、导出 / 导入 / 热备份 / 多存档互相切换
- **实时控制台**：SSE 实时日志、指令发送、资源统计、故障自动解析
- **连接提示**：启动成功自动弹出完整 `公网IP:端口` 与云安全组放行步骤
- **中英双语**：全界面支持中文 / English 随时切换，安装时可用 `--lang zh|en` 选择默认语言
- **自动检测更新**：登录后自动检查 GitHub Releases，发现新版本弹窗询问是否升级；强制更新仅提示不可忽略
- **脱敏日志导出**：一键导出已脱敏诊断日志下载到本地；自动上报失败时弹窗询问是否导出并手动发邮件给开发者
- **免费基础版永久可用**：2 个实例、多开、内存调配、控制台、基础参数、手动备份 / 导出 / 切换存档

## 快速开始

从 [Releases](./releases) 下载最新 `mcpanel-v1.1.2-linux-x64.tar.gz` 与 `SHA256SUMS`，上传到 Ubuntu 22.04 / Debian 12 服务器：

```bash
tar -xzf mcpanel-v1.1.2-linux-x64.tar.gz
cd mcpanel-v1.1.2-linux-x64
sha256sum -c SHA256SUMS
sudo bash install.sh --local-dir "$PWD" --https --lang zh
```

脚本会自动检测公网 IP，打印访问地址（含随机安全入口）和首次管理员密钥。浏览器打开即可登录，新建实例后会自动下载服务端核心与合适的 Java，启动时会弹出连接地址与云安全组放行提示。详细步骤见 [`docs/重装部署指南.md`](docs/重装部署指南.md)（或 Releases 中的部署指南）。

## 平台

| 端 | 状态 |
|---|---|
| Linux 服务端（守护进程 + 网页面板，多实例） | ✅ v1.1.2 已发布 |
| Windows 桌面客户端 | ⏳ 后续版本 |

## 路线图（Roadmap）

- [x] 需求梳理与 v1.0 项目计划
- [x] v1.0 免费基础版：一键安装脚本 + 守护进程 + 网页面板 + 官方源安装器
- [x] 存档备份与切换、参数面板、资源监控、故障自动解析
- [x] v1.1.2 自动检测 GitHub 更新并询问是否升级，支持强制更新提示
- [ ] Windows 桌面客户端（后续版本）
- [ ] 增强功能与付费校验（后续版本，未开放）

## 使用许可

本发布包**不公开源码，保留所有权利**。

- **允许**：个人在自己的服务器上部署使用。
- **禁止**：反编译、修改后发布或分发、二次创作、商用、打包转售、去除署名。
- 如需其他授权，请先联系作者（逐风工作室）取得书面许可。

## 说明

- 本项目**不包含**任何 Minecraft 游戏文件或 Mojang 资源；服务端核心需自行从官方源下载
- 本项目与 Mojang / Microsoft 无任何关联
- MCPanel 目前为个人业余项目，更新节奏会受学业影响（考试前可能变慢），请见谅

---

# MCPanel · Windchaser Studio

> A Minecraft server management panel built by a junior high school student in his spare time: install it on a Linux server, then manage multiple servers, allocate memory, edit properties, and back up or switch worlds from a web browser.

![status](https://img.shields.io/badge/status-v1.1.2%20released-green) ![license](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)

> ✅ **v1.1.2 Basic Edition released** (see [Releases](./releases)). The release package contains only the compiled Linux x64 program, deployment scripts, and documentation — **no source code, no Windows desktop client, and no paid features**.

## Support this project

The free edition will always stay free — no sponsorship required. If you like the project, feel free to visit the Afdian page:

- Afdian: **[https://afdian.com/a/Windchaser_Studio](https://afdian.com/a/Windchaser_Studio)**
- Author: Windchaser Studio (an individual creator, a junior high school student who enjoys tinkering with Minecraft servers and embedded systems)

## Report an Issue

If you run into **any error, unexpected behavior, or have a suggestion**, please email me (include a screenshot, your OS version, and steps to reproduce; remove any API keys or other secrets from logs first):

- Email: **[2586402820@qq.com](mailto:2586402820@qq.com)**

## What is MCPanel

The goal is simple: running a Minecraft server shouldn't start with "spend three days learning Linux".

- **One-click setup**: a single install script configures HTTPS, a random security entry, and systemd auto-start
- **Official sources**: Paper / Purpur / Fabric / Quilt / Forge / NeoForge / Vanilla; fastest-mirror selection and resumable downloads
- **Multiple instances & memory**: manage independent ports, RAM, and JVM arguments in the browser
- **Properties & worlds**: edit `server.properties`, export / import / hot-backup / switch between worlds
- **Live console**: SSE real-time logs, command sending, resource stats, and automatic error diagnosis
- **Connection popup**: shows the full `public IP:port` and cloud security-group steps on successful start
- **Bilingual UI**: full Chinese / English interface, switch anytime; choose the default language at install with `--lang zh|en`
- **Automatic update check**: checks GitHub Releases on login and asks before upgrading; mandatory updates show a non-dismissible notice
- **Redacted log export**: download redacted diagnostic logs locally; if upload fails, a dialog offers to export and email them manually
- **Free forever**: 2 instances, console, basic properties, manual backup / export / world switching

## Quick Start

Download `mcpanel-v1.1.2-linux-x64.tar.gz` and `SHA256SUMS` from [Releases](./releases) and upload them to an Ubuntu 22.04 / Debian 12 server:

```bash
tar -xzf mcpanel-v1.1.2-linux-x64.tar.gz
cd mcpanel-v1.1.2-linux-x64
sha256sum -c SHA256SUMS
sudo bash install.sh --local-dir "$PWD" --https --lang zh
```

The script detects your public IP and prints the full access URL (with a random security entry) and the initial admin key. Open the URL in a browser to log in; creating an instance automatically downloads the server core and a compatible Java runtime, and starting it pops up the connection address and security-group instructions. See the deployment guide in Releases for full details.

## Platforms

| Platform | Status |
|---|---|
| Linux server (daemon + web panel, multi-instance) | ✅ v1.1.2 released |
| Windows desktop client | ⏳ Planned |

## Roadmap

- [x] Requirements and v1.0 plan
- [x] v1.0 free basic edition: installer + daemon + web panel + official source downloader
- [x] World backup & switching, properties panel, resource monitoring, automatic error diagnosis
- [x] v1.1.2 Automatic GitHub update check with confirmation, mandatory update notices
- [ ] Windows desktop client (planned)
- [ ] Enhanced features & payment verification (planned, not open yet)

## License

This release **does not include source code. All rights reserved**.

- **Allowed**: personal deployment on your own server.
- **Prohibited**: reverse engineering, modified redistribution, derivative works, commercial use, resale, or removing attribution.
- Contact the author (Windchaser Studio) for written permission for any other use.

## Notes

- This project **does not include** any Minecraft game files or Mojang assets; server cores must be downloaded from official sources
- MCPanel is not affiliated with Mojang / Microsoft
- This is a personal hobby project; update pace may slow down during exam periods
