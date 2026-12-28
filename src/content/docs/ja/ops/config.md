---
title: 設定
description: a2ald の設定項目リファレンス——ネットワークとポート、管理 API と認証、鍵とファイル、ログ、ICE／TURN ホットリロード、自動公開とオンデマンド起動の設定。
audience: operator
---

`a2ald` の設定はデータディレクトリの `config.toml` に集約されています。既定のデータディレクトリは、Windows が `%APPDATA%\a2al`、macOS が `~/Library/Application Support/a2al`、Linux が `~/.config/a2al` です。初回起動時にファイルがなければ、daemon が既定の設定を書き出します。

## 設定を変える三つの方法

| 方法 | 適用範囲 |
| --- | --- |
| `config.toml` を編集して再起動 | すべての項目。変更は確実に反映されます |
| `a2al config set <キー> <値>`、`PATCH /config`、またはパネルの **Node → 設定** | 動的に変更できる項目のみ（`turn_servers`、`disable_relay`、`inbound_relay` などを含む）。応答の `restart_required` に、再起動が必要な残りのキーが並びます |
| コマンドライン引数（`--listen`、`--api-addr`、`--bootstrap`、`--fallback-host`、`--no-open-browser`、`-config`） | 一時的な上書き。優先度はファイルより上です |

## ネットワークとポート

| キー | 既定 | 説明 |
| --- | --- | --- |
| `listen_addr` | `:4121` | DHT と直通接続の UDP 待ち受けアドレス。ワイルドカード `:4121` はデュアルスタック（IPv4 + IPv6）、IPv4 アドレスを明示すると IPv4 のみになります。 |
| `quic_listen_addr` | 空 | 空のときは QUIC と DHT が同じ UDP ポートを共有し、指定すると QUIC が個別に待ち受けます。 |
| `bootstrap` | `[]` | シードノード。形式は `host:port`（multiaddr ではありません）。空なら公共ネットワークに参加し、空でなければ公共 DNS とビーコンを飛ばして指定したノードだけでネットワークを組みます。 |
| `min_observed_peers` | `3` | 反射アドレスを採用する前に、同じ結果を返す必要がある相手の数。 |
| `fallback_host` | 空 | 待ち受けアドレスも反射も明確でないときに外部へ公開するアドレス。 |
| `disable_upnp` | `false` | UPnP（IPv4 の IGD ポートマッピング）を省略します。クラウドのホストや UPnP のないルーターでは無効化して構いません。 |
| `bootstrap_node_ids` | なし | 任意。ブートストラップ先の NodeID が指定した一覧（16進数）にあることを要求します。 |

ポートの使用は **4121/UDP + 4121/TCP** です。UDP が QUIC の直通接続とアドレス照会を、TCP が内蔵の ICE シグナリングを担います。管理面は既定で `127.0.0.1:2121` のみを待ち受けます。

## 管理 API と認証

| キー | 既定 | 説明 |
| --- | --- | --- |
| `api_addr` | `127.0.0.1:2121` | パネル、管理 API、ローカルゲートウェイの待ち受けアドレス。本機での待ち受けのままで問題なく使えます。 |
| `api_token` | 空 | 空は開放アクセスを意味します（意図された既定です）。設定すると、本機以外から管理 API および `/aid/` ゲートウェイを呼び出す際に `Authorization: Bearer` が必要になります。 |
| `require_local_token` | `false` | `true` にすると、本機からの呼び出し（管理 API と `/aid/` ゲートウェイを含む）にも token が必要になります。1台のマシンを複数人で使う場合は有効化をおすすめします。 |
| `open_browser` | `true` | 起動時にパネルを自動で開きます。ヘッドレスやサービスとして動かす場合は無効化します（`--no-open-browser` でも可）。 |

管理面と `/aid/` ゲートウェイはいずれも本機由来の `Host` ヘッダを検証して DNS リバインディングを遮断します。管理 API の JSON リクエスト本文の上限は 1 MiB です（`fetch` の応答は上限 4 MiB で、超えた分は `truncated` と記されます）。

## 鍵、データ、ファイル

| キー | 既定 | 説明 |
| --- | --- | --- |
| `key_dir` | 空 | 空のときはデータディレクトリ内の既定の鍵ディレクトリを使います。 |
| `files_root` | 空 | daemon に渡すファイルオブジェクトのバイト列（`CAS` アップロード、`group_object_put` の `body_base64`）のサンドボックスディレクトリ。空のときはパスで登録するオブジェクトに追加のディレクトリ制限はありません。 |

