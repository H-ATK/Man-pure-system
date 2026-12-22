# AGENTS.md — Pure 系统（pure-os）

> **D102（2026-12-22 用户计划校准：1.0 覆盖语言设计清单全部项/全部线路；主线先、其他后）**：**1.0 完整交付 = Gate-L 核心 + 全部设计清单线路/产品线**（含嵌入式、编辑器、Pure/PC、UI/驱动、服务器完整栈 GAP-27、Man-App、N/MR/CC/UX、H4 等原 1.x 规划项）；**不推 1.x、缺一项不算 1.0**；**D96 的“服务器 1.x/不进 1.0”与 D101 的“产品线不纳入 1.0”条款由 D102 覆盖**；**主线核心先、其他线路后**（不抢 P0/资源；D72 阶段不变；修复 AI 支线排在主线后）；不新增 Gate/语法，不改 D90/测试，BOMB-01 既有清单不变；仍排除宏/L10、GPU/W2/原生游戏、P5/W3、完整 U5、认证等后-BOMB/非目标；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.25。

> **D101（2026-12-22 用户计划：1.0 完成语言设计清单全部线路；主线先、支线后）**：**1.0 = Gate-L 核心 + 语言设计清单全部主线/支线**；支线不推给 1.x；D93/D94/D97/D98/D99、待修/工具链/文档/测试/CI/打包均属 1.0；缺一项不算 1.0；**先完成主线核心，再做支线**（支线不得提前抢 P0；修复 AI 支线排在主线核心完成之后；恢复并行需用户明确）；不新增 Gate/不改 D90/语法/测试/BOMB must；**D102 校准：产品/平台线（编辑器/Pure/嵌入式/D95/服务器完整栈等）也纳入 1.0**（阶段按 D72/D96；BOMB-01 既有清单不变）；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.24。

> **D100（2026-12-22 用户决定：Android native `.so`/JNI/NDK target 彻底取消）**：Android native target/`.so`/`--crate-type cdylib`/`#[jni]`/JNI/NDK/Bionic/Android App 打包验收全部取消；已从设计/规划/清单/当前验收/CI/TODO 移除；**不进 1.0/Gate-L/GL-11/1.x；不新开 Gate/语法；不得恢复/排期/测试/写回 Android `.so`/JNI**；历史记录仅历史；恢复需用户新决定；C ABI/WASM/RZ/VM 不变；D98 `.manpkg` 不是 `.so`；详见语言 19 §4.23。

> **D98/D99（2026-12-22 用户批准：单文件库包 `.manpkg` + 全量验证/模式强制）**：库/驱动/UI 发布 = **单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接进应用/编辑器/ISO/固件；源码仓不提交构建产物；发 Releases/registry）；**安装/编译/链接强制**：签名/哈希/整包内容（所有模块/依赖，不只样例/被调用函数）/预编译符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；**“跑一遍库”只作补充、不是主验证**；**不是 Gate-L/Gate-E must、不新开 Gate、不改语言语法**；当前无 `.manpkg`/验证器/registry；详见语言 19 §4.21/§4.22、14 §3.7.6/§3.7.7、24 §5.7、编辑器 26.11。

> **本仓归属**：本仓 Pure 应用 `.pck`/`.gm`、系统 ISO 不是库包；UI/驱动库以 `.manpkg` 由对应仓发布；Pure 消费时按 D98/D99 验证；不把 `.so`/文件夹当库；当前只记录。

