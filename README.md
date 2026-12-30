# PDF, Word, Excel & PPT Viewer · DocPeek

PDF, Word, Excel and PPT viewer: preview Office documents (docx, xlsx, pptx), PDF, WPS, Pages, Numbers, Keynote and OpenDocument files in the sidebar, with Excel charts shown. Converts Pages and WPS files to Office formats. Runs locally.

![DocPeek in the DeepSeek Harness sidebar](packages/harness/screenshots/02-excel-en.png)

## Install

```bash
dsh plugin --profile web add dsh-pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek
```

Desktop app: replace `web` with `desktop`, or search for `DocPeek` in the plugin market.

## Features

Click a file in the DeepSeek Harness right sidebar and read it there. No office suite to install, no other window pops up.

## What it opens

| Kind | Extensions |
|---|---|
| Word, Excel, PowerPoint | docx, doc, xlsx, xls, pptx, ppt |
| Legacy WPS Office | wps, et, dps |
| Apple Pages, Numbers, Keynote | pages, numbers, key |
| OpenDocument | odt, ods, odp |
| Other | pdf, rtf, csv |

- **Excel charts, pictures and conditional formatting are shown**, sheet by sheet.
- Text documents and slides are shown page by page, with selectable text, zoom and page navigation.
- Apple and WPS files can be **saved as Word, Excel or PowerPoint** in one click: the new file is placed next to the original, which is left untouched; existing files are never overwritten.
- Try 5 files for free, then pay ¥19.9 once for lifetime access. Built-in examples do not count.
- To go back to the built-in preview, pick it under "Open with" in the file header.
- After the first install, "Try the example" in the bottom-right corner shows built-in samples without any file of your own.

## Example

Click any `.docx`, `.xlsx`, `.pptx`, `.pdf`, `.wps`, or `.pages` file in the DeepSeek Harness file tree to preview it in the right sidebar, or click **Try the example** in the welcome hint. To install on the DeepSeek Harness desktop profile:

```bash
dsh plugin --profile desktop add dsh-pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek
```

## How it works

DocPeek ships no document engine. It uses the LibreOffice Kit that comes with DeepSeek Harness to turn the file into pages on your computer, so the package is a few MB and your files never leave your machine.

## On Windows

The document engine of DeepSeek Harness needs the Microsoft Visual C++ runtime, which a freshly installed Windows may not have (the built-in Office preview needs it too). DocPeek then shows one button that downloads the official installer from Microsoft, checks its signature and runs it. PDF and CSV files open without it.

## Privacy

Files are converted and shown on your computer and are never uploaded. Like the other Yunfan plugins, DocPeek sends anonymous usage counts (event names only, no file names or contents) and fetches the list of recommended plugins; `DO_NOT_TRACK=1` turns both off.

## Known limits

- Preview only; no editing.
- The spreadsheet "Picture" view is an image: charts and formatting show, but cells cannot be selected; click "Data" in the toolbar to select and copy cell text. Very large sheets show the first 6000 rows and 60 columns.
- Apple documents are read by an open-source import library; complex layouts, effects and some charts may differ from the original app. When the engine cannot open a file, the first-page preview stored in the file is shown.
- Password-protected files cannot be opened (the page says so).
- Charts in Numbers files cannot be read; they are missing from the preview and from the converted Excel file.
- Layout can shift slightly after a format conversion; check the result.
- The document engine is available in local sessions only.

## Third-party components

pdf.js (Apache-2.0), fflate (MIT), Papa Parse (MIT). License texts are in `THIRD_PARTY_NOTICES.txt`. LibreOffice Kit (MPL-2.0) is provided by DeepSeek Harness and is not part of this package.

## Office文档预览与PDF预览 · DocPeek

Office文档预览与PDF预览：Word预览、Excel预览、PPT预览、WPS文档预览，Pages、Numbers、Keynote也能开，Excel图表正常显示；Pages转Word、WPS转Office。本机处理。

![DeepSeek Harness 侧栏里的 DocPeek](packages/harness/screenshots/01-excel-zh.png)

安装：`dsh plugin --profile web add dsh-pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek`（桌面版把 `web` 换成 `desktop`，或在插件市场搜索 DocPeek）。

在 DeepSeek Harness 右侧栏点开文件就能看，不用装对应的办公软件，也不会弹出别的窗口。

### 能打开什么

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

### 怎么工作的

DocPeek 自己不带文档引擎。它用 DeepSeek Harness 自带的 LibreOffice Kit 在本机把文件转成可以显示的页面，所以安装包只有几 MB，文件不会离开你的电脑。

### Windows 上

DeepSeek Harness 的文档引擎需要微软 Visual C++ 运行库，刚装好的 Windows 可能没有（自带的 Office 预览同样需要它）。这时 DocPeek 会给一个按钮：从微软官网下载官方安装程序，校验签名后运行。PDF 和 CSV 不需要它。

### 隐私

文件在你的电脑上转换和显示，不上传。和其他云帆插件一样，DocPeek 会发送匿名使用计数（只有事件名，没有文件名和内容），并获取推荐插件的清单；设置 `DO_NOT_TRACK=1` 可以都关掉。

### 已知的限制

- 只做预览，不能编辑。
- 表格的“画面”是图：能看图表和格式，不能选中单元格；要复制文字，点顶栏的“数据”。很大的表只显示前 6000 行、60 列。
- 苹果文稿由开源的导入库解析，复杂版式、特效和部分图表可能和原软件里不完全一样；引擎打不开时显示文件里自带的首页预览。
- 设了密码的文件打不开（会说明是加密文件）。
- Numbers 文件里的图表读不出来，预览和转成 Excel 后都没有。
- 格式转换后版式可能有细微变化，请检查结果。
- 文档引擎只在本机会话里可用。

### 第三方组件

pdf.js（Apache-2.0）、fflate（MIT）、Papa Parse（MIT）。许可证原文见包里的 `THIRD_PARTY_NOTICES.txt`。LibreOffice Kit（MPL-2.0）由 DeepSeek Harness 提供，不在本包内。

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
