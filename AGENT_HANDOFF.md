# 交接文档：创维电视 `com.tianci.movieplatform` 轻量化 / 首页直达应用商店

> 面向接手 Agent。请先读完本文，再动电视。
> 设备是用户正在使用的客厅电视，**不是测试机**；任何修改必须可回滚、先备份、先告知用户。
> 生成时间：2026-12-23 09:45（本机时间）。设备与包状态以当时快照为准，操作前先复核。

---

## 1. 任务背景与目标

### 用户原始诉求（前序对话摘录）

- 电视是创维 Android 9 智能电视，系统自带影视桌面 `com.tianci.movieplatform`（创维/酷开影视平台）。
- 用户希望减少该应用占用：**把它替换成一个轻量「壳」，或让它首页直接进入 `com.tianci.appstore`（应用商店）界面**，减少内存消耗，同时不破坏电视正常使用（遥控 HOME、HDMI 信源返回、设置等）。
- 前序已完成：排查随机重启/遥控器失灵、停用语音与会议组件、提取 APK；未做本机逆向（用户明确要求「不要在本机逆向，提取 apk 就行」）。
- 现已把主程序、插件、相关系统 APK、框架接口、组件清单统一提取并上传到 GitHub，供接手 Agent 在**分析机**上做逆向和方案验证。

### 接手 Agent 的目标

1. 基于已提取材料做静态逆向，确认：
   - `MainActivity` / `ElderMainActivity` 的首页加载与路由逻辑；
   - `persist.service.model.*`（当前 `ElderMode`）如何决定实际桌面 Activity，能否用它或系统配置直接切到 `com.tianci.appstore`；
   - 影子插件（Shadow）加载链与哪些插件/业务是「非必须」；
   - 与 HDMI/信源、设置、语音、商店耦合的组件清单（已有一份，见仓库）。
2. 设计**最低风险的可逆方案**并评估收益：目标是在保留 HOME/HDMI/信源/遥控可用前提下降低 `movieplatform` 常驻内存（或让其首页变成应用商店）。
3. 如确需改包，给出构建、签名、部署方案及回滚步骤；**没有用户明确同意，不要在电视上安装/禁用/刷写任何东西**。
4. 产出：分析报告 +（可选）Magisk/LSPosed 模块或修改版 APK + 一键回滚说明 + 实测 meminfo 对比。

### 前序已得出的初步结论（供参考，需接手 Agent 复核）

- **直接删/换 `movieplatform` 不可行或收益小**：
  - `sharedUserId=android.uid.system`（UID 1000，platform 签名域）；系统内置版 `/system/app/SkyMovie`，当前运行版为 `/data/app` 更新版 V7.95.615。
  - 组件 100+（Launcher/HOME、语音、广告、投屏、DialogBox、信源回连、插件宿主等），并作为当前实际桌面（`ElderMainActivity`）。
  - 平台签名私钥不可得；改包重签会破坏 `android.uid.system` 校验，除非做签名校验绕过/核心破解。
  - 首页大量内容可能是服务端下发 + Shadow 插件加载，单改客户端壳收益不确定。
- **尚未执行的验证**（建议接手 Agent 优先做）：
  1. 记录基线：`dumpsys meminfo com.tianci.movieplatform`、当前前台 Activity、HOME 解析结果；
  2. 打开 `com.tianci.appstore` 后测二者内存，`am force-stop com.tianci.movieplatform`，再按 HOME / 发常用广播，观察是否被系统重新拉起（以及靠什么拉起）；
  3. 调查 `persist.service.model.*` 系统属性机制能否作为无侵入切换入口；
  4. 调查仅清理/停用 Shadow 插件或远端开关能否显著减重。

---

## 2. 设备现状快照（2026-12-23 09:40 左右）

