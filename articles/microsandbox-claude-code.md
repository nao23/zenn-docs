---
title: microsandbox の microVM 上で Claude Code を動かす
type: tech
topics: ["microsandbox", "claudecode", "sandbox", "microvm", "security"]
emoji: 📦
published: true
---

Claude Code を microVM の中で動かす構成を [microsandbox](https://docs.microsandbox.dev) で作りました。

必要な制限のほとんどは microsandbox の機能で実現できます。この記事では、microsandbox の設定ファイルと `msb` コマンドで構成を作ります。

# microsandbox

## 概要

[microsandbox](https://microsandbox.dev/) は、libkrun を使った microVM でコンテナイメージを動かす OSS です。Docker Hub などの OCI イメージをそのまま使えて、macOS（Apple Silicon）、Linux（KVM）、Windows（Windows Hypervisor Platform）で動きます。

AI エージェント、ユーザーが投稿したコード、プラグイン、スクレイパー、CI やビルドのジョブなど、信頼できない処理を動かす用途を想定していて、通信、秘密情報、リソース、ファイル、ホストとの連携を制御する機能が用意されています。

## 主要機能

### 通信制御

通信は、ドメイン・IP・ポート単位のルールで制御します。

ルールはドメイン・IP・ポートまでで、HTTP メソッドやパスでは制限できません。たとえば、ある API への GET だけを許可し、POST を拒否する、といった制限はできません。

### 秘密情報の置き換え

VM にはトークンなどの本物の値を渡さず、プレースホルダーだけを渡します。プロキシが、許可した宛先への通信でだけ、送信時にプレースホルダーを本物の値に置き換えます。

許可していない宛先にプレースホルダーが送られたときの動作は、遮断、遮断して記録、サンドボックスの終了から選べます。

```mermaid
sequenceDiagram
  participant H as ホスト
  participant P as microsandbox のプロキシ
  participant C as VM 内のプログラム
  participant D as 送信先

  H->>P: 本物の値と送信を許す宛先を登録
  H->>C: 環境変数にはプレースホルダーだけを渡す
  C->>P: Authorization: プレースホルダー
  P->>P: 宛先が登録済みなら本物の値に置き換え
  P->>D: Authorization: 本物の値
```

- VM の中の環境変数にはプレースホルダーしか入りません
- 置き換えは登録した宛先への通信でだけ行われます。ほかの宛先にプレースホルダーを送っても、本物の値は送られません
- HTTPS の中身を書き換えるため、プロキシは TLS を中継（復号）します。中継しないドメインは設定で指定できます

### リソースと実行時間の制限

CPU とメモリの上限、実行時間の上限を設定できます。操作がないときに、サンドボックスを自動で停止させることもできます。

### ファイルのマウント

マウントしたもの以外のホストのファイルは、VM から見えません。マウントは読み取り専用にできます。

サンドボックスと一緒に削除される専用のディスクを作れます。作成時には、ファイルの書き込みと起動スクリプトの実行を指定できます。

### ホストの unix ソケットの公開

ホストの unix ソケットを、特定のサンドボックスにだけ vsock で公開できます。VM の中からネットワークを使わずにホストのプロセスと通信でき、ほかのサンドボックスからは接続できません。

# microsandbox で Claude Code の開発環境を作る

まず、自分が普段やっているバックエンド開発が一通りできる環境を目標にしました。VM の中で Claude Code を動かし、GitHub の非公開リポジトリを使い、Docker でテストを実行できるようにします。

## VM のイメージ

Ubuntu に Claude Code、git と gh、Docker Engine、dnsmasq、QEMU、uv などを入れた Dockerfile を、ホストの Docker でビルドして microsandbox に読み込みます。

## 通信の許可リスト

許可リストには、使うサービスのドメインを入れます。

- Claude Code：`api.anthropic.com`、`platform.claude.com`
- GitHub：`github.com`、`api.github.com`、`codeload.github.com`、`*.githubusercontent.com`、`ghcr.io`
- そのほか、作業で使うもの（`pypi.org`、`*.docker.io` など）

TLS を中継するのは、トークンを置き換える送信先だけにします。ほかの許可ドメインは中継をバイパスします。すべてを中継すると、microsandbox の CA 証明書を信頼しないクライアント（独自の証明書ストアを持つ Java など）の通信が、証明書エラーで失敗するためです。

## トークンの設定

置き換えの対象は次の 2 つです。値はホストのキーチェーンや環境変数から取り出して渡します。

| VM 内の環境変数 | 送信先 |
|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN`（Claude Code 自身のトークン） | `api.anthropic.com` |
| `GH_TOKEN` | `github.com`、`api.github.com` |

- Claude Code のトークンには、`claude setup-token` で発行する長期トークン（推論専用）を使います
- GitHub の SSH の URL（`git@github.com:...`）は、VM 内の git の設定で HTTPS に書き換え、トークンで取得します。トークンは URL に埋め込まず、credential helper が `$GH_TOKEN` を読む形にします。URL に埋め込むと、`git remote -v` やエラー表示にプレースホルダーが出て、エージェントの API リクエストに混ざり、microsandbox に漏洩として遮断されるためです

## VM 内の Docker

- 起動スクリプトで dockerd を起動し、QEMU を登録します
- `/var/lib/docker` には、サンドボックス専用の ext4 ディスクを割り当てます。VM のルートのファイルシステムは overlay で、その上ではコンテナを作れないためです。ディスクは `--mount-owned /var/lib/docker:kind=disk,size=20G` のように作成時に指定し、サンドボックスと一緒に削除されます。イメージとキャッシュはこのディスクに保存されるので、ホストの Docker とは共有されず、サンドボックスを作るたびに取得し直します
- コンテナと `docker build` の `RUN` が microsandbox の CA を信頼するように、dockerd の runc をラッパーに差し替え、CA の bundle をコンテナにマウントして `SSL_CERT_FILE` などの環境変数を設定します。独自の証明書ストアを持つ Java などには効きません
- amd64 のイメージは QEMU（ユーザーモード）で動かします。速度はネイティブの 1/3 から 1/4 程度です

## VM 内の DNS

構成を検証している中で、VM の中の名前解決が失敗することがありました。原因は、DNS の応答のサイズでした。

- Alpine などの musl を使うプログラム（コンテナや、uv のような静的バイナリ）は、EDNS を付けずに DNS を問い合わせます。EDNS は、512 バイトを超える UDP の応答を受け取れるようにする DNS の拡張です
- microsandbox は、VM からの DNS の問い合わせを、ホストのネットワークの DNS サーバー（ルーターなど）に転送します。そのサーバーの中には、EDNS なしの問い合わせにも 512 バイトを超える応答を返すものがあります。ある環境では、`pypi.org` の IPv6 アドレス（AAAA）の問い合わせに 537 バイトの応答が返りました
- microsandbox の DNS はその応答を受け取りきれず、SERVFAIL を返します

dnsmasq は、microsandbox の DNS に EDNS 付きで問い合わせます。EDNS があれば、512 バイトを超える応答も受け取れるので、SERVFAIL になりません。

そこで、VM 内で dnsmasq を動かし、VM 自身とコンテナの問い合わせを経由させます。

- VM 自身：起動のたびに、dnsmasq を `127.0.0.1` で起動して microsandbox の DNS に転送させ、`/etc/resolv.conf` をそこに向けます
- コンテナ：dnsmasq を Docker のブリッジ（`172.17.0.1`）で待ち受けさせ、dockerd を `--dns 172.17.0.1` で起動します

## Claude Code の設定とセッション履歴

作業ディレクトリは、ホストと同じパスで VM にマウントします。

VM の Claude Code の設定ディレクトリ（`CLAUDE_CONFIG_DIR`）は VM の中に作り、ホストの `~/.claude` のうち次のものだけをマウントします。

| ホスト | VM 内のパス | 権限 |
|---|---|---|
| `projects/`、`file-history/`、`history.jsonl` | ホストと同じ構成 | 読み書き |
| `CLAUDE.md`、`settings.json` | ホストと同じ構成 | 読み取り専用 |
| 組織の設定への同意ファイル | ホストと同じ構成 | 読み取り専用 |
| 指定したスキル | ホストと同じ構成 | 読み取り専用 |

- 作業ディレクトリをホストと同じパスでマウントするので、セッション履歴の保存先（`projects/<パス>`）がホストと一致します。ホストの claude と VM の claude で、互いのセッションを `--resume` できます
- スキルには、ホストにしかないツールを使うものがあるため、指定したものだけをマウントします
- VM を作り直すたびに、Claude Code の初回確認（テーマ選択、フォルダの信頼、組織の設定への同意）が表示されます。作成時のファイル書き込みで、確認を済ませた状態の `.claude.json` を書き込んで省きます

## 設定ファイルと msb コマンドの例

ここまでの構成を、microsandbox の設定ファイルと `msb` コマンドで書くと次のようになります。

:::details Dockerfile とビルド方法

```dockerfile
FROM ghcr.io/astral-sh/uv:latest AS uv

# Claude Code はネイティブのバイナリだけを取り出す（イメージに Node.js を入れない）
FROM node:24-bookworm-slim AS claude-code
RUN npm install -g "@anthropic-ai/claude-code@latest" \
 && cp /usr/local/lib/node_modules/@anthropic-ai/claude-code/bin/claude.exe /claude

FROM ubuntu:26.04
# docker.io など：VM 専用の Docker Engine
# dnsmasq-base：コンテナと VM の DNS の中継
# qemu-user / qemu-user-binfmt：別アーキテクチャのコンテナの実行
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      git curl ca-certificates jq ripgrep make gh \
      docker.io docker-compose-v2 docker-buildx iptables nftables dnsmasq-base \
      qemu-user qemu-user-binfmt \
 && rm -rf /var/lib/apt/lists/*
COPY --from=claude-code /claude /usr/local/bin/claude
COPY --from=uv /uv /uvx /usr/local/bin/
```

ホストの Docker でビルドし、microsandbox に読み込みます。

```sh
docker build --platform linux/arm64 -t claude-sandbox:latest .
docker save claude-sandbox:latest | msb load -t claude-sandbox:latest
```

:::

:::details sandbox.yaml（msb create --conf に渡す設定）

```yaml
image: claude-sandbox:latest
cpus: 2
memory: 4G
env:
  TZ: Asia/Tokyo
patches:                         # 作成時のファイル書き込み
  - text:
      path: /root/.claude-state/.claude.json
      content: |
        {
          "hasCompletedOnboarding": true,
          "projects": {
            "/Users/<user>/src/<repo>": {"hasTrustDialogAccepted": true}
          }
        }
scripts:                         # 起動スクリプト（msb exec で実行する）
  setup: |
    set -e
    # QEMU の登録（amd64 などのバイナリを QEMU で動かす）
    for conf in /usr/lib/binfmt.d/qemu-*.conf; do
      cat "$conf" >/proc/sys/fs/binfmt_misc/register
    done
    # コンテナの DNS を dnsmasq 経由にして dockerd を起動
    dnsmasq --no-resolv --server="$(awk '/^nameserver/ {print $2; exit}' /etc/resolv.conf)" \
      --listen-address=172.17.0.1 --bind-dynamic --edns-packet-max=512
    nohup dockerd --dns 172.17.0.1 >/var/log/dockerd.log 2>&1 &
    until docker info >/dev/null 2>&1; do sleep 0.5; done
    # GitHub の SSH の URL を HTTPS に書き換え（トークンは credential helper が $GH_TOKEN から読む）
    git config --global url."https://github.com/".insteadOf "git@github.com:"
    git config --global credential.helper \
      '!f() { echo username=x-access-token; echo "password=$GH_TOKEN"; }; f'
```

:::

:::details network.yaml（msb create --net-conf に渡す通信の設定）

```yaml
policy: none                     # 許可リスト以外は拒否
allow:
  - api.anthropic.com
  - platform.claude.com
  - github.com
  - api.github.com
  - codeload.github.com
  - '*.githubusercontent.com'
  - ghcr.io
  - '*.docker.io'
  - pypi.org
tls:
  enabled: true
  bypass:                        # TLS を中継しないドメイン（トークンの送信先以外）
    - platform.claude.com
    - codeload.github.com
    - '*.githubusercontent.com'
    - ghcr.io
    - '*.docker.io'
    - pypi.org
```

:::

:::details msb コマンド

```sh
# トークンの値は、msb を起動するプロセスの環境変数にだけ置く
export CLAUDE_CODE_OAUTH_TOKEN="$(security find-generic-password -s claude-microsandbox-token -a "$USER" -w)"
export GH_TOKEN="$(gh auth token)"

msb create \
  --conf sandbox.yaml \
  --net-conf network.yaml \
  --name claude-myrepo \
  --volume ~/src/myrepo:/Users/<user>/src/myrepo \
  --workdir ~/src/myrepo \
  --secret CLAUDE_CODE_OAUTH_TOKEN@api.anthropic.com \
  --secret GH_TOKEN@github.com,api.github.com \
  --env CLAUDE_CONFIG_DIR=/root/.claude-state \
  --volume ~/.claude/projects:/root/.claude-state/projects \
  --volume ~/.claude/file-history:/root/.claude-state/file-history \
  --volume ~/.claude/history.jsonl:/root/.claude-state/history.jsonl \
  --volume ~/.claude/CLAUDE.md:/root/.claude-state/CLAUDE.md:ro \
  --volume ~/.claude/settings.json:/root/.claude-state/settings.json:ro \
  --mount-owned /var/lib/docker:kind=disk,size=20G

msb exec claude-myrepo -- setup        # 起動スクリプトを実行
msb exec -t claude-myrepo -- claude    # Claude Code を起動
msb rm claude-myrepo                   # 終了後に削除
```

:::

`--secret NAME@宛先` は、環境変数 `NAME` の値を、その宛先への通信でだけプレースホルダーと置き換える指定です。

## 構成図

```mermaid
flowchart LR
  subgraph Host["ホスト（macOS）"]
    user["ユーザー<br/>（msb create / exec / rm）"]
    subgraph MSB["microsandbox"]
      proxy["プロキシ<br/>許可リスト・秘密情報の置き換え"]
    end
    keychain[("キーチェーン / 環境変数<br/>（トークンの保管場所）")]
    mounts[("作業ディレクトリ<br/>~/.claude の一部")]
  end

  subgraph VM["microVM"]
    claude["Claude Code"]
    dockerd["Docker Engine + QEMU"]
  end

  Internet(("インターネット<br/>（許可リストの宛先のみ）"))

  user -->|"値を取得"| keychain
  user --> MSB
  mounts -.->|"マウント"| claude
  VM -->|"通信"| proxy
  proxy -->|"本物のトークンに置き換え"| Internet
```

# 確認したこと

実機（macOS / Apple Silicon）で確認したことは次のとおりです。

- VM の中で、GitHub の issue の確認、コードの修正、テストの実行ができた。amd64 のコンテナも QEMU で動いたが、時間はネイティブの 3〜4 倍かかった
- GitHub の非公開リポジトリの取得が、トークンを VM に置かずにできた
- VM の claude とホストの claude で、互いのセッションを `--resume` できた（共有する設定にした場合）

# 制限

- 通信はドメイン・IP・ポートでしか制限できません。書き込みを防ぐには、トークンの権限を絞る必要があります（例：読み取り専用の GitHub トークン）
- VM では Apple のネイティブの仮想化機能が使えないため、別アーキテクチャのコンテナは QEMU で動かします。その場合はかなり遅くなります
- `~/.claude/projects/` を丸ごとマウントしているので、VM からほかのプロジェクトのセッション履歴も読み書きできます
- 起動中の VM に秘密情報を追加することはできません（値の置き換えはできます）
- 許可リストなどの設定の変更は、次に VM を作ったときに反映されます
- VM からは、ホストのツールとマウントしていないファイルは使えません
