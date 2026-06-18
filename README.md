# OpenCode Guide

OpenCode を Claude Code ユーザーの視点から理解し、導入し、日常の開発ワークフローに組み込むための日本語ガイドです。

この文書は、Claude Code をすでに使っている開発者が OpenCode に触れるときに最初に知りたいこと、つまり「これは何者なのか」「Claude Code のあの操作は OpenCode では何に対応するのか」「初期化、セッション再開、非対話実行、MCP、カスタムコマンド、権限、共有、GitHub 連携はどう考えればよいのか」を、できるだけ省略せずに説明することを目的にしています。

OpenCode は単なる Claude Code 互換ツールではありません。Claude Code が Anthropic の Claude を中心に設計された公式のエージェント型 CLI であるのに対し、OpenCode は「任意のモデルプロバイダを接続できる、オープンソースの AI coding agent」として設計されています。したがって、表面的には `opencode` と `claude` のコマンド対応を覚えれば使い始められますが、実際に運用するなら、モデル選択、設定ファイル、エージェント設計、権限設計、共有機能、チーム配布、ライセンス、データの扱いまで含めて理解した方が安全です。

## 目次

- [OpenCode とは何か](#opencode-とは何か)
- [開発元、ライセンス、プロジェクトの性格](#開発元ライセンスプロジェクトの性格)
- [Claude Code ユーザー向けの最短対応表](#claude-code-ユーザー向けの最短対応表)
- [インストール](#インストール)
- [認証とモデルプロバイダ](#認証とモデルプロバイダ)
- [プロジェクト初期化: `/init` と `AGENTS.md`](#プロジェクト初期化-init-と-agentsmd)
- [TUI の基本操作](#tui-の基本操作)
- [セッション再開、一覧、削除、フォーク](#セッション再開一覧削除フォーク)
- [非対話実行とスクリプト利用](#非対話実行とスクリプト利用)
- [Build / Plan / Subagent という考え方](#build--plan--subagent-という考え方)
- [権限と安全性](#権限と安全性)
- [カスタムコマンド](#カスタムコマンド)
- [MCP サーバー](#mcp-サーバー)
- [共有、エクスポート、インポート](#共有エクスポートインポート)
- [GitHub / GitLab 連携](#github--gitlab-連携)
- [設定ファイルとチーム運用](#設定ファイルとチーム運用)
- [Claude Code から移行するときの実践的な考え方](#claude-code-から移行するときの実践的な考え方)
- [制約、注意点、向いている用途](#制約注意点向いている用途)
- [参考リンク](#参考リンク)

## OpenCode とは何か

OpenCode は、ターミナル、IDE、デスクトップアプリから使えるオープンソースの AI coding agent です。公式サイトでは「The open source AI coding agent」と説明されており、ターミナル上でコードを読ませ、変更を依頼し、テストを実行させ、会話を継続しながら開発作業を進めるためのツールとして位置づけられています。

Claude Code を使っている人にとって、OpenCode はかなり近いカテゴリのツールです。どちらも、単なるチャットではなく、ローカルのリポジトリを読んだり、ファイルを編集したり、シェルコマンドを実行したり、MCP のような外部ツールを呼び出したりできます。ユーザーは自然言語で「このテストを直して」「この機能を追加して」「この実装方針をレビューして」と依頼し、エージェントは必要なファイルを探し、変更を作り、検証し、結果を説明します。

ただし、OpenCode の中心的な特徴は、Claude Code の代替というより「モデルとクライアントを分離した、より開いたエージェント実行環境」である点です。Claude Code は Claude と Anthropic のアカウント体系を前提にした完成度の高いプロダクトですが、OpenCode は Claude、GPT、Gemini、GitHub Copilot、ChatGPT Plus/Pro、ローカルモデルを含む複数プロバイダを接続できる方向に設計されています。公式サイトでも、Claude、GPT、Gemini など任意のプロバイダのモデルを接続できること、Models.dev 経由で多数の LLM プロバイダを扱えること、ターミナル、デスクトップ、IDE 拡張で利用できることが説明されています。

この違いは実務上かなり大きいです。Claude Code では「Claude Code の作法を覚える」ことが主題になりますが、OpenCode では「どのモデルを、どのエージェント設定で、どの権限で、どの作業に使うか」を自分で設計する余地が広くなります。Claude Sonnet を使うこともできますし、OpenAI、Google、ローカルモデルを用途ごとに切り替えることもできます。コスト、速度、品質、コンプライアンス、社内ネットワークの制約を考えながら構成したいチームにとって、この開き方は重要です。

## 開発元、ライセンス、プロジェクトの性格

OpenCode の GitHub リポジトリは `anomalyco/opencode` です。以前の参照では `sst/opencode` を見かけることがありますが、現在は GitHub 上で `anomalyco/opencode` にリダイレクトされます。公式サイトのフッターにも Anomaly の表記があり、OpenCode の現在の公式な入口は `https://opencode.ai/` と GitHub の `anomalyco/opencode` です。

ライセンスは MIT License です。GitHub リポジトリにも MIT license と表示され、LICENSE ファイルにも MIT License の文面が置かれています。MIT License は、著作権表示とライセンス表示を維持すれば、利用、複製、変更、配布、サブライセンス、販売を広く許す permissive license です。企業利用や社内改変、フォーク、組み込みの自由度は高い一方で、ソフトウェアは無保証で提供されるため、商用環境で使う場合は自社の検証、セキュリティレビュー、運用ルール整備が必要です。

ここで注意したいのは、「OpenCode が MIT ライセンスである」ことと、「OpenCode 経由で使うモデルや外部サービスが自由に使える」ことは別問題だという点です。たとえば Claude、OpenAI、Gemini、GitHub Copilot、OpenCode Zen、社内 LLM Gateway などを使う場合、それぞれのサービス利用規約、料金、データ保持、学習利用、ログ保持、リージョン、認証方式に従う必要があります。OpenCode のクライアントコードがオープンソースであっても、接続先モデルの契約条件は別に存在します。

OpenCode の性格を一言でまとめるなら、「オープンソースで、モデル非依存に近く、ターミナル中心だが IDE や Web/デスクトップにも広がる、開発者向けのエージェント実行環境」です。Claude Code のようなプロダクトとしての一体感を求める人には設定項目が多く見えるかもしれませんが、逆に自分のチームの開発標準、プロバイダ選定、権限設計に合わせて細かく組みたい人には強い選択肢になります。

## Claude Code ユーザー向けの最短対応表

まず、Claude Code を日常的に使っている人が最初に知りたい対応関係をまとめます。表はあくまで入口です。OpenCode は Claude Code の完全互換 CLI ではないため、同じ意味に見えるコマンドでも、内部の設計や設定ファイルの名前、セッション管理の考え方が違うことがあります。

| やりたいこと | Claude Code | OpenCode | 補足 |
| --- | --- | --- | --- |
| 対話セッションを開始 | `claude` | `opencode` | OpenCode は引数なしで TUI を起動します。 |
| 初回プロンプト付きで開始 | `claude "..."` | `opencode --prompt "..."` または `opencode run "..."` | TUI で始めるなら `--prompt`、非対話で終えるなら `run` が自然です。 |
| プロジェクトを初期化 | TUI 内で `/init` | TUI 内で `/init` | Claude Code は `CLAUDE.md`、OpenCode は `AGENTS.md` を中心にします。 |
| 最新セッションを続行 | `claude -c` / `claude --continue` | `opencode -c` / `opencode --continue` | どちらも「直近の会話を続ける」用途です。 |
| 特定セッションを再開 | `claude -r <session>` / `claude --resume <session>` | `opencode -s <sessionID>` / `opencode --session <sessionID>` | OpenCode では `session list` で ID を確認できます。 |
| セッションを一覧 | `/resume` または CLI の resume picker | `opencode session list` | OpenCode は CLI サブコマンドで一覧できます。 |
| セッションを削除 | `claude project purge` など | `opencode session delete <sessionID>` | OpenCode はセッション単位の削除が明示されています。 |
| 非対話で 1 回だけ実行 | `claude -p "..."` | `opencode run "..."` | 自動化や CI ではこの対応が一番分かりやすいです。 |
| JSON 出力 | `claude -p --output-format json` | `opencode run --format json "..."` | OpenCode の JSON は raw JSON events の形式です。 |
| モデル指定 | `claude --model sonnet` | `opencode -m provider/model` | OpenCode は `anthropic/claude-...` のように provider/model 形式で指定します。 |
| プランモード | `claude --permission-mode plan` または UI 上のモード切替 | TUI で `Tab`、または `--agent plan` | OpenCode では Build と Plan が primary agent として用意されています。 |
| 権限スキップ | `claude --dangerously-skip-permissions` | `opencode run --dangerously-skip-permissions` | OpenCode にも危険な自動承認フラグがあります。常用すべきではありません。 |
| カスタムコマンド | `.claude/commands` や Skills | `.opencode/commands/*.md` または `opencode.json` | OpenCode は markdown frontmatter と config の両方で定義できます。 |
| MCP 追加 | `claude mcp ...` / 設定 | `opencode mcp add` または `opencode.json` の `mcp` | OpenCode は local/remote MCP と OAuth をサポートします。 |
| 会話共有 | Claude 側の共有/Web 機能 | TUI 内で `/share`、解除は `/unshare` | OpenCode の共有リンクは公開リンクなので慎重に扱います。 |
| セッション export/import | Claude 側の transcript 管理 | `opencode export` / `opencode import` | OpenCode は JSON や share URL の import を持ちます。 |
| GitHub 連携 | Claude Code GitHub Actions/PR 連携など | `opencode github install` / `opencode github run` / `opencode pr <number>` | OpenCode は GitHub agent と PR checkout 支援を持ちます。 |
| 更新 | `claude update` | `opencode upgrade` | インストール方法によって更新手段は変わります。 |
| アンインストール | 環境に依存 | `opencode uninstall` | `--keep-config` や `--keep-data` があります。 |

この表の中で、Claude Code ユーザーが最初に押さえるべきものは 4 つです。第一に、`claude` の代わりに `opencode` を実行すると TUI が起動します。第二に、`/init` は OpenCode にもあり、ただし生成される中心ファイルは `AGENTS.md` です。第三に、`claude -c` に相当する再開は `opencode -c` です。第四に、`claude -p` に相当する非対話実行は `opencode run` です。この 4 つが分かれば、まず Claude Code と近い感覚で触り始められます。

## インストール

OpenCode のインストール方法はいくつかあります。公式ドキュメントでは、最も簡単な方法として install script が示されています。

```bash
curl -fsSL https://opencode.ai/install | bash
```

Node.js 系の環境では npm、Bun、pnpm、Yarn からもインストールできます。

```bash
npm install -g opencode-ai
bun install -g opencode-ai
pnpm install -g opencode-ai
yarn global add opencode-ai
```

macOS や Linux では Homebrew も利用できます。公式ドキュメントでは、更新の速さを重視するなら OpenCode の tap を使う方法が推奨されています。

```bash
brew install anomalyco/tap/opencode
```

Windows では Chocolatey、Scoop、npm が選択肢になります。ただし、公式ドキュメントでは Windows で最良の体験を得るには WSL が推奨されています。これは AI coding agent がシェル、ファイルシステム、git、言語ランタイム、パッケージマネージャ、テストコマンドを頻繁に呼び出すためです。Windows ネイティブでも動かせる場面はありますが、プロジェクトが Linux 前提のツールチェーンを持っている場合、WSL の方が摩擦が少ないことが多いです。

インストール後は、次のコマンドで TUI が起動します。

```bash
opencode
```

Claude Code の `claude` と同じように、プロジェクトのルートディレクトリで起動するのが基本です。OpenCode はカレントディレクトリをプロジェクトとして扱い、そこから設定、セッション、ファイル探索、`AGENTS.md` などの文脈を組み立てます。

## 認証とモデルプロバイダ

OpenCode を使うには、モデルプロバイダへの認証が必要です。Claude Code の場合、多くのユーザーは Anthropic アカウント、Claude subscription、または API 利用の流れに沿ってログインします。OpenCode では、利用するプロバイダを選び、そのプロバイダに応じた API key やログイン方式を設定します。

OpenCode の TUI では `/connect` を実行してプロバイダを接続できます。

```text
/connect
```

CLI では `opencode auth login` を使います。

```bash
opencode auth login
```

特定プロバイダにログインしたい場合は、プロバイダを指定できます。

```bash
opencode auth login --provider anthropic
opencode auth login --provider openai
```

認証済みプロバイダの確認は次の通りです。

```bash
opencode auth list
```

ログアウトは次の通りです。

```bash
opencode auth logout
```

OpenCode は Models.dev のプロバイダリストを基盤にしており、モデル名は `provider/model` 形式で扱います。これは Claude Code から来ると少し違和感があるかもしれません。Claude Code では `--model sonnet` のようなエイリアス指定に慣れている人が多いですが、OpenCode では `anthropic/claude-...`、`openai/...`、`google/...` のように、どのプロバイダのどのモデルかを明示する設計です。

利用可能なモデルを確認するには次を使います。

```bash
opencode models
opencode models anthropic
opencode models --refresh
```

この違いは、OpenCode の設計思想を象徴しています。Claude Code では「Claude Code が提供する Claude ベースの体験」を使う感覚が強いのに対し、OpenCode では「エージェント実行環境に、どのモデルを接続するか」を選びます。たとえば、設計レビューは高性能な Claude 系モデル、単純なリネームや軽い説明は安価なモデル、ローカルで閉じたい作業はローカルモデル、といった切り分けがしやすくなります。

## プロジェクト初期化: `/init` と `AGENTS.md`

Claude Code ユーザーにとって最も重要な対応関係のひとつが `/init` です。Claude Code では `/init` を実行すると、プロジェクトを解析して `CLAUDE.md` の雛形を作成または改善します。Claude Code の公式ドキュメントでも、`/init` はコードベースを分析し、ビルドコマンド、テスト手順、プロジェクト規約を含む `CLAUDE.md` を生成すると説明されています。

OpenCode にも `/init` があります。使い方は同じく TUI 内で実行します。

```text
/init
```

ただし、OpenCode が作成する中心ファイルは `AGENTS.md` です。公式ドキュメントでは、`/init` により OpenCode がプロジェクトを分析し、プロジェクトルートに `AGENTS.md` を作成すると説明されています。この `AGENTS.md` は、OpenCode にプロジェクト構造、コーディングパターン、ビルドやテストの方法、注意すべき規約を伝えるためのファイルです。OpenCode 公式は、この `AGENTS.md` を Git に commit することを推奨しています。

ここで重要なのは、`CLAUDE.md` と `AGENTS.md` は役割が似ているが、同じファイルではないという点です。Claude Code は `CLAUDE.md` を読みます。OpenCode は `AGENTS.md` を中心にします。Claude Code の公式ドキュメントにも、Claude Code は `AGENTS.md` ではなく `CLAUDE.md` を読むため、既存の `AGENTS.md` を Claude Code に読ませたい場合は `CLAUDE.md` から `@AGENTS.md` と import する方法が紹介されています。

Claude Code と OpenCode を併用するリポジトリでは、次のどちらかの運用が現実的です。

1. `AGENTS.md` を共通の一次情報にして、`CLAUDE.md` から `@AGENTS.md` で import する。
2. `CLAUDE.md` と `AGENTS.md` を別々に持ち、共通項目は揃えつつ、各ツール固有の注意点だけをそれぞれに書く。

個人的には、最初は `AGENTS.md` を共通の一次情報にする方が管理しやすいです。OpenCode、Codex、その他の coding agent も `AGENTS.md` を読む流れが広がっているため、プロジェクトの一般的な開発ルールは `AGENTS.md` に寄せ、Claude Code 固有のモード指定、Claude Code だけに期待する挙動、Claude Code の hooks や skills に関する注意は `CLAUDE.md` に分けると、重複と矛盾を減らせます。

例として、Claude Code と OpenCode を併用する場合の `CLAUDE.md` は次のようにできます。

```markdown
@AGENTS.md

## Claude Code

- 大きな変更では最初に plan mode を使う。
- 認証、課金、データ削除に関わる変更では、実装前に影響範囲を説明する。
```

この構成なら、OpenCode は `AGENTS.md` を読み、Claude Code は `CLAUDE.md` 経由で同じ `AGENTS.md` を読みます。ツールごとの専用ルールも追加できます。

## TUI の基本操作

OpenCode を引数なしで起動すると TUI が開きます。

```bash
opencode
```

Claude Code のインタラクティブセッションと同じく、ここで自然言語の依頼を入力できます。たとえば、次のように聞けます。

```text
このリポジトリの認証処理がどこで実装されているか説明して
```

特定ファイルを明示したい場合、OpenCode では `@` によるファイル参照が使えます。

```text
@src/server/auth.ts の認証フローを説明して
```

OpenCode の公式ドキュメントでは、`@` キーによるファイルの fuzzy search が紹介されています。Claude Code でもファイル参照やパス指定はよく使いますが、OpenCode でも同様に、対象ファイルを明示するほどエージェントの探索範囲が狭まり、回答や変更の精度が上がります。

OpenCode の TUI で特に重要なのは、`Tab` による agent 切り替えです。OpenCode には built-in primary agent として `build` と `plan` が用意されています。`build` は開発作業用の標準エージェントで、ファイル操作やコマンド実行を含む通常の変更作業に使います。`plan` は読み取りや分析を中心にした制限付きエージェントで、意図しない編集を避けながら方針を考えたいときに使います。

Claude Code の `Shift+Tab` による permission mode 切り替えや `--permission-mode plan` に慣れている人は、OpenCode では「モード」よりも「agent」を切り替えると考えると理解しやすいです。OpenCode の Plan は単なる UI 状態ではなく、権限設定を持つ agent として扱われます。このため、チームで独自の review agent、security agent、docs agent を定義する方向に自然につながります。

## セッション再開、一覧、削除、フォーク

Claude Code では、直近の会話を続けるときに次を使います。

```bash
claude -c
claude --continue
```

OpenCode でも、ほぼ同じ感覚で使えます。

```bash
opencode -c
opencode --continue
```

これは Claude Code ユーザーにとって非常に覚えやすい対応です。`claude -c` を手癖で使っている人は、OpenCode では `opencode -c` と考えれば大丈夫です。

特定のセッションを再開したい場合、Claude Code では `--resume` または `-r` を使います。

```bash
claude -r auth-refactor
claude --resume auth-refactor
```

OpenCode では `--session` または `-s` を使います。

```bash
opencode -s <sessionID>
opencode --session <sessionID>
```

OpenCode でセッション ID を確認するには、次を使います。

```bash
opencode session list
```

件数を絞ることもできます。

```bash
opencode session list --max-count 20
opencode session list --format json
```

不要なセッションを削除するには次を使います。

```bash
opencode session delete <sessionID>
```

また、OpenCode には `--fork` があります。これは `--continue` や `--session` と組み合わせて、既存セッションを元にしつつ新しい分岐として始めるためのものです。

```bash
opencode --session <sessionID> --fork
opencode --continue --fork
```

Claude Code にも `--fork-session` があります。どちらのツールでも、同じ会話履歴を元に別案を試したいとき、元の流れを壊さず検証したいときに有用です。実務では、エージェントが提案した実装方針 A と B を比較したいとき、あるいは「このセッションは設計相談として残し、実装は別セッションで行う」というときに使いやすいです。

## 非対話実行とスクリプト利用

Claude Code の `-p` は、対話 UI を開かず、プロンプトを実行して結果を標準出力に出すためによく使われます。

```bash
claude -p "この差分をレビューして"
```

OpenCode では `run` サブコマンドがこの用途に対応します。

```bash
opencode run "この差分をレビューして"
```

`opencode run` は、CI、ローカルスクリプト、pre-commit 的な補助、簡単な説明生成、変更レビューなどに使いやすい入口です。TUI を開いて会話するほどではないが、エージェントに一回だけ作業させたい場面に向いています。

モデルを指定する場合は次のようにします。

```bash
opencode run --model anthropic/claude-sonnet-4-20250514 "この関数の問題点を説明して"
```

短縮形も使えます。

```bash
opencode run -m anthropic/claude-sonnet-4-20250514 "この関数の問題点を説明して"
```

ファイルを添付する場合は `--file` または `-f` を使います。

```bash
opencode run -f src/server/auth.ts "このファイルの認証処理をレビューして"
```

JSON events として出力したい場合は `--format json` を使います。

```bash
opencode run --format json "依存関係の更新リスクを説明して"
```

既存セッションを続けながら非対話実行したい場合は、`--continue` や `--session` を組み合わせます。

```bash
opencode run -c "さっきの方針でテストも追加して"
opencode run -s <sessionID> "この続きで実装して"
```

OpenCode の `run` には `--attach` もあります。これは、あらかじめ `opencode serve` で起動している headless server に接続して実行するための機能です。MCP サーバーの cold boot や初期化コストを避けたい場合、長時間動くローカル backend に `run` を接続する設計ができます。

```bash
opencode serve
opencode run --attach http://localhost:4096 "このプロジェクトのテスト構成を説明して"
```

Claude Code の `-p` を shell script に組み込んでいる人は、まず `opencode run` に置き換えるところから始めると移行しやすいです。ただし、出力形式、終了コード、権限プロンプト、モデル指定、カレントディレクトリの扱いは完全同一ではないため、CI に組み込む前には必ず小さなリポジトリで検証してください。

## Build / Plan / Subagent という考え方

OpenCode の agent システムは、Claude Code ユーザーが必ず理解しておきたい部分です。OpenCode には primary agent と subagent があります。

Primary agent は、ユーザーが直接会話する主エージェントです。built-in では `build` と `plan` があります。`build` は標準の開発作業用で、ファイル編集やコマンド実行を含む通常の作業を行います。`plan` は制限付きで、計画、調査、レビュー、影響範囲の把握に向いています。

Subagent は、主エージェントから呼び出される専門エージェントです。OpenCode には built-in subagent として `general`、`explore`、`scout` があります。`general` は複雑な調査や複数ステップの作業に使う汎用 subagent、`explore` は read-only のコードベース探索用、`scout` は外部ドキュメントや依存関係調査向けです。

Claude Code にも subagent、agent view、background sessions、worktree isolation などの高度な並列作業機能があります。OpenCode の agent システムは、そこに近い発想を持ちながら、設定ファイル上で agent を作ることをかなり前面に出しています。たとえば、レビュー専用 agent を `.opencode/agents/review.md` として定義できます。

```markdown
---
description: Reviews code for maintainability, security, and test coverage
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
permission:
  edit: deny
  bash: deny
---

You are a code review agent. Focus on correctness, security, maintainability,
and missing tests. Do not modify files.
```

この agent は、`@review` のように mention して呼び出せます。チームで「レビューは必ず編集不可の agent にやらせる」「セキュリティレビューは温度低めの専用 agent にやらせる」「ドキュメント更新は docs agent に任せる」といった運用を作ることができます。

OpenCode の agent 設計をうまく使うコツは、能力ではなく責務で分けることです。高性能モデルを使う agent、安いモデルを使う agent、編集できる agent、編集できない agent、外部検索できる agent、MCP に触れる agent を、作業の種類に合わせて分けます。これは人間のチーム設計に似ています。誰に何を任せるかを曖昧にすると事故が起きますが、責務と権限を切ると運用しやすくなります。

## 権限と安全性

AI coding agent は便利ですが、ファイルを編集し、コマンドを実行し、外部ツールに接続できる時点で、通常のチャットボットとはリスクが違います。OpenCode でも Claude Code でも、権限設計は単なる設定項目ではなく、チーム運用の中心です。

OpenCode の built-in `plan` agent は、ファイル編集や bash 実行に制限を持つ分析向け agent です。変更が大きい場合、いきなり `build` で実装させるより、まず `plan` で影響範囲、変更方針、テスト方針を出させる方が安全です。これは Claude Code で plan mode を使う感覚に近いです。

OpenCode の `run` には危険な自動承認フラグがあります。

```bash
opencode run --dangerously-skip-permissions "..."
```

名前の通り、これは危険なフラグです。権限プロンプトを自動承認する方向の設定は、短期的には作業が速くなりますが、誤ったファイル編集、意図しないコマンド実行、不要な依存関係変更、機密情報の出力、破壊的操作のリスクを上げます。個人の throwaway project で試すならともかく、業務リポジトリ、顧客データに近い環境、本番資格情報がある環境では、デフォルト運用にすべきではありません。

OpenCode の agent 設定では、permission を agent ごとに定義できます。たとえば、レビュー agent は `edit: deny`、`bash: deny` にして、コードを読んで指摘するだけにできます。調査 agent は `read` と `grep` は許すが `edit` は拒否する、実装 agent は編集を許すが特定の bash は確認を挟む、といった分離が可能です。

権限設計の実務的な原則は次の通りです。

1. 調査、設計、レビューは read-only agent を優先する。
2. 実装 agent にも、破壊的コマンドや外部送信を無条件に許さない。
3. MCP サーバーは必要なものだけ有効化する。
4. 共有リンク、export、ログに機密情報が入る前提でレビューする。
5. `AGENTS.md` は行動指針であって、強制的なセキュリティ境界ではないと考える。

これは Claude Code の `CLAUDE.md` についても同じです。Claude Code の公式ドキュメントでも、`CLAUDE.md` は context として読み込まれる指示であり、強制的な enforcement layer ではないと説明されています。OpenCode の `AGENTS.md` も同様に、エージェントに期待する行動を伝えるための文書であり、OS レベルの sandbox や IAM の代わりにはなりません。

## カスタムコマンド

Claude Code では slash command や skills を使って、よく使う作業をコマンド化できます。OpenCode でも custom command を作れます。OpenCode の custom command は、TUI で `/my-command` のように実行できるプロンプトテンプレートです。

プロジェクト単位の command は `.opencode/commands/` に markdown file として置けます。

```markdown
---
description: Run tests with coverage
agent: build
model: anthropic/claude-sonnet-4-20250514
---

Run the full test suite with coverage report and show any failures.
Focus on failing tests and suggest fixes.
```

このファイルを `.opencode/commands/test.md` として保存すると、TUI で次のように実行できます。

```text
/test
```

OpenCode の command は `$ARGUMENTS` や `$1`, `$2` のような引数置換をサポートします。

```markdown
---
description: Create a new React component
---

Create a new React component named $ARGUMENTS with TypeScript support.
Include tests and story examples if this project uses them.
```

実行時は次のように引数を渡します。

```text
/component Button
```

また、command 内で shell output を prompt に取り込むこともできます。

```markdown
---
description: Review recent changes
---

Recent git commits:
!`git log --oneline -10`

Review these changes and point out risks.
```

これは強力ですが、注意も必要です。`!` による shell 実行は、コマンドの出力をプロンプトに混ぜます。つまり、意図せず機密情報や大量ログをモデルに渡す可能性があります。チームで custom command を共有する場合、実行される shell command が安全か、出力に secrets が混ざらないか、リポジトリ規模に対して出力が大きすぎないかを確認してください。

OpenCode の command は `opencode.json` にも定義できます。Markdown file の方がレビューしやすく、プロンプト本文も読みやすいため、チーム共有なら `.opencode/commands/*.md` を中心にするのが扱いやすいです。一方、モデルや agent の指定を一元化したい場合は `opencode.json` 側に寄せる判断もあります。

## MCP サーバー

OpenCode は MCP、Model Context Protocol を通じて外部ツールを追加できます。MCP は、AI エージェントが外部サービス、社内 API、データベース、ドキュメント、Issue tracker、observability tool などとやり取りするための標準的な接続方式として広がっています。

OpenCode では local MCP server と remote MCP server の両方を設定できます。local MCP server は、OpenCode がローカルコマンドを起動して接続する方式です。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-local-mcp-server": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-command"],
      "enabled": true,
      "environment": {
        "MY_ENV_VAR": "my_env_var_value"
      }
    }
  }
}
```

remote MCP server は、HTTP 経由で接続する方式です。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-remote-mcp": {
      "type": "remote",
      "url": "https://my-mcp-server.example.com",
      "enabled": true,
      "headers": {
        "Authorization": "Bearer {env:MY_API_KEY}"
      }
    }
  }
}
```

OpenCode は OAuth 対応の remote MCP server について、認証フローも扱えます。手動で認証したい場合は次を使います。

```bash
opencode mcp auth <server-name>
opencode mcp list
opencode mcp logout <server-name>
```

MCP を使うとエージェントの能力は大きく広がりますが、同時に context と権限の問題が増えます。OpenCode 公式ドキュメントでも、MCP server は context に追加されるため、多数のツールを有効化すると context を圧迫しやすいこと、特に GitHub MCP server のようなものは token 使用量が大きくなりやすいことが注意されています。

実務では、MCP server は「便利そうだから全部入れる」のではなく、作業単位で必要なものだけ入れるべきです。Issue tracker を読む作業なら Redmine/Jira/GitHub Issues の MCP、仕様書を参照する作業なら社内 wiki の MCP、observability 調査なら Sentry や Datadog 系 MCP、というように用途で切ります。常時有効な MCP が多すぎると、モデルが選択に迷い、context が膨らみ、コストが上がり、予期しない外部アクセスの可能性も増えます。

## 共有、エクスポート、インポート

OpenCode には会話共有機能があります。TUI 内で次を実行すると、現在の会話を共有リンクとして公開できます。

```text
/share
```

共有を解除するには次を使います。

```text
/unshare
```

重要なのは、OpenCode の共有リンクは「リンクを知っている人がアクセスできる公開リンク」だという点です。公式ドキュメントでも、shared conversations are publicly accessible to anyone with the link と説明されています。共有すると会話履歴、メッセージ、応答、セッションメタデータが OpenCode 側のサーバーに同期され、共有リンクからアクセス可能になります。

したがって、業務リポジトリ、顧客コード、未公開仕様、脆弱性情報、認証情報、内部 URL、ログ、個人情報が含まれる会話は、原則として共有すべきではありません。チームで OpenCode を導入するなら、`opencode.json` で共有を無効化する運用も検討できます。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "share": "disabled"
}
```

共有を手動モードに明示するなら次です。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "share": "manual"
}
```

自動共有も設定できますが、企業や受託開発の文脈では慎重に扱うべきです。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "share": "auto"
}
```

OpenCode は session data の export/import も持っています。

```bash
opencode export <sessionID>
opencode export <sessionID> --sanitize
opencode import session.json
opencode import https://opncd.ai/s/abc123
```

`--sanitize` は sensitive transcript/file data を redaction するためのオプションです。ただし、機械的な sanitize を過信すべきではありません。外部に渡す前には、人間が内容を確認する必要があります。特に、コード断片、エラーログ、設定ファイル、環境変数、顧客名、内部ホスト名は、本人が機密だと認識しないまま transcript に混ざりがちです。

## GitHub / GitLab 連携

OpenCode には GitHub agent 関連の CLI があります。

```bash
opencode github install
opencode github run
```

`opencode github install` は、リポジトリに GitHub agent を導入するための設定を行います。公式 CLI docs では、必要な GitHub Actions workflow をセットアップし、設定プロセスを案内すると説明されています。`opencode github run` は、通常 GitHub Actions の中で使われる実行コマンドです。

また、OpenCode には PR を checkout して OpenCode を起動する `pr` コマンドがあります。

```bash
opencode pr <number>
```

これは「GitHub PR のブランチを取得して、その状態で OpenCode を起動する」用途です。Claude Code にも PR や background session、worktree を絡めた高度な作業フローがありますが、OpenCode では `opencode pr` がシンプルな入口になります。

GitLab についても OpenCode docs には Usage のカテゴリとして GitLab が存在します。GitHub と GitLab のどちらでも、エージェントを CI や review flow に入れる場合は、ローカル TUI とは別のリスクを考える必要があります。CI 上の agent は人間の確認なしに動きやすく、token、repository secret、artifact、network access に触れる可能性があるためです。まずは read-only review、ドキュメント生成、テスト説明など、低リスクな用途から導入し、write 権限を持つ自動修正は段階的に広げるべきです。

## 設定ファイルとチーム運用

OpenCode の設定は `opencode.json` / `opencode.jsonc` と `.opencode/` 配下のファイルで管理できます。典型的には、プロジェクトルートに次のような構成を置きます。

```text
your-project/
├── AGENTS.md
├── opencode.jsonc
└── .opencode/
    ├── agents/
    │   ├── review.md
    │   └── docs.md
    └── commands/
        ├── test.md
        └── review-changes.md
```

`AGENTS.md` はプロジェクトの文脈、開発規約、ビルドやテストの方法、禁止事項、アーキテクチャの要点を書く場所です。`opencode.jsonc` はモデル、agent、MCP、共有設定、formatter、permission などの機械可読な設定を書く場所です。`.opencode/agents/` は専門 agent、`.opencode/commands/` は作業手順のテンプレートを置く場所です。

Claude Code に慣れている人は、`CLAUDE.md` にかなり多くのことを書きがちです。OpenCode でも `AGENTS.md` は重要ですが、すべてを一枚の markdown に押し込むより、次のように分ける方が長期運用しやすくなります。

- いつも読ませたいプロジェクト文脈: `AGENTS.md`
- ツールの実行設定: `opencode.jsonc`
- 専門家 persona と権限: `.opencode/agents/*.md`
- 反復作業の手順: `.opencode/commands/*.md`
- Claude Code 専用の文脈: `CLAUDE.md`

`AGENTS.md` には、特に次のような内容を書くと効果的です。

```markdown
# Project Guide

## Overview

This repository contains ...

## Build and Test

- Install dependencies with `pnpm install`.
- Run unit tests with `pnpm test`.
- Run type checks with `pnpm typecheck`.
- Do not run e2e tests unless the user asks; they require Docker.

## Architecture

- API handlers live in `src/api/`.
- Domain logic lives in `src/domain/`.
- Database migrations live in `migrations/`.

## Conventions

- Use TypeScript strict mode.
- Keep controllers thin; put business logic in services.
- Add tests for bug fixes.

## Safety

- Do not modify production deployment files unless explicitly requested.
- Do not change database migrations that have already shipped.
- Ask before adding new runtime dependencies.
```

このような情報は、OpenCode が探索して推測することもできますが、明示した方が早く、安定します。特に「このコマンドは重い」「このテストは外部サービスが必要」「このファイルは生成物なので編集しない」「この migration は過去に適用済みなので変更しない」といった運用知識は、AI coding agent にとって非常に重要です。

## Claude Code から移行するときの実践的な考え方

Claude Code から OpenCode へ移るとき、最初から完全移行を考える必要はありません。むしろ、最初は併用しながら、それぞれの得意な場面を見極める方が現実的です。

第一段階では、同じリポジトリに `AGENTS.md` を作り、Claude Code の `CLAUDE.md` から import します。これにより、少なくともプロジェクトの基本文脈を両方のツールで共有できます。OpenCode では `/init` を実行して `AGENTS.md` を生成し、それを人間がレビューして整えます。Claude Code 側では `CLAUDE.md` に `@AGENTS.md` を書き、Claude Code 固有の補足だけを追加します。

第二段階では、Claude Code の手癖を OpenCode のコマンドに置き換えます。`claude` は `opencode`、`claude -c` は `opencode -c`、`claude -p` は `opencode run`、`claude --model` は `opencode -m provider/model` と覚えます。ここで重要なのは、完全に同じものだと思わないことです。特に非対話実行では、出力形式、権限、カレントディレクトリ、セッション継続の扱いを一つずつ確認します。

第三段階では、OpenCode 独自の強みを使います。複数プロバイダ、agent 設定、MCP の local/remote/OAuth、share/export/import、headless server、GitHub agent などです。Claude Code のように「完成された一体型体験」を使うだけでなく、「自分の開発チーム用に agent platform を構成する」方向に進めます。

第四段階では、チームのルールに落とし込みます。どのモデルを標準にするか、どの agent は編集可能か、どの MCP は有効化してよいか、共有リンクは禁止するか、PR 上で自動実行するか、ログや transcript をどこまで保存するか、機密リポジトリで使ってよいかを決めます。AI coding agent は個人の生産性ツールとして始まりがちですが、チームに広がった瞬間に governance の対象になります。

## 制約、注意点、向いている用途

OpenCode が向いているのは、モデルやプロバイダを柔軟に選びたい人、オープンソースの coding agent を使いたい人、Claude Code に近い体験を別のモデルでも試したい人、agent や command をプロジェクトに合わせて設計したいチームです。特に、Claude だけでなく OpenAI、Gemini、GitHub Copilot、ローカルモデル、社内 gateway を切り替えたい場合、OpenCode の設計は魅力的です。

一方で、OpenCode は「何も考えずに入れれば最適な運用が完成する」タイプのツールではありません。モデルの選択、権限、MCP、共有、設定ファイル、チームルールを自分で考える必要があります。Claude Code の公式プロダクトとしてのまとまりや Anthropic 側のアカウント連携、Claude Code 固有の高度機能に強く依存している場合、OpenCode に置き換えることで失うものもあります。

また、オープンソースであることは透明性と改変可能性を高めますが、安全性を自動的に保証するものではありません。ローカルコードを読み、シェルを実行し、外部モデルに送信し、MCP で外部サービスに接続する以上、OpenCode でも Claude Code でも、導入前にデータ分類、権限境界、ログ、共有、API key 管理、CI 実行権限を確認する必要があります。

実務でのおすすめは、まず低リスクな用途から始めることです。コードベース説明、テスト失敗の原因調査、差分レビュー、ドキュメント生成、リファクタリング方針の相談、型エラーの説明などです。次に、小さな修正やテスト追加を任せます。最後に、複数ファイルにまたがる機能追加、CI 上の自動レビュー、MCP 経由の外部システム操作へ広げます。この順序なら、チームが OpenCode の挙動を理解しながら安全に範囲を広げられます。

## 参考リンク

- OpenCode 公式サイト: <https://opencode.ai/>
- OpenCode docs: <https://opencode.ai/docs>
- OpenCode CLI docs: <https://opencode.ai/docs/cli>
- OpenCode commands docs: <https://opencode.ai/docs/commands>
- OpenCode agents docs: <https://opencode.ai/docs/agents>
- OpenCode MCP docs: <https://opencode.ai/docs/mcp-servers>
- OpenCode share docs: <https://opencode.ai/docs/share>
- OpenCode GitHub repository: <https://github.com/anomalyco/opencode>
- OpenCode LICENSE: <https://github.com/anomalyco/opencode/blob/dev/LICENSE>
- Claude Code CLI reference: <https://code.claude.com/docs/en/cli-reference>
- Claude Code memory / `CLAUDE.md` docs: <https://code.claude.com/docs/en/memory>

## 著者

Toshiya Shimada — AI Consulting & Engineering  
[GitHub](https://github.com/toshiya-shimada)

## ライセンス

[![CC BY-ND 4.0](https://licensebuttons.net/l/by-nd/4.0/88x31.png)](https://creativecommons.org/licenses/by-nd/4.0/)

本リポジトリのコンテンツは [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) で公開しています。クレジット表記のもと再配布は自由ですが、改変は許可されていません。