| 项目 | 值 |
|---|---|
| 连接 | `adb connect 192.168.3.9:5555`（同一局域网；如 IP 变化问用户） |
| 品牌/型号 | Skyworth 创维，`ro.product.model=1AA81_P3H`，`ro.product.device=T963`，`ro.product.board=t5fl` |
| 系统 | Android 9（API 28），`PPR1.180610.011.20260624 dev-keys`，安全补丁 2018-08-05 |
| ABI | 32 位 `armeabi-v7a` |
| 内存 | `MemTotal 1017744 kB`（约 1GB）；当前 MemAvailable≈572MB、MemFree≈61MB（内存吃紧，易触发 LMK） |
| 显示 | 4K 面板（`vendor.display-size=3840x2160`、`third.get.4k=1`），Android UI 画布 `wm size`=1280x720，视频 `PlayActivity#0` activeBuffer 3840x2160（4K 直通已验证） |
| Root | **有**：Magisk `30.7:MAGISK:R`，`su -c` 可用（`uid=0 context=u:r:magisk:s0`） |
| Root 方式 | Magisk 修补的是 **recovery 分区**；**boot 分区已刷回原厂**（`boot.emmc.win` MD5 `3cdc5a2f5be4bbb07a99bdb5b96db118`，原厂 ramdisk=0）。不要刷 boot/recovery，否则可能丢 root 或变砖 |
| Magisk 模块 | `huwen_wake_kill`（语音唤醒补丁）、`zygisk_lsposed`（LSPosed 已装；`/data/adb/lspd/config/modules.json` 为空，当前无启用模块） |
| 已停用包（`pm list packages -d`） | `com.skyworth.angel.voice`（语音）、`com.coocaa.teampresent`（AIOS/远程会议）、`com.android.bluetooth`、`com.tianci.ad` |
| 当前实际前台/桌面 | `com.tianci.movieplatform/.ElderMainActivity`（长辈模式） |
| HOME 解析 | `cmd package resolve-activity -a MAIN -c HOME` → `com.example.android.home/.Home`（默认 resolver，疑似 AOSP 壳，**不要依赖其可用**） |
| 模式属性 | `persist.service.model.pkg=com.tianci.movieplatform`、`persist.service.model.name=ElderMode`、`persist.service.model.cls=com.ccos.cooui.movieplatform.ElderMainActivity` |
| 设备时间 | **比真实时间快约 14 小时**（日志/文件时间需减 14h；从 Android 9 起还有 1981/2009 年时间戳属正常镜像时间） |
| ADB 调试 | 用户手动控制开关；关闭后 5555 拒绝连接。调试期间请让用户保持开启 |

### 当前进程/内存注意

- 2026-12-22 晚发生低内存风暴：`myDV`（`com.github.mytv.dv`）PSS 168.7MB，触发 `am_low_memory` 与 LMK 清场，杀掉 `movieplatform`、`factory`、`teampresent` 等；随后 remote 按键失联。
- 因此：不要在电视上跑重负载（大量 logcat 落盘、循环 dumpsys、压测）；需要内存测试时短时采样并说明目的。
- 前期后台日志采集任务（logcat/dmesg）**已停止**，不要默认重启常驻抓日志。

### 遥控器/输入链路教训（排查时避免误判）

- 链路：红外 → 内核 `[skw_rx.1]` → `VirtualEvent` 进程（/dev/uinput）→ `/dev/input/event5`（Skyworth virtual key device, bus=0x0006, vendor=0x5918）→ EventHub/InputReader → WindowManager。
- 曾出现「画面正常、ADB 正常、模拟键 `input keyevent` 有效，但物理遥控按键无反应」：根因是 LMK 风暴后 EventHub 仍持有旧事件设备实例（假活，`Enabled=true` 但无事件）；`[skw_rx.1]` 的 D 状态是 `skw_rx_thread` 正常等待，**不是**内核卡死。
- 恢复方法：`su -c 'kill -9 $(pidof system_server)'`（约 12 秒恢复，InputReader 重新注册 event5），不用整机重启；`am crash system_server` 在 Android 9 无效。
- 另：系统曾随机整机重启，根因尚未定论（pstore 无留痕；`reboot_mode=kernel_panic` 疑为残留）。别把它当成你改包的正常现象。

### 已刷机/修改记录（交接前状态）

