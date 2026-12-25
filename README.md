# PCL 蟑螂之家启动器

第三方基于 PCL（Plain Craft Launcher 2）独立进行的二次创作，**非 PCL 官方作品**。

![界面预览](preview.png)

## 下载

**最新版：2.0.1（4.4 MB，解压即用）**

- 蓝奏云（国内推荐）：<https://wwbfl.lanzouu.com/iDfdO4koa8pc> ，提取码 `pclzl`
- 下载页：<https://pcl-roach.surge.sh>
- GitHub Releases：<https://github.com/zhanglangMC/pcl-roach-launcher/releases/latest>

| 文件 | 说明 | 大小 |
|---|---|---|
| `PCL-Roach-Launcher-v2.0.1.zip` | 启动器本体 | 4.4 MB |
| `PCL-Roach-Launcher-v2.0.1-source.zip` | 完整源码 | 15.4 MB |

解压后双击 `MC蟑螂之家.exe` 启动。**要把整个文件夹一起解压**，只拷 exe 会缺依赖跑不起来。

## 2.0.1 新增了什么

1. **启动前体检**：点启动前检查 Java 路径、内存分配（按本机物理内存判断是否过高/过低）、磁盘剩余、模组数量、一小时内的崩溃记录、版本目录是否可写，问题汇总成中文清单弹窗。
2. **崩溃日志中文解析**：异常退出后自动读 `crash-reports` 与 `logs/latest.log`，用 13 条规则匹配（内存不足、缺前置、模组重复、Mixin 冲突、Java 版本不符、显卡/OpenGL、被安全软件拦截等），直接给出中文原因和解决办法。
3. **游玩时长统计**：按版本累计游玩时长、今日时长、最近游玩时间，数据存在 `<MC文件夹>\PCL\RoachStats.txt`。
4. **首页重排**：左上新增「今日状态」卡片，显示今日/累计时长与最近玩过的 3 个版本，底部带「检查更新」「蓝奏云下载」入口。
5. **自动更新检查**：每天最多查一次 GitHub Releases，发现新版本弹窗提示，可跳蓝奏云或 GitHub 下载页。

启动核心逻辑仍沿用 PCL2，以上为增量功能模块 `Modules/Roach/ModRoach.vb`。

## 1.0 改了什么（历史）

- 左侧竖排导航，蓝色主题
- 主页「已下载的版本」列表收短，最多显示 8 个
- 主页新增「特别鸣谢」与声明卡片
- 「更多」页精简，只保留关于、声明、法律信息、许可

## 来源与授权

- 原项目：Plain Craft Launcher 2（PCL2）
- 原作者：龙腾猫跃（https://meloong.com/afd/a/LTCat）
- 原项目仓库：https://github.com/Meloong-Git/PCL
- 授权文件：见本仓库根目录 `LICENCE`（《PCL 分发有限许可》）

本项目属于《PCL 分发有限许可》中定义的「重度使用」，因此：

1. 明确声明本作品是第三方基于 PCL 独立进行的二次创作，与 PCL 官方无关；
2. 名称以 `PCL` 开头，并加后缀表明由第三方修改；
3. 在「关于」页面首位保留龙腾猫跃署名与赞助链接，并公开源码；
4. 继续附带并使用原 `LICENCE` 文件作为指南；
5. 界面主要色相为蓝色。

## 声明

- 本作品完全免费，不收取任何费用，不接受赞助与打赏，不出售任何整合包。
- 本作品不附带、不分发任何 Minecraft 游戏本体文件（jar / assets / libraries 等）。
- Minecraft 为 Mojang Studios 的商标；中国大陆地区的《我的世界》由相应运营方代理运营，版权归各自权利人所有。
- 与 Mojang Studios、Microsoft、网易均无隶属关系。
- 使用本作品的任何后果由使用者自行承担。
- 若权利人认为本仓库存在侵权内容，请联系作者删除。

## 作者

蟑螂（PCL 蟑螂之家启动器）
