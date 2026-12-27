# データ指向で設計する大規模クラウドサービス ― 全体像を押さえる 9 つのステップ（ガイド）

新任のテックリーダーに向けた、根拠つきのスライド資料（256 枚、2026 年 11 月時点）。

- Web 版：<https://takenori-kusaka.github.io/data-intensive-design-guide/>
- Docswell：<https://www.docswell.com/s/takenori_kusaka/ZX2J7G-2026-11-18-210106>
- PDF：[slides/data-intensive-design-guide.pdf](slides/data-intensive-design-guide.pdf)
- PowerPoint：[slides/data-intensive-design-guide.pptx](slides/data-intensive-design-guide.pptx)（発表者ノートつき）
- ケーススタディ（実測、スライド 106 枚）：<https://github.com/Takenori-Kusaka/data-intensive-design-casestudy>（Web 版 <https://takenori-kusaka.github.io/data-intensive-design-casestudy/>、Docswell <https://www.docswell.com/s/takenori_kusaka/5Y8XLE-2026-11-25-213232>）
- 設計レビューの一覧表（xlsx、161 行）：[data-intensive-design-review.xlsx](https://github.com/Takenori-Kusaka/data-intensive-design-casestudy/blob/main/catalog/data-intensive-design-review.xlsx)（ケーススタディのリポジトリ）
- 記事：[Zenn](https://zenn.dev/takenori_kusaka/articles/data-intensive-design-guide)（全体）、[Qiita](https://qiita.com/Takenori-Kusaka/items/495c91b9047023bfbcd4)（アウトボックスのポーリングの読み飛ばし）、[note](https://note.com/t_k_official/n/nfa9a66e3a6be)（管理職向け）

## 改訂

- 2026-12-27：書籍に近かった 30 枚の例・数字・表・ノートを、宅配注文サービスの架空の例と、公開済みの実測に置き換えた。スライドの番号と枚数は変えていない

## 何の資料か

マイクロサービスと共通基盤（データ・ETL・ログ・認証・AI・分析・セキュリティ）から成る大規模クラウドサービスの全体像を、データ指向の考え方で、柔軟性・拡張性・置換性・更新性を保って設計する。そのための**判断の材料**と、**設計レビューで問う観点**をまとめた。

本の要約ではない。『データ指向アプリケーションデザイン 第2版』を地図として使い、標準・製品の公式文書・事業者の事後報告で裏を取り直した。

## 読者

新任のテックリーダー。RDB と Web アプリの開発経験はあるが、分散システムの理論は体系的に学んでいない人。用語は定義と図から説明する。

## 構成（18 Part）

| Part | 題 | ステップ |
| --- | --- | --- |
| 0 | この資料の使い方 | 導入 |
| 1 | データ指向と 4 つの性質 | 考え方 |
| 2 | 要件と負荷を数字にする | ステップ 1 |
| 3 | 記録のシステムと導出データ、所有 | ステップ 2 |
| 4 | データモデルを選ぶ | ステップ 3 |
| 5 | ストレージと索引 | 基礎 |
| 6 | データの流れを設計する | ステップ 4 |
| 7 | 動かしたまま変える契約 | ステップ 5 |
| 8 | 複製と分割 | ステップ 6 |
| 9 | 正しさの水準を決める | ステップ 7 |
| 10 | 分散システムで信用できないもの | 基礎 |
| 11 | サービスをまたぐ整合性 | ステップ 7（続き） |
| 12 | 導出データを作り、作り直す | ステップ 8 |
| 13 | 7 つの共通基盤に当てはめる | ステップ 9 |
| 14 | 共通基盤が全体を止める 8 つの型 | ステップ 9（続き） |
| 15 | 止めずに入れ替え、やめる | 置換と更新 |
| 16 | 法・プライバシー・ガバナンスを設計に入れる | 責任 |
| 17 | 設計レビューで問うこと | まとめ |

## 根拠の読み方

各スライドの下の行が根拠。3 種類ある。

- **仕様・文書**：標準、製品の公式文書（版と確認月つき）、原論文
- **指針・報告**：公的機関とクラウド各社の設計指針（任意の推奨）、事業者の事後報告（自己申告）
- **書籍**：章・節・印刷ページ。「（考え方）」は一般論として借りた印

一次資料で裏づけられない主張や、本ガイドによる整理には「本ガイドの考え」の印を付けた。

## 限界（使う前に読んでほしいこと）

- **実測は、1 台の Docker 環境・小さな規模・少ない試行のもの。** ケーススタディ（データ統合／置換と更新／ログ・分析の費用と性能／整合性の異常）の 4 題材を実機で 2 回ずつ測り、結果を該当するスライドの「ケーススタディ（実測）」の注記に戻した（2026-11-20）。数字は同じ環境の中の相対比較で、製品の優劣を示すものではない。2 回で変わった結果と、原因を調べていない点がある。「0 件」は、その試行の数で起きなかったという意味。実験と結果は [data-intensive-design-casestudy](https://github.com/Takenori-Kusaka/data-intensive-design-casestudy) にある
- クラウドのマネージド製品の記述は公式文書によるもので、実機では確かめていない（「未検証」と表示）
- 事後報告は事業者の自己申告。件数の分類と型への割り当ては本ガイドによる。公開する事業者に偏るので、業界全体の頻度ではない
- 規格の本文（ISO/IEC 25010:2023、JIS X 25010:2025 など）は確かめていない。定義文は引用せず、特性の名前の対応だけを使った。JIS の訳語は二次資料による
- 法に関わる記述は、設計の段階で決めておく点を示すもので、法的な助言ではない
- 製品の版・既定値・日付は 2026 年 11 月の調査時点のもの

## リポジトリの中身

| 場所 | 中身 |
| --- | --- |
| `slides/` | 公開する pptx と PDF |
| `docs/` | Web 版（GitHub Pages） |
| `deck/` | スライドの生成器（pptxgenjs）と各 Part、書き手・点検の規則 |
| `research/brief.md`・`plan.md`・`outline.md` | 依頼の整理、計画と進捗、構成案 |
| `research/notes/` | 調査ノート 11 本（AI が作成した下書き。誤りが含まれる。**数字が食い違うときはスライドを正とする**） |
| `research/reviews/` | 書き手の確かめ直しの記録、ファクトチェックの全指摘と対応（[まとめ](research/reviews/factcheck-2026-11-18.md)） |
| `tools/` | Web 版の生成、スライドの文字の書き出し、書籍の本文との一致の検査、公開前の検査 |

## 検証の進め方

1. 各 Part の書き手が、載せる数字・版・既定値・日付・書籍のページを原典で確かめた
2. 全スライドの画像を 1 枚ずつ見て、配置を直した
3. 書き手とは別の 12 担当が、3 つの観点（標準と論文／製品と事後報告／書籍と機関）で一次資料と照合した（指摘 188 件）
4. 指摘は、反映の担当が一次資料で確かめてから直し、全件を記録した
5. 公開の後、ケーススタディの実測（4 題材、各 2 回）の「ガイドの記述との照合」152 行を、1 行ずつスライドと突き合わせ、注記と本文に反映した（[research/reviews/reflect-casestudy.md](research/reviews/reflect-casestudy.md)）
6. 書籍と読み比べ、例・数字・表の組み方が近い箇所を、宅配注文サービスの例と自分の実測に置き換えた（2026-12-27。[research/reviews/rework-2026-12-27.md](research/reviews/rework-2026-12-27.md)）

詳しくは [research/reviews/factcheck-2026-11-18.md](research/reviews/factcheck-2026-11-18.md)。

## 参考書籍

書名・章・節・ページと短い要約だけを引いた。本文と図は転載していない。考え方や分類を借りた図と表はあり、その箇所の根拠の行に、書名・章・節・ページを書いた。書籍の PDF と、章ごとの対応表はこのリポジトリに含めていない。

- 『データ指向アプリケーションデザイン 第2版』オライリー・ジャパン、ISBN 978-4-8144-0180-2
- 『ソフトウェアアーキテクチャ・ハードパーツ』オライリー・ジャパン、ISBN 978-4-8144-0006-5
- 『大規模データ管理 第2版』オライリー・ジャパン、ISBN 978-4-8144-0071-3
- 『プラットフォームエンジニアリング』オライリー・ジャパン、ISBN 978-4-8144-0141-3

著者・訳者・発行年は、スライドの Part 0 にある。

## 作り直し方

```bash
cd deck && npm install                       # 初回だけ（pptxgenjs など）
node build.js guide.pptx                     # pptx を組み立てる
node build_one.js p06                        # 1 Part だけ組み立てて確かめる
powershell -File qa.ps1 -pptx <pptx の絶対パス> -outDir <出力先>    # 画像の書き出しと、はみ出しの検査（PowerPoint が要る）
python ../tools/build_web_slides.py          # Web 版
python ../tools/prepublish_check.py          # 公開前の検査
```

## 道具の出どころ

`deck/lib.js`・`build.js`・`theme.js`・`qa.ps1`・`export.ps1`・`package.json` と `tools/build_web_slides.py` は、[jwt-claims-guide](https://github.com/Takenori-Kusaka/jwt-claims-guide) のコミット `4580272` からコピーし、このテーマ用に書き換えた（道具のみ。スライドと調査ノートは持ち込んでいない）。

## ライセンス

文章・スライドは CC BY 4.0（[LICENSE-CONTENT.md](LICENSE-CONTENT.md)）、コードは MIT（[LICENSE](LICENSE)）。本・論文・記事・製品資料からの引用部分は、CC BY 4.0 の対象に含まない。引用・要約している論文、記事、製品資料、事後報告、書籍の権利は、それぞれの著者と発行元にある。

## 生成 AI の利用

このリポジトリの調査・スライド・文章は、生成 AI（Claude）を使って作成し、人が確認している。
