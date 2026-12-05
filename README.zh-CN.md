# Air-Force

[English](README.md) | [简体中文](README.zh-CN.md)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

**Air-Force** 是一款面向 BGMI / PUBG Mobile 玩家的 Android 游戏优化与温控遥测应用。它把一堆 `adb shell` 调优命令变成几次点击：开玩前一键加速，游戏中减少无线电干扰，实时查看温度和掉帧情况，玩完再一键还原。

**无需 root**。命令通过内置无线 ADB、Shizuku（均为 shell 权限，UID 2000）执行，也可选 root。

> 包名：`com.airforce.boost` · 最低 SDK 26（Android 8.0）· Kotlin + Jetpack Compose

## 功能

### 指挥甲板（Boost）
- 一键 **BOOST ON**、**BOOST & PLAY**（加速后直接启动游戏）、**COOL-DOWN & RESTORE**（撤销所有改动）。
- 锁定 60Hz 刷新率；通过 `cmd game` 降低游戏分辨率（0.65x）并限制帧率。
- 提升触控与动画响应；开启勿扰以屏蔽横幅通知。
- 私人 DNS 设为 Cloudflare `1.1.1.1`；Doze 白名单与活跃待机锁定。
- 修复音频 HAL 的"机器人声"，冻结占 CPU 的后台进程，清理内存。
- 可选的内核 VM sysctl 调优（仅 root）。

### RadioOff（纯净信号模式）
- 保持移动数据开启，同时关闭 Wi-Fi、NFC、GPS 轮询和基站重扫。
- 智能识别蓝牙耳机：保持蓝牙音频连接，同时关闭 BLE 后台扫描。

### 实时遥测与诊断
- CPU、机身、电池温度；温控等级；CPU 频率降频检测。
- GPU 负载、RAM/PSS、ping 延迟、SurfaceFlinger 掉帧、后台高占用进程。
- 5 秒实时诊断观察，并自动生成根因分析报告。

### 权限后端

| 后端 | 权限 | 说明 |
|---|---|---|
| 内置无线 ADB | shell（UID 2000） | 内置，无需 Shizuku。通过系统"无线调试"配对（Android 11+）。Boost 会保持 Wi-Fi 开启以维持连接。 |
| Shizuku | shell（UID 2000） | 通过 AIDL `UserService`。 |
| Root（`su`） | root | 解锁内核 VM sysctl 调优。 |
| 本地回退 | 应用 | 仅限只读的设备 API。 |

## 快速开始

1. 安装 APK（来自 CI 构建产物或自行构建，见下文）。
2. 选择后端：
   - **无线 ADB：** 在手机上开启 *开发者选项 → 无线调试*，点 *使用配对码配对设备*，再把主机、配对端口、配对码、连接端口填入 Air-Force 的 ADB 面板。
   - **Shizuku：** 先启动 Shizuku，并授权 Air-Force。
   - **Root：** 按提示授予 `su` 权限。
3. 打开指挥甲板，选择游戏，点 **BOOST & PLAY**。
4. 玩完后点 **COOL-DOWN & RESTORE** 还原设置。

支持的游戏包名：BGMI（`com.pubg.imobile`）、BGMI Lite（`com.krafton.bgmilite`）、PUBG Mobile 国际服（`com.tencent.ig`）、韩服（`com.pubg.krmobile`）、越南服（`com.vng.pubgmobile`）以及 `com.rekoo.pubgm`。

## 从源码构建

环境要求：**JDK 21**、带 **platform 37** 的 Android SDK，首次同步需要联网（wrapper 会下载 Gradle 9.6.1）。

```bash
git clone <你的仓库地址>
cd Air-Force
./gradlew :app:assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

按 CI 的方式跑测试和 lint：

```bash
./gradlew :app:assembleDebug testDebugUnitTest lintDebug --stacktrace
```

如果提示找不到 SDK，在根目录创建 `local.properties`，写入 `sdk.dir=/你的/Android/sdk路径`。

### 用 GitHub Actions 构建

每次向 `main` 推送或提交 PR 都会运行 `.github/workflows/ci.yml`：跑测试、lint、构建 debug APK，并上传名为 `AirForce-debug-apk` 的产物（`AirForce-debug.apk`）。也可以在 **Actions** 页手动点 *Run workflow* 触发。

### Release 构建

`:app:assembleRelease` 会启用 R8 混淆压缩和资源裁剪，但项目没有自带 release 签名配置。发布前请添加你自己的 keystore 和 `signingConfigs.release`。

## 项目结构

```
app/       Compose 界面、ViewModel、命令脚本、Shell 后端（ADB / Shizuku / root）
libadb/    内置并打过补丁的 libadb-android（无线 ADB、TLS 配对）
```

### 本地 `:libadb` 模块

`app` 依赖本地 `:libadb` 模块，而不是上游 AAR。它源自 [MuntashirAkon/libadb-android](https://github.com/MuntashirAkon/libadb-android) v3.1.1，并修复了流关闭时的 `IOException` 与读线程死锁、`AdbInputStream` 缓冲区读取、异常 cause 丢失、`open()` 同步以及配对 socket 超时等问题。详见 [`libadb/PATCHES.md`](libadb/PATCHES.md)。

## 安全提示

- Boost 会修改系统设置（显示、DNS、Doze、勿扰、无线电等）。用完请务必点 **COOL-DOWN & RESTORE**；如果感觉异常，重启手机可重置大部分临时设置。
- 仅 root 可用的调优会修改内核参数，风险自负。
- 这是个人调优工具，与 Krafton、腾讯或任何游戏发行商无关，也不会修改游戏文件或内存。

## 致谢

- [libadb-android](https://github.com/MuntashirAkon/libadb-android)（Muntashir Al-Islam）
- [Shizuku](https://github.com/RikkaApps/Shizuku)（RikkaApps）
- Conscrypt 与 Bouncy Castle（TLS 与密钥处理）

## 许可证

Air-Force 采用 [Apache License 2.0](LICENSE) 许可证。

内置的 `libadb/` 模块保留其上游许可证（本项目按 `GPL-3.0-or-later OR Apache-2.0` 中的 Apache-2.0 选项使用，另含 `BSD-3-Clause` 部分），详见 `libadb/COPYING` 和 `libadb/LICENSES/`。
