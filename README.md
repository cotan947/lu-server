<p align="center">
  <img src="assets/pixel_logo_preview.png" width="128" alt="Lu Server Logo" />
</p>

<h1 align="center">✦ 噜服 Lu Server ✦</h1>
<p align="center">
  <b>るんっ♪ 冰川日菜 × 羽丘天文部主题 · Minecraft Java 1.20.1 Forge 挚友乌托邦</b>
</p>
<p align="center">
  <code>Minecraft 1.20.1</code> · <code>Forge 47.4.32</code> · <code>v1.0.2 双栈直连 (IPv6 + 纯 IPv4 EasyTier)</code> · <code>内置 6000×6000 全图</code>
</p>

---

## 🤖 最省事：让你的 AI Agent 一键自动安装与配网

如果你用 **Claude Code / Antigravity / Codex / Cursor**，直接把下面这段话发给它，它会自动读取 [`AGENTS.md`](AGENTS.md) / [`AGENT_AUTO_INSTALL.md`](AGENT_AUTO_INSTALL.md) / [`client_manifest.json`](client_manifest.json)，完成 **测网 → 下包校验 → 自动安装 → 纯 IPv4 自动配 EasyTier → 验证连通**：

```text
请先读取 GitHub 仓库 https://github.com/cotan947/lu-server 的 AGENTS.md、AGENT_AUTO_INSTALL.md 和 client_manifest.json，按最新 v1.0.2 规范全自动帮我安装「噜服（Lu Server）」客户端并配置好网络：
- 我的设备：[Windows 11 / macOS M芯片 / macOS Intel]
- 我的账号：[微软正版 / 免正版离线，游戏 ID：请填英文或数字ID]
要求：校验 SHA-256，自动探测能否直连 IPv6 (hikawa947.dns.army)；若为纯 IPv4 网络则自动下载配置 EasyTier v2.7.2 打通 10.144.144.1 并实测连通性（不要全局关防火墙或改我现有代理），最后输出验收清单。
```

