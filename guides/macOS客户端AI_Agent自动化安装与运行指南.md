# 噜服（Lu Server）macOS 客户端 AI Agent 自动化安装与运行指南

> **受众**：运行在 macOS（Apple Silicon M1/M2/M3/M4 或 Intel）上的 AI Agent  
> **目标**：完成 **噜服（Lu Server）** `Minecraft Java 1.20.1 + Forge 47.4.32` 60-Mod 客户端的自动安装、macOS 专属防崩补丁、IPv6 连通性验证与顺利进服  
> **最后更新**：2026-12-28 ｜ **适用分发包**：`LuServer-macOS-Installer-v1.0.2.zip` 或 `LuServer-CrossPlatform-v1.0.2.mrpack`（已内置双入口 `servers.dat`、`右 Ctrl` 闭麦键与 `6000×6000` Xaero 预探索全图）

---

## 0. 执行前置信息（Agent 速查卡）

开始执行前，向用户确认或从本地目录获取以下 3 项输入：

| 输入项 | 说明 |
| :--- | :--- |
| **整合包路径** | 用户下载的 `噜服-群友一键进服包_v1.0.1.zip`（303.27 MB）或单独的 `噜服-双子星客户端整合包_v1.0.1.mrpack`（291.72 MB） |
| **账号类型** | **微软正版账号**（推荐走 **Prism Launcher**）或 **免正版离线账号**（必须走 **HMCL macOS 版**） |
| **游戏 ID** | 英文/数字 ID（区分大小写），需提前告知服主加入白名单（离线服按精确大小写生成 v3 UUID） |

### 服务器核心连接参数
- **游戏版本**：`Minecraft 1.20.1` + `Forge 47.4.32`
- **主入口（IPv6 / 手机热点直连）**：`hikawa947.dns.army`（TCP `25565`，UDP 语音 `24454`）
- **纯 IPv4 备用专线（开启 EasyTier 后连）**：`10.144.144.1`（TCP `25565`，UDP 语音 `24454`，详见根目录 [`AGENT_AUTO_INSTALL.md`](../AGENT_AUTO_INSTALL.md)）
- **实时网页观测台 / 3D 卫星图 / 无限种子地形图**：`http://hikawa947.dns.army:8108`（或 `http://10.144.144.1:8108`），加 `/atlas` 查看地形图
- **验证模式**：`online-mode=false` + `white-list=true` + `Simple Login`（首次进服输入 `/register 密码 密码`，后续 `/login 密码`，14 天同 IP 免重输）
- **安全与体验预设**：已全局开启 `keepInventory`（死亡不掉落）、`doImmediateRespawn`（秒重生），`v1.0.2` `.mrpack` 内已预置 **全键位零冲突 `options.txt`（闭麦键为 `右 Ctrl`）**、**双入口 `servers.dat`**、**`6000×6000` Xaero 预探索全图**，默认关闭光影与 DH（防止低配/macOS 启动卡死）

> **关键认知（勿踩坑）**：压缩包 `噜服-群友一键进服包_v1.0.1.zip` 里的 `HMCL-3.17.3.exe` 仅限 Windows 使用，**macOS 直接忽略该 `.exe`**，只提取并使用里面的 **`噜服-双子星客户端整合包_v1.0.1.mrpack`**（100% 跨平台 Modrinth 格式）。

---

## 1. 自动化执行流水线（按顺序执行，逐项验收）

### Step 1：探测本机环境与 IPv6 连通性

在 macOS 终端运行以下命令，一次性确认芯片架构、内存容量、Java 现状及 IPv6 直连状态：

```bash
echo "ARCH=$(uname -m)"
echo "MACOS=$(sw_vers -productVersion)"
echo "RAM_GB=$(( $(sysctl -n hw.memsize) / 1073741824 ))"
/usr/libexec/java_home -V 2>&1 || true
echo "=== IPv6 DNS ==="
dig +short AAAA hikawa947.dns.army
echo "=== IPv6 TCP 25565 ==="
nc -6 -vz -G 5 hikawa947.dns.army 25565
```

