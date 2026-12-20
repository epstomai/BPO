# 可选 MOD / Optional mods

[中文](#中文) · [English](#english)

## 中文

在启动器的 MOD 页里可以单独启用或停用。

### 社区 MOD

启动器不自带，需要自己下载。

| MOD | 作者 | 说明 | 下载 |
|-----|------|------|------|
| English 英文翻译 | BPO 作者 | English text for menus, story, items and quests: the community Blast Protocol translation, with the lines it was missing or that changed since (Season 7 story, new items and skills) translated for the current game. Only one translation can be on: turning this on turns the Chinese one off. 界面、剧情、道具和任务的英文翻译：以社区 Blast Protocol 英文版为底，补译了它缺少或已过时的内容（第 7 赛季剧情、新道具与技能等）。翻译同时只能开一个，打开它会关闭汉化。默认不启用。 | [english.zip](https://github.com/epstomai/BPO/raw/main/mods/english.zip) |
| 画面铺满窗口 | BPO 作者 | 去掉 16:9 黑边，游戏画面铺满任意长宽比的窗口或屏幕（宽屏、4:3、竖长都行）。野外界面会贴到对应的边：任务追踪靠右、底栏贴底、HP/受击提示/聊天设置等居中；启动/标题画面与指令菜单、对话框、通知等整页界面保持 16:9 排版居中显示并裁切边界防溢出。16:9 下与原版完全相同。配合「自由调整窗口大小」使用。默认不启用。 | [fill-window.zip](https://github.com/epstomai/BPO/raw/main/mods/fill-window.zip) |
| 自由调整窗口大小 | BPO 作者 | 窗口模式下拖动边框可以任意改变窗口宽高，不再锁定原来的长宽比。默认画面仍保持 16:9（多出部分是黑边）；想让画面铺满再启用「画面铺满窗口」。全屏/无边框不受影响。默认不启用。 | [free-resize.zip](https://github.com/epstomai/BPO/raw/main/mods/free-resize.zip) |
| HUD 隐藏 | BPO 作者 | 在 HUD 布局编辑（自定义 HUD）里，右键点击某个 HUD 块（小地图、任务、快捷环、技能栏、FPS 显示等）即可把它隐藏，再右键一次恢复显示。隐藏的块在编辑界面里以半透明显示，方便找回；游戏中完全不显示，位置与布局照旧保存。隐藏设置对所有角色生效，关闭本 MOD 即全部恢复显示。默认不启用。 | [hud-hide.zip](https://github.com/epstomai/BPO/raw/main/mods/hud-hide.zip) |
| 拍照模式增强 | BPO 作者 | 拍照模式两项增强：1. 相机移动距离不限制（原版只能离角色水平 10 米、上下 5 米内）；2. 截图去除水印（保存的截图不再叠加游戏水印）。主要给在线模式用——在线模式不读存档管理器里的「解除相机移动范围限制」；离线模式下如果存档管理器里也勾了，两者只生效一次，效果相同。默认不启用。 | [photo-enhance.zip](https://github.com/epstomai/BPO/raw/main/mods/photo-enhance.zip) |
| 移除开拓局广场长椅老人 | Arthur | 删除开拓局广场长椅上坐着的老人，并恢复该长椅原本被禁用的座位，可以坐下。替换 Maps/cty/cty01/sublevel/cty01_EST 和 cty01_GM1。默认不启用。 | [remove-plaza-elder.zip](https://github.com/epstomai/BPO/raw/main/mods/remove-plaza-elder.zip) |

### 启动器内置 MOD

启动器已经自带，正常不用下载；误删了 `data\mods` 里的文件夹时可以从这里补回。

| MOD | 说明 | 下载 |
|-----|------|------|
| 直接进入游戏 | 标题画面出现后用当前选中的角色直接进入游戏，跳过标题与角色选择。没有角色时照常停在标题。默认启用。 | [auto-enter.zip](https://github.com/epstomai/BPO/raw/main/mods/auto-enter.zip) |
| 背包数量显示 | 背包消耗品显示真实堆叠数量（BaseInventory 补丁）。单机背包堆叠依赖它，建议保持启用。默认启用。 | [inv-amount.zip](https://github.com/epstomai/BPO/raw/main/mods/inv-amount.zip) |
| 联机 | 连接多人同步服务器，同一张图的玩家能互相看到（位置、动作）。用登录的账号联机，账号第一次联机时角色归属到这个账号，别的账号不能再用它联机。默认启用。 | [multiplayer.zip](https://github.com/epstomai/BPO/raw/main/mods/multiplayer.zip) |
| pub0705 地图 | 给未开放地图 pub0705（精灵休息所一带）补上小地图和地图菜单的底图。只新增 UI_Mappat0705 贴图，并在 DT_MapBGConfig_v107 加一行 pat0705_Top。默认启用。 | [pub0705-map.zip](https://github.com/epstomai/BPO/raw/main/mods/pub0705-map.zip) |
| 跳过 Intro | 启动时跳过厂商 Logo 与注意事项画面，直接到标题。只替换 Blueprints/UI/Startup/Startup。默认启用。 | [skip-intro.zip](https://github.com/epstomai/BPO/raw/main/mods/skip-intro.zip) |

### 安装

1. 关闭启动器。
2. 把 zip 解压到 BPLocalRun.exe 旁边的 `data\mods` 文件夹里，解压后应为
   `data\mods\<MOD 文件夹>\mod.json`（不要多套一层文件夹）。
3. 打开启动器，在 MOD 页里勾选启用，再开始游戏。

卸载：在 MOD 页取消勾选，再删掉 `data\mods` 里对应的文件夹。

## English

Each mod can be enabled or disabled on the launcher's MOD page.

### Community mods

Not shipped with the launcher; download them yourself.

| Mod | Author | Description | Download |
|-----|------|------|------|
| English 英文翻译 | BPO author | English text for menus, story, items and quests: the community Blast Protocol translation, with the lines it was missing or that changed since (Season 7 story, new items and skills) translated for the current game. Only one translation can be on: turning this on turns the Chinese one off. 界面、剧情、道具和任务的英文翻译：以社区 Blast Protocol 英文版为底，补译了它缺少或已过时的内容（第 7 赛季剧情、新道具与技能等）。翻译同时只能开一个，打开它会关闭汉化。 Disabled by default. | [english.zip](https://github.com/epstomai/BPO/raw/main/mods/english.zip) |
| Fill the window | BPO author | Removes the 16:9 black bars: the picture fills a window or screen of any aspect ratio (ultrawide, 4:3, tall). The field HUD moves to the matching edges: quest tracker on the right, bottom bar at the bottom, HP, hit indicator, chat settings and other central elements centred; launch/title screens and full-page UI (command menu, dialogue, notices) keep their 16:9 layout, centred and clipped to bounds. At 16:9 it is identical to the original. Use it with Free window resize. Disabled by default. | [fill-window.zip](https://github.com/epstomai/BPO/raw/main/mods/fill-window.zip) |
| Free window resize | BPO author | In windowed mode the window borders can be dragged to any width and height, no longer locked to the original aspect ratio. The picture stays 16:9 (the rest is black bars); enable Fill the window to fill it. Fullscreen and borderless are not affected. Disabled by default. | [free-resize.zip](https://github.com/epstomai/BPO/raw/main/mods/free-resize.zip) |
| HUD hiding | BPO author | In the HUD layout editor (custom HUD), right-click a HUD block (minimap, quests, quick ring, skill bar, FPS display and so on) to hide it, right-click it again to show it. Hidden blocks are half-transparent in the editor so they can be found again; in the game they are not shown at all, and their position and layout are kept. Applies to all characters; disabling this mod shows everything again. Disabled by default. | [hud-hide.zip](https://github.com/epstomai/BPO/raw/main/mods/hud-hide.zip) |
| Photo mode enhancements | BPO author | Two photo mode enhancements: 1. the camera may move any distance (the original allows 10 m horizontally and 5 m vertically from the character); 2. saved screenshots get no watermark. Mainly for the online mode, which does not read the save manager's Remove camera movement limits; offline, if that is ticked as well, the effect is the same and applies once. Disabled by default. | [photo-enhance.zip](https://github.com/epstomai/BPO/raw/main/mods/photo-enhance.zip) |
| Remove the plaza bench elder | Arthur | Removes the old man sitting on the bench in the Pioneer Bureau plaza and re-enables the bench seat he occupied so you can sit there. Replaces Maps/cty/cty01/sublevel/cty01_EST and cty01_GM1. Disabled by default. | [remove-plaza-elder.zip](https://github.com/epstomai/BPO/raw/main/mods/remove-plaza-elder.zip) |

### Built-in mods

Already shipped with the launcher, normally no need to download them; use these to restore a folder deleted from `data\mods`.

| Mod | Description | Download |
|-----|------|------|
| Enter the game directly | Once the title screen appears, enters the game with the selected character, skipping the title and character selection. Without a character it stays on the title as usual. Enabled by default. | [auto-enter.zip](https://github.com/epstomai/BPO/raw/main/mods/auto-enter.zip) |
| Inventory amounts | Shows the real stack size of consumables in the bag (BaseInventory patch). Offline bag stacking relies on it; keep it enabled. Enabled by default. | [inv-amount.zip](https://github.com/epstomai/BPO/raw/main/mods/inv-amount.zip) |
| Multiplayer | Connects to the multiplayer sync server so players on the same map see each other, share monsters, elemental bursts, status ailments and chest drops, and play in parties. Uses your logged-in online account and binds characters on first online play. Enabled by default. | [multiplayer.zip](https://github.com/epstomai/BPO/raw/main/mods/multiplayer.zip) |
| pub0705 map | Adds the minimap and map-menu image for the unreleased map pub0705. Only adds the UI_Mappat0705 texture and a pat0705_Top row in DT_MapBGConfig_v107. Enabled by default. | [pub0705-map.zip](https://github.com/epstomai/BPO/raw/main/mods/pub0705-map.zip) |
| Skip intro | Skips the publisher logos and notice screens at start and goes straight to the title. Replaces only Blueprints/UI/Startup/Startup. Enabled by default. | [skip-intro.zip](https://github.com/epstomai/BPO/raw/main/mods/skip-intro.zip) |

### Installation

1. Close the launcher.
2. Extract the zip into the `data\mods` folder next to BPLocalRun.exe, so that you get
   `data\mods\<mod folder>\mod.json` (no extra folder level).
3. Open the launcher, tick the mod on the MOD page, then start the game.

Uninstall: untick it on the MOD page, then delete its folder from `data\mods`.
