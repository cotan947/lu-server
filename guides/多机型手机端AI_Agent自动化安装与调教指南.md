# 噜服（Lu Server）多机型手机端 AI Agent 自动化安装与调教指南

> **文档版本**：v1.0.2（2026-12-28 实机验证版 · 已内置双入口 + `右 Ctrl` 闭麦键 + `6000×6000` Xaero 全图）  
> **面向读者**：自动化部署 AI Agent（ADB / GUI Computer-Use / 手机助手 Agent）及人类玩家  
> **目标服务端**：主入口 `hikawa947.dns.army`（IPv6 / 5G 流量直连）｜纯 IPv4 Wi-Fi 专线 `10.144.144.1`（开 EasyTier App 后连）｜`Minecraft Java 1.20.1` · `Forge 47.4.32`  
> **基准验证机型**：一加 13T（`PKX110` / 骁龙 8 至尊版 `SM8750` / Adreno 830 / 16GB RAM / ColorOS Android 16）实机进服通过

---

## 0. Agent 快速路由表（Context Pointers）

在执行安装前，先读取目标移动设备的 **系统平台、SoC 型号与物理内存（RAM）**，按以下分支决策树执行，切勿跨分支混用参数：

- **分支 A — 高通骁龙 8 至尊版（`SM8750` / Adreno 830，如一加 13T、小米 15、iQOO 13、真我 GT7 Pro）**：走 **标准 FCL 直装流**，且**必须注入 `SM8750` 专用 JVM 防崩参数**（见 §3.1，否则必现 `concurrentHashTable.inline.hpp:678` 闪退）。
- **分支 B — 高通骁龙 8 Gen 2 / 8 Gen 3 / 8s Gen 3 / 7+ Gen 3（Adreno 732–750，12GB+ RAM）**：走 **标准 FCL 直装流** + `MobileGlues 2.0.1.1` 渲染器（见 §3.2）。
- **分支 C — 高通次旗舰 / 老旗舰（骁龙 865 / 870 / 7+ Gen 2，或仅 8GB RAM 机型）**：走 **低内存保守调教流**，内存上限锁死 `3300–3600 MB`，视距压至 `6`（见 §3.3）。
- **分支 D — 联发科天玑（Dimensity 9400 / 9300 / 9200 / 8300，Mali / Immortalis GPU）**：走 **Mali 渲染兼容流**，首选 `MobileGlues`，若遇机械动力/枪械贴图黑块则切换 FCL 内置 `LTW` 渲染器（见 §3.4）。
- **分支 E — 华为麒麟（HarmonyOS 4.x 兼容层 / HarmonyOS NEXT 纯血鸿蒙）或 Apple iOS / iPadOS**：**禁止尝试本地重度 Forge 60-Mod 直装**；直接路由至 **PC 串流方案（Moonlight / Sunshine 或 UU 远程）**（见 §3.5）。

> **硬性架构前提**：本服含 `Create 6.0.8`、`Cobblemon 1.5.2`、`TaCZ 1.2.0`、`暮色森林` 等 54 个深度 Forge 内容模组，**不支持基岩版（GeyserMC）互通**。所有移动端直连均基于 ARM64 Java 17 原生运行真 Java 版客户端。

---

## 1. 同目录随附材料清单（Single Source of Truth）

本指南所在目录（`手机端调教指南和材料`）已包含离线安装所需的全部二进制文件与结构化清单，无需科学上网即可完成部署：

| 序号 | 文件名 | 体积 | 包名 / 格式 | 用途说明 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | `1_先装这个_FCL启动器_1.3.5.4_arm64.apk` | `159.48 MB` | `com.tungsten.fcl` | 官方原版签名 Fold Craft Launcher `1.3.5.4`（内置 ARM64 JRE 8/17/21/25 与 BMCLAPI 国内镜像） |
| 2 | `2_再装这个_MobileGlues渲染插件_2.0.1.1.apk` | `10.99 MB` | `com.fcl.plugin.mobileglues` | 官方原版签名 OpenGL 4.6 → GLES 3.2 高性能渲染插件（装完即被 FCL 自动识别，无独立桌面图标或无需单开） |
| 3 | `LuServer-Android-Lite-v1.0.2.mrpack`（套件内名 `3_导入FCL_噜服安卓精简版_v1.0.2.mrpack`） | 见 `mobile_agent_manifest.json` | Modrinth `.mrpack` | **手机特调 54-Mod 离线整合包**：已剔除 6 个安卓崩溃源、预置双入口 `servers.dat`（IPv6 + `10.144.144.1`）、零冲突 `options.txt`（`右 Ctrl`）与 `6000×6000` Xaero 全图 |
| 4 | `LuServer-Android-AllInOne-v1.0.2.zip`（套件包） | 见 `mobile_agent_manifest.json` | `ZIP_STORED` 归档 | 上述 1–3 文件 + 玩家四步指南 + 本 Agent 指南 + 纯 IPv4 PDF 的合并分发包 |
| 5 | `安卓手机4步进服指南.txt` | `~3 KB` | UTF-8 文本 | 面向普通人类玩家的极简四步图文口诀 |
| 6 | `mobile_agent_manifest.json` | `~5 KB` | UTF-8 JSON | 面向自动化 Agent 的机器可读参数表（含 SHA-256、各 SoC 档位 JVM 参数与 ADB 命令模板） |

