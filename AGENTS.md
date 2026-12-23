# AGENTS.md — Pure 系统（pure-os）

> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic。
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- Pure 内核/系统服务/驱动宿主/系统集成/镜像打包；不写驱动实现（在 iso/驱动库）、不写 UI 库、不写编译器。
- **阶段**：Gate-S；当前设计/契约阶段，不写实现（Gate-L/E 未过）；P1–P4 及原后置项按 D103 纳入 1.0 完整交付，但阶段后置。

## 硬规则
1. **PC/桌面**（**D108 删除服务器 profile/服务器完整栈**）；`.pck` 应用包 / `.gm` 原生可执行（规划；不是库）；UI/驱动库以 `.manpkg` 由对应仓发布并消费验证；不把 `.so`/文件夹当库。
2. D96/D103/**D108**：PC/桌面 Gate-S/P1–P4；**服务器产品线/服务器完整栈 GAP-27/服务器 profile 已删除（D108）**；W2/GPU/P5/W3/完整 U5/GAP-26 等按 D103 纳入 1.0；BOMB-01 既有清单不变；不新增语言/关键字/方言；**Pure 安全与可追踪（防入侵/恶意软件、可审计/可追踪、可恢复、本地/无云账号）为独立生态硬 NFR**；威胁模型/审计架构/验收待细化，不夸大绝对安全。
3. 方向：能力微内核、L0/L1 运行期封闭、唯一官方签名整镜像 A/B 更新、AppReg 受控命令/PATH、Rescue/Task Manager 保命路径（详见 Pure 设计文档）；**安全与可追踪需求见 `设计文档/22-安全架构、威胁模型与可追踪审计.md`（v0.1 设计稿，未实现；不夸大绝对安全/必抓到人）**；**安全与可追踪作为硬 NFR，默认拒绝/最小权限/不可抵赖审计/恢复/隐私/硬件根信任纳入 S0–S7 验收（不新增 Gate）**。
4. 不写驱动实现（`Man-driver-iso` 等），不写 UI 库；消费对应发布物；不复制源码。
5. 设计文档 `设计文档/`（先读 README）；GitHub `H-ATK/Man-pure-system`；只写本仓；当前 Android 相关设计已删除。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。