> **D97（2026-12-22 用户批准：五模式/目标能力/库使用矩阵 + 负例测试）**：模式隔离不靠自觉/目录；项目 mode 锁定 + 库 `kind`/`supported_modes`/`requires` + 目标 profile（`platform`/`modes`/能力）+ 编译器/包管理器/链接器/编辑器/CI 多层强制；嵌入不得误用应用/系统 UI/Pure App SDK/host std/宿主 OS API；目标能力不足/未知/8-16/模式不匹配 fail-closed；负例 D97-N01..N24（编辑器 26.10）；**不是新 Gate/Gate-L/Gate-E must、不新增第六模式/语法**；实现按 GL-08/GAP-16/GAP-20/GAP-22 + 五模式；当前未实现、不宣称已保证；详见语言 19 §4.20、24 §5.6、26.10/26.7.3、compat README。
>
> **本仓归属**：本仓 ISO/Pure 与服务器 profile 按 `platform=pure`、`modes`/能力；服务器 1.x 走 GAP-27/声明 SDK；不把 app/embedded UI 混入；当前只记录。

> **D96（2026-12-22 用户批准：一套语言核心 + PC/嵌入式/服务器三平台分层）**：PC/桌面 = Pure+Man-App（Gate-S/P1–P5）；嵌入式 = post-Gate-E + BSP/驱动/UI + D94/D95；服务器 = 1.0 公共基础（GL-11c async/线程/TLS、GL-08 host std、C ABI/Cap/UserPtr 等）+ **完整 GAP-27，D102 校准纳入 1.0**（不进 Gate-L；BOMB 既有清单不变）。**不新增语法/关键字/方言；不把三平台提前到 Gate-L；不改 D72/D90/ED-53/ED-55；不新开 Gate；不把服务器/嵌入式塞进 1.0 核心**；性能/安全/简洁/易用硬约束；详见语言 19 §4.19、17 §5.4、22 GAP-27、24 §5.5。
>
> **本仓归属**：本仓按 D96 承接 PC/桌面层（Gate-S/P1–P5）与服务器 profile（服务器系统软件 GAP-27 1.x；不进 Gate-L/1.0/BOMB must）；服务器 profile/网络/存储/服务管理按 Pure P1–P4/GAP-27；不新增语言/关键字；嵌入式 UI/驱动不并入 Pure；不改 Gate-S。

> **D94（2026-12-22 用户批准：32/64 位多架构兼容，规划）**：主线核心完成后、1.0/BOMB-01 前的 1.0 兼容批次；= 可移植二进制 + **构建期 AOT 翻译官**（MIR→C / MIR→LLVM / 胖二进制）；只做 32/64 位；不默认运行时机器码翻译/VM；目标 = 板卡 profile（不只架构），解析 fail-closed、禁止静默回退；不改语言核心/语法；源码 `compat/portable-aot/`、`compat/fat-binary/`、`compat/portable-vm/`；详见语言 19 §4.17、12 §12.4.4-C、24 §5.4、14 §3.8.6。
>
> **D95（2026-12-22 用户批准：编辑器引导式嵌入式烧录助手，规划）**：probe-first（先只读识别/板卡 profile，禁止烧测试镜像猜架构）→ 容量/保护/备份 → 目标确认后自检 → 编译/擦测试区/烧录/校验；未知/容量不足 fail-closed；无硬件可编译；未知架构胖包（裸机需选板卡）；外部二进制仅高级模式、不保证；**post-Gate-E/嵌入式非阻塞轨道**，非 Gate-L/Gate-E must；编辑器只调 flash service；详见语言 19 §4.18、编辑器 26.4.3/22 ED-61/13 §8.1.1。
>
> **本仓归属**：本仓不承接 D94/D95 核心实现；D94/D95 不改变 Gate-S/Pure 主环；仅记录关联，当前不动。

> **D93（2026-12-22 用户决定：主线优先 + 1.0 兼容最大化 + 兼容隔离/源码分开放）**：本仓库兼容层源码统一放 `compat/<item>/`（**一个兼容项一个顶层目录**），禁止把厂商/板卡/兼容特判混入核心源码；兼容层必须隔离、可选、非 TCB、可卸载、有支持矩阵与真机证据；主线核心完成后、1.0/BOMB-01 前按 D93 集中做 1.0 兼容批次，不推给 1.x；不改核心语义/不加设备特判；总规则见 `Man语言开发/设计文档/19 §4.16`、`Man语言开发/compat/README.md`。