- `boot` 已恢复原厂（用户要求「只刷入不修改其他」）。
- `recovery` 仍为 Magisk 修补版（当前 root 依赖它）。
- 未部署自动自愈脚本；`huwen` 语音唤醒补丁、LSPosed 已装但未启用模块。
- 应用侧只做了 `pm disable-user`（见上表），均可用 `pm enable <pkg>` 恢复。

---

## 3. 已有材料与获取方式

- **GitHub 仓库（公开，只有用户 `jicnn` 能改）**：https://github.com/jicnn/cocokaikai
- 本地目录：`C:\Users\JACKY\Downloads\AndroidTVCursor-master\AndroidTVCursor-master\.workbuddy\rev\movieplatform`（约 400MB，189+ 文件）
- 最先读：
  - `README.md`：目录结构、各包版本/原路径/UID、插件说明、未提取项、校验值。
  - `08_interface_catalog/组件与接口清单.md`：15 个包的组件/action/provider/service 汇总，含 HDMI/信源/设置调用链。
  - `08_interface_catalog/raw_package_dumps/*.txt`：15 个包完整 `dumpsys package`（离线看组件无需连电视）。
  - `08_interface_catalog/tv_input.txt`、`services.txt`：系统服务现状。
  - `08_interface_catalog/文件清单.tsv`：逐文件大小、MD5、SHA256 前 16 位。

### 包内容速查

| 目录 | 内容 |
|---|---|
| `01_movieplatform/` | `com.tianci.movieplatform_V7.95.615.apk`（当前生效，50,486,173B，MD5 `1616ee1f25903e975c80822b79fa3031`）；`system_SkyMovie_V7.95.531.apk`（系统内置旧版）；`libs/`（9 个 so：EncryptorP/ccgifimage/ccimagepipeline/ccstatic-webp/ffavc/httpdns/mmkv/ourexlame/pag） |
| `02_plugins/` | `raw/`（plugin-kumiao / plugin-own / plugin-plcollect 原始 zip，以及 raw/new 新版 plcollect）；`unpacked/UnpackedPlugin/PlayerMainPluginManager/`（设备已解包目录，含 3 套 plugin/loader/runtime APK、oat odex/vdex、`lib/` 约 26MB 播放器 so）；`unpacked_from_zip/`（从 raw 解出的 APK）；`configs/`（三份 config.json） |
| `03_hdmi_tvinput/` | `com.skyworth.tv`（SkyTVUI 4.7.3）、`com.coocaa.tvmanager`、`com.skyworthdigital.stb.dataprovider` |
| `04_settings_source/` | `com.skyworth.setting`（3.5.8）、`com.coocaa.os.softsettings`、`com.coocaa.os.service`（CoocaaService）、`com.skyworth.quickcenter` |
| `05_system_input/` | `com.tianci.system`（SkySystemService）、`com.skyworth.tianciime`、`com.coocaa.safelauncher`、`com.tianci.user` |
| `06_store_voice_present/` | `com.tianci.appstore`（6.2.3）、`com.skyworth.angel.voice`、`com.coocaa.teampresent`（V3.0.4） |
| `07_framework/` | `SkyTv.jar`（417KB，纯 dex）、`SkyRM.jar`+`SkyRM.odex/vdex`、`native_interfaces/`（`libCoocaaApiSDK.so` + 51 个 `libsky_hw_*.so`） |
| `08_interface_catalog/` | 见上 |

### 插件概况（Shadow）

- 宿主容器：`com.tencent.shadow.core.runtime.container.PluginContainerContentProvider`；设备插件目录 `/data/user/0/com.tianci.movieplatform/files/ShadowPluginManager/UnpackedPlugin/PlayerMainPluginManager/`。
- 三套插件（config.json 记录哈希/UUID/白名单）：
  - `plugin-kumiao`：`kumiao-player-plugin-release.apk` 25,004,699B（酷喵播放器，约 26MB 解码 so）；UUID `C62B5795-3A66-4DB5-BAD4-B1D4DE4173CA`。
  - `plugin-own`：`own-player-plugin-release.apk` 1,724,503B（自研播放器）；UUID `D540AB43-2308-4258-A401-07BE1A1CEC6E`。
  - `plugin-plcollect`：`plcollect-player-plugin-release.apk` 461,559B（旧，8-28）/ 545,973B（`raw/new`，9-20 新版）；UUID `6ED71C82-9144-41CD-A42C-C2E24F88DA51`。