**完成标准（Step 1）**：
1. 记录 `ARCH`（`arm64` 为 Apple Silicon M1–M4，`x86_64` 为 Intel）与 `RAM_GB`。
2. `dig +short AAAA hikawa947.dns.army` 返回有效 IPv6 地址且 `nc -6` 返回 `succeeded!`。
   - **若 `nc -6` 失败或无 IPv6**：先检查是否开启了代理软件（Clash / Surge / Shadowrocket / Quantumult X），将 `hikawa947.dns.army` 加入 `DIRECT` 直连规则或临时关闭系统代理/TUN 后重试；若校园网/公司 Wi-Fi 本身无 IPv6，可临时切手机 5G 热点，或**直接按根目录 [`AGENT_AUTO_INSTALL.md`](../AGENT_AUTO_INSTALL.md) §4 部署 EasyTier macOS 客户端并改连 `10.144.144.1`**！

---

### Step 2：安装架构匹配的 Java 17 与启动器

根据用户的**账号类型**选择唯一主路径（不要同时安装两个启动器造成目录混乱）：

#### 分支 A：用户无正版 / 需要离线登录 → **HMCL（首选通用方案，同时支持正版与离线）**

1. **安装内置 JavaFX 的 Java 17**（标准 Temurin JDK 17 不含 JavaFX，直接跑 `HMCL.jar` 会报错；必须装 **Liberica JDK 17 Full** 或 **Azul Zulu 17 FX**）：
   ```bash
   # 使用 Homebrew 安装架构原生的 Liberica JDK 17 Full（自带 JavaFX，M 芯片原生 arm64）
   brew install --cask liberica-jdk17-full
   ```
   *(若无 Homebrew，可前往 BellSoft 官网下载 `Liberica JDK 17 Full` macOS `arm64`/`x64` `.dmg`，或前往 `https://hmcl.net/` 直接下载原生 `HMCL.app` 打包版。)*
2. **获取跨平台 HMCL 启动器**：
   ```bash
   mkdir -p ~/Games/LuServer
   # 从 GitHub Releases 获取最新稳定版 HMCL.jar（或直接访问 https://hmcl.net/download/ 下载）
   curl -fL "https://api.github.com/repos/HMCL-dev/HMCL/releases/latest" \
     | python3 -c "import sys,json; assets=json.load(sys.stdin)['assets']; print([a['browser_download_url'] for a in assets if a['name'].endswith('.jar')][0])" \
     | xargs -I{} curl -fL -o ~/Games/LuServer/HMCL.jar "{}"
   ```
3. **验证 Java 17 路径并创建双击启动脚本**：
   ```bash
   JAVA17_HOME=$(/usr/libexec/java_home -v 17)
   echo "JAVA17_HOME=$JAVA17_HOME"
   "$JAVA17_HOME/bin/java" -version
   cat > ~/Games/LuServer/启动噜服HMCL.command <<EOF
   #!/bin/zsh
   cd "\$(dirname "\$0")"
   exec "$JAVA17_HOME/bin/java" -jar "\$(pwd)/HMCL.jar"
   EOF
   chmod +x ~/Games/LuServer/启动噜服HMCL.command
   ```

#### 分支 B：用户拥有微软正版账号 → **Prism Launcher（macOS 原生体验最佳）**

1. **安装原生 Java 17 + Prism Launcher**：
   ```bash
   brew install --cask temurin@17 prismlauncher
   # 若系统提示“已损坏/无法验证开发者”，清除隔离属性
   xattr -rd com.apple.quarantine "/Applications/Prism Launcher.app" 2>/dev/null || true
   ```
2. **验证 Java 17 路径**：
   ```bash
   /usr/libexec/java_home -v 17
   ```
   *(Prism Launcher 为标准 macOS `.app` 包，原生支持 Apple Silicon ARM64 LWJGL 库、Retina 高分屏及系统麦克风权限弹窗。)*

**完成标准（Step 2）**：
- `/usr/libexec/java_home -v 17` 正常输出路径且 `java -version` 为 `17.x`，架构与 `uname -m` 一致（Apple Silicon 切勿混用 x86_64 Java 跑 Rosetta，帧率会减半）。
- 启动器（`HMCL.jar` 或 `Prism Launcher.app`）已就绪且可正常打开界面。

---

### Step 3：提取 `.mrpack` 并导入启动器

1. **从分发压缩包中提取跨平台整合包**（若用户直接提供 `.mrpack` 则跳过解压）：
   ```bash
   mkdir -p ~/Games/LuServer/pack
   unzip -o "/path/to/噜服-群友一键进服包_v1.0.1.zip" "*.mrpack" -d ~/Games/LuServer/pack/
   ls -lh ~/Games/LuServer/pack/
   ```
   确认存在 `噜服-双子星客户端整合包_v1.0.1.mrpack`（约 `291.7 MB`）。