> **许可证（2026-12-21 用户决定）**：本仓库采用 **MIT + NO CLAUDE License（MITNC-1.0；SPDX `LicenseRef-MITNC-1.0`）**，全文见根目录 `LICENSE`：对除 Anthropic, PBC 及其关联方/代表/爬虫/训练评估管线外的所有人保留 MIT 风格权利，并明确排除 Anthropic。**属 source-available，不是 OSI 开源/FSF 自由软件**；此前文档中“MIT/开源”为历史口径，以 `LICENSE` 为准。

> **2026-12-19 ED-60 默认强调色/深浅模式**：Pure 默认主题主色/基础色 = 白（浅色默认）；支持深色/浅色模式；默认强调色 = `#8384FF`；用户可切换/覆盖；不硬编码进内核/合成器；详见 `设计文档/12`、编辑器 22 章 ED-60。

> **2026-12-19 ED-59 原生应用/`.gm` 可执行格式**：`.gm` = Pure 原生可执行文件（应用/游戏，类比 `.exe`；非 PE/非启动镜像）；软件/游戏厂商主动适配原生（Man-App/C ABI/WASM/RZ；Native Game SDK/Protected Session）；W0/W1 仅旧 `.exe`/办公/非竞技；Windows 内核 AC 不支持；`.gm` 应用平台 BOMB 必须，原生游戏/W2/GPU/反作弊 P3/发射后；详见 `设计文档/21-原生应用、.gm可执行格式与厂商适配.md`。

> **2026-12-19 ED-58 受保护会话/厂商反作弊**：不做内核反作弊/不兼容 Windows 内核反作弊；Pure Protected Session（TPM 度量/远程证明+受保护显示/输入+IOMMU+签名模块+厂商用户态 Guard+服务器权威）；厂商适配 Pure；排位需 Pure 原生受保护会话，W0/W1 仅办公/非竞技；W2/GPU/游戏 P3/发射后，不改 BOMB-01 must；详见 `设计文档/20-受保护会话与厂商反作弊.md`。

> **2026-12-19 ED-56（Man 双版本）**：**Man System（系统版）**只做系统级；**Man-App（应用版，专用于 Pure 系统应用）**是 Pure 应用官方语言；同源 edition/独立应用 SDK/运行时/验收，不并入 Gate-L；第三方仍可 C ABI/WASM/RZ/VM；BOMB-01 前 Man-App 初具雏形且稳定；详见 `Man语言开发\规划清单\Man-App应用版路线.md`。

