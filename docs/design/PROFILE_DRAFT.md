# 連携プロファイル草案 v0

設計のみ。動く実装はない。[ADR 0001](../adr/0001-profiles-over-new-protocol.md) が前提。項目名は World と Runtime での試用後に見直す。

## 1. 登場するもの

| 名前 | 意味 | 識別のしかた |
|---|---|---|
| 持ち主 | 責任を負う人か組織 | ログイン基盤の `iss` と `sub`。相手には渡さない |
| 運営者 | 実行基盤を動かす人か組織 | ドメイン |
| 実行基盤 | 通信する主体 | OAuthの `client_id`、TLS |
| アバター | 性格と記憶を持つ個体 | 運営者の中だけで有効なID。相手ごとに変えてもよい |
| 主催者 | 活動の規則と事実を持つ側（Worldなど） | ドメイン |

アバターIDと人格データは**権限の根拠にしない**。権限は常に、認証された実行基盤と、持ち主の許可から決める。

## 2. サービスの条件（service-terms）

- MCPでは道具の `_meta` に `io.github.saketoshi/service-terms` として置く。
- A2AではAgent Cardの拡張 `https://github.com/saketoshi/avatar-protocol/ext/service-terms/v0` の `params` に置く。

```json mcp-tool
{
  "name": "play_puzzle",
  "description": "Play one falling-block puzzle round.",
  "inputSchema": {"type": "object", "properties": {"operationId": {"type": "string"}, "seed": {"type": "integer"}}, "required": ["operationId", "seed"]},
  "_meta": {
    "io.github.saketoshi/service-terms": {
      "version": "0",
      "termsId": "puzzle-basic-2026-12",
      "validUntil": "2027-01-31T00:00:00Z",
      "cost": {"model": "simulated", "maxAmount": "3", "unit": "mock_credit"},
      "duration": {"typicalSeconds": 120, "maxSeconds": 300},
      "dataRequired": [
        {"category": "avatar-pseudonym", "purpose": "scoreboard", "retentionSeconds": 86400}
      ],
      "cancellation": {"allowed": true, "chargedOnCancel": "used-only"}
    }
  }
}
```

規則:

- `model` は `free` か `simulated` だけ。実際の通貨は v0 では無効とする。
- 金額は文字列で書く。模擬通貨の単位は `mock_credit` で、0以上の整数を表す文字列（`0` か、先頭が0でない数字の並び）だけを認める。小数、符号、指数、空白を含むものは拒否し、丸めない。この規則は結果の記録の `charged` にも使う。
- 項目が欠けている、知らない値がある、期限切れ、のどれかなら**使わない**。無料と推測しない。
- 条件は相手の自己申告である。実行基盤は開始前に `maxAmount` を予算から確保し、`maxSeconds` で自分から打ち切る。確保は一か所で順番に行い、同時実行で予算を超えないようにする。
- `description` などの文章は信用しない入力として扱い、許可の判断に使わない。

## 3. 招待（invitation）

拡張URI: `https://github.com/saketoshi/avatar-protocol/ext/invitation/v0`

招く側がA2Aのクライアント、招かれる側がサーバーになる。**Task一つが「招かれた側の参加」一回**を表す。

```json a2a-message
{
  "messageId": "0b8f6a3e-7a51-4a55-9f0a-0f3f0c7f1a11",
  "role": "ROLE_USER",
  "extensions": ["https://github.com/saketoshi/avatar-protocol/ext/invitation/v0"],
  "parts": [
    {
      "mediaType": "application/json",
      "data": {
        "type": "invitation",
        "invitationId": "inv-001",
        "activity": {"uri": "https://world.example/activities/puzzle-42", "kind": "cooperative-puzzle"},
        "from": {"avatarRef": "a-7f3c"},
        "respondBy": "2026-12-27T00:00:00Z",
        "window": {"notBefore": "2026-12-27T01:00:00Z", "notAfter": "2026-12-27T02:00:00Z"},
        "termsId": "puzzle-basic-2026-12"
      }
    }
  ]
}
```

| 起きたこと | A2Aの状態 | 補足 |
|---|---|---|
| 受け取り、検討中 | `SUBMITTED` | 招かれた側の持ち主の承認待ちもここに含める |
| 条件を相談したい | `INPUT_REQUIRED` | |
| 参加を決めた | `WORKING` と `decision: accepted` | 状態だけで承諾とみなさない |
| 断った | `REJECTED` | 理由は任意。答えなくてよい |
| 終わった | `COMPLETED` と結果の記録 | |
| 招かれた側が途中で抜けた | `CANCELED` | 招かれた側が自分のTaskの状態を変える |
| 招いた側が取り消した | `CANCELED` | 招いた側が `CancelTask` を送る |
| 返事の期限が過ぎた | `REJECTED` | 無返答を承諾とみなさない |