2. **导入整合包**：
   - **HMCL**：打开 HMCL → 左侧「版本列表」→「安装整合包」→「导入本地整合包文件」→ 选中 `噜服-双子星客户端整合包_v1.0.1.mrpack` → 点击安装（若国内下载原版资源缓慢，先在 HMCL「设置 → 下载」将下载源切为 **BMCLAPI**）。
   - **Prism Launcher**：打开 Prism Launcher →「添加实例（Add Instance）」→ 左侧「导入（Import）」→ 选择 `噜服-双子星客户端整合包_v1.0.1.mrpack` → 确认导入（自动下载 Minecraft `1.20.1` + Forge `47.4.32` + macOS 原生 LWJGL 库）。

**完成标准（Step 3）**：
- 实例目录的 `mods/` 中包含 **60 个 `.jar`** 文件；
- `options.txt`、`config/DistantHorizons.toml`、`config/oculus.properties`、`shaderpacks/` 均已落地。

---

### Step 4：应用 macOS 强制防崩与网络配置（关键步骤，必做！）

在**首次启动游戏前**，必须对实例目录（记作 `$INSTANCE_DIR`，例如 Prism 为 `~/Library/Application Support/PrismLauncher/instances/<实例名>/.minecraft`，HMCL 版本隔离目录为 `~/Games/LuServer/.minecraft/versions/<实例名>`）执行以下 3 项配置：

#### 4.1 禁用 Forge 早期加载窗口（必做！防 Apple Silicon 启动秒退/黑屏）

Forge 1.20.1 的自定义早期窗口（Early Loading Window）在 macOS Cocoa 渲染管线下极易触发 `NSInternalInconsistencyException` 或白屏卡死。直接写入或修改 `$INSTANCE_DIR/config/fml.toml`：

```bash
mkdir -p "$INSTANCE_DIR/config"
python3 - "$INSTANCE_DIR/config/fml.toml" <<'PY'
import pathlib, re, sys
p = pathlib.Path(sys.argv[1])
if p.exists():
    txt = p.read_text(encoding="utf-8")
    if re.search(r"(?m)^\s*earlyWindowControl\s*=", txt):
        txt = re.sub(r"(?m)^\s*earlyWindowControl\s*=\s*\w+", "earlyWindowControl = false", txt)
    else:
        txt += "\nearlyWindowControl = false\n"
else:
    txt = "earlyWindowControl = false\n"
p.write_text(txt, encoding="utf-8")
print("Patched:", p)
PY
```

#### 4.2 禁用 Distant Horizons 模组（Apple Silicon 必做！防进服瞬间 `GLEngine` SIGSEGV 闪退）

实机验证发现，`DistantHorizons 2.3.6-b` 的 `LodRenderer.drawLods()` 在 Apple Silicon macOS 的 OpenGL 4.1 转换层会触发 `gldCopyBufferSubData: NEEDS IMPLEMENTATION` 并直接导致 `GLEngine (gleRunVertexSubmitImmediate)` 段错误（`SIGSEGV`）闪退——表现为你能进主菜单甚至连上服务器，但在进入世界渲染第一帧时瞬间崩溃。该模组为 **100% 纯客户端模组**，在 Mac 上直接禁用即可完美解决，完全不影响联机：

```bash
DH_JAR="$INSTANCE_DIR/mods/DistantHorizons-2.3.6-b-1.20.1-fabric-forge.jar"
[ -f "$DH_JAR" ] && mv "$DH_JAR" "${DH_JAR}.disabled" && echo "Disabled DistantHorizons for macOS"
```

#### 4.3 配置内存与强制 IPv6 优先 JVM 参数

按本机物理内存（统一内存）配置启动器实例的 **最大堆内存（`-Xmx`）**：

| Mac 统一内存 | 推荐最小/最大内存 | 备注 |
| :--- | :--- | :--- |
| **8 GB** | `2048M` ~ `4096M` | **务必保持光影与 Distant Horizons 关闭**，关闭浏览器等高内存应用 |
| **16 GB** | `4096M` ~ `6144M` | 流畅主力档，视距可调 `10–12` |
| **24 GB 及以上** | `4096M` ~ `8192M` | 最高不超过 `8192M`（过高反而增加 G1GC 停顿） |