- 插件白名单 API 包名：`com.coocaa.player.plugin.api`、`com.coocaa.player.plugin.impl.plcollect`、`com.aios.plugin.*` 等。
- 数据目录（未打包，按需从电视取）：`/data/user/0/com.tianci.movieplatform/files/{bee_config,mmkv,new,ShadowPlugin_plugin-kumiao,...}`；`shared_prefs`、`databases` 未纳入仓库（可能含账号数据，取用注意隐私）。

### 未提取但设备上存在的

- `/data/app/com.tianci.movieplatform-uA8YuoWMt4wZFnDgWIRwBQ==/oat/arm/base.vdex`（76,919,292B）、`base.odex`、`base.art`：编译产物。
- 其他同 UID 1000 应用（SkyCast、SkyAppBrowser、SkyADService、CoGuide、主题包、Factory 等）。

---

## 4. 关键接口与调用链（摘要，完整见组件清单）

- **服务层**：`SkyRMService (android.ISkyRMService)`、`skyresource (ISkyResourceManager)`、`tv_input (ITvInputManager)`、`display`、`input`、`input_method`。`dumpsys tv_input` 为空 → 无标准 TvInputService，HDMI 走创维私有链路。
- **信源切换链**：
  - `com.coocaa.action.SWITCH_SOURCE` → `com.coocaa.os.service/.../source.SourceService`
  - `coocaa.intent.action.SWITCH_SOURCE` → `com.coocaa.os.softsettings/.source.SwitchSourceActivity`
  - `com.coocaa.action.SWITCH_SOURCE_OVER` → movieplatform `SwitchSourceReceiver`
  - `com.coocaa.action.SOURCE` → movieplatform `LaunchSourceReceiver`
  - TV/HDMI 界面：`coocaa.intent.action.TV`、`com.skyworth.tv.START`、`start_tv://` → `com.skyworth.tv/.activity.SkyTVMainActivity`
  - 信源数据：`content://com.skyworth.tv.provider`（`com.tianci.system/.../SysTVContentProvider`）
- **movieplatform 与 HDMI/回连相关组件**：`HdmiRecallUiReceiver`、`com.ccos.cooui.hdmirecall.runtime.RecallBootReceiver`、`SwitchSourceReceiver`、`LaunchSourceReceiver`、`com.coocaa.softsignalsource.service.ExternalService`、`SoftSignalSettingsProvider`、`HomePageService`、`VoiceControlService`、`DialogBoxService`、`MovieService`、`MediaApiService`（`coocaa.intent.movie.api`）。
- **movieplatform 入口**：
  - `com.ccos.cooui.movieplatform.MainActivity`：`MAIN`、`coocaa.intent.movie.home`、`coocaa.intent.action.HOME_MAIN`、`coocaa.intent.action.HOME`，category `HOME.CC` / `HOME.CC_MAIN`。
  - 当前实际显示：`com.ccos.cooui.movieplatform.ElderMainActivity`（由 `persist.service.model.*` 指定长辈模式）。
  - `com.ccos.cooui.movieplatform.RouteActivity`：scheme `therouter://`。
- **设置**：`android.settings.SETTINGS` / `com.skyworth.setting.MAIN_SETTING` → `SkySetting/.module.main.MainProxyActivity`；`android.settings.SOURCE_RENAME` → `SourceRenameActivity`；`skyworth.intent.action.QUICK_SETTING` → `QuickSettingActivity`。
- **UID**：15 个相关包中 13 个 `uid=1000(android.uid.system)`；例外：`com.skyworth.tianciime`（10025）、`com.tianci.user`（10022）。

---

## 5. 给接手 Agent 的逆向/分析步骤

> 原则：**在分析机（你的环境）做逆向**，不要在电视上跑 jadx/apktool/大量抓日志。优先只读分析，任何电视改动先问用户。

### Phase 0：环境准备