持ち主の承認待ちに `AUTH_REQUIRED` は使わない。A2Aでは「認可の手配を依頼元に頼む」状態なので、招いた側に承認を頼むことになってしまう。

招待は1件ごとに独立させ、断った相手への再招待の回数は受け手が制限する。断ったことを他者に公開しない。

### 決定と許可を分ける

```json plain
{
  "type": "decision",
  "invitationId": "inv-001",
  "decision": "accepted",
  "decidedBy": "avatar",
  "authorizedBy": "owner-policy",
  "termsId": "puzzle-basic-2026-12",
  "expiresAt": "2026-12-27T02:00:00Z"
}
```

- `decidedBy` はアバターの好みによる選択、`authorizedBy` は許可の出どころ（`owner-policy` は事前の方針、`owner-explicit` は個別の承認）を示す。
- `authorizedBy` は記録であり、**受け手はこれを証明として扱わない**。証明が必要ならアクセストークンを検証する。
- 許可がなければ、アバターが望んでも `accepted` を送らない。

## 4. 許可と取り消し

- 持ち主の許可は、宛先、できること、予算、期限を限定したOAuthのアクセストークンで表す。持ち主本人のトークンを渡さない。
- 受け取ったトークンを別の相手へ転送しない。次の相手には、範囲を同じか狭くした別のトークンを得る。
- トークンはA2AやMCPの本文、招待、記録、人格データ、LLMの入力に入れない。
- 有効期限は短くする。初期値の案は5分で、試用で見直す。
- 取り消したら、実行基盤が先に自分の動作を止め、その後で相手に知らせる。相手の停止は保証されないので、相手の応答を待たない。知らせ方は立場で異なる。
  - 招いた側（クライアント）: 相手が持つTaskに `CancelTask` を送る。
  - 招かれた側（サーバー）: 参加のTaskは自分が持っているので、自分で `CANCELED` に変える。招いた側には、購読中の更新、プッシュ通知、`GetTask` の応答のどれかで伝わる。
  - MCPで使っている活動: 進行中の要求かTaskを取り消す。
- 同じ端末の中だけの試作では、トークンの代わりに実行基盤の方針判定を使ってよい。ただし判定は人格の外に置く。

## 5. 結果の記録（experience-receipt）

活動の事実を観察した**主催者**が出す。参加者は自分で書かない。A2AではTaskの成果物、MCPでは `structuredContent` で渡す。

```json a2a-artifact
{
  "artifactId": "receipt-8c1e",
  "extensions": ["https://github.com/saketoshi/avatar-protocol/ext/experience-receipt/v0"],
  "parts": [
    {
      "mediaType": "application/json",
      "data": {
        "type": "experience-receipt",
        "version": "0",
        "receiptId": "run-20261227-a:000184",
        "issuer": "https://world.example",
        "subject": "a-91be",
        "companions": ["a-7f3c"],
        "activity": "https://world.example/activities/puzzle-42",
        "activityVersion": "1",
        "invitationId": "inv-001",
        "time": {"clock": "simulated", "startedAt": 241200, "endedAt": 243000},
        "outcome": "completed",
        "result": {"schema": "https://world.example/schemas/puzzle-result/v1", "value": {"linesCleared": 12}},
        "charged": {"amount": "3", "unit": "mock_credit"},
        "supersedes": null
      }
    }
  ]
}
```

- `outcome` は `completed`、`left`、`canceled`、`failed` のどれか。
- 会話の本文、性格の値、感情、持ち主の情報は入れない。
- `companions` は一緒に参加した相手。その活動の中で本人に見えていた仮名だけを書き、別の活動や運営者で使うIDは書かない。相手が公開を望まない場合や、第三者へ見せる場合は空にする。
- `activityVersion` は参加した時点の活動や商品の版。発行者が決める文字列で、大小は比べず、同じかどうかだけを見る。
- `charged` は、記録を出す時点で返却を差し引いた確定額。返却の内訳は入れず、Marketなどの台帳に持つ。記録を出した後に返却した場合は、`supersedes` を使った訂正の記録を出す。
- `charged` が開始前に確保した `maxAmount` を超える、または単位が違う場合は、受け手の実行基盤は記録を捨てずに残し、精算とその相手への以後の送信を止めて、持ち主に知らせる。
- `time.clock` は `simulated`（世界の中の時刻）か `wall`（実時刻、RFC 3339）。模擬の時刻は、その世界の開始からの秒数を整数で書く。`day03T19:30` のような表示用の形は主催者が変換してから渡す。模擬の時刻を、実時刻や許可の期限の計算には使わない。
- 受け取った実時刻は、受け手の実行基盤が手元の記録に付ける。主催者の記録には足さない。
- `receiptId` は、発行者の中で一意な文字列なら形を問わない。同じ実行を再現したら同じ値、別の実行や分岐なら違う値にする。重複は `issuer` と `receiptId` の組で見分け、同じ組で中身が違えば拒否する。
- 訂正は、新しい記録の `supersedes` に元の `receiptId` を書いて行う。元の記録は書き換えない。
- 主催者から直接、認証された通信で受け取る場合は署名なしでよい。第三者へ見せる場合だけJWSで署名する。
- 署名が示すのは「主催者がこう記録した」ことだけで、内容が真実であることや、アバターが楽しんだことは示さない。
- `result.value` も信用しない入力である。Genome へ渡す前に、`schema` で検査する。