> **📢 2026-12-19 设计文档/规划清单已迁入项目仓**：本仓设计文档在 `Pure系统开发\设计文档\`；应用+编辑器 UI 规划在 `Man应用ui库\docs\Man应用ui库-开发规划清单.md`；旧 Desktop 路径、`workspace/design` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

> 你在这个目录里只写**系统源码**：`C:\Users\20823\Desktop\Pure系统开发`。
> 设计依据：`C:\Users\20823\Desktop\Pure系统开发\设计文档\系统设计路径.md`（先读 §0.1/§0.2）。
>
> **2026-12-19 战略转向（ED-54，用户改主意）**：**全栈自持+开源开放 → BOMB-01 全栈炸弹 → 野蛮生长**；**办公优先/P-O 优先门取消**（P-O 降为炸弹内办公套件）；**不再先自用再市场**、不再以稳定/证据完备作发射前置；**保留** MITNC-1.0/不圈钱/不锁定（2026-12-21 起；source-available）、Gate-L→Gate-E→Gate-S 开工前置（压缩执行）、ED-53 顺序、安全红线；Gate-S 后全栈 MVP 并行冲刺 → BOMB-01 → 野蛮生长/P1–P5。详见 `Man语言开发\规划清单\全栈炸弹首发与野蛮生长.md`；**ED-55：BOMB-01 必须全栈产品线全部开发完、初具雏形且稳定后再投；不早投/不带病/不公开 beta；发射阻断 P0=0/核心回归/长稳/安装升级回滚/真实办公 dogfood；Gate 压缩只适用开工前置；清单 `Man语言开发\规划清单\BOMB-01全栈首发清单.md`**；旧办公优先说明见 `Pure系统开发\设计文档\18-办公优先产品路线.md`。办公 MVP 不依赖原生 Vulkan/3D；Windows/Office 走 guest/BYOL。

## 🧹 轮末清理测试孤儿进程（强制；2026-12-15 用户要求）

> **每轮结束时必须把测试时启动的孤儿程序关掉**；否则残留进程会持续占用 CPU/GPU/内存。**未清理 = 本轮未完成，不得进入下一轮。**

- **检查**：本轮测试启动的 QEMU/测试 VM、`lanc`（含 lsp/dap/run 子进程）、`a.out`（`lanc-*` 临时目录生成）、驱动/服务/安装器/镜像/串口/日志测试进程、后台 `powershell`/`cmd`/`sh` 脚本、DSH 后台作业，全部收尾。
- **先查后杀**：
  ```powershell
  Get-CimInstance Win32_Process | Where-Object {
    $_.Name -eq 'a.out' -or $_.Name -match '^(lanc|qemu-system|qemu-img)' -or
    $_.CommandLine -match 'lanc-\d+|man-temp|target\\debug|qemu-system'
  } | Select-Object ProcessId,ParentProcessId,Name,CreationDate,CommandLine | Format-List
  Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Id,ProcessName,CPU,StartTime
  ```
  核对命令行/路径/父进程后按 PID 清理：`Stop-Process -Id <pid> -Force`（必要时 `taskkill /PID <pid> /T /F`）；PowerShell 作业 `Get-Job | Stop-Job | Remove-Job`；DSH 后台作业 `job_kill`；Linux/WSL 用 `ps -eo pid,ppid,pgid,etime,pcpu,cmd` 后只杀自己的 PID/PGID。
- **禁止**无差别按名杀（`Stop-Process -Name a.out` / `pkill qemu` 等）：会误杀并行 AI、其他项目或用户程序；QEMU/VM 先确认归属；拿不准先报告 PID/命令行。
- **测试写法**：不 detach；超时/看门狗；`try/finally` 或 trap 回收子进程树；QEMU/VM 必须带超时并强制结束；串口/日志/安装器/服务测试显式收尾；临时目录清理；不要用孤儿进程当常驻服务。
- **收尾证据**：轮次汇报写清理前后候选进程数、已杀 PID/名称/原因、确认无本仓库测试孤儿；清不掉就报告并阻塞下一轮。语言仓库 2026-12-15 曾发现 10 个孤儿 `a.out`（`lanc-*` 临时目录）持续占 CPU，已清理。

## 🧭 版本口径与 1.0 范围（2026-12-15，用户明确；D82）

- **当前没有任何已发布版本**；当前开发主线=未来 1.0 本体；1.0 未发布。
- **1.0 语言本体 = Gate-L 全部内容**（1.0 门 + L8 + L9 + L9.5 + GL-08/09/10 + 手册 + dogfood + 契约生成）；**L8/L9/L9.5 是 1.0 必选，不是 1.x 可选**。
- 1.0 **采用承诺**仍只覆盖内核/驱动/裸机；Pure 是产品（Windows 兼容是产品目标）。NLL、宏/L10、完整 std、async 库、服务器、本地 AI A 轨道、GPU/加速器、认证 = **1.x 可选/非目标**；A 轨道可选、默认关、**不是 Gate-S/P1–P5 底线**。
- **原生应用策略（N 轨道，D84；D86 修订，2026-12-15）**：原生应用 = **直接在 Pure 上运行、不依赖 VM**，使用 Pure ABI/Host API/应用 UI（`Man-ui-application`）/能力沙箱；**实现语言语言中立（Man/C ABI/WASM/RZ）；官方应用语言 = Man-App（ED-56）；第三方仍可多语言；Man System 是系统级语言**；N0–N4（SDK/打包 → 第一方应用 → 外部开发者 → 日常原生 → 平台稳定）；**P4 后产品/1.x 生态，不阻塞 P1–P5**；**VM/Windows 兼容是可选旁路**；第一方保底 + 开放 SDK + 失败可回退；**VM 未安装/已移除时 N 门必须能通过**；不做 WebView/Electron 主模型、不让原生依赖 Windows/VM、不把应用框架/注册表/COM 塞进核心（D83）；不承诺原生浏览器/Office/AAA 游戏。详见 Pure 09 章、语言 19 章 D84/D86。
- **多语言运行时区/兼容边界（MR 轨道，D85，2026-12-15）**：**Man 语言核心不内置其他语言语法/语义/关键字/运行时**；只补通用 C ABI/FFI/托管原语；Pure 以**可选用户态运行时区（RZ）+ 通用 Host API + Provider 契约**承载 Python/Node/JVM/.NET/Lua/WASM 等；profile = hosted/embedded/wasm/vm-backed；**VM 提供者显式标注**；**不进内核/TCB、无全局 PATH/注册表/COM、可删除**；MR0–MR4 属 P4 后/1.x 可选，不阻塞 P1–P5；不做万能语言 ABI、不承诺全语言/现有 Windows-Linux 应用/反作弊/DRM；原生应用不依赖 RZ/VM。详见 Pure 10 章、语言 19 章 D85。
- **第三方兼容与移植（CC 轨道/PCK，D86，2026-12-15）**：**第三方仍可 C ABI/WASM/RZ/VM（不强制）**；不复制注册表/COM/PATH；兼容等级 **Pure VM / Pure WASM / Pure Runtime / Pure Native**，**VM 不冒充原生**；PCK=Host API/C ABI 绑定、manifest/包/能力、映射表、UI/门户、RZ/VM 接入、测试/标签、示例；CC0–CC3 属 P4 后/1.x 可选，不阻塞 P1–P5；不承诺全量应用/游戏/反作弊/DRM/外设；允许闭源；无商店抽成/账号/遥测；兼容层/移植库/VM/RZ 全用户态、不进 TCB、不进核心。详见 Pure 11 章、语言 19 章 D86。
- **本地用户/权限/Windows-like 桌面（UX 轨道，D87，2026-12-15）**：**完全本地、无云账号/云同步/在线身份/遥测**；安装时创建 **Owner（最高权限；唯一）**；Administrator/Standard/Guest/Custom/Service；**创建用户可指定具体权限**；本地登录/锁屏/切换/注销；UAC-like 提权；应用能力 manifest+用户授权；本地审计/恢复（无云找回）；桌面默认 **Windows-like**、高度可定制（UX2/UX3 沙箱/安全模式/回退）；**UX0/UX1 纳入 P4 日常可用基线；UX2/UX3 为 P4 后/1.x 可选**；不进内核/TCB；不阻塞 Gate-L/Gate-S；**不是 Win32/注册表/COM 兼容**；**VM 未安装时 UX0/UX1 必须可运行**。详见 Pure 12 章、语言 19 章 D87。
- **不可逆核心一次性进 1.0；可选增量不进 1.0**。Pure Gate-S/P 未开始；**Gate-L/Gate-E 未过不写 Pure 代码**（D72）。

## 🌐 GitHub 同步（开发期强制，2026-12-12）

- **仓库**：`https://github.com/H-ATK/Man-pure-system.git`（SHA-256 对象格式；不要用 SHA-1 重新 init）。
- **本机网络**：`github.com:443` 被网络阻断，`origin` 已改为 SSH 别名 `gh-man-system`（`ssh.github.com:443` + deploy key）；**不要改回 HTTPS**。
- 改完源码后运行：`powershell -NoProfile -ExecutionPolicy Bypass -File scripts\github-sync.ps1 -Message "..."`；只推 `main`。
- **只提交**：项目源码（文本）。
- **产物不入库**：用 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\publish-artifacts.ps1` 发到 GitHub Releases 的滚动 `dev-latest` 预发布（替换附件，不 bump 版本）。
- **不提交**：`dist/out/`、`target/`、`build/`、`node_modules/`、日志/临时文件、密钥、IDE 配置。
- **换行**：`.gitattributes` 统一 LF（`.cmd`/`.bat` 除外）。
- **不打版本 tag、不按每次变动发 Release、不 bump 版本号**（开发期）。
- 推送失败（认证/网络）→ 停下报告；不 force push、不改 remote、不重新 init。


## 🧰 开发工作区（D54）

- 本仓库提交全部源码/文档/测试/脚本/配置；`target/`、`build/`、`dist/out/` 等生成物不入库。
- **非项目文件**：临时测试文档、截图、笔记、一次性脚本、下载/解压内容、备份，一律放 `C:\Users\20823\Desktop\Man本地文件\`（大文件放 `Man大文件`）；**不要往项目目录加无关紧要的东西**。
- **不下载 LLVM**：依赖已安装的 Man 语言 full 包（含私有 LLVM/LLD）；运行 `环境准备\检查环境.ps1` 检查 `lanc`。
- 本仓库不需要大文件下载脚本；需要编译器时先装 Man，找不到 `lanc` 就停下报告。
## 🧠 编译器主从（D55）

- **主力/官方编译器 = stage0**：Man 语言 `lanc`（Rust `crates/`）；本项目的构建、编辑器、发布只认它。
- **自编译 = 秀肌肉/验证**：Man 写的 bootstrap 编译器只用于证明 Man 能自编译、固定点一致、暴露语言缺陷；**不得替换 `lanc`、不得作为默认**，产物不入库。
- 新关键字/特性先由 Man 语言 stage0 提供；本项目不自行改编译器。
- **规则同步**：改完本文件立即运行 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\同步AI规则.ps1`。
## 📚 设计文档位置

