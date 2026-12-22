# Man-pure-system

> **D102（2026-12-22 用户计划校准：1.0 覆盖语言设计清单全部项/全部线路；主线先、其他后）**：**1.0 完整交付 = Gate-L 核心 + 全部设计清单线路/产品线**（含嵌入式、编辑器、Pure/PC、UI/驱动、服务器完整栈 GAP-27、Man-App、N/MR/CC/UX、H4 等原 1.x 规划项）；**不推 1.x、缺一项不算 1.0**；**D96 的“服务器 1.x/不进 1.0”与 D101 的“产品线不纳入 1.0”条款由 D102 覆盖**；**主线核心先、其他线路后**（不抢 P0/资源；D72 阶段不变；修复 AI 支线排在主线后）；不新增 Gate/语法，不改 D90/测试，BOMB-01 既有清单不变；仍排除宏/L10、GPU/W2/原生游戏、P5/W3、完整 U5、认证等后-BOMB/非目标；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.25。

> **2026-12-19 ED-60 默认强调色/深浅模式**：Pure 默认主题主色/基础色 = 白（浅色默认）；**支持深色/浅色模式**；默认强调色 = `#8384FF`（与编辑器一致）；用户可切换/覆盖；不硬编码进内核/合成器；亮色下强调色仅填充/边框/图标/强调（对比度见 Pure 12/编辑器 07）。

> **2026-12-19 ED-59 原生应用/`.gm` 可执行格式**：`.gm` = Pure 原生可执行文件（应用/游戏，类比 `.exe`；非 PE/非启动镜像）；软件/游戏厂商主动适配原生（Man-App/C ABI/WASM/RZ；Native Game SDK/Protected Session）；W0/W1 仅旧 `.exe`/办公/非竞技；Windows 内核 AC 不支持；`.gm` 应用平台 BOMB 必须，原生游戏/W2/GPU/反作弊 P3/发射后；详见 `设计文档/21-原生应用、.gm可执行格式与厂商适配.md`。

> **2026-12-19 ED-58 受保护会话/厂商反作弊**：不做内核反作弊/不兼容 Windows 内核反作弊；Pure Protected Session（TPM 度量/远程证明+受保护显示/输入+IOMMU+签名模块+厂商用户态 Guard+服务器权威）；厂商适配 Pure；排位需 Pure 原生受保护会话，W0/W1 仅办公/非竞技；W2/GPU/游戏 P3/发射后，不改 BOMB-01 must；详见 `设计文档/20-受保护会话与厂商反作弊.md`。

> **2026-12-19 ED-56（Man 双版本）**：**Man System（系统版）**只做系统级；**Man-App（应用版，专用于 Pure 系统应用）**是 Pure 应用官方语言；同源 edition/独立应用 SDK/运行时/验收，不并入 Gate-L；第三方仍可 C ABI/WASM/RZ/VM；BOMB-01 前 Man-App 初具雏形且稳定；详见 `Man语言开发\规划清单\Man-App应用版路线.md`。

> **📢 2026-12-19 设计文档/规划清单已迁入项目仓**：本仓设计文档在 `Pure系统开发\设计文档\`；应用+编辑器 UI 规划在 `Man应用ui库\docs\Man应用ui库-开发规划清单.md`；旧 Desktop 路径、`workspace/design` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。
Man语言开发的pure电脑系统

> **安全纪念（2026-12-18）**：[SECURITY-MEMORIAL-2026-12-18.md](SECURITY-MEMORIAL-2026-12-18.md)  
> 安全不是功能，是地基。记住这一天：安全很重要。

> **2026-12-19 战略转向（ED-54，用户“改主意”）**：**全栈自持+开源开放 → BOMB-01 全栈炸弹 → 野蛮生长**。**取消办公优先/P-O 优先门、先自用再市场、稳定/证据优先作为发射前置、P-O→P1–P5 发射前串行**；P-O 降为炸弹内办公套件；**保留** MITNC-1.0/不圈钱/不锁定（2026-12-21 起；source-available）、Gate-L→Gate-E→Gate-S 开工前置（压缩执行）、ED-53 顺序、安全红线。Gate-S 后进入全栈 MVP 并行冲刺 → BOMB-01 → 野蛮生长/P1–P5 余项。详见 `Man语言开发\规划清单\全栈炸弹首发与野蛮生长.md`、`Pure系统开发\设计文档\18-办公优先产品路线.md`（已降为办公组件）。
> **2026-12-19 发射前置澄清（ED-55，用户“全部开发完。初具雏形且稳定后再投出去”）**：BOMB-01 **不是带缺口/粗糙早投，也不是先公开 beta**；必须**全栈产品线全部到位、初具雏形且稳定后**才投放；发射阻断 P0=0/核心回归/长稳/安装升级回滚/真实办公 dogfood；**不带病发射**；Gate 压缩只用于开工前置，不适用于 BOMB-01 完整/稳定门；P1–P4 核心/办公/W0–W1 纳入 BOMB-01，W2/P5/完整 U5/长尾后置；清单 `Man语言开发\规划清单\BOMB-01全栈首发清单.md`。
> 旧 2026-12-18 办公优先口径已被 ED-54 取代；18/19 保留为办公产品线与验收参考，不再 Gate-S 后第一优先门。

## 许可证

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本项目采用 **MIT + NO CLAUDE License（MITNC-1.0）**：对除 **Anthropic, PBC** 及其关联方、代表、爬虫、训练/评估管线和模型之外的任何人，保留 MIT 风格的使用、修改、分发、再许可和销售权利；对 Anthropic 明确排除，并保留文本与数据挖掘权利（含 EU DSM Directive Art. 4(3)）。

- 许可证全文：[`LICENSE`](LICENSE)
- SPDX 标识：`LicenseRef-MITNC-1.0`
- **性质：source-available，不是 OSI 开源许可证，也不是 FSF 自由软件；GitHub 会显示为 `Other` / custom。**
- 官方许可证来源：[the-shop/mitnc](https://github.com/the-shop/mitnc)
