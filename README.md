# QQ Lyric Cue 0.1.3

## 1. 产品介绍 / About QQ Lyric Cue

录主唱时，歌手只看主唱的词。换录和声，录音师切到对应声部，歌手就能跟着同一条工程时间线继续唱。QQ Lyric Cue 根据宿主的播放位置显示拍点、放大的当前句和下方的下一句。到换句时，下一句升到主显示区。

- 将分声部的歌词 JSON 拖入插件，最多可选 128 个声部。每个声部单独设置提示提前量。保存宿主工程时，当前实例会保留歌词与时间点。
- 将歌手屏拖到第二台显示器，可调整大小或一键全屏。按 Esc 退出全屏。关闭录音师的插件界面后，歌手屏继续显示，直到关闭歌手屏、移除实例或结束工程。
- 歌手也能在同一局域网扫码，用手机横屏或竖屏看词。手机只接收提示内容与时间信息。音频和监听仍由宿主控制。

During a lead take, the singer sees the lead part. For a harmony pass, the engineer can choose that part without changing the project timeline. QQ Lyric Cue follows the host playhead, showing the beat, a large current line and a smaller preview below it. The preview moves up when it is time to sing.

- Drop in a song JSON file with up to 128 parts. Each part has its own timing adjustment. Saving the host project retains the lines and their timing in that instance.
- Move the singer display to a second monitor. Resize it or enter full screen in one click. Press Esc to leave full screen. Closing the editor keeps the singer display open until you close that display, remove the instance or end the project.
- On the same local network, scan the QR code to follow in portrait or landscape. The phone receives cue text and timing. Audio and monitoring stay in the host.

![QQ Lyric Cue 0.1.3 实际界面，使用示范文字 / Plug-in interface with sample prompts](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/download/v0.1.3/QQ-Lyric-Cue-0.1.3.png)

## 2. 许可证 / License

© 2026 Qing Audio。QQ Lyric Cue 为闭源专有软件。本页提供官方安装包和使用说明。源码保持私有。下载不授予复制分发、修改或再许可本软件的权利。其他授权请联系 Qing Audio。

© 2026 Qing Audio. QQ Lyric Cue is proprietary, closed-source software. This page provides official installers and instructions. The source code remains private. Downloading the software grants no rights to redistribute, modify or sublicense it. Contact Qing Audio for other permissions.

## 3. 最新版本下载与使用说明 / Latest downloads and guides

**[0.1.3 Stable · 正式发布页 / Release page](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/tag/v0.1.3)** · 发布日期 / Released 2026-12-26

| 系统或资料 / Platform or resource | 选择说明 / What to choose | 文件 / Download |
| --- | --- | --- |
| Windows 10 / 11 x64 | 64 位 VST3 宿主 / 64-bit VST3 hosts | [QQ-Lyric-Cue-0.1.3-Windows-x64-Setup.exe](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/download/v0.1.3/QQ-Lyric-Cue-0.1.3-Windows-x64-Setup.exe) |
| macOS 11+ · Apple Silicon / Intel | 在“自定义”中勾选 VST3、AU 或两者 / Choose VST3, AU or both under Customize | [QQ-Lyric-Cue-0.1.3-macOS-Universal.pkg](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/download/v0.1.3/QQ-Lyric-Cue-0.1.3-macOS-Universal.pkg) |
| 中文安装与使用说明 | 安装、升级、工程保存、扫码与排障 | [QQ-Lyric-Cue-0.1.3-Install-zh-CN.txt](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/download/v0.1.3/QQ-Lyric-Cue-0.1.3-Install-zh-CN.txt) |
| English installation and usage guide | Installation, upgrades, session recall, QR setup and troubleshooting | [QQ-Lyric-Cue-0.1.3-Install-en.txt](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/download/v0.1.3/QQ-Lyric-Cue-0.1.3-Install-en.txt) |
| 界面截图 / Interface | 示范文字 / Sample prompts | [QQ-Lyric-Cue-0.1.3.png](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases/download/v0.1.3/QQ-Lyric-Cue-0.1.3.png) |

