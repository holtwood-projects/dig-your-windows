**English** | [中文](#chinese)

<a id="top"></a>

# DigYourWindows

A fully offline Windows diagnostics tool written with .NET 10 and WPF. It collects hardware information, monitors load and sensors, reads system error and reliability records, and produces a simple health score with exportable reports.

Documentation: <https://holtwood-projects.github.io/dig-your-windows/>

The project is archived at the stable v1.2.1 state. It is no longer actively developed, though small fixes may still be accepted.

## Run it

Download the current build from [GitHub Releases](https://github.com/holtwood-projects/dig-your-windows/releases/tag/v1.2.1):

- `DigYourWindows_1.2.1_win-x64_standalone.zip` includes the .NET runtime and is the easiest choice for most users.
- `DigYourWindows_1.2.1_win-x64_portable.zip` is smaller but requires the .NET 10 Desktop Runtime.
- `SHA256SUMS.txt` contains checksums for both archives.

You can also run from source on Windows with the .NET 10 SDK:

```powershell
dotnet restore DigYourWindows.slnx
dotnet run --project src/DigYourWindows.UI/DigYourWindows.UI.csproj -c Release --no-restore
```

Run the program as administrator if you need low-level GPU sensor or disk SMART data.

Typical flow:

1. Click refresh to collect hardware, sensors, logs, and reliability data.
2. Inspect CPU/GPU trends, disk SMART status, warnings, errors, and recent stability.
3. Read the 0–100 health score and suggested fixes.
4. Export a self-contained HTML report or structured JSON.

To create local distribution zips and checksums yourself, run `./scripts/publish.ps1 -Configuration Release`; output is written under `artifacts/release/`.

## What it checks

- CPU, GPU, memory slots, network adapters, and USB topology
- Real-time temperature, load, frequency, VRAM, and network throughput
- NVMe / SATA SMART data and estimated disk health
- Error and warning events from System and Application logs
- Windows Reliability Monitor history and daily stability trends
- A weighted health score: stability 40%, performance 30%, memory 15%, disk 15%

Everything is computed and stored locally. History is saved in SQLite; nothing is uploaded.

## Build

Building requires the .NET 10 SDK on Windows.

```powershell
dotnet restore DigYourWindows.slnx
dotnet build DigYourWindows.slnx -c Release --no-restore
dotnet test DigYourWindows.slnx -c Release --no-restore
```

Release packaging scripts are in `scripts/`.

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# DigYourWindows

一个完全离线的 Windows 深度诊断工具，使用 .NET 10 和 WPF 编写。它可以采集硬件信息、监测负载和传感器、读取系统错误与可靠性记录，并给出简单的健康评分和可导出的报告。

文档：<https://holtwood-projects.github.io/dig-your-windows/>

项目已归档在稳定的 v1.2.1 状态，不再积极开发，只保留必要的小修复。

## 运行方式

可以从 [GitHub Releases](https://github.com/holtwood-projects/dig-your-windows/releases/tag/v1.2.1) 下载当前构建：

- `DigYourWindows_1.2.1_win-x64_standalone.zip` 自带 .NET 运行时，适合大多数用户。
- `DigYourWindows_1.2.1_win-x64_portable.zip` 体积更小，但需要先安装 .NET 10 Desktop Runtime。
- `SHA256SUMS.txt` 是两个压缩包的校验文件。

也可以在 Windows 上安装 .NET 10 SDK 后从源码运行：

```powershell
dotnet restore DigYourWindows.slnx
dotnet run --project src/DigYourWindows.UI/DigYourWindows.UI.csproj -c Release --no-restore
```

需要读取底层 GPU 传感器或磁盘 SMART 数据时，请右键以管理员身份运行。

常见使用流程：

1. 点击刷新，采集硬件、传感器、日志和可靠性数据。
2. 查看 CPU/GPU 趋势、磁盘 SMART、警告、错误和近期稳定性。
3. 阅读 0–100 健康评分和对应的处理建议。
4. 导出单文件 HTML 报告或结构化 JSON。

如果你想自己在本地打分发 zip 和校验文件，可以运行 `./scripts/publish.ps1 -Configuration Release`，产物在 `artifacts/release/` 下。

## 能检查什么

- CPU、GPU、内存插槽、网卡和 USB 拓扑
- 实时温度、负载、频率、显存占用和网络吞吐
- NVMe / SATA 磁盘 SMART 与健康状态
- 系统和应用日志中的错误、警告事件
- Windows 可靠性监视器历史与每日稳定性趋势
- 加权健康评分：稳定性 40%、性能 30%、内存 15%、磁盘 15%

所有计算和存储都在本地完成。历史记录保存在 SQLite 中，不会上传。

## 构建

在 Windows 上构建需要 .NET 10 SDK。

```powershell
dotnet restore DigYourWindows.slnx
dotnet build DigYourWindows.slnx -c Release --no-restore
dotnet test DigYourWindows.slnx -c Release --no-restore
```

发布打包脚本在 `scripts/` 目录。

## 许可证

[MIT](LICENSE)