### 手机特调包与 PC 包的精确差异（为何无需修改服务端）
服务端已设置 `force_voice_chat=false`，因此手机包安全剔除了以下 **6 个仅客户端/可选高危模组**，与服务端 100% 兼容同服：
1. `DistantHorizons-2.3.6-b`（桌面端高显存 LOD 管线，安卓必爆内存/闪退）
2. `oculus-mc1.20.1-1.8.0`（桌面光影加载器，移动端编译着色器极易崩溃）
3. `colorwheel-forge-1.3.3` + `colorwheel_patcher-1.0.5`（Oculus 的 Create 6 桥接附属）
4. `voicechat-forge-1.20.1-2.6.22`（含桌面原生音频库，移动端改用后台 KOOK / 微信语音）
5. `ImmediatelyFast-Forge-1.5.6`（激进底层批次渲染，部分移动翻译层会出现 UI 黑块）

---

## 2. 标准安装流水线（Agent Ordered Steps）

### Step 1：设备环境探测（若通过 ADB 连接）
```bash
# 1. 校验架构必须为 arm64-v8a
adb shell getprop ro.product.cpu.abi
# 2. 读取 SoC 平台代号（如 taro=8G1, kalama=8G2, pineapple=8G3, sun/SM8750=8Elite, mt6989=D9300, mt6991=D9400）
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
# 3. 读取总物理内存（MemTotal >= 8000000 kB 方可运行，推荐 >= 11500000 kB）
adb shell grep MemTotal /proc/meminfo
```
- **完成判据（Completion Criterion）**：确认 `abi == arm64-v8a` 且 `MemTotal >= 7.5 GB`；若不满足，立即终止本地安装并转至 §3.5 串流方案。

### Step 2：安装双官方 APK 并推送整合包
```bash
adb install -r "1_先装这个_FCL启动器_1.3.5.4_arm64.apk"
adb install -r "2_再装这个_MobileGlues渲染插件_2.0.1.1.apk"
adb push "3_导入FCL_噜服安卓精简版_v1.0.2.mrpack" /sdcard/Download/lu_mobile_v1.0.2.mrpack
```
- **首次启动 FCL 初始化**：
  1. 启动 `Fold Craft Launcher`，授予所有文件访问权限（`MANAGE_EXTERNAL_STORAGE`，用于读写 `/sdcard/FCL/.minecraft`）。
  2. 进入 `欢迎使用 Fold Craft Launcher — 安装或更新运行环境` 界面：无需单选左侧列表，**直接点击右下角蓝色「安装 / 更新」按钮**，等待内置 `LWJGL`、`Caciocavallo 17`、`JRE 17` 解压完毕自动进入主界面。
- **完成判据**：成功进入 FCL 主界面，且 `/data/user/0/com.tungsten.fcl/app_runtime/java/jre17` 已就绪。

### Step 3：创建账户与导入 `.mrpack` 整合包
1. **账户配置**：
   - 点击 FCL 左上角头像区域 → 添加账户：
     - 有正版：选 **微软账户** 完成 OAuth 登录；
     - 无正版：选 **离线模式**，输入纯英文/数字 ID（**注意：若与 PC 端共用同一角色存档，ID 大小写必须 100% 一致**，例如 `cotan947`）。
   - **重要联动**：将最终使用的游戏 ID 提交给服务端管理员写入白名单（**必须使用 `OfflinePlayer:<ID>` 算法生成离线 v3 UUID**，详见服务端技术文档）。
