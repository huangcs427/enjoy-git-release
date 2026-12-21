<p align="center">
  <img src="docs/images/logo.png" width="88" alt="Enjoy Git" />
</p>

<h1 align="center">Enjoy Git</h1>

<p align="center">让日常 Git 操作更直观。</p>

<p align="center">
  <strong>简体中文</strong> · <a href="README.zh-HK.md">繁體中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest"><img src="https://img.shields.io/github/v/release/huangcs427/enjoy-git-release?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=1767e8" alt="最新版本" /></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B-334155" alt="macOS 13.0+" />
  <img src="https://img.shields.io/badge/Windows-x64%20%7C%20arm64-334155" alt="Windows x64 | arm64" />
  <img src="https://img.shields.io/badge/Linux-deb%20%7C%20rpm-334155" alt="Linux deb | rpm" />
  <a href="https://enjoygit.com"><img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-enjoygit.com-1767e8" alt="官网 enjoygit.com" /></a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest">GitHub Releases</a> ·
  <a href="https://pan.quark.cn/s/4547c67a0eca">夸克网盘</a> ·
  <a href="https://enjoygit.com">官网</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">版本记录</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">反馈问题</a>
</p>

Enjoy Git 是一款面向 **macOS、Windows 和 Linux** 的桌面 Git 客户端，提供简体中文、繁體中文、英文与日文界面以及深浅色主题。它将代码差异审阅、分支提交图、Worktree 并行开发、多模式冲突解决，以及内置终端和 SSH / SFTP 工具整合在同一套本地优先的工作区中。

![简体中文浅色界面：分支提交图、提交详情与代码差异](docs/images/history-zh-CN.png)

## 核心亮点

- **精确审阅与提交**：支持统一 / 并排差异对比、自动换行与忽略空白，可按文件或选中行暂存、移出或丢弃；支持复用近期提交消息、Amend 与提交并推送。
- **提交图与代码追溯**：完整展示分支、合并与标签关系；支持按消息、差异或作者全局搜索，并提供独立单文件历史窗口与行级 Blame 归属高亮。
- **Worktree 并行开发**：为不同分支保留独立工作目录与未提交修改，支持从仓库入口一键切换，并在创建时按需共享 Git 忽略的目录与文件。
- **灵活处理合并冲突**：按场景自由选择文件内逐块选边、直接编辑保存或三栏对比合并，并支持自动换行、同步滚动与步骤撤销。
- **内置终端与 SSH / SFTP**：除仓库内置终端外，还内置支持自动重连与 `~/.ssh/config` 导入的 SSH 终端、SFTP 远程浏览与多文件并排对比编辑，以及可编排的命令流水线。
- **本地优先与安全加密**：所有仓库、配置与日志均保存在本机；密码、Token 与 API Key 通过系统安全存储加密保存，AI 提交消息为可选功能且支持本地模型。

## 下载与安装

