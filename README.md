# 圣斗士星矢 · 银河擂台（手机版 v1.0）

单机横版动作 RPG 的 **Android APK**。原生 Android WebView 外壳 + 全屏 HTML5 Canvas 游戏引擎，离线运行、无需联网。
素材（BGM 12 首、技能配音 36 条、方正隶书字体）取自《圣斗士星矢OL》神话天琴客户端；角色、场景、特效、音效均为程序化绘制/合成。

## 📥 下载安装

- 到本仓库 **Releases** 页面下载：`SaintSeiya-GalaxyArena-v1.0.apk`（约 38.5 MB）
- 或直接访问：<https://github.com/Qazwesrd/seiyaol/releases/latest>
- 系统要求：Android 6.0（API 23）及以上，横屏；安装时需允许“安装未知来源应用”
- 包名 `com.tianqin.saintseiya` · 版本 1.0 · 已使用 v1/v2/v3 签名

## 🎮 玩法内容

| 模块 | 内容 |
| --- | --- |
| 职业 | **38 名可选圣斗士**：5 青铜（星矢/紫龙/冰河/瞬/一辉）+ 12 黄金 + 17 黑暗圣斗士（独立职业，暗蚀被动 10% 吸血、暗紫材质与紫色技能特效）+ 4 神明（鸿钧/萨图恩/柯罗诺斯/阿普斯，通关终章或 GM 解锁） |
| 技能 | 每人 4 个主动技能（弹幕 / 光束 / 突进 / 升龙 / 多段 AOE / 领域 / 增益 7 种类型）+ 普攻三段连击 + 闪避（无敌帧）+ 小宇宙爆发（满 100% 后 10 秒伤害 ×1.5、冷却加速） |
| 连招编辑 | 每个职业可编排最多 6 步连招（普攻/技能 1-4 任意组合），战斗中一键自动释放 |
| 关卡 | 5 章：银河竞技场（卡西欧士）→ 死亡皇后岛（暗黑凤凰·吉鲁提）→ 圣域十二宫（双子座·撒加）→ 冥界·哈迪斯城（天猛星·拉达曼迪斯）→ 极乐净土（黑暗之神·阿普斯）。每关 2-3 波杂兵 + Boss，Boss 拥有扇形横扫 / 落点重砸 / 直线冲锋 / 三连弹 / 召唤 / 狂暴新星等招式与红色地面预警 |
| Boss | 独立血条、狂暴阶段（血量 <40% 加速并追加新星技能）、出场切歌 |
| 成长 | 通关升级（最高 Lv.99，生命 +9%/级、攻击 +7%/级、速度 +0.4%/级），解锁下一关；通关终章解锁四位神明；本地存档（localStorage） |
| GM | 标题界面「GM 调试」：无敌 / 技能无冷却 / 一击必杀 / 解锁全部关卡 / 解锁四位神明 / 等级 +1、+5 / 清空存档 / 战斗内 GM 悬浮球；暂停菜单与悬浮球可即时：小宇宙全满、秒杀全场、生命回满、等级 +1 |

## 🕹️ 操作

- **触屏**：左下虚拟摇杆移动；右下 8 键轮盘——大金键普攻（可按住连打）、4 个技能键（带冷却遮罩与倒计时）、闪避、爆发（小宇宙满时脉冲发光）、连招
- **键盘**（桌面调试）：`WASD/方向键` 移动，`J/空格` 普攻，`1-4` 技能，`K/Shift` 闪避，`L` 爆发，`C` 连招，`Esc` 暂停
- **安卓返回键**：战斗中打开/关闭暂停；菜单中逐级返回

## 📁 工程结构

