# verify_p12：Part 12「導出データを作り、作り直す」事実の確かめ直し

確認日：2026-11-18。対象：`deck/p12.js`（扉 1 枚＋本文 15 枚）。

- 書籍は `research/books/text/0180-2.txt`（DDIA 2e）と `0006-5.txt`（ハードパーツ）の該当ページを Grep・通読して確かめた（印刷ページ＝PDF ページ − 18）
- Web は URL を開いて確かめた。取得ツールは要約経由のため、数字・既定値・版は引用文で返させて照合した
- 「書籍本文で確認」「本文確認」は、該当箇所の記述をこの確認で読んだことを指す

## 1. 確かめた事実

書籍の記述の内容は、2026-12-27 に省いた。場所（題と頁）、一致したか、どう直したかだけを残している。

| スライドの題 | 事実 | 出典（URL か書籍ページ） | 確かめ方 | 結果 |
| --- | --- | --- | --- | --- |
| 導出データの価値は、入力から作り直せること | （書籍の記述） | DDIA 2e 1.1.3 節 p.10〜11 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 11 章 p.448 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 13.1.2.2 節 p.541 | 書籍本文で確認 | 一致 |
| 同上 | ビューは完全に使い捨てにでき、元のデータストアから作り直せる（completely disposable）。ms.date 2026-09-21 | https://learn.microsoft.com/en-us/azure/architecture/patterns/materialized-view | 本文確認 | 一致 |
| 同上 | 「信頼性の低い置き場にも置ける」（下書き） | 同上（Rebuild on loss） | 本文確認 | 載せるのをやめた（原文は条件つき。「作り直しの時間は別に見積もる」に替えた） |
| バッチ：入力を変えず、出力を丸ごと作り直す | （書籍の記述） | DDIA 2e 11 章 p.447 | 書籍本文で確認 | 一致 |
| 同上 | 再実行で INSERT を使うと重複行になるので UPSERT に。特定のパーティションを読み書きし「最新」を読まない。now() を重要な計算に使わない。data_interval_start をパーティションに使える。文書の版は 3.4.0 | https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html | 本文確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 11.4.4 節 p.476〜477 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 1.1.2 節 p.6〜7（11.4.1 節 p.472 から参照） | 書籍本文で確認 | 一致（スライドの根拠の行は 11 章のページを記載） |
| 同上 | （書籍の記述） | DDIA 2e 11.4.1 節 p.472〜473、11.2.3.2 節 p.461 | 書籍本文で確認 | 一致（製品名のページは対応表経由） |
| ストリームは終わりのないバッチ | （書籍の記述） | DDIA 2e 12 章 p.483 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 13.1.2 節 p.540 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.3 節 p.510 | 書籍本文で確認 | 修正した（対応表は p.509〜510。該当文は p.510。原文に合わせ「難しい」「場合がある」と弱めた） |
| 同上 | （書籍の記述） | DDIA 2e 12.3.2 節 p.515 | 書籍本文で確認 | 一致 |
| キューは配ると消え、ログは残って読み直せる | （書籍の記述） | DDIA 2e 12.1.2 節 p.491 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.1.2.1〜12.1.2.2 節 p.492〜494 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.1.1.5 節 p.490 | 書籍本文で確認 | 一致（根拠の行は 12.1.2 節のみ記載） |
| 同上 | 多くのメッセージングシステムは消費の記録をブローカーに持つ。Kafka の位置はパーティションごとに 1 つの整数。古いオフセットに戻して読み直せる | https://kafka.apache.org/44/design/design/ | 本文確認 | 一致 |
| 同上 | Queues for Kafka（KIP-932）は 4.1 でプレビュー、4.2 で production-ready。レコード単位の確認応答 | https://kafka.apache.org/44/getting-started/upgrade/ ・ Design | 本文確認 | 一致 |
| 同上 | share group の経路の重大なデッドロックの修正は 4.3.2（調査ノート） | 同上（Upgrading） | 本文確認 | 載せるのをやめた（取得した本文では 4.2.1 の項にあり、ノートと食い違う） |
| Kafka の既定は 7 日保持。削除の印は 1 日で消える | cleanup.policy＝delete、retention.ms＝604800000（7 日）、retention.bytes＝-1、delete.retention.ms＝86400000（1 日）。ページは 4.4 | https://kafka.apache.org/44/configuration/topic-configs/ | 本文確認 | 一致 |
| 同上 | コンパクション：順序は保たれる。オフセットは変わらない。最初から読む受け手は少なくとも最終の状態を見る。キーと null の値は削除。削除の印は一定時間後に消える。delete.retention.ms 未満で末尾に達すれば削除の印をすべて見られる | https://kafka.apache.org/44/design/design/ | 本文確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.2.2.3 節 p.501〜502 | 書籍本文で確認 | 一致 |
| 同上 | Redpanda の既定値 | — | 未確認 | 載せるのをやめた（ノートで「Kafka と同じかは未確認」と明記） |
| 作り直せるための 6 つの前提 | （書籍の記述） | DDIA 2e 12.2.2.2 節 p.501 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.3.4.3 節 p.524〜525 | 書籍本文で確認 | 一致 |
| 同上 | 再生のあいだ、外部システムはゲートウェイで包み、無効にできるようにする。2005-12-12 | https://martinfowler.com/eaaDev/EventSourcing.html | 本文確認 | 一致 |
| 同上 | 作り直しに失敗した事故の一次報告は見つからなかった | 調査ノート 07 の 4 節・9 節 14 | ノートの記述（追加の検索はしていない） | スライドに「本ガイドの整理（事故の一次報告なし）」と明記 |
| 同上 | 前提「出力を並べて持てる」「状態の対応づけ（uid）」「階層化ストレージの制限」（ノートの 7〜9 個目） | Flink・Kafka の文書 | 未確認 | 載せるのをやめた（依頼の 6 つに絞った。保存域 2 倍は入れ替えのスライドに Kreps の記述として記載） |
| 別サービスのイベント間に、決まった順序は無い | （書籍の記述） | DDIA 2e 13.1.1.3 節 p.538 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 13.1.1.4 節 p.539 | 書籍本文で確認 | 一致（引用は 25 字未満、この Part で 1 か所） |
| 同上 | （書籍の記述） | DDIA 2e 12.3.3.4 節 p.522〜523 | 書籍本文で確認 | 一致 |
| 窓はイベント時間で切り、遅れて届く分の扱いを決める | （書籍の記述） | DDIA 2e 12.3.2.1〜12.3.2.2 節 p.515〜517 | 書籍本文で確認 | 一致（本書の訳は「イベントの時刻」「処理の時刻」。発表者ノートに注記） |
| 同上 | 処理時間は決定性を与えない。Watermark(t) はイベント時間が t に達したことを宣言する。版は 2.3 | https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/ | 本文確認 | 一致 |
| 同上 | 既定では、ウォーターマークが窓の終わりを過ぎると遅れた要素は捨てる。allowed lateness の既定は 0。side output で取り出せる | https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/ | 本文確認 | 一致 |
| 同上 | ウォーターマークは「ヒューリスティック」（Dataflow Model 論文 脚注 6） | 論文 PDF | 未確認 | 載せるのをやめた（「宣言する印」とだけ書いた） |
| 同上 | 選択肢「窓を締めるのを待つ」（下書きの 3 行目） | — | — | 載せるのをやめた（DDIA の 2 択に合わせた） |
| 導出ストアは、新旧を並べて作り、照合して切り替える | （書籍の記述） | DDIA 2e 13.1.2.2 節 p.541〜542 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 13.2.1.1 節 p.543〜544 | 書籍本文で確認 | 一致 |
| 同上 | 「照合する」の段階：新しいビューを作って検証し、検証後に切り替える | Azure Materialized View pattern（Rebuild on loss） | 本文確認 | 一致（DDIA の手順には「照合」の語は無い。発表者ノートで出どころを分けて説明） |
| 同上 | 出力の保存域が一時的に 2 倍要る。2014-07-02 | https://www.oreilly.com/radar/questioning-the-lambda-architecture/ | 本文確認 | 一致 |
| マテリアライズドビューは、製品で意味が違う | REFRESH MATERIALIZED VIEW は中身を完全に置き換える。CONCURRENTLY は同時の SELECT を締め出さない。列名だけを使い全行を含む UNIQUE 索引が 1 つ以上要る。ページは PostgreSQL 18.7 | https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html | 本文確認 | 一致 |
| 同上 | データは常に最新とは限らない（the data is not always current） | https://www.postgresql.org/docs/18/rules-materializedviews.html | 本文確認 | 一致（節番号 39.3 は確かめておらず、スライドに載せていない） |
| 同上 | ClickHouse の増分 MV は、挿入されたブロックに問い合わせを走らせるトリガー。発火は左端の表への挿入だけ。結合の右側の表が変わっても更新されない | https://clickhouse.com/docs/materialized-view/incremental-materialized-view | 本文確認 | 一致 |
| 同上 | 元表の更新・削除への追随 | 同上 | 本文確認 | 修正した（文書は明示していない。「追随するとは、文書に書かれていない」と書き、題材 B で測るとした） |
| 同上 | refreshable MV は問い合わせを定期的に全体に対して実行し、結果を原子的に更新する。APPEND もある | https://clickhouse.com/docs/materialized-view/refreshable-materialized-view | 本文確認 | 一致 |
| 同上 | 更新の合図が失われると、ビューは黙って古い結果を返す。新しさを監視する | Azure Materialized View pattern（Refresh signal reliability） | 本文確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.3.1.3 節コラム p.512〜513 | 対応表の行による（本文は今回読んでいない） | 根拠の行にページだけ記載。スライド本文には使っていない |
| 同上 | Materialize・RisingWave の行、ClickHouse の AggregatingMergeTree の条件 | — | 未確認 | 載せるのをやめた（依頼は PostgreSQL 18 と ClickHouse。エンジンの条件は取得した本文で確かめきれなかった） |
| Lambda と Kappa | Marz の投稿は 2011-10-13。Query = Function(All Data)。データは不変。リアルタイム層の結果はバッチ層がいずれ上書きする。human fault-tolerance を強調。「Lambda」の語は出てこない | http://nathanmarz.com/blog/how-to-beat-the-cap-theorem.html | 本文確認 | 一致 |
| 同上 | Kreps の記事は 2014-07-02。2 つの分散システムで同じ結果を出すコードを保守する負担。ログを保持し、2 つ目のジョブを最初から流し、新しい表に書き、追いついたら切り替え、古いジョブと表を消す。Kappa の名 | https://www.oreilly.com/radar/questioning-the-lambda-architecture/ | 本文確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 13.1.2.3 節 p.542 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e p.542 | 書籍本文で確認 | 載せるのをやめた（現在の評価にあたる断定。発表者ノートは「（略）」までにとどめた） |
| 同上 | 現在の主流・現役の選択肢についてのノート 6.6 の整理 | — | — | 載せるのをやめた（評価を書かない方針） |
| 導出データにも出力の検査が要る | （書籍の記述） | DDIA 2e 11 章 p.448 | 書籍本文で確認 | 一致 |
| 同上 | （書籍の記述） | ハードパーツ 14.3 節 p.399〜400 | 書籍本文で確認 | 一致（根拠の行は節全体の p.397〜400） |
| 同上 | OpenLineage：Run・Job・Dataset・Facet。START と COMPLETE／FAIL／ABORT のいずれかが必須。検査はせず、検査の結果を載せる facet がある。文書 1.55.0。LF AI & Data の Graduate プロジェクト | https://github.com/OpenLineage/OpenLineage/blob/main/spec/OpenLineage.md ・ https://openlineage.io/docs/ | 本文確認 | 一致（財団名はスライドに載せていない） |
| 同上 | Cloudflare 2025-11-18：DB の権限変更で重複した行。特徴量ファイルは 5 分ごとに生成され、大きさが 2 倍に。上限は 200。超えて panic、5xx。再発防止策の 1 つ目は、自社で生成した設定ファイルの取り込みを堅くすること | https://blog.cloudflare.com/18-november-2025-outage/ | 本文確認 | 一致 |
| 同上 | 「良いファイルと悪いファイルが交互に配られた」（調査ノート） | 同上 | 本文確認 | 載せるのをやめた（原文は 5 分ごとに良否どちらかが生成されうるという記述で、厳密な交互ではない） |
| 同上 | dbt のデータテスト、Great Expectations、Soda | — | 未確認 | 載せるのをやめた（Part 13 の範囲でもある） |
| 削除は、導出データまで届いて完了する | tombstones.on.delete の既定は true。削除イベントのあとに、同じキーで値が null のトゥームストーンを出す。コンパクションで Kafka がそのキーのイベントを消せる。版は 3.7 | https://debezium.io/documentation/reference/stable/connectors/postgresql.html | 本文確認（該当の表と節を抽出） | 一致 |
| 同上 | 元データの保持と削除の要件をすべてのビューに当てはめ、削除を期限内に伝える | Azure Materialized View pattern（Data lifecycle on views） | 本文確認 | 一致 |
| 同上 | （書籍の記述） | DDIA 2e 12.2.3.4 節 p.508〜509 | 書籍本文で確認 | 根拠の行にページだけ記載（中身は Part 16） |
| 同上 | 「アクティブなセグメントはコンパクションされない」「max.compaction.lag.ms は確実な保証ではない」（ノート 11） | Kafka Design | 未確認（今回の取得では該当文を確かめていない） | 載せるのをやめた |
| 同上 | GDPR 17 条、EDPB の意見 | — | — | 載せるのをやめた（Part 16 の範囲。「法務に確認」とだけ書いた） |