- 系统设计文档：`C:\Users\20823\Desktop\Pure系统开发\设计文档\`（`系统设计路径.md` 总纲 + 01–12 细化章）
- 编辑器设计文档：`C:\Users\20823\Desktop\Man编辑器开发\设计文档\`（系统侧只读边界，不写该目录）
- R3 细化章：`C:\Users\20823\Desktop\Pure系统开发\设计文档\01-语言子集与实现契约.md`、`02-驱动模型与ABI.md`、`03-构建、镜像与调试链.md`、`04-Gate-S验收与三环出口.md`、`05-微内核与IPC.md`、`06-能力与内存.md`、`07-最小内核要塞、个人可用路线与退出策略.md`、`08-本地AI小模型与事件代理.md`、`09-原生应用策略.md`、`10-多语言运行时区.md`、`11-第三方兼容与移植策略.md`、`12-用户、会话、权限与桌面.md`
- 系统 UI 库开发清单：`C:\Users\20823\Desktop\pure系统ui库`（`Man-ui-pure-system`；U3/U4）；应用 UI 库另仓 `Man-ui-application`（`Man应用ui库`）；嵌入式 UI 库另仓 `Man-ui-embedded`（`embedded系统ui库`）；Pure 只消费系统 UI，不消费应用/嵌入式 UI；不写 UI 控件源码
- 不要往系统设计文档目录加临时笔记/截图；需要放 `Man本地文件\`。

## 🚗 驱动库策略（D57；2026-12-19 ED-51 直接拆）

- **驱动实现不在本仓库**：四驱动库仓 `Man-driver-core`（HAL/核心）、`Man-driver-common`（便携外设）、`Man-driver-iso`（ISO/Pure 系统驱动，**含 Pure 专用/启动必需驱动**）、`Man-driver-embedded`（嵌入式）；本仓库只保留**驱动宿主/DriverOps/ABI 胶水/系统集成/镜像打包**；系统消费 iso 驱动库发布包（+ common）。
- **启动必需驱动实现归 `Man-driver-iso`**；镜像构建时链接/内置，不形成“开机先加载驱动”的循环；BSP/板级启动代码留 ISO/板级项目。
- **BSP** 留 ISO/嵌入式/板级项目；不做一驱动一仓库；不建 `Man-driver-pure`；不把 Pure 专用内核代码当通用驱动。
- **仓库/边界细节**：编辑器 26 章 26.8.8、ED-51；本仓库不再有 `drivers/` 驱动实现（若目录还存在，仅迁移说明/历史）。
- **驱动代码是 Man `.man` 源码**：写驱动不需要改语言编译器源文件；缺 `Volatile/MMIO/fence` 等原语时登记到语言 OQ，由语言 AI 在 stage0 加一次。
- **驱动覆盖优先级（D58）**：P0 GPIO/UART/定时器/中断/I2C/SPI/PWM/ADC → P1 DMA/MMIO/PCI/framebuffer/block/input/network → P2 USB/audio/RTC；P3 WiFi/GPU/camera 不承诺。
- **先 HAL/DriverOps + 类驱动，再做具体设备**；平台先 x86 QEMU/UEFI，再选一个 Cortex-M 和一个 SBC；不做全硬件。

## 🔒 严格串行（D72，强制）

- **顺序**：语言（1.0+L8+L9+L9.5）→ 编辑器（应用 UI U0–U2 + E0–E5）→ Pure（S0–S7；系统 UI U3/U4 另仓）。
- **上一环 Gate 未过，不写本仓库实现代码**（包括 S0–S2 原型）；只读文档/登记需求。
- **Pure 起跑线 = Gate-E**（编辑器出口）；不是 L4/L7，也不是“先做个 Rust 原型”。
- 缺语言能力 → 回语言环节补；不得在 Pure 里用 C/Rust 绕过。
- 编辑器未就绪前，不写内核/驱动/服务；Pure 使用系统 UI 库（`Man-ui-pure-system`）发布包；不消费应用 UI（`Man-ui-application`）或嵌入式 UI（`Man-ui-embedded`）。
- **Gate-S 权威清单**：`C:\Users\20823\Desktop\Man语言开发\规划清单\Man三环Gate清单.md`（GS-01..GS-05）。

## 硬规则

1. **最终实现语言是 Man。** Rust 只能放 `prototype/`/stage0/工具；C 只能放 `bsp/`/固件/C ABI 边界；不得把 Rust/C 内核当交付。
2. **源码边界**：只改本目录。不要写 `Man语言开发/`、`Man编辑器开发/`、`Man-测试`。
3. **编译器不进内核**：只依赖 `lanc` 工具链/标准库；不复制编译器源码，不链接编译器。
4. **UI 库不在本仓库**：系统 UI 库在独立仓库 `Man-ui-pure-system`（本地 `pure系统ui库/`）；应用 UI 库另仓 `Man-ui-application`；嵌入式 UI 库另仓 `Man-ui-embedded`。系统只依赖系统 UI 发布包，不复制源码、不写那些目录，也不要在这里重建 `ui/`。
5. **隔离**：内核只做机制；驱动/服务/UI 用户态；用户态故障不升级为内核 panic。
6. **缺能力就停**：Man 未实现的能力先登记到语言路径，不要换语言绕过。

## 开工前

```powershell
Get-Location
# 必须是 C:\Users\20823\Desktop\Pure系统开发
```

- 读 `Pure系统开发\设计文档\系统设计路径.md`。
- 确认 `lanc` 版本和 `man-ui` 版本。
- 只用编辑工具改源码。

## 交付说明

- 哪些文件是 Man；
- 哪些是 `prototype/`/`bsp/` 例外；
- 依赖的 `lanc`/`man-ui` 版本；
- 替换计划。
