# 毛线学习小屋

在 Windows 和安卓上刷题、背单词、练打字、读课程。打开专注自习室，给这一轮学习定一个小目标，让大肥鱼陪你一起完成。

**[下载客户端](https://xz.tvtxinyuan.xyz/)**　·　[GitHub 版本发布](https://github.com/TvTxinyuan/Maoxian-Study/releases/latest)　·　[进入网页版](https://tvtxinyuan.xyz/)　·　[反馈问题](https://github.com/TvTxinyuan/Maoxian-Study/issues)

![毛线学习小屋的 Windows 首页](images/windows-home.png)

## 选择设备

| 设备 | 下载 v3.0.0 | 使用方式 |
| --- | --- | --- |
| Windows 10 / 11，x64 | [下载 EXE](https://github.com/TvTxinyuan/Maoxian-Study/releases/download/v3.0.0/Maoxian-Study-3.0.0-x64.exe) | 保存到常用文件夹，双击打开。需要 .NET Framework 4.8。 |
| Android 9 及以上 | [下载 APK](https://github.com/TvTxinyuan/Maoxian-Study/releases/download/v3.0.0/Maoxian-Study-3.0.0-android.apk) | 在系统的下载列表中打开，按安装器提示完成安装。 |

请从本仓库或下载站获取程序，并对照 [SHA-256 清单](https://github.com/TvTxinyuan/Maoxian-Study/releases/download/v3.0.0/SHA256SUMS.txt) 核验。Windows 便携版暂未做代码签名，无需关闭系统防护。安卓安装包使用独立签名，包名为 com.tvtxinyuan.maoxian。请保留原应用再覆盖更新，卸载会清除本机记录。

Windows 使用 WPF，安卓使用原生 Android 界面。两个版本均可直接进入本机学习模式。

## 第一次使用

1. 打开刷题练习，选一个分类。提交后查看解析，答错的题可以回到错题本重练。
2. 翻一张单词卡，读例句后回想意思。再试试中英文跟打或读一节课。
3. 设置一轮专注计时，选取设备上的音乐。在学习记录中查看进度和打卡情况。
4. 用学习获得的本机鲸元券给大肥鱼投喂 token 果、大白饭或糖葫芦。Windows 版可以打开独立桌宠，安卓版可以在小屋内拖动悬浮伙伴。

| 单选题练习 | 大肥鱼陪学 |
| --- | --- |
| ![答题页面](images/windows-quiz.png) | ![互动和投喂页面](images/windows-pet.png) |

## 本机学习和网站账号

- 本机内容含 60 道带解析的单选题、155 个带例句的英语单词、15 节短课和 12 段打字练习。联网可读取网站的文字单选题、词书和公开课程正文。图题、附件和受限内容请按网站提示查看。
- 游客与登录账号的本机记录分开保存。本机进度、打卡、错题和奖励不会整体跨设备合并。本机鲸元券仅在本机使用。
- 支持网站邮箱和密码登录。仅支持统一登录的账号可能需要使用网页版。登录后，站点题目和词条的作答会向网站提交。站点计时、养成和鲸元券余额以服务器结果为准。网络异常时请先刷新余额，避免重复操作。
- AI 问答需要登录。主动发送的内容会提交到学习小屋服务，成功回复消耗 1 张网站鲸元券。请勿发送隐私信息。应用不在本机存档中保存登录密码或会话令牌。
- 音乐使用你在设备上自行选择的音频。软件不附带歌曲。安卓版本在应用退到后台时暂停音乐，本机计时回到应用后再结算。

## 更新与反馈

参阅 [更新记录](CHANGELOG.md) 和 [素材署名](CREDITS.md)。提交问题时请注明平台、系统版本、操作步骤和实际现象，并遮盖个人信息。

本仓库用于分发客户端、使用说明和版本记录。GitHub 自动生成的源码压缩包只包含本仓库的公开文件，使用软件请选择发布页的 EXE 或 APK。应用源码保留在本地。
