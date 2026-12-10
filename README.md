# binfen · 缤纷色彩

**缤纷色彩桌面 AI 工作台的公开安装包与更新分发仓库。**

[下载预览版](https://github.com/bobojiayou/aiapp-releases/releases) · [v0.1.6 完整发布说明](docs/releases/v0.1.6.md)

在同一工作台中开展对话、处理文件、查看改动、运行任务，并通过 MCP 与 Skills 连接业务能力。
源码独立维护；本仓库提供产品说明、安装包和更新元数据，下载与检查更新无需登录 GitHub。

## 主要功能

- 在工作目录中对话、阅读资料、整理文件、处理数据、生成内容和执行任务。
- 保存与恢复会话，查看任务过程、文件预览、Git 改动和集成终端。
- 登录或配置模型服务，连接兼容接口和模型网关。
- 通过 MCP 和 Skills 扩展业务能力，连接企业系统与操作流程。

## 通用产品与企业 AI 落地服务

| 层次 | 提供的内容 |
| --- | --- |
| binfen 通用产品 | 桌面 Agent、会话、任务、文件、模型连接，以及 MCP 和 Skills 接入与配置 |
| 企业定制能力 | 业务 MCP、企业知识资料、业务 Skills、模板和验收样例 |
| 客户交付 | 按客户选择品牌、能力清单、数据目录、模型配置和更新来源 |

具体业务连接器按企业需求装配和验收。蔬东坡 ERP 采购域属于
[企业 AI 落地案例](docs/enterprise-cases/sdp-purchase.md)，不属于通用版的标准业务功能。
现有 v0.1.6 历史包仍携带案例资源，构建隔离尚待实施，详情见案例文档。

## 当前可下载版本：v0.1.6

Windows 和 Mac 安装包均已公开，下载无需登录 GitHub。请选择与系统和芯片匹配的文件。

| 平台 | 架构 | 安装包 |
| --- | --- | --- |
| Windows 10 1809+ / Windows 11（支持目标） | x64 | [Windows 安装程序](https://github.com/bobojiayou/aiapp-releases/releases/download/v0.1.6/binfen-0.1.6-windows-x64-setup.exe) |
| macOS 13+ | Apple Silicon（M 系列） | [Mac Apple Silicon DMG](https://github.com/bobojiayou/aiapp-releases/releases/download/v0.1.6/binfen-0.1.6-arm64.dmg) |
| macOS 13+ | Intel | [Mac Intel DMG](https://github.com/bobojiayou/aiapp-releases/releases/download/v0.1.6/binfen-0.1.6.dmg) |

Mac 用户可在“苹果菜单 → 关于本机”确认芯片。ZIP 及其他附件见
[v0.1.6 发布页](https://github.com/bobojiayou/aiapp-releases/releases/tag/v0.1.6)，其他平台请查看历史发行资产。

Windows 安装包尚未配置发布者签名；Mac 安装包尚未完成 Developer ID 签名与 Apple 公证。
Windows 原生安装与完整业务验收、Mac Intel 原生硬件验收仍待完成，当前版本用于预览与反馈。

## v0.1.6 更新

- 完善 MCP 配置机制，支持已装配服务的字段配置、启停和工具检查；具体业务服务由企业交付选择。
- 新用户默认使用简体中文，保留已保存的语言选择，修复输入框占位文案恢复英文的问题。
- 统一 binfen 产品品牌，完善本地服务断连后的重试和重启入口。
- 提供 Windows x64、Mac Apple Silicon 与 Mac Intel 安装包及更新元数据。

[阅读 v0.1.6 完整发布说明](docs/releases/v0.1.6.md)：包含功能、安装包选择、安装与升级步骤、
扩展能力边界、14 个分发附件、文件校验和各平台验证范围。

## 安装与更新

1. Windows 下载 EXE 并按向导安装；Mac 打开 DMG，将 **binfen.app** 拖入“应用程序”。
2. 打开 binfen，在设置中登录或配置模型服务，选择工作目录，开始任务。
3. 升级前保存工作，结束运行中的任务并关闭集成终端。Mac 当前预览版使用新 DMG 手动替换旧应用。

Windows 包内置 Python、Git Bash/Git 和 Electron Node 运行环境，无需另装开发工具或 WSL。
Windows 更新检查、元数据与安装器链路已配置，自动安装和实际升级仍需 Windows 实机验证。
应用内下载与重启安装分别确认，运行中的任务或终端会阻止更新安装。

preview 为预览渠道，stable 为正式渠道；版本是否已发布，以 Releases 页面为准。
v0.1.6 的分发文件包含 `SHA256SUMS-desktop.txt`、`release-manifest.json`、
Windows 的 `latest.yml` 和双架构 Mac 的 `latest-mac.yml`，用于文件校验、版本追溯与更新发现。

## 模型与数据

客户端在本地运行。调用云模型时，提交的内容会发送给所选服务商，模型使用费用由该服务商计费。
本地客户端不代表完整离线处理。命令使用当前系统账户权限，当前版本不提供执行沙箱。
企业系统的授权与最终业务记录由连接器和业务系统校验。

## 许可证与第三方组件

安装包保留适用的许可证、版权和第三方声明，随包提供 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`。
