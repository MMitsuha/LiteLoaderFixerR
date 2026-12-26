<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="LiteLoaderFixerR — 基于 PeNet 特征扫描定位 QQNT 关键函数的修复原型" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

![C#](https://img.shields.io/badge/C%23-.NET%208.0-7C3AED?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/UI-WPF%20Windows-0284C7?style=flat-square)
![PeNet](https://img.shields.io/badge/PE%20Parser-PeNet%204.0.2-8B5CF6?style=flat-square)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)](LICENSE.txt)

<p>
  <strong>Yet another LiteLoader fixer</strong><br>
  基于 C# / .NET 8 WPF 与 <code>PeNet</code> 的桌面工具原型，通过提取参考 Electron 二进制导出函数字节特征来定位 <code>QQ.exe</code> 中的关键函数 RVA。
</p>

<p>
  <a href="#核心能力与当前进度">核心能力</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#构建与运行">构建与运行</a> ·
  <a href="#项目结构">项目结构</a> ·
  <a href="#许可证">许可证</a>
</p>

</div>

---

> [!WARNING]
> **当前仓库处于早期开发原型（WIP）阶段**：自动定位 QQ 路径、读取版本以及基于 Electron 参考程序的 PE 导出函数特征提取与 `QQ.exe` RVA 匹配均已实现，但界面中 **“修复QQ”** 按钮对应的补丁写入逻辑（`MainWindow.FixQQ_Click`）尚未完成（当前抛出 `NotImplementedException`）。

## 核心能力与当前进度

| 模块 | 状态 | 说明 |
| :--- | :---: | :--- |
| **QQ 路径自动识别** | 已实现 | 启动时通过 `Utils/QQ.cs` 查询注册表 `HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\QQ` 及原生路径下的 `UninstallString`，自动填入安装目录。 |
| **QQ 版本读取** | 已实现 | 根据选定目录读取 `QQ.exe` 的 `FileVersionInfo.FileVersion` 显示在界面中（`Utils/QQ.cs` 亦提供注册表 `DisplayVersion` 查询）。 |
| **PE 函数特征提取** | 已实现 | `FunctionEngine.GetFunctionSignature` 解析参考 Electron 可执行文件的 PE 导出表，定位包含 `CompileFunctionInternal` 的导出项并按节区偏移截取 115 字节原始机器码特征。 |
| **QQ.exe 特征定位与校验** | 已实现 | `FunctionEngine.GetFunctionRva` 在 `QQ.exe` 原始镜像字节中搜索匹配特征并反算节区 RVA；仅当命中唯一地址（`rvas.Count == 1`）时将状态切换为“就绪”并解锁按钮。 |
| **执行二进制修补** | 待实现 | `FixQQ_Click` 目前为 `NotImplementedException` 占位。 |

## 工作原理

```mermaid
flowchart LR
    Reg["注册表探测 (QQ.GetQQLocation)"] --> QQExe["定位 QQ.exe 并读取 FileVersion"]
    Elec["选择参考 Electron 可执行文件"] --> Exp["PeNet 扫描导出表: CompileFunctionInternal"]
    Exp --> Sig["按节区 RVA -> 文件偏移截取 115 字节特征"]
    Sig --> Match["在 QQ.exe 原始字节中全量搜索"]
    QQExe --> Match
    Match -->|"唯一命中 (rvas.Count == 1)"| Ready["状态: 就绪 (启用修复按钮)"]
    Match -->|"未命中或多处命中"| Fail["状态: 未就绪 (无法匹配关键函数)"]
```

## 构建与运行

### 环境要求

- Windows 10 / 11
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)（目标框架 `net8.0-windows`）或 Visual Studio 2022（含 .NET 桌面开发工作负载）
- NuGet 依赖：`PeNet` `4.0.2`（`dotnet build` 自动还原）

### 命令行构建

```powershell
dotnet restore LiteLoaderFixerR.sln
dotnet build LiteLoaderFixerR.sln -c Release
```

### 运行界面说明

启动 `LiteLoaderFixerR.exe` 后：

1. **QQ 路径**：自动从注册表填充，也可点击 **浏览** 手动选择 `QQ.exe`。
2. **QQ 版本**：随路径变动自动读取并展示 `QQ.exe` 文件版本。
3. **Electron 路径**：点击 **浏览** 选择对应版本的参考 Electron `*.exe`，程序将自动提取 `CompileFunctionInternal` 特征并在 `QQ.exe` 中检索。
4. **状态**：展示 `未就绪` / `未就绪：无法找到关键函数` / `未就绪：无法匹配关键函数` / `就绪`。

## 项目结构

```text
LiteLoaderFixerR/
├── LiteLoaderFixerR.sln              # Visual Studio 解决方案
├── LICENSE.txt                       # GNU AGPL-3.0 许可证
└── LiteLoaderFixerR/
    ├── LiteLoaderFixerR.csproj       # .NET 8 WPF 项目配置（依赖 PeNet 4.0.2）
    ├── App.xaml / App.xaml.cs        # WPF 应用入口
    ├── MainWindow.xaml / .xaml.cs    # 主窗口布局与交互逻辑
    ├── AssemblyInfo.cs               # WPF 主题元数据
    └── Utils/
        ├── QQ.cs                     # 注册表查询 QQ 安装目录与版本
        └── FunctionEngine.cs         # 基于 PeNet 的导出特征提取与 RVA 定位引擎
```

## 许可证

本项目基于 [GNU Affero General Public License v3.0](LICENSE.txt) 开源。
