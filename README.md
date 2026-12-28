# Desktop Buddy · PC 单机测试版

[下载 Windows x64 单机包（76.4 MiB）](https://github.com/OMEN-2778/Desktop-Buddy-Releases/raw/refs/heads/pc-test-cedar/Desktop-Buddy-PC-Test-Win64.zip) · [文件校验值](SHA256SUMS.txt)

适用 Windows 10 / 11 x64，需要 Microsoft Edge WebView2 运行时。**完整解压后**运行 Desktop Buddy PC Test.exe，请保留同目录的 DLL。测试版未经代码签名，无需登录，游戏素材和全部音乐音效已内置。

默认进度在 `%APPDATA%\com.desktopbuddy.pctest`，与正式版和之前的航天中心测试版分开。上个 PC 单机综合测试版可沿用原测试存档。其他版本想延续进度，可先在旧版导出存档，再将副本导入。不要将两个版本指向同一个存档目录。此包不自动更新。

## 听歌与专注
把鼠标移到心情图标上，点音符打开播放器。按住封面或空白处拖动。点封面打开歌单，右上角的扬声器可直接调音量。

![播放器](Player.png)

点右下角的三个圆点展开工具。细雨、壁炉、海浪、键盘可以单独调节。音乐调到零也能只听环境音。

![环境音](Mixer.png)

番茄钟有 15、25、45 和 60 分钟四档。播放器暂停游戏，专注时间照常走。退出播放器停止声音，计时继续。

![番茄钟](Focus.png)

38 首常规曲目都可以直接听。完成一次专注或前往 11 个地点，收集 12 张特别版封面。收藏和播放设置保存在本机。

[深色唱片页](Records.png) · [特别版封面](Special.png) · [查看全部封面，含收藏剧透](Sleeves.png)

## 其他测试内容

- 从家门去机场。左侧航站牌可去雪松镇，火箭航站牌可前往航天中心。
- 体验雪松镇四季音乐、山林视差、滑雪、滑冰、节日与圣诞家饰。音乐默认静音，点日记旁的设置调整音量。
- 乘火箭前选择涂装与速度，飞行时暂停主世界时间和需求。点击火箭互动或返航。
- 还可以测试人物与亲友自定义、商场购物、节日摊、平板仓库、送礼与房屋装修。

## 航天中心新配色与两首原创配乐

打开日记旁的设置，调高「背景音乐」即可试听。两首歌均已内置，飞行与返航时自动切换。

- [《发射场的海风》 · 地面 · 96 秒](https://github.com/OMEN-2778/Desktop-Buddy-Releases/raw/refs/heads/pc-test-cedar/launch-bay.mp3)
- [《没有回音的频率》 · 太空 · 128 秒](https://github.com/OMEN-2778/Desktop-Buddy-Releases/raw/refs/heads/pc-test-cedar/deep-orbit.mp3)

![航天中心昼夜实机画面](Orbit-Center.png)

## 飞行与操作

- 普通喷射延长到 2.2 秒，新增超级喷射、超级倒车和鼠标追踪。悬停不会让小人停住。点火箭选择「鼠标追踪」，点「取消追踪」或「归位」退出。
- 飞行中新增像素烟雾和星点，聊天换成游戏里的小胶囊。系统开启减少动态效果时会隐藏拖尾。
- 在各地图直接拖动画面即可移窗。太空里拖日记、聊天框或返航可移动整组控件，拖火箭仍可把它抛出去。空白处可以操作桌面。

网页模拟画面使用深蓝背景，PC 版直接显示桌面。

![飞行实测](Orbit-Flight.png)

## 雪松镇 · 邮船靠岸以前

[冬季在线编曲](https://omen-2778.github.io/Desktop-Buddy-Releases/music/cedar-winter.html?v=theme2) · [四季 MP3 和离线编曲包（21.8 MiB）](https://github.com/OMEN-2778/Desktop-Buddy-Releases/raw/refs/heads/pc-test-cedar/Cedar-Four-Seasons.zip)

此包单独使用，游戏内已含新版曲目。解压后打开 cedar-winter.html，顶部可以切换四季。选择「主旋律和声」，取消勾选「其他声部」可单听。四季各有独立草稿，导出 JSON 可以保留修改。旧版修改稿可在[第一版编辑器](https://github.com/OMEN-2778/Desktop-Buddy-Releases/raw/f0d0f5a0d7f759f1d6cf7409c69f88cb45c1e049/Desktop-Buddy-Cedar-Editor.zip)中打开。

试听音色由 FluidSynth 和 TimGM6mb 渲染。TimGM6mb © 2004 Tim Brechbill、2010 David Bolton，[音色来源](https://packages.debian.org/stable/timgm6mb-soundfont)，[GPL v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)。
