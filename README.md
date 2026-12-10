<p align="center">
  <img src="docs/images/cover.jpg" alt="AO3 Stats — 看清每一次增长，记录每一章变化 / Track your growth, chapter by chapter" width="100%">
</p>

# AO3 Stats

**看清每一次增长，记录每一章变化。**  
**Track your growth, chapter by chapter.**

Windows / macOS · 中文 / English · 本机保存 / Local storage

**[下载最新版本 / Download](https://github.com/uivsui531/ao3-stats-desktop/releases/latest)** · **[反馈问题与建议 / Feedback & suggestions](https://github.com/uivsui531/ao3-stats-desktop/issues)**

[中文介绍](#中文介绍) · [English](#english) · [功能预览 / Screenshots](#功能预览--screenshots) · [安装与升级 / Setup](#安装与升级--setup)

## 中文介绍

写下一个故事，往往需要很长时间。但作品收到的每一次点击、点赞和收藏，很容易淹没在不断更新的数字里。

**AO3 Stats 是一款为 AO3 作者设计的本地数据统计工具。** 它将你保存的统计快照整理成趋势图，让你看见作品如何慢慢积累读者，也能记录不同章节之间的数据变化。

从第一份快照开始，为自己的创作留下一份可以回看的记录。

- **看见积累**：按日、周、月、年查看作者和作品的累计总量。柔和曲线搭配自适应数轴，让细微变化也更容易辨认。
- **记录章节节点**：为章节命名并关联已有快照，在图上留下插针，查看相邻章节记录之间的各项数据变化。
- **比较不同作品**：最多四篇作品共用一张趋势图，观察各自的增长节奏。
- **追溯变化来源**：点击作者趋势数据点，查看总量、周期净变化以及各作品的贡献。
- **回看历史记录**：通过年月日历查找快照，回看当时的作者总量。
- **管理多个账号**：支持账号切换、特别关注、JSON 备份与导入，账号迁移时保留相关历史和章节设置。

## English

A story can take months—or years—to write. The responses it receives often disappear into a changing set of numbers.

**AO3 Stats is a local statistics tool built for AO3 authors.** It turns saved statistics snapshots into readable trends, helping you follow your works over time and record changes between chapter milestones.

Start with your first snapshot and build a history you can return to.

- **Follow your progress:** Explore cumulative author and work totals by day, week, month or year. Smooth curves and adaptive axes make subtle changes easier to see.
- **Mark chapter milestones:** Name a chapter, associate it with an existing snapshot, and compare its statistics with the previous chapter record.
- **Compare your works:** Follow up to four works on one trend chart and explore their individual growth patterns.
- **Understand each change:** Select an author trend point to see its total, period-to-period net change and each work’s contribution.
- **Revisit your history:** Browse snapshots by year and month, then select a date to see the author totals captured that day.
- **Keep accounts organized:** Switch accounts, maintain a watchlist, export or import JSON backups, and preserve relevant history and chapter settings during account migration.

## 功能预览 / Screenshots

以下为中文界面的实际截图；程序也支持英文界面。部分作品名称已由提供者遮挡。  
These are screenshots of the Chinese interface; English is also supported. Some work names have been obscured by the contributor.

### 作者总览 / Author overview

点击、点赞、评论串、书签、作者订阅、作品订阅和总字数集中展示；同时查看最近两次采集之间的净变化。  
View hits, kudos, comment threads, bookmarks, author subscriptions, work subscriptions and word counts, alongside changes between the two most recent captures.

![作者总览：累计总量、最近采集变化和快照时间 / Author overview with cumulative totals, capture changes and snapshot time](docs/images/author-overview.png)

### 章节快照 / Chapter snapshots

给章节关联快照，在作品趋势图上留下节点。点击插针查看章节名称，下方记录展示各项总量与相邻章节记录之间的变化。  
Associate chapters with snapshots and mark milestones on a work’s chart. Select a pin to see chapter names; records below show totals and changes between successive chapter snapshots.

![作品趋势图中的章节插针及章节快照数据 / Chapter pins and chapter snapshot records](docs/images/chapter-snapshots.png)

<details>
<summary><strong>展开查看：作品趋势比对 / Work trend comparison</strong></summary>

最多四篇作品一起比对。图中所有作品共用同一数轴；数值集中区间自动展开，空白区间压缩，并用折线标记刻度比例的变化。  
Compare up to four works on a shared axis. Adaptive ranges expand clustered values and compress empty gaps, with transition markers showing changes in scale.

![两篇作品的点击总量趋势比对 / Cumulative hit trends for two works](docs/images/work-comparison.png)

</details>

<details>
<summary><strong>展开查看：作者趋势与变化来源 / Author trends & contribution breakdown</strong></summary>

最多同时选择两项指标，分别使用左右纵轴。点击数据点，查看周期净变化、实际快照时间和来源作品贡献。  
Select up to two metrics on separate left and right axes. Choose a point to inspect period changes, actual capture times and per-work contributions.

![作者双轴总量趋势和各作品的变化贡献 / Dual-axis author trends with per-work contribution details](docs/images/author-trends.png)

</details>

## 安装与升级 / Setup

### 运行要求 / Requirements

- Windows 10/11 或 macOS；安装 [Python 3.10 或更新版本 / Python 3.10+](https://www.python.org/downloads/)。
- 使用扩展采集需安装 Chrome 120 或更新版本；仅手动上传 HTML 时无需扩展。  
  Chrome 120+ is required for extension capture. The extension is optional for manual HTML imports.
- 日常使用不需要 Node.js、pip 或 Playwright。  
  Node.js, pip and Playwright are not required for everyday use.

### 下载与安装 / Download and Installation

1. 在 [最新 Release 页面](https://github.com/uivsui531/ao3-stats-desktop/releases/latest) 的 **Assets** 中下载 `AO3_Stats_vX_X_X_Full_Install.zip`。  
   Download `AO3_Stats_vX_X_X_Full_Install.zip` from the **Assets** section of the [latest Release](https://github.com/uivsui531/ao3-stats-desktop/releases/latest).

2. 完整解压整个压缩包。  
   Extract all files from the ZIP archive.

3. 运行对应系统的安装文件：  
   Run the installer for your operating system:

   **Windows：**双击 `Install_AO3_Stats.bat`。  
   **Windows:** Double-click `Install_AO3_Stats.bat`.

   **macOS：**双击 `Install_AO3_Stats.command`。  
   **macOS:** Double-click `Install_AO3_Stats.command`.

4. 按首次打开的指引安装和连接 Chrome 扩展。若只想手动上传 AO3 的统计页面 HTML，无需安装 Chrome 扩展。  
   Follow the instructions shown on first launch to install and connect the Chrome extension. The extension is optional if you only want to upload saved AO3 Statistics HTML files manually.

5. 启动程序：从安装后的程序目录运行对应系统的 Start 文件。  
   Start the tool by running the appropriate Start file from the installed program folder:

   **Windows：**双击 `Start_AO3_Stats.bat`。  
   **Windows:** Double-click `Start_AO3_Stats.bat`.

   **macOS：**双击 `Start_AO3_Stats.command`。  
   **macOS:** Double-click `Start_AO3_Stats.command`.

浏览器会打开本机看板，使用期间请保持启动的终端窗口打开。请下载完整安装包，不要将 GitHub 自动生成的 Source code 压缩包作为安装包。Windows 安装 Python 时，请勾选 **Add Python to PATH** 或保留 Python launcher。  
The browser will open the local dashboard. Keep the terminal window open while using the app. Download the full installation package rather than GitHub’s automatically generated Source code archives. When installing Python on Windows, enable **Add Python to PATH** or keep the Python launcher.

| 系统 / System | 首次安装 / Install | 日常启动 / Start | 升级 / Update |
| --- | --- | --- | --- |
| Windows | `Install_AO3_Stats.bat` | `Start_AO3_Stats.bat` | `Update_Existing_AO3_Stats.bat` |
| macOS | `Install_AO3_Stats.command` | `Start_AO3_Stats.command` | `Update_Existing_AO3_Stats.command` |

### 保存一份数据 / Capture a snapshot

在 Chrome 登录 AO3，打开自己的 **Statistics → All Years → Fandoms View** 页面，点击扩展的「读取并保存当前统计页」。数据写入本机归档，看板自动同步。也可以保存该页面的 HTML，在看板「数据更新」中手动上传并核对采集时间。  
Sign into AO3 in Chrome, open your **Statistics → All Years → Fandoms View** page, and select **Read and save current statistics** in the extension. The snapshot is saved locally and the dashboard syncs automatically. Alternatively, save the Statistics HTML page, upload it under Data update, and confirm its capture time.

扩展只在你点击时读取当前统计页面，不自动登录、不定时采集。  
The extension reads the current Statistics page only when you click; it does not sign in automatically or collect data on a schedule.

### 老用户升级 / Upgrading from an Earlier Version

1. 在旧程序中导出 JSON 备份。  
   Export a JSON backup from your current installation.

2. 关闭旧程序的终端窗口。  
   Close the terminal window running the current version.

3. 解压新版安装包。  
   Extract the new installation package.

4. 运行新版包中的升级工具：  
   Run the upgrade tool included in the new package:

   **Windows：**双击 `Update_Existing_AO3_Stats.bat`。  
   **Windows:** Double-click `Update_Existing_AO3_Stats.bat`.

   **macOS：**双击 `Update_Existing_AO3_Stats.command`。  
   **macOS:** Double-click `Update_Existing_AO3_Stats.command`.

5. 选择原来的程序文件夹，升级完成后从原文件夹重新启动。  
   Select your existing program folder, then restart the tool from that folder once the upgrade is complete.

   **Windows：**双击 `Start_AO3_Stats.bat`。  
   **Windows:** Double-click `Start_AO3_Stats.bat`.

   **macOS：**双击 `Start_AO3_Stats.command`。  
   **macOS:** Double-click `Start_AO3_Stats.command`.

6. 完成升级后，可删除下载的最新安装包（可选）。  
   Once the upgrade is complete, you may delete the downloaded installation package (optional).

升级会保留账号、快照和章节设置。第 6 步仅指下载的 ZIP，或用于升级的临时新版文件夹；请保留实际运行的原安装目录及其 `Chrome_Extension` 文件夹。  
Accounts, snapshots and chapter settings are preserved. Step 6 refers only to the downloaded ZIP or the temporary folder used as the update source. Keep the existing installation you run, including its `Chrome_Extension` folder.

## 记录口径与隐私 / Data & privacy

- **不必每天采集。** 无新快照的周期沿用最近已知总量，并保留实际采集时间；这表示没有新记录，不代表期间没有增长。  
  **Daily captures are optional.** Periods without new snapshots carry the last known total and retain its capture time. This means there is no new observation—not that no growth occurred.
- 统计从账号或作品的第一份有效快照开始，无法还原此前未保存的历史数据。章节差值表示所选快照之间的净变化，不是对某一章效果的因果判断。  
  History begins with an account’s or work’s first valid snapshot. Earlier unsaved statistics cannot be reconstructed. Chapter differences describe changes between selected snapshots, not a causal measure of a chapter’s impact.
- 多作品比对共用数轴，双指标趋势分别使用左右轴。分段数轴的区间比例可能不同，请结合刻度和实际数字阅读变化幅度。  
  Work comparisons share an axis; dual-metric trends use separate axes. Segmented ranges can have different scales, so use tick values and point details to interpret changes.
- 数据归档保存在自己电脑里，可导出 JSON 备份。程序不接收你的 AO3 密码或登录 Cookie。  
  Archives stay on your computer and can be exported as JSON. The app does not receive your AO3 password or login cookies.
- 每次打开或刷新页面会查询一次本项目的 GitHub 最新正式 Release；检查不上传账号或统计快照，也不会自动安装更新。  
  Each page load checks this project’s latest stable GitHub Release once, without sending account or snapshot data or installing updates automatically.

> 本项目为独立工具，与 AO3 / OTW 无关联。  
> An independent tool. Not affiliated with AO3 or the Organization for Transformative Works.

## 反馈问题与建议 / Feedback & suggestions

欢迎通过 [GitHub Issues](https://github.com/uivsui531/ao3-stats-desktop/issues) 分享使用体验、报告问题或提出建议。反馈时请附上运行版本、系统及复现步骤；截图请遮挡不想公开的信息，不要上传个人 JSON 归档。  
Use [GitHub Issues](https://github.com/uivsui531/ao3-stats-desktop/issues) to share feedback, report problems or suggest improvements. Include your app version, operating system and steps to reproduce. Hide private details in screenshots and keep personal JSON archives off public issues.
