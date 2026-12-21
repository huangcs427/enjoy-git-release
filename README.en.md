<p align="center">
  <img src="docs/images/logo.png" width="88" alt="Enjoy Git" />
</p>

<h1 align="center">Enjoy Git</h1>

<p align="center">A clearer view of your everyday Git workflow.</p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.zh-HK.md">繁體中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest"><img src="https://img.shields.io/github/v/release/huangcs427/enjoy-git-release?label=latest&color=1767e8" alt="Latest release" /></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B-334155" alt="macOS 13.0+" />
  <img src="https://img.shields.io/badge/Windows-x64%20%7C%20arm64-334155" alt="Windows x64 | arm64" />
  <img src="https://img.shields.io/badge/Linux-deb%20%7C%20rpm-334155" alt="Linux deb | rpm" />
  <a href="https://enjoygit.com"><img src="https://img.shields.io/badge/website-enjoygit.com-1767e8" alt="Website enjoygit.com" /></a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest">GitHub Releases</a> ·
  <a href="https://pan.quark.cn/s/4547c67a0eca">Quark Drive</a> ·
  <a href="https://enjoygit.com">Website</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">Release notes</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">Report an issue</a>
</p>

Enjoy Git is a desktop Git client for **macOS, Windows, and Linux** with Simplified Chinese, Traditional Chinese, English, and Japanese interfaces plus light and dark themes. It brings diff review, commit graphs, Git worktrees, multi-mode conflict resolution, and integrated terminal / SSH / SFTP tooling together in a local-first workspace.

![English light theme: branch graph, commit details, and code changes](docs/images/history-en.png)

## Highlights

- **Precise review & commits**: Unified and side-by-side diffs with word wrap and whitespace toggles; stage, unstage, or discard individual lines; reuse recent commit messages, amend, and commit with push.
- **Commit graph & code tracing**: Explore branches, merges, and tags in context; search by commit message, diff content, or author; inspect per-file history windows and line-by-line Blame attribution.
- **Parallel work with worktrees**: Keep uncommitted work on separate branches in dedicated directories, switch from the repository menu, and optionally share Git-ignored directories and files on creation.
- **Flexible conflict resolution**: Resolve blocks inline, edit the file directly, or compare both sides in a three-way merge editor with word wrap, synchronized scrolling, and step-by-step undo.
- **Integrated terminal, SSH & SFTP**: Run commands in the repository terminal, connect over SSH with auto-reconnect and `~/.ssh/config` import, browse and compare remote SFTP files side by side, and compose custom command pipelines.
- **Local-first & encrypted credentials**: Repositories, settings, and logs stay on your device; passwords, tokens, and API keys are encrypted using OS security storage, and AI commit messages are optional with local model support.

## Download & install

