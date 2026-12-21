<p align="center">
  <img src="docs/images/logo.png" width="88" alt="Enjoy Git" />
</p>

<h1 align="center">Enjoy Git</h1>

<p align="center">毎日のGit操作をもっと直感的に。</p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.zh-HK.md">繁體中文</a> · <a href="README.en.md">English</a> · <strong>日本語</strong>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest"><img src="https://img.shields.io/github/v/release/huangcs427/enjoy-git-release?label=latest&color=1767e8" alt="最新リリース" /></a>
  <img src="https://img.shields.io/badge/macOS-13.0%2B-334155" alt="macOS 13.0+" />
  <img src="https://img.shields.io/badge/Windows-x64%20%7C%20arm64-334155" alt="Windows x64 | arm64" />
  <img src="https://img.shields.io/badge/Linux-deb%20%7C%20rpm-334155" alt="Linux deb | rpm" />
  <a href="https://enjoygit.com/ja/"><img src="https://img.shields.io/badge/website-enjoygit.com-1767e8" alt="公式サイト enjoygit.com" /></a>
</p>

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases/latest">GitHub Releases</a> ·
  <a href="https://pan.quark.cn/s/4547c67a0eca">Quark Drive</a> ·
  <a href="https://enjoygit.com/ja/">公式サイト</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">リリースノート</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">不具合を報告</a>
</p>

Enjoy Gitは **macOS、Windows、Linux** 対応のデスクトップGitクライアントです。日本語、英語、中国語（簡体字・繁体字）のインターフェースとライト・ダークテーマに対応しています。コードの差分レビュー、コミットグラフ、Gitワークツリーでの並行開発、複数のコンフリクト解決方法、内蔵ターミナルとSSH / SFTPツールを、ローカルを中心としたひとつのワークスペースにまとめています。

![日本語のライトテーマ：ブランチのコミットグラフ、コミット詳細、コード差分](docs/images/history-ja.png)

## 主な機能

- **差分レビューとコミット** — インライン表示と左右分割表示、行の折り返し、空白文字の無視に対応。ファイル単位・行単位でステージ、ステージ解除、変更の破棄ができ、最近のコミットメッセージの再利用、直前のコミットの修正、コミットとプッシュにも対応します。
- **コミットグラフとコードの追跡** — ブランチ、マージ、タグの関係を表示します。メッセージ、差分、作成者で履歴を検索し、ファイルごとの履歴や行単位のBlameを確認できます。
- **ワークツリーでの並行開発** — ブランチごとに独立した作業ディレクトリと未コミットの変更を保持できます。リポジトリメニューから切り替えられ、作成時には必要に応じてGitの無視対象のファイル・ディレクトリを共有できます。
- **柔軟なコンフリクト解決** — ファイル内で変更ごとに採用する側を選択するか、直接編集するか、3ウェイマージを使用できます。自動折り返し、スクロールの同期、手順ごとの取り消しに対応します。
- **内蔵ターミナルとSSH / SFTP** — リポジトリ内でのコマンド実行、SSH接続の自動再接続と `~/.ssh/config` からのインポート、SFTPでのリモートファイル閲覧・左右分割比較・編集、カスタムコマンドの実行フローに対応します。
- **ローカルを中心とした設計と認証情報の暗号化** — リポジトリ、設定、ログは端末内に保存されます。パスワード、トークン、APIキーはOSのセキュアストレージで暗号化されます。AIコミットメッセージ生成は任意の機能で、ローカルモデルにも対応しています。

## ダウンロードとインストール

