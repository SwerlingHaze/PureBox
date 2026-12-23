# PureBox 发布仓库（Release-only Shell）

此仓库仅用于托管 PureBox 客户端的**公开发布安装包与更新清单**（GitHub Releases），不包含源代码、节点配置或任何个人数据。

## 下载与安装

请前往右侧 **Releases** 页面下载对应平台最新安装包：

- **Windows（x64）**：`PureBox-vX.Y.Z-Setup.exe`
- **Android（arm64-v8a）**：`PureBox-vX.Y.Z-arm64.apk`
- **校验与更新清单**：`latest.json`（含 SHA-256 校验值）

## 客户端内检查更新

1. 打开 PureBox 客户端（Windows：**分流与设置 → 软件更新**；Android：**连接页 → 基础配置 → GitHub 更新仓库**）。
2. 默认已指向 `SwerlingHaze/purebox`（也可按需修改为其他 `owner/repo`）。
3. 点击 **检查更新** 即可自动比对最新版本、下载安装包并校验 SHA-256。

> 隐私说明：客户端默认关闭启动自动检查，仅在手动点击检查更新（或用户显式开启“启动自动检查”）时向 `api.github.com` 发起只读请求，不会上传任何节点信息、UUID、本地路径或设备标识。
