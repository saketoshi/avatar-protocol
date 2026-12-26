# 既存規格の比較（P0）

調査日: 2026-12-26。各仕様は下表の版の原文を読んで確認した。例外は最後の「確認できていないこと」に書いた。

## 結論

- アバター同士のやり取りは **A2A**、アバターがサービスや遊びを使うときは **MCP** で足りる。新しい通信規格は作らない。
- **WebMCP** は、人とAIがブラウザの画面を共有する場面を中心にした規格。ブラウザ画面のない完全自律の用途は対象外と明記している。
- **AP2** は支払いの規格で、初期範囲では使わない。ただし「許可の範囲を機械で確かめ、結果に受領書を返す」という考え方は参考になる。
- 身元と委任は OAuth 系の既存規格を使う。AIエージェント向けのまとめ（AIMS、AAuth）はどちらも草案なので、依存せず追跡する。

## 1. 中心になる4規格

| | MCP | A2A | WebMCP | AP2 |
|---|---|---|---|---|
| 役割 | AIが道具やデータを使う | エージェント同士が仕事を頼む | Webページがブラウザ内のAIに道具を見せる | エージェントによる支払いの許可と証拠 |
| 確認した版 | [2026-07-28](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx) | [v1.0.1](https://github.com/a2aproject/A2A/blob/main/CHANGELOG.md)（2026-05-26）。v1.1.0-rcあり | [Community Group草案](https://github.com/webmachinelearning/webmcp)（`33c77fa`、2026-12-23） | [v0.2.0](https://github.com/google-agentic-commerce/AP2/blob/main/CHANGELOG.md)（2026-04-28） |
| 成熟度 | 正式版。本体仕様の機能は、廃止まで原則12か月以上の猶予がある（重大な脆弱性では90日まで短縮できる）。拡張は対象外 | 正式版。ただし公式に昇格した拡張はまだ0件 | 草案。W3C標準ではない | 1.0前。標準化は [FIDO Alliance](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/) に移った |
| 実装 | 公式SDK多数（Pythonは2.4.1で確認） | 公式SDKは Python、Go、JS、Java、.NET、Rust（Pythonは1.4.1で確認） | Chrome 149とEdge 150で試験提供。Opera、ChatGPTデスクトップ版が対応（[実装状況](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md)） | 参照実装あり |
| ライセンス | MITからApache-2.0へ移行中。仕様への新しい寄稿もApache-2.0。仕様を除く文書はCC-BY-4.0 | Apache-2.0 | W3C Software and Document License | Apache-2.0 |
| 本プロジェクトでの扱い | **採用**（アバター→サービス） | **採用**（アバター↔アバター） | 保留（人向け画面を作るときだけ） | 対象外（考え方だけ参照） |

### MCP: 今回の設計に効く点

- 2026-07-28版で接続の状態管理がなくなり、要求ごとに版と能力を送る方式になった。旧版（2025-11-25以前）の知識で設計すると食い違う。
- 長い処理は本体から外れ、[Tasks拡張](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2663-tasks-extension.md)（Beta）になった。取り消しは「協力ベース」で、サーバーに止める義務はない。
- 外部の出来事で起動する [Events拡張](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md)（Beta）ができた。新着記事や招待の通知に使える。
- 独自の情報は `_meta` に置ける。道具の注釈は、信頼できるサーバーのもの以外は信用してはならないと定めている。
- 道具の定義に、費用、所要時間、解約条件の欄はない（スキーマを検索して確認）。

### A2A: 今回の設計に効く点

- 仕事（Task）には、受付、作業中、入力待ち、認可待ち、完了、失敗、取り消し、**拒否** の状態がある。招待と辞退はこの状態で表せる。
- 認可待ち（`AUTH_REQUIRED`）で得た認可について、範囲、表現、有効期間、取り消しの意味は「**定義しない**」と明記している（[仕様](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) 7.6.4）。
- 誰の代理で動いているかを示す欄は、本体にはない（[第三者の分析](https://insights.bostonidentity.com/research/a2a-protocol-2026-05-28-a2a-protocol)も同じ指摘）。
- `messageId` は必須だが、それを使った重複の検出は任意（3.3.1）。
- Agent Cardには署名を付けられる。
- 拡張はURIで識別し、誰でも定義できる（[拡張の説明](https://github.com/a2aproject/A2A/blob/main/docs/topics/extensions.md)）。
- 関連する実験段階の拡張: [CRATB-Auth](https://github.com/a2aproject/experimental-ext-cratb-auth)（責任者と結び付いた身元証明）、[Structured Input](https://github.com/a2aproject/experimental-ext-structured-input)（型付きの追加入力）、[OID4VP In-Task Authorization](https://github.com/a2aproject/experimental-ext-oid4vp-auth)（認可待ちの間の証明の受け渡し。上の空白に最も近い）。

### WebMCP: 採用しない理由

[説明書](https://github.com/webmachinelearning/webmcp/blob/main/README.md)の「対象外」に、ブラウザ画面のない完全自律の処理と、サーバー側連携の置き換えが挙げられている。一方、人向けに用意した道具をヘッドレスで使うことは目標に含まれる。サーバー同士でつなぐ今回の用途にはMCPのほうが合うため、採用しない。人が一緒に見る画面を World や Market が作る段階になったら再検討する。

### AP2: 借りる考え方

- 利用者が確認した内容に署名し、使える条件を機械で検査できる形で付ける。**知らない条件は不合格**として扱う。
- 検証した側が、成功でも失敗でも署名付きの受領書を返す。
- 許可を出す画面は、AIではない決まった処理で動かす。
- 支払いの許可は、性格や一般の行動の許可を意味しない。

## 2. 身元と委任

| 規格 | 状態（確認日時点） | 使いどころ |
|---|---|---|
| OAuth 2.0系（RFC 8693、8707、9396、9449、9700） | RFCとして発行済み | 委任、宛先の限定、細かい権限、盗用対策。**これを基礎にする** |
| [AIMS](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/)（draft-ietf-wimse-aims-01） | IETF WG草案、情報提供目的。2026-11-02付 | 既存規格の組み合わせ方。画面での確認だけでは認可にならない、LLMに資格情報を触らせない、監査の最低7項目など、実行基盤の指針になる |
| [AAuth Protocol 1.0 draft 00](https://openid.net/specs/aauth-protocol-1_0.html) | OpenID Foundation WG草案。2026-12-06付 | 人が選んだサーバーが、組織をまたぐ許可をまとめて扱う。方向は近いが、移管直後で変わりやすい |
| [ID-JAG](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/) | IETF WG草案 | 組織のログイン基盤による一括管理。MCPの[企業向け認可拡張](https://github.com/modelcontextprotocol/ext-auth)が使っている |
| [Delegate SD-JWT](https://datatracker.ietf.org/doc/draft-ietf-oauth-delegate-sd-jwt/) | IETF WG草案 -00 | 許可の連鎖の証明。個人が取り消しを広く知らせるのは難しいと自ら認め、短い有効期限を勧めている |
| SSF / CAEP / RISC 1.0、AuthZEN 1.0 | OpenIDの最終仕様 | 取り消しの通知、方針判定の問い合わせ |

一覧の出発点には [Agent Identity Standards Map 2026](https://startwithidentity.com/reports/agent-identity-standards-map-2026/)（2026-10-30時点）を使った。

**重要な空白:** AIMSの識別子は、一つの管理範囲の中で一意と定義される。AAuthの識別子は提供者のドメインに結び付く。どちらも、アバターが別の運営者へ引っ越したときに「同じ個体」であり続ける方法を定めていない。

## 3. 人格と記憶の持ち運び

| 形式 | 版と状態 | 評価 |
|---|---|---|
| [Agent File (.af)](https://github.com/letta-ai/agent-file) | Apache-2.0。更新中 | Letta向け。設定と記憶を一つにまとめる。書き出すとき秘密情報を空にする点は参考になる。長期記憶の一部（Passages）は未対応 |
| [Character Card V3](https://github.com/kwaroran/character-card-spec-v3) | MIT系。最終更新2024-07 | 会話キャラクターの交換用。画像にJSONを埋める。変化の履歴や根拠は対象外 |
| [Soul Spec](https://github.com/clawsouls/soulspec) | v0.5、コードはApache-2.0 | 文章ファイル中心の人格配布。主に一社が主導 |
| [Soul Protocol](https://github.com/sshekhar563/soul-protocol) | v0.4.0、MIT | 性格5因子、価値観、記憶、変化、署名付き履歴まで含み、内容はGenomeに最も近い。普及は確認できていない |
| [AI Catalog](https://github.com/Agent-Card/ai-catalog) | v0.9（1.0の候補版） | 人格の形式ではなく、A2AやMCPの部品を一覧で公開し、出どころを署名で示す仕組み |

どれも事実上の標準ではない。中身の形式を決めるのは avatar-genome の担当で、本リポジトリは運び方だけを扱う。Soul Protocol は Genome 側で比較対象に入れるとよい。

## 4. 商取引の規格に既にあるもの

- [UCP](https://github.com/Universal-Commerce-Protocol/ucp)（2026-08-25版）: 価格、返品と保証の条件（種類と説明文）、データ利用と連絡への購入者の同意。定期購入の更新と解約条件は、この版にはなく、次版の草案（main）にある。
- [ACP（Agentic Commerce Protocol）](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol)（2026-04-17版）: 決済手続き、取り消し理由の伝達。
- [x402](https://github.com/x402-foundation/x402): HTTP上の支払い。署名付きの提示と受領の拡張がある。

これらは「人のために物を買う」ための規格で、「アバター自身が体験を使う」ことは扱わない。Market が実際の売買へ進む段階では、独自項目ではなくUCPへの対応付けを先に検討する。

## 5. 結果の記録と同意の記録

- 行動の署名付き記録は個人提出の草案が乱立している。例: [ACTA receipts](https://datatracker.ietf.org/doc/draft-farley-acta-signed-receipts/)（-04）、[Agent Audit Record](https://datatracker.ietf.org/doc/draft-gilda-audit-agent-audit-record/)（-04）。IETFの承認を受けたものではない。どれかに決めるのは早い。
- 「記録は行動した本人ではなく、受け手が書くべき」という[提案](https://arxiv.org/html/2606.04193v1)（査読前の論文）は、World の「事実はLLMの語りではなく世界が決める」という方針と合う。
- 人の個人データへの同意には [ISO/IEC TS 27560をDPVで表す手引き](https://w3c-cg.github.io/dpv/guides/consent-27560.html)がある。W3C標準ではなくCommunity Groupの報告書。合成データだけを使う間は不要。

## 確認できていないこと

- 各SDKを使った実際の相互接続は試していない。確認したのは文書とスキーマ、文書中の例の形式だけ。
- AAuth 1.0は通読していない。全文を語句で検索し、提供者を替えても同じ個体と示す手順は見つからなかった。
- ACTA、ID-JAG、SSF、AuthZENは、本文を通読せず概要と状態だけを確認した。
- RFC本文は今回読み直していない。
- OASF（AGNTCY、v1.2.0）は、存在と更新状況だけを確認した。
- 計画書のロードマップにある「ACP」は、Agentic Commerce Protocol と Agent Communication Protocol のどちらを指すか書かれていない。
