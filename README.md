# SlimeVR Toolbox

> 面向 SlimeVR 全身动捕的自动重连、动作同步与动捕调优工具箱。

![Version](https://img.shields.io/badge/version-1.3-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4)
![Java](https://img.shields.io/badge/Java-21-orange)
![SlimeVR](https://img.shields.io/badge/SlimeVR-21.1.0-purple)

SlimeVR Toolbox 是一个独立开发的 SlimeVR 辅助工具。项目最初是为了解决 VRChat 全身动捕使用过程中追踪器掉线、重复重连，以及 Wi-Fi 和无线接收器混用时的动作不同步问题而开发的。

工具不会替换 Steam 中的 SlimeVR 原始文件，也不需要刷写追踪器固件。

## 主要功能

### 自动识别与重连

- 实时显示追踪器在线状态，自动识别新接入的设备。
- 根据硬件地址识别 Wi-Fi 追踪器，支持多设备独立恢复。
- 在直连无法恢复时，尝试建立独立的本机 UDP 中转。
- 监测原生 HID 无线接收器下的追踪器，等待其自动恢复发包，不主动重启共享接收器。
- 不主动重置姿态、重新校准或修改 SlimeVR 配置。

### 动作同步

- 支持同一 SlimeVR Server 中 Wi-Fi（UDP）与原生 HID 追踪器的混合使用。
- 通过采集运动数据估计两组追踪器的相对延迟。
- 支持自动测量及 0–35 ms 手动补偿，通过延迟较快的一组减小时间差。
- 支持暂停、恢复和保存补偿设置；单组在线时自动停用补偿。

### 动捕调优

- 提供仅观察、轻柔、标准三种档位，默认仅观察。
- 对静止时持续出现的小幅航向偏差进行有限修正。
- 舞蹈模式可记录参考站姿，并在重新站稳时检查相对偏差。
- 可选 DeepSeek API 分析统计摘要，核心功能无需 API Key，模型不参与逐帧动捕计算。

### 状态与诊断

- Windows 系统托盘后台运行。
- 查看设备状态、重连记录、同步结果和诊断信息。
- 关闭主窗口后仍可继续监测；退出工具时停止由工具维持的中转。

## 运行环境

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows x64 |
| Java | JDK 21 |
| SlimeVR | Steam 版 v21.1.0 |
| Wi-Fi 追踪器 | 兼容 SlimeVR UDP 协议，端口 6969 |
| 无线接收器 | 由 SlimeVR 原生 HID 接口识别 |
| 网络 | 本机与 Wi-Fi 追踪器处于可互访的私有 IPv4 局域网 |

**注意：** 当前版本仍包含固定的 JDK 与 SlimeVR 安装路径。不同电脑可能需要修改源码后重新构建。动作同步与动捕调优还会校验 SlimeVR 的版本及文件 SHA-256，因此不保证兼容其他版本。

## 快速开始

1. 安装并正常配置 SlimeVR Server 和追踪器。
2. 下载本项目提供的 v1.3 安装包，安装前退出旧版工具。
3. 启动 SlimeVR Toolbox，确认追踪器状态。
4. 若只使用自动重连功能，可正常从 Steam 启动 SlimeVR。
5. 若需要动作同步或动捕调优，请从工具内选择「启动 SlimeVR（带同步）」。
6. 在完成正常佩戴和校准后，根据实际情况调整同步或调优设置。

## 从源码构建

安装 JDK 21，并确认本机已安装兼容版本的 SlimeVR。

根据实际安装位置调整以下文件中的路径：

- `build.ps1`
- `guard/Launch.cs`
- `shared/FilesSync.java`

在源码根目录打开 PowerShell：

```powershell
.\build.ps1
```

如需额外执行 UDP 回环测试：

```powershell
.\build.ps1 -WithLoopback
```

构建产物位于 `dist/`，包含启动器及相关 JAR 文件。运行时请保留完整目录结构，并将使用说明放入产物目录。

## 项目结构

```text
guard/       桌面界面、追踪器监测、重连、网络诊断
server/      动作同步、姿态调优、测量与舞蹈模式
shared/      公共配置、版本校验及控制文件
tools/       SlimeVR 同步覆盖类构建工具
tests/       离线模拟与回归测试
build.ps1    构建与打包脚本
server.mf    服务端模块清单
```

## 兼容性与限制

- 自动重连不能强制唤醒断电、固件卡死或无法接入网络的追踪器。
- 原生 HID 接收器依赖其自身的回连机制；不支持强制重新配对所有设备。
- 延迟补偿仅针对稳定的组间时差，无法消除丢包、随机抖动或传感器漂移。
- 动捕微调属于估计修正，不能替代外部定位系统，也无法保证消除全部漂移。
- 当前 v1.3 打包记录中 13 项离线测试通过；不同硬件组合和实际游戏环境仍需进一步验证。

## 隐私

核心功能在本地运行。DeepSeek 分析默认关闭，主动启用后仅提交统计摘要，不提交原始姿态、MAC 地址、设备名称或本地日志。API 调用可能产生费用。

提交 Issue 前，请注意脱敏日志中的局域网地址等信息。

## 反馈与贡献

欢迎通过 Issues 提交 Bug、兼容性反馈及功能建议，也欢迎提交 Pull Request。

反馈时建议附上：

- SlimeVR Server 版本
- 追踪器型号、固件和连接方式
- 工具版本
- 问题复现步骤及脱敏后的日志

## 致谢

感谢 [SlimeVR](https://github.com/SlimeVR/SlimeVR-Server) 开源社区。

本项目为独立的第三方辅助工具，并非 SlimeVR 官方产品。
