<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/yikeguo-dark.png">
    <img src="images/yikeguo.png" width="280" alt="毛线学习小屋">
  </picture>
</h1>

在 Windows 和安卓上，断网也能刷题、背单词、练打字，和大肥鱼一起专注自习。切到在线模式，可以查看网站课程、发起好友挑战或随机匹配对手。

**[下载客户端](https://xz.tvtxinyuan.xyz/)**　·　[GitHub 版本发布](https://github.com/TvTxinyuan/Maoxian-Study/releases/latest)　·　[进入网页版](https://tvtxinyuan.xyz/)　·　[反馈问题](https://github.com/TvTxinyuan/Maoxian-Study/issues)

![毛线学习小屋离线版首页](images/windows-home.png)

## 选择设备

| 设备 | 下载 v4.1.0 | 使用方式 |
| --- | --- | --- |
| Windows 10 / 11，x64 | [下载 EXE](https://github.com/TvTxinyuan/Maoxian-Study/releases/download/v4.1.0/Maoxian-Study-4.1.0-x64.exe) | 保存到常用文件夹，双击打开。需要 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。 |
| Android 9 及以上 | [下载 APK](https://github.com/TvTxinyuan/Maoxian-Study/releases/download/v4.1.0/Maoxian-Study-4.1.0-android.apk) | 建议更新系统 WebView。在下载列表中打开，按安装器提示完成安装。 |

请从本仓库或下载站获取程序，并对照 [SHA-256 清单](https://github.com/TvTxinyuan/Maoxian-Study/releases/download/v4.1.0/SHA256SUMS.txt) 核验。Windows 便携版暂未做代码签名，无需关闭系统防护。安卓安装包使用独立签名，包名为 com.tvtxinyuan.maoxian。请保留原应用再覆盖更新，卸载会清除本机记录。

## 在本机和在线模式之间切换

客户端默认打开本机学习。Windows 点顶部「在线模式」，安卓点「在线」。切回「本机学习」或「本机」可继续离线学习。

- **课程**　内置 5 门短课。点「在线课程」可打开网站当前的课程书架，课程数量随网站更新。
- **答题 PK**　点「进入在线对战」，发起好友挑战、输入挑战码应战或随机匹配。双方分别完成同一组 10 题，按正确率和用时计分，无需同时在线。
- **个人资料**　在本机个人主页点「编辑资料」可修改昵称、签名和头像。在线模式可使用网站邮箱和密码登录。两边的资料、学习进度、投喂和鲸元券各自保存，不会自动合并。切回本机可能保留网站登录状态，共用设备请先退出网站账号。

## 本机学习

与网站相同的界面和精选学习资料随程序安装。Windows 在本地 WebView2 中显示，安卓使用系统 WebView。首次打开无需登录或联网。网站维护或下载站不可用时，仍可用已安装的版本继续学习。

- 首页可以调整今天的计划，做题后能查看解析、错题本和打卡记录。
- 8 本词书收录 13,027 条词目。共 2,492 道单选练习，其中 2,050 道是根据词书自动生成的词义题，未逐题人工审校。另有 5 门短课、22 个章节和打字练习。
- 打开专注自习室，选择时长和目标。音乐馆可导入设备上的音频，程序不附带歌曲。
- 用学习获得的本机鲸元券给大肥鱼换 token 果、大白饭或糖葫芦。点开互动面板可看九个动作，Windows 还支持独立桌宠。

| 单选题练习 | 大肥鱼陪学 |
| --- | --- |
| ![答题页面](images/windows-quiz.png) | ![互动面板](images/windows-pet.png) |

## 从旧版升级前

- 4.0.x 用户需要安装 4.1.0 程序才能切换在线模式，单独的资源更新不含该功能。Windows 请先退出旧版，并让快捷方式指向新 EXE。安卓请直接覆盖安装 APK，保留应用数据。
- 3.0 用户需手动安装新版。两个版本的记录分开保存，新版不自动导入旧版进度。安卓覆盖安装会替换旧程序。仍需查看旧记录时，请暂缓覆盖。
- 本机问答查询内置题库，大肥鱼使用预设陪伴回复。网站课程、网站账号和在线对战依赖主站服务。

## 如何更新

程序启动后会在后台向下载站检查签名资源包。发现新版会自动下载完整包，约 70 MB，建议使用 Wi-Fi。校验通过后，下次重新启动应用时载入。下载失败不影响继续使用本地版本。Windows 另有“检查更新”按钮。系统安装包升级仍需从发布页下载。

## 反馈与署名

参阅 [更新记录](CHANGELOG.md) 和 [素材署名](CREDITS.md)。提交问题时请注明平台、系统版本、操作步骤和实际现象，并遮盖个人信息。

本仓库用于分发客户端、使用说明和版本记录。GitHub 自动生成的源码压缩包只包含本仓库的公开文件，使用软件请选择发布页的 EXE 或 APK。应用源码保留在本地。
