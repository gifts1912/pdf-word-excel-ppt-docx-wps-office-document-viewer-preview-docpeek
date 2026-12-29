# Office文档预览与PDF预览 · DocPeek

在 DeepSeek Harness 右侧栏点开文件就能看，不用装对应的办公软件，也不会弹出别的窗口。

点右侧栏的“+”，再点 **DocPeek** 卡片，可以先看内置示例。

## 能打开什么

| 类型 | 后缀 |
|---|---|
| Word、Excel、PowerPoint | docx、doc、xlsx、xls、pptx、ppt |
| WPS 旧格式 | wps、et、dps |
| 苹果 Pages、Numbers、Keynote | pages、numbers、key |
| OpenDocument | odt、ods、odp |
| 其他 | pdf、rtf、csv |

- **Excel 的图表、图片、条件格式照常显示**，按工作表切换。
- 文字和演示文稿按页显示，文字可以选中复制，可以缩放、翻页。
- 苹果和 WPS 文件可以**一键另存成 Word、Excel、PowerPoint**：新文件放在原文件旁边，原文件不动，不覆盖已有文件。
- 免费试用 5 次，之后一次支付 ¥19.9 开通终身会员，不自动续费。内置示例不计次。
- 想换回自带预览：在文件头部的“打开方式”里选。
- 首次安装后右下角有“体验示例”，不需要任何文件就能看到效果。

## 怎么工作的

DocPeek 自己不带文档引擎。它用 DeepSeek Harness 自带的 LibreOffice Kit 在本机把文件转成可以显示的页面，所以安装包只有几 MB，文件不会离开你的电脑。

## Windows 上

DeepSeek Harness 的文档引擎需要微软 Visual C++ 运行库，刚装好的 Windows 可能没有（自带的 Office 预览同样需要它）。这时 DocPeek 会给一个按钮：从微软官网下载官方安装程序，校验签名后运行。PDF 和 CSV 不需要它。

## 隐私

文件在你的电脑上转换和显示，不上传。和其他云帆插件一样，DocPeek 会发送匿名使用计数（只有事件名，没有文件名和内容），并获取推荐插件的清单；设置 `DO_NOT_TRACK=1` 可以都关掉。

## 已知的限制

- 只做预览，不能编辑。
- 表格的“画面”是图：能看图表和格式，不能选中单元格；要复制文字，点顶栏的“数据”。很大的表只显示前 6000 行、60 列。
- 苹果文稿由开源的导入库解析，复杂版式、特效和部分图表可能和原软件里不完全一样；引擎打不开时显示文件里自带的首页预览。
- 设了密码的文件打不开（会说明是加密文件）。
- Numbers 文件里的图表读不出来，预览和转成 Excel 后都没有。
- 格式转换后版式可能有细微变化，请检查结果。
- 文档引擎只在本机会话里可用。

## 第三方组件

pdf.js（Apache-2.0）、fflate（MIT）、Papa Parse（MIT）。许可证原文见包里的 `THIRD_PARTY_NOTICES.txt`。LibreOffice Kit（MPL-2.0）由 DeepSeek Harness 提供，不在本包内。
