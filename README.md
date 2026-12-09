# 缤芬色彩 · binfen

缤芬色彩桌面 Agent 的公开安装包与更新分发仓库。

[下载安装包](https://github.com/bobojiayou/aiapp-releases/releases)

本仓库仅提供产品说明、安装包和更新元数据。客户端源码独立维护，不需要用户登录 GitHub 即可检查更新。

## 安装与更新

- macOS：根据芯片选择 Apple Silicon（arm64）或 Intel（x64）安装包。
- Linux x64：提供 AppImage、deb 和 RPM，以每个 Release 的实际产物为准。
- Windows：暂未纳入正式发行矩阵。
- preview 是预览版本；stable 是正式版本。版本是否已经发布，以 Releases 页面为准。
- 应用设置中可以检查更新。下载和安装分别确认，运行任务时不会直接退出应用安装。
- 未经 Developer ID 签名、公证的 macOS 预览版采用下载 DMG 后手动升级。
- 旧版本若关闭了更新检查，需要手动安装带有新更新链路的版本。

每次发布附带 SHA-256 校验清单和 release-manifest.json，用于核对安装包与对应源码版本。

## 模型与数据

客户端在本地运行，使用用户配置的模型服务。调用云模型时，提交的内容会发送给该模型服务商。
本地运行不等于模型处理过程完全离线。模型费用由所选服务的计费方式决定。

执行命令使用当前系统用户的权限；本版本不提供执行沙箱隔离。
请勿在公开 Issue 中上传 ERP 凭据、API Key、企业业务资料或带敏感信息的日志。

客户端基于 MIT 许可的 Freehand 开发，安装包保留上游版权和第三方许可声明。
