# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-18)の `articles/poinsettia.md` の行番号。整形後は `articles/poinsettia.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「ポインセチアは、なぜ冬に赤くなるの?」(`articles/poinsettia.md`)用イラスト一式
**確定タイトル**: 「ポインセチアは、なぜ冬に赤くなるの? 赤いのは花ではなく葉のなかま、カギは「夜の長さ」」(43字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・雲・温泉 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字の1)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・枚数・本数の目安など)はすべて英単語で書き**、
  アラビア数字は描かせたいラベル(イラスト1の「粒1つ」「おしべが1本だけ」、イラスト2の「1日」「1本」)と色コードの中にしか出てこないようにしている。
  **カバーには数字を1つも描かない。**ラテン文字は1つも許可していない。
- **この記事は「赤いところは花びらではなく苞(葉のなかま)」「本当の花は真ん中の小さな粒」「カギは昼の短さではなく、とぎれない夜の長さ」が主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で描き直す**方針を各確認ポイントに明記している(帯・カップ・線・楕円・文字は、座標計算と IPAゴシックで正確に描けるため)。
  1. **赤い部分を花びらに描かない。**ポインセチアは「赤い花」の絵として学習されているため、生成AIは赤い部分を丸い花びらにし、真ん中に黄色い「花の中心」を描きがち。
     共通スタイルで、色のついた葉(苞)は**緑の葉とまったく同じ、先のとがった葉の形・中央のすじ・横のすじ**で描き、色だけを変えるよう固定した
     (本文28〜30行目「赤い苞と緑の葉を、ならべて見くらべてみてください」「形や、すじの通り方がにていませんか?」を絵で確かめられるように)。
     「画像のどこにも花びらを描かない」「デイジー・バラ・ユリ・星形の花のような形にしない」と明記している。
  2. **花の構造を取り違えない(イラスト1の拡大図)。**本文48〜58行目どおり、カップ(杯状花序)の中に**めしべだけの花が1つ**と、**おしべ1本だけでできた花がいくつか**、
     カップの**ふち**に**蜜腺が1つ**。生成AIが崩しやすいのは次の点で、すべてプロンプトで具体的に禁止し、確認ポイントの最重要にしている。
     - めしべとおしべを、花びらのある1つのふつうの花(ユリのような形)にまとめてしまう → 「めしべ・おしべの周りに花びら・がく・葉を描かない」「おしべは1本ずつ離して立てる」
     - 閉じたつぼの上に花を浮かべ、「カップの中」が見えない → カップを**縦に半分に切った断面(U字)**で描かせ、中が見えるようにした
     - 蜜腺をカップの中・底に描く、ふち全体に等間隔でいくつも描く → 「右側のふちの上に**ちょうど1つ**」と位置と数を固定
       (本文56行目「カップのふちには、黄色いかたまり」。1つにしているのは本文256行目の注記「ポインセチアでは蜜腺はふつう1つの杯状花序に1つ」に合わせたため)
     - めしべとおしべのラベルの取り違え → めしべは**真ん中に1本だけ、ほかより背が高く、先が丸くふくらんだ形**、おしべは**細い軸と小さな楕円の先**、と形で区別させた
  3. **時間の帯の向き・長さを崩さない(イラスト2)。**2本の帯は**同じ長さで、左端・右端をそろえ**、時間は**左から右**へ流れる(帯の下に右向きの矢印「時間の流れ」)。
     **昼の部分は2本とも同じ長さ・同じ位置**(本文82行目「昼の長さは、何も変えていません」)で、2本の帯の昼と夜の境目を縦の点線で結んで「昼の長さは、同じ」と添えた。
     下の帯の光は、夜の部分の**ちょうど真ん中**に入る**細い**すき間(帯の長さの三十分の一ほど)。光のすき間が昼と同じくらい太いと「1日に昼が2回ある」と読めるため、細さを確認ポイントにしている。
  4. **時刻の数字を描かせない。**生成AIは帯を見ると時計・時刻(0・6・12・18・24 など)・目盛りを描き足しがちなので、「時計・時刻・目盛り・数字を描かない」と明記した。
     本文120〜126行目の短日処理の数値(14時間・15時間・6〜8時間・8〜10週間・7〜10週間・10月)も、資料によってちがう値で、📎マーカーの範囲外なので描かない。
  5. **上下の結果の取り違え**: 上の帯(とぎれない長い夜)→ 苞が赤く(テラコッタに)色づき、真ん中に小さな粒がある。下の帯(夜のとちゅうに短い光)→ 上の葉も緑(ディープティール)のままで、粒が無い。
     逆になると本文と正反対の誤りなので、確認ポイントの最重要にしている。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - イラスト2の帯のラベルに「毎晩、」を付けた(上「毎晩、とぎれない長い夜」、下「毎晩、夜のとちゅうに短い光」)。
    帯は1日分なので、ラベルが無いと「ひと晩とぎれずに暗ければ赤くなる」と読めてしまうため。本文120行目「毎晩14時間、とぎれずにまっ暗にして、これを8〜10週間ほど続けます」、
    116行目「夜でも部屋の明かりがついていると、長い夜にならない」のとおり、毎晩くり返すことが前提。期間の数値は描かない。
  - イラスト2の下の結果は、マーカーどおり「色づかない」「(花をつくらない)」の2行にした。本文90行目はポインセチアについて「花をつくるのがおくれます」と書いているが、
    図は「毎晩」夜のとちゅうに光が入る条件なので、その間は色づかないという表し方で本文と矛盾しないと判断した。
    **`note-qa` が「おくれる」との食い違いを問題にした場合は、下の結果を「色づくのが、おくれる」の1行に差し替える**(プロンプトの該当文とテキスト一覧を書き換えれば足りる)。
  - マーカーの「短い光〈電球や街灯〉」は、帯の光のすき間の真上に**小さな電球の絵を1つ**描くだけにし、街灯は描かない(街灯の柱・道路が入ると、建物や街の絵に広がりやすいため)。
    「電球」「街灯」の文字も入れない(「電球」は本文に無い語。本文90行目は「街灯や懐中電灯」)。
  - イラスト2の下の結果の株には、真ん中の小さな粒(本当の花)を描かない(マーカーの「花をつくらない」を絵で示すため)。上の結果の株には粒を描く。
- **ポインセチアの色の扱い(決定事項)**: ブランドの4色パレットに赤・緑・黄色は無いため、新しい色を足さず、次のように置き換える。
  - 苞の「赤」= **テラコッタオレンジ**(すじは陰影色 `#BF673C`)。赤・深紅・ピンクを使わない。タイトルの「赤い」「赤く」はテラコッタの苞で表す。
  - 葉の「緑」= **ディープティール**(すじは淡ティール)。緑を使わない。粒(杯状花序のカップ)は**淡ティール**、めしべは**ディープティール**。
  - 本文で「黄色」とされる蜜腺(56行目)と花粉(60〜62行目)= **くすんだマスタードイエロー `#E0B84C`**+ダークブラウンの線(**2026-12-19 オーナー許可の例外色。この記事の蜜腺・花粉〈おしべの先〉・粒のふちの点だけに使う**。CLAUDE.md「配色」に記録済み)。明るいレモン色・金色は使わない。
    (以下2行は、オーナーの許可が出る前の当初案の記録)
    パレット内でいちばん黄色に近い明るい暖色のため。ラベルには色の名前を書かない(「黄色い蜜腺」とは書かず「蜜腺(みつせん)」とする)ので、絵と文字は食い違わない。
    **`note-qa` が「本文の黄色とクリームが食い違う」と判断した場合も、ここで独自に黄色を足さない。**例外色を認めるかどうかはオーナーが決める(CLAUDE.md「配色」は全成果物で一貫させるルールのため)。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネル(ポインセチアの鉢植え)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・店員・先生・手・顔・目も含む)。ポインセチア・葉・鉢・月・電球に顔を描かない(擬人化しない。科学の図として描く)。
