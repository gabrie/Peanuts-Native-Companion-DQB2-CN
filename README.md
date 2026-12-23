# Dragon Quest Builders 2 — Peanuts Native Companion (HK, Chinese)

《勇者斗恶龙 创世小玩家2》港版下屏 companion，适配 Lite+ 下屏 1280×960，界面汉化。

- 游戏：Dragon Quest Builders 2 港版，TitleID `01001C500E72E000`，版本 1.7.3
- Companion 版本：1.0.3
- 宿主：Peanuts Native 0.2.2.11 或更新（宿主需含港版支持；companion 不打进 APK，单独安装 zip）
- 基于官方 igawa6/eden-duo-companions 的欧版 companion（010042000A986000）适配港版编号与下屏尺寸，名词按游戏官方中文，模块改动见 `source/`

## 安装

把 zip 放到设备 `Download/Companion/`，在 Peanuts 里用 Install from file 安装。文件名不要改，宿主靠官方文件名识别安装状态：

`01001C500E72E000-DragonQuestBuilders2-1.0.3.dsmod.zip`

仓库里存的是分片 base64 文本（连接器只能传文本且单次有大小上限），还原：

```sh
cat 01001C500E72E000-DragonQuestBuilders2-1.0.3.dsmod.zip.b64.part* | base64 -d > 01001C500E72E000-DragonQuestBuilders2-1.0.3.dsmod.zip
sha256sum 01001C500E72E000-DragonQuestBuilders2-1.0.3.dsmod.zip
# 1f1dfcae95c18c99aa83fb436e5b0154a5cb3a12f2e0b089f30da880b014c44f
```

zip 大小 8,406,702 字节。

## 已知限制

- 搜索页是英文 QWERTY 键盘，不能直接搜中文道具名（无拼音搜索）。

## 源码与许可

`source/` 是相对官方 companion 源码（igawa6/eden-duo-companions）的模块改动：港版编号入口、中文道具名 UTF-8 接受、汉化字符串；`source/dqb2-hk-cn.patch` 是完整 diff。清单、字体图集与背景图在 zip 内。GPL-3.0，见 LICENSE。包内另含 Exo 2 字体许可文件。
