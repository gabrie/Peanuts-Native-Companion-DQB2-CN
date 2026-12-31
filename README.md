# Dragon Quest Builders 2 — Peanuts Native Companion (HK, Chinese)

《勇者斗恶龙 创世小玩家2》港版下屏 companion，适配 Lite+ 下屏 1280×960，界面汉化。

- 游戏：Dragon Quest Builders 2 港版，TitleID `01001C500E72E000`，版本 1.7.3
- Companion 版本：1.0.4
- 宿主：Peanuts Native 0.2.2.11 或更新（宿主需含港版支持；companion 不打进 APK，单独安装 zip）
- 基于官方 igawa6/eden-duo-companions 的欧版 companion（010042000A986000）适配港版编号与下屏尺寸，名词按游戏官方中文，模块改动见 `source/`

## 安装

把 zip 放到设备 `Download/Companion/`，在 Peanuts 里用 Install from file 安装。文件名不要改，宿主靠官方文件名识别安装状态：

`01001C500E72E000-DragonQuestBuilders2-1.0.4.dsmod.zip`

仓库里存的是分片 base64 文本（连接器只能传文本且单次有大小上限），还原：

```sh
cat 01001C500E72E000-DragonQuestBuilders2-1.0.4.dsmod.zip.b64.part* | base64 -d > 01001C500E72E000-DragonQuestBuilders2-1.0.4.dsmod.zip
sha256sum 01001C500E72E000-DragonQuestBuilders2-1.0.4.dsmod.zip
# d976b3fd5a13021b48489198569d66748d92fd3d3d989b9de63ca2fcfdfc8c15
```

zip 大小 8,408,460 字节。

## 已知限制

- 搜索页是英文 QWERTY 键盘，不能直接搜中文道具名（无拼音搜索）。

## 源码与许可

`source/` 是相对官方 companion 源码（igawa6/eden-duo-companions）的模块改动：港版编号入口、中文道具名 UTF-8 接受、汉化字符串；`source/dqb2-hk-cn.patch` 是完整 diff。清单、字体图集与背景图在 zip 内。GPL-3.0，见 LICENSE。包内另含 Exo 2 字体许可文件。

## 遇到的问题与解决（2026-12-23 补记）

- **港版无官方 companion、宿主无档案**：官方只有欧版（010042000A986000），港版（01001C500E72E000）宿主连档案都没有。宿主侧新增港版档案并加入发布列表（fork 仓库提交，宿主 0.2.2.11 起）；companion 以欧版官方包为底适配港版编号与 1280×960 下屏。
- **进游戏黑屏**：着色器库缺 6 个运行时 GLSLC 着色器（0 draws）。在设备上用 DM_GLSLC_CAPTURE 捕获、重新 split（2101→2107）、重打包后正常进游戏，下屏全屏显示。
- **中文道具名变编号（原 companion 的 bug）**：防具名显示为「Item 2060」一类编号。根因是模块 `Clean()` 拒绝非 ASCII 字符，中文名被丢弃。修为接受 UTF-8 后中文名正常。此修改在 `source/dqb2-hk-cn.patch` 与 `source/native/`。
- **字体**：Noto Sans CJK Bold 图集 6144×6402、9,568 字，full-cell 记录。
- **中文偏低不对齐（1.0.2 → 1.0.3）**：多数按钮/UI 上中文字坐得偏低。根因是字体图集基线（full-cell 记录的 bearing 口径）整体偏低；全局重绘图集并对齐背景标签后基本正常。
- **已知限制**：搜索页英文 QWERTY 键盘不能搜中文名，无拼音搜索（未修）。


## 完整源码（2026-12-24）

此前仓库只有成品包和部分源码记录，克隆下来编不了。现已补齐完整源码：
`source/` 下含 `native/`、`tools/`、`packages/DragonQuestBuilders2/`、`docs/`
（上游 igawa6/eden-duo-companions 基线 `c5d8cb7` 加本汉化/适配改动），
只收源码、不收编译过程文件。构建命令见 `source/BUILD.md`，
克隆后按命令可直接编译出 `01001C500E72E000.so`（已实测）。
Ubuntu 本地源码文件夹与本仓库 main 一致。

## 1.0.4（2026-12-31，Gabrie 实机验过正常）

- **HP 超上限下屏卡「正在找你的建造者」（官方 1.0.1 修复移植）**：官方 companion 1.0.1（2026-12-26）修了存档 HP 被加成抬到基础上限以上（如 31/28）时下屏找不到建造者的问题；港版 1.0.3 缺此修复。根因在模块 dqb2_reader.cpp 的 Validate：acquiring 时拒绝 hp 大于 max_hp，这类存档永远过不了校验。1.0.4 删掉这一条拒绝（保留 hp<1 与坐标全零的拒绝），与官方 1.0.1 行为一致；血条仍按基础上限显示（官方同款小问题，未改）。
- **测试夹具修正**：reader 测试还停留在欧版 TitleID/build-id 与英文预期，之前根本跑不过。改到港版（01001C500E72E000 / build-id 173D12A38E962813）与汉化预期，并加 HP 31/28 回归用例，reader 测试 126 项全过。
- 成品以 1.0.3 为底只换两个新编模块、版本号与校验和；仓库分片已更新为 1.0.4 包。
