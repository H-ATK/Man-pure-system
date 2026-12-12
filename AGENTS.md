# AGENTS.md — Pure 系统（pure-os）

> 你在这个目录里只写**系统源码**：`C:\Users\20823\Desktop\Pure系统开发`。
> 设计依据：`C:\Users\20823\Desktop\系统设计路径.md`（先读 §0.1/§0.2）。

## 🌐 GitHub 同步（开发期强制，2026-12-12）

- **仓库**：`https://github.com/H-ATK/Man-pure-system.git`（SHA-256 对象格式；不要用 SHA-1 重新 init）。
- **本机网络**：`github.com:443` 被网络阻断，`origin` 已改为 SSH 别名 `gh-man-system`（`ssh.github.com:443` + deploy key）；**不要改回 HTTPS**。
- 改完源码后运行：`pwsh scripts/github-sync.ps1 -Message "..."`；只推 `main`。
- 只提交源码 + `dist` 打包产物（zip/exe/msi/deb/rpm/tar.zst/iso）；不提交 `target/`、`build/`、`node_modules/`、日志、临时文件、密钥、IDE 配置。
- **不打 tag、不发布 Release、不 bump 版本号**（开发期）。
- 推送失败（认证/网络）→ 停下报告；不 force push、不改 remote、不重新 init。

## 硬规则

1. **最终实现语言是 Man。** Rust 只能放 `prototype/`/stage0/工具；C 只能放 `bsp/`/固件/C ABI 边界；不得把 Rust/C 内核当交付。
2. **源码边界**：只改本目录。不要写 `Man语言开发/`、`Man编辑器开发/`、`Man-测试`。
3. **编译器不进内核**：只依赖 `lanc` 工具链/标准库；不复制编译器源码，不链接编译器。
4. **UI 库不在本仓库**：`man-ui` 在独立产品仓库 `Man语言ui库/`；系统只依赖发布包，不复制源码、不写该目录，也不要在这里重建 `ui/`。
5. **隔离**：内核只做机制；驱动/服务/UI 用户态；用户态故障不升级为内核 panic。
6. **缺能力就停**：Man 未实现的能力先登记到语言路径，不要换语言绕过。

## 开工前

```powershell
Get-Location
# 必须是 C:\Users\20823\Desktop\Pure系统开发
```

- 读 `系统设计路径.md`。
- 确认 `lanc` 版本和 `man-ui` 版本。
- 只用编辑工具改源码。

## 交付说明

- 哪些文件是 Man；
- 哪些是 `prototype/`/`bsp/` 例外；
- 依赖的 `lanc`/`man-ui` 版本；
- 替换计划。
