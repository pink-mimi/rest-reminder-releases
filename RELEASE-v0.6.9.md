## 透口气 v0.6.9 试用版

| 平台 | 下载大小 | 打开方式 |
| --- | ---: | --- |
| Windows x64 | 13.00 MB | 下载 `RestReminder-0.6.9-Windows-x64.exe` 后双击。 |
| Apple 芯片 Mac | 13.28 MB | 解压 `RestReminder-0.6.9-macOS-arm64.zip`，打开 `透口气.app`。 |

Windows 下载体积从 27.58 MB 降到 13.00 MB。首次启动时会写入约 35.6 MB 的运行缓存，任务栏和开机启动会指向下载的 EXE。Mac 下载体积从 16.34 MB 降到 13.28 MB，字体授权随应用一起解压。

升级前请从 Windows 托盘或 Mac 菜单栏退出旧版。Windows 试用包尚未正式签名。Mac 预览包已通过临时签名校验，尚未经过 Apple 公证。

### 已知问题

Windows 反复关闭和重开主窗口会逐步增加内存占用，v0.6.8 也能复现。v0.6.9 的测试中，重开 16 次后主进程私有内存从约 71 MiB 增至 121 MiB。

Mac 已通过启动、设置、窗口与滚动条测试。登录时打开、锁屏唤醒和多屏提醒仍需真机验证。

[使用说明](https://github.com/pink-mimi/rest-reminder-releases/blob/main/INSTALL.md) · [问题反馈](https://github.com/pink-mimi/rest-reminder-releases/issues/new/choose)