1. `git clone https://github.com/jicnn/cocokaikai`（约 400MB，注意磁盘与网络），核对 `08_interface_catalog/文件清单.tsv` 中关键 APK 的 MD5。
2. 推荐工具：
   - `jadx` / `jadx-gui`（反编译 dex → Java，主力看业务路由、字符串、SharedPreferences key）；
   - `apktool`（解 manifest/resources/smali，若后续要改包）；
   - `aapt2` 或 `apkanalyzer`（快速看 manifest/badging）；
   - `apksigner` / `uber-apk-signer`（若需签名，仅测试用）；
   - Ghidra/IDA（可选，仅看 so；`007` 里的 `libsky_hw_*` 为小体量 HAL）。
3. 保持原始 APK 只读；逆向工程产物放独立目录（如 `analysis/`），不要提交进仓库根目录。

### Phase 1：静态侦察（30 分钟量级）

- 校验首个包：`com.tianci.movieplatform_V7.95.615.apk`（versionCode 7950615，V7.95.615(pub_2610131511)，minSdk 17，targetSdk 23，armeabi-v7a）。
- `aapt2 dump badging` / `aapt2 dump xmltree --file AndroidManifest.xml`，确认：
  - `sharedUserId=android.uid.system`；
  - 申请权限（Android 9 上 `INSTALL_PACKAGES`、`REBOOT` 等仅系统应用可拿）；
  - 组件数、进程名、`persist` 相关元数据。
- 先读 `raw_package_dumps/com.tianci.movieplatform.txt`（1912 行）可直接列出所有组件与 action，省去重复 dumpsys。
- 查加固/壳：搜索 `libEncryptorP.so`、`libmmkv.so`、Tencent Shadow、`com.tencent.shadow`、爱加密/梆梆/360 特征；初步判断**非整体加固**（有正常 aapt 清单、9 个普通 so、Shadow 插件框架），但需实际解包确认。
- 反编译产物重点：
  - `com.ccos.cooui.movieplatform.MainActivity`、`ElderMainActivity`、`RouteActivity`；
  - `com.ccos.cooui.homepage.*`（首页/标签/服务）；
  - `com.coocaa.softsignalsource.*`、`com.ccos.cooui.hdmirecall.*`；
  - `com.tencent.shadow.*` 宿主与 `com.coocaa.player.plugin.*` 桥接；
  - 搜索字符串：`appstore`、`com.tianci.appstore`、`persist.service.model`、`ElderMode`、`HOME_MAIN`、`coocaa.intent.action.HOME`、`SWITCH_SOURCE`、`plugin-`、`ShadowPlugin`、`kumiao`、`aios`、`h5`、`webview`、`home` 配置 key。

### Phase 2：首页路由与「换壳/直达商店」可行性分析

需要回答：

1. `ElderMainActivity` / `MainActivity` 的启动参数、跳转逻辑：是否从 Intent extra、SharedPreferences、系统属性或远端配置读取「首页模式/入口」？是否存在可配置的「跳转应用商店」路径？
2. `persist.service.model.*` 三属性由谁写入、谁读取（搜 `persist.service.model`，可能在 `SkySystemService`/系统框架/`movieplatform`）；如果改成另一个值或另一个组件，系统会怎样拉起（例如 `persist.service.model.pkg=com.tianci.appstore`、`cls=...`）？是否有白名单校验？这是**优先验证的低侵入路径**（只读测试 + 可 `setprop/resetprop` 回退，但仍需用户在场并记录原值）。
3. `MainActivity` 收到 HOME 后做了什么（直接 inflate 首页？先闪屏/广告？拉起插件？）；能否只改一个入口 Activity 或 Intent 处理，使「按 HOME → 启动 appstore Activity」同时保留其余接收器？
4. `com.tianci.appstore` 的入口 Activity（读 `raw_package_dumps/com.tianci.appstore.txt` 或设备 `cmd package resolve-activity ... com.tianci.appstore`）；其启动是否需要 system 权限/特殊 extra。
5. 首页重内存占比：`dumpsys meminfo` 的 PSS、Graphics、GL、Native、Dex；用 `dumpsys meminfo -d` 看 dalvik 堆；评估减重上限（如果大头在 WebView/播放器插件/广告 SDK，则改入口收益有限）。

