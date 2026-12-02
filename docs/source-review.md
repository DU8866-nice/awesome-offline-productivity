# Source review

Review date: **25 October 2026**. All entries were checked against official repositories or product documentation. Repository availability and archived status were checked through GitHub. This is a documentation review, not an installation test, security audit or confirmation that every feature works offline.

The application source repositories listed below were not archived at review time. Mirrors and release-only repositories are not treated as complete product specifications; relevant official product pages are included where needed.

| Resource | Offline condition | Primary evidence |
| --- | --- | --- |
| Joplin | Optional sync: 普通本地笔记不需要云同步。 | [Source 1](https://github.com/laurent22/joplin/blob/dev/README.md) |
| Koru | Optional sync: 笔记保存在本机数据库中，读写可离线；设备间点对点同步、可选的 Koru Cloud 登录和更新需要联网。Windows、macOS 和 Linux 均有正式版（Linux 自 0.1.4 起）。 | [Source 1](https://github.com/koruworks/mono/blob/main/README.md) · [Source 2](https://github.com/koruworks/mono/blob/main/releases/0.1.4.toml) |
| LocArk | Local files: 2026-11-26 documentation review only. Core local notes and password records work offline after official store installation. Workspace data is app-managed; new workspaces use encryption and legacy plaintext workspaces remain supported. Pro verification, purchases, remote note images and optional third-party folder sync may need internet. | [Offline notes](https://locark.com/encrypted-notes/) · [Product facts](https://locark.com/press/) · [Network boundaries](https://locark.com/privacy/) · [Storage and export](https://locark.com/locark-workspace-setup-guide/) · [Free/Pro scope](https://locark.com/pricing/) · [Current maintenance](https://locark.com/changelog/) |
| Obsidian | Optional sync: 本地笔记可离线；同步、发布及部分插件需要联网。 | [Source 1](https://github.com/obsidianmd/obsidian-releases/blob/master/README.md) · [Source 2](https://obsidian.md/) |
| Zettlr | Local files: 使用本地文件；部分导出格式可能需要预装 Pandoc 或 LaTeX。 | [Source 1](https://github.com/Zettlr/Zettlr/blob/develop/README.md) · [Source 2](https://www.zettlr.com/) |
| LibreOffice | Local files: 本地办公和导出可离线；联机协作不在收录范围内。 | [Source 1](https://github.com/LibreOffice/core/blob/master/README.md) |
| NAPS2 | Prepare assets: 先下载 OCR 语言包；设备驱动也需事先准备。 | [Source 1](https://github.com/cyanfish/naps2/blob/master/README.md) · [Source 2](https://www.naps2.com/doc/ocr) |
| PDFsam Basic | Local files: 本条仅指 Basic 桌面版的本地 PDF 操作。 | [Source 1](https://github.com/torakiki/pdfsam/blob/master/README.md) · [Source 2](https://pdfsam.org/pdfsam-basic/) |
| draw.io Desktop | Local files: 使用桌面版和本地文件；更新检查可能联网。 | [Source 1](https://github.com/jgraph/drawio-desktop/blob/dev/README.md) |
| GIMP | Local files: 核心图像编辑基于本地文件；第三方插件另行评估。 | [Source 1](https://github.com/GNOME/gimp/blob/master/README) · [Source 2](https://www.gimp.org/) |
| Krita | Local files: 画笔和素材若未内置，需要提前准备。 | [Source 1](https://github.com/KDE/krita/blob/master/README.md) |
| XShots | Prepare assets: 2026-12-02 documentation review plus publisher confirmation, not a runtime test. After installation, required resource downloads and valid access, project creation, editing and PNG/JPEG batch export work offline; macOS 14+. Trial/pass expiry, purchases/restoration, automatic translation and third-party MCP clients have separate requirements. | [Product and pricing](https://selfark.com/xshots/) · [Product facts](https://selfark.com/xshots/press) · [Export and access](https://selfark.com/xshots/support) · [Local storage and Apple services](https://selfark.com/xshots/privacy) · [Availability and maintenance](https://apps.apple.com/us/app/xshots-app-screenshot-maker/id6789394140) |
| Audacity | Local files: 本条指本地录制和编辑，不包括云服务。 | [Source 1](https://github.com/audacity/audacity/blob/master/README.md) |
| HandBrake | Local files: 处理已存储在本机的视频；不是在线视频下载工具。 | [Source 1](https://github.com/HandBrake/HandBrake/blob/master/README.markdown) |
| Shotcut | Local files: 媒体和所用素材需已保存在本地。 | [Source 1](https://github.com/mltframework/shotcut/blob/master/README.md) |
| Jan | Prepare assets: 提前下载适合硬件的模型，离线时不使用云端 API。 | [Source 1](https://github.com/janhq/jan/blob/main/README.md) |
| Ollama | Prepare assets: 先下载本地模型；官方 FAQ 提供关闭云功能的方法。 | [Source 1](https://github.com/ollama/ollama/blob/main/README.md) · [Source 2](https://docs.ollama.com/faq) |
| whisper.cpp | Prepare assets: 需先准备模型、程序和音频格式转换工具。 | [Source 1](https://github.com/ggml-org/whisper.cpp/blob/master/README.md) |
| Espanso | Local files: 本地文本展开可离线；外部脚本或扩展包可能需要联网。 | [Source 1](https://github.com/espanso/espanso/blob/dev/README.md) |
| Flow Launcher | Local files: 离线范围仅包括本地应用、文件和系统功能。 | [Source 1](https://github.com/Flow-Launcher/Flow.Launcher/blob/dev/README.md) |
| PowerToys | Local files: 仅收录本地工具功能；联网和 AI 扩展需单独检查。 | [Source 1](https://github.com/microsoft/PowerToys/blob/main/README.md) |
| 7-Zip | Local files: 此处平台指桌面图形界面，不泛指所有命令行移植版。 | [Source 1](https://github.com/ip7z/7zip/blob/main/README.md) · [Source 2](https://www.7-zip.org/) |
| LocalSend | LAN required: 两台设备需要本地网络连接；不是无任何网络也能传输。 | [Source 1](https://github.com/localsend/localsend/blob/main/README.md) |
| restic | Local storage: 离线方案使用本地或外接盘仓库；远程存储需要网络。 | [Source 1](https://github.com/restic/restic/blob/master/README.md) |
| calibre | Local files: 离线使用本地书库；联网抓取元数据不属于离线功能。 | [Source 1](https://github.com/kovidgoyal/calibre/blob/master/README.md) |
| GoldenDict-ng | Prepare assets: 需要自行提供兼容词典；在线词典功能不属于离线范围。 | [Source 1](https://github.com/xiaoyifang/goldendict-ng/blob/staged/README.md) · [Source 2](https://xiaoyifang.github.io/goldendict-ng/) |
| Zotero | Optional sync: 阅读、整理已保存的资料可离线；自动抓取元数据需要联网。 | [Source 1](https://github.com/zotero/zotero/blob/main/README.md) · [Source 2](https://www.zotero.org/support/quick_start_guide) |

### LocArk documentation review — 26 November 2026

The entry covers the free core workflow of creating, editing, organizing and searching local notes and keeping password records. Install the desktop app through the official Mac App Store or Microsoft Store before disconnecting. This review did not install or run the app, disconnect a network, test recovery or inspect network traffic. Official documentation, rather than a runtime test, supports the offline statement.

LocArk is proprietary and no public application source repository was supplied, so its catalog repository and archived-status fields are `null`. The native workspace is not an interchangeable plain-text Markdown vault: new workspace content uses an app-managed encrypted format. Readable ZIP export is a separate portability operation, not a substitute for the complete native workspace backup. Paid kanban and mind-map creation are outside this entry's offline task; the free core is distinguished from optional annual or lifetime Pro.

### XShots source review — 2 December 2026

XShots adds a macOS workflow for designing a complete app-store screenshot sequence, keeping localized copy with the project and batch-exporting PNG/JPEG files. It is distinct from a general image editor or screenshot capture utility.

**Evidence boundary:** the official pages document local projects and rendering, export, StoreKit access and macOS 14+. The product owner separately confirmed to the authorised SELFARK LTD representative preparing this contribution that, after the first download, any required resources and valid authorization, project creation, editing and screenshot export can run without internet. This is an attributed publisher statement, not an independently observed offline test or a claim that every feature is offline. No application was installed or run for this contribution.

Download and establish valid access before disconnecting. The one-time three-day trial is followed by a US$0.99 non-renewing seven-day pass or US$19.99 Pro Lifetime; regional prices vary. An expired trial/pass does not retain editing or screenshot export. Automatic translation and third-party MCP/AI clients are outside this offline task. XShots is proprietary; public source and repository archived status are `null`. Apple metadata lists version 1.1.1, updated 12 November 2026.

This original addition was prepared with AI assistance by Zac Lee, an authorised representative of SELFARK LTD, and is offered under the repository's CC0 dedication. No endorsement by the maintainer is implied.

## Review limits
- Platform names describe supported desktop families, not every OS version or CPU architecture. Check the official download page for your machine.
- Offline scope is restricted to the task described in the readme. Downloads, updates, optional cloud integrations and remote resources may require internet.
- No blanket claim is made about telemetry, security, price or open-source status. Obsidian is proprietary.
- LocalSend is internet-independent but requires a reachable local network. restic is offline only when a local destination is selected.
- Language models, OCR packs, media and dictionaries must be obtained before disconnecting.
- The three workflow guides are source-based walkthroughs, not reported test results.
## Maintaining this record
For each contribution, check the official source again and record the date, operating system, exact local task, required assets and optional online features. If someone performs a runtime test, add a dated test record including the application version and evidence rather than silently upgrading this documentation review to a test claim.