- **動物・ペット・昆虫(蜜腺に来るハチ・チョウを含む)は描かない。**本文176〜180行目(口に入れない・白い汁でかぶれる)に関わる、白い汁・しずく・折れた茎・どくろ・毒の印・注意の看板は描かない。
- **クリスマスの飾りにしない。**ツリー・オーナメント・リボン・蝶結び(本文24行目のプレゼントのリボンのたとえも描かない)・プレゼントの箱・ベル・ろうそく・星・雪・雪の結晶・
  サンタクロース・鉢を包む紙やホイル・値札・お店の棚・「メリークリスマス」などのあいさつの文字は描かない。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数字は、イラスト1の「粒1つ」「おしべが1本だけ」の「1」と、イラスト2の「1日」「1本」の「1」だけ。
  「12月」「10月」「14時間」「15時間」「12時間」「6〜8時間」「8〜10週間」「7〜10週間」「5月から7月」「1825年」「1829年」、時計の時刻・目盛り、
  機関名・地名・人名(東山植物園・名古屋・クレムソン大学・パデュー大学・テキサスA&M大学・アメリカ・メキシコ・愛知県・ジョエル・ロバーツ・ポインセット)、
  「ショウジョウボク」「猩々木」「アントシアニン」「シアチウム」「短日植物」「短日処理」「暗期中断」「フィトクロム」「体内時計」「フロリゲン」「電照菊」「キク」「ドクダミ」「ハナミズキ」「ヤマボウシ」「花粉」「黄色」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、苞=テラコッタ(すじは陰影色)、葉・茎=ディープティール(葉のすじは淡ティール)、
  粒(カップ)=淡ティール、めしべ=ディープティール、蜜腺・おしべの先=クリーム、鉢=クリーム、カバーのパネル=淡ティール、月=クリーム、
  イラスト2の昼と光のすき間=クリーム、夜=ディープティール、電球=クリーム、線・文字=ダークブラウン(夜の帯の中の「夜」の字だけクリーム)。
  赤・深紅・ピンク・緑・黄色・金色・白・黒・灰色・青・グラデーション・光のぼかしなど新しい色は使わない。
- 太陽・時計・カレンダー・地図・旗・建物・街灯・懐中電灯・クローゼット・ほかの植物や花(キク・ドクダミ等)・遺伝子や分子の図など、指定していないものは描かない。
  月はカバーだけ、電球はイラスト2だけ。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/poinsettia.png`、1280×670) | ✅ 生成済み(2026-12-22)。画像編集なし(生成画像が1280×670)。タイトル5行・一字一句一致(かぎかっこ1組)、苞はテラコッタで緑の葉と同じ先のとがった形・すじあり、葉はディープティール、真ん中に淡ティールの粒とふちのマスタードイエローの点、三日月1つを確認 |
| 解説イラスト1(`illustrations/poinsettia-01.png`、ポインセチア全体〈上の苞・下の緑の葉・真ん中の小さな粒〉と、粒1つ〈杯状花序〉を半分に切った拡大図) | ✅ 生成済み(2026-12-22)。全体図(苞=テラコッタ・緑の葉=ディープティール・粒の集まりを丸で囲み拡大の枠へ線)、拡大図(めしべが真ん中に1本でいちばん高い、おしべ、蜜腺が右のふちに1つ、花びらなし)、ラベルの対応を確認。指定とのちがい: おしべは4本(指定は5本ほど。本文は「いくつも」なので食い違わない)、カップは半分に切ったU字というより、ふちの開いたフォーク形の断面に近い、生成画像ではおしべの軸もマスタードイエローだった(例外色はおしべの先だけ)ため、PIL で軸の中をクリームに塗り替え、黄色は先の楕円(花粉)と蜜腺・粒のふちの点だけにした。カップの形とおしべの本数は note-qa の判断対象。1152×864を1200×900に拡大 |
| 解説イラスト2(`illustrations/poinsettia-02.png`、とぎれない長い夜と、夜のとちゅうに短い光が入る場合を、1日の帯2本でくらべる図) | ✅ 生成済み(2026-12-22)。2本の帯が同じ長さで昼の長さもそろい、下の帯の夜の真ん中に光のすき間1つ、上=苞が色づいた株、下=緑のままで粒の無い株を確認。生成画像では光のすき間の上の電球のガラスが黄色(例外色の対象外)だったため、PIL でクリームに塗り替えた(385画素)。1152×864を1200×900に拡大 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: soft mustard yellow (#e0b84c), used only for the tiny dots on the rims of the tiny cups at the center of the plant, and, in a magnified cup, for the stamen tips and the nectar gland. Do not use this yellow anywhere else. Do not introduce any other colors such as red, crimson, pink, green, bright yellow, lemon yellow, gold, white, black, gray or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors of the poinsettia plant are fixed in this picture: the colored leaves at the top of the plant, which are red in real life, are always flat terracotta orange with shadow-tone veins, never red, crimson or pink; ordinary green leaves and stems are always flat deep teal, with light teal veins on the leaves, never green; and the small parts that are yellow in real life, the nectar gland and the tips of the stamens, are always flat cream with a dark brown outline, never yellow or gold. The colored leaves at the top are leaves, not petals: whenever they appear, draw each one with exactly the same pointed oval leaf shape, the same center vein and the same side veins as the green leaves, only in a different color. Never draw petals anywhere in the image: no petals around the small round cups at the center of the plant, no petals inside the cups, and no flower that looks like a daisy, a rose, a lily, a tulip or a star-shaped flower with a yellow center. Whenever a whole poinsettia plant appears, draw it like this, unless this prompt says otherwise: it stands in one plain, simple flowerpot that is flat cream with a dark brown outline, with no pattern, no text, no wrapping and no saucer; its stems are thin deep teal lines; at the top of the stems is one ring of terracotta orange colored leaves spreading outward in all directions; exactly at the center of that ring is one small cluster of tiny round light teal cups packed close together, each with one tiny soft mustard yellow (#e0b84c) dot on its rim and no petals; and lower on the stems, below and partly behind the colored leaves, are larger deep teal leaves. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no poison signs, no skulls, no warning marks, no milky sap, no drops coming out of the plant and no broken stems. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, never give the plant, a leaf, the pot, the Moon, a light bulb or anything else a face, and do not draw animals, pets, insects, bees or butterflies. This is not a Christmas card: do not draw Christmas trees, ornaments, ribbons, bows, gift boxes, bells, candles, stars, snow, snowflakes, Santa Claus, wrapping paper or foil around the pot, price tags, shop shelves or any seasonal greeting. Do not draw the Sun, the Moon, light bulbs, street lamps, flashlights, clocks, watches, calendars, maps, flags, buildings, closets, other plants or flowers, or anything else, unless this prompt clearly asks for it.
```