### Phase 3：Shadow 插件与可裁剪项分析

- 在反编译代码中找 `ShadowPluginManager`、`PluginLoad` 配置读取（`files/ShadowPluginManager/...`、`files/plugin-*.zip`、`config.json`）与开关条件（远端开关/本地配置/机型白名单）。
- 评估：删除某插件 zip/目录或让加载失败会怎样（崩溃 or 降级）；结合日志开关/远端配置有无「关闭插件」选项；插件对内存的贡献（oat/vdex 大小 ≠ 运行时内存，需实测 `dumpsys meminfo` + 插件进程/线程）。
- 只读实验优先：`force-stop` 后观察不启动插件时首屏是否可用；若改设备文件，先备份 `files/ShadowPluginManager`、`files/plugin-*.zip` 与原 `config.json`。

### Phase 4：耦合面与替换影响评估

- 列出必须保留的能力与承载组件对照表：
  - HOME/桌面：`persist.service.model.*` + movieplatform；
  - HDMI/信源回连：`HdmiRecallUiReceiver`、`SwitchSourceReceiver`、`LaunchSourceReceiver`、`SourceService`、`SwitchSourceActivity`、`SkyTVUI`；
  - 设置：`SkySetting`/`SoftwareSettings`；
  - 语音：`angel.voice` 已停用、movieplatform 内 `VoiceControlService` 仍在；
  - 商店：`com.tianci.appstore`；
  - 数据 Provider：`content://com.skyworth.tv.provider`、`SoftSignalSettingsProvider`。
- 结论落到：哪些能通过「配置/LSPosed hook」改，哪些必须改 APK。

### Phase 5：方案候选（按风险从低到高）

| 方案 | 做法 | 优点 | 风险/前置 |
|---|---|---|---|
| A. 纯配置/数据层瘦身 | 关远端开关（若存在）、清理/禁用非必须 Shadow 插件、清广告缓存；不改 APK/签名 | 可逆、无需重签 | 可能被服务端重新下发；需确认不会导致播放/首页崩溃 |
| B. `persist.service.model.*` 切换 | 测试把实际桌面指向 appstore/其他 Activity（或改系统模式） | 无需改包，秒级回退 | 是否有白名单/系统服务覆盖；可能影响长辈模式/信源回连；**先只读取证，改动需用户全程在场** |
| C. LSPosed Hook（设备已有 LSPosed+Zygisk） | 写模块 hook `MainActivity`/`ElderMainActivity` 的 `onCreate`/Intent 或 `startActivity`，HOME 时直接跳 appstore；保留原签名与全部系统权限 | 保留原包，回滚只需停用模块 | 需要开发/适配此 ROM；LSPosed 当前无模块，需要重启/作用域确认；若模块出问题可能起不来桌面（需 ADB 兜底） |
| D. 改包重打包 | apktool 改入口/dex→重签→覆盖安装 | 彻底 | **高风险**：需保持 `android.uid.system` 平台签名；无私钥则需核心破解/关签名校验（未验证）；可能无法安装/开机验证失败；收益若仅换首页未必值 |
| E. 新轻量桌面 + 冻结原桌面 | 安装第三方 Launcher 设为 HOME，`pm disable/force-stop` movieplatform，按需拉起 | 若成功直接省内存 | 原应用承载 HDMI 回连/语音/弹窗等广播，可能缺功能；HOME 解析当前指向 `com.example.android.home`，new launcher 的权限/角色需实测 |

**建议优先级**：先 A → B → C；D 仅在 A/B/C 证明不够且用户明确同意后考虑。任何「改设备」动作前，先把回滚命令写到给用户的说明里。

### Phase 6：构建/部署注意（仅当要走改包/模块路线）

