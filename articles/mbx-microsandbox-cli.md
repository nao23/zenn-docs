---
title: microsandbox で Claude Code を動かす CLI ツール mbx を作った
type: tech
topics: ["microsandbox", "claudecode", "mcp", "cli", "go"]
emoji: 🪄
published: true
---

[前の記事](https://zenn.dev/naofumimurata/articles/microsandbox-claude-code)では、Claude Code を microVM の中で動かす構成を、[microsandbox](https://docs.microsandbox.dev) の設定ファイルと `msb` コマンドで作りました。

この記事では、その設定と操作を簡単にし、足りない機能を補うために自作した CLI ツール [mbx](https://github.com/nao23/mbx) を紹介します。

# mbx

前の記事の構成は microsandbox の設定ファイルと `msb` コマンドだけで作れますが、設定が多く、操作も手間がかかります。

- 秘密情報の値をキーチェーンなどから取り出して `msb` に渡す
- 許可リスト、TLS の除外、マウント、ディスク、起動スクリプト、書き込むファイルを設定ファイルに書く
- イメージを作り直したら、microsandbox に読み込み直す
- 終了後にサンドボックスを停止または削除する

また、microsandbox には、VM の Claude Code からリモートの MCP サーバーを使う仕組みがありません。トークンを VM に置かずに MCP サーバーを使うには、別の仕組みが必要です。

そこで、設定と操作を簡単にし、MCP の仕組みを加えた CLI ツール `mbx` を作りました。

https://github.com/nao23/mbx

基本的には `msb` コマンドのラッパーで、mbx の設定ファイルから `msb` 用の設定とオプションを組み立てて実行します。MCP サーバーを使う仕組みは、ホストで動くゲートウェイとして追加で実装しています。

前の記事の構成は、`mbx run claude` の 1 コマンドで作れます。

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) みたいな使い勝手にできると良いなと思い、インタフェースや機能を参考にしています。

## 起動の流れ

```mermaid
sequenceDiagram
  participant U as ユーザー
  participant M as mbx（ホスト）
  participant S as msb（ホスト）
  participant V as microVM

  U->>M: mbx run claude
  M->>M: 秘密情報を取得（このプロセスの環境変数にだけ持つ）
  M->>M: microsandbox の設定ファイルを生成
  M->>S: msb create（マウント・秘密情報・通信の許可リスト）
  S->>V: VM 起動（初期ファイルを書き込み）
  M->>S: msb exec（VM の準備スクリプト）
  S->>V: QEMU 登録、dockerd 起動、git 設定
  M->>S: msb exec -t claude
  S->>V: claude 起動（ユーザーが対話）
  U-->>M: 終了
  M->>S: サンドボックスを停止（--rm のときは削除）
```

## clone mode

デフォルトでは、作業ディレクトリを読み書き可能でマウントします。VM での変更はホストに即時に反映されます。

clone mode（`mbx run claude --clone`）では、ホストのリポジトリを読み取り専用でマウントし、VM の中の専用の git clone でエージェントに作業させます。ホストの作業ツリーと `.git` には、エージェントの操作が届きません。

- ホストのリポジトリを `/mnt/mbx/source` に読み取り専用でマウントします
- 初回の起動時に、ホストでチェックアウトしているコミットを、VM のディスクの上に clone します。コミットしていない変更と untracked のファイルは引き継がれません
- clone は、ホストと同じパスにマウントし直します。そのため、作業ディレクトリのパスはホストと同じです
- ホストのリモートの設定（ローカルのパスを除く）とブランチは、clone に引き継がれます。サブモジュールも、ホストの `.git/modules` から取り出してチェックアウトします
- clone はサンドボックスと一緒に残り、サンドボックスを削除すると消えます。削除する前に、成果を push しておく必要があります

## MCP ゲートウェイ

VM の Claude Code から、リモートの MCP サーバーや claude.ai のコネクターを使うための仕組みです。mbx がホストで動かすプロセスで、トークンはこのゲートウェイだけが持ちます。

```mermaid
flowchart LR
  subgraph VM["microVM"]
    claude["Claude Code"]
    socat["socat<br/>127.0.0.1:port"]
  end
  subgraph Host["ホスト"]
    gw["MCP ゲートウェイ"]
    kc[("キーチェーン<br/>ゲートウェイ自身のログイン")]
    hc[("ホストの claude の<br/>claude.ai ログイン")]
  end
  remote["リモート MCP サーバー"]
  proxy["Anthropic の MCP プロキシ<br/>(claude.ai コネクター)"]

  claude -->|HTTP| socat
  socat -->|"vsock<br/>（サンドボックス専用の<br/>unix ソケット）"| gw
  kc --> gw
  hc --> gw
  gw -->|"トークン付き"| remote
  gw -->|"トークン付き"| proxy
```

- VM からの経路：ゲートウェイはサンドボックスごとに unix ソケットを作り、microsandbox の機能で、そのサンドボックスにだけ vsock で公開します。VM の中では socat が `127.0.0.1:<port>` への接続をそこへ転送します。ネットワークを使わないので、VM は資格情報を持たず、ほかのサンドボックスからは接続できません
- リモート MCP サーバー：ゲートウェイ自身が OAuth でログインします。トークンはキーチェーンに保存し、期限が切れるとゲートウェイが更新します
- claude.ai のコネクター：claude.ai のアカウントでログインした Claude Code からしか使えません。VM の Claude Code には推論専用のトークンしか渡していないため、ゲートウェイがホストの claude のログインのトークンを使い、Anthropic の MCP プロキシに転送します
  - VM 内でもホストと同じサーバー名（`claude_ai_Slack` など）で登録するので、ツール名と `settings.json` の権限設定がホストと同じになります
  - claude.ai でツールを blocked にした設定は、ゲートウェイがツールの一覧から除き、呼び出しも拒否します
- stdio の MCP サーバーはゲートウェイを通りません。リポジトリの `.mcp.json` にあるものは、VM の Claude Code が VM の中で起動します

## Integration

ホストのツールをサンドボックスにつなげる機能です。デフォルトではどちらも無効で、設定で有効にします。

- ssh：`ssh -F ~/.local/state/mbx/ssh/config <sandbox>` で、起動中のサンドボックスに接続できます。ssh で動くツールから VM を使うための機能です。mbx 専用の鍵を使い、その鍵は microsandbox の ssh 機能（`msb ssh`）に登録します
- Herdr アプリ：起動したサンドボックスを、デスクトップアプリ版の [Herdr](https://herdr.dev)（TUI 版ではありません）にマシンとして登録します。`mbx run` は、Claude Code をアプリ内のそのサンドボックス専用のスペースのタブで起動します。VM の中にも `hc`（herdr-core の CLI）を入れるので、Claude Code が `hc run` で同じスペースにタブを増やすこともできます。マシンとスペースは、サンドボックスの停止時に削除されます。この機能を有効にすると、ssh も有効になります

```yaml
integrations:
  ssh: {enabled: true}
  herdr-app: {enabled: true}
```

## 使い方

- 必要なもの：macOS（Apple Silicon）または Linux（KVM。未検証）、microsandbox（`msb`）、Go、ホストの Docker（VM のイメージのビルド用。Lima なども可）
- インストール：`go install github.com/nao23/mbx@latest`
- Claude Code のトークンは `claude setup-token` で発行し、環境変数 `CLAUDE_CODE_OAUTH_TOKEN` かキーチェーンに置きます

```sh
mbx run claude                    # VM を作って claude を起動。終了すると VM を停止して残す
mbx run claude --rm               # 終了時に VM を削除する
mbx run claude --clone            # VM の中の clone で作業する
mbx run claude --dry-run          # 実行する手順を表示するだけで、何も実行しない
mbx run claude --show-config      # 使う設定と、その設定ファイルが選ばれた理由を表示
mbx exec                          # 起動中のサンドボックスでシェルを開く
mbx secret rotate                 # 秘密情報を取得し直し、再起動せずに値を置き換える
mbx mcp login <server>            # MCP サーバーにログイン（ゲートウェイ用）
```

## 設定例

設定ファイルは `~/.config/mbx/*.yaml` です。

```yaml
version: 1
directories: ["~"]

# --- microsandbox にそのまま渡す ---
microsandbox_config:
  image: mbx-default:latest     # デフォルトのイメージ（mbx がビルド）
  cpus: 2
  memory: 4G
  env:
    TZ: Asia/Tokyo
  network:
    allow:                      # Claude Code と各機能が使うドメインは自動で追加
      - pypi.org
      - "*.docker.io"

# --- mbx の拡張 ---
claude:
  secret_source: {keyring: claude-microsandbox-token}  # トークンの取得元（keyring / command / env）
  host_share:
    sessions: true              # セッション履歴を共有（読み書き）
    config: true                # CLAUDE.md, settings.json を共有（読み取り専用）
  claude_ai_connectors: [Slack] # claude.ai のコネクター

docker:
  enabled: true
  emulation: true               # 別アーキテクチャを QEMU で動かす

github:
  enabled: true                 # GH_TOKEN を VM で使えるようにする（値は VM に入らない）
```

`microsandbox_config` には、microsandbox の設定ファイルの項目をそのまま書けます。mbx はこの内容を解釈せずに `msb create` へ渡します（許可ドメインには、mbx が必要なものを追加します）。それ以外の項目は mbx 独自の拡張です。

特定のディレクトリでだけ GitHub などの機能を有効にするには、設定ディレクトリに別のファイルを置き、`directories:` に使うディレクトリを書きます。作業ディレクトリに当てはまるファイルが 1 つだけ選ばれます。

# 最終的な構成

```mermaid
flowchart LR
  subgraph Host["ホスト（macOS）"]
    subgraph MBX["mbx"]
      cli["mbx CLI<br/>設定の組み立て・起動"]
      gw["MCP ゲートウェイ"]
    end
    subgraph MSB["microsandbox"]
      proxy["プロキシ<br/>許可リスト・秘密情報の置き換え"]
    end
    keychain[("キーチェーン / 環境変数<br/>（トークンの保管場所）")]
    mounts[("作業ディレクトリ<br/>~/.claude の一部")]
  end

  subgraph VM["microVM"]
    claude["Claude Code"]
    dockerd["Docker Engine + QEMU<br/>（専用ディスク）"]
  end

  Internet(("インターネット<br/>（許可リストの宛先のみ）"))
  MCP(("リモート MCP サーバー<br/>claude.ai のコネクター"))

  cli -->|"値を取得"| keychain
  cli -->|"msb create / exec / rm"| MSB
  mounts -.->|"マウント"| claude
  VM -->|"通信"| proxy
  proxy -->|"本物のトークンに置き換え"| Internet
  claude -->|"vsock"| gw
  gw -->|"トークン付きで転送"| MCP
```

# 制限

- MCP ゲートウェイが扱うのはリモート（HTTP）の MCP サーバーだけです
- claude.ai のコネクターを使うには、ホストの claude で claude.ai にログインしている必要があります
