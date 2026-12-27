# verify_p06：Part 6「データの流れを設計する」の事実の確かめ直し

確認日：2026-11-18。書籍は `research/books/text/<ISBN>.txt` の該当ページの本文を読んで確かめた（印刷ページは区切り行とページ柱の数字で確認）。Web は該当 URL を取得して確かめた。取得は 2 通りで、(a) ページ本文がそのまま返ったもの（AWS・Microsoft Learn）、(b) 取得ツールが該当箇所を抜き出して返したもの（PostgreSQL・Debezium・Kafka・microservices.io・Zalando・Meta）。(b) は表の「確かめ方」に「抜き出しで確認」と書く。

略号：DDIA＝『データ指向アプリケーションデザイン 第2版』（0180-2）、HP＝『ソフトウェアアーキテクチャ・ハードパーツ』（0006-5）、DM＝『大規模データ管理 第2版』（0071-3）。

書籍の記述の内容は、2026-12-27 に省いた。場所（題と頁）、一致したか、どう直したかだけを残している。

| スライドの題 | 事実 | 出典（URL か書籍ページ） | 確かめ方 | 結果 |
| --- | --- | --- | --- | --- |
| データの流れは 3 つの形に分けて考える | （書籍の記述） | DDIA 5.2 p.171〜172、まとめ p.186 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA p.171 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 5.2.1 p.172 | 書籍本文で確認 | 一致 |
| 同上／分散モノリスの兆候 | 共有 DB は開発時の結合（スキーマ変更の調整）と実行時の結合（長いトランザクションがほかの表をロック）を生む。DB の変更は後方互換であること、ホットテーブルを避けることが条件 | https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/shared-database.html | 本文確認 | 一致。ページに発行日の表示は無い（「2026-11 確認」と書いた） |
| 同上／分散モノリスの兆候 | 「2 つのサービスはデータストアを共有すべきでない」。同じ物理 DB サーバーの共有は安全で、問題は同じスキーマ・同じ表の読み書き。イベントのスキーマを公開する。絶えずやり取りする 2 つのサービスは境界の引き直しを検討。ms.date 2022-07-26 | https://learn.microsoft.com/en-us/azure/architecture/microservices/design/data-considerations | 本文確認 | 一致 |
| 同上／分散モノリスの兆候 | 同期呼び出しの連鎖は「anti-pattern」と図 4-15 の説明にある。連鎖の 1 つが遅いと全体に響く。ms.date 2020-01-30 | https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/communication-in-microservice-architecture | 本文確認 | 一致 |
| コピーを読むか、正を直接呼ぶかを先に決める | （書籍の記述） | DM 7.1.2〜7.1.3 p.197〜199 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DM 7.1.4 p.200〜201 | 書籍本文で確認 | 一致 |
| 同上 | 「日次でよい → バッチ、1 分以内 → イベント」という対応づけ | （下書きの案） | 書籍本文で確認 | 載せるのをやめた。本書は遅延の例を挙げるだけで、運び方への 1 対 1 の対応は書いていない |
| 同上 | 同期の API でも最新とは限らない | 一次資料なし | — | 「本ガイドの考え」の注記にした（Part 8・9 を参照） |
| 別のサービスのデータが要るとき、選択肢は 4 つ | （書籍の記述） | HP 10 章 p.285〜295（表 10-1 p.286、10-2 p.288、10-3 p.293、10-4 p.295） | 書籍本文で確認 | 一致。レイテンシーの数値（30〜300ms など）は目安なので載せなかった |
| 同上 | （書籍の記述） | HP p.287、p.294 | 書籍本文で確認 | 一致（ノートのみ） |
| 二重書き込み：アプリが 2 つのシステムへ別々に書く | （書籍の記述） | DDIA 12.2.1 p.497 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA p.498 | 書籍本文で確認 | 一致 |
| 同上 | AWS の定義（アプリが 2 つの異なるシステムに書く。片方の失敗で不整合） | https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html | 本文確認 | 一致 |
| 二重書き込みの不整合は 2 つの型で起きる | （書籍の記述） | DDIA p.498（図 12-4 の説明） | 書籍本文で確認 | 一致。図は転載せず、宅配注文の例の表に作り直した |
| 同上 | DB 成功・通知失敗で下流が変更を知らない／DB 失敗・通知送信でデータが壊れうる | AWS Transactional outbox（Motivation） | 本文確認 | 一致 |
| 同上 | 「書く順を変えても、トランザクションで包んでも直らない」 | Confluent のブログ（ノート [21]） | 開いていない | 載せるのをやめた（ベンダーのブログで、今回は確かめていない） |
| 順序を決める場所を 1 つにし、ほかはログを読む | （書籍の記述） | DDIA 12.2.2・12.2.2.1 p.499〜500 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 12.1.2 p.492〜493 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 12.1.2.6 p.496 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 13.2.2.3 p.550 | 書籍本文で確認 | 一致 |
| アウトボックス：2 つの書き込みを 1 つの DB に畳む | （書籍の記述） | DDIA 12.2.2.5 p.504 | 書籍本文で確認 | 一致 |
| 同上 | 同じトランザクションで業務の表とアウトボックスの表を更新し、別のサービスが読んで送る。失敗すれば全体がロールバック | AWS Transactional outbox | 本文確認 | 一致 |
| アウトボックスの運び方は 2 つ：ポーリングと CDC | AWS の実装例：アウトボックス表を定期的に読み（ID 順）、SQS へ送り、成功したら行を消す。コミット済みの行だけが見える。重複しうるので受け手を冪等に。もう 1 つの例は CDC（DynamoDB Streams） | AWS Transactional outbox | 本文確認 | 一致 |
| 同上 | Polling publisher の利点「どの SQL DB でも動く」、欠点「順序どおりの発行が難しい」。サイトは Chris Richardson 個人 | https://microservices.io/patterns/data/polling-publisher.html | 抜き出しで確認 | 一致。「個人サイト」と明記 |
| 同上 | Outbox Event Router（Debezium 3.7）：既定のキーは aggregateid、イベントの id をヘッダーに出し重複の除去に使える、アウトボックス表の DELETE は自動で除外 | https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html | 抜き出しで確認 | 一致 |
| 同上 | 「挿入した行をすぐ消してよい」（ノート 02 の 3.2） | 同上 | 抜き出しで確認 | 載せるのをやめた。文書は DELETE を除外すると書くだけで、すぐ消すことを勧める記述は確認できなかった |
| 同上 | 連番順のポーリングが行を読み飛ばす | 一次資料なし | — | 事実としては書かず、「題材 A で実測する」とした |
| CDC のしくみ：WAL を論理デコードして流す | 論理デコードの前に wal_level を logical に | https://www.postgresql.org/docs/18/logicaldecoding-example.html（47.1） | 抜き出しで確認 | 一致 |
| 同上 | plugin.name の既定は decoderbufs（値は decoderbufs と pgoutput） | https://debezium.io/documentation/reference/stable/connectors/postgresql.html | 設定表の行を取得して確認 | 一致（ノート 02 の 9 節 4 の「要再確認」を解消） |
| 同上 | publication.autocreate.mode の既定は all_tables（無ければ全テーブルの publication を作る）。filtered が勧められる場面がある | 同上 | 設定表の行を取得して確認 | 一致 |
| 同上 | heartbeat.interval.ms の既定は 0（送らない）。更新の少ない表・DB では位置を確認応答できず WAL が残る | 同上 | 設定表の行を取得して確認 | 一致 |
| 同上 | slot.failover の既定は false。PostgreSQL 16 以前では作らない | 同上 | 設定表の行を取得して確認 | 一致 |
| 同上 | 3.7 系の最新は 3.7.1.Final（2026-11-06）。試験済みの PostgreSQL は 14〜18。Kafka Connect 3.1 以降 | https://debezium.io/releases/3.7/ | 抜き出しで確認 | 一致 |
| 同上 | pgoutput は「PostgreSQL 10 以降に同梱」 | （ノート 02） | 今回は確かめていない | 載せるのをやめた（「pgoutput を使うなら明示」とだけ書いた） |
| 同上 | snapshot.mode の既定は initial | （ノート 02） | 今回は確かめていない | 載せるのをやめた |
| 同上 | （書籍の記述） | DDIA p.499〜500 | 書籍本文で確認 | 一致 |
| どの方式も既定は「少なくとも 1 回」 | スロットは通常 1 回だけ出す。位置の保存はチェックポイント時だけで、クラッシュ後は前の LSN に戻り送り直す。重複の害を避けるのはクライアントの責任 | https://www.postgresql.org/docs/18/logicaldecoding-explanation.html（47.2.2） | 抜き出しで確認 | 一致 |
| 同上 | Kafka Connect が異常終了すると、最後に記録したオフセットから再開し、直前のイベントを出し直しうる | Debezium 3.7 PostgreSQL コネクタ文書（Kafka Connect process crashes） | 該当節を取得して確認 | 一致 |
| 同上 | 中継が重複して送ることがあるので、受け手を冪等に | AWS Transactional outbox（Issues and considerations） | 本文確認 | 一致 |
| 同上 | Kafka は既定で at-least-once。ほかの宛先との exactly-once は相手側の協力が要る | https://kafka.apache.org/44/design/design/ | 抜き出しで確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 12.1.2.3 p.494 | 書籍本文で確認 | 一致 |
| 同上 | Debezium の文書が「障害のあとは少なくとも 1 回」と明言（ノート 02、FAQ） | Debezium FAQ | 今回は開いていない | 表の文言を、確かめた節（Kafka Connect process crashes）の内容に合わせて修正した |
| CDC の受け手が止まると、正の DB の WAL が溜まる | スロットは受け手の状態を知らず、接続が無くても必要な資源を保持。極端な場合は ID 周回防止で停止しうる。不要なら落とす | PostgreSQL 18 文書 47.2.2（Caution） | 抜き出しで確認 | 一致 |
| 同上 | max_slot_wal_keep_size の既定は -1（無制限）。超えるとスロットを使う側が複製を続けられなくなりうる | https://www.postgresql.org/docs/18/runtime-config-replication.html（文書の表示は 18.7） | 抜き出しで確認 | 一致 |
| 同上 | idle_replication_slot_timeout の既定は 0（無効）。無効化はチェックポイント時。18 で追加 | 同上、https://www.postgresql.org/docs/18/release-18.html（18 は 2025-09-25） | 抜き出しで確認 | 一致 |
| 同上 | DDL は複製されない／シーケンスのデータは複製されない（切り替えるなら進める）／ラージオブジェクトは複製されない | https://www.postgresql.org/docs/18/logical-replication-restrictions.html（29.8） | 抜き出しで確認 | 一致 |
| 同上 | Debezium は DDL のイベントを出せない | Debezium 3.7 PostgreSQL コネクタ文書 | 該当箇所を取得して確認 | 一致 |
| 同上 | （書籍の記述） | DDIA p.500 | 書籍本文で確認 | 一致。スロットの保持が例外という点は「このガイドの読み」とノートに明記 |
| 同上 | 上限なし／上限ありの得失の整理 | 上記の文書からの推論 | — | 「リーダーの視点」として書いた（数値なし） |
| 公開された事後報告は見つからなかった | 見つからなかった、という調査結果 | ノート 02 の 4 節（検索語と日付つき） | 再検索はしていない | ノートのとおり「2026-11-18 の調査の範囲では」と限定して書いた |
| 同上 | Zalando の技術記事（2025-12-19、Conor Gallagher）：活動の無い表でスロットが進まず WAL が溜まる問題。Debezium 3.4.0.Final に lsn.flush.mode・offset.mismatch.strategy を寄せた。自社の具体的な障害は書かれていない | https://engineering.zalando.com/posts/2025/12/contributing-to-debezium.html | 抜き出しで確認 | 一致。スライドには日付と要旨だけ載せ、3.4.0.Final と設定名は載せなかった |
| 同上 | Meta の技術記事（2022-06-08）：キャッシュの充填と無効化の競合で、DB は 43、キャッシュは 42 のまま残る型 | https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/ | 抜き出しで確認 | 一致。事後報告ではなく技術記事と明記 |
| 分散モノリスの兆候 | 権威ある定義は見つからなかった | ノート 02 の 2 節補足 | 再検索はしていない | 「見つからなかった」「本ガイドの整理」と明記。4 つの兆候の出典は上の AWS・Azure・.NET の行で確認 |
| 同上 | 「変更を複数のサービスで同時に出さないと壊れる」 | AWS（共有 DB：変更は後方互換でなければならない）からの整理 | 本文確認 | 兆候の言い方は本ガイドの整理。表の「何が起きるか」は AWS の記述に合わせた |

## 載せなかったもの・不確かな点

- Slack 2022-02-22、GitHub 2018-10-21 の事後報告（ノート 02 の 4 節）は、Part 3・8・14 の担当なので Part 6 には載せていない
- Kafka 4.4・Redpanda の保持とコンパクションの既定値は Part 12 の担当。Part 6 には載せていない
- Kreps「The Log」、Kleppmann ほか「Online Event Processing」は今回開いていない。ログの考え方は DDIA の本文だけを根拠にした
- PostgreSQL・Debezium・Kafka の文書は、取得ツールが該当箇所を抜き出して返した結果で確かめた（ページ全文を目で通読してはいない）。既定値 4 つ（plugin.name、publication.autocreate.mode、heartbeat.interval.ms、slot.failover）は設定表の行そのものを取得できた
- Debezium の `/reference/stable/` は最新の安定版を指す。確認時点の表示は 3.7。版を固定した URL（`/reference/3.7/`）は開いていない
- 「スロットの上限を超えたとき、Debezium の側で何が起きるか（取りこぼしの検知）」は文書で確かめていない。題材 A の実測に委ねた
- 枚数は扉 1 ＋本文 15 ＝ 16 枚（outline の 14 枚 ＋2。上限）
