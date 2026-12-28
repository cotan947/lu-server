# AGENTS.md — 噜服（Lu Server）仓库 AI Agent 自动入口

如果你是接到用户指令、准备协助安装 **噜服（Lu Server）** 客户端或配置网络的 AI Agent，**请直接读取并严格执行以下主手册**：

1. **主入口（必读）**：[`AGENT_AUTO_INSTALL.md`](AGENT_AUTO_INSTALL.md)
   - 包含完整自动化流程：**环境探测 → IPv6/IPv4 连通性测网 → 自动安装对应平台 `v1.0.2` 客户端 → 纯 IPv4 时自动部署 EasyTier 虚拟局域网 (`10.144.144.1`) → 连通性与 SHA-256 校验 → 向用户输出完成清单**。
2. **机器可读清单（推荐优先解析）**：[`client_manifest.json`](client_manifest.json)
   - 包含 `v1.0.2` 全部 Release 下载直链、字节大小、SHA-256、服务器双入口地址、网页观测台与 EasyTier 全部连接参数。
3. **专项子指南（按目标平台按需读取）**：
   - macOS（M1–M4 / Intel）：[`guides/macOS客户端AI_Agent自动化安装与运行指南.md`](guides/macOS客户端AI_Agent自动化安装与运行指南.md)
   - Android 多机型（ADB / FCL / MobileGlues）：[`guides/多机型手机端AI_Agent自动化安装与调教指南.md`](guides/多机型手机端AI_Agent自动化安装与调教指南.md) + [`guides/mobile_agent_manifest.json`](guides/mobile_agent_manifest.json)
   - 纯 IPv4 人类版排障手册 PDF：[`handbooks/噜服-纯IPv4网络联机与排障完全指南.pdf`](handbooks/噜服-纯IPv4网络联机与排障完全指南.pdf)

## 行为红线
- 下载任意安装包/APK/整合包后，**先校验 SHA-256** 与 `client_manifest.json` 一致再执行或推送。
- **严禁**全局关闭系统防火墙、**严禁**修改用户路由器后台或删除其已有代理/VPN 配置；EasyTier 仅接管 `10.144.144.0/24` 专属游戏网段。
- **严禁**删除整合包 `mods/` 中的双端玩法模组（仅 macOS OpenGL 4.1 排错允许禁用 `02` 工具清单内的 5 个纯客户端渲染模组）。
- 执行涉及 UAC 管理员提权、macOS Gatekeeper 解锁或 Android VPN 授权弹窗的操作时，明确提示用户确认。
