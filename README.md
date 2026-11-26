# 碧蓝航线 Live2D 创意工坊版

本仓库维护《碧蓝航线》的 Live2D 创意工坊 WPK。按角色查看可下载的版本和交互说明。[GitHub 发布](https://github.com/jiangyunxi222/AzurLaneLive2D-Workshop/releases)

## 角色下载

| 角色 | 工坊包 | 交互 |
| --- | --- | --- |
| 明石 | [LuvPetTool 版](https://github.com/jiangyunxi222/AzurLaneLive2D-Workshop/releases/download/azurlane-qa-1/AzurLane-Mingshi-LuvPetTool.wpk) · [EX Studio 版](https://github.com/jiangyunxi222/AzurLaneLive2D-Workshop/releases/download/azurlane-qa-1/AzurLane-Mingshi-EXStudio.wpk) | 可从动作列表播放摸头 |
| 埃吉尔、安克雷奇及其余 8 个样本 | [第二批 WPK](https://github.com/jiangyunxi222/AzurLaneLive2D-Workshop/releases/tag/azurlane-qa-2) | 可从动作列表播放摸头 |

在模型导入界面选择下载的 `.wpk` 文件。两批工坊包均已在 LuvPet Windows 和 Android 15 模拟器验证显示与摸头动作。Live2DViewerEX 独立客户端的导入仍待复测。

## 打包资料

LuvPetTool 版直接由模型素材打包。EX Studio 版由 EX Studio 导出 LPK，再由 LuvPetTool 封装为 WPK。[制作配置](packaging.json)记录模型入口及 WPK 的 SHA-256。

## 素材来源

素材来自 [bungaku-moe/AzurLaneLive2D](https://github.com/bungaku-moe/AzurLaneLive2D)，对应提交为 [`5435d97`](https://github.com/bungaku-moe/AzurLaneLive2D/tree/5435d971c655ff6f2efb40d13de33e815fe6c199)。