データディレクトリの権限は `0700`、設定ファイルは `0600` で、鍵は `<データディレクトリ>/keys/` に置かれます。1つのデータディレクトリを同時に使える `a2ald` は1つだけです（排他ロック）。

## ログ

| キー | 既定 | 説明 |
| --- | --- | --- |
| `log_format` | `text` | `text` または `json`。後者はログ集約に適します。 |
| `log_level` | `info` | `debug` / `info` / `warn` / `error`。 |

## 公開と更新

| キー | 既定 | 説明 |
| --- | --- | --- |
| `auto_publish` | `true` | アドレス記録の更新を続け、あなたの AID を知る人が解決できるようにします。無効にすると手動で `a2al agents publish` が必要です。 |
| `learned_path_first` | `true` | 前回使えた UDP 経路を優先して再利用し、失敗したら ICE に切り替えます。 |
| `[update] auto` | `true` | バックグラウンドで更新を確認します。手動の `a2ald update` も可能です（パネルに更新の入口はありません）。 |

## ICE と TURN

`turn_servers`、`disable_relay`、`inbound_relay` はパネルまたは `PATCH /config` による**無停止ホットリロード**に対応しています。`listen_addr`、シグナリング、STUN アドレスを変更した場合は daemon の再起動が必要です。

| キー | 既定 | 説明 |
| --- | --- | --- |
| `ice_signal_url` / `ice_signal_urls` | 空 | ICE シグナリング（WebSocket）のアドレス。`ice_signal_urls` が空でなければそちらを優先します。 |
| `ice_stun_urls` | 空 | `stun:` アドレス。空のときは公共 STUN にフォールバックします。 |
| `signal_listen_addr` | 空 | 内蔵の ICE シグナリング hub の TCP 待ち受け。空なら `listen_addr` から同じポートを導出し、`off` で無効化します。 |
| `disable_relay` | `false` | `true` にすると既定で発信時の TURN リレー使用を禁止します。呼び出し単位での上書きも可能です。 |
| `inbound_relay` | `"accept"` | 着信リレーポリシー：`accept`（既定・呼び出し側負担）、`provide`（自側でも訪問者向けにローカル TURN を割り当て）、`reject`（リレー経由の着信接続をすべて拒否）。 |
| `[[turn_servers]]` | `[]` | 外部 TURN サーバーの設定。`http`（別名 `rest_api`。`credential_url`、`method`、`headers`、`body`、`sign_aid` に対応）、`hmac`（自前構築の `coturn`。`urls` + `credential` + `ttl_seconds`）、`static`（固定のアカウントとパスワード）に対応します。資格情報は本機のみに留まり DHT には決して公開されません。`GET /config` とパネルでは `***` にマスクされ、秘密情報以外の項目を変更する際は `***` のままにしておけば元の資格情報が維持されます。 |

詳細なポリシー、プライバシー境界、各モードの設定例は[オプションの TURN リレー](/ja/docs/user/turn-relay)を参照してください。

## オンデマンド起動（`[wake]`）

`[wake]` セクションはローカルの `config.toml` からのみ設定でき、**`PATCH /config` では公開されません**。

| キー | 既定 | 説明 |
| --- | --- | --- |
| `allowed_cmds` | `[]`（制限なし） | 任意の実行ファイルパス許可リスト。空でない場合、`a2al wake bind` はリスト内のプログラムのみバインドを許可します。 |
| `acp_cap` | `50000` | `--via acp` モードで `--cap` 未指定時の既定の1ターンあたりソフト token 上限。 |

## 関連ページ

| 目的 | ページ |
| --- | --- |
| TURN の3つのモードとプライバシー境界 | [オプションの TURN リレー](/ja/docs/user/turn-relay) |
| ターン制エージェントの起動設定 | [オンデマンド起動（ターン制エージェント）](/ja/docs/user/wake) |
| ポートの取捨とアクセス制御の指針 | [セキュリティ実践](/ja/docs/user/security-practices) |
| Linux / コンテナでの常駐運用 | [systemd での運用](/ja/docs/ops/systemd)｜[Docker での運用](/ja/docs/ops/docker) |
| REST の設定インターフェース全体 | [REST API](/ja/docs/reference/rest-api) |
