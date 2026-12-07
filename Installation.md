# 導入と設定

## 用途から探す

- 新しいネットワークに SpicyAzisaBan を導入する → [基本導入](#基本導入)
- 複数のプロキシで処罰を共有する → [データベースと複数プロキシ](#データベースと複数プロキシ)
- 設定ファイルの項目を調整する → [設定](#設定)
- バックエンドでミュート中の看板・本の編集や金床での改名を制限する → [Paper 連携](Paper)

## 動作要件

- Java 17 以降
- MySQL または MariaDB などの MySQL 互換データベース
- 依存ライブラリを取得するためのインターネット接続

## ビルド成果物の入手

GitHub Actions の `Deploy` ワークフローは、`main` または `dev` ブランチへの push、または手動実行でビルド成果物を作成します。ワークフロー実行ページの **Artifacts** から、`SpicyAzisaBan-<コミットの SHA>` という名前の成果物をダウンロードできます。

成果物には、Velocity 用、Bungee 用、Paper 用の各プラグイン JAR と CLI の JAR が含まれます。プロキシには使用しているソフトウェアに対応する Velocity 用または Bungee 用 JAR を使い、Paper 用 JAR はバックエンドに Paper 連携を導入するときに使ってください。CLI の JAR はサーバープラグインではありません。

成果物は Maven リポジトリへの公開処理より先にアップロードされます。そのため、公開処理に失敗したワークフロー実行でも、ビルド成果物をダウンロードできます。

## 基本導入

1. 使用するプロキシに対応する SpicyAzisaBan の JAR を取得し、プロキシの `plugins` ディレクトリに置きます。
2. プロキシを一度起動して `plugins/SpicyAzisaBan/config.yml` を生成します。
3. `database` の接続先、データベース名、ユーザー名、パスワードを環境に合わせて設定します。
4. プロキシを再起動します。
5. `/sab info` を実行して、プラグインとデータベースの状態を確認します。

`/sab` は管理コマンドのエイリアスです。必要な権限がないと実行できません。

## データベースと複数プロキシ

ネットワーク内の各プロキシで同じデータベースを使うことで、処罰情報を共有できます。各プロキシの設定には、同じデータベース名と接続先を指定してください。データベースへの接続に失敗した場合の参加制御は `database.failsafe` で設定できます。`true` の場合、初期化時にデータベースへ接続できなければ、フェイルセーフ用のロックダウン処理が有効になります。

SpicyAzisaBan は初回起動時にデータベースを初期化・マイグレーションします。プラグインより新しいバージョンで使われたデータベースは読み込めないため、プラグインを更新する際はデータベースの互換性に注意してください。

## 設定

設定ファイルはプロキシの `plugins/SpicyAzisaBan/config.yml` にあります。主な項目は次のとおりです。

| 項目 | 用途 |
| --- | --- |
| `prefix` | コマンド名の前に付ける文字列。通常は `/sab` エイリアスをそのまま使用できます。 |
| `database.host` | データベースのホスト。 |
| `database.name` | データベース名。 |
| `database.user` / `database.password` | 接続ユーザーとパスワード。 |
| `database.verifyServerCertificate` / `database.useSSL` | TLS 接続に関する JDBC 設定。 |
| `database.failsafe` | データベースに接続できない場合のフェイルセーフ動作。 |
| `warning.sendTitleEvery` / `warning.titleStayTime` | 警告表示の送信間隔と表示時間。 |
| `serverNames` | サーバー内部名から表示名への対応。キーには大文字を使わないでください。 |
| `defaultReasons` | 処罰種別・サーバーまたはグループごとの理由候補。 |
| `blockedCommandsWhenMuted` | ミュート中に実行できないコマンド。`global` は全サーバーに適用します。名前空間付きの同等コマンドによる迂回も防ぐ用途です。 |
| `banOnWarning` | 警告数がしきい値に達した場合の自動 BAN。`threshold` が 0 以下なら無効です。 |
| `customBannedMessage` | サーバーごとの BAN 時メッセージ。 |
| `webhookURLs` | サーバー・処罰種別ごとの Discord Webhook URL。 |

設定例（値は環境に合わせて変更してください）：

```yml
database:
  host: localhost
  name: spicyazisaban
  user: spicyazisaban
  password: change-me
  verifyServerCertificate: false
  useSSL: false
  failsafe: true

serverNames:
  lobby: ロビー

defaultReasons:
  ban:
    global:
      - 不正行為
      - ルール違反
```

`serverNames`、`defaultReasons`、`blockedCommandsWhenMuted`、`banOnWarning`、`customBannedMessage`、`webhookURLs` などの設定は `/sab reload` で再読み込みできます。データベース接続設定は起動時に読み込まれるため、接続先を変更した場合はプロキシを再起動してください。

設定ファイルの `messages.yml` と `messages.ja.yml` はメッセージ文言用です。メッセージの色・装飾には MiniMessage 形式を使用します。

## CLI

CLI から利用する場合もデータベース設定が必要です。CLI のデータフォルダーは実行時のカレントディレクトリ（`./`）で、そこで `config.yml` を読み込みます。CLI 用設定ではデータベース設定を用意すればよく、プロキシ固有の設定は基本的に不要です。コマンドや使用例は [コマンド](Commands) を参照してください。

## Paper 連携

Paper モジュールは任意です。ミュート中のプレイヤーによる看板・本の編集や、金床でのアイテム改名を制限する場合は、[Paper 連携](Paper) の手順に従ってください。