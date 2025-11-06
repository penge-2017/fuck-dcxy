# 滇池学院校园网自动认证脚本

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


## 📖 简介 (Introduction)

本项目为滇池学院提供一个自动化、跨平台的校园网登录解决方案。通过一系列轻量级脚本，用户可以实现一键登录或开机/定时自动登录，免去每次连接网络时手动打开登录页面以及扫码微信进入学服系统的繁琐认证操作，需要上网认证的账号与密码。**项目核心价值: 自动化、便捷、高效**。如有学术交流，技术疑问可以**联系QQ:631759716**

## ✨ 主要特性 (Features)

- 💻 **跨平台支持**: 提供原生 `Linux (Bash)`、`Mac（Bash）`、`Windows (CMD)`。
- 🚀 **一键执行**: 简单配置后，双击或单条命令即可完成网络认证。
- ⚙️ **轻松配置**: 仅需在命令行中输入你的账号和密码。
- ⏰ **支持自动化**: 可轻松与系统的定时任务工具（如 Linux/Mac 的 `Crontab`、Windows 的 `任务计划程序`）集成，实现开机自启或断线重连。
- 🌐 **高兼容性**: 理论上兼容所有可以运行相应环境的设备，OpenWrt，Linux，Mac，Windows 任何系统。

## 🚀 使用指南 (Usage)

### 第一步：克隆并配置项目

首先，将本项目克隆到你的本地计算机。

```bash
git clone https://github.com/penge-2017/fuck-dcxy.git
cd fuck-dcxy
```

然后，你需要根据你选择的脚本类型，编辑对应的文件并填入你的校园网账号和密码。

---

### 1. Linux (Bash 脚本)

**文件**: `fuck_dcxyxy.sh`
1. **授予执行权限**: 在终端中，为脚本添加可执行权限。
    ```bash
    chmod +x ./Linux/fuck_dcxy.sh
    ```
2. **运行脚本**:
    ```bash
    ./Linux/fuck_dcxy.sh
    ```
---
### 2. Mac (Bash 脚本)

**文件**: `fuck_dcxyxy.sh`
1. **授予执行权限**: 在终端中，为脚本添加可执行权限。
    ```bash
    chmod +x ./Mac/fuck_dcxy.sh
    ```
2. **运行脚本**:
    ```bash
    ./Mac/fuck_dcxy.sh
    ```
---

### 3. Windows脚本

**文件**: `fuck_dcxyxy.bat`
    - 进入本项目 Windows 目录中，双击运行即可
    - **【重要】** 如果遇到执行策略问题导致脚本无法运行，请先以**管理员身份**打开，然后执行以下命令以允许运行本地脚本（此操作仅需进行一次）：
---


## 🤖扩展（Extend）

为了达到“开机即用”或“断线重连”的效果，你可以将脚本配置为系统服务或定时任务。

### Linux: 使用 `crontab`

1.  打开 `crontab` 编辑器：
    ```bash
    crontab -e
    ```
2.  添加以下任一任务：
    - **开机自动运行**:
      ```
      @reboot /path/to/your/Linux/fuck_dcxy.sh > /dev/null 2>&1
      ```
    - **定时检查 (例如每5分钟)**: 适用于网络不稳定的情况，可以实现自动重连。
      ```
      */5 * * * * /path/to/your/Linux/fuck_dcxy.sh > /dev/null 2>&1
      ```
    > **注意**: 请将 `/path/to/your/Linux/fuck_dcxy.sh` 替换为你脚本的**绝对路径**。

### Windows: 使用 `任务计划程序 (Task Scheduler)`

1.  打开“任务计划程序”（可在开始菜单搜索）。
2.  在右侧操作栏中，点击“创建基本任务...”。
3.  **名称**: 任意填写，例如 `CampusNetLogin`。
4.  **触发器**: 选择“计算机启动时”或“当前用户登录时”。
5.  **操作**: 选择“启动程序”。
6.  **程序或脚本**: 填入 `cmd.exe`。
7.  **添加参数 (可选)**: 填入 `-ExecutionPolicy Bypass -File "C:\path\to\your\fuck_dcxy.bat"`。
    > **注意**: 请将 `C:\path\to\your\fuck_dcxy.bat` 替换为你脚本的**绝对路径**。
8.  完成创建。

## ⚠️ 免责声明 (Disclaimer)

- 本项目为个人开发的非官方工具，仅供学习和技术交流使用。
- 请勿用于任何商业或非法用途。
- 因使用本项目导致的任何账号安全问题或网络故障，项目作者概不负责。
- 校园网认证接口可能会变更，届时脚本可能会失效，需要进行相应更新。

## 📄 开源许可 (License)

本项目采用 [MIT License](LICENSE) 开源许可。