2. **导入本地整合包**：
   - FCL 左侧导航点 **「下载」** → 顶部切至 **「整合包」** → 点击 **「安装本地整合包」** → 选择 `3_导入FCL_噜服安卓精简版_v1.0.2.mrpack`（或 `/sdcard/Download/lu_mobile_v1.0.2.mrpack`）。
   - 保持下载源为 **BMCLAPI / 平衡**，点击安装。包内 54 个 Mod、`servers.dat` 与零冲突 `options.txt` 已全量内置，FCL 仅需从国内镜像拉取约 30–60 秒的 1.20.1 原版音效/材质与 Forge 支持库。
- **完成判据**：FCL 版本列表中出现 `噜服-双子星安卓精简版`，且其 `mods/` 目录下存在 54 个 `.jar` 文件、`servers.dat` 已就位。

### Step 4：按机型写入核心调教参数（决定成败的一步！）
进入 FCL 主界面 → 点击 `噜服-双子星安卓精简版` 右侧齿轮 **「版本设置（特定设置）」**：
1. 开启 **「使用特定游戏设置」**（覆盖全局默认）。
2. **渲染器（Renderer）**：切换为 **`MobileGlues (OpenGL 4.6)`**（天玑机型备选见 §3.4）。
3. **Java 版本**：固定选择 **`JRE 17`**。
4. **内存分配 & Java 虚拟机参数（JVM Arguments）**：**严格按 §3 对应机型表填写！**
- **完成判据**：版本独立配置已保存，渲染器显示为 `MobileGlues`，JVM 参数无多余换行或中文引号。

### Step 5：触控布局与「免软键盘快捷指令」调教
手机全屏运行 LWJGL 时，部分国产 ROM 系统输入法难以直接弹出，且首次换设备/换 5G IP 登录时需执行 `/login <密码>`（未登录前 `Simple Login` 会冻结水平移动，表现为**「能原地跳、但按前进走不动」**）。按以下标准配置触控层：
1. **方向键校准（十字键 ↔ 摇杆）**：
   - 游戏内呼出 FCL 悬浮菜单 → 左侧打开 **「编辑模式」** → 收起菜单点击左下角方向盘控件 → **「设置」**：
     - 可自由切换 **摇杆样式 / 十字键样式**；
     - 核对四个方向输出键值严格为 `W / S / A / D`（包内 `options.txt` 已清除机械动力 `Ponder` 对 `W` 键和 `JEI` 对 `A` 键的抢占，0 冲突）。
2. **配置「常用指令 / 一键登录」悬浮按钮（强烈推荐）**：
   - **单键免打字登录按钮**：在「编辑模式」下新增按钮 `登录` → **关闭「呼出输入法」与「打开快捷输入」** → 在 **「发送文本」** 填入 `/login 你的密码` → 保存并关闭编辑模式。进服后依次点 **`T`（左上角） → `登录` → `Enter`（右上角）**，0.5 秒完成登录。
   - **多指令快捷面板按钮**：另建一个按钮 `指令` → **仅开启「打开快捷输入」**（发送文本留空），在快捷输入列表内预存 `/login 密码`、`/gamemode creative`、`/gamemode survival`、`/skin set ...`，实现全点选交互。
   - **宝可梦初始伙伴按钮**：新增一个输出键值 `M` 的小按钮（用于选御三家与查看宝可梦面板）和输出键值 `G` 的按钮（放出/收回宝可梦）。
- **完成判据**：关闭编辑模式后，进服点击 `T → 登录 → Enter` 左下角出现绿色 `登录成功！14天内自动保持登录状态`，且角色可正常前后左右移动。

---

## 3. 分机型硬件调教参数矩阵（Multi-Model Tuning Matrix）

### 3.1 骁龙 8 至尊版旗舰档（Snapdragon 8 Elite / `SM8750` / Adreno 830）
- **代表机型**：**一加 13T（已实测）**、一加 13、小米 15 / 15 Pro、iQOO 13、荣耀 Magic7、真我 GT7 Pro、红魔 10 Pro
- **核心痛点（实机踩坑记录）**：
  - OpenJDK 17 (`17.0.21-internal`) 在高通自研 Oryon 架构（`SM8750`）上配合默认 G1GC 运行大型 Forge 包时，`Service Thread` 动态扩容内部哈希表会触发致命断言崩溃：
    `Internal Error (concurrentHashTable.inline.hpp:678), fatal error: aux_index does not match even or odd indices`
  - 此外 16GB 机型若给 JVM 分配 `>= 5120 MB`，连同 MobileGlues 原生显存与 ColorOS 系统占用会把剩余物理内存压至 `< 350 MB` 触发杀后台。