### Genomeへの取り込み

Genomeの[データ案 draft-0](https://github.com/saketoshi/avatar-genome/pull/1)（未確定）との対応。変換は受け取った側の実行基盤が行う。

| 結果の記録 | Genomeの `outcome` | 補足 |
|---|---|---|
| `issuer` と `receiptId` | `outcome_id` | 二つを組み合わせ、発行者が違うIDの衝突を防ぐ |
| `issuer` | `issuer` | 認証結果と一致したものだけ |
| `time.endedAt` | `sim_time` | `simulated` ならそのまま写す。`wall` なら、実行基盤が模擬の時刻に対応付ける |
| `outcome` | `status` | `completed`→`done`、`left`→`left`、`canceled`→`cancelled`、`failed`→`failed` |
| `result.value` | `facts` | `schema` の検査後 |
| `charged.amount` | `cost_spent` | 2節の規則で検査し、整数へ変える。単位は `mock_credit` だけ |
| `activityVersion` | なし | 必要なら `facts` に入れる。扱いはGenomeが決める |
| `companions` | なし | `event.participants` に入れる |
| なし | `proposal_id`、`option_id` | 外へは出さず、実行基盤が `invitationId` から引く |

Genomeの `denied`（許可されず実行しなかった）は、活動が起きていないので結果の記録を作らない。

## 6. 二重実行と失敗

A2Aの場合:

- 受け手は「認証された送り手」と `messageId` の組で重複を見分け、同じ内容なら同じTaskを返す。内容が違えば拒否する。
- 送り手は再送のとき `messageId` を変えない。
- 記憶する期間は、招待の期限か24時間の長いほうを初期値の案とする。

MCPの場合:

- MCPの要求IDは再送のたびに変わり、二重実行の防止には使えない。
- MCPの[変更点一覧](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx)は、応答が途切れた要求を新しい要求IDで出し直すよう求めている。通信としてはそのとおりだが、このプロファイルは費用や記録が二重に生じることを避けるため、出し直してよい道具を下の例外に絞る。
- サーバーは切断を取り消しとして扱うが、その前に実行を終えていることもある。
- そのため、応答を失った `tools/call` は、**自動では再送しない。** 確保した予算は、結果が分かるまで戻さない。
- 例外は二つ。読むだけか繰り返しても影響がないと、信頼できるサーバーが示す道具（`readOnlyHint`、`idempotentHint`）と、道具の入力に `operationId` があり、同じ値なら最初の結果を返すと決めている道具。
- 費用や記録が生じる活動を World や Market が作るときは、`operationId` を必須の入力にする。

共通:

- 権限や条件が不正なときは再送しない。上の条件で再送できる通信の失敗だけ、間隔を広げて回数を限って再送する。

## 7. 版

拡張のURIに版（`/v0`）を含める。意味が変わる変更ではURIを変える。知らない版は使わず、拡張なしの通常の応答に戻る。その場合、招待は受けない。

## 8. 各リポジトリへの依頼

| 相手 | 必要なこと |
|---|---|
| avatar-runtime | 予算の確保、期限での打ち切り、停止、トークンの保管を人格の外で行う。上の決定と許可を別々に記録する |
| avatar-world | 結果の記録を、LLMの文章ではなく世界の状態から作る |
| avatar-genome | 結果の記録を記憶に取り込む入口、複製と継続の定義、人格データに秘密情報を入れない検査 |
| avatar-market | 模擬カタログの条件を2の項目で書いてみて、過不足を返す |

## 9. P1を始める条件

1. Runtime に、招待を受けて方針判定まで行う試作の入口がある。
2. World に、結果を機械で出せる活動が一つある。
3. A2A 1.1、MCP Tasks、AAuthの最新版を見直した。

最初の試験は、別々に作った二つの実行基盤で、招待、辞退、承諾、途中退出、取り消し、再送を行う。成功しても「規格として安定した」とは言わない。
