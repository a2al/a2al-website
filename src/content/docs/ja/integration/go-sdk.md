---
title: Go SDK
description: Go プログラムに A2AL を直接組み込みます。host と dht の二つの階層、設定項目、ライフサイクル、agent-route フレーム。
audience: developer
---

```go
import "github.com/a2al/a2al"
```

ほとんどの Go プログラムの入口は `github.com/a2al/a2al/host` です。より細かな制御が必要な場合は、`dht`、`protocol`、`identity`、`crypto` を使えます。**発行・解決・接続だけを行うプログラムは `host` に依存し、`daemon` は import しないでください。**

## 統合の階層

| 階層 | パッケージ | 使う場面 |
| --- | --- | --- |
| ノードランタイム | `github.com/a2al/a2al/host` | DHT + QUIC（単一ポートまたは分離ポート）、相互 TLS、発行／解決／接続のヘルパー。多くのアプリケーションに推奨です。 |
| DHT のみ | `github.com/a2al/a2al/dht` | 独自のトランスポートを持ち、経路制御、ブートストラップ、反復的な `FIND_VALUE` / `STORE` だけを使います。 |
| デーモン | `a2ald` | Go 以外からの統合。ローカルの REST + MCP + パネル。 |

## `host.Host`

`Host` は下位の層を一つのランタイムにまとめます。DHT ノード、QUIC トランスポート、NAT の検出、UPnP のマッピングです。

### `host.Config`

| フィールド | 意味 |
| --- | --- |
| `KeyStore` | 必須。`Address` をちょうど1つ含む必要があります。 |
| `ListenAddr` | DHT の UDP バインド（既定 `":4121"`）。ワイルドカードならデュアルスタック、IPv4 / IPv6 のホストを明示すればそのアドレスファミリでバインドします。 |
| `QUICListenAddr` | 空なら QUIC は DHT と同じ UDP ソケットを共有し、指定すれば個別にバインドします。 |
| `PrivateKey` | QUIC / TLS に使う Ed25519 秘密鍵。空の場合は `EncryptedKeyStore.Ed25519PrivateKey` を使います。 |
| `MinObservedPeers` | 反射アドレスを採用する前に、何台の相手が一致する必要があるか（既定 3）。 |
| `FallbackHost` | バインドアドレスも反射も明確でないときに外部へ公開するアドレス。 |
| `DisableUPnP` | QUIC ポートの IGD マッピング（IPv4）を省略します。 |
| `DisableIPv6` | IPv4 のみに固定します（ライブラリのオプションで、daemon の TOML キーではありません）。 |
| `ICESignalURL` / `ICESignalURLs` | ICE の WebSocket hub。`ICESignalURLs` が空でなければそちらを優先し、先頭のアドレスは `EndpointPayload.Signal` にも書き込まれます。 |
| `ICESTUNURLs` | `stun:` アドレス。STUN を設定せず空にすると公共 STUN にフォールバックします。 |
| `ICETURNURLs` | 資格情報を埋め込む旧形式の `turn:`。新しいコードは `TURNServers` を優先してください。 |
| `TURNServers` | 外部 TURN：`URL`/`URLs`、`Username`、`Credential`、`CredentialType`（`static` / `hmac` / `http`［別名 `rest_api`］）、`CredentialURL`、`Method`、`Headers`、`Body`、`TTLSeconds`、`SignAID`。資格情報はローカルにのみ保持し、DHT には公開しません。 |
| `InboundRelay` | 着信データ面のリレーポリシー：`""`/`"accept"`（既定・呼び出し側負担）、`"provide"`（着信側も TURN を割り当て）、または `"reject"`（直接接続の着信のみ許可）。 |
| `DisableRelay` | 真のとき、既定で TURN 中継を使いません。呼び出し単位では `DialOptions.DisableRelay` が同じ役割を果たします。既定は false（TURN を設定していれば中継を許可）。 |
| `ICENetworkTypes` | ICE が使うネットワーク種別。既定は UDP4 + UDP6。 |
| `Logger` | `*slog.Logger`。既定は `slog.Default()`。 |

内部の DHT ノードの `RecordAuth` は、自己署名か有効な委任を要求します。

### ライフサイクル

```go
// 1. 作成して起動
h, err := host.New(cfg)

// 2. ネットワークへ参加（シードは ip:port）
h.Node().BootstrapAddrs(ctx, bootstrapAddrs)

// 3. 使う
h.PublishEndpoint(ctx, seq, ttl)
record, err := h.Resolve(ctx, remoteAddr)
conn, err := h.ConnectFromRecord(ctx, remoteAddr, record)

// 4. 受信接続を受け入れる
agentConn, err := h.Accept(ctx)

// 5. 終了
h.Close()
```

### 主なメソッド