- **必配黄金参数**：
  - **渲染器**：`MobileGlues`（v2.0.1.1+）
  - **内存分配**：12GB 机型设为 **`3800–4096 MB`**；16GB/24GB 机型设为 **`4096–4608 MB`**（严禁超过 `4800 MB`！）
  - **Java 虚拟机参数（必填）**：
    ```text
    -XX:+UseParallelGC -XX:StringTableSize=100003
    ```
  - **预期帧率**：视距 8 区块下日常小镇/原野 **55–85 FPS**，大型建筑群 **40–60 FPS**。

### 3.2 骁龙 8 Gen 2 / 8 Gen 3 / 8s Gen 3 / 7+ Gen 3 主流高配档（Adreno 732 / 735 / 740 / 750）
- **代表机型**：小米 13 / 14、一加 11 / 12 / Ace 2 Pro / Ace 3 / Ace 3V、iQOO 11 / 12 / Neo9、红米 K60 Pro / K70 / Turbo 3
- **调教参数**：
  - **渲染器**：首选 **`MobileGlues`**（兼容性与帧率最佳）；备选 FCL 内置 `LTW` 或 `Turnip + Zink`。
  - **内存分配**：12GB 机型 **`4096 MB`**；16GB 机型 **`4608 MB`**。
  - **Java 虚拟机参数**：
    ```text
    -XX:+UseParallelGC -XX:StringTableSize=100003
    ```
  - **预期帧率**：8 区块视距下稳定 **45–75 FPS**。

### 3.3 骁龙 865 / 870 / 8+ Gen 1 / 7+ Gen 2 及 8GB 内存边缘档
- **代表机型**：红米 K40 / K50 / Note 12 Turbo、一加 8T / 9R / Ace 竞速版、小米 10S / 12S（8GB RAM 版本）
- **核心痛点**：**8GB 物理总内存极易在加载 54 个 Mod 或进入樱花水乡 24 栋建筑群时触发 Android LMK（Low Memory Killer）直接无报错退回桌面**。
- **救命调教参数**：
  - **清理后台**：启动 FCL 前清空微信/短视频等驻留 App，关闭系统「内存扩展/虚拟内存」或保留默认但锁住 FCL 后台。
  - **渲染器**：`MobileGlues`（在 MobileGlues 插件设置中将最大帧缓冲/着色器缓存设为省内存档）。
  - **内存分配**：8GB 机型严格锁定 **`3200–3584 MB`**（分太低 JVM 报 `OutOfMemoryError: Java heap space`，分高于 3.6G 系统直接杀进程）；12GB 机型设 **`4096 MB`**。
  - **Java 虚拟机参数**：
    ```text
    -XX:+UseSerialGC -XX:StringTableSize=100003
    ```
    *(注：8GB 机型用 `UseSerialGC` 的原生堆外内存开销比 ParallelGC/G1GC 更低，能多省出 200–300MB 救命物理内存！)*
  - **游戏内降载**：将渲染距离从默认 `8` 下调至 **`6`**，模拟距离调至 **`5`**，生物阴影关闭。

### 3.4 联发科天玑旗舰/次旗舰档（Dimensity 9400 / 9300 / 9200 / 8300 / 8200 — Mali / Immortalis GPU）
- **代表机型**：vivo X100 / X200、OPPO Find X7 / X8、红米 K60 至尊版 / K70 至尊版、一加 Ace 3 Pro（骁龙除外）
- **核心痛点**：Mali GPU 无开源 Turnip 驱动，且部分固件对复杂 OpenGL 几何/实例化着色器（如 `Create 6.0` 飞轮齿轮、`TaCZ` 枪械倍镜）翻译存在差异。
- **调教参数**：
  - **渲染器优先级**：
    1. 首选 **`MobileGlues 2.0.1.1`**（新版已大幅改善 Mali 兼容）；
    2. 若出现枪械/齿轮模型隐形或花屏，切回 FCL 内置 **`LTW (LightWay)`** 渲染器；
    3. 严禁选择 `VirGL` 或 `Zink (Turnip)`（Turnip 仅限高通 Adreno，天玑选了必崩）。
  - **内存分配**：12GB 设 `4096 MB`；16GB 设 `4608 MB`。
  - **JVM 参数**：`-XX:+UseParallelGC -XX:StringTableSize=100003`
  - **机械动力防花屏口诀**：若进服看水车/风车闪烁，按聊天框执行 `/flywheel backend off` 切换为安全渲染后端即可立刻恢复正常。