- **签名与 sharedUserId**：`android.uid.system` 要求与系统平台签名一致；本机为 `dev-keys` 构建（非 AOSP testkey），仓库无平台密钥。不要假设能重签后直接安装。若用户有平台密钥或愿意做核心破解另议，且需先备份、验证、告知风险。
- **系统应用更新机制**：当前 `/data/app/com.tianci.movieplatform-uA8YuoWMt4wZFnDgWIRwBQ==/base.apk`（UPDATED_SYSTEM_APP）；系统内置旧版 `/system/app/SkyMovie/SkyMovie.apk`（仓库有备份）。
- **部署通道**：root 可用 → 可 `adb push` 临时文件到 `/data/local/tmp`，`su -c` 操作；注意 SELinux context、属主 `system:system`、权限 644；Android 9 上直接替换 `/data/app/.../base.apk` 可能被包管理器校验/需要重启或重新扫描，风险高。
- **Magisk 模块**：可做 `system/app/...` overlay 或 `post-fs-data.sh` 注入；当前模块目录 `/data/adb/modules`，Magisk 30.7。改动前备份模块列表。
- **LSPosed**：已有 `zygisk_lsposed` 模块；如需开发，确认 Zygisk 已启用、LSPosed 管理器可打开、作用域勾选 `com.tianci.movieplatform`；hook 崩溃可 `adb shell am force-stop`/重启 system_server 恢复（注意仍可能需要用户在场）。

### Phase 7：真机测试与回滚清单

**测试前备份（示例，按需执行并保存到分析机）**：
```bash
adb -s 192.168.3.9:5555 shell "su -c 'pm path com.tianci.movieplatform'"
# 已备份: 01_movieplatform/com.tianci.movieplatform_V7.95.615.apk (MD5 1616ee1f25903e975c80822b79fa3031)
adb -s 192.168.3.9:5555 shell "su -c 'tar cf - -C /data/user/0 com.tianci.movieplatform' > mp_data_backup.tar"
adb -s 192.168.3.9:5555 shell "su -c 'getprop | grep persist.service.model'"
adb -s 192.168.3.9:5555 shell "dumpsys meminfo com.tianci.movieplatform" > baseline_meminfo.txt
```

**验收标准（与用户确认）**：
- 按遥控 HOME：进入应用商店/或轻量壳目标页，无黑屏/闪退/ANR；
- HDMI 插入/切信源/退出信源返回桌面正常；`com.coocaa.action.SWITCH_SOURCE_OVER` 后仍回到预期界面；
- 设置仍可进入（`android.settings.SETTINGS`、`android.settings.SOURCE_RENAME`）；
- 遥控物理按键/语音/蓝牙不退化；
- `dumpsys meminfo` 对比目标进程 PSS 下降，且系统无新增 LMK；
- 重启一次（需用户同意）后仍正常，root 仍在。

**常见应急恢复**：
- 前台卡住/桌面坏了：先 `adb shell` 能连则 `am start -n com.skyworth.setting/.module.main.MainProxyActivity` 或
  `am start -n com.tianci.appstore/...`（入口名先查 dumpsys）打开设置/商店；`input keyevent 3` 试 HOME。
- system_server 卡死：`su -c 'kill -9 $(pidof system_server)'`（约 12s 恢复，不会整机重启）。
- 恢复 movieplatform 更新版：把仓库 `com.tianci.movieplatform_V7.95.615.apk` 放回 `/data/local/tmp`，`su -c 'cp ... /data/app/com.tianci.movieplatform-uA8YuoWMt4wZFnDgWIRwBQ==/base.apk'` 并恢复属主/权限；或恢复备份的 tar；必要时 `pm install -r`（若签名一致）。
- 实在无法恢复桌面：`am start` 进设置或请用户决定是否恢复出厂（**禁止擅自恢复出厂/清数据**）。

---

## 6. 设备操作备忘（Git Bash / adb）

