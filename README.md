# Eous

简体中文 | [English](README_EN.md)

![version](https://img.shields.io/badge/version-0.2.2-blue)
![license](https://img.shields.io/badge/license-AGPL--3.0--only-green)

面向 Windows x64 的客户端配套补丁（`Eous.exe` + `Corona.dll`），当前支持客户端版本 `CNBetaWin3.5.1`（默认禁用近距/低角度自由视角角色虚化）。客户端连接机制与偏移基于 **ReversedRooms** 开源项目 [Storyteller](https://git.xeondev.com/CovenantOfDayat/storyteller) 的研究成果，配合 [Pyrois](https://github.com/Antiony043/Pyrois) 与 [Phaethon](https://github.com/Antiony043/Phaethon) 本地服务端使用。

## 下载与使用

需要单独下载补丁时，**[点击此处前往 Releases 页面下载](https://github.com/Antiony043/Eous/releases)** `Eous-0.2.2-win-x64.zip`（Pyrois 桌面包已内置，无需重复下载）。

1. 解压获得 `Eous.exe` 与 `Corona.dll`。
2. 将这两个文件复制到 `CNBetaWin3.5.1` 游戏目录，与 `ZenlessZoneZeroBeta.exe` 同级（如果使用 Pyrois 桌面端，可直接在界面点 **安装补丁到游戏目录**）。
3. 先启动本地服务端（[Pyrois](https://github.com/Antiony043/Pyrois) 或 [Phaethon](https://github.com/Antiony043/Phaethon)）。
4. 运行 `Eous.exe` 启动游戏（若系统弹出管理员权限提示请允许；排查问题可先执行 `Eous.exe --check` 检查客户端文件哈希）。

## 从源码构建

需要 Zig `0.17.0`（见 `.zigversion`）：[Windows x86_64](https://ziglang.org/download/0.17.0/zig-x86_64-windows-0.17.0.zip) · [其他平台](https://ziglang.org/download/)。

```powershell
zig version
zig build -Doptimize=ReleaseFast
zig build test
```

编译产物位于 `zig-out/bin/`，测试不启动真实游戏。

## 可选外置覆盖（`eous/`）

默认连接参数（`http://127.0.0.1:20100`）已内置于 [src/defaults.zig](src/defaults.zig)，直接放入两个文件即可运行。仅在需要自定义端点或公钥时创建 `eous/` 目录：

```text
游戏目录/
  ZenlessZoneZeroBeta.exe
  GameAssembly.dll
  Eous.exe
  Corona.dll
  eous/                  # 可选覆盖
    server_pc.json
    sdk_public_key.xml
    server_public_key.xml
    crypto-string.txt
```

## 致谢与社区

> **声明：** 本项目由个人独立维护，**作者并非 ReversedRooms 成员**。

连接偏移与注入机制参考自 **ReversedRooms** 与 **Xeon**（[CovenantOfDayat/storyteller](https://git.xeondev.com/CovenantOfDayat/storyteller) · [remielle/thaumiel](https://git.xeondev.com/remielle/thaumiel)）。ReversedRooms 社区（Eous 使用问题请直接在本仓库提交 Issue）：

- [Zinni Discord](https://cecilia.xeondev.com) · [ReversedRooms Discord](https://discord.xeondev.com) · [Telegram](https://t.me/reversedrooms)

## 开源许可

本项目自有源码采用 [AGPL-3.0-only](LICENSE)，按原样提供，不附带任何担保。第三方来源详见 [THIRD_PARTY.md](THIRD_PARTY.md) 与 [Remielle-patch-AGPL-3.0.txt](licenses/Remielle-patch-AGPL-3.0.txt)。
