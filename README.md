# VS Code 免安装便携版（Windows 11）

微软官方 **Visual Studio Code 1.148.0 stable** 的 Windows ZIP 发行版备份。ZIP 版是官方支持的「免安装 / 便携」发行形式：解压即用，无安装程序、无管理员权限、不写注册表。

## 下载

到 [Releases](../../releases) 页面下载 `VSCode-win32-x64-1.148.0.zip`。

| 项目 | 值 |
| --- | --- |
| 版本 | 1.148.0（stable，2026-11-24 构建） |
| commit | `661626d0e72f97806550790a98fb87116c9db825` |
| 架构 | win32-x64（x86-64，适用于绝大多数 Windows 11） |
| 大小 | 405,659,975 字节 |
| SHA-256 | `56ee0e1f9bd36c55c84bfc435971c9a95802a80197f7cc13c009bf686187abc7` |

## 用法

1. 解压到任意目录，例如 `D:\Tools\VSCode`（建议路径不含中文和空格）。
2. 进入解压出的文件夹，双击 `Code.exe` 启动。
3. （可选，真便携）在 `Code.exe` 同级新建名为 `data` 的目录，此后设置、扩展、缓存、登录状态都会保存在 `data\user-data` 和 `data\extensions`，不污染 `C:\Users\...\AppData`，整个文件夹可拷到 U 盘或其它电脑。
4. （可选）把 `<解压目录>\bin` 加入 `PATH`，即可在终端用 `code .`。

## 说明

- 本仓库只是官方安装包的镜像备份，未修改任何程序文件；请以官方渠道为准：<https://code.visualstudio.com/download>
- 官方便携模式文档：<https://code.visualstudio.com/docs/setup/portable>
- ZIP 便携版不支持自动更新：换新版时下载新 ZIP 解压，把旧的 `data` 目录整体复制过去即可。
- ARM64 设备（骁龙 X Elite 等）请改用：<https://code.visualstudio.com/sha/download?build=stable&os=win32-arm64-archive>