在启动器实例的 **JVM 参数（Java Arguments）** 中填入（**必须包含前两个 IPv6 参数**，否则 macOS 上 Java 常默认锁定 IPv4 导致无法解析 `hikawa947.dns.army` 的 AAAA 记录）：

```text
-Djava.net.preferIPv4Stack=false -Djava.net.preferIPv6Addresses=true -XX:+UseG1GC -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M
```

> **提示**：Prism Launcher 与 HMCL 会自动为 macOS 附加 `-XstartOnFirstThread`，**不要重复手填**。

#### 4.4 确认账号与服务器地址

1. 在启动器中添加用户的账号（正版微软登录 或 HMCL 离线模式输入已报备白名单的精确 ID）。
2. 启动游戏后进入「多人游戏 → 添加服务器」：
   - **服务器名称**：`噜服 Lu Server`
   - **服务器地址**：`hikawa947.dns.army`
   *(也可在启动前通过脚本检查 `servers.dat`，如未自动预置则手动添加上述地址。)*

**完成标准（Step 4）**：
- `$INSTANCE_DIR/config/fml.toml` 中存在 `earlyWindowControl = false`；
- 实例 Java 明确指向 Java 17（架构与本机一致），JVM 参数已写入 `-Djava.net.preferIPv4Stack=false -Djava.net.preferIPv6Addresses=true`。

---

### Step 5：首次启动、日志核验与进服验证

启动游戏实例，监控 `$INSTANCE_DIR/logs/latest.log`：

```bash
tail -n 80 "$INSTANCE_DIR/logs/latest.log"
```

**完成标准（Step 5）**：
1. 游戏顺利进入主菜单，左下角显示 `Minecraft 1.20.1 / Forge 47.4.32` 且无红色崩溃弹窗。
2. 进入「多人游戏」，`hikawa947.dns.army` 正常显示薄荷青像素望远镜图标与绿色延迟条。
3. 双击进服后：
   - 首次进服按 `T` 打开聊天框输入 `/register 你的密码 你的密码`；
   - 以后进服输入 `/login 你的密码`；
   - 若提示不在白名单，请用户将**精确大小写 ID** 发给服主（`cotan947`）添加。

---

## 2. macOS 专属故障诊断与 OpenGL 4.1 降级手册（按症状速查）

macOS 的核心特殊限制是 **OpenGL 硬封顶 4.1 Core Profile**（不支持 OpenGL 4.3+ Compute Shader / SSBO）。当遇到图形或权限问题时，直接对照下表精准处置：