```bash
# Git Bash 下操作设备 /system、/data 路径前必须关闭路径转换
export MSYS_NO_PATHCONV=1

# 连接与 root
adb connect 192.168.3.9:5555
adb -s 192.168.3.9:5555 shell "su -c 'id'"

# 取二进制文件（不要用 shell cat，会被 CRLF 污染）
adb -s 192.168.3.9:5555 exec-out su -c 'cat /path/to/file' > local_file
# 取目录：设备 toybox tar + 流式
adb -s 192.168.3.9:5555 exec-out su -c 'tar cf - -C /data/user/0/com.tianci.movieplatform files' > files.tar

# 常用只读查询
adb -s 192.168.3.9:5555 shell "dumpsys activity activities | grep -E 'mResumedActivity'"
adb -s 192.168.3.9:5555 shell "getprop | grep persist.service.model"
adb -s 192.168.3.9:5555 shell "dumpsys meminfo com.tianci.movieplatform"
adb -s 192.168.3.9:5555 shell "ps -A | grep -E 'movieplatform|appstore'"
adb -s 192.168.3.9:5555 shell "am force-stop com.tianci.movieplatform"
adb -s 192.168.3.9:5555 shell "input keyevent 3"   # HOME

# 注意设备 toybox 限制
# - dd 不支持 1M 单位 / conv=fsync：用 bs=1048576 再 sync
# - sort 不支持 -h；find -exec 可能受环境限制
```

- 设备时间快 14 小时；看 logcat/dmesg 时间要减 14h。
- 应用层 `dumpsys package` 等已离线保存于仓库，优先看离线文件减少真实设备操作。
- 如 ADB 断开或超时：先确认电视上「ADB 调试」开关与 IP（路由器可能换 IP），不要臆测设备刷机/重启。

---

## 7. 操作红线（务必遵守）

1. **不要刷写/修改 boot、recovery、system、vbmeta 等分区**；当前 boot 是原厂、recovery 为 Magisk 修补（root 依赖）。任何涉及分区的实验一律先问用户。
2. **不要恢复出厂/清用户数据/清除包管理数据**；不要卸载或禁用核心包：`com.tianci.movieplatform`（在替代桌面验证通过前）、`com.skyworth.setting`、`com.coocaa.os.service`、`com.tianci.system`、`com.skyworth.tv`、`com.tianci.appstore`、`com.coocaa.safelauncher`。
3. 不要盲目重启设备：随机整机重启本身是未结案问题；重启前确认用户知情。system_server 软重启可解决 InputReader 假活且保留现场。
4. 不要长时间/高频率抓 logcat/dmesg 或跑内存压测（1GB 内存易触发 LMK，影响用户看电视）；需要时短时采集。
5. 逆向、反编译、重打包都在分析机进行；**不要往电视上安装分析工具**。
6. 做任何写入/停用/替换前：先说明改什么、如何回滚，获得用户明确同意（前序用户偏好：先出方案、先可逆验证、中文汇报、操作要记录）。
7. 涉及账号 token、`shared_prefs`、`databases` 等个人数据：如非必要不要拉取；必须拉取时不要上传到公开仓库。
8. GitHub 仓库是公开的：不要再往仓库里放个人数据、平台密钥、账号 cookie、未脱敏的内网信息。

---

## 8. 给接手 Agent 的交付要求

- 一份中文分析报告：入口路由结论、`persist.service.model.*` 机制结论、插件减重评估、方案对比与推荐。
- 若做了设备实验：基线 vs 改后数据（PSS、`am_low_memory` 计数、前台 Activity、HOME/信源测试结果）、已执行的每一步命令、回滚是否验证过。
- 若产出模块/修改版 APK：源码/产物位置、安装与卸载命令、依赖的 Magisk/LSPosed 状态、已知风险。
- 遇到不确定/不可逆操作：停下并向用户确认，不要自行继续。

---

## 9. 前序已停用/已改动项目（交接前状态，勿重复误操作）

- 已停用：`com.skyworth.angel.voice`、`com.coocaa.teampresent`、`com.android.bluetooth`、`com.tianci.ad`（恢复：`pm enable <pkg>`）。
- `boot` 已刷回原厂（Magisk 仍在 recovery）。
- Magisk 模块：`huwen_wake_kill`（语音唤醒补丁）、`zygisk_lsposed`（LSPosed 已装、当前无模块）。
- 未部署：按键失联监测/自愈脚本、movieplatform 替换验证。
- 前期日志采集任务已停止，路径仅作参考：`H:\sys\log\`（旧 logcat/dmesg、`teampresent.apk` 等；如该盘不在你的环境则忽略）。