色の使い分け(3枚で統一): 背景=クリーム、苞(色のついた葉)=テラコッタ+陰影色のすじ、緑の葉=ディープティール+淡ティールのすじ、茎=ディープティールの線、
粒(杯状花序のカップ)=淡ティール+ダークブラウンの線(全体図ではふちにクリームの小さな点)、めしべ=ディープティール、おしべ=ダークブラウンの細い軸+クリームの小さな楕円の先、
蜜腺=クリーム+太めのダークブラウンの線、鉢=クリーム+ダークブラウンの線、カバーのパネル=淡ティール、カバーの月=クリーム+ダークブラウンの線、
イラスト2の昼と光のすき間=クリーム、夜=ディープティール、電球=クリーム+ディープティールの口金+ダークブラウンの光の線、
文字・引き出し線・拡大の線・点線・矢印=ダークブラウン(夜の帯の中の「夜」の字だけクリーム)。

---

## 1. 記事カバー(`covers/poinsettia.png`, 1280×670)

本文冒頭のフック(12月にお店でよく見かける赤と緑のポインセチア。あの大きな赤いところは花びらではなく葉のなかまで、しかも夜の長さを測っている。本文4〜14行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に淡ティールのパネルと、ポインセチアの鉢植え1つ・小さな三日月1つ**の左右レイアウトにする
(既存カバーと同じ)。

**注意**:
- 苞はテラコッタ(赤・ピンクにしない)、葉はディープティール(緑にしない)。苞と葉は同じ葉の形・同じすじで描き、苞を丸い花びらにしない。苞の真ん中に小さな粒の集まりを描く。
- 三日月は「夜」を示す小さな目印。パネルの右上の角に1つだけ。星・雪・飾りは描かない。月に顔を描かない。
- ラベル・矢印・帯はカバーには描かない(仕組みはイラスト1・2で示す)。
- 人物・手・顔・動物・クリスマスの飾り・リボン・鉢の包み紙・値札・お店は描かない。タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, draw exactly one whole poinsettia plant as described in the style notes below, seen from the front and a little from above, centered horizontally in the panel. Its plain cream pot stands near the bottom of the panel, with a clear gap between the bottom of the pot and the bottom edge of the panel. The whole plant, including the pot, is about four fifths of the panel's height tall. The ring of terracotta orange colored leaves at the top is the largest and most eye-catching part: it is about three quarters of the panel's width across and is made of about eight pointed oval leaves, each with a shadow-tone center vein and side veins. At the exact center of this ring is one small cluster of about seven tiny round light teal cups, each with one tiny soft mustard yellow (#e0b84c) dot on its rim. Below the ring, about five larger deep teal leaves with light teal veins stick out to the left and right, with exactly the same pointed oval leaf shape and the same vein pattern as the colored leaves. In the upper right corner of the panel, not touching the plant, draw one small cream crescent moon with a dark brown outline, with no face and nothing around it. Do not draw anything else in the panel: no stars, no snow, no window frame, no table, no ribbons, no decorations and no labels.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
ポインセチアは、
なぜ冬に赤くなるの?
赤いのは花ではなく
葉のなかま、カギは
「夜の長さ」
The full title is 「ポインセチアは、なぜ冬に赤くなるの? 赤いのは花ではなく葉のなかま、カギは「夜の長さ」」 and every character must match it exactly, with no characters added, removed or changed. The first character of the first line is ポ with the small circle mark, not ボ. The fifth line is wrapped in one pair of Japanese corner brackets 「」, and both brackets must be drawn. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest line, the second line with ten characters including the question mark, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the plant, the pot and the moon must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: soft mustard yellow (#e0b84c), used only for the tiny dots on the rims of the tiny cups at the center of the plant, and, in a magnified cup, for the stamen tips and the nectar gland. Do not use this yellow anywhere else. Do not introduce any other colors such as red, crimson, pink, green, bright yellow, lemon yellow, gold, white, black, gray or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors of the poinsettia plant are fixed in this picture: the colored leaves at the top of the plant, which are red in real life, are always flat terracotta orange with shadow-tone veins, never red, crimson or pink; ordinary green leaves and stems are always flat deep teal, with light teal veins on the leaves, never green; and the small parts that are yellow in real life, the nectar gland and the tips of the stamens, are always flat cream with a dark brown outline, never yellow or gold. The colored leaves at the top are leaves, not petals: whenever they appear, draw each one with exactly the same pointed oval leaf shape, the same center vein and the same side veins as the green leaves, only in a different color. Never draw petals anywhere in the image: no petals around the small round cups at the center of the plant, no petals inside the cups, and no flower that looks like a daisy, a rose, a lily, a tulip or a star-shaped flower with a yellow center. Whenever a whole poinsettia plant appears, draw it like this, unless this prompt says otherwise: it stands in one plain, simple flowerpot that is flat cream with a dark brown outline, with no pattern, no text, no wrapping and no saucer; its stems are thin deep teal lines; at the top of the stems is one ring of terracotta orange colored leaves spreading outward in all directions; exactly at the center of that ring is one small cluster of tiny round light teal cups packed close together, each with one tiny soft mustard yellow (#e0b84c) dot on its rim and no petals; and lower on the stems, below and partly behind the colored leaves, are larger deep teal leaves. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no poison signs, no skulls, no warning marks, no milky sap, no drops coming out of the plant and no broken stems. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, never give the plant, a leaf, the pot, the Moon, a light bulb or anything else a face, and do not draw animals, pets, insects, bees or butterflies. This is not a Christmas card: do not draw Christmas trees, ornaments, ribbons, bows, gift boxes, bells, candles, stars, snow, snowflakes, Santa Claus, wrapping paper or foil around the pot, price tags, shop shelves or any seasonal greeting. Do not draw the Sun, the Moon, light bulbs, street lamps, flashlights, clocks, watches, calendars, maps, flags, buildings, closets, other plants or flowers, or anything else, unless this prompt clearly asks for it. In this image, the only plant is the one poinsettia in the panel, the only Moon is the small crescent moon in the panel, and there are no light bulbs, labels or arrows.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, greetings, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(ポインセチアは、/なぜ冬に赤くなるの?/赤いのは花ではなく/葉のなかま、カギは/「夜の長さ」)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「ポ」が「ボ」に〈半濁点と濁点の取り違え〉、「チ」が「ナ」「テ」に、「なぜ」「カギ」の濁点の欠落、
  「冬」「赤」「葉」「夜」「長」の字形崩れ、かぎかっこ「」の欠落・片方だけに特に注意)。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。株・鉢・月がパネルからはみ出していないか。
- **苞の描き方(最重要)**: 上の色のついた部分が、緑の葉と**同じ先のとがった葉の形で、すじがある**か。丸い花びら・ハート形の花びら・すじの無い花びらになっていないか。
  真ん中に、黄色い「花の中心」やしべの放射ではなく、淡ティールの小さな粒の集まりがあるか。
- **配色(最重要)**: 苞がテラコッタ(赤・深紅・ピンクになっていないか)、葉がディープティール(緑になっていないか)、粒のふちの点がマスタードイエロー(例外色。明るいレモン色・金色になっていないか、点以外に黄色が広がっていないか)か。
  ポインセチアは「赤と緑」の印象が強く、生成AIが赤・緑を持ち込みやすい。下記チェックリストの色チェックのコマンドでも確かめる。
- 月が三日月1つだけで、顔・星・雪が無いか。クリスマスの飾り・リボン・包み紙・値札・人物・手・動物・虫が描かれていないか。
- タイトル以外の英字・数字・色コード・あいさつ文(Merry Christmas 等)が紛れ込んでいないか。
- 配色・苞の形がパレットから外れていて再生成でも直らない場合は、まず「苞の色だけ赤い」等の色ずれを PIL で置き換える
  (赤系・緑系の画素をそれぞれテラコッタ・ディープティールに寄せる。線が消えないよう、ダークブラウンに近い画素は変えない)。苞の形が花びらのままなら再生成する。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉)。

---

## 2. 解説イラスト1: ポインセチア全体と、粒1つ(杯状花序)の拡大図(`illustrations/poinsettia-01.png`)

本文該当箇所: 64行目の📎(「本当の花は、真ん中の小さな粒」節の末尾、「真ん中に見える黄色いものは、蜜腺だったり、花粉だったりするのです。」の直後)。マーカーの文言:
「ポインセチア全体〈上の赤い苞・下の緑の葉・苞の真ん中の小さな粒〉と、粒1つ〈杯状花序〉の拡大図。カップの中のめしべだけの花1つと、おしべ1本だけの花いくつか、カップのふちの黄色い蜜腺を示す。花びらは描かない」

本文との対応:
- 赤いところは「苞(ほう)」。花のそばにつく、形や色の変わった葉(本文20〜22行目)。上のほうは赤く、下のほうは緑の葉。形やすじの通り方がにている。どちらも葉のなかま(本文28〜30行目)。
- 苞の真ん中に、緑や黄色の小さな粒が集まっている。粒の1つ1つが本当の花のまとまり(本文36〜38行目)。
- 粒は小さなカップの形で、中に小さな花がいくつも入っている。「杯状花序(はいじょうかじょ)」。「カップの形をした、花の集まり」(本文40〜46行目)。
- カップの中には、めしべだけの花が1つと、おしべだけの花がいくつも。おしべだけの花は、おしべが1本あるだけ。どちらの花にも花びらは無い(本文48〜50行目)。
- カップのふちに黄色いかたまり=蜜腺(本文56〜58行目)。花がさくと、カップの中からおしべが顔を出す(本文60行目)。
- 本文54行目(カップ自体も小さな苞がくっついてできたもの)は、ラベルが増えて図が混み合うため文字にはしない(カップの形だけ描く)。
  本文24行目のリボンのたとえ、32行目のアントシアニン、42行目の「シアチウム」は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **苞は葉の形で描く(最重要)**: 苞と緑の葉は、同じ先のとがった葉の形・同じ中央のすじと横のすじ。苞を丸い花びらにしない。「花びら」というラベルを付けない。
- **苞と葉の位置**: 苞は株のいちばん上で輪のように広がり、その真ん中に粒の集まり。緑の葉は苞より下(本文28行目)。上下を逆にしない。
- **拡大図の構造(最重要)**:
  - カップは**縦に半分に切った断面(U字)**で描き、中が見えるようにする。カップの中・まわりに花びら・がくを描かない。
  - **めしべだけの花は1つ**: カップの底の真ん中から立つ、ほかより背の高い1本。先が丸くふくらみ、小さな短い突起がある。ふちより少し上に出る。
  - **おしべだけの花は5つ**(本文の「いくつも」を、数えられる程度の本数にした): それぞれ**細い軸1本+小さな楕円の先1つ**。1本ずつ離して、カップの底から立てる。
    2本だけ先がふちから少し顔を出す(本文60行目)。おしべを束ねて1つの花にしない。
  - **蜜腺は1つ、右側のふちの上**: クリームの丸いかたまり。カップの中・底・左側のふち・めしべの上に描かない。2つ以上描かない。
- **ラベルの指す先**: 「めしべだけの花」→めしべの丸い先、「おしべだけの花/おしべが1本だけ」→おしべ1本の楕円の先、「蜜腺(みつせん)」→ふちの上のかたまり、
  「杯状花序(はいじょうかじょ)/カップの形をした、花の集まり」→カップ全体の下。取り違えないこと。
- 全体図の粒の集まりを小さな円で囲み、その円から拡大図の枠へ2本の細い線を引いて、「粒1つを大きくすると」がどこの話か分かるようにする。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children showing where the real flowers of a poinsettia are. It is not a technical chart: there are no axes, no grids, no rulers, no scales and no tick marks anywhere.

At the very top of the image, centered, write 「本当の花は、真ん中の小さな粒」 in bold dark brown.

Below the title, the image has a left part, about the left forty-five percent of the width, and a right part, the rest of the width, with no dividing line between them.

In the left part, draw one whole poinsettia plant as described in the style notes below, seen from the front and a little from above, centered in the left part, standing in its plain cream pot. The whole plant, including the pot, is about three fifths of the image height tall and about one third of the image width wide. At the top of the plant, the ring of terracotta orange colored leaves is made of about eight pointed oval leaves, each with a shadow-tone center vein and side veins. At the exact center of this ring is one small cluster of about seven tiny round light teal cups packed together, each with one tiny soft mustard yellow (#e0b84c) dot on its rim; there are no petals in this cluster and nothing in it looks like the center of a daisy. Lower on the stems, below the ring of colored leaves, about five larger deep teal leaves stick out to the left and right, with exactly the same pointed oval leaf shape and the same vein pattern as the colored leaves. Below the pot, centered on it, write 「ポインセチア全体」.

Labels for the plant, each with one thin straight dark brown leader line: to the upper left of the plant, write 「苞(ほう)」 in bold on one line and 「葉のなかま」 on the next line, with a leader line that ends on one of the terracotta orange colored leaves on the left side of the ring. To the lower left of the plant, write 「緑の葉」 in bold, with a leader line that ends on one of the deep teal leaves on the left side. Just above the ring of colored leaves, write 「小さな粒」 in bold, with a short leader line that goes straight down and ends just above the cluster of tiny cups. Draw one small dark brown circle around the whole cluster of tiny cups.

In the right part, draw one large rounded rectangle frame with a cream fill and a dark brown outline, filling most of the right part, with a clear margin from the right edge of the image. From the top and the bottom of the small circle around the cluster, draw two thin straight dark brown lines that go to the right and end at the upper left corner and the lower left corner of this frame, so that the frame clearly shows the cluster magnified. Lines and labels of the left part must not cross the frame.

At the top inside the frame, centered, write 「粒1つを大きくすると」 in bold.

In the middle of the frame, draw one of the tiny cups, magnified, seen from the side and cut down the middle like a cup cut in half, so that we can see inside it. The cup is a thick U shape: two thick upright light teal (#92b5ab) walls on the left and right, joined at the bottom by a thick rounded light teal bottom, all outlined in dark brown, with cream inside the U. The cup is about two fifths of the frame's width wide and a little less tall than it is wide, centered horizontally in the frame. Below the middle of the cup's bottom, draw one short thick deep teal stalk.

Inside the cup, from the middle of its bottom, draw exactly one pistil: one thin deep teal (#3a6960) stalk rising straight up, taller than everything else in the cup, so that its top rises a little above the rim of the cup. At its top is one rounded deep teal swelling, about twice as wide as the stalk, with a few tiny short tips on top. There is nothing around it: no petals, no sepals and no leaves.

Inside the cup, also from its bottom, draw exactly five stamens, two to the left of the pistil and three to the right of it, all separate from each other and from the pistil, with clear gaps between them. Each stamen is one thin dark brown stalk with one small soft mustard yellow (#e0b84c) oval tip with a dark brown outline at its top. The stamens are shorter than the pistil. The tips of three stamens stay inside the cup, below the rim, and the tips of the other two, one on each side of the pistil, just peek out a little above the rim. Each stamen stands alone: there are no petals, no sepals and no leaves around any of them, and they are not bundled together.

On top of the right wall of the cup, sitting on its rim, draw exactly one nectar gland: one small rounded soft mustard yellow (#e0b84c) lump with a thick dark brown outline, about twice as big as a stamen tip, bulging a little outward beyond the outer side of the wall. There is only one nectar gland in the whole picture: do not draw any other lumps on the rim, inside the cup, on the walls or at the bottom.

Labels inside the frame, each with one thin straight dark brown leader line; a leader line may cross a wall of the cup, but no label touches the cup: in the upper left part of the frame, below the frame's top text, write 「めしべだけの花」 in bold, with a leader line that ends on the rounded swelling at the top of the pistil. In the left part of the frame, at about the height of the middle of the cup, below the first label, write 「おしべだけの花」 in bold on one line and 「おしべが1本だけ」 on the next line, with a leader line that ends on the cream tip of the stamen nearest to the left wall. In the right part of the frame, at about the height of the rim, write 「蜜腺(みつせん)」 in bold, with a leader line that ends on the nectar gland. Below the cup and its stalk, centered in the frame, write 「杯状花序(はいじょうかじょ)」 in bold on one line and 「カップの形をした、花の集まり」 on the next line.

Below the frame, centered on it, write 「どちらの花にも、花びらはありません」 in bold.

Keep a clear empty margin above the title, below the bottom texts and at the left and right edges, about one twentieth of the image height, so that no text, plant, pot, frame or line touches or is cut off by the edges. Labels must not overlap the plant, the cup, the pistil, the stamens or the nectar gland, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: soft mustard yellow (#e0b84c), used only for the tiny dots on the rims of the tiny cups at the center of the plant, and, in a magnified cup, for the stamen tips and the nectar gland. Do not use this yellow anywhere else. Do not introduce any other colors such as red, crimson, pink, green, bright yellow, lemon yellow, gold, white, black, gray or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors of the poinsettia plant are fixed in this picture: the colored leaves at the top of the plant, which are red in real life, are always flat terracotta orange with shadow-tone veins, never red, crimson or pink; ordinary green leaves and stems are always flat deep teal, with light teal veins on the leaves, never green; and the small parts that are yellow in real life, the nectar gland and the tips of the stamens, are always flat cream with a dark brown outline, never yellow or gold. The colored leaves at the top are leaves, not petals: whenever they appear, draw each one with exactly the same pointed oval leaf shape, the same center vein and the same side veins as the green leaves, only in a different color. Never draw petals anywhere in the image: no petals around the small round cups at the center of the plant, no petals inside the cups, and no flower that looks like a daisy, a rose, a lily, a tulip or a star-shaped flower with a yellow center. Whenever a whole poinsettia plant appears, draw it like this, unless this prompt says otherwise: it stands in one plain, simple flowerpot that is flat cream with a dark brown outline, with no pattern, no text, no wrapping and no saucer; its stems are thin deep teal lines; at the top of the stems is one ring of terracotta orange colored leaves spreading outward in all directions; exactly at the center of that ring is one small cluster of tiny round light teal cups packed close together, each with one tiny soft mustard yellow (#e0b84c) dot on its rim and no petals; and lower on the stems, below and partly behind the colored leaves, are larger deep teal leaves. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no poison signs, no skulls, no warning marks, no milky sap, no drops coming out of the plant and no broken stems. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, never give the plant, a leaf, the pot, the Moon, a light bulb or anything else a face, and do not draw animals, pets, insects, bees or butterflies. This is not a Christmas card: do not draw Christmas trees, ornaments, ribbons, bows, gift boxes, bells, candles, stars, snow, snowflakes, Santa Claus, wrapping paper or foil around the pot, price tags, shop shelves or any seasonal greeting. Do not draw the Sun, the Moon, light bulbs, street lamps, flashlights, clocks, watches, calendars, maps, flags, buildings, closets, other plants or flowers, or anything else, unless this prompt clearly asks for it. In this image, the only plant is the one poinsettia in the left part, the only magnified cup is the one in the frame, and there is no Moon, no light bulb, no magnifying glass and no pollen cloud.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「本当の花は、真ん中の小さな粒」「ポインセチア全体」「苞(ほう)」「葉のなかま」「緑の葉」「小さな粒」「粒1つを大きくすると」「めしべだけの花」「おしべだけの花」「おしべが1本だけ」「蜜腺(みつせん)」「杯状花序(はいじょうかじょ)」「カップの形をした、花の集まり」「どちらの花にも、花びらはありません」. The parentheses are full-width Japanese parentheses. The only number allowed is the 1 in 粒1つ and in おしべが1本だけ. Do not draw any other numbers, and do not draw any other text, letters, English words, the word 花びら as a label, color names, symbols used as text or color codes anywhere in the image. The circle, the magnifying lines and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **苞の描き方(最重要)**: 上のテラコッタの部分が、下の緑の葉と**同じ先のとがった葉の形で、中央のすじと横のすじがある**か。丸い・ハート形・すじの無い花びらになっていないか。
  苞が株の**いちばん上**、緑の葉が**その下**か(上下が逆なら不採用)。「苞(ほう)/葉のなかま」の線がテラコッタの葉へ、「緑の葉」の線がディープティールの葉へ向いているか。
- **拡大図の構造(最重要)**:
  - カップが**半分に切ったU字の断面**で、中が見えるか(閉じたつぼの上に花が浮いていないか)。
  - めしべが**1本だけ**で、真ん中に立ち、いちばん背が高く、先が丸くふくらんでいるか。
  - おしべが**1本ずつ離れて**5本ほど立ち、それぞれ細い軸+小さな楕円の先か。おしべが束になって1つの花に見えていないか。2本ほどがふちから少し顔を出しているか。
  - **花びら・がく・葉が、めしべ・おしべ・カップのまわりに1枚も無いか**(ユリやチューリップのような1つのふつうの花になっていたら不採用)。
  - 蜜腺が**右側のふちの上に1つだけ**か。カップの中・底・左のふちにかたまりが無いか。蜜腺が2つ以上ある・ふち全体を囲む輪になっている場合は再生成か PIL。
- **ラベルの対応(最重要)**: 「めしべだけの花」→めしべの丸い先、「おしべだけの花/おしべが1本だけ」→おしべ1本の先、「蜜腺(みつせん)」→ふちのかたまり。
  めしべとおしべの取り違え、蜜腺のラベルがおしべの先を指している、が無いか。「杯状花序(はいじょうかじょ)/カップの形をした、花の集まり」がカップの下にあるか。
- **難しい漢字(最重要)**: 「苞」が「包」「抱」「泡」「苟」に、「杯状花序」の「杯」が「坏」「林」に、「序」が「字」に、「蜜腺」の「腺」が「線」「泉」に化けていないか。
  ふりがな「(ほう)」「(はいじょうかじょ)」「(みつせん)」の欠落・誤り(「はいじょうかしょ」等)が無いか。かっこが全角か。
- 全体図の粒の集まりが小さな円で囲まれ、そこから拡大図の枠へ2本の線が伸びているか。拡大図が全体図のどこの話か分かるか。
- 配色: 苞がテラコッタ、葉・めしべがディープティール、カップが淡ティール、おしべの先・蜜腺・全体図の粒のふちの点がマスタードイエロー(例外色)か(赤・緑・明るいレモン色・金色が使われていないか。黄色がほかの部分に広がっていないか)。
- 文字(本当の花/真ん中/小さな粒/ポインセチア全体/緑の葉/粒1つを大きくすると/めしべ/おしべ/花の集まり/花びらはありません)が崩れていないか
  (「粒」「緑」「全体」の字形、「ポ」の半濁点、「べ」「だけ」「ど」「び」の濁点、「カップ」の小さい「ッ」に注意)、端で切れていないか。
  「1」以外の数字・英字・色コード・「花びら」のラベル・「黄色」「花粉」の文字が紛れ込んでいないか。
- 人物・手・顔・虫(ハチ等)・虫めがね・クリスマスの飾り・白い汁が描かれていないか。
- **苞の形・拡大図の構造・ラベルの対応のどれかが再生成でも直らない場合は、拡大図の枠の中を PIL で作図し直す**
  (U字のカップ=太い線と弧、めしべ=線+円、おしべ=線+楕円、蜜腺=楕円、引き出し線=直線で、座標計算で正確に描ける。文字は IPAゴシックで描く。
  IPAGothic に「苞」「杯」「蜜」「腺」のグリフがあることは確認済み)。全体図の苞が花びらのままの場合は、全体図の再生成を優先する(株の絵は PIL では描きにくいため)。
  文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 3. 解説イラスト2: とぎれない長い夜と、夜のとちゅうに短い光が入る夜(`illustrations/poinsettia-02.png`)

本文該当箇所: 94行目の📎(「カギは「昼の短さ」ではなく「夜の長さ」」節の末尾、「アメリカのパデュー大学の園芸の解説では、クローゼットのドアを開けるだけでもおくれることがある、と注意しています。」の直後)。マーカーの文言:
「1日を表す2本の帯の比較。上=昼が短く、とぎれない長い夜 → 苞が赤く色づく。下=昼の長さは同じだが、長い夜のとちゅうに短い光〈電球や街灯〉が入る → 色づかない〈花をつくらない〉」

本文との対応:
- 秋から冬にかけて昼は短く、夜は長くなる。夜が長くなると花をつくる準備が始まり、枝の先の苞が赤く色づく(本文72〜74行目)。
- 植物が本当に測っているのは、暗い時間がとぎれずに何時間続くか、つまり夜の長さ(本文76〜78行目)。
- 長い夜のとちゅうで短い時間だけ光を当てる。昼の長さは何も変えていない。それなのに短日植物は花をつくらなくなる(本文80〜82行目)。これを「暗期中断」という(本文84行目)。
- とちゅうで光が当たると、植物は「長い夜だった」と受けとれなくなる(本文86行目)。夜に街灯や懐中電灯の光が当たると、花をつくるのがおくれる(本文90行目)。
- 本文88行目の「数を数える係」のたとえ、92行目のクローゼット、100行目以降のフィトクロム・体内時計・フロリゲン、120行目以降の短日処理の数値は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **帯の長さと向き(最重要)**: 2本の帯は同じ長さ・同じ高さで、左端と右端をそろえる。時間は**左から右**(帯の下に右向きの矢印と「時間の流れ」)。帯の中に時刻・目盛り・時計を描かない。
- **昼の長さは同じ(最重要)**: 2本とも、左から五分の二が昼(クリーム)、残り五分の三が夜(ディープティール)。昼と夜の境目の位置が上下でそろっている。
  夜の方を長くする(昼が短く、夜が長い。本文72行目)。この比は本文の数値ではなく「昼より夜が長い」を見せるための目安。
- **上の帯の夜はとぎれない(最重要)**: 夜の部分に、すき間・線・星・月・電球を描かない(「夜」の字だけ)。
- **下の帯の光(最重要)**: 夜の部分の**ちょうど真ん中**に、帯の長さの**三十分の一ほどの細い**クリームのすき間を1つ。昼の部分よりはっきり細い(昼と同じくらい太いと「昼が2回」に見える)。
  光のすき間の左右の夜は、どちらも上の帯の夜よりはっきり短い。すき間の真上に小さな電球の絵を1つ。
- **結果の対応(最重要)**: 上の帯 → 苞がテラコッタに色づき、真ん中に小さな粒がある株「苞が赤く色づく」。下の帯 → いちばん上の葉もディープティールのままで、粒が無い株「色づかない/(花をつくらない)」。
  上下を取り違えない。
- 「毎晩、」をラベルに付ける理由は冒頭の「📎マーカーから変えた点」のとおり。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children comparing two kinds of nights for a poinsettia plant. It is not a technical chart or a timeline: there are no axes, no grids, no tick marks, no clock faces, no hour numbers, no times of day and no numbers anywhere, except the 1 in the title listed at the end of this prompt.

At the very top of the image, centered, write 「1日を、1本の帯であらわすと」 in bold dark brown.

Below the title, there are two rows, an upper row and a lower row, with a clear gap between them. In each row, on the left, draw one long horizontal band: a flat rectangle with slightly rounded corners and a dark brown outline. Each band starts about one twentieth of the image width from the left edge of the image, is about six tenths of the image width long and about one eighth of the image height tall. The two bands have exactly the same length and the same height, and their left ends and their right ends are exactly lined up, one directly above the other. Each band shows one whole day, and time flows from left to right.

In the upper band, the left two fifths of the band are flat cream (#fbf3e4) for the daytime, and the remaining three fifths, from there to the right end of the band, are flat deep teal (#3a6960) for the night, separated by one straight vertical dark brown line. Inside the cream part, centered, write 「昼」 in dark brown. Inside the deep teal part, centered, write 「夜」 in cream. The deep teal night of the upper band is one single unbroken block from the day-night line to the right end of the band: there is no gap, no line, no light, no star, no moon and nothing else inside it except the one 「夜」 character. Just above the upper band, starting at its left end, write 「毎晩、とぎれない長い夜」 in bold.

In the lower band, the cream daytime part is exactly the same as in the upper band: the left two fifths of the band, with exactly the same length and position, so that the day-night lines of the two bands are exactly one above the other. Write 「昼」 in dark brown inside it. The remaining three fifths are deep teal night, except for one narrow flat cream slit exactly at the middle of the night part. The slit is about one thirtieth of the band's length wide, much narrower than the daytime part, and runs from the top to the bottom of the band, with one straight vertical dark brown line on each side. This slit is a short light in the middle of the night. The two deep teal pieces on the left and right of the slit are equally long; write 「夜」 in cream inside each of them. Directly above the slit, just above the band and not touching it, draw one small simple light bulb: a cream round bulb with a dark brown outline, a small deep teal base pointing up, and four or five short straight dark brown rays around the bulb. Just below the lower band, starting at its left end, write 「毎晩、夜のとちゅうに短い光」 in bold.

In the gap between the two bands, draw one thin vertical dashed dark brown line that starts at the bottom of the upper band's day-night line and goes straight down to the top of the lower band's day-night line. To the left of this dashed line, in the gap between the bands, centered over the daytime parts, write 「昼の長さは、同じ」. The light bulb is to the right of the dashed line and does not touch the text.

Below the label of the lower band, draw one thin straight dark brown arrow pointing to the right, starting exactly below the left end of the bands and ending exactly below their right end, and write 「時間の流れ」 just below the middle of the arrow.

To the right of each band, draw one short thick dark brown arrow pointing right, starting a little to the right of the band's right end, and to the right of the arrow draw one small whole poinsettia plant in its plain cream pot, about one and a half times as tall as a band, completely inside the image with a clear margin from the right edge. The plant to the right of the upper band is drawn as described in the style notes below: at its top is a ring of terracotta orange colored leaves with shadow-tone veins, with a small cluster of tiny round light teal cups at its center, and below them are deep teal leaves. Below this plant, centered on it, write 「苞が赤く色づく」 in bold. The plant to the right of the lower band has exactly the same shape and size, but every one of its leaves, including the ring of leaves at the top, is deep teal with light teal veins, and there is no cluster of tiny cups at its center: it has no terracotta orange leaves and no small cups at all. Below this plant, centered on it, write 「色づかない」 in bold on one line and 「(花をつくらない)」 on the next line.

At the bottom of the image, below the text 「時間の流れ」, centered across the whole image, write the sentence とちゅうで光が当たると、植物は「長い夜だった」と受けとれなくなる in bold dark brown, exactly as written here, including its one pair of Japanese corner brackets around 長い夜だった.

Keep a clear empty margin above the title, below the bottom sentence and at the left and right edges, about one twentieth of the image height, so that no text, band, arrow, bulb or plant touches or is cut off by the edges. Labels must not overlap the bands, the bulb, the arrows or the plants.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: soft mustard yellow (#e0b84c), used only for the tiny dots on the rims of the tiny cups at the center of the plant, and, in a magnified cup, for the stamen tips and the nectar gland. Do not use this yellow anywhere else. Do not introduce any other colors such as red, crimson, pink, green, bright yellow, lemon yellow, gold, white, black, gray or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors of the poinsettia plant are fixed in this picture: the colored leaves at the top of the plant, which are red in real life, are always flat terracotta orange with shadow-tone veins, never red, crimson or pink; ordinary green leaves and stems are always flat deep teal, with light teal veins on the leaves, never green; and the small parts that are yellow in real life, the nectar gland and the tips of the stamens, are always flat cream with a dark brown outline, never yellow or gold. The colored leaves at the top are leaves, not petals: whenever they appear, draw each one with exactly the same pointed oval leaf shape, the same center vein and the same side veins as the green leaves, only in a different color. Never draw petals anywhere in the image: no petals around the small round cups at the center of the plant, no petals inside the cups, and no flower that looks like a daisy, a rose, a lily, a tulip or a star-shaped flower with a yellow center. Whenever a whole poinsettia plant appears, draw it like this, unless this prompt says otherwise: it stands in one plain, simple flowerpot that is flat cream with a dark brown outline, with no pattern, no text, no wrapping and no saucer; its stems are thin deep teal lines; at the top of the stems is one ring of terracotta orange colored leaves spreading outward in all directions; exactly at the center of that ring is one small cluster of tiny round light teal cups packed close together, each with one tiny soft mustard yellow (#e0b84c) dot on its rim and no petals; and lower on the stems, below and partly behind the colored leaves, are larger deep teal leaves. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no poison signs, no skulls, no warning marks, no milky sap, no drops coming out of the plant and no broken stems. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, never give the plant, a leaf, the pot, the Moon, a light bulb or anything else a face, and do not draw animals, pets, insects, bees or butterflies. This is not a Christmas card: do not draw Christmas trees, ornaments, ribbons, bows, gift boxes, bells, candles, stars, snow, snowflakes, Santa Claus, wrapping paper or foil around the pot, price tags, shop shelves or any seasonal greeting. Do not draw the Sun, the Moon, light bulbs, street lamps, flashlights, clocks, watches, calendars, maps, flags, buildings, closets, other plants or flowers, or anything else, unless this prompt clearly asks for it. In this image, the only light bulb is the one small bulb above the slit in the lower band, the only plants are the two small potted poinsettias on the right, and there is no Sun, no Moon, no stars, no street lamp, no window and no clock.

All Japanese text must be crisp, correctly formed characters, large enough for children to read. Every text is dark brown, except the 「夜」 characters inside the deep teal night parts, which are cream. The only text allowed in the image is these Japanese words and sentences: 「1日を、1本の帯であらわすと」「毎晩、とぎれない長い夜」「毎晩、夜のとちゅうに短い光」「昼の長さは、同じ」「時間の流れ」「苞が赤く色づく」「色づかない」「(花をつくらない)」 and the bottom sentence とちゅうで光が当たると、植物は「長い夜だった」と受けとれなくなる, each written exactly once; 「昼」, written exactly twice, once in each band; and 「夜」, written exactly three times, once in the upper band and twice in the lower band. The parentheses are full-width Japanese parentheses. The only number allowed is the 1 in 1日 and in 1本 in the title. Do not draw any other numbers, such as hours, times, clock numbers, days, weeks or months, and do not draw any other text, letters, English words, symbols used as text or color codes anywhere in the image. The bands, the slit, the dashed line, the arrows, the bulb and its rays are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **帯の長さ・向き(最重要)**: 2本の帯が同じ長さで、左端・右端が上下でそろっているか。「時間の流れ」の矢印が**右向き**か。
  下記チェックリストの帯の測定コマンドで、帯の左端・右端の x 座標を測る(上下の差が帯の長さの百分の二以内を目安)。
- **昼の長さが同じか(最重要)**: 2本とも、昼(クリーム)が左側にあり、長さと位置が上下でそろっているか(測定コマンドで昼の区間の長さを比べ、差が帯の長さの百分の二以内を目安)。
  昼が夜より短いか(昼≒五分の二、夜≒五分の三)。どちらかの帯で昼が右側・昼の方が長い・昼の長さが上下でちがう、になっていたら不採用(本文82行目「昼の長さは、何も変えていません」と矛盾する)。
- **上の帯の夜がとぎれていないか(最重要)**: 上の帯の夜の部分に、クリームのすき間・線・星・月・電球が無いか。
- **下の帯の光のすき間(最重要)**: クリームのすき間が**1つだけ**、夜の部分の**真ん中あたり**(左右の夜の長さの比がおよそ1対1。2対3〜3対2を許容)にあるか。
  すき間の幅が帯の長さの**二十分の一以下**か(昼の部分と同じくらい太いと「昼が2回」に見えるので不採用)。すき間の真上に電球が1つあるか。
- **結果の対応(最重要)**: 上の帯の右の株が**テラコッタの苞+真ん中の粒**で「苞が赤く色づく」、下の帯の右の株が**上の葉もディープティールで粒が無い**で「色づかない/(花をつくらない)」か。
  上下の取り違え・両方とも色づいている・下の株にテラコッタの葉が残っている、になっていたら不採用。
- **時刻・数字が無いか(最重要)**: 帯の中・上・下に、時刻(0・6・12・18・24 等)・目盛り・時計・「AM」「PM」・「時間」の数値が描かれていないか。数字はタイトルの「1日」「1本」の「1」だけか。
- ラベルの対応: 上の帯の上=毎晩、とぎれない長い夜、下の帯の下=毎晩、夜のとちゅうに短い光、帯のあいだ=昼の長さは、同じ(点線が昼と夜の境目を結んでいるか)。
  「昼」「夜」が正しい区間に入っているか(クリームに「昼」、ディープティールに「夜」)。
- 文字(帯/毎晩/とぎれない/長い夜/短い光/昼の長さ/時間の流れ/苞が赤く色づく/色づかない/花をつくらない/植物/受けとれなくなる)が崩れていないか
  (「苞」が「包」「抱」に、「帯」「毎晩」「植物」の字形、「づ」「だ」「ぎ」の濁点、「とちゅう」の小さい「ゅ」に注意)、端で切れていないか。
  下の文のかぎかっこ「長い夜だった」が1組あるか。英字・色コード・「電球」「街灯」「暗期中断」の文字が紛れ込んでいないか。
- 太陽・月・星・街灯・窓・時計・人物・顔が描かれていないか。赤・緑・黄色(電球が黄色になりやすい)・黒・灰色が使われていないか。
- **帯の長さ・昼の長さ・光のすき間・時刻の数字のどれかが再生成でも直らない場合は、帯の部分(2本の帯・点線・「昼の長さは、同じ」・時間の矢印)を PIL で作図し直す**
  (帯=長方形、昼と夜=長方形の塗り分け、光のすき間=細い長方形、点線=短い線の並び、電球=円+小さな長方形+短い線、矢印=線と三角形で、座標計算で正確に描ける。
  帯の長さを720ピクセル〈1200×900のとき〉、昼を288ピクセル、すき間を24ピクセルにして夜の真ん中に置く。文字は IPAゴシックで描く)。
  結果の株(上下の取り違え・下の株にテラコッタが残る)が直らない場合は、下の株のテラコッタの画素を PIL でディープティールに置き換え、真ん中の粒をディープティールの葉の色で塗りつぶすか、再生成する。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1・2は1200×900px(4:3)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/poinsettia.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/poinsettia-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/poinsettia-02.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になることがある。その場合は `/usr/bin/python3` で実行する)
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと帯の長さの比・円の形がゆがむため)
- [ ] **色チェック(3枚とも)**: パレット外の赤・ピンク・緑・黄色の画素の割合を測る(黄色は例外色の小さな点・おしべの先・蜜腺の分だけ検出されるので、黄色の値は目視でその部分だけか確かめる)。どれかが **1% を超えたら**、その色の部分を目視で確認し、パレットの色に置き換えるか再生成する
  (既存の採用済み画像〈雲・犬の肉球のカバー、温泉のイラスト1・2〉で試すと、赤・ピンク・黄は0%、緑は線の縁のにじみで最大0.56%だった。テラコッタ・陰影色・ディープティールは検出しないことを確認済み)
  ```bash
  for f in covers/poinsettia.png illustrations/poinsettia-01.png illustrations/poinsettia-02.png; do python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'緑',f(lambda r,g,b:g>r+25 and g>b+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] **イラスト2の帯の測定**: 2本の帯それぞれの、「昼」「夜」の字にかからない高さ(帯の上端から四分の一ほど下)の y 座標を目視で決め、横一列の色の区間を出す。
  上下の帯で、昼(クリーム)の区間の始まりと長さ、夜(ティール)の区間の終わりがそろっているか、下の帯だけに細いクリームの区間(光のすき間)が夜の真ん中に1つあるかを確かめる。
  下のコマンドの `Y1=` `Y2=` に、上の帯・下の帯の y 座標を入れて実行する(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。字下げがあると Python がエラーになる)。
  合成した図で動作確認済み。出力の例: `クリーム 104-372(269px) / 線 373-376(4px) / ティール 377-571(195px) / クリーム 575-592(18px) / ティール 596-786(191px)`

```bash
Y1=200; Y2=450
python3 - illustrations/poinsettia-02.png $Y1 $Y2 <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size
P={'クリーム':(0xfb,0xf3,0xe4),'ティール':(0x3a,0x69,0x60),'線':(0x48,0x36,0x28),'淡ティール':(0x92,0xb5,0xab),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c)}
def nm(c):return min(P,key=lambda k:sum((a-b)**2 for a,b in zip(c,P[k])))
for y in map(int,sys.argv[2:]):
    segs=[];prev=None
    for x in range(W):
        n=nm(im.getpixel((x,y)))
        if n!=prev:segs.append([n,x,x]);prev=n
        else:segs[-1][2]=x
    print('y=%d:'%y,' / '.join('%s %d-%d(%dpx)'%(n,a,b,b-a+1) for n,a,b in segs if b-a+1>=4))
EOF
```
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認(「苞」「杯状花序」「蜜腺」「粒」「帯」「毎晩」の字形、ふりがな、全角かっこ・かぎかっこの欠落、
  「ポ」の半濁点、濁点、小さい「ッ」「ゅ」)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「ポインセチアは、なぜ冬に赤くなるの? 赤いのは花ではなく葉のなかま、カギは「夜の長さ」」・43字。かぎかっこ1組)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、株・鉢・月がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「poinsettia」「Merry Christmas」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **全画像共通: 苞が緑の葉と同じ先のとがった葉の形で、すじがあるか。花びら(丸い花びら・ふつうの花の形・黄色い花の中心)がどこにも無いか(最重要)**
- [ ] **全画像共通: 苞=テラコッタ、葉=ディープティール、蜜腺・おしべの先・粒のふちの点=マスタードイエロー(例外色)で、赤・ピンク・緑・明るいレモン色が使われておらず、黄色がそれ以外の部分に使われていないか(最重要)**
- [ ] **イラスト1: カップがU字の断面で、めしべが真ん中に1本(いちばん背が高い)、おしべが1本ずつ離れて5本ほど、蜜腺が右のふちの上に1つだけか。ラベルの指す先が正しいか(最重要)**
- [ ] **イラスト2: 2本の帯が同じ長さでそろい、昼の長さと位置が上下で同じか。上の夜はとぎれず、下の夜の真ん中に細い光のすき間が1つあるか。時間の矢印が右向きか(最重要)**
- [ ] **イラスト2: 上の帯→苞が色づき粒がある株、下の帯→上の葉もディープティールで粒が無い株か。時刻・目盛り・時計・「1」以外の数字が無いか(最重要)**
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1は拡大図の枠の中、イラスト2は帯の部分、カバーはタイトルの焼き込みか色の置き換え。文字だけの崩れは IPAゴシックで書き直し)
- [ ] 全画像共通: 人物・手・顔(株・月・電球の顔を含む)・動物・虫が描かれていないか
- [ ] 全画像共通: クリスマスの飾り(ツリー・リボン・プレゼント・星・雪・ベル・サンタ)・鉢の包み紙・値札・お店・白い汁・毒の印が無いか
- [ ] 本文にない具体的な数値・固有名詞(12月・10月・14時間・15時間・12時間・6〜8時間・8〜10週間・7〜10週間・1825年・1829年・時計の時刻・東山植物園・クレムソン大学・パデュー大学・テキサスA&M大学・メキシコ・アメリカ・ポインセット・ショウジョウボク・アントシアニン・シアチウム・短日植物・暗期中断・フィトクロム・フロリゲン・電照菊・ドクダミ等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/poinsettia.png` /
`illustrations/poinsettia-01.png`(ポインセチア全体〈上の苞・下の緑の葉・真ん中の小さな粒〉と、粒1つ〈杯状花序〉を半分に切った拡大図)/
`illustrations/poinsettia-02.png`(とぎれない長い夜と、夜のとちゅうに短い光が入る場合を、1日の帯2本でくらべる図)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/poinsettia-01.png` … `articles/poinsettia.md` 64行目の📎(「本当の花は、真ん中の小さな粒」節の末尾、「真ん中に見える黄色いものは、蜜腺だったり、花粉だったりするのです。」の直後)
- `illustrations/poinsettia-02.png` … `articles/poinsettia.md` 94行目の📎(「カギは「昼の短さ」ではなく「夜の長さ」」節の末尾、「アメリカのパデュー大学の園芸の解説では、クローゼットのドアを開けるだけでもおくれることがある、と注意しています。」の直後)
