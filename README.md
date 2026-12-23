# Kaiden Fitterer Death Sound for Unturned

Two independent client modules by **MCpurple2**. Install either one or both.  
两个独立的 Unturned 客户端音效模块，可以单独安装，也可以同时使用。

**v1.0.0 · Pre-release / 预发布**  
Compiled against Unturned 3.26.3.16. Tested with simulated game APIs. In-game playback and multiplayer behavior are unverified.  
已用 Unturned 3.26.3.16 程序集编译并通过模拟测试，尚未在单人或联机游戏中试听。

## Downloads / 下载

| Package | What you hear / 效果 |
| --- | --- |
| [Player](https://github.com/MCpurple2/Unturned-Kaiden-Death-Sound/releases/download/v1.0.0/KaidenPlayer-1.0.0.zip) | Your death plays at a fixed volume. Nearby players' deaths sound from their location. 自己死亡时音量不随镜头变化，其他玩家死亡时从现场传声。 |
| [Zombie](https://github.com/MCpurple2/Unturned-Kaiden-Death-Sound/releases/download/v1.0.0/KaidenZombie-1.0.0.zip) | Zombie deaths play positional audio. 僵尸死亡时从死亡位置传声。 |
| [Player + Zombie](https://github.com/MCpurple2/Unturned-Kaiden-Death-Sound/releases/download/v1.0.0/Kaiden-Player-and-Zombie-1.0.0.zip) | Both modules in one download. 同时安装两个模块只需下载这个合集。 |

[Release assets and checksums / 发布附件和校验值](https://github.com/MCpurple2/Unturned-Kaiden-Death-Sound/releases/tag/v1.0.0)

The embedded clip contains audio from a real violent incident, including a gunshot-like sound at the start. It plays regardless of the in-game cause of death.  
音频取自真实暴力事件，开头有类似枪响的声音。游戏中任何死因都会播放这一段。

## Installation

1. Exit Unturned. Download one of the three packages above. GitHub's automatic source archives contain documentation only.
2. Extract the ZIP. Copy the included module folder(s) into the game's `Unturned/Modules/` folder. Back up any previous version outside the game directory.
3. Start Unturned using Steam's option without BattlEye. Test in single-player first. Third-party anti-cheat disables module loading. Follow server requirements when joining multiplayer.
4. Check `Unturned/Logs/Client.log` for `[KaidenPlayer] 1.0.0 ready` or `[KaidenZombie] 1.0.0 ready`.

Only the local client hears the effect. Positional sounds fade out at about 32 m. No server module or extra audio file is required. To uninstall, exit the game and move the relevant module folder outside the installation.

## 安装与卸载

1. 退出 Unturned，下载上表中的一个安装包。GitHub 自动生成的 Source code 压缩包只包含说明文档。
2. 解压，把包内 `Modules` 下的模块文件夹复制到游戏的 `Unturned/Modules/` 目录。已有同名旧版时，先将它移到游戏目录外备份。
3. 在 Steam 选择不带 BattlEye 的启动方式，先进入单人地图测试。启用第三方反作弊时，游戏会禁用模块加载。联机时请遵守服务器要求。
4. 在 `Unturned/Logs/Client.log` 中搜索上方对应模块的 ready 记录。卸载时退出游戏并移走对应的模块文件夹即可。

声音仅在安装模块的客户端播放。空间音效在约 32 米外静音，无需服务端安装或另配音频文件。

```text
Unturned/Modules/
├── KaidenPlayer/
│   ├── KaidenPlayer.module
│   ├── KaidenPlayer.dll
│   └── English.dat
└── KaidenZombie/
    ├── KaidenZombie.module
    ├── KaidenZombie.dll
    └── English.dat
```

[Official module documentation / 官方模块文档](https://docs.smartlydressedgames.com/en/latest/servers/modules.html)

## Audio / 音频

Audio source: [Kaiden Scream on Myinstants](https://www.myinstants.com/en/instant/kaiden-scream-33600/). Each DLL embeds the same 2.19-second mono clip with peak limiting. The original recording's redistribution rights have not been verified.  
两个 DLL 内嵌相同的 2.19 秒单声道片段，已做峰值限制。原始录音的再分发授权尚未核实。

