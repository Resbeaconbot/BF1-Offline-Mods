# 战地 1 离线版模组

选择想玩的模组，点击表格里的文件链接即可下载。**赛马娘两个版本二选一**。七枪、零式和卡利欧波均可独立安装，无需安装旧版。

| 模组 | 版本 | 下载 | 说明 |
| --- | --- | --- | --- |
| 赛马娘士兵 · 有裙摆物理 | 1.0.8 | [FBMOD · 855.7 MiB](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/download/uma-v1.0.8/BF1-Uma-Soldiers-1.0.8-Skirts.fbmod) | 第三人称可见裙摆物理 |
| 赛马娘士兵 · 无裙摆物理 | 1.0.4 | [FBMOD · 760.6 MiB](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/download/uma-v1.0.8/BF1-Uma-Soldiers-1.0.4.fbmod) | 与 1.0.8 二选一 |
| 七枪全地图版 | 0.5.0 | [7Z · 1.97 GiB](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/download/seven-weapons-v0.5.0/BF1-Offline-SevenWeapons-AllMaps-0.5.0.7z) | 含 DLC 在内共 32 张多人地图 |
| 零式五二型 | 0.1.8 | [FBMOD · 77.4 MiB](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/download/zero52-v0.1.8/BF1-Offline-Zero52-BomberKiller-0.1.8.fbmod) | 战斗机 → 轰炸机杀手 |
| T-34 卡利欧波 | 0.1.23 | [FBMOD · 83.0 MiB](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/download/calliope-v0.1.23/BF1-Offline-T34-Calliope-FT17-0.1.23.fbmod) | 轻型坦克 → 轻型近距离支援坦克 |

## 安装

1. 退出游戏。七枪需要先用 7-Zip 解压，解压后的文件约 4.89 GB。其他下载项可直接导入。
2. 打开 BF1 离线模组管理器，点击「添加模组」，选择下载或解压得到的 `.fbmod` 文件。
3. 勾选需要的版本，点击「启动离线版」。更换同一模组的版本时，先取消勾选旧版。使用七枪全地图版时，请同时停用三枪整合包和七枪亚眠版。

## 七枪替换对照

配装界面沿用 BF1 的武器名称。两款歼灭者对应的武器不同，请留意型号。

| 兵种 | 在配装界面选择 | 游戏中使用 |
| --- | --- | --- |
| 突击兵 | MP 18（壕沟战） | MP28 |
| 突击兵 | 歼灭者（壕沟战） | 二式冲锋枪 |
| 突击兵 | 歼灭者（冲锋） | M1928A1 |
| 突击兵 | Ribeyrolles 1918（原厂） | ZK-383 |
| 突击兵 | Hellriegel 1915（原厂） | 索米 KP/-31 |
| 医疗兵 | 费德洛夫自动步枪（壕沟战） | AEK-971 |
| 支援兵 | Parabellum MG14/17（轻量化） | MG42 |

## 零式五二型

在有战斗机的地图选择「轰炸机杀手」。按默认键位，`1` 选择机枪，`2` 加速，`3` 快速修复，`4` 切换到火箭后再按鼠标左键发射。

0.1.8 调整了机身涂装、近处机枪声和机内外高转速引擎声。共用高转速音轨的其他战斗机配装也会听到新声音。飞行和操控配置沿用 0.1.7。本版已通过离线文件与缓存校验，尚未实飞验收。

## T-34 卡利欧波

选择「轻型坦克 → 轻型近距离支援坦克（FT-17）」，认准车顶的火箭架。**右下角只显示四格，按 `5` 可切换 75 毫米主炮。** `1` 为 60 发 M8 火箭，左右交替四连发，`2` 为同轴机枪，`3` 快修 30 点，`4` 释放烟雾。按 `C` 切换车内外视角，右键开镜。

其他 FT-17 配装也会受到共用车身和装甲改动的影响。建议先在西奈沙漠征服模式下单独启用。打包时已通过文件与部署缓存校验，本版尚未完成实机复测。

## 发布记录与校验

[赛马娘两个版本](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/tag/uma-v1.0.8) · [七枪全地图版](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/tag/seven-weapons-v0.5.0) · [零式五二型](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/tag/zero52-v0.1.8) · [T-34 卡利欧波](https://github.com/Resbeaconbot/BF1-Offline-Mods/releases/tag/calliope-v0.1.23) · [SHA-256 校验值](SHA256SUMS.txt)

校验表包含五个下载文件和七枪解压后的 `.fbmod`。Windows 用户可用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 检查下载是否完整。