## 2. 修正・削除のまとめ

- 修正：「数年動くストリームジョブは最初からやり直せない」のページを p.509〜510 → p.510 に、言い方を原文どおりに弱めた
- 修正：ClickHouse の増分 MV と元表の更新・削除。文書が明示していないので「書かれていない」とし、実測に回した
- 削除：Kafka share groups のデッドロック修正の版（ノートは 4.3.2、取得した本文は 4.2.1 の項）
- 削除：Cloudflare の「交互に配られた」
- 削除：DDIA の「ラムダは現在では使われなくなった」、ノート 6.6 の「現在の評価」
- 削除：ウォーターマークが「ヒューリスティック」（論文の脚注を未確認）、Redpanda の既定値、Materialize・RisingWave、dbt tests・GX・Soda、Kafka の「アクティブなセグメント」「max.compaction.lag.ms」
- 削除：PostgreSQL 文書の節番号 39.3（未確認）

## 3. 不確かな点（取りまとめ役へ）

1. Kafka の Upgrading ページで、share group のデッドロック修正が載る版がノート（4.3.2）と今回の取得（4.2.1）で食い違う。スライドには載せていないが、ノート 07 を使うほかの Part は確かめ直しが要る
2. Web の確認は取得ツール（要約モデル経由）。数字と既定値は引用文で照合したが、原文の全文を目で読んだわけではない
3. DDIA 2e p.512〜513（IVM のコラム）、p.449・461 の製品名（Airflow・Dagster・Prefect）は、対応表の行に頼り、今回は本文を読んでいない
4. 「6 つの前提」「削除で残る 3 点」は本ガイドの整理で、スライドに `add` の注記を付けた。④スキーマ互換は Part 7 の内容に依存する
5. 「一括で切り替える」列（入れ替えのスライドの表）は、DDIA p.541〜542 の記述の裏返しとして書いた。一括切り替えの費用を直接述べた一次資料は引いていない
6. Flink・Kafka の share groups・Debezium の削除の挙動は実機で測っていない。スライドに「公式文書の記述。未検証」または「題材 B で実測する」と書いた
7. 枚数は扉を含めて 16 枚（outline の 14 ＋ 2）。「バッチの考え方」と「ETL・ELT・オーケストレーション」は 1 枚にまとめた
8. 見た目（はみ出し・重なり）は PowerPoint で確かめていない。密度が高いのは、キューとログの図＋表（4 枚目）、時間の図（8 枚目）、MV の表（10 枚目）