可通过 [GitHub Releases](https://github.com/huangcs427/enjoy-git-release/releases/latest) 或 [夸克网盘](https://pan.quark.cn/s/4547c67a0eca) 下载适合你系统与处理器架构的安装包：

| 平台 | 安装包 | 架构 | Git 依赖 |
| --- | --- | --- | --- |
| macOS 13.0（Ventura）或更高版本 | `.dmg` | `arm64`（Apple Silicon）、`x64`（Intel） | 内置 Git |
| Windows | `.exe` | `x64`、`arm64` | 内置 Git |
| Linux | `.deb`、`.rpm` | `x64`、`arm64` | 需先安装系统 Git |

> [!NOTE]
> - Windows 和 macOS 安装包已通过 `dugite-native`（`v2.56.1`）内置 Git，安装后即可使用；macOS 12（Monterey）设备将继续保留旧版而不再升级至新版本。
> - 安装后可在主窗口标题栏直接查看新版本通知、下载更新并重启安装。

## 快速开始

1. **打开项目**：添加本地仓库、克隆远程仓库（支持递归子模块），或扫描目录批量导入并按分组整理。
2. **审阅与提交**：在「本地更改」中对照差异，按文件或选中代码行暂存，填写或复用提交消息后完成提交。
3. **同步与并行**：通过分支与远程设置执行 Fetch / Pull / Push；需要并行处理多分支任务时直接创建或切换工作树。

## 功能导览

以下按日常开发工作流组织，主场景直接预览，更多细节截图可展开查看（点击图片可查看原图）。

| 工作流 | 涵盖功能 |
| --- | --- |
| [工作区、差异与精确提交](#changes) | 文件分区、差异自动换行、按行暂存与丢弃、提交消息历史、Amend |
| [提交历史、遴选与代码追溯](#history) | 分支提交图、历史搜索、[遴选与历史整理](#cherry-pick)、[文件历史](#file-history)、按行审阅（Blame） |
| [工作树、分支与贮藏](#worktrees) | Worktree 创建与切换、[分支、远程与标签同步](#branches)、贮藏（Stash）预览与应用 |
| [冲突处理与三栏合并](#conflicts) | 文件内逐块选边、直接编辑保存、三栏对比合并、状态撤销与继续 |
| [全文搜索、AI、仓库与子模块](#search) | 正则全文搜索与内置编辑、[AI 提交消息](#ai)、[仓库接入与分组](#repositories)、[子模块管理](#submodules) |
| [内置终端、SSH / SFTP 与流水线](#commands) | 仓库终端、SSH 自动重连、SFTP 远程对比编辑、自定义命令流水线、连接设置 |

<a id="changes"></a>

### 工作区、差异与精确提交

已暂存与未暂存文件分区展示，支持列表或文件树视图。差异支持统一 / 并排对比、语法高亮、**自动换行**、忽略空白字符、展开上下文，以及图片和 SVG 预览。

[![工作区：文件分区、并排差异与提交表单](docs/images/workspace-zh-CN.png)](docs/images/workspace-zh-CN.png)

<details>
<summary>展开查看：按行暂存与提交消息历史</summary>

- **按行暂存与丢弃**：在 diff 中选中需要的代码行，右键即可「将选中行加入暂存区」、按行移出暂存区或按行丢弃未暂存修改，把不同目的的改动拆分到独立提交中。

[![选中代码行并打开按行暂存菜单](docs/images/line-staging-zh-CN.png)](docs/images/line-staging-zh-CN.png)

- **提交消息历史与修订**：标题与正文分开填写，可从历史入口复用近期提交消息并继续修改；支持 Amend、绕过提交钩子、提交并推送，点击提交身份可修改姓名与邮箱。

[![提交标题与正文，以及可复用的最近提交消息](docs/images/commit-message-zh-CN.png)](docs/images/commit-message-zh-CN.png)

</details>

<a id="history"></a>

### 提交历史、遴选与代码追溯

分支提交图清晰展示提交、分叉、合并、标签以及本地 / 远程分支位置。选择任意提交即可查看作者、时间、SHA、变更文件和代码差异，也可切换到文件树浏览该版本目录；历史搜索支持按提交消息、差异内容或作者查找，并用 `Enter` / `Shift + Enter` 在匹配结果间跳转。

[![在提交图中搜索历史并查看匹配结果](docs/images/history-search-zh-CN.png)](docs/images/history-search-zh-CN.png)

<details>
<summary>展开查看：遴选与历史整理、单文件历史与按行审阅（Blame）</summary>

<a id="cherry-pick"></a>

- **遴选（Cherry-pick）与历史整理**：使用 `Cmd`（macOS）/ `Ctrl`（Windows、Linux）点击多选或 `Shift` 连续选择提交，右键打开「遴选提交」并指定目标分支，提交会按先旧后新的顺序应用；若目标分支已在其他工作树检出，会提示直接切换。右键菜单还提供撤销提交（Revert）、撤回最近提交、合并提交（Squash）、编辑消息、重排和删除等操作；分支菜单支持合并与变基（Rebase）。

[![选择两个提交，并指定遴选的目标分支](docs/images/cherry-pick-zh-CN.png)](docs/images/cherry-pick-zh-CN.png)

<a id="file-history"></a>

- **单文件历史**：在文件右键菜单中选择「查看文件历史记录」，在独立窗口里逐次浏览该文件的提交与 diff，并按分支和关键词筛选。

[![独立窗口中的单文件提交历史与代码差异](docs/images/file-history-zh-CN.png)](docs/images/file-history-zh-CN.png)

- **按行审阅（Blame）**：查看每一行最后修改它的提交、作者和日期；点击左侧提交归属可高亮对应代码行，结合文件提交列表追溯代码演变过程。

[![按行审阅：提交归属、作者与对应代码行高亮](docs/images/blame-zh-CN.png)](docs/images/blame-zh-CN.png)

</details>

<a id="worktrees"></a>

### 工作树并行开发、分支与贮藏

Git Worktree 让同一个仓库的不同分支各自拥有独立的工作目录。你可以在保留当前任务未提交修改的同时，切换或新建工作树去处理修复或新功能，互不打断。

[![切换到功能分支工作树后，查看全部工作树与当前项](docs/images/worktree-switch-zh-CN.png)](docs/images/worktree-switch-zh-CN.png)

<details>
<summary>展开查看：创建工作树、分支与远程同步、贮藏管理</summary>

- **创建工作树**：右键仓库入口选择「添加工作树」，指定目录与分支（也可同时新建分支），支持按需复用 Git 忽略的目录和文件，创建后自动切换过去。

[![创建工作树：目录、分支与忽略目录共享选项](docs/images/worktrees-zh-CN.png)](docs/images/worktrees-zh-CN.png)

<a id="branches"></a>

- **分支、远程与标签**：支持创建、检出、重命名、删除分支，管理跟踪关系与多个远程，以及 Fetch / Pull / Push 同步；推送前可明确指定本地分支、远程和目标分支，同时支持标签的创建、浏览、检出与删除。

[![推送设置：本地分支、远程与目标分支](docs/images/branch-sync-zh-CN.png)](docs/images/branch-sync-zh-CN.png)

- **贮藏（Stash）**：暂时收起未完成的工作，之后在详情中检查保存的文件（含未跟踪文件）与差异，再按需应用、弹出或删除。

[![查看贮藏内容及应用、弹出等操作](docs/images/stash-zh-CN.png)](docs/images/stash-zh-CN.png)

</details>

<a id="conflicts"></a>

### 冲突处理与三栏合并

合并、拉取、变基或遴选发生文本冲突时，可根据冲突复杂度自由切换 **文件内选边**、**手动直接编辑** 或 **三栏对比合并**。确认冲突消除后即可暂存或「标记为已解决」，并沿用冲突横幅提供的继续、跳过、中止与逐步撤销操作完成流程。

[![直接在冲突文件中选择当前、传入或双方内容](docs/images/conflict-inline-zh-CN.png)](docs/images/conflict-inline-zh-CN.png)

<details>
<summary>展开查看：直接编辑冲突文件与三栏合并编辑器</summary>

- **手动编辑冲突文件**：点击文件上方「编辑」即可直接整合双方逻辑、清理冲突标记并保存结果。

[![直接编辑冲突文件：整合后的代码、取消编辑与保存入口](docs/images/conflict-edit-zh-CN.png)](docs/images/conflict-edit-zh-CN.png)

- **三栏合并**：在双方版本与可编辑结果之间对照、选边或组合修改，工具栏支持自动换行、同步滚动、显示空白字符、折叠未变更行，以及版本比较和撤销 / 重做。

[![三栏合并：双方版本、冲突区域与可编辑结果](docs/images/merge-zh-CN.png)](docs/images/merge-zh-CN.png)

</details>

<a id="search"></a>

### 全文搜索、AI 提交、仓库与子模块

目录树支持按文件名或文件内容全文搜索，可切换大小写、整词和正则表达式。点击匹配项直接定位到代码行，并在内置编辑器中查看、替换与保存，修改实时反映回 Git 工作区。

[![全文搜索与替换：匹配列表及内置代码编辑器](docs/images/search-zh-CN.png)](docs/images/search-zh-CN.png)

<details>
<summary>展开查看：AI 提交消息、仓库分组管理与子模块</summary>

<a id="ai"></a>

- **AI 提交消息**：配置模型接口与模型（支持云端或本地模型）后，可根据代码变更生成提交消息草稿，支持设置输出语言、上下文长度、超时时间、补充指令与忽略文件规则，生成后可继续编辑再提交。

[![AI 提交消息：模型、语言、上下文与补充指令](docs/images/ai-zh-CN.png)](docs/images/ai-zh-CN.png)

<a id="repositories"></a>

- **仓库接入与项目组织**：支持新建、克隆、添加本地仓库以及目录批量扫描导入；项目可设置别名并按分组整理，在多仓库标签页或快速切换窗口中搜索切换（标签空间不足时仍保留当前仓库，切换过程减少界面闪烁）。

[![仓库分组、项目搜索与快速切换](docs/images/repositories-zh-CN.png)](docs/images/repositories-zh-CN.png)

<a id="submodules"></a>

- **子模块管理**：支持递归克隆、添加子模块与按需检出版本；仓库标签与快速切换以「父仓库 / 子模块」清晰标明归属，子模块差异会区分父仓库记录、暂存区和实际检出版本，标明指针前进、回退或分叉并可复制各版本 SHA。

[![子模块差异：版本指针变化与新增提交](docs/images/submodules-zh-CN.png)](docs/images/submodules-zh-CN.png)

</details>

<a id="commands"></a>

### 内置终端、SSH / SFTP 与命令流水线

- **仓库内置终端**：在当前仓库直接打开终端执行 Git 或项目命令，支持快捷查找与自定义终端配置；也可通过命令行入口直接打开仓库。
- **SSH 终端与 SFTP 文件管理**：支持从 `~/.ssh/config` 导入主机，断线自动重连并保留已打开的远程文件；提供远程目录浏览、递归搜索、空格快速预览、多文件远程编辑器与**并排对比编辑**，支持跟随 SSH 终端目录及批量传输进度展示。
- **连接与环境设置**：内置 SSH 密钥管理、GitHub OAuth 认证、网络代理（支持代理凭据与头像代理）、外部程序打开配置，Windows 下支持直接接入 **WSL 仓库**。

[![仓库内置终端：查看提交日志和工作区状态](docs/images/terminal-zh-CN.png)](docs/images/terminal-zh-CN.png)

<details>
<summary>展开查看：自定义命令流水线与任务中心</summary>

按仓库将本地命令、SFTP 文件传输（支持通配符 / 正则筛选与排除规则）和远程命令编排成可复用流水线；内置代码编辑器支持语法高亮与跨仓库复制步骤，任务中心提供运行记录检索、状态与输出查看。

[![自定义命令：按顺序编排检查流水线](docs/images/commands-zh-CN.png)](docs/images/commands-zh-CN.png)

</details>

## 语言、外观与数据隐私

- **多语言与深浅色主题**：支持简体中文、繁體中文、English 和日本語，提供浅色、深色（含「经典」「清晰」两种边框风格）和跟随系统外观。
- **数据与隐私**：所有仓库、项目信息、应用设置与本地日志均存储在你的设备上，不会自动上传；密码、Token 和 API Key 通过操作系统安全能力加密保存。应用会发送匿名每日活跃统计。详情请参阅 [隐私政策](https://enjoygit.com/privacyPolicy.html)。

<details>
<summary>查看深色主题界面</summary>

[![简体中文深色主题：分支提交图与代码差异](docs/images/theme-dark-zh-CN.png)](docs/images/theme-dark-zh-CN.png)

</details>

## dugite-native 与内置 Git 源码

Windows / macOS 的内置 Git 由 [dugite-native](https://github.com/desktop/dugite-native) 提供。当前资源配置使用 `v2.56.1`；[完整 GPL-2.0 许可](docs/licenses/dugite-native-GPL-2.0.txt)、固定版本的上游源码和构建入口见[第三方声明](THIRD_PARTY_NOTICES.md#dugite-native-and-bundled-git)。

以下调用示例展示 Git 路径、环境变量设置与子进程启动；也可直接查看[源码文件](docs/dugite-native-usage.ts)。

<details>
<summary>展开 dugite-native 调用源码</summary>

```ts
/**
 * 本软件内置的 Git 使用了 dugite-native
 * 项目地址：https://github.com/desktop/dugite-native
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

## 致谢

- 提交图（Git Graph）布局和部分 SVG 绘制代码改编自 [VS Code（Code - OSS）的 Source Control History Graph](https://github.com/microsoft/vscode/blob/25c94ab342a6b167d4b97ade0829955d4f7e094e/src/vs/workbench/contrib/scm/browser/scmHistory.ts)，遵循 MIT 许可证。来源版本、版权与完整许可见[第三方声明](THIRD_PARTY_NOTICES.md)。
- Windows / macOS 内置的 Git 使用 [dugite-native](https://github.com/desktop/dugite-native) 提供的发行包。

---

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">版本记录</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">GitHub Issues</a> ·
  <a href="https://enjoygit.com">官网</a> ·
  <a href="https://enjoygit.com/privacyPolicy.html">隐私政策</a> ·
  <a href="mailto:huangcs427@163.com">邮件联系</a>
</p>
