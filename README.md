# 🧰 多功能系统工具箱

**简体中文** · [English](README.en.md)

[![NoLogin Verified](https://nologin.tools/badges/flat-blue.svg)](https://nologin.tools/badge/ "Verified by NoLoginTools.org")

**System Toolbox** —— 免费开源的 Windows 10/11 系统维护工具箱，集成后台任务队列、高速下载、音乐转码和磁盘工具。

[下载 v1.10.7 ZIP](https://github.com/huvubb/system-toolbox/releases/download/v1.10.7/system-toolbox-windows.zip) · [下载独立 EXE](https://github.com/huvubb/system-toolbox/releases/download/v1.10.7/system-toolbox.exe) · [更新说明与校验清单](https://github.com/huvubb/system-toolbox/releases/tag/v1.10.7) · [项目介绍](https://huvubb.github.io/system-toolbox/)

> 🇨🇳 **国内直链（免代理、更快）**：[在线介绍页](https://q23213ddssd.dpdns.org/system-toolbox/) · [ZIP 直接下载](https://q23213ddssd.dpdns.org/downloads/system-toolbox-windows.zip) · [SHA256 校验清单](https://q23213ddssd.dpdns.org/downloads/system-toolbox-SHA256SUMS.txt)（与 GitHub Release 同一文件，可用哈希核对）

Open-source Windows maintenance toolbox with background queues, resumable downloads, audio conversion and volume mounts. Built with C++17/20.

### v2.3.0 后台任务队列与 AI IP 纯净度检测升级

- **50. AI 服务 IP 纯净度与分流检测中心（Claude / ChatGPT / Gemini，纯应用内）**：内置出口 IP 分流对比（默认 vs Cloudflare）、`ip-api` + `ipinfo` + `ipwho.is` 三源交叉校验（住宅/机房/代理/Tor/WARP 风险识别）、0–100 信任评分，实时检测 `claude.ai`、`chatgpt.com`、`gemini.google.com` 出口 IP/延迟/地区支持预判，并新增 AI 官方运行状态与 DNS 出口/泄露快速自查，全程零浏览器跳转。
- **任务内容与命令详情全面可见**：扩充 `GetCommandLabel()` 覆盖 PowerShell / pnputil / wsl / 7z / tar / robocopy / certutil / msiexec / fsutil / diskpart / bcdedit / netsh / systeminfo / schtasks 等常见工具；修复 `RunProcessArguments()` 入队未传原始命令导致只显示「工具操作」的问题。
- **实时输出摘要与耗时显示**：队列列表新增每条任务的命令摘要、退出码、运行耗时以及最近 3 行日志输出预览。
- **后台任务完成自动直接跳转**：新增 `ShowTaskResultView()` 任务结果与日志详情页；无论停留在主菜单还是后台任务队列，任务结束时都会立即自动跳转展示操作类型、完整命令、退出码、耗时与最后 24 行真实输出，并支持一键用记事本打开完整日志。

### v2.2.0 性能优化更新

- **热路径静态缓存**：`GetToolboxDataDirectory()`、`GetLocalExeHash()` 与 `RunPowerShellFile()` 缓存路径/哈希结果，消除重复系统调用与大文件哈希计算开销。
- **单次 VT 极速清屏**：`ClearScreen()` 在支持 VT 的终端上仅发送单次转义序列，取消原先 VT + Win32 双重全屏重绘，响应更快且零闪烁。
- **64 KB 大管道缓冲与直写控制台**：`RunWithEscBackground()` 管道与读缓冲扩容至 `64 KB`，日志目录静态缓存，控制台采用 `WriteFile` 批量直写并去掉高频 `flush()`，ESC 轮询间隔缩短至 `30ms`。
- **PowerShell 启动提速**：统一添加 `-NoLogo` 参数减少启动开销。

### v2.0.0 重大版本更新

全面扩展至 **49 个系统维护与性能诊断模块**，新增十大旗舰功能中心，并全面支持 **运行中按 `ESC` 无缝转入后台继续运行**：

- **全局按 `ESC` 转后台运行**：任意前台操作（DISM / SFC / winget / PowerShell 脚本 / 压缩解压 / 网络诊断等）执行期间按 `ESC` 键即可无缝移交 `TaskQueue` 后台运行并立即返回菜单，主菜单顶部实时显示后台任务数，随时可在主菜单 `31` 查看日志、暂停/继续或调整优先级。
- **46. 注册表与环境变量高级管理中心**：查看/标注失效 PATH、一键清理与去重用户 PATH、新增 PATH 广播生效、环境变量快照备份、`.reg` 导入导出。
- **47. 大文件与重复文件清理分析器**：扫描指定目录 Top 30 大文件、统计一级子文件夹占用排行、按同体积+SHA256 精确检测重复文件与可释放空间。
- **48. Windows 系统定制与隐私加固中心**：关闭遥测数据收集、Bing 网页搜索与 Copilot 推荐、任务栏小组件、锁屏广告，全部支持一键恢复默认。
- **49. 网络 Hosts / 代理 / DNS 测速切换中心**：查看/编辑/自动备份 Hosts 与屏蔽域名、查看与一键重置系统/WinHTTP 代理、主流公共 DNS 延迟测速与一键切换（阿里/腾讯/Cloudflare/DHCP）。

- **40. 进程与端口管理中心**：按端口号精准查占用进程与完整命令行并一键强杀、查看全部 TCP/UDP 监听端口、关键字批量结束进程树、CPU/内存 Top 15 排行、基于 Windows Restart Manager API 排查文件占用锁。
- **41. 系统深度优化与右键菜单中心**：Windows 11 一键切换经典/新版右键菜单（自动重启资源管理器立即生效）、一键开启并激活「卓越性能」电源计划、资源管理器效率优化（显示扩展名/隐藏文件/默认此电脑）、关闭 GameDVR 录屏与系统推荐广告，全部支持一键恢复默认。
- **42. Windows 服务与开机启动项深度管理**：查看并移除 HKCU/HKLM Run 开机启动项、关键字搜索服务、启停/重启服务、修改启动类型、导出服务配置 CSV 快照。
- **43. 蓝屏（BSOD）与崩溃转储快速分析器**：扫描 `Minidump`/`MEMORY.DMP`、自动解析最近 30 天 BugCheck 蓝屏错误码并翻译为中文原因与排查建议、关联排查异常断电（Kernel-Power 41）/ WHEA 硬件报错 / 显卡重置（Display 4101）、一键开启 Minidump 并关闭蓝屏自动重启。
- **44. 系统激活许可证与安全基线体检**：查看 Windows 激活状态/授权通道/到期时间、读取主板内置 OEM 固件产品密钥（`OA3xOriginalProductKey`）、BitLocker 全盘状态、安全基线一键体检（Secure Boot / TPM / UAC / HVCI / RDP / Defender / 防火墙）。
- **45. 全局功能快速搜索与直达**：输入任意中文或英文关键字（如 `驱动`/`网卡`/`密码`/`蓝屏`/`端口`/`缓存`/`右键`/`激活`）秒找模块并直接跳转执行。

### 本地功能更新

- **强行让 Windows 联网下载所有驱动**（驱动工具 23 → 23，亦可在 Windows 更新管理 2 → 3 / 网络工具 20 → 31 直达）：自动解除 `ExcludeWUDriversInQualityUpdate`、`DriverSearching\SearchOrderConfig`、WSUS 劫持与设备安装限制策略，开启按流量计费网络（手机热点/USB 共享）下载驱动许可，拉起全套更新与设备服务（`wuauserv`/`BITS`/`CryptSvc`/`DsmSvc`/`DeviceInstall`/`UsoSvc`/`TrustedInstaller`），直连微软公网拉取全部常规、可选与被隐藏的驱动更新并自动接受 EULA，失败项逐个重试、缓存损坏自动重置，随后触发 `UsoClient` 与 `CfgMgr32` 重枚举并自动执行第二轮下级设备补漏；原系统禁用更新时完成后询问是否还原。
- **网卡驱动完全修复中心**（驱动工具 23 → 24 / 网络工具 20 → 30）：内置驱动包全面升级为 **14 个 64 位微软 WHQL 官方签名驱动包（16 个 INF）**，补齐真正的 64 位 Realtek 千兆/2.5G 有线（Win10 `rt640x64` + Win11 `rt68cx21x64` + `rt25cx21x64`）、Intel 有线（I210/I211 `e1r68x64`、I217/I218/I219 `e1d`、I225/I226 `e2fn`）、Intel Wi-Fi 6/6E/7 `24.80.0.2`（`Netwtw08` + `Netwtw6e`）、Realtek PCIe/USB Wi-Fi & USB LAN、Qualcomm Wi-Fi 6E & Atheros、MediaTek Wi-Fi 6E、Broadcom、ASIX USB；无 7-Zip 时自动调用 Windows 原生 `tar.exe` 解压；提供 7 步一键完全修复（深度诊断/错误码翻译/启用重启/硬件 ID 精准优先安装/顽固故障实例卸载重建/9 项核心网络与 WLAN 服务修复/DHCP 与 Winsock·TCP-IP 协议栈重置/联网后一键补全）。
- **压缩包解压与多线程密码爆破**（主菜单 7）：支持 ZIP/7z/RAR 解压，并新增多线程并发密码爆破引擎，自动锁定压缩包内最小文件加速验证，支持内置常见弱口令+4 位数字闪电字典、自定义密码本、纯数字范围与自定义字符集暴力破解（支持按 ESC 中止并可一键用命中密码解压）。
- **离线系统映像部署与修复**（主菜单 4 → 2 / 主菜单 13 → 41 / 主菜单 18 → 17）：支持对 WinPE/双系统离线分区/已挂载 WIM 目录执行 `Apply-Image` 部署（含 `bcdboot` 引导写入）、`DISM /Image:` 离线健康检查/扫描/修复（支持指定本地 WIM/ESD/WinSxS 源及 `/ScratchDir`）、离线 `sfc /SCANNOW /OFFBOOTDIR /OFFWINDIR`，以及一键离线联合修复与驱动/版本查询。
- **ReFS 格式化智能引导与 WSL 调用修复**（主菜单 21 → 15）：ReFS 原生格式化失败时提示系统版本限制并支持一键启动 DiskTool DLC；修复 Linux 分区格式化调用 WSL 发行版时因 `cmd.exe` 嵌套引号导致的 `WSL_E_DISTRO_NOT_FOUND` 问题，并按文件系统精准适配 `mkfs` 强制参数。
- **硬件实时监测支持 0.5 秒高刷与 CPU 缓存监测**（主菜单 39 → 1 / 6）：实时面板刷新间隔支持 `0.5 - 10` 秒（默认 `0.5` 秒），并新增 CPU/系统缓存实时行；新增 `6. CPU 缓存拓扑与实时使用监测`，展示 L1i/L1d/L2/L3 组数/总容量/相联度，以及基于 PDH 实时采样的系统缓存占用、拷贝读/数据映射命中率、缓存未命中速率（Faults/s）与上下文切换压力。
- **内存与 L1/L2/L3 缓存性能测试全面升级**（主菜单 38 → 3/4，或主菜单 10 → 2）：主内存带宽升级为运行时检测 **AVX2 256-bit Non-Temporal + 2 MB 动态任务窃取（Work-Stealing）**，彻底消除大小核木桶效应与 RFO 写损耗；新增 **L1 / L2 / L3 缓存带宽与延迟测试**（原生 API 自动探测本机 L1/L2/L3 拓扑，全核常规缓存读/写/复制 + 随机环指针追踪测 L1/L2/L3/RAM 访问延迟）。
- **默认原地清屏**：`ClearScreen()` 改用 VT `\x1b[H\x1b[2J\x1b[3J` 结合 Win32 控制台缓冲区原地清空归位，清屏不再把旧内容不断往上推拉长滚动条。
- **磁盘格式化 WSL 智能查询**：格式化 Linux 文件系统前先查询当前系统 WSL 状态与已安装的 Linux 发行版列表（自动排除 `docker-desktop`），已有 WSL2 发行版直接复用（仅在缺少对应 `mkfs` 时安装数 MB 小工具包），已有 WSL1 发行版支持原地升 WSL2，仅在确实未安装发行版时才询问是否下载。

在主菜单 36 中新增磁盘剩余空间（7）、开机启动项（8）和网络配置摘要（9）。每项以中文展示结果和建议，并将报告保存到工具箱数据目录；启动项包含命令和来源，网络报告含本机 IP、网关和 DNS，分享前请检查内容。仅查询，不修改启动设置或网络配置。通用操作也会区分权限不足、文件缺失和用户取消，并给出下一步建议。

### v1.10.8

硬件实时监测（主菜单 39）扩展 CPU/显卡/风扇监测：

- 新增「CPU 温度与 EC 风扇」：通过 WinRing0 内核驱动读取 CPU MSR DTS 温度（Intel 每核 0x19C + TjMax 0x1A2，取最热核心；AMD 经 SMN/PCI 配置空间）。驱动文件由用户手动放置（EXE 目录或 drivers 目录），不随发行包分发——驱动已被微软列入易受攻击驱动名单，内存完整性（HVCI）开启或杀软拦截时无法加载，是否使用由用户判断。加载逻辑处理服务禁用、待删除竞态（自动恢复/重建）。
- EC（嵌入式控制器）风扇：支持标准端口 62/66 命令模式与 ACPI 2.0 端口 380/384 内存模式自动探测，提供 00-FF 寄存器全量转储与风扇转速候选（实验性），便于按厂商文档定位转速寄存器；机器未在标准端口暴露 EC 时给出说明。
- NVIDIA 显卡新增风扇百分比（NvAPI Cooler）；AMD 显卡支持温度与风扇 RPM（ADL，atiadlxx.dll 动态加载）；Intel 核显温度包含在 ACPI 热区读数中并已说明。
- 实时面板新增 CPU 温度行（驱动存在时自动启用）。

### v1.10.7

主菜单 **39 → 硬件实时监测** 新增，搭载启动时加载的自研硬件引擎（WMI 仅作兜底）：

- 实时监测面板（curl 式清屏重绘，刷新间隔可调，ESC 退出）：CPU 负载（GetSystemTimes 差值）、内存占用、ACPI 热区温度（原生 IOCTL，失败回退 WMI）、NVIDIA 显卡温度（NvAPI 动态加载）、硬盘温度（NVMe 直读 SMART/Health 日志、SATA 读 SMART 属性 194/190）。
- 内存插槽信息：占用/总数（SMBIOS 直读，GetSystemFirmwareTable 不可用时回退 WMI）、主板最大支持容量、每根内存条位置/容量/频率/厂商/型号。
- 硬盘与存储插槽：按 IDE/SATA/USB/NVMe 分类列出已接设备（CreateFile + IOCTL 枚举），CD-ROM 光驱（含盘符），SMBIOS 插槽占用/总数（NGFF/M.2、mSATA、SATA、IDE、其他 PCIe），未报告的类型显示 0/0。
- RAM 基准测试：读取/写入/复制带宽（GB/s）。

### v1.10.6

修复 Windows 更新禁用被自动恢复的问题：新增禁用「Windows 更新医疗服务」（WaaSMedicSvc，受系统保护，注册表方式禁用，重启生效）；禁用更新相关计划任务；完成时通过 SCM API 与注册表校验实际状态，不再误报失败。恢复默认改为手动启动（系统默认），策略未设置时跳过删除。

### v1.10.5

AI 算力测试（主菜单 38）测量时长修复：CPU FP32/INT8 改为自适应时长测量，每项重复计算累计约 2 秒后按总吞吐计算成绩（此前矩阵过小，零点几秒即结束，成绩受频率爬升与计时抖动影响）；结果显示轮数与累计耗时。GPU 计算着色器压测自动校准迭代次数，使每轮约 1.5 秒。同时修复 FP32 测试数据的无符号下溢（此前 a/b 数据含超大值，多轮累加后校验失败）、多核加速比计算与 INT8 校验和的数据竞争。

### v1.10.4

文件数字签名（主菜单 12）签名后自动把证书安装到本机「受信任的根证书颁发机构」和「受信任的发布者」，签名直接被系统识别为可信（此前签名后会提示未知发布者）；证书同时导出为 `.cer`，便于在其他电脑导入；临时脚本改存 `%TEMP%`，修复中文路径下无法识别文件和脚本乱码的问题。

驱动工具（主菜单 23）全面人性化，新增四个一键功能：驱动体检（列出问题设备并给出处理建议）、给设备装驱动（列出缺少驱动的设备供选择，在指定文件夹中按硬件 ID 自动匹配 INF 并安装，无需知道 INF 名称）、一键备份所有驱动（默认保存到工具箱数据目录，带时间戳）、电脑硬件概览。原有查询、备份、安装、签名等功能保留并重新编号。

### v1.10.3

主菜单 **38 → AI 算力测试** 新增：CPU 以 FP32 矩阵乘法测量单核/多核 GFLOPS 与并行加速比，并以 INT8 乘加测量整数推理速率；GPU 通过 DirectX 11 计算着色器执行 FMA 压测，输出单精度算力（GFLOPS）并校验计算结果；内存带宽测试测量多线程写入/读取/复制速度（GB/s）。全部在本机运行，结果仅供参考，离线模式可用。

硬件压力测试（主菜单 10）补齐 GPU 选项并完整实现内存与 GPU 测试：

- 新增 GPU 压力测试入口（DirectX 11 / OpenGL / 多窗口）。DirectX 11 测试现真正编译并绑定顶点/像素着色器，配合顶点旋转动画形成实际渲染负载，关闭垂直同步并在窗口标题实时显示 FPS；此前版本着色器从未编译绑定，GPU 实际处于空载。
- 内存压力测试支持 7 种图案（全 0/全 1/交替/棋盘/随机数据）全量逐字节校验，失败时定位首个错误字节偏移；带宽测试测量多线程写入/读取/复制速度。

更新后内容提示可关闭：更新内容页可选择“不再显示更新提示”，之后更新完成直接进入主菜单；主菜单 25（软件更新）中可重新开启。设置保存在 `%LOCALAPPDATA%\SystemToolbox\settings.txt`。

### v1.10.2

修复同时安装 PowerShell 7 时，PsExec64 微软签名检查可能失败的问题。

### v1.10.1

主菜单 14 的 TrustedInstaller 操作可将微软签名验证通过的 PsExec64 安装到当前工作目录并加入用户 PATH；音视频工具可通过 winget 安装、检查 FFmpeg 并刷新 PATH。已打开的其他终端需要重新打开。发行页提供独立 EXE 和 ZIP。

### v1.10.0 新增

主菜单 **36 → 系统诊断与报告** 新增 5 项功能，均在本机查询并保存结果：

| 选项 | 功能 | 输出 |
|------|------|------|
| 1 | 电池健康报告 | HTML，包括容量变化和使用记录；需要受支持的电池 |
| 2 | 睡眠与唤醒诊断 | 支持的睡眠状态、最近唤醒、唤醒计时器和电源请求；各项错误会单独记录 |
| 3 | 关机、重启及蓝屏事件 | 最近 30 天最多 500 条相关 System 事件，CSV |
| 4 | Windows 更新历史 | 最近最多 500 条本机更新历史，CSV |
| 5 | 已安装桌面软件清单 | 64 位、32 位和当前用户的安装记录，CSV |

报告保存至 `%LOCALAPPDATA%\SystemToolbox\reports`，每次生成独立目录；选项 6 打开报告文件夹。无历史记录时生成说明文本。报告不会自动上传。菜单 29 的 QQ音乐旧版下载还增加了备用源，并继续校验固定 SHA256。

操作结果和后台任务使用中文说明，失败时给出排查方向及诊断信息；需要依次执行的系统维护步骤会等待前一步结束。

主菜单 **37 → DirectX 与 DLL 修复** 支持检查缺失的 DLL 名称，安装微软旧版 DirectX 游戏运行库，打开 DirectX 诊断工具，并依次运行 DISM 和 SFC 修复 Windows 组件及受保护的系统文件。Visual C++ 运行库可在主菜单 5 安装对应版本；第三方软件自己的 DLL 需要通过该软件的官方安装器修复。系统修复需要管理员权限，离线时可指定匹配系统版本的修复源。

### v1.9 新增

- 后台队列：winget 等独立命令可后台运行，调整优先级、暂停和继续。
- 安装后刷新 PATH，覆盖 Python、Node.js/npm、Java、Go、Rust 等常见工具。
- 集成 fastdl、多种音乐文件转 MP3、DiskTool 可下载 DLC，以及镜像和卷挂载。
- 根据 EXE 的 SHA256 检查更新；修复指定磁盘的开机检查设置影响其他磁盘的问题。

音乐格式随厂商版本变化，部分文件需要密钥，不能保证所有平台的全部文件可转换。详见下方使用说明。

[![C++](https://img.shields.io/badge/C++-17-blue.svg)](https://isocpp.org/)
[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6.svg)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Build](https://img.shields.io/badge/Build-SHA256-orange.svg)](https://github.com/huvubb/system-toolbox/releases)

---

## 📌 简介

本工具箱面向 **Windows 高级用户、系统管理员与开发者**，集中提供系统维护、安装、下载、音视频处理与磁盘管理入口。下载、软件安装和在线修复需要联网；系统操作请先了解选项影响。

---

## ✨ 功能一览

| 编号 | 功能模块 | 说明 |
|------|----------|------|
| 1 | C盘清理 | 清理临时文件、回收站，调用磁盘清理工具 |
| 2 | Windows 更新管理 | 一键禁用/启用系统更新 |
| 3 | 硬盘修复 | chkdsk 修复、U盘专修、扩容盘检测 |
| 4 | 系统文件修复 | sfc /scannow + DISM 在线修复 |
| 5 | 运行库安装 | 通过 winget 安装 .NET / VC++ 运行库 |
| 6 | 常用软件官网 | 内置 200+ 软件官网，支持搜索与分页 |
| 7 | ZIP 解压 | 通过 PowerShell 解压 ZIP 压缩包 |
| 8 | 休眠管理 | 开启/关闭休眠与快速启动 |
| 9 | 虚拟内存管理 | 自动或自定义设置分页文件 |
| 10 | 硬件压力测试 | 硬盘 / 内存（图案校验+带宽）/ CPU / GPU / 网络 / 接口 |
| 11 | 安全检测 | 计划任务 / 进程 / 注册表自启动探测 |
| 12 | 文件数字签名 | 生成自签名证书并对文件签名 |
| 13 | DISM WIM 工具 | 解压 / 打包 / 挂载 / 索引管理 |
| 14 | TrustedInstaller 特权 | 通过 PsExec 以 SYSTEM 权限执行操作 |
| 15 | 系统时间同步 | 强制同步 time.windows.com |
| 16 | 存储单位换算 | Byte ~ YB 全单位精确换算 |
| 17 | NTDLL 底层 API | 系统版本 / 进程 / 时间查询及文件操作 |
| 18 | 镜像应用 | ESD/WIM 互转、ISO 信息查看、镜像部署 |
| 19 | NPM 工具安装 | 一键安装 AI 工具 / 构建工具 / 框架 / 数据库客户端 |
| 36 | 系统诊断与报告 | 电池、睡眠、异常重启、更新历史、软件清单 |
| 37 | DirectX 与 DLL 修复 | 旧版游戏运行库、系统组件与文件检查 |
| 38 | AI 算力测试 | CPU FP32/INT8、GPU Compute GFLOPS、内存带宽 |
| 39 | 硬件实时监测 | 温度/负载/内存插槽/存储插槽/RAM 基准 |
| 91 | 卸载本工具箱 | 删除卸载注册项、数据目录与程序自身 |

程序首次启动时会在 `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\SystemToolbox` 写入卸载注册信息，可在系统“设置 → 应用 → 安装的应用”中看到并直接卸载（调用 `system-toolbox.exe /uninstall`）；主菜单 91 提供同样的卸载流程。卸载会删除该注册表项、`%LOCALAPPDATA%\SystemToolbox` 数据目录（含 DLC、报告、下载缓存）与程序 EXE 文件本身，需输入 `UNINSTALL` 确认；不会删除用户另存的文件，已修改的系统设置（休眠、服务、用户 PATH 等）不会自动还原。

---

## 🚀 快速开始

### 方式一：直接下载 Release（推荐）

下载 [v1.10.2 ZIP](https://github.com/huvubb/system-toolbox/releases/download/v1.10.2/system-toolbox-windows.zip) 解压后运行 `system-toolbox.exe`，或下载[独立 EXE](https://github.com/huvubb/system-toolbox/releases/download/v1.10.2/system-toolbox.exe) 直接运行。音乐转换器已内置；下载器会优先使用可选 FastDL DLC，缺失时自动使用系统 curl。音乐转码另需 FFmpeg，可在工具箱内安装。

发行页附有 `SHA256SUMS.txt`，可用 PowerShell 的 `Get-FileHash .\system-toolbox.exe -Algorithm SHA256` 对照主程序哈希。

> **注意**：运行需要管理员权限，部分功能（如 TrustedInstaller）需要同目录下放置 [PsExec64.exe](https://live.sysinternals.com/PsExec64.exe)

### 方式二：通过 npm 安装

Windows x64、Node.js 18+：执行 `npm install system-toolbox`，然后用 `npx system-toolbox` 启动。需要全局命令时使用 `npm install -g system-toolbox`，之后可直接运行 `system-toolbox`。原生主程序随包提供，安装时无需另从 GitHub 或镜像下载；系统维护在启动工具箱并确认管理员权限后执行。npm 版本可能晚于 GitHub 发行，请用 `npm view system-toolbox version` 确认。

### 方式三：从源码编译

#### 编译环境
- Visual Studio 2019/2022 或 MinGW-w64
- Windows 10/11 SDK

#### MinGW-w64 编译命令
```bash
g++ -o system-toolbox.exe system-toolbox.cpp -std=c++17 -O2 -fexec-charset=UTF-8 -finput-charset=UTF-8 -lws2_32 -lshell32 -ladvapi32 -lole32 -lcrypt32 -lopengl32 -ld3d11 -ldxgi -lgdi32 -luser32 -lwbemuuid -loleaut32 -lsetupapi -liphlpapi -pthread -static
```

在项目目录内运行，输出文件使用相对路径；部分 MinGW 链接器不支持包含中文的绝对输出路径。

#### 使用 CMake 构建并测试

需要 CMake 3.16 或更新版本。Visual Studio 开发者终端中执行：

```powershell
cmake -S . -B build
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

MinGW-w64 配合 Ninja：

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

### 音乐文件转 MP3

在「音视频工具」中选择 29，可转换单个文件或批量转换目录：支持网易云 NCM、QQ 音乐 QMC/MFLAC/MGG、酷狗 KGM/KGMA/VPR、酷我 KWM 等格式。部分 QQ 音乐文件需提供对应 EKey 或密钥库；酷狗 KGG v5 等未支持的格式会提示失败。不同版本的加密格式不保证全部兼容。转码需要 FFmpeg，已存在的输出会使用新文件名。

音乐转换器已嵌入主 EXE。菜单 29 输入 `I` 可从项目下载源获取并校验 QQ音乐 19.51 安装包后启动安装；下载后仍需用户输入 `YES` 才会运行。该组件来源及许可证见 [music-converter/UPSTREAM.md](music-converter/UPSTREAM.md)。

工具箱通过 winget 安装软件成功后会刷新当前进程的 PATH；安装 Python 时启用安装器的 PATH 选项，安装 Node.js 时会将 npm 全局目录加入用户 PATH。对 Java、Go、Rust、Git、CMake、Make、MSYS2、FFmpeg、文档转换工具等也会检查已知安装目录，仅将实际存在的命令目录补入用户 PATH；其他安装目录使用安装器注册的 PATH。Visual Studio 编译器仍需开发者终端初始化 SDK 环境。

编译器须已加入 PATH。切换编译器时使用新的构建目录。MSVC 可执行文件位于 `build/Release/`，MinGW 位于 `build/`。MinGW 构建静态链接运行库，方便复制到其他 Windows 电脑。

回归测试覆盖整数输入、SHA256、中文路径、更新状态、文件进制及 Base64 往返转换、无效输入保留目标文件、十六进制查看边界。测试不执行磁盘修复、注册表修改或硬件压力测试。GitHub Actions 会使用 MSVC 和 MinGW 分别构建并运行同一套测试。

主 CPP 现已包含队列实现，不再需要额外的 `task-queue.h`。支持 C++17 和 C++20；可用 `-DCMAKE_CXX_STANDARD=20` 配置 CMake。文件路径统一转换为 UTF-8 字节字符串，兼容 C++20 的 `char8_t`。

音乐转码会先请求 FFmpeg 自动选择硬件加速，失败后回退软件解码；常见音频解码器通常仍在 CPU 上运行，不能据此声称已使用 GPU。

### 后台队列和版本检查

主菜单 31 可开启后台提交；后续独立系统命令、普通 FFmpeg 操作、多平台音乐转换会进入队列，菜单可继续操作。默认并发 2，支持 1–8 个并发任务、低/普通/高优先级、暂停/继续及独立日志。等待任务按优先级和提交顺序调度，运行任务及其子进程同步控制。依赖中间文件的智能流水线、内置计算、交互式命令仍在前台运行。后台任务没有交互输入，请只提交无需输入的操作；退出工具箱会结束未完成任务，暂停安装或系统维护可能持续占用资源。

程序标识自动来自本地 EXE 的 SHA256，无需在源码中维护版本号。更新检查获取 GitHub 最新发布：若附件含 `SHA256SUMS.txt`，先比较其中的程序哈希；旧发布没有清单时，下载 ZIP 后计算其中唯一的 `system-toolbox.exe` 哈希。相同则无需更新，不同则显示发布说明并询问是否替换；哈希只能判断文件是否相同，无法判断新旧。清单与下载内容不符时拒绝安装。启动记录也改为保存程序哈希，旧版数字记录会自动迁移。

### fastdl 高速下载

已集成 `D:\fastdl` 的源码，来源见 [fastdl-integration/UPSTREAM.md](fastdl-integration/UPSTREAM.md)。主菜单 32 提供文件下载及完整 fastdl 菜单（含 ed2k）；网络工具的下载、PsExec 下载和更新附件下载也使用 fastdl。普通文件下载可按主菜单 31 的设置进入后台队列，更新下载保持前台等待，以完成哈希校验。下载支持多线程和断点数据，失败不会覆盖已有目标文件。

FastDL 作为可选 DLC 下载；没有 DLC 时下载功能自动使用系统 curl。构建流程生成仅含主 EXE、主 CPP 和 README 的 `system-toolbox-windows.zip`，并附带 `SHA256SUMS.txt`。

### DiskTool DLC、挂载与磁盘检查

主菜单 **35** 可将 Windows 安装/WinPE ISO 制作为磁盘启动介质：清除所选物理磁盘，创建最大 30GB 的 MBR/FAT32 活动分区，复制安装文件与 EFI 启动文件；超过 4GB 的 `sources/install.wim` 自动分卷。可选 UEFI+BIOS 模式会使用通过微软签名校验的 `bootsect.exe` 写入目标卷启动代码。需要管理员权限，目标盘容量须为 4GB–2TB；ISO 必须包含 Windows/WinPE 启动文件，本功能不支持 Linux ISO 或光盘刻录。大于 30GB 的剩余磁盘空间保持未分配。

主菜单 35 也可选择 **Windows To Go 模式**：清除目标盘后把整个磁盘安装为可携带的完整 Windows（从 ISO 内的 `install.wim/install.esd` 选择系统映像并直接应用，不受 30GB 上限限制，支持 64GB 等整盘使用）。UEFI 模式创建 GPT 分区布局（300MB EFI 系统分区 + 其余 NTFS 系统分区），UEFI+传统 BIOS 模式创建 MBR 单 NTFS 活动分区并写入 BIOS 启动代码。制作完成后通过固件启动菜单从该盘启动，可插入任意电脑使用（性能取决于 USB 介质速度）。

两种模式均可选**绕过安装限制**：普通启动盘在介质根目录写入 `unattend.xml`（windowsPE 阶段注入 `LabConfig` 绕过键，OOBE 阶段隐藏在线账户页）；Windows To Go 直接加载目标系统离线注册表，写入 `BypassNRO`、`LabConfig`（BypassTPMCheck/BypassSecureBootCheck/BypassRAMCheck 等）与 `MoSetup\AllowUpgradesWithUnsupportedTPMOrCPU`，并在 `Windows\Panther` 放置 OOBE 应答文件，用于移除 TPM 2.0、安全启动、内存等硬件检查并跳过微软联网账户强制要求。Windows 11 24H2 及以上版本若 OOBE 仍强制登录微软账户，可在 OOBE 界面按 Shift+F10 打开命令提示符并运行 `start ms-cxh:localonly` 创建本地账户。

制作启动盘会清除目标盘所有分区和数据，不能自动回滚。程序显示编号、型号、序列号、容量与分区，并要求输入包含磁盘唯一标识的确认文本；拦截系统、启动、分页文件、ISO、工具箱和临时脚本所在盘，执行前再次校验磁盘身份。制作流程固定在前台，勿在写入期间拔盘或关闭程序；首次使用前请备份。完成后应安全弹出并通过固件启动菜单验证，UEFI/BIOS 是否可启动仍取决于镜像架构与目标固件。

Windows To Go 模式的可靠性处理：映像列表优先读取 WIM 的真实索引（`ImageIndex`，兼容仅返回 `Index` 或两者都缺失的 DISM 版本，缺失时按枚举顺序自动编号），选择序号与实际应用索引分离；系统架构由 ISO 内 `efi\boot\boot*.efi` 文件名推断（`bootx64`/`bootaa64`/`bootia32`），再依次回退 WIM 元数据与本机架构，避免生成错误架构的应答文件。映像应用使用系统内置 `dism.exe /Apply-Image`（失败回退 DISM PowerShell cmdlet），应用后校验 `ntoskrnl.exe`、`winload.efi`、注册表配置单元等关键文件，并校验 BIOS 的 `bootmgr`/`Boot\BCD` 或 UEFI 的 `bootmgfw.efi`。UEFI 模式额外把启动加载器复制到 ESP 的 `\EFI\Boot\bootx64.efi`（ARM64 为 `bootaa64.efi`）回退路径，使 Intel Mac 开机按 Option 时能识别并启动；EFI 系统分区创建时不分配盘符，分区与卷一律通过 `Get-Partition`/`Get-Volume` 对象定位，EFI 文件以卷 GUID 路径（`\\?\Volume{...}\`）读写，仅在调用 `bcdboot /s` 的瞬间临时挂载访问路径并立即撤销（该命令只接受卷字母，且使用 `/s` 时不写固件 NVRAM，因此回退路径是必需的）。同时按离线系统 `Select\Current` 定位控制集，将实际存在的 USB/存储控制器驱动设为引导启动并标记 `PortableOperatingSystem`，提高换机启动成功率（该步骤失败仅警告，不中断制作）。容量判断使用所选映像体积加余量，映像元数据缺失时按保守值估算，不再静默跳过。

主菜单 33 可从用户提供的 [DiskTool 下载地址](https://q23213ddssd.dpdns.org/downloads/disktool.exe) 安装 DLC，也可导入 `D:\disktool\build\disktool.exe`。安装和启动时核验已记录构建的 SHA256；校验失败保留原 DLC。EXE 以子进程共享控制台运行，退出后返回主菜单。DLC 存放在 `%LOCALAPPDATA%\SystemToolbox\dlc`，无需放在主程序旁；涉及额外恢复工具或数据库的功能仍需 DiskTool 的配套资源。

主菜单 34 支持列出卷和挂载点、挂载/卸载 ISO/VHD/VHDX、将卷挂载到空目录或空闲盘符、移除单个挂载点。镜像默认只读，VHD/VHDX 可选择读写；不允许移除系统卷或工具箱所在卷的根挂载点。

主菜单 30 仅控制指定卷的开机自动检查：合并既有排除项，恢复时只移除所选卷的排除项，保留其他卷及第三方启动项，并先保存原配置。不会终止全部 chkdsk 进程、清空 BootExecute、修改 WinRE 或全局 NTFS 自愈设置。旧版清空的启动检查配置可通过菜单 30 → 4 显式恢复 Windows 默认入口，同时仅排除所选卷；原值无法推断，非空的未知配置会拒绝覆盖。

运行记录和配置备份存放在 `%LOCALAPPDATA%\SystemToolbox`。安装目录仅需 EXE、主 CPP 和 Markdown 文档；许可证文件使用 `.md` 扩展名。


## 音乐转换器第三方声明与许可证

This directory contains the local decoder from
[music-geshizhuanhuan](https://github.com/HRuiCcc/music-geshizhuanhuan),
revision `28f4ed0724f85978405d961c0e955266eed383ee`, under the MIT license
in `LICENSE`. The CLI reports empty input as an error, and directory scanning
recognizes compound KGM/VPR extensions. VPR applies the additional mask from
the [unlock-music implementation](https://git.edik.cn/github/unlock-music/compare/1.3.2..v1.6.0).
The bundled KGM key is upstream's `assets/kugou_key.xz`.

MIT License

Copyright (c) 2026 music-geshizhuanhuan contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