```
seiya-mobile/
├─ app/
│  ├─ AndroidManifest.xml            横屏全屏、无 ActionBar、VIBRATE 权限
│  ├─ src/com/tianqin/saintseiya/MainActivity.java   WebView 外壳 + JS Bridge(震动/Toast/返回键)
│  ├─ res/                           mipmap 各密度图标、strings.xml
│  └─ assets/www/                    游戏本体（可独立在浏览器打开 index.html）
│     ├─ index.html / style.css      HUD、8 键轮盘、标题/选人/选关/连招/GM/暂停/结算界面
│     ├─ js/data.js                  数据表：38 职业 × 4 技能、5 关卡、Boss、主题
│     ├─ js/engine.js                视图/主循环/玩家操作/技能释放/闪避/爆发/连招
│     ├─ js/combat.js                伤害、特效、弹道、领域、敌人 AI、波次、Boss 招式、HUD 数据
│     ├─ js/render_bg.js             菜单动画背景 + 5 套主题场景（角斗场/火山岛/圣域/冥界/极乐净土）
│     ├─ js/render_actors.js         程序化角色绘制（21 种星座盔饰/披风/翅膀/光环）、弹道与粒子
│     ├─ js/audio.js                 BGM 淡入淡出、配音播放池、WebAudio 合成 19 种音效
│     ├─ js/app.js                   存档、界面流程、HUD 增量刷新、摇杆/键盘输入、GM
│     ├─ js/voices_gen.js            技能名 → 语音文件映射
│     ├─ audio/bgm/*.ogg             12 首客户端 BGM
│     ├─ audio/voice/m_01..36.ogg    36 条客户端男性技能语音
│     └─ fonts/fzlbjw.ttf            方正隶书简体
├─ art/icon-512.png                  512px 图标
├─ build.ps1                         一键构建脚本（aapt2 → javac → d8 → zipalign → apksigner，无 Gradle）
├─ keystore/seiya-release.keystore   发布签名（口令 seiya2024cn，别名 seiya）
└─ dist/SaintSeiya-GalaxyArena-v1.0.apk
```

## 🔨 重新构建

需要 JDK 17 与 Android SDK（platforms;android-34、build-tools;34.0.0），脚本默认读取 `ANDROID_SDK_ROOT` / `JAVA_HOME`，否则使用 `E:\AndroidBuild\sdk` 与 `E:\AndroidBuild\jdk\jdk-17.0.21.1+2`：

```powershell
pwsh -File build.ps1
```

脚本会清理并重建 `build/`，最终产物输出到 `dist/SaintSeiya-GalaxyArena-v1.0.apk`，随后自动执行 `apksigner verify` 与 `aapt2 dump badging`。
注意：脚本会把 Windows 下 aapt2 写入的反斜杠 asset 路径统一改写为正斜杠，否则 Android AssetManager 无法加载 `file:///android_asset/www/...`。

## ✅ 已验证 / ⚠️ 未验证

- 已验证（Chrome 无头浏览器 + 从成品 APK 解包出的 assets 跑自动化测试，0 错误）：
  - 标题 → 选人（4 页签：青铜 5 / 黄金 12 / 黑暗 17 / 神明 4，未解锁锁定）→ 连招编辑 → 选关（未解锁锁定）→ 战斗 → 结算 → 下一关 全流程
  - 真实战斗模拟：移动、普攻、技能、闪避、连招、小宇宙爆发、受击、击杀、Boss 出场、胜利、失败、暂停/恢复/退出
  - 38 个职业 × 各自 4 技能 + 普攻 + 闪避 + 爆发 + 连招，以及 5 个主题场景 / 5 个 Boss 的全部招式循环
  - 存档读写、解锁进度、GM 全部开关与作弊按钮
  - APK 签名校验（v1/v2/v3 通过）、`classes.dex` 与 71 个 zip 条目（12 BGM + 36 语音 + 字体 + 全部脚本）存在且路径规范
- 未验证：**没有在真机或模拟器上安装运行**（构建环境无 Android 设备/模拟器）；WebView 真机上的音频首次解锁、震动、返回键行为依据标准 WebView API 实现，但未经真机实测。

## 📌 范围说明（与 v1.5 项目文档的差距）

本 APK 是**可玩成品 MVP**，聚焦“选职业 → 打关卡 → 打 Boss → 成长解锁”的核心横版动作循环：

- 已实现：38 职业（5+12+17 黑暗+4 神明）、每人 4 技能 + 被动/爆发、5 关 + 5 Boss + 杂兵 4 类、连招编辑器、GM 面板、本地存档、客户端 BGM/语音/字体
- 未实现（v1.5 文档中其余规划）：完整 146 职业（额外普通职业与更多神明）、328 套圣衣/108 冥衣的独立外观与切换、星魂/神器/守护星系统、圣衣与星座养成、剧情对话与过场、5 章之外的扩展关卡
- 客户端 `.pck` 包内的 3D 模型与贴图未解包使用（`bin\seiya.exe` 被 Windows Defender 拦截无法读取），角色为**原创化星座圣斗士风格**的程序化矢量绘制，不复刻官方立绘
- 语音仅打包客户端男声 36 条；女声包未包含
- 平衡性为初版数值，未做长时间真机手感调优
