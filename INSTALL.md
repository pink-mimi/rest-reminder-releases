# 透口气下载与使用

Windows 便携版为 **v0.7.2**，Apple 芯片 Mac 预览版为 **v0.7.1**。[Windows 发布页](https://github.com/pink-mimi/rest-reminder-releases/releases/tag/v0.7.2) · [Mac 发布页](https://github.com/pink-mimi/rest-reminder-releases/releases/tag/v0.7.1)

## Windows x64 便携版

使用 64 位 Intel / AMD 处理器的 Windows 电脑可以运行此版本。

1. 下载 `RestReminder-0.7.2-Windows-x64.exe`。
2. 双击 EXE，点击「开始提醒」。

首次启动会在 `%LOCALAPPDATA%\RestReminder\runtime` 写入运行文件。同一构建后续启动会复用这份缓存。

当前试用包尚未正式签名，Windows 可能显示未知发布者或拦截。请从本仓库下载并核对 SHA-256。

打开应用后，右键点击任务栏里的「透口气」，可以选择「固定到任务栏」。

## Apple 芯片 Mac 预览版

1. 在 Apple 芯片 Mac 下载并解压 `RestReminder-0.7.1-macOS-arm64.zip`。
2. 打开解压后的 `透口气.app`，点击「开始提醒」。
3. 从顶部菜单栏进入快捷功能，或在应用菜单选择「设置」。

预览包使用临时签名，尚未经过 Apple 公证，macOS 可能拦截第一次打开。AppKit 上的设置和计时通过了自动化测试。锁屏唤醒、登录时打开和多显示器提醒仍需实际使用验证。

## 调整提醒

在「设置」的「休息节奏」中，可以调整工作间隔、休息时长和忙时处理

这三项修改后需要点击「保存休息规则」，再选择「立即生效」或「下一轮生效」。未保存内容会保留为草稿，不会影响正在运行的规则

主题、外观、减少动态效果和启动开关修改后自动保存

## 关闭窗口与退出

关闭设置窗口后，软件继续在后台运行。Windows 托盘图标可能位于任务栏的隐藏图标区域。Mac 的快捷入口在顶部菜单栏。

- 点击托盘图标：打开快捷面板
- 右键托盘图标：打开菜单
- 选择「退出透口气」：完全退出软件

## 休息与暂停

- 「开始休息」或「立即休息」：打开角落倒计时
- 「全屏休息」：主动进入全屏，按 Esc 返回角落，剩余时间继续
- 「提前结束」：结束本次休息并开始下一轮工作计时
- 「暂停计时」：可选 30 分钟、1 小时，或点击「自定义…」输入分钟数或用滚轮选择恢复时间。恢复后接着原倒计时走

Windows 锁屏或睡眠时暂停提醒。恢复后工作计时开始新一轮，未结束的休息按原截止时间继续。

## 工作记录

在「计时」页查看今日累计，点击「记录」查看近 7 天的工作、休息和手动暂停时段。手动暂停单独标为「暂停」，不计入工作或休息时长

## 桌面便签

点击主窗口右上角的「桌面便签」。待办可勾选、用铅笔编辑，或拖动右侧手柄调整顺序。在「…」菜单里选择「批量删除」，可逐项选择或「全选」。删除后可在便签底部撤销。

添加或编辑待办时，点击「添加图片」，每条可附最多 3 张 PNG、JPEG、WebP 或 BMP 图片，每张不超过 8 MB。Windows 也支持在输入框按 Ctrl + V 粘贴截图。点击缩略图查看大图，多张图可用底部缩略图或左右方向键切换。滚轮缩放，Esc 关闭预览。

点击便签右上角的减号可收起为桌宠，点击桌宠可重新展开。待办保存在本机。

## 启动选项

「开机启动」默认关闭，开启后登录电脑时在托盘运行

「启动时自动开始」控制打开软件后是否自动开始倒计时，与开机启动分别设置

## 升级与卸载

升级前先退出旧版，再按对应平台的步骤打开新版。旧 Electron 版和原生版分别保存设置和工作记录，首次切换到原生版时请按需要调整设置。遇到异常可提交[问题反馈](https://github.com/pink-mimi/rest-reminder-releases/issues/new/choose)。

当前没有应用内自动更新，可从[版本列表](https://github.com/pink-mimi/rest-reminder-releases/releases)查看新版

停用便携版时，如果开启了「开机启动」，先在设置里关闭，再从托盘退出。Windows 的下载文件和运行缓存分别位于保存 EXE 的目录与 `%LOCALAPPDATA%\RestReminder\runtime`。

## 校验文件

各下载包的校验值位于 [SHA256SUMS.txt](SHA256SUMS.txt)，也随 Release 附件提供。

可在 PowerShell 中执行：

```powershell
Get-FileHash -LiteralPath '.\RestReminder-0.7.2-Windows-x64.exe' -Algorithm SHA256
```

在 macOS 终端中，可以运行 `shasum -a 256 RestReminder-0.7.1-macOS-arm64.zip`。

将输出的 Hash 与校验文件中的同名条目比较，确认文件内容一致。