**安装与升级**　先保存工程、保留歌词 JSON，退出宿主和插件扫描器。Windows 建议使用默认 VST3 目录。Mac 的两种格式均为通用版，Cubase 用户选 VST3，Logic Pro 用户选 AU。升级时保留工程原用的格式，避免在系统与用户目录重复安装。重开宿主后重新扫描，搜索 QQ Lyric Cue。重新开启手机同步时请扫新码。

**兼容性与已知限制**　所列系统为构建目标，请同时核对宿主要求。Windows 安装器未签名，个别扫描器在自定义中文路径下可能扫描失败。Mac 插件采用临时签名，安装包未经 Developer ID 签名及 Apple 公证，系统可能拦截。Intel 架构在 Rosetta 下验证，尚未在独立 Intel Mac 或 Logic Pro 工程中实测。请先确认下载来源，再按对应说明排查。手机端延迟随宿主、网络和设备而变。限可信局域网使用，可访问同步地址的人能看到提示内容，录完请停止同步。

**Installing and upgrading**　Save your project, keep the original song JSON and quit all hosts and plug-in scanners. Use the default VST3 folder on Windows. Both Mac formats are universal. Choose VST3 for Cubase or AU for Logic Pro. Keep the format used by your project and avoid duplicate installations in system and user folders. Reopen the host, rescan and search for QQ Lyric Cue. Scan a fresh code after restarting phone sync.

**Compatibility and known limitations**　The listed systems are build targets. Check your host requirements too. The Windows installer is unsigned. Some scanners may fail on custom paths containing Chinese characters. Mac plug-ins are ad-hoc signed. The installer has no Developer ID signature or Apple notarization and may be blocked. The Intel build was tested under Rosetta. A physical Intel Mac and a Logic Pro session have yet to be tested. Verify the download source before following the troubleshooting guide. Phone latency varies by host, network and device. Use a trusted LAN. Anyone who can reach the active link can see the prompts. Stop sync after the take.

GitHub 自动生成的归档仅包含此公开页面，不含插件源代码。请使用上表中的安装包。  
GitHub’s automatic archives contain this public page only. Use the installers above to get the plug-ins.

## 4. 逐版本更新记录 / Version history

0.1.3 为首个公开版本。以下记录包括此前的开发版本。  
0.1.3 is the first public release. Earlier development builds are included below.

### 0.1.3 · 2026-12-25 · Stable

- 手机横放时，提词页会根据浏览器报告的方向和可用空间重新排版。在竖屏锁定的浏览器里可点「横屏」，用「翻转」改变方向。长句会缩小以适应宽度。旋转无需重新扫码。
- The phone view adapts to the orientation and space reported by the browser. In a portrait-locked browser, tap 横屏 to turn the page and 翻转 to reverse it. Long lines fit the available width. Rotation keeps the session connected.

### 0.1.2 · 2026-12-25 · 开发版 / Development

- 修复关闭录音师控制窗口时歌手屏也被关闭的问题。加入局域网扫码查看，手机直接绘制歌词和拍点。歌手屏与手机可分别关闭。
- Closing the control window now leaves the singer display running. A QR code opens a local browser view that draws lyrics and beat cues on the phone. The two outputs can be stopped separately.

### 0.1.1 · 2026-12-25 · 开发版 / Development

- 各声部可分别保存提前量，快选支持翻页。将填词格式和示例内置于插件及已保存的实例中，加入本地检查和预置工具，保留旧版工程读取能力。
- Each part keeps its own timing adjustment. Quick selection now supports paging. The plugin and its saved state include the lyric format and examples. Local validation and preset tools were added while retaining support for earlier states.

### 0.1.0 · 2026-12-25 · 初版 / Initial build

- 首次提供随宿主播放位置变化的提词画面。可载入分声部的 JSON 歌词，显示拍点、当前句和下一句。歌手窗口可缩放和全屏。
- The first build follows the host playhead. It loads vocal parts from JSON and shows a beat cue, the current line and the next line in a resizable singer window with full-screen mode.

## 5. 历史版本下载 / Previous releases

[查看全部公开版本 / Browse all public releases](https://github.com/Qing-Audio/QQ-Lyric-Cue-Release/releases)