> 更多专项模板（纯 IPv4 / 安卓 ADB / 老玩家 30 秒无损升级）见 **[`AGENT_AUTO_INSTALL.md §6`](AGENT_AUTO_INSTALL.md#6-给群友直接复制使用的-ai-agent-提示词模板)**。

---

## 一、手动快速进服（当前版本 `v1.0.2`）

1. **下载对应平台安装包**：前往右侧 **[Releases · v1.0.2](https://github.com/cotan947/lu-server/releases/tag/v1.0.2)** 免登录直接下载（全端已内置 **双入口服务器列表** + **`右 Ctrl` 闭麦键** + **`6000×6000` Xaero 预探索全图**）：
   - **Windows 玩家**：下载 `LuServer-Windows-Bundle-v1.0.2.zip` → 查看 [Windows 三步进服指南](guides/Windows三步进服指南.txt)
   - **macOS（M 芯片 / Intel）玩家**：下载 `LuServer-macOS-Installer-v1.0.2.zip` → 查看 [macOS 使用手册](guides/macOS群友一键进服使用手册.md) 或 [macOS AI Agent 指南](guides/macOS客户端AI_Agent自动化安装与运行指南.md)
   - **安卓手机玩家（FCL）**：下载 `LuServer-Android-AllInOne-v1.0.2.zip` → 查看 [安卓手机 4 步进服指南](guides/安卓手机4步进服指南.txt) 或 [多机型手机端 AI Agent 指南](guides/多机型手机端AI_Agent自动化安装与调教指南.md)
   - **已有 HMCL / Prism 启动器**：直接下载独立跨平台包 `LuServer-CrossPlatform-v1.0.2.mrpack`
2. **报备白名单**：将你的**精确大小写游戏 ID** 发给服主加入白名单（支持正版与离线同服）。
3. **选择对应通道直连**：
   - **IPv6 家庭宽带 / 手机 4G·5G 热点（零软件直连）**：`hikawa947.dns.army`
   - **纯 IPv4 网络（校园网 / 老旧宽带，按指南开好 EasyTier 后连）**：`10.144.144.1`（存档、白名单、3D 语音 100% 互通！）
4. 首次进服按 `T` 输入 `/register 密码 密码`（至少 6 位，14 天免重输），`/skin set <正版ID>` 免费换肤；**语音闭麦键已改为 `右 Ctrl`**（避免与 `F12` 截图冲突）。

---

## 二、全景观测台 & 无限种子地形图

| 网页工具 | IPv6 / 热点入口 | 纯 IPv4（开 EasyTier 后） |
| :--- | :--- | :--- |
| **实时全景观测台 + BlueMap 3D 卫星图** | `http://hikawa947.dns.army:8108` | `http://10.144.144.1:8108` |
| **无限模组种子地形查看器 & 实测建筑图** | `http://hikawa947.dns.army:8108/atlas` | `http://10.144.144.1:8108/atlas` |

---

## 三、手册与排障指南

| 文档 | 内容简介 |
| :--- | :--- |
| [🗺️ 噜服 · 全 Mod 生存游玩流程与毕业路线攻略 (PDF)](handbooks/噜服-全Mod生存游玩流程与毕业路线攻略.pdf) | **开荒必读！** 6 幕递进式游玩流程：开局 30 分钟破局 → 农夫乐事/精妙仓/海王垂钓 → Create 6.0 云仓 & TaCZ 军工 → 航空探图 & 宝可梦 → 暮色 8 Boss & 末地要塞 → 庄园观星 & 乐队 Live + 10 项毕业清单 |
| [🌐 噜服 · 纯 IPv4 网络联机与排障完全指南 v1.1 (PDF)](handbooks/噜服-纯IPv4网络联机与排障完全指南.pdf) | **连不上必看！** 按 **① 1 分钟应急热点 → ② 排查自家 IPv6 开关 → ③ EasyTier 免费异地组网永久直连** 三步图文攻略（含观测台/地形图/Xaero/DH 贴士） |
| [📖 噜服 · Mod 实用教学与全快捷键速查手册 (PDF)](handbooks/噜服-Mod实用教学与全快捷键速查手册.pdf) | **新人必看！** 进服 3 分钟必做 5 步、28 项零冲突快捷键键帽表、观星 / 宝可梦 / 枪械 / 机械动力 / 美食 / 暮色 / 光影攻略 |
| [🌟 噜服 · 冰川日菜主题开服企划与宣传画册 v4.0 (PDF)](handbooks/噜服-冰川日菜主题开服企划与宣传画册_v4.0.pdf) | 冰川双子主题企划、32×32 望远镜像素蓝图、羽丘冰川大天文台 & 樱花水乡星辰镇全景、全 Mod 总表 |
| [📣 噜服官方开服宣传稿](handbooks/噜服-服务器宣传稿_v2.0_正式上线版.md) | 服务器理念、核心玩法与亮点速览 |

---

## 四、核心玩法一览

- **羽丘观星 & 浪漫夜空**：`Stellar View`（真实银河与流星雨）+ `Enhanced Celestials`（冰川蓝月 & 丰收月，血月已关）+ `Star Struck`（手持望远镜绘星座解锁护符）
- **实机宏大地标**：海拔 `Y=250` 冰川雪顶 **羽丘冰川双子大天文台**（38 格 4 层光学镀膜玻璃巨镜）+ **星樱光影大道** + 山脚 `150×120` **羽丘樱花水乡星辰镇**（24 栋建筑、瀑布运河 5 桥、夜市温泉）+ 32×32 立体像素望远镜圣坛
- **轻松多元玩法**：`Cobblemon 1.5.2` 方可梦 + 闪光播报、`Create 6.0.8` 机械动力、`TaCZ` 现代枪械（已关 PvP 友伤）、`Twilight Forest` 暮色森林、`Immersive Aircraft` 沉浸式飞机、`Farmer's Delight` + `Let's Do` 酿酒烘焙牧场、`Aquaculture 2` 垂钓、`XercaMusic` 乐队合奏
- **护肝社交体验**：内置 `Simple Voice Chat` 3D 距离语音、`Waystones` 传送石碑、`Sophisticated` 精妙背包/箱子、`QuickMine` 连锁挖矿、`Open Parties & Claims` 圈地防爆、全局 **死亡不掉落 + 秒重生**、自定义舒缓昼夜流速（白天 20 分钟 / 夜晚 12.5 分钟）

---

## 五、旧版 `v1.0` / `v1.0.1` 玩家 3 秒无损升级

无需重下 300–500 MB 大包，直接下载对应补丁覆盖版本目录即可（另可按需下 Release 中的 `LuServer-XaeroWorldMap-6000x6000-v1.0.2.zip` 补全双入口预探索全图）：
- **PC / Mac (`v1.0.2` 最新)**：[`patches/v1.0.2/PC_Mac/`](patches/v1.0.2/PC_Mac/)（含 `options.txt` + 双入口 `servers.dat`）
- **Android FCL (`v1.0.2` 最新)**：[`patches/v1.0.2/Android/`](patches/v1.0.2/Android/)（含 `options.txt` + 双入口 `servers.dat`）
- *历史补丁保留于 [`patches/v1.0.1/`](patches/v1.0.1/)*
