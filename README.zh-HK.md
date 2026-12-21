<p align="center">
  <img src="docs/images/logo.png" width="88" alt="Enjoy Git" />
</p>

<h1 align="center">Enjoy Git</h1>

<p align="center">讓日常 Git 操作更直觀。</p>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest"><img src="https://img.shields.io/github/v/release/huangcs427/enjoy-git-release?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=1767e8" alt="最新版本" /></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B-334155" alt="macOS 13.0+" />
  <img src="https://img.shields.io/badge/Windows-x64%20%7C%20arm64-334155" alt="Windows x64 | arm64" />
  <img src="https://img.shields.io/badge/Linux-deb%20%7C%20rpm-334155" alt="Linux deb | rpm" />
  <a href="https://enjoygit.com"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-enjoygit.com-1767e8" alt="官網 enjoygit.com" /></a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest">GitHub Releases</a> ·
  <a href="https://pan.quark.cn/s/4547c67a0eca">夸克網盤</a> ·
  <a href="https://enjoygit.com">官網</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">版本記錄</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">回報問題</a>
</p>

Enjoy Git 是一款適用於 **macOS、Windows 和 Linux** 的桌面 Git 用戶端，提供簡體中文、繁體中文、英文與日文介面以及深淺色主題。它將程式碼差異審閱、分支提交圖、Worktree 並行開發、多模式衝突處理，以及內建終端機和 SSH / SFTP 工具整合在同一套本機優先的工作區中。

![繁體中文淺色介面：分支提交圖、提交詳情與程式碼差異](docs/images/history-zh-HK.png)

## 核心亮點

- **精確審閱與提交**：支援統一 / 並排差異對照、自動換行與忽略空白，可按檔案或選取行暫存、移出或捨棄；支援重用近期提交訊息、Amend 與提交並推送。
- **提交圖與程式碼追溯**：完整顯示分支、合併與標籤位置；支援按訊息、差異或作者全域搜尋，並提供獨立單一檔案歷史視窗與逐行檢視（Blame）歸屬高亮。
- **Worktree 並行開發**：為不同分支保留獨立工作目錄與未提交修改，支援從儲存庫入口一鍵切換，並在建立時按需共用 Git 忽略的目錄與檔案。
- **靈活處理合併衝突**：依場景自由選擇檔案內逐塊選邊、直接編輯儲存或三欄對照合併，並支援自動換行、同步捲動與步驟復原。
- **內建終端機與 SSH / SFTP**：除儲存庫內建終端機外，還內建支援自動重連與 `~/.ssh/config` 匯入的 SSH 終端機、SFTP 遠端瀏覽與多檔案並排對照編輯，以及可編排的命令流水線。
- **本機優先與安全加密**：所有儲存庫、設定與日誌均儲存在本機；密碼、Token 與 API Key 透過作業系統安全儲存加密保存，AI 提交訊息為選用功能並支援本地模型。

## 下載與安裝