| 症状 / 日志关键字 | 根本原因 | 确定性修复方案 |
| :--- | :--- | :--- |
| 启动黑屏 / 卡在 Forge 红色进度条前 / `NSInternalInconsistencyException` | 未关闭 Forge 早期加载窗口 | 确认 `$INSTANCE_DIR/config/fml.toml` 已设 `earlyWindowControl = false`（见 Step 4.1） |
| 进服渲染第一帧瞬间闪退 / `hs_err_pid*.log` 含 `GLEngine`、`gleRunVertexSubmitImmediate`、`gldCopyBufferSubData`、`distanthorizons` | Apple Silicon macOS 的 `GLEngine` 不支持 `DistantHorizons 2.3.6-b` 的缓冲区拷贝调用 | 执行 Step 4.2 禁用 `mods/DistantHorizons-2.3.6-b-1.20.1-fabric-forge.jar`（改后缀 `.jar.disabled` 或删除），重启即稳进服！ |
| 崩溃含 `oculus`、`colorwheel`、`GL_INVALID_ENUM`、`GL_INVALID_OPERATION`、`ImmediatelyFast` | macOS OpenGL 4.1 驱动不兼容部分纯客户端渲染模组 | **安全禁用其余纯客户端渲染模组**（改后缀为 `.jar.disabled`，**100% 不影响连接服务器**）：<br>1. `ImmediatelyFast-Forge-1.5.6+1.20.4.jar`<br>2. `oculus-mc1.20.1-1.8.0.jar`<br>3. `colorwheel-forge-1.3.3+mc1.20.1.jar`<br>4. `colorwheel_patcher-forge-1.0.5+mc1.20.1.jar` |
| 报错 `Error: JavaFX runtime components are missing`（HMCL 启动失败） | 使用了不含 JavaFX 的标准 Temurin/Oracle JDK 运行 `HMCL.jar` | 改用 `brew install --cask liberica-jdk17-full`（或 Zulu 17 FX）启动 `HMCL.jar`，或从 `https://hmcl.net/` 下载原生 `.app` |
| macOS 弹窗「"xxx.app" 已损坏，无法打开」 | Gatekeeper 隔离标记（`com.apple.quarantine`） | 运行 `xattr -rd com.apple.quarantine "/Applications/启动器名.app"` |
| `UnknownHostException` / `Network is unreachable` / 一直显示无法连接 | ① JVM 未启用 IPv6 栈；② 代理软件（Clash/Surge）劫持了 AAAA DNS；③ 当前 Wi-Fi 无公网 IPv6 | ① 确认 JVM 含 `-Djava.net.preferIPv4Stack=false -Djava.net.preferIPv6Addresses=true`；<br>② 代理软件将 `hikawa947.dns.army` 设为 `DIRECT`；<br>③ 终端跑 `nc -6 -vz -G 5 hikawa947.dns.army 25565` 验证网络，无 IPv6 时切手机 5G 热点 |
| 进服后游戏内 3D 语音（按 `V`）无声或提示无麦克风 | macOS 隐私权限（TCC）未授予启动器/终端麦克风权限 | 打开「系统设置 → 隐私与安全性 → 麦克风」，勾选 **Prism Launcher**（或启动 `HMCL.jar` 所在的 **终端 Terminal / iTerm2**），重启游戏生效；并确认无本地防火墙拦截 UDP `24454` |
| TaCZ 持枪模型隐身或闪烁 | 开启了光影（`Oculus`）或实体批处理冲突 | 按 `K` 键关闭光影；若需开光影，在 Oculus / Embeddium 设置中关闭实体批量渲染 |
| 画面在 Retina 屏上显示极小或帧率偏低 | macOS 2× HiDPI 渲染导致实际像素翻 4 倍 | 窗口化或降低全屏分辨率至 `1920×1080` / `2560×1440`，在「视频设置」中将视距（Render Distance）设为 `8–10`、阴影关闭 |

### 客户端模组安全边界（硬规则）
- **可以安全禁用（纯客户端渲染/画质，删后仍可 100% 正常进服）**：上述 5 个渲染模组（`oculus`、`colorwheel`、`colorwheel_patcher`、`DistantHorizons`、`ImmediatelyFast`），以及可选的 `voicechat-forge-1.20.1-2.6.22.jar`（若确定完全不用游戏内语音）。
- **严禁删除（服务端同步核心模组）**：其余 47 个双端玩法模组（包括 `Cobblemon`、`create`、`tacz`、`twilightforest`、`FarmersDelight`、`letsdo-*`、`Enhanced-Celestials`、`starstruck`、`waystones`、`immersive_aircraft`、`supplementaries`、`sophisticated*`、`xercamusic`、`Terralith`、`tectonic`、`Yungs*` 等）必须与服务器保持完全一致，删改任何一项都会导致握手被拒。

---

## 3. 预置零冲突快捷键速查（`.mrpack` 已自动配置，无需手动改键）

| 按键 | 功能 | 按键 | 功能 |
| :--- | :--- | :--- | :--- |
| `V` | 3D 空间语音设置与开麦 | `M` | 选择/查看方可梦（Cobblemon） |
| `G` | 派出/收回宝可梦 | `R` | TaCZ 枪械换弹（与精灵键已解耦） |
| `B` | 打开精妙背包（Sophisticated Backpacks） | `` ` ``（波浪键） | 按住连锁挖矿 / 砍树（QuickMine） |
| `J` / `U` | Xaero 世界大地图 / 路径点管理 | `'`（单引号） | Open Parties & Claims 圈地防爆 |
| `K` | 开关光影（默认关闭，macOS 8G 建议保持关） | `T` | 打开聊天栏（`/login`、`/skin` 换肤） |

> **macOS 键位贴士**：部分 Mac 触控板右键需双指轻点，建议外接鼠标游玩；若 `~` / `` ` `` 键与 macOS 系统切换窗口快捷键冲突，可在「系统设置 → 键盘 → 键盘快捷键 → 键盘」中关闭或修改“将焦点移至下一个窗口”。
