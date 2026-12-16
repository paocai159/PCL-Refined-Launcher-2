# PCL Refined Launcher 2

[下载](https://github.com/paocai159/PCL-Refined-Launcher-2/releases) | [提交问题或建议](https://github.com/paocai159/PCL-Refined-Launcher-2/issues/new/choose) | [贡献指南](https://github.com/paocai159/PCL-Refined-Launcher-2/blob/dev/CONTRIBUTING.md)

PCL Refined Launcher 2 是**在 PCL 詩音（PCL Shion）的基础上**继续二次开发的第三方修改版。

本项目与 PCL 官方、PCL CE 社区、PCL 詩音 均无隶属关系，**请不要向上述任一上游仓库反馈本项目的问题**，有问题请在本仓库的 [Issues](https://github.com/paocai159/PCL-Refined-Launcher-2/issues) 提出。

> ⚠️ 本项目正处于**密集开发阶段**，功能与界面变动频繁，可能出现不稳定的情况。

## 🧬 本项目基于什么开发

**直接基线：** [`OrihaWeave/PCL-Shion`](https://github.com/OrihaWeave/PCL-Shion) 的 `dev` 分支（即 PCL 詩音 / PCL Shion）。

完整的代码传承关系如下，层级越靠下，本项目的改动越集中：

| 层级 | 项目 | 与本项目的关系 |
|---|---|---|
| 1 | [Plain Craft Launcher](https://github.com/Meloong-Git/PCL)（龙腾猫跃） | 最初的原创项目，仅通过继承链间接相关 |
| 2 | [PCL 社区版（PCL CE）](https://github.com/PCL-Community/PCL-CE) | 第二阶段上游，已进入维护阶段 |
| 3 | [PCL 詩音（PCL Shion）](https://github.com/OrihaWeave/PCL-Shion) | **本项目直接 fork 的基座**，Avalonia + .NET 10 架构、移除区域限制等都来自这里 |
| 4 | **PCL Refined Launcher 2** | 本仓库，在上面的基座上继续开发 |

需要说明的几点：

- 本项目的**代码主体、项目结构、`PCL.Shion.*` 解决方案与 Avalonia 界面框架均来自 PCL 詩音**，不是从 PCL CE 或原版 PCL 直接拉的；PCL CE 与 PCL 是通过 PCL 詩音间接继承的。
- 本项目对 PCL 詩音 的改动集中在：启动器账号体系与权限分层、界面与个性化、实用小工具，以及后续的功能补齐。
- 同步策略：定期合并 PCL 詩音 `dev` 分支的上游更新；冲突时的处理方式见贡献指南。
- 上游 PCL 詩音 已移除的区域限制等承诺，本项目继续沿用。

## ✨ 与上游的不同

### 承接自 PCL 詩音
- **移除区域限制**：上游 PCL CE 会根据系统地区、时区、语言判断用户是否位于中国大陆，并据此禁用 Minecraft 本体、整合包的下载、安装与补全。PCL 詩音 已完整移除该限制，本项目继续沿用，**承诺不会重新引入任何基于地区的功能限制**。
- **持续开发而非维护**：PCL CE 已进入维护阶段，不再受理新功能请求；本项目继续接受合理的新功能建议。
- **统一 Avalonia 界面**：旧版 WPF 源码已从上游移除，三个平台统一以 Avalonia 为正式入口。

### 本项目的改动
- 启动器内置账号体系：登录后可解锁云端配置同步、批量管理、优先更新通道等扩展功能。
- 更丰富的主题与个性化配置。
- 陆续加入实用小工具（启动参数模板、资源校验增强等）。
- 其余改动见 [Releases](https://github.com/paocai159/PCL-Refined-Launcher-2/releases) 更新说明。

## 🗺️ 开发计划

- **功能补齐**：跟随上游 PCL 詩音 的 Avalonia 迁移，补齐运行时自定义主页 XAML、在线模组更新等尚未对齐的能力。
- **账号与同步**：完善启动器账号的登录、权限分层与云端配置同步。
- **主题与个性化**：扩展主题系统与界面自定义选项。
- **新的联机方案**：评估不依赖 Natayark OpenID 的联机方案，作为现有方案的替代选择。
- **……以及更多**：欢迎在 Issues 提出你的想法。

## 💻 支持平台

全部构建使用 **Avalonia + .NET 10**，发布包均为 **framework-dependent**，不自带 .NET 运行时。

| 操作系统 | 界面与支持范围 | 环境要求 |
|---|---|---|
| Windows 11（x64 / ARM64） | 正式 Avalonia 界面 | 对应架构的 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) |
| Windows 10 22H2（x64） | 尽力兼容 | 同上 |
| macOS 15 或更高（Intel / Apple 芯片） | 正式 Avalonia 界面 | 对应架构的 .NET 10 Runtime |
| Linux（x64 / ARM64，glibc） | 正式 Avalonia 界面，X11 / XWayland | .NET 10 Runtime 和系统图形依赖 |
| 更早或其他操作系统 | 不在当前验证范围内 | 参考下方框架支持说明 |

安装普通 **.NET Runtime** 即可，不需要 Windows Desktop Runtime；已装同架构 .NET 10 SDK 也可运行。用 `dotnet --list-runtimes` 确认存在 `Microsoft.NETCore.App 10.x`。运行时架构必须与下载包一致。

具体系统版本与 Linux 依赖以 [.NET 10 支持列表](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)、[Avalonia 支持平台](https://docs.avaloniaui.net/docs/supported-platforms) 及 [Linux 部署说明](https://docs.avaloniaui.net/docs/platform-specific-guides/linux) 为准。CI 构建与自动化测试不代替各平台的真实游戏启动验收。

## 📦 下载哪个文件

在 [Releases](https://github.com/paocai159/PCL-Refined-Launcher-2/releases/latest) 页面的 Assets 中按下表选择；Beta 使用相同命名，把 `Release` 换成 `Beta`。所有包均需预先安装 .NET 10 Runtime。

| 系统 | 文件名 |
|---|---|
| Windows x64 | `PCL_Refined_Release_Avalonia_Windows-x64.exe` |
| Windows ARM64 | `PCL_Refined_Release_Avalonia_Windows-ARM64.exe` |
| macOS Apple 芯片 | `PCL_Refined_Release_Avalonia_macOS-AppleSilicon.tar.gz` |
| macOS Intel | `PCL_Refined_Release_Avalonia_macOS-Intel.tar.gz` |
| Linux x64 | `PCL_Refined_Release_Avalonia_Linux-x64.tar.gz` |
| Linux ARM64 | `PCL_Refined_Release_Avalonia_Linux-ARM64.tar.gz` |

Windows 为单个可执行文件；Linux 解压后运行可执行文件；macOS 解压后打开 `.app`。macOS 包未经过 Apple 公证，首次打开如被拦截，按 [Apple 官方说明](https://support.apple.com/en-us/102445) 进入「系统设置 → 隐私与安全性 → 仍要打开」。

### 从旧版升级

1. 安装与下载包同架构的 .NET 10 Runtime，再运行新版本。
2. 从旧 Avalonia 版本升级可沿用现有 Avalonia 数据。WPF 的设置与账号此前独立保存，不能直接覆盖到 Avalonia 数据；请保留旧目录，在新界面重新添加游戏目录并登录账号，原有存档与模组无需删除。
3. 后续构建只提供 Avalonia，不再生成 WPF 发行包。

### 已知功能差异

Avalonia 已成为默认入口，但与历史 WPF 版尚未完全对齐。启动脚本导出与测试游戏已在实例概览页提供（Windows 导出批处理，macOS / Linux 导出 shell 脚本，正版登录令牌会打码，因此脚本通常只适用于离线档案）。运行时自定义主页 XAML、部分加载器的安装与在线模组更新仍待补齐。

## 🛠️ 构建

安装 .NET 10 SDK 后执行：

```bash
dotnet build PCL.Shion.slnx -c Release
dotnet test PCL.Shion.Core.Test/PCL.Shion.Core.Test.csproj -c Release
dotnet test PCL.Shion.Test/PCL.Shion.Test.csproj -c Release
```

> 解决方案与项目名当前沿用上游 `PCL.Shion.*`，如已重命名请同步修改上面的路径。

发行构建、包检查与上游整合规范见贡献指南。

## 🔒 许可证

- 本仓库代码使用 [Apache License 2.0](https://github.com/paocai159/PCL-Refined-Launcher-2/blob/dev/LICENSE)
- 原 PCL 项目的《PCL 分发有限许可》与《PCL 存储库合理使用指南》保留在 `LICENCE-PCL`
- 上游 PCL 詩音、PCL CE 的许可证与版权声明需一并保留

## 🙏 致谢

- [龙腾猫跃](https://github.com/LTCatt) 与 [Plain Craft Launcher](https://github.com/Meloong-Git/PCL)：PCL 的原作者与原项目。[赞助龙腾猫跃](https://afdian.com/a/LTCat)
- [PCL-Community](https://github.com/PCL-Community) 与 [PCL CE](https://github.com/PCL-Community/PCL-CE)：所基于的社区版及其全体贡献者。
- [OrihaWeave](https://github.com/OrihaWeave) 与 [PCL 詩音](https://github.com/OrihaWeave/PCL-Shion)：本项目的直接上游及全体贡献者。