### 3.5 华为麒麟 / 纯血鸿蒙 NEXT / Apple iPhone & iPad（串流分支）
- **iOS / iPadOS**：受限于 iOS 内存硬上限与 JIT 挂载门槛，本地跑 54-Mod Forge 体验极差。
- **HarmonyOS NEXT / 老麒麟 Mali**：无原生 Android AArch64 OpenGL 4.6 插件生态。
- **最优替代方案**：在家里 PC 安装 `Sunshine`（或直接用已部署的 **UU 远程**），手机/平板安装 `Moonlight` / `UU 远程`，直接串流家里电脑的完整版客户端——**零发热、不挑芯片、还能在手机屏幕上享受到 ComplementaryReimagined 互补光影 + Distant Horizons 遥远地平线的满血画质**！

---

## 4. 各大国产手机系统（ROM）防断流与散热调教

| 手机系统 | 必开系统级优化 |
| :--- | :--- |
| **一加 / OPPO（ColorOS）** | 1. 游戏助手内开启 **「旁路供电」**（插电直供主板，一加 13T 核心神技，大幅降温护电池）；<br>2. 电池设置中将 FCL 设为 **「完全允许后台行为」**；<br>3. 开启电竞模式 / 极限稳帧，若小屏连玩 >1 小时建议配磁吸散热背夹。 |
| **小米 / 红米（HyperOS）** | 1. 手机管家 → 应用管理 → FCL → 省电策略设为 **「无限制」**；<br>2. 游戏加速（Game Turbo）中将 FCL 加入性能模式，关闭「画面增强/插帧」（避免触控延迟）。 |
| **vivo / iQOO（OriginOS）** | 1. 游戏魔盒开启 **Monster 模式** 与 **直驱供电**；<br>2. 后台耗电管理将 FCL 设为「允许后台高耗电」。 |
| **荣耀（MagicOS）** | 启动管理中关闭 FCL 的「自动管理」，手动打开允许自启动与后台运行。 |

---

## 5. 常见故障特征码速查表（Agent 诊断字典）

| 现象 / 日志特征码 | 根因定位 | 确定性修复动作 |
| :--- | :--- | :--- |
| `concurrentHashTable.inline.hpp:678` / `aux_index does not match even or odd indices` | 骁龙 8 至尊版 `SM8750` 上 OpenJDK 17 G1GC + 字符串表并发扩容 Bug | 版本设置 JVM 参数填入 `-XX:+UseParallelGC -XX:StringTableSize=100003`，内存降至 `4096 MB` |
| 进服后**能原地跳跃，但按前进/方向键走不动** | 99% 是换了 5G/Wi-Fi IP 后尚未通过 `Simple Login` 登录，服务端冻结了水平坐标；1% 是开启了布局编辑模式 | 点 `T` → 输入 `/login 密码` → `Enter`，确认左下角出现绿色 `登录成功！` |
| 死亡界面显示 `你死了！` 但点重生没反应也打不开聊天框 | 未登录状态下处于死亡界面的交互死锁 | **服务端已全局开启 `gamerule doImmediateRespawn true` 与 `keepInventory true` 根治**；若旧状态残留，管理员修改 `playerdata/<uuid>.dat` 的 `Health=20.0` 即可 |
| 多人列表提示 `未知的主机 (UnknownHostException)` | 家用老旧 Wi-Fi 路由器未开启 IPv6 | 关闭手机 Wi-Fi 切换至 **4G/5G 移动数据**（国内三大运营商蜂窝网 100% 原生带公网 IPv6），秒连 `hikawa947.dns.army` |
| 提示 `You are not white-listed on this server!` | 游戏 ID 大小写未完全匹配或尚未加入白名单 | 确认离线 ID 精确大小写后联系服主添加白名单 |
| 加载到 80% 无报错直接闪退回手机桌面 | Android 系统物理内存耗尽触发 LMK 强杀 | 8GB 手机将分配内存降至 `3300 MB` 并改 `-XX:+UseSerialGC`；12GB+ 手机降至 `4096 MB` 并清理后台驻留 App |
| 进服弹窗 `警告：未安装 Amendments` | `Supplementaries` 模组对旧存档的常规提示 | 直接点击左下角 **「不再显示」**，不影响任何功能 |
