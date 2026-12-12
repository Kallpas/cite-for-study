# ChatGPT / Codex Windows startup hang: MSIX cross-drive EXDEV investigation

**Case date:** December 11, 2026 (local time)  
**Status:** Migration to the system drive verified; post-migration application launch and disappearance of the EXDEV error have not yet been confirmed.

[中文说明](#中文说明)

## English

### 1. Symptoms and environment

The Windows desktop app repeatedly started background processes but failed to show a usable window. When a main window handle existed, the process reported `Responding=False`. Windows Event Viewer recorded Application Hang (event 1002) and Windows Error Reporting (event 1001, MoAppHang).

- Windows MSIX package: `OpenAI.Codex`
- Package version during this investigation: `26.1209.2770.0`
- Application executable version: `159.0.8154.59`
- A similar symptom had previously occurred on package version `26.1120.5083.0`; the underlying cause of that earlier incident is unconfirmed.
- System drive: C:; app and redirected application data were physically stored on D:.

### 2. Troubleshooting results

| Test | Observed result |
| --- | --- |
| Stop ChatGPT/Codex processes and relaunch | Did not resolve hang; some processes could not be stopped from a non-elevated shell |
| Windows app Repair | No improvement |
| Rename the apparent roaming browser profile | No improvement; later found the packaged app used a different, redirected data path |
| Re-register the Appx manifest | No improvement |
| Task Manager wait-chain analysis | Reported an unresponsive app, without identifying a blocking dependency |
| Restart Windows | No improvement |
| Launch using Chromium's `--disable-gpu` | Software rendering flags appeared, but the main window still did not respond |
| Attempt to stop the internal app-server by exact executable-path match | No process matched; this was not a successful restart |
| Move package and app data to C: | Completed; both inspected directory junctions disappeared. Launch result not yet recorded |

WSL was considered as another possible factor but no result was recorded. Renderer and GPU-related processes existed, so the case is not evidence that these processes failed to start. A complete application reset or reinstall was not performed.

### 3. Key evidence (sanitized)

Application logs showed that the main frame completed its initial load, but the local app-server connection did not reach an initialized state in the available logs. The following warnings were repeated:

```text
window ready-to-show
window main frame finished load
Failed to persist global state errorCode=EXDEV
EXDEV: cross-device link not permitted, rename
Failed to initialize host Statsig identity errorCode=EXDEV
currentState=connecting initialized=false
```

The failing rename was from a temporary `.statsig-state.json.tmp-...` file to `statsig-state.json` in the apparent roaming profile directory. Stack traces referenced D:\\WindowsApps while package metadata referenced C:\\Program Files\\WindowsApps.

A directory inspection established that both paths below were junctions before migration:

| Apparent path | Physical target before migration |
| --- | --- |
| C:\\Program Files\\WindowsApps\\OpenAI.Codex_<version>_<architecture>_<publisher> | D:\\WindowsApps\\OpenAI.Codex_... |
| %LOCALAPPDATA%\\Packages\\<package-family>\\LocalCache | D:\\WpSystem\\<redacted-user-SID>\\AppData\\Local\\Packages\\<package-family>\\LocalCache |

**Working hypothesis:** MSIX file redirection and cross-volume storage may be contributing to failed atomic state-file renames and the startup hang. EXDEV establishes a failed file operation, not by itself the cause of the entire hang. Installing an MSIX package on another volume is supported by Windows and is not inherently erroneous. The exact underlying mechanism and causal relationship remain unverified.

### 4. Diagnose the same issue on your PC

Open PowerShell. Use an elevated session if required for package-volume inspection. These commands are read-only.

```powershell
$pkg = Get-AppxPackage OpenAI.Codex
if (-not $pkg) { throw "OpenAI.Codex is not installed for this user." }

Get-Item -LiteralPath $pkg.InstallLocation -Force |
    Format-List FullName, Attributes, LinkType, Target

Get-Item -LiteralPath "$env:LOCALAPPDATA\Packages\$($pkg.PackageFamilyName)\LocalCache" -Force |
    Format-List FullName, Attributes, LinkType, Target

Get-AppxVolume |
    Format-List PackageStorePath, IsSystemVolume

Get-PSDrive C,D -ErrorAction SilentlyContinue |
    Select-Object Name,@{N="FreeGiB";E={[math]::Round($_.Free/1GB,2)}}
```

Check the actual packaged log directory rather than assuming the ordinary AppData path contains the current logs:

```powershell
$p = "$env:LOCALAPPDATA\Packages\$($pkg.PackageFamilyName)\LocalCache\Local\Codex\Logs"
if (Test-Path -LiteralPath $p) {
    $logs = Get-ChildItem -LiteralPath $p -Recurse -File -Filter *.log |
        Sort-Object LastWriteTime -Descending |
        Select-Object -First 4
    foreach ($log in $logs) {
        Write-Host $log.Name
        Get-Content -LiteralPath $log.FullName -Tail 150
    }
}
```

Search the output for EXDEV, global-state persistence warnings and app-server connection state. Redact account identifiers, Windows usernames/SIDs, session IDs, local project paths and tokens before sharing logs.

### 5. Targeted workaround: migrate the package to C:

Only consider this workaround if the diagnosis matches, the app supports moving, and the system drive has enough free space. Back up important local Codex work and close active tasks first. Do not manually move WindowsApps/WpSystem or change their permissions.

In this case the executable directory and LocalCache contained approximately 1.66 GiB and 1.62 GiB of files respectively. The system drive had approximately 14.11 GiB free beforehand. Actual space required may be larger due to temporary deployment files and other package data.

Close ChatGPT/Codex normally where possible, then open **Administrator PowerShell**. If a hung process must be terminated, ensure there is no unsaved work first.

```powershell
$pkg = Get-AppxPackage OpenAI.Codex
if (-not $pkg) { throw "OpenAI.Codex is not installed for this user." }

# Optional, only for a hung app after saving work:
# Get-Process -Name ChatGPT,Codex -ErrorAction SilentlyContinue |
#     Stop-Process -Force

Move-AppxPackage -Package $pkg.PackageFullName -Volume C:\
```

Microsoft documents that Move-AppxPackage moves a supported package together with its application data. If deployment reports an error, stop and investigate the error rather than manually modifying protected folders. Do not interrupt an active migration.

### 6. Verify and test

Rerun the directory inspection in section 4. The observed post-migration result in this case was:

```text
Attributes : Directory
LinkType   :
Target     : {}
```

Both the installation directory and LocalCache returned this result, with C: paths. This verifies the inspected cross-drive junctions were removed.

Next, open ChatGPT normally from the Start menu. Check whether the window responds and inspect fresh logs for EXDEV and app-server initialization. Do not assume a successful move means a successful repair.

If the app still hangs, keep the fresh logs and investigate the app-server connection separately. No factory reset, destructive cache removal or registry edit is required for the migration procedure.

### 7. Official documentation

- [Microsoft Learn: Move-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/move-appxpackage)
- [Microsoft Learn: Package storage volumes](https://learn.microsoft.com/en-us/windows/msix/package/package-volumes)
- [Microsoft Learn: Understanding how packaged desktop apps run on Windows](https://learn.microsoft.com/en-us/windows/msix/desktop/desktop-to-uwp-behind-the-scenes)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)

This is an independent troubleshooting case, not an official OpenAI diagnosis. No private screenshots, full logs, personal account information or machine-specific identifiers are included.

---

## 中文说明

### 故障现象

Windows 版 ChatGPT/Codex 打开后没有可用界面，任务管理器存在后台进程，主窗口创建后显示无响应。Windows 事件查看器多次记录事件 ID 1002 和 MoAppHang（1001）。本次客户端包版本为 `26.1209.2770.0`，可执行文件版本为 `159.0.8154.59`。

### 排查过程

结束后台进程、系统应用修复、重新注册应用包、重启电脑以及禁用 GPU 硬件加速均未解决本次卡死。此前重命名的是普通 Roaming 目录，并非后来确认的实际 MSIX 重定向配置目录，因此不能据此排除配置问题。

在 MSIX 应用包的 LocalCache 内找到了真实日志。日志显示主窗口完成初始页面加载，但是内部 App Server 未观察到初始化完成。同时，客户端保存 `statsig-state.json` 时反复发生 `EXDEV: cross-device link not permitted`，Statsig 身份初始化失败。

进一步检查发现，虽然客户端在系统中显示为 C 盘安装，安装目录实际上通过 Junction 指向 D 盘，LocalCache 也通过 Junction 指向 D 盘的 WpSystem。由此将排查重点转向 MSIX 跨卷存储及文件重定向问题。该错误与卡死可能有关，但目前尚不能证明因果关系。

### 如何检查和迁移

使用英文部分第 4 节的 PowerShell 命令检查真实路径、日志及剩余空间。如果存在相同的跨盘 Junction 和 EXDEV 错误，可以在备份重要本地工作并关闭应用后，使用管理员 PowerShell 执行：

```powershell
$pkg = Get-AppxPackage OpenAI.Codex
Move-AppxPackage -Package $pkg.PackageFullName -Volume C:\
```

这是 Windows 支持的包迁移方式，同时迁移应用数据。不要手动剪切 WindowsApps、WpSystem 文件夹，也不要修改其权限。

本案例中，迁移后两个目录均显示 `Attributes: Directory`、空的 `LinkType` 与 `Target: {}`，确认已消除所检查的跨盘目录联接。

### 当前结论

**已经验证迁移成功，但尚未记录迁移后客户端能否正常启动，也未验证 EXDEV 是否消失。** 因此本文记录的是针对性排查和候选解决方案，并非已证实的通用修复。若迁移后仍然卡死，应继续检查新的日志与 App Server 初始化状态。

建议有同类现象的用户先检查日志及真实安装位置，再决定是否迁移。不要仅凭卡死就删除所有应用数据或重装系统。
