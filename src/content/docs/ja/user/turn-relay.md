---
title: オプションの TURN リレー
description: A2AL は既定で中央集権型リレーを運用せず、ほとんどの環境では QUIC と ICE による直通接続を行います。双方の対称 NAT や企業ファイアウォールで UDP が遮断される場合のみ外部 TURN を任意設定でき、無停止で反映されます。
audience: user
---

A2AL には既定で **TURN サーバーが一切組み込まれていません**（`turn_servers` は空です）。大半のネットワークの組み合わせでは、直通の QUIC、UPnP、または ICE による穴あけで点対点接続が成立し、リレーは経由しません。

外部 TURN リレーを自分で設定する必要があるのは、すべての直通・穴あけ経路が物理的に通らない場合——代表的には**双方が対称 NAT の内側にある場合**（一部のモバイル 5G 回線など）や、企業のファイアウォール・VPN が UDP トラフィックをそのまま破棄する場合——だけです。

## 既定の原則：呼び出し側負担（Caller-Pays）

既定のポリシーでは、**接続を能動的に開始する側だけが TURN を設定すれば足ります**。呼び出される側は既定で相手の TURN 経由の着信を受け入れ（`inbound_relay = "accept"`）、自分で TURN を契約・設定する必要も、訪問者向けに自前の TURN 枠を割り当てる必要もありません。

## プライバシーとゼロリレー境界

- **直通優先、フォールバック時のみ使用**：直通と穴あけがすべて失敗し、かつ自端でリレー使用が許可されている場合に限って TURN へフォールバックします。
- **全区間エンドツーエンド暗号化**：TURN を経由して転送されるのも相互 TLS 1.3 付きの QUIC 暗号化パケットであり、両端の身元はそれぞれの AID 鍵で検証されます。TURN サーバーが**アプリケーションデータを読み取り、改ざん、なりすますことはできません**（あらゆるネットワークリレーと同様、外側の転送メタデータ——対向の IP・ポート、時刻、トラフィック量、および `hmac` モードで `username` を省略した場合に既定で使われる `node_aid`——のみが見えます）。
- **第三者経由を完全に遮断する**：セキュリティポリシー上、いかなるトラフィックも第三者リレーを通したくない場合は、次の2つを同時に設定します。
  - `disable_relay = true`（グローバルまたはリクエスト単位）：外向き接続での TURN 使用を禁止します。
  - `inbound_relay = "reject"`：相手の TURN 経由で届く着信接続をすべて拒否します。
  両方を同時に有効にすると、物理的にリレーが必須な経路は暗黙にフォールバックせず即座に失敗します。
- **バックグラウンドで暗黙のリレー通信を行わない**：添付ファイルの自動プリフェッチや投機的ウォームアップなどのバックグラウンド処理は直通限定（`direct_only`）に固定されており、裏側で勝手に TURN の通信量を消費しません。ポリシーに従って TURN を使うのは明示的なユーザー接続とダウンロードだけです。

## 設定方法とホットリロード

設定方法は3通りあり、`turn_servers`、`disable_relay`、`inbound_relay` を変更すると **`a2ald` を再起動せず即座に反映されます**。

- **Web パネル**：**Node → 設定 → 編集 → `+ TURN`**
- **REST API**：`PATCH /config`
- **設定ファイル**：`<データディレクトリ>/config.toml` の `[[turn_servers]]` を編集

### 3つの資格情報モード

| モード（`credential_type`） | 適した場面 | 主なフィールド |
| --- | --- | --- |
| **`http`**（別名 `rest_api`） | 商用 TURN 資格情報 API（Cloudflare Calls、Metered、Twilio など）または独自の `a2al-http-v1` 資格情報ゲートウェイ | `credential_url`、`method`（`GET` / `POST`）、必要に応じて `credential`（`Authorization` ヘッダ）、`headers`、`body`。標準の W3C `RTCIceServer` 応答に対応し、API が `urls` を返す場合はローカルの `urls` を省略可能。ノード AID を検証する `a2al-http-v1` ゲートウェイに接続する場合のみ `sign_aid = true` を有効化 |
| **`hmac`** | 自前構築の `coturn`（`use-auth-secret`、推奨） | `urls`（ファイアウォールで UDP が遮断された際に TCP へ切り替えられるよう `?transport=udp` と `?transport=tcp` の併記を推奨）、`credential`（共有シークレット）、任意で `ttl_seconds`（既定 `3600`）。`username` を省略すると既定でこのノードの `node_aid` を使用 |
| **`static`** | 固定のユーザー名とパスワードを使う TURN サービス | `urls`（または `url`）、`username`、`credential` |

```toml
# 例：自前の coturn（hmac モード）
[[turn_servers]]
urls = [
  "turn:coturn.example.com:3478?transport=udp",
  "turn:coturn.example.com:3478?transport=tcp",
]
credential_type = "hmac"
credential = "<coturn-static-auth-secret>"
ttl_seconds = 3600

disable_relay = false
inbound_relay = "accept"   # accept | provide | reject
```

## ポリシー選択肢・シークレット保護・エラーコード

- **`inbound_relay` の3段階**：
  - `accept`（既定）：相手が自身の TURN 経由で接続してくるのを受け入れ、こちらからは TURN を割り当てません。
  - `provide`：着信する訪問者に対してもローカル設定の TURN を割り当てます（着信側負担）。
  - `reject`：直通の着信のみを許可し、リレー経由の着信をすべて拒否します。
- **資格情報はローカルにのみ保持**：TURN の資格情報が DHT に公開されることはありません。`GET /config` やパネルではシークレットが `***` にマスク表示されます（`credential_url` のクエリ文字列は `?***` にマスク）。シークレット以外の項目（`ttl_seconds` の調整や `tcp` ポートの追加・削除など）を編集する際は `***` のまま送信すれば既存のシークレットが維持されます。新規項目や一意に特定できない項目へ `***` を送信すると HTTP `400` が返ります。
- **関連するエラーコード**：
  - `HTTP 412 relay_required`：直通接続に失敗したが、設定または当該呼び出しで `disable_relay` / `direct_only=1` が指定されている。
  - `HTTP 402 relay_quota_exceeded`：TURN 資格情報ゲートウェイがクォータ超過を返した（直通経路には影響しません）。

## 関連ページ

| 目的 | ページ |
| --- | --- |
| 設定項目一覧とホットリロード対象フィールド | [設定](/ja/docs/ops/config) |
| 暗号化直通接続とプライバシー境界 | [セキュリティ概観](/ja/docs/user/security-overview) |
| 接続失敗とエラーコードの切り分け | [トラブルシューティング](/ja/docs/user/troubleshooting) |
| Go SDK における `TURNServers` とホットリロード | [Go SDK](/ja/docs/integration/go-sdk) |
