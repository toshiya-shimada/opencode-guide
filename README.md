# OpenCode Guide

OpenCode を Claude Code ユーザーの視点から理解し、導入し、日常の開発ワークフローに組み込むための日本語ガイドです。

この文書は、Claude Code をすでに使っている開発者が OpenCode に触れるときに最初に知りたいこと ── 「これは何者なのか」「Claude Code のあの操作は OpenCode では何に対応するのか」「インストール、初期化、認証、APIキー設定、カスタムエンドポイント、セッション再開、非対話実行、MCP、LSP、画像入力、カスタムコマンド、エージェント設計、権限、共有、GitHub 連携はどう考えればよいのか」── を、最新の仕様（2026 年 8 月時点）に基づいて、できるだけ省略せず説明することを目的にしています。

OpenCode は単なる Claude Code 互換ツールではありません。Claude Code が Anthropic の Claude を中心に設計された公式のエージェント型 CLI であるのに対し、OpenCode は「任意のモデルプロバイダを接続できる、オープンソースの AI coding agent」として設計されています。したがって、表面的には `opencode` と `claude` のコマンド対応を覚えれば使い始められますが、実際に運用するなら、モデル選択、設定ファイル、エージェント設計、権限設計、LSP 統合、プラグイン、共有機能、チーム配布、ライセンス、データの扱いまで含めて理解した方が安全です。

## 目次

