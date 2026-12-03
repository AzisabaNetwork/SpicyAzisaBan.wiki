# コマンド

このページでは、プロキシ上で使う主なコマンドと、データベースを操作する CLI コマンドを説明します。権限が必要なコマンドは、該当する権限を実行者に付与してください。

## 用途から探す

- プレイヤーを処罰する → [処罰コマンド](#処罰コマンド)
- 処罰を確認・解除する → [検索と解除](#検索と解除)
- 証拠を登録・管理する → [証拠](#証拠)
- サーバーグループを管理する → [`/sab` 管理コマンド](#sab-管理コマンド)
- サーバーへ入れない状態に切り替える → [ロックダウン](#ロックダウン)
- コンソールや定期作業から処罰を管理する → [CLI](#cli)

## プロキシコマンド

コマンド名の前には `config.yml` の `prefix` が適用されます。以下では通常の名前を示します。管理コマンドには `/spicyazisaban` と `/sab` のエイリアスがあります。

### 処罰コマンド

標準コマンドは、プレイヤーを対象に BAN、IP BAN、ミュート、IP ミュート、警告、注意、キック、ノートを登録します。期間付き処罰は `tempban`、`tempipban`、`tempmute`、`tempipmute` です。多くの処罰には全サーバー向けの `g` 付きコマンド（例: `gban`、`gmute`）もあります。

例:

```text
/ban player=Steve reason="不正行為" server=global
/tempmute player=Steve reason="チャットルール違反" time=1d server=lobby
/warn player=Steve reason="注意事項を確認してください" server=global
```

引数は `player=`、`reason=`、`server=`、期間付き処罰なら `time=` の形式で指定します。理由に空白がある場合は引用符で囲みます。`server=` にはサーバー名、グループ名、または `global` を指定できます。実際に利用できる値はサーバー構成に依存します。

主な処罰種別:

| 種別 | コマンド例 |
| --- | --- |
| BAN / 期間付き BAN | `ban`, `tempban`, `gban`, `gtempban` |
| IP BAN / 期間付き IP BAN | `ipban`, `tempipban`, `gipban`, `gtempipban` |
| ミュート / 期間付きミュート | `mute`, `tempmute`, `gmute`, `gtempmute` |
| IP ミュート / 期間付き IP ミュート | `ipmute`, `tempipmute`, `gipmute`, `gtempipmute` |
| 警告 / 注意 | `warn`, `gwarn`, `caution`, `gcaution` |
| キック / ノート | `kick`, `gkick`, `note`, `gnote` |

`ban` や `mute` では `--all`（`-a`）を使うと同じ IP のプレイヤーにも処罰を適用できます。`--force`（`-f`）は既に同種の処罰がある対象にも適用するための指定です。権限やサブコマンドによって使用可否が異なります。

### 検索と解除

| コマンド | 用途 |
| --- | --- |
| `/check <対象>` | 対象の処罰状態を確認します。 |
| `/history <対象>` | 処罰履歴を表示します。`--active` は有効な処罰のみ、`--all` は全履歴、`--ip`（`-i`）は IP 検索、`--only`（`-o`）は対象を限定した検索、`page=<番号>` はページ指定です。`--active` と `--all` は同時に指定できません。 |
| `/namehistory <名前>` | 名前履歴を検索します。 |
| `/seen <対象>` | プレイヤーや IP に関する情報を検索します。 |
| `/banlist` | 処罰リストを表示します。 |
| `/warns <対象>` | 警告情報を確認します。 |
| `/unban <対象>` / `/unmute <対象>` | BAN またはミュートを解除します。 |
| `/unpunish <ID> <理由>` | 処罰 ID を指定して解除します。 |
| `/changereason <...>` | 既存処罰の理由を変更します。 |

解除・変更には、それぞれの操作権限が必要です。引数の詳細は各コマンドのゲーム内使用方法を確認してください。

### 証拠

- `/addproof` で処罰に証拠を追加します。
- `/proofs` で証拠を確認します。
- `/updateproof` と `/delproof` で証拠を更新・削除します。

証拠の操作には、対応する証拠用権限が必要です。

### `/sab` 管理コマンド

| サブコマンド | 用途 |
| --- | --- |
| `/sab info` | プラグイン、データベース接続などの情報を表示します。導入後の確認に使います。 |
| `/sab reload` | 再読み込み可能な設定を読み込み直します。 |
| `/sab debug [レベル]` | デバッグログレベルを設定します。 |
| `/sab creategroup <グループ>` | グループを作成します。 |
| `/sab deletegroup <グループ>` | グループを削除します。 |
| `/sab group <グループ> info` | グループ情報を確認します。 |
| `/sab group <グループ> add <サーバー>` / `remove <サーバー>` | グループの所属サーバーを変更します。 |
| `/sab link <コード>` / `/sab unlink` | アカウント連携を行います。 |
| `/sab deletepunishment <ID>` / `/sab deletepunishmenthistory <ID>` | 処罰データまたは履歴データを削除します。慎重に使用してください。 |

サブコマンドの一覧は `/sab` または `/sab help` で確認できます。実行には `sab.command.spicyazisaban` と各サブコマンド固有の権限が必要です。

### ロックダウン

```text
/lockdown true
/lockdown false
```

参加制限を有効・無効にします。障害対応などで新規参加を止める場合に使います。`sab.lockdown` 権限が必要です。

## CLI

CLI はプロキシ上のコマンドとは別のサブコマンド形式です。実行時のカレントディレクトリにある `config.yml` のデータベース設定を使います。

```text
SpicyAzisaBan ban Steve "不正行為" --server global
SpicyAzisaBan ban Steve "荒らし行為" --time 1d --server global
SpicyAzisaBan history Steve --active
SpicyAzisaBan history Steve --all --page 2
SpicyAzisaBan unpunish 123 "再審査により解除"
```

CLI の `ban` と `mute` は対象プレイヤーと理由を位置引数で受け取り、`--server`、`--all`、`--force`、`--time` を指定できます。`--time` を指定すると期間付き処罰になります。省略時の対象サーバーは `global` です。

主な CLI サブコマンド:

| サブコマンド | 用途 |
| --- | --- |
| `cli-info` | プラグイン情報を表示します。 |
| `ban`, `mute`, `warning`, `caution`, `kick` | 処罰を登録します。`ban` と `mute` は期間指定にも対応します。 |
| `unpunish` | 処罰 ID と解除理由を指定して解除します。 |
| `history`, `banlist`, `seen`, `name-history` | 処罰履歴・リスト、プレイヤー情報、名前履歴を検索します。 |
| `group` | グループの作成、削除、情報確認を行います。 |
| `addproof` | 処罰に証拠を追加します。 |

CLI のオプションはサブコマンドごとに異なります。詳細は実行ファイルのヘルプを確認してください。

## 権限

主要な権限は次のとおりです。権限管理には LuckPerms などを利用できます。

- 管理コマンド: `sab.command.spicyazisaban` と `sab.command.spicyazisaban.<サブコマンド>`
- 処罰操作: `sab.ban.perm`、`sab.ban.temp`、`sab.mute.perm`、`sab.mute.temp`、`sab.warning`、`sab.caution` など
- 照会: `sab.history`、`sab.seen`、`sab.namehistory`、`sab.banlist`
- 証拠: `sab.addproof`、`sab.delproof`、`sab.proofs`
- 解除: `sab.unban`、`sab.unmute`、`sab.unpunish`
- ミュート例外: `sab.exempt.mute`、`sab.exempt.temp_mute` など
- グローバル処罰: `sab.punish.global`。グループ・サーバー単位では `sab.punish.group.<groupName>`、`sab.punish.server.<serverName>` を使用します。

IP 処罰や期間付き処罰にはそれぞれ独立した権限があります。運用環境で使う全権限は [README](https://github.com/AzisabaNetwork/SpicyAzisaBan) の権限一覧と、現在のコマンド設定を確認してください。