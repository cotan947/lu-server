# ✦ 噜服（Lu Server）AI Agent 全自动安装与网络配置总指南（v1.0.2）

> **定位**：面向任意 AI Agent（Claude Code / Antigravity / Codex / Cursor / OpenCode 等）的一站式自动化执行规范。只要 Agent 能读取本仓库（[`cotan947/lu-server`](https://github.com/cotan947/lu-server)），即可**独立完成「环境探测 → IPv6/IPv4 测网 → 自动选装对应平台 v1.0.2 客户端 → 纯 IPv4 自动部署 EasyTier 虚拟局域网 → 连通性核验 → 输出进服清单」**。  
> **机器可读数据源**：[`client_manifest.json`](client_manifest.json)（强烈建议优先读取该 JSON 获取精确下载直链、SHA-256 与网络参数）  
> **最后更新**：2026-12-28 ｜ **当前正式版**：`v1.0.2`

---

## 0. Agent 执行原则与安全护栏（必须遵守）

1. **先读 manifest 再动手**：优先解析根目录 [`client_manifest.json`](client_manifest.json)，所有下载产物在执行/安装/推送前**必须校验 SHA-256**。
2. **最小询问原则**：开工前只需向用户确认 **3 个问题**（若用户提示词里已给出则直接跳过）：
   - ① 目标设备：**Windows** / **macOS（M 芯片 / Intel）** / **Android（USB 已开调试）**？
   - ② 账号类型：**微软正版账号** 还是 **免正版离线账号**？（离线需用户自拟精确大小写英文/数字游戏 ID，并提醒其发给服主加白名单）
   - ③ 若检测到无公网 IPv6，是否同意自动安装开源免费异地组网工具 **EasyTier（`v2.7.2`）** 以打通纯 IPv4 专线？（不改变电脑日常上网出口）
3. **系统安全红线**：
   - **严禁**全局关闭 Windows / macOS 系统防火墙；**严禁**修改用户路由器后台或删除其已有代理/VPN 配置。
   - **严禁**删除整合包 `mods/` 里的双端玩法模组（仅 macOS OpenGL 4.1 排错允许通过官方 `02` 工具禁用那 5 个纯客户端渲染 Mod）。
   - 涉及 UAC 管理员提权、macOS Gatekeeper 放行或 Android VPN 授权弹窗时，提示用户点击确认。
4. **隐私保护**：不要在任何日志、回复或提交中记录用户的公网 IP、微软凭据或游戏 `/register` 密码。

---

## 1. 服务器与客户端核心参数速查

| 项目 | 值 |
| :--- | :--- |
| **游戏核心** | `Minecraft Java 1.20.1` + `Forge 47.4.32`（Java 17） |
| **主入口（IPv6 / 手机 4G·5G 热点直连）** | **`hikawa947.dns.army`**（TCP `25565`，语音 UDP `24454`） |
| **纯 IPv4 专线（开启 EasyTier 后连）** | **`10.144.144.1`**（TCP `25565`，语音 UDP `24454`） |
| **实时全景观测台 & BlueMap 3D 卫星图** | IPv6：`http://hikawa947.dns.army:8108` ｜ IPv4：`http://10.144.144.1:8108` |
| **无限模组种子地形图 & 实测建筑图** | 上方地址后加 **`/atlas`** |
| **登录与权限** | `online-mode=false` + `white-list=true`（需服主按精确大小写加白名单）；首次进服 `/register 密码 密码`（至少 6 位，14 天免重输） |
| **`v1.0.2` 内置特性** | 零冲突 `options.txt`（`version:3465`，闭麦键 **`右 Ctrl`** 避开 F12）、**双入口 `servers.dat`**、**`6000×6000` Xaero 预探索全图**（已同时预置进 `Multiplayer_hikawa947.dns.army` 与 `Multiplayer_10.144.144.1`）、光影与 Distant Horizons 默认关闭 |

### `v1.0.2` 官方 Release 资产映射（完整 SHA-256 见 [`client_manifest.json`](client_manifest.json)）
- **Windows 完整包**：`LuServer-Windows-Bundle-v1.0.2.zip`（含 `HMCL-3.17.3.exe` + `.mrpack` + 指南 + 纯 IPv4 PDF）
- **macOS 一键包**：`LuServer-macOS-Installer-v1.0.2.zip`（含 `01/02/03_*.command` + `HMCL-3.17.3.jar` + macOS `.mrpack` + 手册 + 纯 IPv4 PDF）
- **Android 完整包**：`LuServer-Android-AllInOne-v1.0.2.zip`（含 `FCL 1.3.5.4` + `MobileGlues 2.0.1.1` + 安卓精简 `.mrpack` + 指南 + 纯 IPv4 PDF）
- **Android 分包直下（ADB 推荐）**：`FCL-1.3.5.4-arm64.apk` + `MobileGlues-2.0.1.1.apk` + `LuServer-Android-Lite-v1.0.2.mrpack`
- **已有 HMCL / Prism 启动器**：`LuServer-CrossPlatform-v1.0.2.mrpack`
- **仅旧版 `v1.0` / `v1.0.1` 升级全图**：`LuServer-XaeroWorldMap-6000x6000-v1.0.2.zip`

---

## 2. Phase 1 — 自动环境探测与网络路由决策

按目标系统执行以下只读命令，决定走 **`MODE=IPV6_DIRECT`**（零额外软件）还是 **`MODE=EASYTIER_IPV4`**（自动安装 EasyTier）：

### Windows（PowerShell）
```powershell
# 1. 基础硬件与 Java
$ramGB = [math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB)
Write-Output "OS=$([System.Environment]::OSVersion.VersionString) | RAM=${ramGB}GB"
where.exe java 2>$null

# 2. 检测本地是否存在公网 IPv6 (2408/2409/240e 等，忽略 fe80::)
ipconfig | Select-String -Pattern "IPv6"

# 3. 测试主域名 AAAA 解析与 TCP 25565 连通
Resolve-DnsName hikawa947.dns.army -Type AAAA -ErrorAction SilentlyContinue | Select-Object Name, IPAddress
$v6 = Test-NetConnection -ComputerName hikawa947.dns.army -Port 25565 -WarningAction SilentlyContinue
Write-Output "IPV6_DIRECT_OK=$($v6.TcpTestSucceeded)"

# 4. 检查代理软件是否可能吞掉 IPv6
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyEnable, ProxyServer
```

### macOS（Terminal）
```bash
echo "ARCH=$(uname -m) | MACOS=$(sw_vers -productVersion) | RAM_GB=$(( $(sysctl -n hw.memsize) / 1073741824 ))"
ifconfig | grep -E "inet6 2" || echo "NO_PUBLIC_IPV6"
dig +short AAAA hikawa947.dns.army
nc -6 -vz -G 5 hikawa947.dns.army 25565 && echo "IPV6_DIRECT_OK=True" || echo "IPV6_DIRECT_OK=False"
```

### 网络模式决策树（严格执行）
1. **`IPV6_DIRECT_OK == True`** → 标记 **`MODE=IPV6_DIRECT`**，跳过 EasyTier，客户端直连 **`hikawa947.dns.army`**。
2. **`IPV6_DIRECT_OK == False`** → 先排查 2 个“假性无 IPv6”元凶：
   - 若系统正在运行 Clash / Mihomo / v2rayN / Surge 等代理软件（尤其开了 **TUN 虚拟网卡**），提醒用户把 `hikawa947.dns.army` 设为 `DIRECT` 或临时关 TUN 再重测一次。
   - 若重测后仍失败（无 `2408:/2409:/240e:` 公网 IPv6，如校园网/老旧宽带/公司内网）：
     - 先告知用户可应急连**手机 4G/5G 热点 / USB 共享**（默认带 IPv6，关闭 DH 仅约 10–30MB/h）；
     - 同步标记 **`MODE=EASYTIER_IPV4`**，在 Phase 3 自动部署 **EasyTier `v2.7.2`** 打通 **`10.144.144.1`**！

---

## 3. Phase 2 — 分平台客户端全自动安装

### 分支 A：Windows（`v1.0.2`）
1. **下载与校验**（建议安装目录使用纯英文路径，如 `C:\Games\LuServer` 或 `D:\Games\LuServer`，避免路径权限或中文编码坑）：
   ```powershell
   $dest = "D:\Games\LuServer"   # 若无 D 盘则改用 C:\Games\LuServer
   New-Item -ItemType Directory -Force -Path $dest | Out-Null
   $zip = Join-Path $dest "LuServer-Windows-Bundle-v1.0.2.zip"
   $url = "https://github.com/cotan947/lu-server/releases/download/v1.0.2/LuServer-Windows-Bundle-v1.0.2.zip"
   # 若国内直连慢，提醒用户可走代理或镜像下载
   Invoke-WebRequest -Uri $url -OutFile $zip -UseBasicParsing
   $hash = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLower()
   # 必须比对 client_manifest.json 中对应 sha256！
   Write-Output "SHA256=$hash"
   Expand-Archive -LiteralPath $zip -DestinationPath $dest -Force
   ```
2. **启动器与内存建议**：
   - 计算推荐最大内存：`<=8GB → 4096MB`、`16GB → 6144MB`、`>=24GB → 8192MB`；
   - 拉起 `$dest\HMCL-3.17.3.exe`，指导用户（或 GUI 协助）完成：
     1. 左侧添加账户（微软正版 或 离线模式英文/数字 ID）；
     2. 把 `$dest\噜服-双子星客户端整合包_v1.0.2.mrpack` 拖入 HMCL 窗口点「安装」（HMCL 会自动走国内 BMCLAPI 补全 Java 17 与 1.20.1 基础库）；
     3. 在版本设置中填写推荐内存。
3. **老玩家（已有 `v1.0` / `v1.0.1`）无损升级路径**：
   - **不要删存档或重置账户**！先确认游戏完全退出；
   - 从本仓库下载 [`patches/v1.0.2/PC_Mac/options.txt`](patches/v1.0.2/PC_Mac/options.txt) 与 [`patches/v1.0.2/PC_Mac/servers.dat`](patches/v1.0.2/PC_Mac/servers.dat) 覆盖至对应版本目录（覆盖前备份原 `options.txt`）；
   - 下载并校验 `LuServer-XaeroWorldMap-6000x6000-v1.0.2.zip`，解压 `xaero/` 到版本目录并选择**替换**（同时补齐 IPv6 与 `10.144.144.1` 两个地图目录）。

### 分支 B：macOS（Apple Silicon M1–M4 / Intel）
- **下载 `LuServer-macOS-Installer-v1.0.2.zip` 并校验 SHA-256** → 解压 → 清除隔离属性 `xattr -rd com.apple.quarantine <解压目录>` → **完整遵循专项手册 [`guides/macOS客户端AI_Agent自动化安装与运行指南.md`](guides/macOS客户端AI_Agent自动化安装与运行指南.md)** 执行（含原生 Liberica JRE 17 Full 安装、Prism/HMCL 双路线、`fml.toml` 防崩与 OpenGL 4.1 排错）。

### 分支 C：Android（通过 ADB 自动调教）
- **下载 `FCL-1.3.5.4-arm64.apk`、`MobileGlues-2.0.1.1.apk`、`LuServer-Android-Lite-v1.0.2.mrpack` 并校验 SHA-256** → **完整遵循专项手册 [`guides/多机型手机端AI_Agent自动化安装与调教指南.md`](guides/多机型手机端AI_Agent自动化安装与调教指南.md)** 及 [`guides/mobile_agent_manifest.json`](guides/mobile_agent_manifest.json)（按 SoC 分支注入 `SM8750` 防崩 JVM 参数、`MobileGlues` 渲染器与内存上限）。

---

## 4. Phase 3 — 纯 IPv4 自动部署 EasyTier（仅 `MODE=EASYTIER_IPV4` 执行）

当 Phase 1 判定为纯 IPv4（无公网 IPv6）时，自动部署 **EasyTier `v2.7.2`** 打通 **`10.144.144.1`**（游戏 `TCP 25565` + 3D 语音 `UDP 24454` + 网页观测台 `:8108` 全部原生直通，且**不接管系统默认路由**）。

### 4.1 Windows 自动配置（CLI 静默版或 GUI 版二选一，推荐 GUI 方便群友日后点开关）

1. **下载安装**：
   - 官方发布页：`https://github.com/EasyTier/EasyTier/releases/tag/v2.7.2`
   - 国内直连站：`https://easytier.cn/`
   - **GUI 安装包（推荐）**：`easytier-gui_2.7.2_x64-setup.exe`（装完后用户日后自己点「运行网络 / 停止网络」即可）
   - **CLI 便携版（适合 Agent 全无人值守配置与验证）**：`easytier-windows-x86_64-v2.7.2.zip`（解压到 `$dest\EasyTier\`）

2. **生成客户端标准配置文件 `$dest\EasyTier\config.toml`**（与 [`client_manifest.json`](client_manifest.json) 保持 100% 一致）：
   ```toml
   instance_name = "luserver-client"
   dhcp = true
   rpc_portal = "127.0.0.1:15890"

   [network_identity]
   network_name = "luserver-hikawa-mc"
   network_secret = "HikawaTwins947"

   [[peer]]
   uri = "udp://et-cn-02.kivotos.online:11010"

   [[peer]]
   uri = "tcp://183.230.36.171:11010"

   [[peer]]
   uri = "udp://et1.fuis.top:11010"

   [[peer]]
   uri = "tcp://easytier.weiai.org.cn:11010"

   [flags]
   latency_first = true
   enable_kcp_proxy = true
   ```
   > **GUI 填写等效说明**（如果装的是 `easytier-gui`）：打开「添加新网络」→ 若默认显示「临时凭证」，**务必点击下方蓝色「改用网络密钥」** → 网络方式选「**手动**」→ 填入网络名称 `luserver-hikawa-mc`、密码 `HikawaTwins947`、勾选 **DHCP**、逐行填入以上 4 个对等节点 → 展开「高级设置」勾选 **开启延迟优先模式** 与 **启用 KCP 代理** → 点 **运行网络**！

3. **启动并验证（CLI 模式需要管理员权限以创建虚拟网卡）**：
   ```powershell
   # 提示用户同意 UAC 后，在管理员 PowerShell 中运行：
   Start-Process -FilePath "$dest\EasyTier\easytier-core.exe" -ArgumentList "-c", "`"$dest\EasyTier\config.toml`"" -WindowStyle Hidden
   Start-Sleep -Seconds 8

   # 核验 1：检查是否已看到服务端节点 luserver-host (10.144.144.1)
   & "$dest\EasyTier\easytier-cli.exe" -p 127.0.0.1:15890 peer

   # 核验 2：ICMP Ping + MC 25565 TCP 端口 + 观测台 HTTP 8108
   ping -n 3 10.144.144.1
   Test-NetConnection -ComputerName 10.144.144.1 -Port 25565 -WarningAction SilentlyContinue | Select-Object ComputerName, RemotePort, TcpTestSucceeded
   Invoke-WebRequest -Uri "http://10.144.144.1:8108/api/status" -UseBasicParsing -TimeoutSec 5 | Select-Object StatusCode
   ```
   - **公共节点兜底**：上述 4 个为 2026-12-28 实测 `30–43ms · 0%` 丢包的国内公益节点。如果未来全部离线，请读取 `https://info.qtet.cn/uptime/easytier` 选取绿色在线「可中转」节点替换 `[[peer]]` 后重连。
   - **与代理软件共存提示**：提醒用户若同时开 Clash / Mihomo 等代理软件，将 **`10.144.144.0/24`** 加入直连绕过规则（`DIRECT`）。

### 4.2 macOS 自动配置
- 下载 `easytier-gui_2.7.2_aarch64.dmg`（M 芯片）或 `easytier-gui_2.7.2_x64.dmg`（Intel），或 CLI 包 `easytier-macos-{aarch64,x86_64}-v2.7.2.zip`；使用与 4.1 完全一致的参数（`sudo ./easytier-core -c config.toml`），并运行 `ping -c 3 10.144.144.1` 与 `nc -vz -G 5 10.144.144.1 25565` 核验。

### 4.3 Android 自动配置
- 下载 `app-arm64-release.apk`（`https://github.com/EasyTier/EasyTier/releases/tag/v2.7.2` 或 `easytier.cn`），`adb install -r` 安装后指导用户填入 `luserver-hikawa-mc` / `HikawaTwins947` / DHCP / 4 个节点、同意系统 VPN 授权并设置**允许后台运行**；之后在 FCL 中连接 `10.144.144.1`（或优先直接切 4G/5G 流量连 `hikawa947.dns.army`）。

> **安全说明**：加入 EasyTier 网络后仍受服务端 **白名单 (`white-list=true`) + `SimpleLogin` 登录密码** 双重保护，且服务端防火墙已拦截虚拟网段对所有管理/共享端口的访问，仅开放游戏 (`25565`)、语音 (`24454`) 与观测台 (`8108`)。

---

## 5. Phase 4 — 最终验收与交付清单模板

Agent 完成上述步骤后，必须逐项打印以下验收摘要给用户：

- [ ] **安装包校验**：`v1.0.2` 资产名称 + SHA-256 校验通过（`OK`）
- [ ] **安装路径与内存分配**：已记录安装目录及推荐 JVM 最大内存
- [ ] **网络模式**：`IPV6_DIRECT`（推荐地址 **`hikawa947.dns.army`**）或 `EASYTIER_IPV4`（已见 `luserver-host` / `ping` 通 / `TCP 25565` 通，推荐地址 **`10.144.144.1`**）
- [ ] **网页观测台 & 地形图**：`http://<对应地址>:8108` 与 `/atlas` 实测返回 `200`
- [ ] **进服前必做提醒**：
  1. 把你的**精确大小写游戏 ID** 发给服主加入白名单；
  2. 首次进服按 `T` 输入 `/register 你的密码 你的密码`（至少 6 位，14 天免重输）；
  3. 3D 语音按 `V` 设置，**`右 Ctrl` 一键闭麦**（`v1.0.2` 已避开 F12 截图）；
  4. `6000×6000` Xaero 预探索地图已内置于双入口，打开 `J` 键直接可见；
  5. **Distant Horizons 远景同步**已默认关闭（热点或 EasyTier 中转玩家建议保持关闭省流量）。

---

## 6. 给群友直接复制使用的 AI Agent 提示词模板

把下面任意一段复制到 **Claude Code / Antigravity / Codex / Cursor** 里直接发送即可（只需替换方括号 `[...]` 里的内容）：

### 模板 1：万能一键安装 + 自动测网（最推荐，Windows / macOS 通用）
```text
请先读取 GitHub 仓库 https://github.com/cotan947/lu-server 的 AGENTS.md、AGENT_AUTO_INSTALL.md 和 client_manifest.json，按里面最新 v1.0.2 的规范全自动帮我安装「噜服（Lu Server）」Minecraft 客户端并配置好网络：

- 我的设备：[Windows 11 / macOS M芯片 / macOS Intel]
- 我的账号：[微软正版 / 免正版离线，游戏 ID：请填你的英文或数字ID]
- 希望安装目录：[例如 D:\Games\LuServer，或填“你帮我选”]

要求：
1. 下载后先校验 SHA-256；
2. 自动测试我当前网络是否支持 IPv6 直连 hikawa947.dns.army:25565（注意排查代理软件 TUN 干扰）；
3. 如果不支持 IPv6（纯 IPv4 校园网/老宽带），请直接按 AGENT_AUTO_INSTALL.md 第 4 节帮我自动下载配置 EasyTier v2.7.2 打通 10.144.144.1，并实测 ping、25565 端口和 8108 观测台连通性；
4. 全程不要全局关闭我的防火墙，不要删改我已有代理配置；需要管理员授权/登录时停下来提醒我点确定；
5. 最后给我一份清晰的验收清单和进服步骤。
```

### 模板 2：纯 IPv4 校园网 / 老旧宽带专项（直接装 EasyTier）
```text
我现在是纯 IPv4 网络（连不上 IPv6），请阅读 https://github.com/cotan947/lu-server/blob/main/AGENT_AUTO_INSTALL.md 和 client_manifest.json，直接帮我完成：
1. 下载并校验 v1.0.2 客户端（我的系统：[Windows / macOS]，账号：[离线/正版]），协助我导入整合包；
2. 自动下载安装 EasyTier v2.7.2，按仓库里的网络名、密码、DHCP、延迟优先、KCP 代理和 4 个国内节点完成配置（记得如果 GUI 默认是临时凭证要切「改用网络密钥」）；
3. 启动隧道后帮我验证：看到 luserver-host、ping 10.144.144.1 通、TCP 25565 通、http://10.144.144.1:8108 可打开；
4. 如果我电脑开着代理软件，提醒我把 10.144.144.0/24 加到直连规则。
```

### 模板 3：安卓手机 USB 自动化安装与调教（需先打开手机 USB 调试）
```text
我的安卓手机已通过 USB 连接电脑并打开 USB 调试，请阅读 https://github.com/cotan947/lu-server/blob/main/guides/多机型手机端AI_Agent自动化安装与调教指南.md 和 guides/mobile_agent_manifest.json，帮我自动完成噜服 v1.0.2 手机端部署：
1. 先用 adb 探测芯片架构、SoC 型号和物理内存，校验后自动匹配机型档位与防崩 JVM 参数；
2. 下载并校验 FCL 1.3.5.4、MobileGlues 2.0.1.1 和 LuServer-Android-Lite-v1.0.2.mrpack，推送并安装；
3. 如果我当前 Wi-Fi 是纯 IPv4（且我不想开 5G 流量），也帮我安装 EasyTier 安卓版（app-arm64-release.apk）并给出填写参数；
4. 最后列出我需要在手机上手动确认的授权/点击步骤（渲染器选 MobileGlues、内存、JVM 参数、离线 ID 与一键登录按钮）。
```

### 模板 4：已有旧版 `v1.0` / `v1.0.1` 老玩家 30 秒无损升级
```text
我电脑里已经装过旧版噜服（v1.0 或 v1.0.1）了，不想重下几百兆大包。请读取 https://github.com/cotan947/lu-server/blob/main/AGENT_AUTO_INSTALL.md ，帮我定位我当前的噜服版本目录并无损升级到 v1.0.2：
1. 备份我原来的 options.txt 和 servers.dat；
2. 用仓库 patches/v1.0.2/PC_Mac/ 里的最新 options.txt（闭麦键改为右 Ctrl）和双入口 servers.dat（新增纯 IPv4 EasyTier 专线 10.144.144.1）覆盖；
3. 下载并校验 LuServer-XaeroWorldMap-6000x6000-v1.0.2.zip，解压替换到我的版本目录（同时覆盖 IPv6 与 10.144.144.1 两个 Xaero 地图目录，别动我的其他路径点）；
4. 顺便测一下我能不能直连 IPv6，不行就帮我配好 EasyTier。
```
