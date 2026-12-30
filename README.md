# 游城拓荒：铸基者

**一个人，也能开四人局。** 在八个回合里，驾驶陆行舰穿过山口，寻找矿场，建设一座能移动的城市。你可以和朋友同屏或联机，也可以随时挑上三名电脑对手，离线开局。

[![游城拓荒：铸基者 v1.3.0「一人成局」实机宣传片](media/NomadCity-TheFounders-v1.3.0-Cover.jpg)](https://github.com/2306345203YH/NomadCity-TheFounders/releases/download/v1.3.0/NomadCity-TheFounders-v1.3.0-PV-720p.mp4)

**[下载 Windows x64 安装包（771 MB）](https://github.com/2306345203YH/NomadCity-TheFounders/releases/download/v1.3.0/NomadCity-TheFounders-v1.3.0-Windows-x64-Setup.exe)**　·　[更新说明](https://github.com/2306345203YH/NomadCity-TheFounders/releases/tag/v1.3.0)　·　[56 秒实机 PV · 1080p](https://github.com/2306345203YH/NomadCity-TheFounders/releases/download/v1.3.0/NomadCity-TheFounders-v1.3.0-PV-1080p.mp4)　·　[720p](https://github.com/2306345203YH/NomadCity-TheFounders/releases/download/v1.3.0/NomadCity-TheFounders-v1.3.0-PV-720p.mp4)　·　[反馈问题](https://github.com/2306345203YH/NomadCity-TheFounders/issues)

## v1.3.0「一人成局」

红队电脑刚在 F1 和 E1 放下两枚影响力，又借罗德岛的特效占住了通往蓝队的 R2 山口。现在轮到你带领蓝队行动。先争山口，还是先建厂？

| 玩法 | 怎么开局 |
| --- | --- |
| 本地人机 | 选择 2–4 队，点击颜色切换真人或电脑。新手、标准、专家三档可选，最多三名电脑。 |
| 本地同屏 | 两到四人共用一台电脑，按界面提示轮流操作。 |
| 真人联机 | 房主和访客使用相同版本，连接同一个中继，以房间号加入。支持局域网和自建公网中继。 |

## 第一次玩

1. 从 [Releases](https://github.com/2306345203YH/NomadCity-TheFounders/releases) 下载文件名以 `Windows-x64-Setup.exe` 结尾的安装包，安装后从桌面或开始菜单启动。无需另装 Unity、Node.js 或 Java。
2. 选「基础版」和「本地人机对战」。第一次可以用红队对蓝队，选「新手」熟悉规则，再指定先手。
3. 按右侧提示选择绿色起点，处理入场事件。需要看清牌面时点击卡牌。电脑行动时可以暂停、加速、切换视角或查看最近行动。
4. 离开前点「保存人机局」，下次从主菜单继续。人机和同屏使用各自的手动存档。

<details>
<summary>企业扩展里怎么招募干员？</summary>

开一局「企业扩展 · 16 张干员」。初始候选有罗德岛时选它，在行动中通过「企业合作 / 干员特派」提高合作等级。罗德岛到达 3 级、5 级时各触发一次特派。

双人局最多看三张，三到四人局最多看两张。招募一名干员后，公开移出一张角色牌。也可以把全部候选洗回去，获得 1 分。企业牌堆含 8 张原有干员牌与 8 张第三方干员牌。本版不含感染者扩展。

</details>

<details>
<summary>如何和朋友联机？</summary>

局域网内由一位玩家运行开始菜单中的「启动局域网服务」。所有人填入运行中继的电脑的局域网 IPv4 地址，默认端口为 `7777`。房主建房，其他人按房间号加入。使用自建公网中继时，改填该中继的地址与端口。联机房间仅支持真人。

想先在一台电脑上试一试，可以运行「本机联机测试」，两个窗口均使用 `127.0.0.1` 和端口 `7777`。

</details>

## 当前版本说明

- Windows x64 安装包未做数字签名。下载后可按发布页的 SHA-256 清单核对文件。
- 企业扩展中，「山」的计谋和「玛恩纳」的部分合作、费用及奖励结算与牌面说明仍有差异。真人和电脑使用同一套结算逻辑。
- 遇到问题时，欢迎在 [Issues](https://github.com/2306345203YH/NomadCity-TheFounders/issues) 附上游戏版本、对局模式、队伍数量、出错前的操作和截图。请遮挡私人信息。

## 素材与致谢

本项目是基于《明日方舟》桌游的非官方同人作品，仅供非商业交流。本仓库用于发布 Windows 客户端、宣传片和使用说明。

感谢 [Tabletop Simulator 创意工坊模组](https://steamcommunity.com/sharedfiles/filedetails/?id=3064722448) 及第三方干员牌作者。角色素材来自 [Ark-Models](https://github.com/isHarryh/Ark-Models)，动态表现参考 [Ark-Pets](https://github.com/isHarryh/Ark-Pets)。原作、美术、卡牌和角色素材归各自权利人所有。详细说明随游戏提供。
