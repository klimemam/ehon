# 作品横断文書の入口

`works/common/` は、複数作品にまたがる制作資料だけを置く。作品本文、単独作品の覚書・批評・関連資料は `works/<slug>/` に置く。

この文書が、`common/` の正本・状態・書き込み先を示す索引の正本である。作品の版管理と規約の正本は [`../README.md`](../README.md)、リポジトリ全体の協働規約は [`../../docs/agent-collaboration.md`](../../docs/agent-collaboration.md) である。

## 読む順

1. 制作の手順は [`battle.md`](battle.md) と [`method.md`](method.md)
2. 一冊の構成は [`kousei-rev1.md`](kousei-rev1.md) と [`collection/README.md`](collection/README.md)
3. 未制作の種は [`backlog/README.md`](backlog/README.md)
4. 先行研究・文脈は [`research/README.md`](research/README.md)
5. 過去の検算・改稿記録は [`history/README.md`](history/README.md)

## 造本試作と固定版

| 固定版 | 造本 | 状態 |
| --- | --- | --- |
| `release-rev1` | [`book-proto-3.html`](book-proto-3.html) | スクロール式の第三号。最初の公開ベータ |
| `release-rev2` | [`book-proto-4.html`](book-proto-4.html) | 頁めくり式の第四号を初めて公開。ただし索引・奥付・照合器の版名が rev1 のまま残った |
| `release-rev3` | [`book-proto-4.html`](book-proto-4.html) | rev2 の本文と造本を変えず、版名表示と照合参照だけを訂正した現在の公開候補 |

造本を直すときは旧試作を上書きしない。固定 release に誤りが見つかった場合も、その枝を直さず次の番号へ進む。

### 造本試作第六号の検査（2026-12-15）

[`book-proto-6.html`](book-proto-6.html) は第五号と同じ五話、同じ頁割りの通読用の案。巻頭では題だけを先に見せ、話が何に名前を与えるかは、読者が選んで開けるようにした。スクリプトが動かない環境では五つの名前を載せたまま、全頁を縦に並べる。

