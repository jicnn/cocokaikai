# 创维电视（192.168.3.9 / 1AA81_P3H / Android 9）影视平台相关组件与接口归档

提取时间：2026-12-23 09:13–09:25（本机时间）
来源设备：`192.168.3.9:5555`（Skyworth，Android 9，armeabi-v7a，Magisk root 在 recovery）

> 本次只做「原样提取 + 系统组件元数据汇总」，未做任何反编译/逆向。
> 所有 APK/JAR/SO/ZIP 均为设备原文件；组件与接口信息来自设备 `dumpsys package`、`service list`、`dumpsys tv_input`。

## 目录结构

```
movieplatform/
├── 01_movieplatform/                 主程序
│   ├── com.tianci.movieplatform_V7.95.615.apk   当前生效版（/data/app，MD5 1616ee1f25903e975c80822b79fa3031）
│   ├── system_SkyMovie_V7.95.531.apk            系统内置旧版（/system/app/SkyMovie）
│   └── libs/                                    主程序 9 个 native 库
├── 02_plugins/                       Shadow 插件（播放器/业务插件）
│   ├── raw/                          设备下载的原始插件 zip（kumiao / own / plcollect，含 new/ 新版 plcollect）
│   ├── unpacked/UnpackedPlugin/      设备已解包的插件目录（含 oat odex/vdex 与全部 .so）
│   ├── unpacked_from_zip/            从原始 zip 解出的各插件 APK 与 config.json
│   └── configs/                      三个插件各自的 config.json
├── 03_hdmi_tvinput/                  HDMI / TV 信号源界面
│   ├── com.skyworth.tv_SkyTVUI_4.7.3.apk
│   ├── com.coocaa.tvmanager_SkyTVManager_1.9.59.apk
│   └── com.skyworthdigital.stb.dataprovider.apk
├── 04_settings_source/               设置 / 信源切换 / 快捷中心
│   ├── com.skyworth.setting_SkySetting_3.5.8.apk
│   ├── com.coocaa.os.softsettings.apk
│   ├── com.coocaa.os.service_CoocaaService.apk
│   └── com.skyworth.quickcenter.apk
├── 05_system_input/                  系统服务 / 输入法 / 桌面 / 账户
│   ├── com.tianci.system_SkySystemService.apk
│   ├── com.skyworth.tianciime.apk
│   ├── com.coocaa.safelauncher.apk
│   └── com.tianci.user.apk
├── 06_store_voice_present/            应用商店 / 语音 / 投屏会议
│   ├── com.tianci.appstore_SkyAppStore_6.2.3.apk
│   ├── com.skyworth.angel.voice.apk
│   └── com.coocaa.teampresent.apk
├── 07_framework/                      框架与本地接口
│   ├── SkyTv.jar（TV SDK 接口类，dex）
│   ├── SkyRM.jar + SkyRM.odex/vdex
│   └── native_interfaces/             libsky_hw_*.so（51 个信源/硬件平台适配）+ libCoocaaApiSDK.so
└── 08_interface_catalog/              组件与接口目录
    ├── 组件与接口清单.md
    ├── 文件清单.tsv
    ├── raw_package_dumps/*.txt        15 个包的 dumpsys package 原文
    ├── services.txt                   service list 原文
    └── tv_input.txt                   dumpsys tv_input 原文
```

## 包清单一览

