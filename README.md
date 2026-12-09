# 透口气 🌿

给久坐办公的人做的桌面休息提醒。可以按自己的节奏工作和休息，查看本地工作记录，把这一轮要做的事留在悬浮便签上。

**Windows v0.7.2 · 全屏休息修复 · Apple 芯片 Mac v0.7.1 预览版**

## 下载

### [下载 Windows x64 便携版 v0.7.2 · 9.50 MB](https://github.com/pink-mimi/rest-reminder-releases/releases/download/v0.7.2/RestReminder-0.7.2-Windows-x64.exe)

适用于 64 位 Intel / AMD Windows 电脑。下载后双击 EXE。试用包尚未正式签名，Windows 可能显示未知发布者提示。

### [下载 Apple 芯片 Mac 预览包 v0.7.1 · 13.42 MB](https://github.com/pink-mimi/rest-reminder-releases/releases/download/v0.7.1/RestReminder-0.7.1-macOS-arm64.zip)

适用于 Apple 芯片 Mac。解压后打开 `透口气.app`。预览包使用临时签名，尚未经过 Apple 公证，macOS 可能拦截首次打开。

[Windows 更新说明](https://github.com/pink-mimi/rest-reminder-releases/releases/tag/v0.7.2) · [Mac 版本说明](https://github.com/pink-mimi/rest-reminder-releases/releases/tag/v0.7.1) · [使用说明](INSTALL.md) · [校验值](SHA256SUMS.txt) · [反馈问题](https://github.com/pink-mimi/rest-reminder-releases/issues/new/choose)

![透口气 v0.7.1 的计时主界面，右上角是折角便签入口](assets/dashboard-v0.7.1.png)

## 它怎么提醒你

默认工作 **45 分钟**、休息 **5 分钟**，两个时间都能调整

到点后，屏幕一角出现一张静音卡片，键盘输入继续留在正在工作的窗口。你可以开始休息、5 分钟后再提醒，或者跳过本次

<img src="assets/reminder-v0.7.0.png" alt="透口气 v0.7.0 的角落提醒预览" width="488">

休息结束会轻提示一次，并自动开始下一轮。关闭设置窗口后仍在后台运行。Windows 从系统托盘操作，Mac 从顶部菜单栏操作。

想休息得完整一点，可以主动进入全屏休息，按 Esc 返回角落后倒计时继续。到点提醒默认不会进入全屏

## 桌面便签

点主窗口右上角的「桌面便签」。待办可以勾选、编辑、拖动排序，也可以全选后批量删除。撤销删除会恢复原顺序、勾选状态和附件。较长的待办单行显示，悬停片刻可看全文。

每条待办最多可附 3 张本地图片。点缩略图打开大图，可滚轮缩放、切换图片。Windows 还可以在添加或编辑待办时粘贴截图。

收起便签后，桌宠会留在桌面。工作时它打字，休息时它喝水。点一下桌宠就能重新展开便签。

<img src="assets/desktop-note-v0.7.1.png" alt="透口气 v0.7.1 的桌面便签，显示完成进度、编辑和拖动入口" width="366">

## 计时、记录和个性化

- **按自己的节奏提醒**。可调整工作间隔、休息时长和忙时处理方式，未保存的规则会以草稿留在本机。
- **随时暂停**。选择 30 分钟、1 小时、自定义时长或指定恢复时间，恢复后接着原倒计时走。
- **查看工作记录**。可查看当天和近 7 天的工作与休息时段，暂停会单独标记。切换日期时，记录列表会保持等高。
- **切换主题和外观**。两套提醒主题共六个场景，支持明亮、暗黑、跟随系统和减少动态效果。
- **设定启动方式**。开机启动和启动时自动计时可以分别设置。

![透口气 v0.7.0 的自定义暂停时间滚轮](assets/custom-pause-v0.7.0.png)

## 开始使用

1. Windows 双击下载的 EXE。Mac 解压 ZIP 后打开 `透口气.app`。
2. 点击「开始提醒」，开始第一轮工作计时。

默认不会一打开就开始计时，可在「设置」的「启动」中开启「启动时自动开始」

## 技术栈

界面使用 TypeScript / TSX，运行在 QuickJS 上。Windows 端使用 NSH 0.8.1、Win32 和 C# 系统助手，macOS 端使用 NSH 0.7.1、AppKit 和原生菜单栏。

## 试用说明

- 当前为试用版，建议先体验并反馈问题
- 不检测坐姿，不判断你是否真的坐着，也不识别会议或录屏；需要安静时可手动暂停
- 无需注册，应用功能不依赖网络，设置保存在本机
- 当前没有应用内自动更新，新版会发布在[版本列表](https://github.com/pink-mimi/rest-reminder-releases/releases)
- 本仓库用于发布便携包、使用说明和问题反馈，源码仓库为私有

[查看隐私说明](PRIVACY.md) · [查看更新记录](CHANGELOG.md) · [如何反馈](FEEDBACK.md)