[GitHub Releases](https://github.com/huangcs427/enjoy-git-release/releases/latest) または [Quark Drive](https://pan.quark.cn/s/4547c67a0eca) から、ご利用のOSとプロセッサーのアーキテクチャに対応したインストーラーをダウンロードしてください。

| プラットフォーム | インストーラー | アーキテクチャ | Git |
| --- | --- | --- | --- |
| macOS 13.0（Ventura）以降 | `.dmg` | `arm64`（Appleシリコン）、`x64`（Intel） | 内蔵 |
| Windows | `.exe` | `x64`、`arm64` | 内蔵 |
| Linux | `.deb`、`.rpm` | `x64`、`arm64` | システムのGitが必要 |

> [!NOTE]
> - WindowsとmacOSのインストーラーには `dugite-native`（`v2.56.1`）によるGitが含まれており、インストール後すぐに利用できます。macOS 12（Monterey）では従来のバージョンを引き続き使用でき、新しいバージョンへの自動更新は行われません。
> - メインウィンドウのタイトルバーで更新通知を確認し、ダウンロード後に再起動して適用できます。

## クイックスタート

1. **プロジェクトを開く** — ローカルリポジトリを追加、リモートリポジトリをクローン（サブモジュールの再帰的クローンに対応）、またはディレクトリをスキャンして複数のリポジトリをグループごとに整理します。
2. **レビューしてコミット** — 「ローカルの変更」で差分を確認し、ファイルまたは選択した行をステージします。コミットメッセージを入力または再利用してコミットします。
3. **同期と並行作業** — 設定したリモートに対してフェッチ、プル、プッシュを行います。複数のブランチで並行作業する場合はワークツリーを作成・切り替えます。

## 機能ガイド

日々の開発ワークフローに沿って主な機能を紹介します。詳細な画面例は各項目を展開してご覧ください。画像をクリックすると原寸大で表示されます。

| ワークフロー | 機能 |
| --- | --- |
| [作業ツリー、差分レビュー、コミット](#changes) | ファイルの区分表示、差分の折り返し、行単位のステージ・破棄、メッセージ履歴、コミットの修正 |
| [コミット履歴、チェリーピック、コードの追跡](#history) | コミットグラフ、履歴検索、[チェリーピックと履歴編集](#cherry-pick)、[ファイル履歴](#file-history)、Blame |
| [ワークツリー、ブランチ、スタッシュ](#worktrees) | ワークツリーの作成・切り替え、[ブランチ・リモート・タグ](#branches)、スタッシュの確認・適用 |
| [コンフリクト解決と3ウェイマージ](#conflicts) | ファイル内での変更選択、直接編集、3ウェイマージ、操作の取り消し・続行 |
| [全文検索、AI、リポジトリ、サブモジュール](#search) | 正規表現によるコード検索と内蔵エディター、[AIコミットメッセージ](#ai)、[リポジトリのグループ管理](#repositories)、[サブモジュール](#submodules) |
| [ターミナル、SSH / SFTP、実行フロー](#commands) | 内蔵ターミナル、SSHの自動再接続、SFTPリモート差分・編集、カスタム実行フロー、接続設定 |

<a id="changes"></a>

### 作業ツリー、差分レビュー、コミット

ステージ済みのファイルと未ステージのファイルを分けて表示し、リスト表示とツリー表示を切り替えられます。差分はインライン表示と左右分割表示に対応しており、構文ハイライト、**自動折り返し**、空白文字の無視、コンテキストの展開、画像・SVGのプレビューも利用できます。

[![作業ツリー：ステージ済みファイル、左右分割差分、コミット入力欄](docs/images/workspace-ja.png)](docs/images/workspace-ja.png)

<details>
<summary>行単位のステージングと最近のコミットメッセージを表示</summary>

- **行単位のステージングと破棄** — 差分で必要なコード行を選択し、コンテキストメニューの「選択した行をステージ」を使用します。選択行のステージ解除や、未ステージの変更の破棄もでき、目的の異なる変更を独立したコミットに整理できます。

[![選択したコード行と行単位のステージングメニュー](docs/images/line-staging-ja.png)](docs/images/line-staging-ja.png)

- **コミットメッセージ履歴と修正** — 件名と本文を分けて入力するほか、最近のメッセージを履歴から選択して編集できます。直前のコミットの修正、コミットフックのスキップ、コミットとプッシュ、作成者の名前・メールアドレスの変更にも対応しています。

[![コミットの件名と本文、最近のメッセージの履歴](docs/images/commit-message-ja.png)](docs/images/commit-message-ja.png)

</details>

<a id="history"></a>

### コミット履歴、チェリーピック、コードの追跡

コミットグラフにはコミット、分岐、マージ、タグ、ローカル・リモートブランチの位置が表示されます。コミットを選択すると作成者、日時、SHA、変更ファイル、差分を確認でき、ファイルツリーでそのバージョンのディレクトリも閲覧できます。メッセージ、差分内容、作成者で履歴を検索し、`Enter` / `Shift + Enter` で検索結果を移動できます。

[![コミット履歴の検索とコミットグラフ上の検索結果の移動](docs/images/history-search-ja.png)](docs/images/history-search-ja.png)

<details>
<summary>チェリーピック、履歴編集、ファイル履歴、Blameを表示</summary>

<a id="cherry-pick"></a>

- **チェリーピックと履歴編集** — macOSでは `Cmd` + クリック、WindowsとLinuxでは `Ctrl` + クリックで複数選択、`Shift` + クリックで範囲選択ができます。「チェリーピック」から取り込み先のブランチを指定すると、コミットが古い順に適用されます。対象ブランチが別のワークツリーでチェックアウト済みの場合は、そのワークツリーへの切り替えが案内されます。コンテキストメニューではリバート、直前のコミットの取り消し、スカッシュ、メッセージ編集、順序変更、削除ができ、ブランチメニューからマージ・リベースも行えます。

[![複数のコミットを選択してチェリーピック先のブランチを選ぶ画面](docs/images/cherry-pick-ja.png)](docs/images/cherry-pick-ja.png)

<a id="file-history"></a>

- **ファイル履歴** — ファイルのコンテキストメニューから履歴を開くと、専用ウィンドウでコミットと差分を確認できます。ブランチやキーワードで絞り込むこともできます。

[![専用ウィンドウで表示するファイル別のコミット履歴と差分](docs/images/file-history-ja.png)](docs/images/file-history-ja.png)

- **行単位のBlame** — 各行を最後に変更したコミット、作成者、日時を確認できます。Blame情報をクリックすると該当するコード行がハイライトされ、ファイルのコミット一覧と照合できます。

[![Blameのコミット、作成者、ハイライトされたコード行](docs/images/blame-ja.png)](docs/images/blame-ja.png)

</details>

<a id="worktrees"></a>

### ワークツリー、ブランチ、スタッシュ

Gitワークツリーを使うと、同じリポジトリの異なるブランチにそれぞれ独立した作業ディレクトリを用意できます。未コミットの変更を保持したまま、バグ修正や新機能のためのワークツリーを作成・切り替えられます。

[![ワークツリー一覧と現在選択されているワークツリー](docs/images/worktree-switch-ja.png)](docs/images/worktree-switch-ja.png)

<details>
<summary>ワークツリーの作成、ブランチとリモートの同期、スタッシュ管理を表示</summary>

- **ワークツリーの作成** — リポジトリメニューから「ワークツリーを追加」を開き、ディレクトリと既存のブランチ、または新規ブランチを指定します。必要に応じてGitの無視対象のファイル・ディレクトリを共有し、作成後はそのワークツリーに切り替わります。

[![ワークツリー作成時のディレクトリ、ブランチ、無視対象の共有設定](docs/images/worktrees-ja.png)](docs/images/worktrees-ja.png)

<a id="branches"></a>

- **ブランチ・リモート・タグ** — ブランチの作成、チェックアウト、名前変更、削除ができます。追跡ブランチと複数のリモートを管理し、対象のローカルブランチ、リモート、同期先を指定してフェッチ・プル・プッシュを実行できます。タグの作成、閲覧、チェックアウト、削除にも対応しています。

[![プッシュ設定：ローカルブランチ、リモート、プッシュ先](docs/images/branch-sync-ja.png)](docs/images/branch-sync-ja.png)

- **スタッシュ管理** — 作業途中の変更を一時退避し、未追跡ファイルを含む保存済みファイルや差分を後から確認できます。必要に応じて適用、適用して削除、削除を選択できます。

[![スタッシュ内の変更と適用・適用して削除の操作](docs/images/stash-ja.png)](docs/images/stash-ja.png)

</details>

<a id="conflicts"></a>

### ファイル内のコンフリクト解決と3ウェイマージ

マージ、プル、リベース、チェリーピックでテキストのコンフリクトが発生した場合は、**ファイル内の変更選択**、**ファイルの直接編集**、または **3ウェイマージ** を使用できます。解決後はファイルをステージするか「解決済みとしてマーク」を選択し、コンフリクトの操作欄から続行、スキップ、中止、手順の取り消しを行えます。

[![ファイル内で現在側、取り込み側、両方の変更を採用して解決する画面](docs/images/conflict-inline-ja.png)](docs/images/conflict-inline-ja.png)

<details>
<summary>コンフリクトファイルの直接編集と3ウェイマージを表示</summary>

- **コンフリクトファイルの直接編集** — ファイル上部の「編集」をクリックし、両方の変更を手動で統合してコンフリクトマーカーを取り除き、結果を保存します。

[![コンフリクトファイルの直接編集と編集のキャンセル](docs/images/conflict-edit-ja.png)](docs/images/conflict-edit-ja.png)

- **3ウェイマージ** — 両側のバージョンと編集可能なマージ結果を比較できます。行の折り返し、スクロールの同期、空白文字の表示、未変更行の折りたたみ、バージョンの比較、元に戻す・やり直す操作が利用できます。

[![3ウェイマージ：両側のバージョン、コンフリクト箇所、編集可能な結果](docs/images/merge-ja.png)](docs/images/merge-ja.png)

</details>

<a id="search"></a>

### 全文検索、AIコミットメッセージ、リポジトリ、サブモジュール

ファイルツリーからファイル名や内容を検索できます。大文字・小文字の区別、単語単位、正規表現に対応しています。検索結果の行へ移動し、内蔵エディターで内容の閲覧、置換、保存ができ、Gitの作業ツリーに直接変更が反映されます。

[![全文検索と置換の結果、内蔵コードエディター](docs/images/search-ja.png)](docs/images/search-ja.png)

<details>
<summary>AIコミットメッセージ、リポジトリのグループ管理、サブモジュールを表示</summary>

<a id="ai"></a>

- **AIコミットメッセージ生成** — クラウドまたはローカルのモデルサービスに接続して、コードの変更内容からコミットメッセージを生成します。出力言語、コンテキスト上限、タイムアウト、追加指示、除外するファイルパターンを設定し、生成結果を確認・編集してからコミットできます。

[![AIメッセージ生成設定：モデル、言語、コンテキスト、追加指示](docs/images/ai-ja.png)](docs/images/ai-ja.png)

<a id="repositories"></a>

- **リポジトリとプロジェクトの整理** — リポジトリの作成、クローン、追加、ディレクトリのスキャンによる一括インポートに対応します。エイリアスとグループで整理し、タブや検索を使用してアクティブなリポジトリを確認しながら切り替えられます。

[![リポジトリのグループ、プロジェクト検索、切り替え](docs/images/repositories-ja.png)](docs/images/repositories-ja.png)

<a id="submodules"></a>

- **サブモジュール** — 再帰的なクローン、サブモジュールの追加、チェックアウトに対応します。タブと切り替え検索では `親リポジトリ / サブモジュール` で所属を表示。サブモジュールの差分では親の参照先、ステージングエリアの参照先、チェックアウト中のコミットを区別して表示し、進み・遅れ・分岐を確認したり、SHAをコピーしたりできます。

[![サブモジュールの差分：参照コミットの変更と新しいコミット](docs/images/submodules-ja.png)](docs/images/submodules-ja.png)

</details>

<a id="commands"></a>

### 内蔵ターミナル、SSH / SFTP、コマンド実行フロー

- **リポジトリのターミナル** — 現在のリポジトリでGitやプロジェクトのコマンドを実行できます。ターミナル出力の検索、システム・カスタムターミナルとの連携、コマンドラインからの起動にも対応しています。
- **SSHターミナルとSFTPファイル管理** — `~/.ssh/config` からのホストのインポート、切断時の自動再接続、開いていたリモートファイルの保持に対応します。リモートディレクトリの閲覧、再帰検索、Spaceキーでのプレビュー、複数ファイルの編集、**2つのリモートファイルの左右分割比較**、ターミナルのディレクトリへの自動追従、一括転送の進捗表示を利用できます。
- **接続と実行環境** — SSH鍵、GitHub OAuth、ネットワークプロキシ、外部ツールを管理できます。Windowsでは **WSLリポジトリ** にも対応しています。

[![コミットログと作業ツリーの状態が表示された内蔵ターミナル](docs/images/terminal-ja.png)](docs/images/terminal-ja.png)

<details>
<summary>カスタムコマンドの実行フローとコマンド履歴を表示</summary>

ローカルコマンド、SFTPアップロード（ワイルドカード・正規表現による含める項目と除外する項目の指定）、リモートコマンドを組み合わせたリポジトリ単位の実行フローを構成できます。構文ハイライト付きのコマンドエディター、リポジトリ間での手順のコピー、検索可能なコマンド履歴と出力の表示に対応しています。

[![複数の確認手順からなるカスタムコマンドの実行フロー](docs/images/commands-ja.png)](docs/images/commands-ja.png)

</details>

## 言語、外観、プライバシー

- **言語とテーマ** — 日本語、英語、中国語（簡体字・繁体字）に対応しています。ライト、ダーク（クラシック・くっきりの2種類の境界線）、システムに従うテーマを選択できます。
- **データとプライバシー** — リポジトリのファイル、プロジェクト情報、設定、ログは端末内に保存され、自動的に当方のサーバーへ送信されません。パスワード、トークン、APIキーはOSのセキュアストレージを使用して暗号化されます。基本的な利用状況を把握するため、アプリは匿名の日次利用統計を送信します。詳しくは [プライバシーポリシー](https://enjoygit.com/ja/privacyPolicy.html) をご覧ください。

<details>
<summary>ダークテーマを表示</summary>

[![日本語のダークテーマ：コミットグラフとコード差分](docs/images/theme-dark-ja.png)](docs/images/theme-dark-ja.png)

</details>

## dugite-nativeと内蔵Gitのソースコード

WindowsとmacOSに内蔵するGitには [dugite-native](https://github.com/desktop/dugite-native) を使用しています。現在のリソース構成では `v2.56.1` を指定しています。使用しているソースとビルド手順については [第三者ソフトウェアに関する情報](THIRD_PARTY_NOTICES.md#dugite-native-and-bundled-git) および [GPL-2.0ライセンス全文](docs/licenses/dugite-native-GPL-2.0.txt) をご覧ください。

以下はGitのパス、環境変数、プロセスの起動を含む呼び出し例です。[ソースファイル](docs/dugite-native-usage.ts) からも確認できます。

<details>
<summary>dugite-nativeの呼び出し例を表示</summary>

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

## 謝辞

- Git GraphのレイアウトとSVGレンダリングの一部は、MITライセンスで公開されている [VS Code（Code - OSS）のソース管理履歴グラフ](https://github.com/microsoft/vscode/blob/25c94ab342a6b167d4b97ade0829955d4f7e094e/src/vs/workbench/contrib/scm/browser/scmHistory.ts) をベースにしています。使用しているソースのリビジョン、著作権情報、ライセンス全文は [第三者ソフトウェアに関する情報](THIRD_PARTY_NOTICES.md) をご覧ください。
- WindowsとmacOSに内蔵するGitは [dugite-native](https://github.com/desktop/dugite-native) が提供するものです。

---

<p align="center">
  <a href="https://github.com/huangcs427/enjoy-git-release/releases">リリースノート</a> ·
  <a href="https://github.com/huangcs427/enjoy-git-release/issues">GitHub Issues</a> ·
  <a href="https://enjoygit.com/ja/">公式サイト</a> ·
  <a href="https://enjoygit.com/ja/privacyPolicy.html">プライバシーポリシー</a> ·
  <a href="mailto:huangcs427@163.com">メール</a>
</p>