- [OpenCode とは何か](#opencode-とは何か)
- [開発元、ライセンス、プロジェクトの性格](#開発元ライセンスプロジェクトの性格)
- [Claude Code ユーザー向けの最短対応表](#claude-code-ユーザー向けの最短対応表)
- [インストール](#インストール)
  - [スクリプト・パッケージマネージャ](#インストール)
  - [VS Code 拡張](#vs-code-拡張)
- [認証とモデルプロバイダ](#認証とモデルプロバイダ)
- [APIキーとエンドポイントの設定](#apiキーとエンドポイントの設定)
  - [環境変数による設定](#環境変数による設定)
  - [opencode.json での明示設定](#opencodejson-での明示設定)
  - [OpenAI 互換 API エンドポイントの設定](#openai-互換-api-エンドポイントの設定)
  - [プロバイダ別設定詳細](#プロバイダ別設定詳細)
- [プロジェクト初期化: `/init` と `AGENTS.md`](#プロジェクト初期化-init-と-agentsmd)
- [TUI の基本操作](#tui-の基本操作)
  - [スラッシュコマンド一覧](#スラッシュコマンド一覧)
  - [キーバインド](#キーバインド)
  - [@ファイル参照と画像入力](#ファイル参照と画像入力)
- [セッション再開、一覧、削除、フォーク](#セッション再開一覧削除フォーク)
- [非対話実行とスクリプト利用](#非対話実行とスクリプト利用)
- [Build / Plan / Subagent という考え方](#build--plan--subagent-という考え方)
- [権限と安全性](#権限と安全性)
- [カスタムコマンド](#カスタムコマンド)
- [MCP サーバー](#mcp-サーバー)
- [LSP 統合](#lsp-統合)
- [コンテキスト管理と /compact](#コンテキスト管理と-compact)
- [統計・トークン使用量の確認](#統計トークン使用量の確認)
- [Web サーバーモード](#web-サーバーモード)
- [プラグインシステム](#プラグインシステム)
- [共有、エクスポート、インポート](#共有エクスポートインポート)
- [GitHub / GitLab 連携](#github--gitlab-連携)
- [設定ファイルリファレンス (`opencode.json`)](#設定ファイルリファレンス-opencodejson)
- [チーム運用とディレクトリ構成](#チーム運用とディレクトリ構成)
- [Claude Code から移行するときの実践的な考え方](#claude-code-から移行するときの実践的な考え方)
- [制約、注意点、向いている用途](#制約注意点向いている用途)
- [参考リンク](#参考リンク)

---

## OpenCode とは何か

OpenCode は、ターミナル（TUI）と VS Code 拡張から使えるオープンソースの AI coding agent です。公式サイトでは「The open source AI coding agent」と説明されており、ターミナル上でコードを読ませ、変更を依頼し、テストを実行させ、会話を継続しながら開発作業を進めるためのツールとして位置づけられています。

Claude Code を使っている人にとって、OpenCode はかなり近いカテゴリのツールです。どちらも、単なるチャットではなく、ローカルのリポジトリを読んだり、ファイルを編集したり、シェルコマンドを実行したり、MCP のような外部ツールを呼び出したりできます。ユーザーは自然言語で「このテストを直して」「この機能を追加して」「この実装方針をレビューして」と依頼し、エージェントは必要なファイルを探し、変更を作り、検証し、結果を説明します。

2026 年現在、OpenCode が他の coding agent と差別化される主な特徴は次の通りです。

- **マルチプロバイダ設計**: Claude、GPT、Gemini、GitHub Copilot、xAI Grok、AWS Bedrock、Azure、ローカルモデル（Ollama / llama.cpp / LM Studio）を切り替えて使える
- **LSP 統合**: Language Server Protocol を通じて TypeScript、Go、Rust など 40 以上の言語のコンパイラ診断情報をエージェントのフィードバックループに組み込める
- **エージェント設計の柔軟性**: primary agent / subagent の階層をプロジェクト単位で設計できる
- **TUI・VS Code 拡張の統一**: ターミナル TUI と VS Code 拡張が同一のバックエンドを共有する
- **プラグインシステム**: カスタムツール、ライフサイクルフック、認証フローをプラグインとして追加できる

## 開発元、ライセンス、プロジェクトの性格

OpenCode の GitHub リポジトリは `anomalyco/opencode` です。以前は `sst/opencode` として知られていましたが、現在は `anomalyco/opencode` にリダイレクトされます。公式サイトのフッターには Anomaly の表記があり、OpenCode の現在の公式な入口は `https://opencode.ai/` と GitHub の `anomalyco/opencode` です（`v2` ブランチで次世代開発が進行中です）。

ライセンスは **MIT License** です。利用、複製、変更、配布、サブライセンス、販売を広く許す permissive license ですが、ソフトウェアは無保証で提供されるため、商用環境で使う場合は自社の検証、セキュリティレビュー、運用ルール整備が必要です。

注意すべきは、「OpenCode が MIT ライセンスである」ことと、「OpenCode 経由で使うモデルや外部サービスが自由に使える」ことは別問題だという点です。Claude、OpenAI、Gemini、GitHub Copilot、社内 LLM Gateway などを使う場合、それぞれのサービス利用規約、料金、データ保持、学習利用ポリシー、リージョン制約、認証方式に従う必要があります。

## Claude Code ユーザー向けの最短対応表

Claude Code を日常的に使っている人が最初に知りたい対応関係をまとめます。表はあくまで入口です。OpenCode は Claude Code の完全互換 CLI ではないため、同じ意味に見えるコマンドでも、内部の設計や設定ファイルの名前、セッション管理の考え方が違うことがあります。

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
| コンテキスト圧縮 | `/compact` | `/compact` (エイリアス: `/summarize`) | どちらも同名のコマンドがあります。 |
| 統計・使用量 | 別途確認 | `opencode stats` | トークン使用量とコスト見積もりを表示します。 |
| Web UI 起動 | (なし) | `opencode web` | ブラウザから使えるサーバーを起動します。 |
| 更新 | `claude update` | `opencode upgrade` | インストール方法によって更新手段は変わります。 |
| アンインストール | 環境に依存 | `opencode uninstall` | `--keep-config` や `--keep-data` があります。 |

この表の中で、Claude Code ユーザーが最初に押さえるべきものは 4 つです。第一に、`claude` の代わりに `opencode` を実行すると TUI が起動します。第二に、`/init` は OpenCode にもあり、ただし生成される中心ファイルは `AGENTS.md` です。第三に、`claude -c` に相当する再開は `opencode -c` です。第四に、`claude -p` に相当する非対話実行は `opencode run` です。この 4 つが分かれば、まず Claude Code と近い感覚で触り始められます。

---

## インストール

**前提: `sudo` なしのローカルインストール**

OpenCode のインストールは `sudo` を必要としません。以下の方法はいずれもホームディレクトリ以下（`~/.local/bin/` や `~/.npm-global/` など）にバイナリを置くため、共有サーバーや権限制限のある環境でも使えます。

### 公式インストールスクリプト（推奨）

```bash
curl -fsSL https://opencode.ai/install | bash
```

スクリプトはバイナリを `~/.local/bin/opencode` に配置します。インストール後、`~/.local/bin` が `PATH` に含まれていない場合は次を追加してください。

```bash
export PATH="$HOME/.local/bin:$PATH"
```

`.bashrc` / `.zshrc` に上記を追記しておくと、次回以降の起動時に自動で有効になります。

### npm / Bun / pnpm（グローバルプレフィックスをホームに設定）

`npm install -g` はデフォルトでシステムディレクトリを使おうとするため、事前にグローバルプレフィックスをホームに変更しておく必要があります。

```bash
# npm のグローバルプレフィックスをホームに設定（初回のみ）
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH="$HOME/.npm-global/bin:$PATH"   # .bashrc/.zshrc にも追記

# インストール
npm install -g opencode-ai
```

Bun はデフォルトでホームにインストールするため追加設定は不要です。

```bash
bun install -g opencode-ai
```

pnpm も同様に、`PNPM_HOME` をホームに設定するだけです。

```bash
export PNPM_HOME="$HOME/.local/share/pnpm"
export PATH="$PNPM_HOME:$PATH"
pnpm install -g opencode-ai
```

### Homebrew（`sudo` 不要）

Homebrew 自体がホームディレクトリにインストールされている場合（macOS の `/opt/homebrew` または Linux の `~/.linuxbrew`）は `sudo` 不要です。

```bash
brew install anomalyco/tap/opencode
```

### バイナリを直接配置する方法

パッケージマネージャが使えない環境では、GitHub Releases からビルド済みバイナリを直接取得できます。

```bash
# Linux (x86_64) の例
mkdir -p ~/.local/bin
curl -L https://github.com/anomalyco/opencode/releases/latest/download/opencode-linux-x64 \
  -o ~/.local/bin/opencode
chmod +x ~/.local/bin/opencode

# PATH に含まれているか確認
which opencode
```

対応プラットフォーム（linux-x64 / linux-arm64 / darwin-x64 / darwin-arm64 / win32-x64 など）は GitHub Releases ページで確認してください。

### 動作確認

```bash
opencode --version
```

### 更新とアンインストール

```bash
# 更新
opencode upgrade

# 自動更新を無効化したい場合
export OPENCODE_DISABLE_AUTOUPDATE=true

# アンインストール
opencode uninstall                  # 設定・データも削除
opencode uninstall --keep-config    # 設定ファイルを残す
opencode uninstall --keep-data      # セッションデータを残す
```

### VS Code 拡張

OpenCode は VS Code 拡張として使用することもできます。エディタのサイドバーや統合ターミナルからシームレスに AI エージェントを呼び出せます。VS Code 拡張は TUI と同一のバックエンドを共有しているため、設定ファイル（`opencode.json`）やセッションデータも共通です。

インストールは VS Code の拡張機能マーケットプレイスから「OpenCode」を検索してインストールするか、GitHub の最新リリースで `vsix` ファイルを確認してください。

---

## 認証とモデルプロバイダ

OpenCode を使うには、モデルプロバイダへの認証が必要です。OpenCode の TUI では `/connect` を実行してプロバイダを接続できます。

```text
/connect
```

CLI では `opencode auth login` を使います。

```bash
opencode auth login                          # インタラクティブにプロバイダを選択
opencode auth login --provider anthropic     # Anthropic を指定
opencode auth login --provider openai        # OpenAI を指定
```

認証済みプロバイダの確認・ログアウトは次の通りです。

```bash
opencode auth list        # 認証済みプロバイダ一覧
opencode auth logout      # ログアウト
```

認証情報は `~/.local/share/opencode/auth.json` に保存されます。

利用可能なモデルを確認するには次を使います。

```bash
opencode models               # 全プロバイダのモデル一覧
opencode models anthropic     # Anthropic のモデルのみ
opencode models --refresh     # キャッシュを更新して再取得
```

OpenCode はモデルを `provider/model` 形式で扱います。Claude Code の `--model sonnet` のようなエイリアスに慣れている人は、OpenCode では `anthropic/claude-sonnet-4-5` のように provider prefix を付ける必要があることを覚えておいてください。

TUI 実行中にモデルを切り替えるには `/models` コマンドを使います。

---

## APIキーとエンドポイントの設定

OpenCode では、APIキーと接続先エンドポイントを設定する方法が複数あります。特にカスタムエンドポイントや社内プロキシを使う場合は、この節が重要です。

### 環境変数による設定

多くのプロバイダは、標準的な環境変数を読み込みます。これは最も手軽な設定方法であり、既存のツールとの互換性も高いです。

```bash
# Anthropic
export ANTHROPIC_API_KEY="sk-ant-..."
export ANTHROPIC_BASE_URL="https://api.anthropic.com"   # カスタムエンドポイントの場合のみ

# OpenAI
export OPENAI_API_KEY="sk-..."
export OPENAI_BASE_URL="https://api.openai.com/v1"      # カスタムエンドポイントの場合のみ

# Google Gemini
export GOOGLE_GENERATIVE_AI_API_KEY="AI..."

# Google Vertex AI
export GOOGLE_CLOUD_PROJECT="my-project-id"
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/key.json"
export VERTEX_LOCATION="us-central1"   # デフォルト: global

# AWS Bedrock
export AWS_ACCESS_KEY_ID="AKIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_REGION="us-east-1"
# または IAM Profile を使う場合
export AWS_PROFILE="my-profile"
# EKS IRSA の場合は IAM ロールが自動的に使われます

# Azure OpenAI
export AZURE_RESOURCE_NAME="my-azure-resource"
export AZURE_API_KEY="..."

# Cloudflare Workers AI
export CLOUDFLARE_ACCOUNT_ID="..."
export CLOUDFLARE_API_KEY="..."

# xAI Grok
export XAI_API_KEY="xai-..."
```

環境変数は `.bashrc` / `.zshrc` / `.env` などに記述するか、実行時に次のようにインライン指定できます。

```bash
AWS_PROFILE=my-profile opencode
ANTHROPIC_API_KEY=sk-ant-... opencode run "コードをレビューして"
```

### opencode.json での明示設定

`opencode.json` の `provider` セクションで、ベース URL、モデルのフィルタリング、追加オプションを設定できます。**APIキー自体は `/connect` で登録するか環境変数で指定し、`opencode.json` には直接書かない** のが推奨です（誤って Git にコミットする危険があるため）。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": {
      "options": {
        "baseURL": "https://api.anthropic.com/v1"
      },
      "whitelist": [
        "claude-sonnet-4-5-20250514",
        "claude-opus-4-8"
      ]
    },
    "openai": {
      "options": {
        "baseURL": "https://api.openai.com/v1"
      },
      "blacklist": [
        "gpt-3.5-turbo"
      ]
    }
  }
}
```

`{env:VARIABLE_NAME}` という記法を使うと、設定ファイル内で環境変数を参照できます。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "myprovider": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "My Provider",
      "options": {
        "baseURL": "https://api.example.com/v1",
        "apiKey": "{env:MY_PROVIDER_API_KEY}"
      }
    }
  }
}
```

### OpenAI 互換 API エンドポイントの設定

これは特に重要な設定パターンです。社内 LLM プロキシ、API リレー（Apiyi など）、ローカルモデルサーバー（Ollama / LM Studio / llama.cpp）など、**OpenAI 互換の HTTP API を持つ任意のエンドポイント**を OpenCode に接続できます。

設定は `opencode.json` で `@ai-sdk/openai-compatible` アダプタを使う方法が標準です。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "my-openai-compat-provider": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "My OpenAI-Compatible Provider",
      "options": {
        "baseURL": "https://my-proxy.example.com/v1",
        "apiKey": "{env:MY_PROXY_API_KEY}"
      },
      "models": {
        "claude-3-7-sonnet": {
          "name": "Claude 3.7 Sonnet (via proxy)"
        },
        "gpt-4o": {
          "name": "GPT-4o (via proxy)"
        }
      }
    }
  }
}
```

#### Ollama（ローカルモデル）の設定

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://localhost:11434/v1",
        "apiKey": "ollama"
      },
      "models": {
        "llama3.2": { "name": "Llama 3.2" },
        "codellama": { "name": "Code Llama" },
        "mistral": { "name": "Mistral" }
      }
    }
  }
}
```

Ollama 起動後、次のコマンドで確認できます。

```bash
ollama serve
opencode -m ollama/llama3.2
```

#### LM Studio の設定

LM Studio は `http://localhost:1234/v1` で OpenAI 互換サーバーを起動します。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LM Studio",
      "options": {
        "baseURL": "http://localhost:1234/v1",
        "apiKey": "lmstudio"
      },
      "models": {
        "loaded-model": { "name": "LM Studio Local Model" }
      }
    }
  }
}
```

#### 社内 LLM ゲートウェイ / API プロキシの設定

企業内で LLM アクセスをプロキシ経由に統一している場合も、同じパターンで設定できます。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "corp-gateway": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Corp AI Gateway",
      "options": {
        "baseURL": "https://ai-gateway.corp.example.com/v1",
        "apiKey": "{env:CORP_AI_GATEWAY_TOKEN}",
        "headers": {
          "X-Department": "engineering",
          "X-Project": "opencode"
        }
      },
      "models": {
        "claude-sonnet": { "name": "Claude Sonnet" },
        "gpt-4o": { "name": "GPT-4o" }
      }
    }
  }
}
```

ヘッダーに環境変数を使う方法は MCP の remote server 設定でも使えます（`"Authorization": "Bearer {env:TOKEN}"`）。

#### Anthropic のカスタムベース URL（プロキシ経由）

Anthropic API 自体をプロキシ経由で使う場合は次のように設定します。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": {
      "options": {
        "baseURL": "https://anthropic-proxy.example.com/v1"
      }
    }
  }
}
```

または環境変数で指定します。

```bash
export ANTHROPIC_BASE_URL="https://anthropic-proxy.example.com/v1"
```

### プロバイダ別設定詳細

| プロバイダ | 主な認証方式 | メモ |
|---|---|---|
| **Anthropic** | `/connect` でブラウザ認証（Claude Pro/Max）または API キー手動入力 | `ANTHROPIC_API_KEY` 環境変数も有効 |
| **OpenAI** | `/connect` で ChatGPT Plus/Pro（ブラウザ）または API キー手動入力 | `OPENAI_API_KEY` 環境変数も有効 |
| **GitHub Copilot** | デバイスコード認証。`/connect` 後に github.com/login/device でコード入力 | GitHub 契約が必要 |
| **Google Gemini** | API キー（`GOOGLE_GENERATIVE_AI_API_KEY`）または Vertex AI 認証 | Vertex は `GOOGLE_CLOUD_PROJECT` と `GOOGLE_APPLICATION_CREDENTIALS` が必要 |
| **AWS Bedrock** | `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`、または `AWS_PROFILE`、EKS IRSA | `AWS_REGION` の指定も忘れずに |
| **Azure OpenAI** | `AZURE_RESOURCE_NAME` + `AZURE_API_KEY` | エンドポイント: `https://{AZURE_RESOURCE_NAME}.openai.azure.com` |
| **xAI (Grok)** | SuperGrok 契約はデバイスコード OAuth、それ以外は API キー | 2026/8 時点では `simplified device-code flow` が利用可能 |
| **OpenAI 互換** | `@ai-sdk/openai-compatible` + `baseURL` + `apiKey` | Ollama、LM Studio、社内プロキシに使用 |

モデルのフィルタリングは次のように行います。

```jsonc
{
  "provider": {
    "anthropic": {
      "whitelist": ["claude-sonnet-4-5-20250514"],   // これだけ表示
      "blacklist": ["claude-haiku-4-5-20251001"]      // これを除外
    }
  }
}
```

---

## プロジェクト初期化: `/init` と `AGENTS.md`

Claude Code ユーザーにとって最も重要な対応関係のひとつが `/init` です。OpenCode にも `/init` があり、TUI 内で実行します。

```text
/init
```

OpenCode が作成する中心ファイルは `AGENTS.md` です。OpenCode はプロジェクトを分析し、プロジェクトルートに `AGENTS.md` を作成します。この `AGENTS.md` は、OpenCode にプロジェクト構造、コーディングパターン、ビルドやテストの方法、注意すべき規約を伝えるためのファイルです。OpenCode 公式は、この `AGENTS.md` を Git に commit することを推奨しています。

`CLAUDE.md` と `AGENTS.md` は役割が似ていますが、同じファイルではありません。Claude Code は `CLAUDE.md` を読みます。OpenCode は `AGENTS.md` を中心にします。Claude Code と OpenCode を併用するリポジトリでは、次のどちらかの運用が現実的です。

1. `AGENTS.md` を共通の一次情報にして、`CLAUDE.md` から `@AGENTS.md` で import する。
2. `CLAUDE.md` と `AGENTS.md` を別々に持ち、共通項目は揃えつつ、各ツール固有の注意点だけをそれぞれに書く。

個人的には、最初は `AGENTS.md` を共通の一次情報にする方が管理しやすいです。OpenCode、Codex、その他の coding agent も `AGENTS.md` を読む流れが広がっているため、プロジェクトの一般的な開発ルールは `AGENTS.md` に寄せ、Claude Code 固有のモード指定、Claude Code だけに期待する挙動、Claude Code の hooks や skills に関する注意は `CLAUDE.md` に分けると、重複と矛盾を減らせます。

Claude Code と OpenCode を併用する場合の `CLAUDE.md` の例は次の通りです。

```markdown
@AGENTS.md

## Claude Code

- 大きな変更では最初に plan mode を使う。
- 認証、課金、データ削除に関わる変更では、実装前に影響範囲を説明する。
```

この構成なら、OpenCode は `AGENTS.md` を読み、Claude Code は `CLAUDE.md` 経由で同じ `AGENTS.md` を読みます。

---

## TUI の基本操作

OpenCode を引数なしで起動すると TUI が開きます。

```bash
opencode
```

特定ファイルを明示したい場合、OpenCode では `@` によるファイル参照が使えます。

```text
@src/server/auth.ts の認証フローを説明して
```

OpenCode の TUI で特に重要なのは、`Tab` による agent 切り替えです。`build` は標準の開発作業用（ファイル操作・コマンド実行を含む）、`plan` は読み取りや分析を中心にした制限付きエージェントです。Claude Code の `Shift+Tab` による permission mode 切り替えに慣れている人は、OpenCode では「モード」よりも「agent」を切り替えると考えると理解しやすいです。

### スラッシュコマンド一覧

TUI 内で使用できる組み込みコマンドを全てまとめます。

| コマンド | 説明 | デフォルトキーバインド |
|---|---|---|
| `/compact` | セッションのコンテキストを圧縮（エイリアス: `/summarize`）| `ctrl+x c` |
| `/editor` | 外部エディタ（`$EDITOR`）でメッセージを作成 | `ctrl+x e` |
| `/exit` | TUI を終了 | `ctrl+x q` |
| `/export` | 現在の会話を Markdown で出力 | `ctrl+x x` |
| `/help` | ヘルプを表示 | — |
| `/init` | プロジェクトを分析して `AGENTS.md` を生成 | — |
| `/models` | 利用可能なモデル一覧・切り替え | `ctrl+x m` |
| `/new` | 新しいセッションを開始 | `ctrl+x n` |
| `/redo` | 直前の変更をやり直す（Git 経由）| `ctrl+x r` |
| `/sessions` | セッション一覧と切り替え | `ctrl+x l` |
| `/share` | 現在の会話を公開リンクで共有 | — |
| `/themes` | テーマを切り替え | `ctrl+x t` |
| `/undo` | 直前の変更を取り消す（Git 経由）| `ctrl+x u` |
| `/unshare` | 共有を解除 | — |
| `/connect` | プロバイダを認証 | — |

> **`/undo` / `/redo` について**: これらは Git を使って変更を管理します。したがって、Git リポジトリ内のプロジェクトでのみ動作します。

カスタムコマンドは `/custom-command-name` の形式で呼び出せます。`.opencode/commands/` に配置したファイル名がそのままコマンド名になります。

### キーバインド

OpenCode TUI は `ctrl+x` をデフォルトのリーダーキーとして使います。リーダーキーを押してから次のキーを押す「2 ストローク」方式です。リーダーキーのタイムアウトはデフォルト 2000ms（`tui.json` で変更可能）。

| 操作 | キー |
|---|---|
| **新規セッション** | `<leader> n` |
| **セッション一覧** | `<leader> l` |
| **コマンドパレット** | `ctrl+p` |
| **モデル切り替え** | `<leader> m` |
| **テーマ切り替え** | `<leader> t` |
| **コンテキスト圧縮** | `<leader> c` |
| **元に戻す（undo）** | `<leader> u` |
| **やり直し（redo）** | `<leader> r` |
| **エクスポート** | `<leader> x` |
| **外部エディタで入力** | `<leader> e` |
| **メッセージをコピー** | `<leader> y` |
| **TUI を終了** | `<leader> q` |
| **入力を送信** | `Return` |
| **改行（送信せず）** | `Shift+Return` |
| **エージェント切り替え** | `Tab` |

キーバインドのカスタマイズは `~/.config/opencode/tui.json` で行います。

```jsonc
{
  "leader": "ctrl+b",           // リーダーキーを変更
  "leader_timeout": 1500,       // タイムアウトを 1500ms に
  "keybinds": {
    "new_session": "<leader>N",  // 新規セッションを変更
    "copy": "none"               // コピーを無効化
  }
}
```

複数キーをカンマ区切りで指定したり、配列で渡すこともできます。

```jsonc
{
  "keybinds": {
    "send": "return,ctrl+s",     // Return または Ctrl+S で送信
    "exit": ["ctrl+q", "ctrl+d"]  // どちらでも終了
  }
}
```

### @ファイル参照と画像入力

`@` を入力するとファジーサーチでカレントディレクトリのファイルを検索し、選択したファイルの内容をコンテキストに追加できます。

```text
@src/api/handler.ts のバグを探して
```

**画像入力**: ビジョン対応モデル（Claude Sonnet/Opus、GPT-4o 系、Gemini など）を使っている場合、画像をターミナルにドラッグ&ドロップするか、ファイルパスで指定することで、ワイヤーフレームやエラースクリーンショット、UI モックアップをモデルに読ませることができます。

> **注意**: 画像入力は、使用するモデルがビジョン対応として宣言されていないと機能しません。カスタムプロバイダを設定している場合は、`opencode.json` でモデルのビジョン対応を明示する必要がある場合があります。

---

## セッション再開、一覧、削除、フォーク

直近の会話を続けるには次を使います。

```bash
opencode -c
opencode --continue
```

特定のセッションを再開する場合は `--session` または `-s` を使います。

```bash
opencode -s <sessionID>
opencode --session <sessionID>
```

セッション ID を確認するには次を使います。

```bash
opencode session list                       # 全セッション
opencode session list --max-count 20        # 最大 20 件
opencode session list --format json         # JSON 形式で出力
```

不要なセッションを削除するには次を使います。

```bash
opencode session delete <sessionID>
```

OpenCode には `--fork` があります。既存セッションを元にしつつ新しい分岐として始めるためのものです。

```bash
opencode --session <sessionID> --fork
opencode --continue --fork
```

これは、エージェントが提案した実装方針 A と B を比較したいとき、あるいは「このセッションは設計相談として残し、実装は別セッションで行う」というときに使いやすいです。

---

## 非対話実行とスクリプト利用

Claude Code の `-p` に相当するのが `opencode run` です。TUI を開かず、プロンプトを実行して結果を標準出力に返します。

```bash
opencode run "この差分をレビューして"
```

モデルを指定する場合は次のようにします。

```bash
opencode run --model anthropic/claude-sonnet-4-5-20250514 "この関数の問題点を説明して"
opencode run -m anthropic/claude-sonnet-4-5-20250514 "..."   # 短縮形
```

ファイルを添付する場合は `--file` または `-f` を使います。

```bash
opencode run -f src/server/auth.ts "このファイルの認証処理をレビューして"
opencode run -f src/a.ts -f src/b.ts "この 2 ファイルの差分を説明して"
```

JSON イベントとして出力する場合は `--format json` を使います。

```bash
opencode run --format json "依存関係の更新リスクを説明して"
```

既存セッションを続けながら非対話実行する場合は次のように組み合わせます。

```bash
opencode run -c "さっきの方針でテストも追加して"
opencode run -s <sessionID> "この続きで実装して"
```

権限プロンプトをスキップする場合は次を使います（非推奨）。

```bash
opencode run --dangerously-skip-permissions "..."
```

OpenCode の `run` には `--attach` もあります。`opencode serve` で起動している headless server に接続して実行するための機能です。MCP サーバーの cold boot や初期化コストを避けたい場合に有用です。

```bash
opencode serve                                          # headless サーバーを起動
opencode run --attach http://localhost:4096 "..."      # サーバーに接続して実行
```

CI や Git フックに組み込む場合の参考例です。

```bash
# PR 作成前のコードレビュー自動化の例
git diff main...HEAD | opencode run -f /dev/stdin "この変更のリスクを要約して"

# コミット前の変更確認
opencode run "$(git diff --cached)" "ステージングされた変更に問題がないか確認して"
```

> CI に組み込む前には、必ず小さなリポジトリで出力形式、終了コード、権限プロンプトの動作を検証してください。

---

## Build / Plan / Subagent という考え方

OpenCode の agent システムは、Claude Code ユーザーが必ず理解しておきたい部分です。

### Primary Agent

Primary agent は、ユーザーが直接会話する主エージェントです。built-in では `build` と `plan` があります。

- **`build`**: 標準の開発作業用。ファイル編集やコマンド実行を含む通常の変更作業に使います。Claude Code の default mode に相当します。
- **`plan`**: 制限付きエージェント。計画、調査、レビュー、影響範囲の把握に向いています。Claude Code の plan mode に近い考え方です。

`Tab` キーで切り替えられます。CLI から指定する場合は次の通りです。

```bash
opencode --agent plan      # plan agent で起動
opencode --agent build     # build agent で起動（デフォルト）
```

カスタム primary agent は `.opencode/agents/` に置いた markdown ファイルで定義できます（`mode: primary`）。

### Subagent

Subagent は、主エージェントから呼び出される専門エージェントです。built-in では `general`、`explore`、`scout` があります。

- **`general`**: 複雑な調査や複数ステップの作業に使う汎用 subagent
- **`explore`**: read-only のコードベース探索用
- **`scout`**: 外部ドキュメントや依存関係調査向け

### カスタムエージェントの定義

カスタムエージェントは `.opencode/agents/` ディレクトリに markdown ファイルとして置きます。グローバルに使いたい場合は `~/.config/opencode/agents/` に置きます。

```bash
opencode agent create   # インタラクティブに作成
opencode agent list     # 利用可能なエージェント一覧
```

カスタム subagent の例です。

```markdown
---
description: コードの保守性、セキュリティ、テストカバレッジをレビュー
mode: subagent
model: anthropic/claude-sonnet-4-5-20250514
temperature: 0.1
permission:
  edit: deny
  bash: deny
---

You are a code review agent. Focus on correctness, security, maintainability,
and missing tests. Do not modify files. When you find an issue, explain
why it matters and suggest a concrete fix.
```

このファイルを `.opencode/agents/review.md` として保存すると、`@review` と mention して呼び出せます。

エージェントの主な設定パラメータは次の通りです。

| パラメータ | 型 | 説明 |
|---|---|---|
| `description` | string | 必須。エージェントの目的を 1 文で記述 |
| `mode` | `primary` / `subagent` / `all` | エージェントの種別 |
| `model` | string | 使用するモデル（`provider/model` 形式）|
| `temperature` | number (0.0–1.0) | 応答のランダム性 |
| `permission` | object | ツールアクセス制御 |
| `steps` | number | 最大反復回数 |

`opencode.json` 側でも定義できます。

```jsonc
{
  "agent": {
    "review": {
      "description": "コード品質をレビュー",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-5-20250514",
      "temperature": 0.1,
      "permission": {
        "edit": "deny",
        "bash": "deny"
      }
    }
  }
}
```

---

## 権限と安全性

OpenCode では、権限（permission）を `ask`（確認を求める）、`allow`（無条件許可）、`deny`（拒否）の 3 値で設定できます。主なキーは次の通りです。

| キー | 説明 |
|---|---|
| `read` | ファイルの読み取り |
| `edit` | ファイルの編集 |
| `bash` | シェルコマンドの実行 |
| `external_directory` | プロジェクト外ディレクトリへのアクセス |

グローバルなデフォルト permission は `opencode.json` の `permission` フィールドで設定できます。

```jsonc
{
  "permission": {
    "bash": "ask",
    "edit": "ask",
    "external_directory": "deny"
  }
}
```

エージェント単位での permission 設定は、カスタムエージェントの markdown frontmatter で行います（上記参照）。

`opencode run --dangerously-skip-permissions` は、権限プロンプトを全てスキップします。このフラグを使うと、意図しないファイル編集や外部送信のリスクが高まります。業務リポジトリや本番資格情報がある環境ではデフォルト運用にしないでください。

権限設計の実務的な原則は次の通りです。

1. 調査、設計、レビューは `edit: deny`、`bash: deny` の read-only agent を優先する。
2. 実装 agent にも、破壊的コマンドや外部送信を無条件に許さない。
3. MCP サーバーは必要なものだけ有効化する。
4. 共有リンク、export、ログに機密情報が入る前提でレビューする。
5. `AGENTS.md` は行動指針であって、強制的なセキュリティ境界ではないと考える。

`AGENTS.md` はエージェントに期待する行動を伝えるための文書であり、OS レベルの sandbox や IAM の代わりにはなりません。これは Claude Code の `CLAUDE.md` についても同じです。

---

## カスタムコマンド

OpenCode の custom command は、TUI で `/command-name` として実行できるプロンプトテンプレートです。`.opencode/commands/` にファイルを置くと自動的に登録されます。

```
.opencode/
└── commands/
    ├── test.md
    ├── review.md
    └── component.md
```

コマンドファイルの基本形式です。

```markdown
---
description: テストスイートをカバレッジ付きで実行
agent: build
model: anthropic/claude-sonnet-4-5-20250514
---

Run the full test suite with coverage report and show any failures.
Focus on failing tests and suggest fixes.
```

このファイルを `.opencode/commands/test.md` として保存すると、TUI で次のように実行できます。

```text
/test
```

### 引数の利用

`$ARGUMENTS` または `$1`, `$2` で引数を受け取れます。

```markdown
---
description: 新しい React コンポーネントを作成
---

Create a new React component named $ARGUMENTS with TypeScript support.
Include tests and Storybook story if this project uses them.
```

実行時は次のように引数を渡します。

```text
/component Button
```

### シェル出力のプロンプトへの組み込み

`!` バッククォート記法で、シェルコマンドの出力をプロンプトに取り込めます。

```markdown
---
description: 最近の変更をレビュー
---

Recent git commits:
!`git log --oneline -10`

Unstaged changes:
!`git diff`

Review these changes and point out risks or issues.
```

> **注意**: `!` によるシェル実行は、コマンドの出力をプロンプトに混ぜます。機密情報や大量ログがモデルに送られる可能性があります。チームで共有するコマンドには、実行されるシェルコマンドが安全か、出力に secrets が混ざらないかを確認してください。

`opencode.json` にもコマンドを定義できますが、レビューしやすさの観点から、チーム共有なら `.opencode/commands/*.md` を中心にする方が扱いやすいです。

---

## MCP サーバー

OpenCode は Model Context Protocol（MCP）を通じて外部ツールを追加できます。

### ローカル MCP サーバー

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-local-mcp": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-command"],
      "cwd": "working/directory",
      "environment": {
        "MY_ENV_VAR": "my_env_var_value"
      },
      "enabled": true,
      "timeout": 5000
    }
  }
}
```

### リモート MCP サーバー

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
      },
      "timeout": 5000
    }
  }
}
```

### OAuth 対応 MCP サーバー

OpenCode は OAuth 認証を自動処理します。`401` レスポンスを受け取ると自動的に OAuth フローを開始します。事前にクライアント情報を登録する場合は次のようにします。

```jsonc
{
  "mcp": {
    "my-oauth-mcp": {
      "type": "remote",
      "url": "https://mcp-server.example.com",
      "oauth": {
        "clientId": "{env:MCP_CLIENT_ID}",
        "clientSecret": "{env:MCP_CLIENT_SECRET}",
        "scope": "tools:read"
      }
    }
  }
}
```

APIキーベースのサーバーで OAuth を無効化したい場合は `"oauth": false` を設定します。

### MCP の管理コマンド

```bash
opencode mcp add <server-name>       # MCP サーバーを追加
opencode mcp list                    # MCP サーバーの状態確認
opencode mcp auth <server-name>      # OAuth 認証を手動で開始
opencode mcp logout <server-name>    # 認証を削除
opencode mcp debug <server-name>     # 接続診断
```

### ツールのグロブ制御

MCP ツールはグロブパターンで有効/無効化できます。

```jsonc
{
  "tools": {
    "my-mcp": false,          // my-mcp の全ツールを無効化
    "github_*": false,        // github_ で始まる全ツールを無効化
    "filesystem_read": "allow" // 特定ツールだけ許可
  }
}
```

> **MCP の注意点**: MCP サーバーのツールはコンテキストを消費します。多数の MCP を有効化すると、1 リクエストあたりのコンテキストが膨らみ、コストとレイテンシが増加します。GitHub MCP サーバーのように大きなリストを返すものは特に注意が必要です。作業の種類に応じて、必要な MCP だけを有効化することを推奨します。

---

## LSP 統合

OpenCode は Language Server Protocol（LSP）と統合しており、コンパイラの診断情報（型エラー、未定義変数、使用されていない import など）をエージェントのフィードバックループに組み込みます。エージェントが TypeScript の型エラーを引き起こすような編集をした場合、次のラウンドのコンテキストにそのエラーが含まれ、モデルが自己修正できます。

**これは 2026 年時点で OpenCode の最も特徴的な機能の一つです。** Claude Code や他の coding agent の多くは LSP 診断をデフォルトのループに入れていません。

### サポートされる言語（主要なもの）

| 言語 | LSP サーバー |
|---|---|
| TypeScript / JavaScript | `typescript-language-server` |
| Vue | `volar` |
| Svelte | `svelte-language-server` |
| Astro | `astro-ls` |
| Python | `pyright` |
| Go | `gopls` |
| Rust | `rust-analyzer` |
| PHP | `intelephense` |
| Java | `eclipse.jdt.ls` |
| C / C++ | `clangd` |
| C# | `omnisharp` |
| Ruby | `ruby-lsp` |
| Terraform | `terraform-ls` |
| Lua | `lua-language-server` |
| Nix | `nixd` |
| Zig | `zls` |

40 以上の言語に対応しており、多くは自動インストール対応（初回使用時にダウンロード）です。

自動ダウンロードを無効化するには次の環境変数を設定します。

```bash
export OPENCODE_DISABLE_LSP_DOWNLOAD=true
```

### LSP の有効化

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "lsp": true          // 全 built-in LSP サーバーを有効化
}
```

特定の言語だけカスタマイズする場合は次のようにします。

```jsonc
{
  "lsp": {
    "typescript": true,
    "python": true,
    "rust": {
      "command": ["rust-analyzer"],
      "env": { "RUST_LOG": "error" }
    },
    "go": {
      "disabled": true   // Go の LSP を無効化
    }
  }
}
```

### LSP 設定のパラメータ

| パラメータ | 説明 |
|---|---|
| `command` | LSP サーバーの起動コマンド |
| `extensions` | 対応するファイル拡張子 |
| `env` | サーバーに渡す環境変数 |
| `initialization` | LSP 初期化オプション |
| `disabled` | `true` でこの LSP サーバーを無効化 |

> **メモリ消費に注意**: LSP サーバーはメモリ消費が大きく、プロジェクトによってばらつきがあります。特に大規模なプロジェクトでは、不要な LSP サーバーを無効化することを検討してください。PHP Intelephense のプレミアム機能にはライセンスキーが必要です。

---

## コンテキスト管理と /compact

長い会話セッションでは、コンテキストウィンドウが満杯に近づくことがあります。`/compact` コマンドを使うと、会話の要旨を保ちながらコンテキストを圧縮できます。

```text
/compact
```

エイリアスとして `/summarize` も使えます。TUI では `ctrl+x c` のキーバインドが割り当てられています。

`opencode.json` でコンパクション動作を設定することもできます。

```jsonc
{
  "compaction": {
    "threshold": 0.8    // コンテキスト使用率が 80% を超えたら自動圧縮（例）
  }
}
```

---

## 統計・トークン使用量の確認

OpenCode には built-in の `stats` コマンドがあり、トークン使用量とコスト見積もりを確認できます。

```bash
opencode stats          # トークン使用量と料金統計を表示
```

OpenCode は内部に SQLite データベースを持っており、セッションデータやトークン使用量が記録されています（通常 `~/.local/share/opencode/` 以下）。

サードパーティツールも多数あります。

- **opencode-stats**: ローカルの SQLite DB を読んでトークン使用量、コスト見積もり、365 日のアクティビティヒートマップをターミナルに表示する Rust 製 CLI
- **OpenCode Monitor**: リアルタイム分析、コストインサイト、最適化機能を提供する OSS ツール
- **opencode-usage**: 日次・月次のコスト内訳を表示する npm / bun 対応 CLI（Web ダッシュボード付き）

---

## Web サーバーモード

OpenCode は HTTP サーバーとして起動できます。ブラウザから使いたい場合や、チームで共有サーバーを立てたい場合に使います。

```bash
opencode web    # Web UI 付きサーバーを起動（ブラウザが開く）
opencode serve  # headless HTTP サーバーを起動（UI なし）
```

サーバーの設定は `opencode.json` の `server` フィールドで行います。

```jsonc
{
  "server": {
    "port": 4096,
    "hostname": "0.0.0.0",
    "mdns": true,
    "mdnsDomain": "opencode.local",
    "cors": ["https://my-frontend.example.com"]
  }
}
```

パスワード保護は環境変数で設定します。

```bash
export OPENCODE_SERVER_PASSWORD="my-secret-password"
opencode serve
```

既存の headless サーバーに接続するには次を使います。

```bash
opencode attach http://localhost:4096    # サーバーに接続して TUI を起動
opencode run --attach http://localhost:4096 "..."  # サーバーに接続して非対話実行
```

---

## プラグインシステム

OpenCode はプラグインシステムをサポートしており、カスタムツール、ライフサイクルフック、認証フローを追加できます。

プラグインは `@opencode-ai/plugin` パッケージを使って作成します。主な機能は次の通りです。

- **カスタムツール**: `tool()` ヘルパーを使ってエージェントが使用できるツールを定義
- **ライフサイクルフック**: セッション開始・終了、メッセージ送受信のタイミングに処理を挟む
- **認証フック（AuthHook）**: カスタムプロバイダのログインフローを実装

プラグインは `opencode.json` で指定します。

```jsonc
{
  "plugin": [
    "./my-plugin.js",
    "my-published-plugin"
  ]
}
```

インストールは次のコマンドで行います。

```bash
opencode plugin install my-plugin-package
```

> **プラグインの現状**: 2026 年時点では、バックエンド/コアのプラグインシステムは利用可能です。公式ドキュメントで最新状況を確認してください。

---

## 共有、エクスポート、インポート

OpenCode には会話共有機能があります。TUI 内で次を実行すると、現在の会話を共有リンクとして公開できます。

```text
/share
```

共有を解除するには次を使います。

```text
/unshare
```

> **警告**: OpenCode の共有リンクは「リンクを知っている人がアクセスできる公開リンク」です。業務リポジトリ、顧客コード、未公開仕様、認証情報、内部 URL、個人情報が含まれる会話は、原則として共有すべきではありません。

チームで OpenCode を導入するなら、`opencode.json` で共有を無効化することを検討してください。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "share": "disabled"   // 共有を無効化
  // "share": "manual"   // 手動での共有のみ許可（デフォルト）
  // "share": "auto"     // 全セッションを自動共有（企業環境では非推奨）
}
```

セッションの export/import は次の通りです。

```bash
opencode export <sessionID>                # セッションを JSON でエクスポート
opencode export <sessionID> --sanitize     # 機密情報を除去してエクスポート
opencode import session.json               # JSON ファイルからインポート
opencode import https://opncd.ai/s/abc123 # 共有 URL からインポート
```

> `--sanitize` は機械的な除去であり、過信は禁物です。外部に渡す前には、人間が内容を確認してください。コード断片、エラーログ、設定ファイル、環境変数名、顧客名、内部ホスト名は、意識しないまま transcript に混ざることがあります。

---

## GitHub / GitLab 連携

OpenCode には GitHub agent 関連の CLI があります。

```bash
opencode github install   # リポジトリに GitHub agent を導入
opencode github run       # GitHub Actions の中で使用
```

`opencode github install` は、必要な GitHub Actions ワークフローをセットアップし、設定プロセスを案内します。`opencode github run` は、通常 GitHub Actions の中で実行されるコマンドです。

PR を checkout して OpenCode を起動するには次を使います。

```bash
opencode pr <number>    # 指定した PR のブランチに切り替えて OpenCode を起動
```

GitLab についても OpenCode ドキュメントに Usage のカテゴリとして記載があります。

> **CI 上の agent を使う際の注意**: CI 上では人間の確認なしに agent が動きやすく、token、repository secret、artifact、network access に触れる可能性があります。まずは read-only レビュー、ドキュメント生成、テスト説明など低リスクな用途から始め、write 権限を持つ自動修正は段階的に広げることを推奨します。

---

## 設定ファイルリファレンス (`opencode.json`)

設定ファイルは `opencode.json` または `opencode.jsonc`（コメント付き JSON）として、次の場所に置けます。

- グローバル設定: `~/.config/opencode/opencode.json`
- プロジェクト設定: `<project-root>/opencode.json` または `<project-root>/opencode.jsonc`

プロジェクト設定はグローバル設定とマージされ、プロジェクト設定が優先されます。

```jsonc
{
  // 必須ではないが推奨
  "$schema": "https://opencode.ai/config.json",

  // デフォルトモデル
  "model": "anthropic/claude-sonnet-4-5-20250514",

  // 軽量タスク（コンパクション要約など）に使うモデル
  "small_model": "anthropic/claude-haiku-4-5-20251001",

  // デフォルトエージェント
  "default_agent": "build",

  // プロバイダ設定
  "provider": {
    "anthropic": {
      "options": {
        "baseURL": "https://api.anthropic.com/v1"
      },
      "whitelist": ["claude-sonnet-4-5-20250514"]
    }
  },

  // エージェント定義
  "agent": {
    "review": {
      "description": "コードレビュー専門エージェント",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-5-20250514",
      "permission": {
        "edit": "deny",
        "bash": "deny"
      }
    }
  },

  // MCP サーバー
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-github"],
      "environment": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "{env:GITHUB_TOKEN}"
      }
    }
  },

  // LSP 設定
  "lsp": true,

  // プラグイン
  "plugin": [],

  // カスタムコマンドを opencode.json に定義する場合
  // （.opencode/commands/*.md の方が推奨）

  // 権限のデフォルト設定
  "permission": {
    "bash": "ask",
    "edit": "ask",
    "external_directory": "deny"
  },

  // ファイルスナップショット（/undo・/redo に必要）
  "snapshot": true,

  // 自動更新の設定
  "autoupdate": true,        // true / false / "notify"

  // 共有設定
  "share": "manual",         // "manual" / "auto" / "disabled"

  // サーバー設定
  "server": {
    "port": 4096,
    "hostname": "localhost"
  },

  // コンテキスト圧縮設定
  "compaction": {},

  // ファイルウォッチャーの除外パターン
  "watcher": {
    "ignore": ["node_modules", ".git", "dist"]
  },

  // コードフォーマッター設定
  "formatter": {
    "typescript": {
      "command": ["prettier", "--write"]
    }
  },

  // 有効/無効にするプロバイダ
  "enabled_providers": ["anthropic", "openai"],
  "disabled_providers": [],

  // シェル（ターミナル用）
  "shell": "/bin/bash",

  // 追加インストラクション（ファイルパスで指定）
  "instructions": [".opencode/extra-instructions.md"],

  // 開発中・実験的機能
  "experimental": {}
}
```

TUI のテーマとキーバインドは `~/.config/opencode/tui.json` で管理します。

```jsonc
{
  // テーマ（/themes コマンドで一覧確認可能）
  "theme": "default",

  // リーダーキーの設定
  "leader": "ctrl+x",
  "leader_timeout": 2000,

  // キーバインドのカスタマイズ
  "keybinds": {
    "new_session": "<leader>n",
    "session_list": "<leader>l",
    "compact": "<leader>c",
    "undo": "<leader>u",
    "redo": "<leader>r",
    "export": "<leader>x",
    "editor": "<leader>e",
    "copy": "<leader>y",
    "exit": "<leader>q",
    "models": "<leader>m",
    "themes": "<leader>t"
  },

  // マウス操作の設定
  "mouse": true,

  // デスクトップ通知・サウンド
  "notifications": true
}
```

---

## チーム運用とディレクトリ構成

プロジェクトの典型的なディレクトリ構成は次の通りです。

```text
your-project/
├── AGENTS.md               # プロジェクトの文脈・規約（全 coding agent 向け）
├── CLAUDE.md               # Claude Code 専用の追記（@AGENTS.md を import）
├── opencode.jsonc          # OpenCode の設定（モデル、MCP、エージェントなど）
└── .opencode/
    ├── agents/
    │   ├── review.md       # コードレビュー専門エージェント
    │   ├── docs.md         # ドキュメント生成エージェント
    │   └── security.md     # セキュリティ審査エージェント
    └── commands/
        ├── test.md         # テスト実行コマンド
        ├── review-pr.md    # PR レビューコマンド
        └── update-docs.md  # ドキュメント更新コマンド
```

`AGENTS.md` の推奨内容は次の通りです。特に「AI が推測できない運用知識」を中心に書くと効果的です。

```markdown
# Project Guide

## Overview

This repository contains ...（プロジェクトの概要）

## Build and Test

- Install dependencies: `pnpm install`
- Run unit tests: `pnpm test`
- Run type checks: `pnpm typecheck`
- Do NOT run e2e tests unless the user asks; they require Docker and external services.

## Architecture

- API handlers live in `src/api/`.
- Domain logic lives in `src/domain/`.
- Database migrations live in `migrations/`.

## Conventions

- Use TypeScript strict mode.
- Keep controllers thin; put business logic in services.
- Add tests for every bug fix.
- Do not use `any` type in new code.

## Safety

- Do NOT modify production deployment files unless explicitly requested.
- Do NOT change database migrations that have already been applied.
- Ask before adding new runtime dependencies.
- Do NOT commit `.env` files or API keys.
```

情報の置き場所の原則は次の通りです。

| 情報の種類 | 置き場所 |
|---|---|
| プロジェクト文脈・規約（全ツール共通） | `AGENTS.md` |
| Claude Code 専用の補足 | `CLAUDE.md` |
| ツールの実行設定（モデル、MCP など） | `opencode.jsonc` |
| 専門家 persona と権限設計 | `.opencode/agents/*.md` |
| 反復作業の手順テンプレート | `.opencode/commands/*.md` |
| グローバルな個人設定 | `~/.config/opencode/opencode.json` |

---

## Claude Code から移行するときの実践的な考え方

Claude Code から OpenCode へ移るとき、最初から完全移行を考える必要はありません。むしろ、最初は併用しながら、それぞれの得意な場面を見極める方が現実的です。

### 第一段階: ファイルの整合

同じリポジトリに `AGENTS.md` を作り、Claude Code の `CLAUDE.md` から import します。

```markdown
# CLAUDE.md の例

@AGENTS.md

## Claude Code 固有の設定

- 大きな変更では最初に plan mode を使う。
- 認証・課金・データ削除に関わる変更では、実装前に影響範囲を説明する。
```

### 第二段階: コマンドの置き換え

| Claude Code | OpenCode |
|---|---|
| `claude` | `opencode` |
| `claude -c` | `opencode -c` |
| `claude -p "..."` | `opencode run "..."` |
| `claude --model sonnet` | `opencode -m anthropic/claude-sonnet-4-5-20250514` |
| `claude /init` | `/init` (TUI 内) |

完全に同じものではないため、特に非対話実行では出力形式、終了コード、権限プロンプト、カレントディレクトリの扱いを一つずつ確認してください。

### 第三段階: OpenCode 独自の強みを使う

- **複数プロバイダ**: コスト、速度、用途に応じてモデルを選び分け
- **LSP 統合**: コンパイラ診断をフィードバックループに組み込む
- **agent 設計**: レビュー、セキュリティ、ドキュメント用の専門エージェントを作る
- **MCP の local/remote/OAuth**: 外部サービスとの統合を設計する
- **Web サーバーモード**: チームで共有サーバーを立てる
- **プラグイン**: カスタムツールとライフサイクルフックを追加する

### 第四段階: チームのルールを決める

どのモデルを標準にするか、どの agent は編集可能か、どの MCP は有効化してよいか、共有リンクは禁止するか、PR 上で自動実行するか、ログや transcript をどこまで保存するか、機密リポジトリで使ってよいかを決めます。AI coding agent は個人の生産性ツールとして始まりがちですが、チームに広がった瞬間に governance の対象になります。

---

## 制約、注意点、向いている用途

**OpenCode が向いているケース**

- モデルやプロバイダを柔軟に選びたい（コスト、コンプライアンス、ローカルモデル）
- LSP 統合によるコンパイラ診断のフィードバックループを活用したい
- agent や command をプロジェクト・チームに合わせて設計したい
- OpenAI、Gemini、GitHub Copilot、社内 gateway を Claude と切り替えて使いたい
- オープンソースで透明性の高い coding agent を求めている

**OpenCode が向いていないケース（または慎重に判断すべきケース）**

- Anthropic の Claude 専用機能（fast mode、Claude Code の統合 skills など）に強く依存している
- 「何も設定しなくても最適な体験」を求めている（OpenCode は設定の余地が大きい分、初期設定が必要）
- Claude Code の公式サポート、課金体系、アカウント連携を前提にしたワークフローがある

**オープンソースについての誤解**

OpenCode がオープンソース（MIT License）であることは、透明性と改変可能性を高めますが、安全性を自動的に保証するものではありません。ローカルコードを読み、シェルを実行し、外部モデルに送信し、MCP で外部サービスに接続する以上、OpenCode でも Claude Code でも、導入前にデータ分類、権限境界、ログ、共有、API key 管理、CI 実行権限を確認する必要があります。

**実務でのおすすめ**

1. コードベース説明、テスト失敗の原因調査、差分レビュー、ドキュメント生成、型エラーの説明
2. 小さな修正やテスト追加
3. 複数ファイルにまたがる機能追加
4. CI 上の自動レビュー（read-only から）
5. MCP 経由の外部システム操作

この順序で広げれば、チームが OpenCode の挙動を理解しながら安全に範囲を拡大できます。

---

## 参考リンク

- OpenCode 公式サイト: <https://opencode.ai/>
- OpenCode ドキュメント: <https://opencode.ai/docs>
- OpenCode CLI リファレンス: <https://opencode.ai/docs/cli>
- OpenCode コマンドリファレンス: <https://opencode.ai/docs/commands>
- OpenCode エージェント設定: <https://opencode.ai/docs/agents>
- OpenCode プロバイダ設定: <https://opencode.ai/docs/providers/>
- OpenCode 設定リファレンス: <https://opencode.ai/docs/config>
- OpenCode MCP サーバー: <https://opencode.ai/docs/mcp-servers>
- OpenCode LSP 統合: <https://opencode.ai/docs/lsp/>
- OpenCode TUI ガイド: <https://opencode.ai/docs/tui/>
- OpenCode キーバインド: <https://opencode.ai/docs/keybinds/>
- OpenCode 共有機能: <https://opencode.ai/docs/share>
- OpenCode Changelog: <https://opencode.ai/changelog>
- OpenCode GitHub リポジトリ: <https://github.com/anomalyco/opencode>
- OpenCode GitHub リリース: <https://github.com/anomalyco/opencode/releases>
- OpenCode モデル使用量データ: <https://opencode.ai/data/>
- Claude Code CLI リファレンス: <https://code.claude.com/docs/en/cli-reference>
- Claude Code メモリ / `CLAUDE.md` ドキュメント: <https://code.claude.com/docs/en/memory>

---

## 著者

Toshiya Shimada — AI Consulting & Engineering  
[GitHub](https://github.com/toshiya-shimada)

## ライセンス

[![CC BY-ND 4.0](https://licensebuttons.net/l/by-nd/4.0/88x31.png)](https://creativecommons.org/licenses/by-nd/4.0/)

本リポジトリのコンテンツは [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) で公開しています。クレジット表記のもと再配布は自由ですが、改変は許可されていません。
