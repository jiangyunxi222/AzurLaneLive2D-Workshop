# AzurLaneLive2D-Workshop

这个私有仓库记录《碧蓝航线》Live2D 素材的工坊制包流程和兼容性测试。每份测试记录对应一份原生工坊底包和实际验证过的客户端。

## 素材来源

- 上游为 [bungaku-moe/AzurLaneLive2D](https://github.com/bungaku-moe/AzurLaneLive2D)，当前使用 [5435d97](https://github.com/bungaku-moe/AzurLaneLive2D/tree/5435d971c655ff6f2efb40d13de33e815fe6c199)。
- Live2D 模型、贴图、动作及其衍生素材的权利归原始权利人。上游声明该项目未获得上海蛮啾、厦门勇仕或悠星的合作或背书。

## 制作和验收

1. 拉取对应模型目录的 Git LFS 运行素材，核对模型 JSON、MOC3、贴图、物理和动作引用。
2. 在 LuvPetTool 和 EX Studio 中分别从同一组素材制作原生工坊项目，记录导出的底包和使用的工具版本。
3. 在 Windows Live2DViewerEX 和 LuvPet 回读底包，验证显示、动作、原生交互和保存恢复。兼容性记录注明客户端、版本、样本和可重现步骤。
4. 需要 LuvPet 专属配置时，基于已验证底包另行生成带 `LuvPetConfig` 的副本，检查底包内容完整，并验证扩展读取失败时模型仍能载入。

## 明石 · 首批对照

| WPK | 制作方式 | LuvPet Windows | LuvPet Android 15 模拟器 |
| --- | --- | --- | --- |
| `AzurLane-Mingshi-LuvPetTool.wpk` | 由明石源 JSON 和运行素材直接出包 | 显示 16 项动作，摸头可播放 | 显示 16 项动作，摸头可播放 |
| `AzurLane-Mingshi-EXStudio.wpk` | EX Studio 导出 LPK，由 LuvPetTool 加工坊外层。内层 LPK 校验值相同 | 显示 16 项动作，摸头可播放 | 显示 16 项动作，摸头可播放 |

两份 WPK 使用 EX Studio 渲染的明石封面。独立的 ViewerEX 桌面客户端仍需补 WPK 导入复测，本机控制面板启动时报告连接错误。

[制作配置](packaging.json)记录原始模型入口、工具产物和发布附件的 SHA-256。原始工程与下载缓存保留在本地。
