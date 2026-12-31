# Changelog

## 0.1.14 — 2026-12-31

增加表格和文本预览截断、页面渲染异常、内嵌预览和备用保存方式的诊断。开启「帮助改进」后，插件会自动上报文件格式、大小区间和脱敏诊断信息，不上传文件内容、路径或链接。可随时在隐私设置中关闭。

## 0.1.13 — 2026-12-31

支持将 WPS 保存的 RTF 转为 Word，修复并发另存时的重名冲突，原目录不可写时可下载转换结果。

## 0.1.12 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.1.11 — 2026-12-30

更新公共组件，支持服务端配置相关工具推荐。

Update shared plugin components and support remotely configured related tools.

## 0.1.10 - 2026-12-30

- Keep the existing document conversion fallback and improve account recovery after checkout.

## 0.1.8 (2026-12-29)

- Improve Windows runtime installation and recovery after interruption. Check engine responses and handle nested Pages documents and Chinese paths on Linux.
- 改进 Windows 运行库安装和中断恢复，校验引擎响应，处理嵌套 Pages 文档和 Linux 中文路径。

## 0.1.7 (2026-12-29)

- Try DocPeek with 5 files for free. Unlock lifetime access for ¥19.9 with a one-time payment. Built-in demos do not count.
- DocPeek 可免费试用 5 次，内置示例不计次。一次支付 ¥19.9 开通终身会员，无需续费。

## 0.1.6 (2026-12-29)

- Open Pages documents on Linux under non-UTF-8 locales and recover wrapped Pages archives during preview and Office export.

## 0.1.5 (2026-12-29)

- Handle RTF files saved as .doc, existing output paths, and additional conversion diagnostics on Windows.

## 0.1.4 (2026-12-28)

- Improve the Windows fallback for special file names. Ignore extra engine logs and reject incomplete conversions after a crash.

## 0.1.3 (2026-12-28)

- Improve Windows conversion for long and network paths. Recheck uncertain runtime results and distinguish a recovered conversion from a failed preview.

## 0.1.2 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.1.1 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- DeepSeek Harness: introductions from several Yunfan plugins now share one card that leaves by itself and shows in at most two starts, instead of a strip per plugin.

## 0.1.0 (2026-12-24)

- First version, for DeepSeek Harness. Free.
- Opens Word, Excel, PowerPoint, PDF, CSV, RTF, OpenDocument, legacy WPS and Apple Pages, Numbers and Keynote files in the right sidebar.
- Shows Excel charts, pictures and conditional formatting; a data view lets you select and copy cell text.
- Saves Apple and WPS files as Word, Excel or PowerPoint next to the original.
- Helps install the Microsoft runtime on Windows when the document engine needs it.