Download the installer for your operating system and processor architecture from [GitHub Releases](https://github.com/huangcs427/enjoy-git-release/releases/latest) or [Quark Drive](https://pan.quark.cn/s/4547c67a0eca):

| Platform | Installer | Architectures | Git requirement |
| --- | --- | --- | --- |
| macOS 13.0 (Ventura) or later | `.dmg` | `arm64` (Apple Silicon), `x64` (Intel) | Bundled Git |
| Windows | `.exe` | `x64`, `arm64` | Bundled Git |
| Linux | `.deb`, `.rpm` | `x64`, `arm64` | System Git required |

> [!NOTE]
> - Windows and macOS installers bundle Git via `dugite-native` (`v2.56.1`) and work out of the box; macOS 12 (Monterey) stays on existing releases without auto-upgrading to newer builds.
> - In-app updates are integrated into the main window title bar so you can download and restart to apply new releases.

## Getting started

1. **Open a project**: Add a local repository, clone a remote (with recursive submodule support), or scan a directory to import and group projects.
2. **Review & commit**: Inspect changes in Local Changes, stage files or selected lines, then write or reuse a commit message to commit.
3. **Sync & work in parallel**: Fetch, pull, and push with configured remotes, or create and switch worktrees to work across multiple branches at once.

## Feature tour

Organized by everyday workflow: primary views are shown directly, with additional screenshots expandable below (click any image to view at full size).

| Workflow | Included features |
| --- | --- |
| [Working directory, diffs & precise commits](#changes) | File sections, diff word wrap, line staging & discard, message history, Amend |
| [Commit history, cherry-pick & tracing](#history) | Branch graph, history search, [cherry-pick & history editing](#cherry-pick), [file history](#file-history), Blame |
| [Worktrees, branches & stashes](#worktrees) | Worktree creation & switching, [branches, remotes & tags](#branches), stash inspection & apply |
| [Conflict resolution & three-way merge](#conflicts) | Inline side selection, direct editing, three-way merge, undo & continue actions |
| [Search, AI, repositories & submodules](#search) | Regex code search & built-in editor, [AI commit messages](#ai), [repository groups](#repositories), [submodules](#submodules) |
| [Terminal, SSH / SFTP & pipelines](#commands) | Integrated terminal, SSH auto-reconnect, SFTP remote diff editing, custom pipelines, connection settings |

<a id="changes"></a>

### Working directory, diffs & precise commits

Staged and unstaged files appear in separate sections with list and tree layouts. Review changes in unified or side-by-side diffs with syntax highlighting, **word wrap**, whitespace options, expandable context, and image/SVG previews.

[![Working directory: staged files, side-by-side diffs, and the commit form](docs/images/workspace-en.png)](docs/images/workspace-en.png)

<details>
<summary>Expand: line staging and recent commit message history</summary>

- **Line staging & discard**: Select lines in a diff and choose **Stage Selected Changes** from the context menu, or unstage and discard unstaged lines individually to keep unrelated edits in separate commits.

[![Selected code lines and the line staging context menu](docs/images/line-staging-en.png)](docs/images/line-staging-en.png)

- **Commit message history & amend**: Write a subject and body or reuse a recent message from history and refine it. Supports Amend, bypassing commit hooks, committing with a push, and editing your commit name and email.

[![The commit title, description, and recent message history](docs/images/commit-message-en.png)](docs/images/commit-message-en.png)

</details>

<a id="history"></a>

### Commit history, cherry-pick & code tracing

The branch graph displays commits, forks, merges, tags, and local/remote branch positions. Select any commit to inspect its author, date, SHA, changed files, and diffs, or browse that revision in a file tree. Search history by commit message, diff content, or author and move between matches with `Enter` / `Shift + Enter`.

[![Searching commit history and navigating matches in the graph](docs/images/history-search-en.png)](docs/images/history-search-en.png)

<details>
<summary>Expand: cherry-pick & history editing, file history, and line-by-line Blame</summary>

<a id="cherry-pick"></a>

- **Cherry-pick & history editing**: Use `Cmd`-click (macOS) / `Ctrl`-click (Windows, Linux) for multi-selection or `Shift`-click for a range, then open **Cherry-pick** and pick a destination branch. Commits apply oldest first; if the target branch is checked out in another worktree, you are prompted to switch there. The context menu also supports Revert, undoing the latest commit, Squash, message editing, reordering, and deletion; branch menus include merge and rebase.

[![Selecting two commits and choosing a cherry-pick destination](docs/images/cherry-pick-en.png)](docs/images/cherry-pick-en.png)

<a id="file-history"></a>

- **File history**: Choose **History** from a file's context menu to inspect its commits and diffs in a dedicated window with branch and keyword filters.

[![Per-file commit history and diffs in a separate window](docs/images/file-history-en.png)](docs/images/file-history-en.png)

- **Line-by-line Blame**: See the commit, author, and date that last changed each line. Click an attribution to highlight its lines and cross-check the file's commit list.

[![Blame: commit attribution, authors, and highlighted code lines](docs/images/blame-en.png)](docs/images/blame-en.png)

</details>

<a id="worktrees"></a>

### Worktree switching, branches & stashes

Git worktrees give different branches of the same repository their own working directories. Keep uncommitted changes for one task intact while switching or creating a worktree for a fix or feature.

[![After switching to a feature worktree: all worktrees and the current selection](docs/images/worktree-switch-en.png)](docs/images/worktree-switch-en.png)

<details>
<summary>Expand: creating worktrees, branch & remote sync, and stash management</summary>

- **Create a worktree**: Open **Add Worktree** from the repository menu, pick a directory and branch (or create a new branch), and optionally reuse Git-ignored directories and files. Enjoy Git switches to the new worktree once created.

[![Creating a worktree: directory, branch, and ignored path sharing](docs/images/worktrees-en.png)](docs/images/worktrees-en.png)

<a id="branches"></a>

- **Branches, remotes & tags**: Create, check out, rename, and delete branches; manage upstream tracking and multiple remotes; sync with Fetch / Pull / Push (with explicit local branch, remote, and destination selection); and create, browse, check out, or delete tags.

[![Push settings: local branch, remote, and destination](docs/images/branch-sync-en.png)](docs/images/branch-sync-en.png)

- **Stash management**: Set unfinished changes aside, inspect stashed files (including untracked paths) and diffs later, then Apply, Pop, or Delete as needed.

[![Inspecting stashed changes and the Apply and Pop actions](docs/images/stash-en.png)](docs/images/stash-en.png)

</details>

<a id="conflicts"></a>

### In-file conflict resolution & three-way merge

When a merge, pull, rebase, or cherry-pick introduces text conflicts, choose between **inline block actions**, **direct manual editing**, or the **three-way merge editor**. Once resolved, stage the file or use **Mark as Resolved**, and continue, skip, abort, or step-undo from the conflict banner.

[![Resolving conflicts in the file with current, incoming, and keep-both actions](docs/images/conflict-inline-en.png)](docs/images/conflict-inline-en.png)

<details>
<summary>Expand: direct conflict editing and three-way merge editor</summary>

- **Edit conflict files directly**: Click **Edit** above the file to combine logic manually, clean up conflict markers, and save the result.

[![Editing the conflict file directly: combined code, Cancel Edit, and Save](docs/images/conflict-edit-en.png)](docs/images/conflict-edit-en.png)

- **Three-way merge**: Compare both versions alongside an editable result with word wrap, synchronized scrolling, whitespace visibility, unchanged-line folding, version comparison, and undo/redo.

[![Three-way merge: both versions, conflict regions, and an editable result](docs/images/merge-en.png)](docs/images/merge-en.png)

</details>

<a id="search"></a>

### Full-text search, AI commits, repositories & submodules

Search file names or file contents from the directory tree with case, whole-word, and regular expression options. Jump directly to matching lines, then view, replace, and save changes in the built-in editor so edits flow straight back into your Git working directory.

[![Full-text search and replace with results and the code editor](docs/images/search-en.png)](docs/images/search-en.png)

<details>
<summary>Expand: AI commit messages, repository groups, and submodules</summary>

<a id="ai"></a>

- **AI commit messages**: Connect a cloud or local model endpoint to draft commit messages from code changes. Configure output language, context length, timeout, extra instructions, and ignored file patterns, then review and edit before committing.

[![AI commit settings: model, language, context, and instructions](docs/images/ai-en.png)](docs/images/ai-en.png)

<a id="repositories"></a>

- **Repositories & project organization**: Create, clone, add, or scan directories to import repositories. Assign aliases and groups, and switch smoothly via tabs or the quick switcher without losing sight of the active repository.

[![Repository groups, project search, and quick switching](docs/images/repositories-en.png)](docs/images/repositories-en.png)

<a id="submodules"></a>

- **Submodules**: Clone recursively, add submodules, and check out revisions. Tabs and the quick switcher label ownership as `parent / submodule`, while submodule diffs distinguish parent pointer, index, and checked-out commits—showing ahead, behind, or diverged status with one-click SHA copying.

[![Submodule diff: revision pointer changes and new commits](docs/images/submodules-en.png)](docs/images/submodules-en.png)

</details>

<a id="commands"></a>

### Integrated terminal, SSH / SFTP & command pipelines

- **Repository terminal**: Open an integrated terminal in the current repository for Git and project commands, with search and system/custom terminal integration plus a command-line launcher.
- **SSH terminal & SFTP file management**: Import hosts from `~/.ssh/config` and auto-reconnect on drops while preserving open remote files; browse remote directories, search recursively, quick-preview with Space, edit multiple remote files, and **compare two remote files side by side** with optional terminal directory following and batch transfer progress.
- **Connections & environment**: Manage SSH keys, GitHub OAuth, network proxies, external tools, and **WSL repositories** on Windows.

[![The integrated repository terminal showing commit logs and working directory status](docs/images/terminal-en.png)](docs/images/terminal-en.png)

<details>
<summary>Expand: custom command pipelines and the task center</summary>

Compose repository-scoped pipelines combining local commands, SFTP uploads (with wildcard/regex include and exclude filters), and remote commands. Includes a syntax-highlighted command editor, cross-repository step copying, and a searchable task center for run history and output.

[![Custom commands: composing a sequence of review checks](docs/images/commands-en.png)](docs/images/commands-en.png)

</details>

## Language, appearance & privacy

- **Languages & themes**: Available in Simplified Chinese, Traditional Chinese, English, and Japanese, with light, dark (supporting Classic and Clear border styles), and system themes.
- **Data & privacy**: Repository files, project metadata, settings, and logs stay on your device and are not automatically uploaded. Passwords, tokens, and API keys are encrypted via OS security storage. The app sends anonymous daily active statistics. See the [Privacy Policy](https://enjoygit.com/privacyPolicy.html) for details.

<details>
<summary>View the dark theme</summary>

[![English dark theme: branch graph and code changes](docs/images/theme-dark-en.png)](docs/images/theme-dark-en.png)

</details>

## dugite-native & bundled Git source

Git bundled with Windows and macOS is provided by [dugite-native](https://github.com/desktop/dugite-native). The current resource configuration pins `v2.56.1`. See [Third-Party Notices](THIRD_PARTY_NOTICES.md#dugite-native-and-bundled-git) for the pinned upstream source and build instructions, and the [full GPL-2.0 license](docs/licenses/dugite-native-GPL-2.0.txt).

The invocation example below covers Git paths, environment variables, and process spawning. It is also available as a [source file](docs/dugite-native-usage.ts).

<details>
<summary>Show the dugite-native invocation source</summary>

```ts
/**
 * Bundled Git uses dugite-native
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

## Acknowledgements

- Portions of the Git Graph layout and SVG rendering are adapted from [VS Code (Code - OSS)'s Source Control History Graph](https://github.com/microsoft/vscode/blob/25c94ab342a6b167d4b97ade0829955d4f7e094e/src/vs/workbench/contrib/scm/browser/scmHistory.ts), licensed under MIT. See [Third-Party Notices](THIRD_PARTY_NOTICES.md) for the source revision, copyright, and full license.
- Git bundled with Windows and macOS is provided by [dugite-native](https://github.com/desktop/dugite-native).

---

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">Release notes</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">GitHub Issues</a> ·
  <a href="https://enjoygit.com">Website</a> ·
  <a href="https://enjoygit.com/privacyPolicy.html">Privacy policy</a> ·
  <a href="mailto:huangcs427@163.com">Email</a>
</p>