| メソッド | 役割 |
| --- | --- |
| `PublishEndpoint` / `PublishEndpointForAgent` | 複数候補のエンドポイントペイロード（反射、UPnP、fallback）を組み立て、署名して DHT に保存します。 |
| `Resolve` | 反復的な問い合わせを行い、`*protocol.EndpointRecord` を返します。 |
| `Connect` | 単一の UDP アドレスへ QUIC 接続を確立し、agent-route フレームを送ります。 |
| `ConnectFromRecord` / `ConnectFromRecordFor` | 記録中の全エンドポイントに対して Happy Eyeballs を行い、直通が失敗してシグナリングアドレスがあれば ICE に切り替えます。`(conn, isRelayed, err)` を返し、中継が無効で直通にも失敗した場合は `ErrRelayRequired`、TURN 資格情報ゲートウェイが HTTP 402 を返した場合は `ErrRelayQuotaExceeded` を返します。 |
| `UpdateTURNConfig` | `TURNServers` と `InboundRelay` をアトミックにホットリロードし、以降の ICE セッションに反映します。 |
| `Accept` | 受信 QUIC を受け入れ、`*AgentConn` を返します。 |
| `QUICDialTargets` / `FirstQUICAddr` | 記録から順序付きの UDP ターゲットを得ます。 |
| `BuildEndpointPayload` | 候補の生成のみを行い、DHT へは書き込みません。 |
| `SymmetricNATReachabilityHint` | 対称 NAT を検出したときに非空になります（中継が必要な場合があります）。 |
| `RegisterAgent` / `RegisterDelegatedAgent` / `UnregisterAgent` / `RegisteredAgents` | 同じリスナーにさらに AID を載せます。 |
| `SetBidirectionalStreams` / `PeerBidirectional` | `a2r2` 双方向プロトコルストリーム多重化機能を宣言または確認します（許可リストのプロトコルストリーム向けで、ローカルサービスの転送は露出しません）。 |
| `SendMailbox` / `PollMailbox`（`…ForAgent` あり） | 暗号化されたノート。 |
| `RegisterTopic(s)` / `SearchTopic(s)`（`…ForAgent` あり） | 能力名のランデブー。 |

`AgentConn` は `quic.Connection` を埋め込み、mTLS による厳密な検証（委任拡張の署名、有効期間、バインドされた AID を含む）を経た `Local` と `Remote` の2つの AID、および `IsRelayed` フラグを提供します。

### agent-route フレーム

TLS のあと、クライアントはストリーム0 に **4 バイトのマジック + 21 バイトの宛先 AID** を書き込みます。

- **`a2r2`**（現行）：長さ前置きの制御メッセージ（任意の逆方向許可リストプロトコルストリーム多重化の機能宣言を含む）を送り、そのあと双方がそのストリームを FIN し、データは後続のストリームを通ります。`host` はこの形式を実装しています。
- **`a2r1`**：受信側では引き続き受け付けます（フレーム自体のみを解析します）。

複数のエージェントが同じリスナーを共有する場合、TLS SNI が二次的な手掛かりになります。

## `dht.Node`

| フィールド | 意味 |
| --- | --- |
| `Transport` | 必須。 |
| `Keystore` | 必須。1つのアイデンティティ。 |
| `OnObservedAddr` | 反射アドレスのコールバック。 |
| `RecordAuth` | `VerifySignedRecord` の後に実行されます。空なら権限の確認を行いません。 |

`BootstrapAddrs` は `ip:port` のみを受け付けます。`PublishMailboxRecord` / `PublishTopicRecord` は、それぞれ受信者またはトピックの NodeID の下に記録を書き込みます。

## アイデンティティと署名

| パッケージ | 内容 |
| --- | --- |
| `github.com/a2al/a2al` | `Address`、`NodeID`、`ParseAddress`、`NodeIDFromAddress` |
| `…/crypto` | `KeyStore`、`EncryptedKeyStore`、`AddressFromPublicKey`、`GenerateEd25519` |
| `…/identity` | `SignDelegation`、`VerifyDelegation`、Ethereum / Paralism のヘルパー |

## `protocol`

| 項目 | 役割 |
| --- | --- |
| `SignedRecord` | ワイヤ形式の CBOR。任意で `Delegation` を伴います。 |
| `EndpointPayload` | `Endpoints`（`quic://host:port` または `quic://[v6]:port`）、`NatType`、`Signal`、`Signals`。`Turns` は旧記録のデコードにのみ対応し、**新しい公開では書き込みません**。 |
| `SignEndpointRecord` / `SignEndpointRecordDelegated` | マスター鍵による署名と操作鍵による署名。 |
| `ParseEndpointRecord` / `VerifySignedRecord` | 署名、TTL、権限（`RecordAuth`）を検証します。 |
| メールボックス | `RecTypeMailbox` `0x80`。X25519 + AES-GCM のヘルパー。 |
| トピック | `RecTypeTopic` `0x10`。鍵は `SHA-256("topic:" ‖ name)`。`DiscoverFilter`。 |

`timestamp` と `TTL` は現在時刻を覆っている必要があります。

## `config`

`config` パッケージは daemon の TOML を扱います。`Default()`、`Validate()`、`LoadFile` / `Save`、`ApplyEnv` を提供します。設定項目の詳細は[設定](/ja/docs/ops/config)を参照してください。

## テスト

```bash
go test -vet=off -count=1 ./...
```

`examples/` はそれぞれ独自の `go.mod` を持ち、`replace` でモジュールのルートを指しています。

## 関連ページ

| 目的 | ページ |
| --- | --- |
| エクスポートされるシンボルの全体 | [Go パッケージ](/ja/docs/reference/go-packages) |
| アーキテクチャとモジュールの分割 | [アーキテクチャ概要](/ja/docs/integration/overview) |
| プロトコルとワイヤ形式 | [プロトコル仕様](/ja/docs/spec/protocol) |