| 目录 | 包名 | 版本 | APK 原路径 | 共享 UID | 作用 |
|---|---|---|---|---|---|
| 01 | com.tianci.movieplatform | V7.95.615(pub_2610131511) | /data/app/com.tianci.movieplatform-uA8YuoWMt4wZFnDgWIRwBQ==/base.apk | android.uid.system (1000) | 影视桌面/播放主程序（当前生效） |
| 01 | com.tianci.movieplatform | V7.95.531(pub_2604171833) | /system/app/SkyMovie/SkyMovie.apk | 1000 | 系统内置旧版备份 |
| 03 | com.skyworth.tv | 4.7.3.2026010615 | /system/app/SkyTVUI/SkyTVUI.apk | 1000 | 电视/HDMI 信号源界面（SkyTVMainActivity 等） |
| 03 | com.coocaa.tvmanager | 1.9.59.2026011715 | /system/app/SkyTVManager/SkyTVManager.apk | 1000 | TV 管家（清理/加速/应用管理） |
| 03 | com.skyworthdigital.stb.dataprovider | 1.0 | /system/app/StbDataProvider/StbDataProvider.apk | 1000 | 机顶盒/频道数据提供 |
| 04 | com.skyworth.setting | 3.5.8.2026041911 | /system/app/SkySetting/SkySetting.apk | 1000 | 系统设置（含信源重命名） |
| 04 | com.coocaa.os.softsettings | V2.5.2(rel_2411251656) | /system/app/SoftwareSettings/SoftwareSettings.apk | 1000 | 软件设置（含信源切换页面 SwitchSourceActivity） |
| 04 | com.coocaa.os.service | v1.0.97_2512241615 | /system/app/CoocaaService/CoocaaService.apk | 1000 | 系统常驻服务（含 SourceService） |
| 04 | com.skyworth.quickcenter | 1.4.71 | /system/app/SkyQuickCenter/SkyQuickCenter.apk | 1000 | 快捷中心/快捷面板 |
| 05 | com.tianci.system | 9.4.108.2025121810 | /system/app/SkySystemService/SkySystemService.apk | 1000 | 系统服务（SystemContentProvider、SysTVContentProvider） |
| 05 | com.skyworth.tianciime | 3.2.25 | /system/app/SkyTianciIME/SkyTianciIME.apk | 10025 | 输入法（TianciImms） |
| 05 | com.coocaa.safelauncher | 1.1.11(rel_2410292009) | /system/app/SafeLauncher/SafeLauncher.apk | 1000 | 安全桌面/兜底 Launcher |
| 05 | com.tianci.user | V5.0.26(rel_2609071128) | /data/app/com.tianci.user-3XGUNrECVKaX4Ukzf28jGg==/base.apk | 10025 | 账户服务 |
| 06 | com.tianci.appstore | 6.2.3.031715[CC] | /system/app/SkyAppStore/SkyAppStore.apk | 1000 | 应用商店 |
| 06 | com.skyworth.angel.voice | 2.1.2.090820[Core] | /system/app/SkyAngelVoice/SkyAngelVoice.apk | 1000 | 语音识别/唤醒（已停用） |
| 06 | com.coocaa.teampresent | V3.0.4(rel_2602031139) | /data/app/com.coocaa.teampresent-R4JR42Aet4GwClFPO2XY9Q==/base.apk | 1000 | 投屏/远程会议组件（已停用） |

说明：15 个包中 13 个与 movieplatform 同属 `android.uid.system`（UID 1000）；输入法、账户服务为独立 UID。

## 插件（ShadowPlugin）一览

| 插件 | 版本线索 | 组成 | 配置 |
|---|---|---|---|
| plugin-kumiao | 2026-10-31 解包 | kumiao-player-plugin-release.apk（约 25MB，酷喵播放器）+ loader/runtime + 18 个 vdex/odex + 约 26MB .so | UUID C62B5795-3A66-4DB5-BAD4-B1D4DE4173CA |
| plugin-own | 2025-11-26 | own-player-plugin-release.apk（约 1.7MB，自研播放器）+ loader/runtime + oat | UUID D540AB43-2308-4258-A401-07BE1A1CEC6E |
| plugin-plcollect | 2026-08-28；raw/new 为 2026-09-20 新版 | plcollect-player-plugin-release.apk（约 0.46/0.55MB，采集插件）+ loader/runtime + oat | UUID 6ED71C82-9144-41CD-A42C-C2E24F88DA51 |

- 宿主的插件容器：`com.tencent.shadow.core.runtime.container.PluginContainerContentProvider`（见 movieplatform 清单）。
- 插件包名声明/白名单：`com.coocaa.player.plugin.api`、`com.coocaa.player.plugin.impl.plcollect`、`com.aios.plugin.*` 等（见 configs）。
- 插件运行数据/缓存未打包（`app_SGLib`、`ShadowPlugin_plugin-kumiao` 的缓存与 apas 策略文件，约 2MB，可另取）。

## 未提取项（按需再取）

- `/data/app/com.tianci.movieplatform-.../oat/arm/base.vdex`（77MB）、`base.odex`、`base.art`：编译产物，可由 APK 重新生成，未纳入。
- movieplatform 的 `shared_prefs`、`databases`、`files/bee_config`、`files/mmkv` 等运行数据（含账号/缓存信息，未纳入避免混入个人数据）。
- 其余同 UID 系统应用（如 SkyCast、SkyAppBrowser、SkyADService、CoGuide、主题包、Factory 等）与本次 HDMI/设置/影视主链路关系较弱，未纳入；如需可补提取。
- `libsky_hw_*` 覆盖多平台，本机（Amlogic）实际加载的具体版本需结合 `ro.board.platform`/hw 库确认；已全部保留 51 个适配库。

## 校验

- 全部 186 个文件、约 400MB；逐文件大小、MD5、SHA256 前 16 位见 `08_interface_catalog/文件清单.tsv`。
- 主程序 APK：50,486,173 字节，MD5 `1616ee1f25903e975c80822b79fa3031`（与设备 `/data/app/.../base.apk` 一致）。
- 原厂系统内置 SkyMovie.apk：49,451,152 字节，MD5 `ceac0be93989a4f157d1d474f7e5a925`。
- 更新版 TeamPresent：2,266,860 字节，MD5 `c90fd83a63bde68619e2dda01d6ad6d7`。