可透過 [GitHub Releases](https://github.com/huangcs427/enjoy-git-release/releases/latest) 或 [夸克網盤](https://pan.quark.cn/s/4547c67a0eca) 下載適合你系統與處理器架構的安裝套件：

| 平台 | 安裝套件 | 架構 | Git 相依 |
| --- | --- | --- | --- |
| macOS 13.0（Ventura）或更新版本 | `.dmg` | `arm64`（Apple Silicon）、`x64`（Intel） | 內建 Git |
| Windows | `.exe` | `x64`、`arm64` | 內建 Git |
| Linux | `.deb`、`.rpm` | `x64`、`arm64` | 需先安裝系統 Git |

> [!NOTE]
> - Windows 和 macOS 安裝套件已透過 `dugite-native`（`v2.56.1`）內建 Git，安裝後即可使用；macOS 12（Monterey）裝置將繼續保留舊版而不再升級至新版本。
> - 安裝後可在主視窗標題列直接檢視新版本通知、下載更新並重新啟動安裝。

## 快速開始

1. **開啟專案**：加入本機儲存庫、複製遠端儲存庫（支援遞迴子模組），或掃描目錄批次匯入並依群組整理。
2. **審閱與提交**：在「本機變更」中對照差異，按檔案或選取程式碼行暫存，填寫或重用提交訊息後完成提交。
3. **同步與並行**：透過分支與遠端設定執行 Fetch / Pull / Push；需要同時處理多分支任務時直接建立或切換工作樹。

## 功能導覽

以下依日常開發工作流程組織，主場景直接預覽，更多細節截圖可展開檢視（點擊圖片可檢視原圖）。

| 工作流程 | 涵蓋功能 |
| --- | --- |
| [工作區、差異與精確提交](#changes) | 檔案分區、差異自動換行、按行暫存與捨棄、提交訊息歷史、Amend |
| [提交紀錄、挑選與程式碼追溯](#history) | 分支提交圖、紀錄搜尋、[挑選提交與整理歷史](#cherry-pick)、[檔案歷史](#file-history)、逐行檢視（Blame） |
| [工作樹、分支與儲藏](#worktrees) | Worktree 建立與切換、[分支、遠端與標籤同步](#branches)、儲藏（Stash）預覽與套用 |
| [衝突處理與三欄合併](#conflicts) | 檔案內逐塊選邊、直接編輯儲存、三欄對照合併、狀態復原與繼續 |
| [全文搜尋、AI、儲存庫與子模組](#search) | 正規全文搜尋與內建編輯、[AI 提交訊息](#ai)、[儲存庫接入與分組](#repositories)、[子模組管理](#submodules) |
| [內建終端機、SSH / SFTP 與流水線](#commands) | 儲存庫終端機、SSH 自動重連、SFTP 遠端對照編輯、自訂命令流水線、連線設定 |

<a id="changes"></a>

### 工作區、差異與精確提交

已暫存與未暫存檔案分區顯示，支援清單或檔案樹檢視。差異支援統一 / 並排對照、語法高亮、**自動換行**、忽略空白字元、展開上下文，以及圖片和 SVG 預覽。

[![工作區：檔案分區、並排差異與提交表單](docs/images/workspace-zh-HK.png)](docs/images/workspace-zh-HK.png)

<details>
<summary>展開檢視：按行暫存與提交訊息歷史</summary>

- **按行暫存與捨棄**：在 diff 中選取需要的程式碼行，按右鍵即可「將選取行加入暫存區」、按行移出暫存區或按行捨棄未暫存變更，把不同目的的改動拆分至獨立提交。

[![選取程式碼行並開啟按行暫存選單](docs/images/line-staging-zh-HK.png)](docs/images/line-staging-zh-HK.png)

- **提交訊息歷史與修訂**：標題與內文分開填寫，可從歷史入口重用最近的提交訊息並繼續調整；支援 Amend、略過提交鉤子、提交並推送，點擊提交身分可修改姓名與電郵。

[![提交標題與內文，以及可重用的最近提交訊息](docs/images/commit-message-zh-HK.png)](docs/images/commit-message-zh-HK.png)

</details>

<a id="history"></a>

### 提交紀錄、挑選與程式碼追溯

分支提交圖清楚顯示提交、分叉、合併、標籤及本機 / 遠端分支位置。選擇任意提交即可檢視作者、時間、SHA、變更檔案和程式碼差異，亦可切換至檔案樹瀏覽該版本目錄；紀錄搜尋支援按提交訊息、差異內容或作者尋找，並用 `Enter` / `Shift + Enter` 在符合結果之間跳轉。

[![在提交圖中搜尋紀錄並檢視符合結果](docs/images/history-search-zh-HK.png)](docs/images/history-search-zh-HK.png)

<details>
<summary>展開檢視：挑選提交與整理歷史、單一檔案歷史與逐行檢視（Blame）</summary>

<a id="cherry-pick"></a>

- **挑選提交（Cherry-pick）與整理歷史**：使用 `Cmd`（macOS）/ `Ctrl`（Windows、Linux）點擊多選或 `Shift` 連續選取提交，按右鍵開啟「挑選提交」並指定目標分支，提交會按先舊後新的順序套用；若目標分支已在其他工作樹檢出，會提示直接切換。右鍵選單亦提供還原提交（Revert）、撤回最近提交、合併提交（Squash）、編輯訊息、重新排序和刪除等操作；分支選單支援合併與變基（Rebase）。

[![選取兩個提交，並指定挑選的目標分支](docs/images/cherry-pick-zh-HK.png)](docs/images/cherry-pick-zh-HK.png)

<a id="file-history"></a>

- **單一檔案歷史**：在檔案右鍵選單中選擇「檢視檔案歷史紀錄」，於獨立視窗逐次瀏覽該檔案的提交與 diff，並按分支和關鍵字篩選。

[![獨立視窗中的單一檔案提交歷史與程式碼差異](docs/images/file-history-zh-HK.png)](docs/images/file-history-zh-HK.png)

- **逐行檢視（Blame）**：檢視每一行最後修改它的提交、作者和日期；點擊左側提交歸屬可突出顯示對應程式碼行，結合檔案提交清單追溯程式碼演變過程。

[![逐行檢視：提交歸屬、作者與對應程式碼行高亮](docs/images/blame-zh-HK.png)](docs/images/blame-zh-HK.png)

</details>

<a id="worktrees"></a>

### 工作樹並行開發、分支與儲藏

Git Worktree 讓同一儲存庫的不同分支各自擁有獨立的工作目錄。你可以在保留目前任務未提交修改的同時，切換或建立工作樹處理修復或新功能，互不打斷。

[![切換至功能分支工作樹後，檢視所有工作樹與目前項目](docs/images/worktree-switch-zh-HK.png)](docs/images/worktree-switch-zh-HK.png)

<details>
<summary>展開檢視：建立工作樹、分支與遠端同步、儲藏管理</summary>

- **建立工作樹**：在儲存庫入口按右鍵選擇「新增工作樹」，指定目錄與分支（亦可同時建立新分支），支援按需重用 Git 忽略的目錄與檔案，建立後自動切換過去。

[![建立工作樹：目錄、分支與忽略目錄共享選項](docs/images/worktrees-zh-HK.png)](docs/images/worktrees-zh-HK.png)

<a id="branches"></a>

- **分支、遠端與標籤**：支援建立、檢出、重新命名、刪除分支，管理追蹤關係與多個遠端，以及 Fetch / Pull / Push 同步；推送前可明確指定本機分支、遠端和目標分支，同時支援標籤的建立、瀏覽、檢出與刪除。

[![推送設定：本機分支、遠端與目標分支](docs/images/branch-sync-zh-HK.png)](docs/images/branch-sync-zh-HK.png)

- **儲藏（Stash）**：暫時收起尚未完成的工作，之後在詳情中檢視已儲存的檔案（含未追蹤檔案）與差異，再按需套用、彈出或刪除。

[![檢視儲藏內容及套用、彈出等操作](docs/images/stash-zh-HK.png)](docs/images/stash-zh-HK.png)

</details>

<a id="conflicts"></a>

### 衝突處理與三欄合併

合併、拉取、變基或挑選提交發生文字衝突時，可依衝突複雜度自由切換 **檔案內選邊**、**手動直接編輯** 或 **三欄對照合併**。確認衝突消除後即可暫存或「標記為已解決」，並沿用衝突橫幅提供的繼續、跳過、中止與逐步復原操作完成流程。

[![直接在衝突檔案中選擇目前、傳入或雙方內容](docs/images/conflict-inline-zh-HK.png)](docs/images/conflict-inline-zh-HK.png)

<details>
<summary>展開檢視：直接編輯衝突檔案與三欄合併編輯器</summary>

- **手動編輯衝突檔案**：點擊檔案上方「編輯」即可直接整合雙方邏輯、清理衝突標記並儲存結果。

[![直接編輯衝突檔案：整合後的程式碼、取消編輯與儲存入口](docs/images/conflict-edit-zh-HK.png)](docs/images/conflict-edit-zh-HK.png)

- **三欄合併**：在雙方版本與可編輯結果之間對照、選邊或組合變更，工具列支援自動換行、同步捲動、顯示空白字元、摺疊未變更行，以及版本比較和復原 / 重做。

[![三欄合併：雙方版本、衝突區域與可編輯結果](docs/images/merge-zh-HK.png)](docs/images/merge-zh-HK.png)

</details>

<a id="search"></a>

### 全文搜尋、AI 提交、儲存庫與子模組

目錄樹支援按檔案名稱或檔案內容全文搜尋，可切換大小寫、全字和正規表示式。點擊符合項目直接定位至程式碼行，並在內建編輯器中檢視、取代與儲存，變更即時反映回 Git 工作區。

[![全文搜尋與取代：符合清單及內建程式碼編輯器](docs/images/search-zh-HK.png)](docs/images/search-zh-HK.png)

<details>
<summary>展開檢視：AI 提交訊息、儲存庫分組管理與子模組</summary>

<a id="ai"></a>

- **AI 提交訊息**：設定模型介面與模型（支援雲端或本地模型）後，可根據程式碼變更產生提交訊息草稿，支援設定輸出語言、上下文長度、逾時時間、補充指示與忽略檔案規則，產生後可繼續編輯再提交。

[![AI 提交訊息：模型、語言、上下文與補充指示](docs/images/ai-zh-HK.png)](docs/images/ai-zh-HK.png)

<a id="repositories"></a>

- **儲存庫接入與專案組織**：支援建立、複製、新增本地儲存庫以及目錄批次掃描匯入；專案可設定別名並按群組整理，在多分頁或快速切換視窗中搜尋切換（分頁空間不足時仍保留目前儲存庫，切換過程減少畫面閃爍）。

[![儲存庫分組、專案搜尋與快速切換](docs/images/repositories-zh-HK.png)](docs/images/repositories-zh-HK.png)

<a id="submodules"></a>

- **子模組管理**：支援遞迴複製、新增子模組與按需檢出版本；儲存庫分頁與快速切換以「父儲存庫 / 子模組」清楚標明歸屬，子模組差異會區分父儲存庫記錄、暫存區和實際檢出版本，標明指標前進、回退或分叉並可複製各版本 SHA。

[![子模組差異：版本指標變化與新增提交](docs/images/submodules-zh-HK.png)](docs/images/submodules-zh-HK.png)

</details>

<a id="commands"></a>

### 內建終端機、SSH / SFTP 與命令流水線

- **儲存庫內建終端機**：在目前儲存庫直接開啟終端機執行 Git 或專案命令，支援快捷尋找與自訂終端機設定；亦可透過命令列入口直接開啟儲存庫。
- **SSH 終端機與 SFTP 檔案管理**：支援從 `~/.ssh/config` 匯入主機，斷線自動重連並保留已開啟的遠端檔案；提供遠端目錄瀏覽、遞迴搜尋、空白鍵快速預覽、多檔案遠端編輯器與**並排對照編輯**，支援跟隨 SSH 終端機目錄及批次傳輸進度顯示。
- **連線與環境設定**：內建 SSH 金鑰管理、GitHub OAuth 認證、網絡代理（支援代理憑據與頭像代理）、外部程式開啟設定，Windows 下支援直接接入 **WSL 儲存庫**。

[![儲存庫內建終端機：檢視提交紀錄和工作區狀態](docs/images/terminal-zh-HK.png)](docs/images/terminal-zh-HK.png)

<details>
<summary>展開檢視：自訂命令流水線與工作中心</summary>

按儲存庫將本機命令、SFTP 檔案傳輸（支援萬用字元 / 正規篩選與排除規則）和遠端命令編排為可重用流水線；內建程式碼編輯器支援語法高亮與跨儲存庫複製步驟，工作中心提供執行紀錄搜尋、狀態與輸出檢視。

[![自訂命令：按順序編排檢查流水線](docs/images/commands-zh-HK.png)](docs/images/commands-zh-HK.png)

</details>

## 語言、外觀與資料私隱

- **多語言與深淺色主題**：支援簡體中文、繁體中文、English 和日本語，提供淺色、深色（含「經典」「清晰」兩種邊框風格）和跟隨系統外觀。
- **資料與私隱**：所有儲存庫、專案資訊、應用程式設定與本機日誌均儲存在你的裝置上，不會自動上傳；密碼、Token 和 API Key 透過作業系統安全能力加密保存。應用程式會傳送匿名每日活躍統計。詳情請參閱 [私隱政策](https://enjoygit.com/privacyPolicy.html)。

<details>
<summary>檢視深色主題介面</summary>

[![繁體中文深色主題：分支提交圖與程式碼差異](docs/images/theme-dark-zh-HK.png)](docs/images/theme-dark-zh-HK.png)

</details>

## dugite-native 與內建 Git 原始碼

Windows / macOS 的內建 Git 由 [dugite-native](https://github.com/desktop/dugite-native) 提供。目前資源設定使用 `v2.56.1`；[完整 GPL-2.0 授權條款](docs/licenses/dugite-native-GPL-2.0.txt)、固定版本的上游原始碼和建置入口見[第三方聲明](THIRD_PARTY_NOTICES.md#dugite-native-and-bundled-git)。

以下呼叫範例展示 Git 路徑、環境變數設定與子程序啟動；亦可直接檢視[原始碼檔案](docs/dugite-native-usage.ts)。

<details>
<summary>展開 dugite-native 呼叫原始碼</summary>

```ts
/**
 * 本軟件內建的 Git 使用 dugite-native
 * https://github.com/desktop/dugite-native
 */
import { spawn } from 'child_process';
import * as fs from 'fs-extra';
import * as path from 'path';

const getWin32GitSubfolder = (arch?: string): string => {
  const archRes = arch || process.arch
  if (archRes === 'x64') return 'ucrt64'
  if (archRes === 'arm64') return 'clangarm64'
  return 'mingw32'
}

interface TObjectValue { [key: string]: any }

const getGitPathAndGitEnv = (envTemp?: TObjectValue) => {
  let env = { ...process.env, ...(envTemp || {}) }
  const gitFolder = path.join(__dirname, 'git')
  let gitPath = ''
  if (process.platform === 'win32') {
    const win32GitSubfolder = getWin32GitSubfolder()
    gitPath = path.join(gitFolder, 'cmd', 'git.exe')
    env.GIT_EXEC_PATH = path.join(gitFolder, win32GitSubfolder, 'libexec', 'git-core')
    env.PATH = `${gitFolder}\\${win32GitSubfolder}\\bin;${gitFolder}\\usr\\bin;${env.PATH ?? ''}`
  } else {
    gitPath = path.join(gitFolder, 'bin', 'git')
    env.GIT_CONFIG_SYSTEM = path.join(gitFolder, 'etc', 'gitconfig')
    env.GIT_EXEC_PATH = path.join(gitFolder, 'libexec', 'git-core')
    env.GIT_TEMPLATE_DIR = path.join(gitFolder, 'share', 'git-core', 'templates')
  }
  if (!fs.existsSync(gitPath)) {
    env = { ...envTemp }
    gitPath = 'git'
  }
  return { env, gitPath }
}

export const git = (args: string[], options: TObjectValue) => {
  if (!options) options = {}
  const { gitPath, env } = getGitPathAndGitEnv(options.env)
  options.env = env
  return spawn(gitPath, args, options)
}
```

</details>

## 鳴謝

- 提交圖（Git Graph）佈局和部分 SVG 繪製程式碼改編自 [VS Code（Code - OSS）的 Source Control History Graph](https://github.com/microsoft/vscode/blob/25c94ab342a6b167d4b97ade0829955d4f7e094e/src/vs/workbench/contrib/scm/browser/scmHistory.ts)，遵循 MIT 授權條款。來源版本、版權與完整授權條款見[第三方聲明](THIRD_PARTY_NOTICES.md)。
- Windows / macOS 內建的 Git 使用 [dugite-native](https://github.com/desktop/dugite-native) 提供的發行套件。

---

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">版本記錄</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">GitHub Issues</a> ·
  <a href="https://enjoygit.com">官網</a> ·
  <a href="https://enjoygit.com/privacyPolicy.html">私隱政策</a> ·
  <a href="mailto:huangcs427@163.com">電郵聯絡</a>
</p>