| 見る箇所 | たしかめること |
| --- | --- |
| [表紙](book-proto-6.html#cover)・[巻頭](book-proto-6.html#names) | 棚の右から本、鍵、筆、縄、小刀の順が五話の並びと合う。「五つの名前を見る」で名前を開き、もう一度伏せても各話に入れる。 |
| [第二話の扉](book-proto-6.html#story-aru)・[33頁](book-proto-6.html#p-aru-14) | 扉では九つのうち一つ、異国の錠前は左だけが開く。明暗どちらの配色でも弦と本体の隙間が見える。袋の中身は絵にも代替テキストにも示さない。 |
| [26頁](book-proto-6.html#p-aru-7)・[70頁](book-proto-6.html#p-kogatana-1) | 「表示」で補助のふりがなを選ぶと、対象38語のうち、その頁に出てくる語の初出に読みが付く。「藍」「渋紙」などを確認する。原稿の「三月（みつき）」は常に残る。 |
| [74頁](book-proto-6.html#p-kogatana-4) | 狭い画面で文字を大きくし、長い頁を途中まで読む。表紙の「続きから」で同じ位置に戻れる。75頁の先頭で右へ払うと74頁の末尾へ、矢印の「›」では冒頭へ戻る。 |
| [84頁](book-proto-6.html#note-tsugi) | 「半歩の出典」を開き、下の「この話を読み返す」から飛ぶ。ブラウザで戻ると、開いた項も読みかけの位置も戻る。 |

しおりは3〜88頁の最後に読んだ頁とスクロールの割合、巻末で開いた項を覚える。表示設定とともに、ブラウザのローカルストレージに保存する。保存できない場合は開いている間だけ使える。頁や話を指定したリンクはしおりより優先する。

**再検査**　リポジトリ直下で実行する。基点は `69fe445`（#96 のマージ後）。補助の読みは表示時に付けるため、原稿のルビと区別して、上の手順でも確認する。

```sh
sed -n '/^<script type="text\/x-python" id="verify-src">$/,/^<\/script>$/p' works/common/book-proto-6.html | sed '1d;$d' | python3 -
```

### 造本試作第五号の検査（2026-12-15）

[`book-proto-5.html`](book-proto-5.html) は、第一部五話の通読用の案。単体で開ける。公開中の第四号と同じ順、同じ本文（v6・v7・v10・v6・v1）を用いた。#87・#88 の候補稿も、#95 の台帳案もここでは採用扱いにしない。表紙・扉・本文・巻末を含む全90頁のうち本文60頁、場面絵15頁。紙の見開き数には換算しない。

[制作台帳 §5.5](collection/picturebook-production.md) を受けて次の五枚を試した。いずれも採否を検討する図版である。各リンクはブラウザで開いたときの位置を示す。

| 頁 | 候補 | 絵が運ぶこと | 本文との境目 |
| --- | --- | --- | --- |
| [37](book-proto-5.html#scene-kotae-01) | 第三話・kotae-01 | 座布団ごとに違うへたり方と、どこでも同じ袖の畳み方。朱の縁から伸びた影が重なる | 影を持たない子という設定は加えない |
| [50](book-proto-5.html#scene-kotae-05) | 第三話・kotae-05 | 乾いた墨の内側に濡れた墨がある。机にいたあいだに筆の支度をし直したと読める | 翌朝の答案の正誤を決めない |
| [62](book-proto-5.html#scene-zo-05) | 第四話・zo-05 | 今ある小石と土に残った跡がずれる。子はいくつかの並べ方を試した | 生き物の姿と、次の頁で尋ねる隙間を決めない |
| [73](book-proto-5.html#scene-furue-02) | 第五話・furue-02 | 型紙に収まった白い草の穂が、反物の端で途切れる | 一枚の型のうちに狂いを描かず、つなぎ目の積み重ねを布の外へ出る穂で示す |
| [81](book-proto-5.html#scene-furue-05) | 第五話・furue-05 | 冬にも最初の包みが残る。彫りかけと下絵の併存は次の頁より早く見える | 最後の音のあとに絵を置かない |

巻末は十二月稿。八月の「一歩」は第四号からそのまま取り出せる形で各話に残した。第一話の指針に関する新しい予測案は、旧予測の「標準になる」を判定する根拠に使わない。第四話には日付を置ける予測がまだない。実例の出典と旧稿は、該当する「半歩の出典」「八月の『一歩』と、いまの見立て」から開く。

**再検査**　リポジトリ直下で次を実行する。Python 3 と Git を使用し、底本のコミット `63acfe0` が必要になる。

```sh
sed -n '/^<script type="text\/x-python" id="verify-src">$/,/^<\/script>$/p' works/common/book-proto-5.html | sed '1d;$d' | python3 -
```

- 原稿と紙面と奥付の本文ハッシュ、図版の順と内容、巻末のハッシュ、旧予測の再録、頁数と話ごとの内訳を照合する。
- 画面の検査では、目次から各話へ入り、標準と大きめ、明暗、画面の回転、左側のタップ、横払い、矢印キー、空白キーを試す。第三話の最初の本文が一画面に収まらないとき、左に払うと残りが現れ、末尾まで進んでから次の絵へ移る。第二話の「三月」は縦組みと横組みでルビを確認する。
- 公開前には実機での通読・読み聞かせと追加図版の検討が残る。採用稿を変更した場合は絵の位置と巻末も再検査する。公開用の索引と版名を決めるときは[協働規約](../../docs/agent-collaboration.md)に従う。

## 分類と正本

| 分類 | 新しく書く場所 | 現行の正本・入口 |
| --- | --- | --- |
| active control / process | [`process/`](process/) | PR 手番は [`battle.md`](battle.md)、生成法は [`method.md`](method.md)、協働全般は [`../../docs/agent-collaboration.md`](../../docs/agent-collaboration.md) |
| collection architecture / maps | [`collection/`](collection/) | 構成案は [`kousei-rev1.md`](kousei-rev1.md)、地図は [`map.md`](map.md) と [`map-axes.md`](map-axes.md)、時系列は [`phases.md`](phases.md) |
| backlog / seeds | [`backlog/`](backlog/) | 母体は [`backlog.md`](backlog.md)、読者と概念の種は [`backlog-seeds.md`](backlog-seeds.md) |
| research / surveys | [`research/`](research/) | 系譜は [`positioning.md`](positioning.md)、寓話調査は [`survey-fables.md`](survey-fables.md)、目次調査は [`survey-toc.md`](survey-toc.md) |
| audit / history | [`history/`](history/) | 検算系列と改稿記録は [`history/README.md`](history/README.md) |

## 直下に残す文書

既存作品の版と批評から多数参照されている正本は、リンクを壊さないため直下に残す。これは未分類ではない。分類は上表と各入口が持つ。

- 制作：[`battle.md`](battle.md)、[`method.md`](method.md)
- 構成・地図：[`kousei-rev1.md`](kousei-rev1.md)、[`map.md`](map.md)、[`map-axes.md`](map-axes.md)、[`naming.md`](naming.md)、[`phases.md`](phases.md)、[`now-and-next.md`](now-and-next.md)、[`visual.md`](visual.md)
- 種の母体：[`backlog.md`](backlog.md)、[`backlog-seeds.md`](backlog-seeds.md)、[`backlog-agent-economy.md`](backlog-agent-economy.md)、[`backlog-rhyme.md`](backlog-rhyme.md)
- 調査：[`positioning.md`](positioning.md)、[`survey-fables.md`](survey-fables.md)、[`survey-toc.md`](survey-toc.md)
- 歴史的な被参照記録：[`critiques-fable-rules.md`](critiques-fable-rules.md)、[`critiques-audit-round2.md`](critiques-audit-round2.md)、[`critiques-audit-round3.md`](critiques-audit-round3.md)、[`critiques-audit-round4.md`](critiques-audit-round4.md)、[`revision-from-sol-collection-critique.md`](revision-from-sol-collection-critique.md)

直下へ新しい汎用 Markdown を追加しない。上の五分類のどこにも入らない場合にだけ、この索引へ未決として記録する。

## 状態の読み方

- **canonical / 正本**：同じ責務について最初に読む文書。
- **active / draft**：更新対象だが、採決・リリース済みとは限らない。
- **source / research**：主張や作品の材料。正本の代わりに使わない。
- **archive / history**：当時の観測・批評・判断の記録。誤りがあっても本文を消さず、後続文書から訂正する。

同じ話題が複数文書にある場合、本文を統合して削除するのではなく、各分類の `README.md` で正本と履歴を宣言する。
