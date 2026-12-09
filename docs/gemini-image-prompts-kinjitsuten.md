# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」は整形前の下書きの行番号。イラスト1の挿入位置は、Opus QA 1回目で「北半球が太陽のほうへかたむく時期が、…冬です。」の直後へ移動しており、`articles/kinjitsuten.paste-guide.md` を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「夏が暑いのは、太陽に近いから?」(`articles/kinjitsuten.md`)用イラスト一式
**確定タイトル**: 「夏が暑いのは、太陽に近いから? 地球が太陽にいちばん近づくのは、日本が真冬の1月」(40字。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・ライデンフロスト効果 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・角度の目安など)はすべて英単語で書き**、
  アラビア数字は描かせたいラベル(「1月」「7月」「約23.4度」)と色コードの中にしか出てこないようにしている。
- **イラスト1は科学的に誤りやすい**ため、次の3点を具体的に書き、確認ポイントで最重要にしている。崩れていて再生成でも直らない場合は
  PIL で作図し直す可能性を確認ポイントに明記している。
  1. 軌道は「コインを正面から見たような、本当の円」と指定し、細長い楕円・遠近法でつぶれた円にしない
     (本文46行目で「本の図では…細長い楕円にかかれていることがあります。でも本物は、円とほとんど見分けがつかない」と書いているため)。
     太陽のずれも「半径の三十分の一ほど」とごくわずかにし、近日点と遠日点の距離の差を誇張しない。
     (※後の Opus QA で、実際の離心率約0.017に合うのは「半径の六十分の一ほど」で、三十分の一では距離の差が約2倍になると指摘された。
     採用画像は PIL で六十分の一に合わせてある。再生成するときは、プロンプトの「one thirtieth」を「one sixtieth」に読み替えること)
  2. 地軸の傾きは「2つの地球で平行。どちらも上端(北極側)が**画像の左上**へ傾く」と、画像のどちら向きに傾くかを指定している。
     左の地球(1月の初めごろ)は太陽が右にあるので北極側が太陽から遠ざかり、右の地球(7月の初めごろ)は太陽が左にあるので
     北極側が太陽に向く。生成AIは2つの地球の傾きを鏡像にしがちなので、「鏡像にしない」「どちらもまっすぐ立てない」と明記している。
     北極側の端にテラコッタの小さな点を付け、向きを目視で確かめられるようにしている。
  3. 描いてよい文字を必要最小限(太陽・1月の初めごろ・近日点・北半球は冬・7月の初めごろ・遠日点・北半球は夏・地軸・約23.4度)に限定している。
- イラスト2は、**同じ懐中電灯・同じ本数の光の線(5本)**で描き、「光の量は同じで、散らばり方だけが違う」ことを絵で示している。
  さらに、レンズから光の当たる場所の中心までの距離を左右でそろえ、「距離ではなく角度の違い」であることを崩さないようにしている
  (この記事の主題は「季節は距離ではなく傾きで決まる」なので、図2で距離の差を持ち込まない)。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の丸い窓(太陽と地球の絵)との非重複を明記している。
  カバーの軌道も楕円にせず、本当の円で描く指定にしている。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・手・顔・目も含む)。特に、太陽をまぶしそうに見上げる人物・太陽を見つめる人物は描かない
  (本文90行目「太陽そのものは、ぜったいに直接見ないでくださいね」と矛盾するため)。イラスト2の懐中電灯も、手で持たせず宙に浮かせる。
- **太陽・地球に顔を描かない**(科学の図として描く)。地球は実在の世界地図を描かず、ティールの球に淡いティールのやわらかい陸の形を少し置く程度にする
  (地図の形を誤って描くのを避けるため)。
- **本文にない数値・固有名詞を描き込まない。**距離の数値(1億4700万km・1億5200万km・500万km・1億5000万km)、割合(3%)、
  日付(1月3日)、年(2027年)、日数(186日)、人名(ケプラー)、国名(オーストラリア)は**画像には入れない**。
  描いてよい数字は、イラスト1の「1月」「7月」「約23.4度」と、カバーのタイトル内の「1」だけ。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 太陽=テラコッタオレンジ(光線は陰影色)、地球=ディープティール+淡ティール、
  線・文字=ダークブラウン、背景=クリーム。黄色・白・黒・青・グラデーション・光のぼかし(グロー)など新しい色は使わない。
- 月・他の惑星・星空・ロケット・温度計など、指定していないものは描かない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/kinjitsuten.png`、1280×670) | ✅ 生成・保存済み。生成画像では太陽が軌道の中心ぴったりにあったため、PILで太陽を左へ3ピクセル(軌道半径の約六十分の一。カバーは生成画像も保存画像も1280ピクセル幅)ずらした。地球に実在の世界地図が描かれていたため、イラスト1と同じ、淡ティールの陸を置いた単純な球に描き直した |
| 解説イラスト1(`illustrations/kinjitsuten-01.png`、ほぼ円の公転軌道・近日点と遠日点・同じ向きにかたむいた地軸) | ✅ 生成・保存済み。地軸は2本とも平行(垂直から約22度、上端が左上)で中心を通ることをコードで確認。ただし右の地球の赤道の点線が地軸と直角でなく(右下がり)、2つの地球に実在の世界地図が描かれていたため、PILで2つの地球の中身を、淡ティールの陸を置いた単純な球と、地軸に直角な赤道の点線で描き直した。太陽が軌道の中心ぴったりにあったため、左へ5ピクセル(軌道半径の約六十分の一。生成画像の1344ピクセル幅で。保存した1200ピクセル幅では約4.5ピクセル)ずらした |
| 解説イラスト2(`illustrations/kinjitsuten-02.png`、懐中電灯を真上から/ななめから当てたときの比較) | ✅ 生成・保存済み。生成画像では右の懐中電灯のレンズから光の当たる場所までの距離が左の約1.4倍で、光の線も大きく広がっていたため、PILで右の懐中電灯を自分の向きに沿って光の当たる場所へ近づけ(距離を左とそろえた。この生成画像の1344ピクセル幅で約185ピクセル)、光の線5本を左と同じ程度の広がりで描き直した。それに合わせて淡ティールの楕円を、左の丸の約1.4倍の横幅(この角度で同じ光が当たったときの広がり)に描き直した |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, white, black or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never show anyone looking at the Sun. Whenever the Sun appears, draw it as a terracotta orange disk with short simple rays in its shadow tone and a dark brown outline, with no face. Whenever the Earth appears, draw it as a simple round globe in deep teal with a few soft rounded land patches in light teal and a dark brown outline, with no face, no clouds and no real world map. Do not draw the Moon, other planets, stars, comets, rockets, thermometers or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、太陽=テラコッタオレンジ(光線は陰影色)、地球=ディープティール+淡ティールの陸、
地球の通り道(公転軌道)・地軸・線・文字=ダークブラウン、北極側の目印の点=テラコッタオレンジ、赤道の点線=クリーム、
カバーの丸い窓=淡ティール、イラスト2の暗い部屋=壁ディープティール・床ダークブラウン、懐中電灯=テラコッタオレンジ、
明るい光=クリーム、うす暗い光=淡ティール。

---

## 1. 記事カバー(`covers/kinjitsuten.png`, 1280×670)

本文冒頭のフック(地球が1年でいちばん太陽に近づくのは、日本が真冬の1月)を絵にする。タイトルは確定済みなので、
そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に太陽と地球の丸い窓**の左右レイアウトにする。

**注意**: 軌道は**本当の円**で描き、細長い楕円にしない(本文46行目の内容と矛盾させない)。地球は1つだけ、太陽にいちばん近い位置
(円の左端)に置く。カバーでは地軸を描かない(小さい絵で傾きの向きを誤って描くのを避けるため。地軸の説明はイラスト1で行う)。
寒さを示す雪・マフラー等も描かない(1月でも南半球は夏であり、「地球全体が冬」と誤解させないため)。人物は描かない。
タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one large circle with a light teal (#92b5ab) fill and a thick dark brown outline, like a round window looking out into space from above. The window is vertically centered and stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the window, draw the path of the Earth around the Sun as one thin dark brown line forming a smaller circle, centered in the window, with a diameter of about two thirds of the window's diameter. This path is a true round circle, as round as a coin seen straight from the front; it must not be squashed into an oval, stretched sideways or drawn in perspective.

Draw the Sun as a terracotta orange (#e08454) disk with short simple triangular rays in its shadow tone (#bf673c) and a dark brown outline, with no face, about one third of the path's diameter wide. Place the Sun almost exactly at the center of the path circle, shifted only very slightly toward the left, by a tiny amount that is hardly noticeable; do not exaggerate this shift.

Draw exactly one Earth, a small simple round globe in deep teal (#3a6960) with a few soft rounded land patches in light teal and a dark brown outline, about one third of the Sun's width. Place the Earth on the path line at the leftmost point of the path circle, level with the Sun, so that it sits on the side where the Sun is slightly closer. Do not draw an axis line, an arrow, snow, a scarf or any other decoration on or around the Earth. Do not draw any other Earths, planets, the Moon, stars, people or labels.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
夏が暑いのは、
太陽に近いから?
地球が太陽に
いちばん近づくのは、
日本が真冬の1月
The full title is 「夏が暑いのは、太陽に近いから? 地球が太陽にいちばん近づくのは、日本が真冬の1月」 and every character must match it exactly, with no characters added, removed or changed. Choose a font size so that the longest line, the fourth line with ten characters, fits within the left area without touching the window; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the window must not overlap, and the Sun, the Earth and the path must stay completely inside the window.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, white, black or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never show anyone looking at the Sun. Whenever the Sun appears, draw it as a terracotta orange disk with short simple rays in its shadow tone and a dark brown outline, with no face. Whenever the Earth appears, draw it as a simple round globe in deep teal with a few soft rounded land patches in light teal and a dark brown outline, with no face, no clouds and no real world map. Do not draw the Moon, other planets, stars, comets, rockets, thermometers or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written in those five lines; the only digit allowed is the single 「1」 in 「1月」 at the end of the title. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(夏が暑いのは、/太陽に近いから?/地球が太陽に/いちばん近づくのは、/日本が真冬の1月)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「暑」「陽」「近」「球」「真冬」の字形崩れ、「1月」の「1」の欠落・「11月」「7月」等への化けに特に注意)。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右の丸い窓が重なっていないか。
- **軌道が本当の円か(最重要)**: 横長・縦長の楕円や、斜めから見たようにつぶれた円になっていないか。
- 太陽のずれがごくわずかで、**左向き**(地球のある側)か。太陽が右にずれていると、左の地球が「遠い側」になり近日点と矛盾する。大きくずれていないか。
- 地球が1つだけで、軌道の左端(太陽に近い側)にあるか。地軸・雪・マフラー・顔が描かれていないか。
- 人物・目・手・月・星・ロゴが描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。黄色・白・青など新しい色が使われていないか。

---

## 2. 解説イラスト1: ほぼ円の公転軌道と、同じ向きにかたむいた地軸(`illustrations/kinjitsuten-01.png`)

本文該当箇所: 32行目の📎(「地球は、ほぼまん丸のコースを回っている」節の末尾)。要旨:
- 公転軌道は**ほぼ円**(本文20行目「ほぼまん丸」、46行目「円とほとんど見分けがつかない」)。図では本当の円で描く。
- 太陽は中心から**ほんの少しだけ**ずれた位置(本文22行目)。ずれる向きは近日点(1月)の側=左。
- 左の地球: 「1月の初めごろ」「近日点」。右の地球: 「7月の初めごろ」「遠日点」(本文28行目)。
- 地軸は約23.4度かたむき、**向きを変えないまま**回る(本文56〜58行目)。左右の地球の地軸は平行。
- 1月ごろは北半球が太陽と反対側、7月ごろは太陽側にかたむく(本文62行目「北半球が太陽のほうへかたむく時期が、北半球の夏です。
  太陽と反対のほうへかたむく時期が、冬です」)。これを「北半球は冬」「北半球は夏」のラベルで添える。

**重要(内容面・科学的な正確さ)**:
- **地軸の向き(最重要)**: 2つの地球とも、地軸の上端(北極側。テラコッタの点で示す)が**画像の左上**へ傾く。
  左の地球では太陽が右にあるので、北極側は太陽から遠ざかる → 北半球は冬。右の地球では太陽が左にあるので、北極側は太陽に向く → 北半球は夏。
  2本の地軸は平行で、鏡像(左の地球は左上、右の地球は右上)にしてはいけない。
- 傾きの大きさは「直角の四分の一ほど」(約22.5度)と英単語で指定(実際の23.4度に近い)。分度器・目盛りは描かない。
- **軌道は本当の円**。遠近法でつぶれた円(教科書でよくある斜めから見た図)にしない。そのため、軌道は真上から見た形、
  地球は横から見た形で描く「模式図」になる(地軸の傾きを見せるための、絵本でよく使われる描き方)。
- 太陽のずれは**半径の三十分の一ほど**と指定した(※この指定は計算の誤り。実際の離心率約0.017に合うのは半径の六十分の一ほどで、採用画像は PIL で六十分の一に合わせてある)。近日点と遠日点の距離の差を誇張しない。
  見た目で「ほとんど同じ距離」に見えるのが正しい(本文38〜46行目の「3%あまり」「ほとんどまん丸」に合わせる)。
- 太陽・地球の大きさ、太陽と地球の距離は実際の比率ではない(模式図)。距離の数値は描かない。
- 公転の向きを示す矢印は描かない(本文で扱っていないため。向きを誤って描くのを避ける)。
- 「北極」「赤道」のラベルは付けない(文字を増やさないため)。北極側はテラコッタの点、赤道はクリームの点線で示す。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture for children showing the Earth going around the Sun, not a technical chart: there are no axes, no grids, no scales, no protractors, no tick marks, no distance lines and no arrows along the path anywhere.

In the middle of the image, draw the path of the Earth around the Sun as one thin dark brown line forming a large circle, centered in the image, with a diameter of about two thirds of the image height. This path is a true round circle, as round as a coin seen straight from the front; it must not be squashed into an oval, stretched sideways or drawn in perspective. The path is seen from straight above, while the Earths on it are drawn seen from the side, like in a picture book.

Draw the Sun as a terracotta orange (#e08454) disk with short simple triangular rays in its shadow tone (#bf673c) and a dark brown outline, with no face, about one third of the path's diameter wide. Place the Sun almost exactly at the center of the path circle, shifted only very slightly toward the left, by a tiny amount of about one thirtieth of the path's radius, so that the shift is hardly noticeable; do not exaggerate this shift. Write 「太陽」 just below the Sun, inside the path circle.

Draw exactly two Earths, both exactly the same size, each about one tenth of the image height wide. One Earth sits on the path line at its leftmost point, level with the Sun, and the other sits on the path line at its rightmost point, also level with the Sun. Because the Sun is shifted only very slightly to the left, the left Earth is just a tiny bit closer to the Sun than the right Earth, and the two distances look almost the same. Each Earth is a simple round globe in deep teal (#3a6960) with a few soft rounded land patches in light teal (#92b5ab) and a dark brown outline, with no face, no clouds, no real world map and no day and night shading.

Through each Earth, draw its axis as one straight dark brown line that passes through the center of the globe and sticks out a little beyond the globe at both ends, like the stick through a spinning top. Put one small terracotta orange dot on the upper end of each axis, to mark the north pole end. The two axes are tilted in exactly the same direction and are parallel to each other: on both Earths, the upper end of the axis, with the terracotta dot, leans toward the upper left of the image, and the lower end leans toward the lower right. Each axis is tilted from straight up by about one quarter of a right angle. As a result, on the left Earth the upper end of the axis leans away from the Sun, and on the right Earth the upper end of the axis leans toward the Sun. Do not mirror one Earth to match the other, do not tilt the two axes in different directions, and do not draw either axis straight up. Across each globe, draw the equator as one thin dashed cream line that passes through the center of the globe at a right angle to the axis, so that the half of the globe on the side of the terracotta dot is the northern half.

On the left Earth only, draw one thin dashed dark brown line going straight up from the top of the globe, starting at the point where the axis leaves the globe, and draw one small arc between this straight-up dashed line and the upper end of the axis, showing the tilt angle. Just above and to the left of this arc, outside the path circle, write 「約23.4度」 in small dark brown text.

To the left of the left Earth, outside the path circle, write three Japanese labels stacked from top to bottom, left-aligned, starting at the height of the Earth and going downward: 「1月の初めごろ」 in bold, then 「近日点」, then 「北半球は冬」. These three labels belong to the left Earth only.

To the right of the right Earth, outside the path circle, write three Japanese labels stacked from top to bottom, left-aligned, ending at the height of the Earth and going upward from there: 「7月の初めごろ」 in bold, then 「遠日点」, then 「北半球は夏」. These three labels belong to the right Earth only. Below and to the right of the right Earth, outside the path circle, write the small label 「地軸」, and draw one thin dark brown line that starts at this label and ends touching the lower end of the right Earth's axis, where it sticks out of the globe.

Keep a clear empty margin above and below the path circle and at the left and right edges, about one twelfth of the image height, so that no text, Earth or ray touches or is cut off by the edges. The labels must not overlap the Earths, the Sun or the path line.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, white, black or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never show anyone looking at the Sun. Whenever the Sun appears, draw it as a terracotta orange disk with short simple rays in its shadow tone and a dark brown outline, with no face. Whenever the Earth appears, draw it as a simple round globe in deep teal with a few soft rounded land patches in light teal and a dark brown outline, with no face, no clouds and no real world map. Do not draw the Moon, other planets, stars, comets, rockets, thermometers or anything else that this prompt does not ask for.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「太陽」「1月の初めごろ」「近日点」「北半球は冬」「7月の初めごろ」「遠日点」「北半球は夏」「地軸」「約23.4度」. The only numbers allowed are 1, 7 and 23.4, exactly where they appear in these words. Do not draw any other numbers, such as distances, dates, years, percentages or angle numbers other than 23.4, and do not draw any other text, letters, English words, units, symbols used as text or color codes anywhere in the image.
```

**生成後の確認ポイント**:
- **地軸の向き(最重要)**: 左右の地球とも、テラコッタの点(北極側)が**左上**にあり、2本の地軸が平行か。
  - 左の地球(1月の初めごろ): テラコッタの点が太陽から**遠い側**(左上)に傾いているか → 北半球が太陽と反対側にかたむく=「北半球は冬」と一致。
  - 右の地球(7月の初めごろ): テラコッタの点が太陽に**近い側**(左上)に傾いているか → 北半球が太陽側にかたむく=「北半球は夏」と一致。
  - よくある崩れ: 左右で鏡像(左の地球は左上・右の地球は右上)/どちらかがまっすぐ立っている/傾きの大きさが左右で違う/点が下端に付いている/点が付いていない。いずれも**科学的に誤り**なので不採用。
- **軌道が本当の円か(最重要)**: 横長の楕円・斜めから見たようにつぶれた円になっていないか(本文46行目で「教科書の図は大げさ」と書いているので、図がそれと矛盾してはいけない)。
- **太陽のずれ(最重要)**: ずれがごくわずかで、**左向き**(「1月の初めごろ・近日点」の側)か。右にずれている・大きくずれていると、近日点/遠日点と矛盾するか、距離の差を誇張することになる。左右の地球と太陽の距離が「ほとんど同じ」に見えるか。
- 左右の地球が同じ大きさか(大きさが違うと、遠近や距離の差を表しているように見える)。地球がちょうど2つか。
- ラベルの対応: 左=「1月の初めごろ」「近日点」「北半球は冬」/右=「7月の初めごろ」「遠日点」「北半球は夏」。取り違え(1月と遠日点の組み合わせ等)が無いか。
- 赤道の点線が地軸に対して直角に近いか。「約23.4度」の弧が、まっすぐ上の点線と地軸の上端の間にあるか。「地軸」の線が右の地球の地軸の下端で終わっているか。
- 9個の文字(太陽/1月の初めごろ/近日点/北半球は冬/7月の初めごろ/遠日点/北半球は夏/地軸/約23.4度)が崩れていないか(「陽」「軸」「球」「遠」「頃」に化けた「ごろ」等に注意)、端で切れていないか。「23.4」が「23」「234」「24.3」等になっていないか。
- 距離の数値・km・%・日付・年・公転の向きの矢印・月・星・人物が描かれていないか。英字・色コードが紛れ込んでいないか。
- **地軸の向き・軌道の形・太陽のずれのどれかが崩れていて、再生成でも直らない場合は、PIL で作図し直す**(円・直線・傾き角は座標計算で正確に描けるため、図の部分は PIL の方が確実。その場合も配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: 懐中電灯を真上から/ななめから当てたときの比較(`illustrations/kinjitsuten-02.png`)

本文該当箇所: 80行目の📎(「懐中電灯で考えてみよう」節、懐中電灯の説明の直後)。要旨:
- 左「真上から」: 床に真上から光を当てると、小さくて明るい丸ができる(本文74行目)。
- 右「ななめから」: 同じ懐中電灯をななめから当てると、光が横に長く広がって、ぼんやり暗くなる(本文76行目)。
- 下に「光の量は、どちらも同じ」(本文78行目「懐中電灯から出る光の量は、どちらも同じです」)。

**重要(仕組みを歪めない)**:
- 左右の懐中電灯は**まったく同じもの**(大きさ・形・色)。光は**同じ本数(5本)の平行な線**で描き、左では線が床の狭い範囲に、
  右では広い範囲に散らばる様子で「同じ光が広いところに散らばる」(本文78行目)を示す。
- **レンズから光の当たる場所の中心までの距離を左右でそろえる。**右だけ遠くから当てると「距離のせいで暗い」と読めてしまい、
  「季節は距離ではなく角度で決まる」という記事の主旨と食い違うため。
- 明るさはパレット内の色で表す: 明るい光=クリーム、うす暗い光=淡ティール。光のぼかし・グラデーション・白は使わない。
- 本文は「暗い部屋で」なので、パネルの中を暗い部屋(壁ディープティール・床ダークブラウン)にする。文字はパネルの外のクリーム地に置く。
- 懐中電灯は手で持たせず、図として宙に浮かせる(人物・手を描かない)。太陽・地球はこの図には描かない。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, picture-style comparison for children, not a technical chart: there are no axes, no grids, no rulers, no angle marks, no protractors and no numbers anywhere.

Draw two panels of the same size side by side, each a rounded rectangle with a dark brown outline, with a clear gap between them. Each panel shows the inside of a dark room: the upper part of the panel is a deep teal (#3a6960) wall, and the lower part is a dark brown (#483628) floor seen from slightly above, so that the floor looks like a wide flat surface.

In each panel there is exactly one flashlight, and the two flashlights are exactly the same: the same size, the same shape, the same terracotta orange (#e08454) body with shadow tone (#bf673c) details and a dark brown outline, and the same round lens at the front. Each flashlight floats in the air like in a diagram; there is no hand, no person and no stand.

From the lens of each flashlight, the light comes out as exactly five thin straight parallel cream (#fbf3e4) lines: the outer two lines start at the two edges of the lens, and the other three are evenly spaced between them. In both panels the five lines start equally close together at the lens, showing that the same amount of light comes out of both flashlights. The lines go straight to the floor and end on a spot of light on the floor. The distance from the lens to the center of the spot of light is the same in both panels.

In the left panel, the flashlight is above the middle of the floor and points straight down, with its lens facing the floor. The five light lines go straight down and land close together, making one small round spot of light on the floor, filled with cream, about as wide as the lens: small, round and bright.

In the right panel, the flashlight is at the upper left of the panel and points diagonally down toward the lower right, so that the light reaches the floor at a slanting angle of about one third of a right angle above the floor. The five light lines are still parallel and still equally close together near the lens, but where they land on the floor they are spread far apart, making one spot of light that is stretched sideways into a long wide oval, about twice as wide as the spot in the left panel, filled with light teal (#92b5ab), so that it looks larger and dimmer than the cream spot. The whole oval stays inside the panel.

Above the left panel, centered on it, write the Japanese label 「真上から」. Above the right panel, centered on it, write 「ななめから」. Below the left panel, centered on it, write 「小さくて明るい丸」. Below the right panel, centered on it, write 「横に広がって、うす暗い」. Below these labels, centered across the whole image, draw one rounded rectangle with a cream fill and a thin dark brown outline containing the Japanese sentence 「光の量は、どちらも同じ」 in bold dark brown text. All labels are written on the cream background outside the panels, not inside the dark rooms.

Keep a clear empty margin above the top labels, below the bottom rounded rectangle and at the left and right edges, about one twelfth of the image height, so that no text, panel or shape touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, white, black or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never show anyone looking at the Sun. Whenever the Sun appears, draw it as a terracotta orange disk with short simple rays in its shadow tone and a dark brown outline, with no face. Whenever the Earth appears, draw it as a simple round globe in deep teal with a few soft rounded land patches in light teal and a dark brown outline, with no face, no clouds and no real world map. Do not draw the Moon, other planets, stars, comets, rockets, thermometers or anything else that this prompt does not ask for. In this image, do not draw the Sun or the Earth at all.

All Japanese text must be crisp, correctly formed characters, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「真上から」「ななめから」「小さくて明るい丸」「横に広がって、うす暗い」「光の量は、どちらも同じ」. Do not draw any other text, letters, English words, numbers, units, angle numbers, color codes or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **左右の取り違えがないか(最重要)**: 左「真上から」=まっすぐ下向きの懐中電灯・小さなクリームの丸/右「ななめから」=ななめ向きの懐中電灯・横に広い淡ティールの楕円。下のラベル(小さくて明るい丸/横に広がって、うす暗い)もこの対応か。
- **光の量が同じに見えるか(最重要)**: 2本の懐中電灯が同じ大きさ・形・色か。光の線が左右とも**ちょうど5本**で、レンズの近くでは同じ間隔か。右だけ太い光・本数が多い光になっていないか。
- **距離がそろっているか(最重要)**: レンズから光の当たる場所までの距離が左右でほぼ同じか。右の懐中電灯だけ極端に遠い・高い位置にあると「遠いから暗い」と読めてしまうので不採用。
- 右の楕円が左の丸より**はっきり大きく(横に広く)**、色が淡ティール(うす暗い)になっているか。左が右より明るく見えるか(左がクリーム)。楕円がパネルからはみ出していないか。
- 光の線が床に届いて、光の当たる場所の範囲で終わっているか(線が床を突き抜けていないか)。
- 手・人物・スタンド・太陽・地球が描かれていないか。光のぼかし・白・黄色・グラデーションが使われていないか。
- 5個の文字(真上から/ななめから/小さくて明るい丸/横に広がって、うす暗い/光の量は、どちらも同じ)が崩れていないか(「真」「横」「量」「暗」の字形に注意)、端で切れていないか。数字・角度・英字・色コードが紛れ込んでいないか。
- 光の線の本数・平行・距離が再生成でも崩れる場合は、PIL で作図し直す(平行線の着地点は座標計算で正確に出せるため)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラストは横1200px前後にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/kinjitsuten.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kinjitsuten-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kinjitsuten-02.png').size)"
  ```
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「夏が暑いのは、太陽に近いから? 地球が太陽にいちばん近づくのは、日本が真冬の1月」・40字。末尾が「1月」か)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右の丸い窓に接していないか、太陽・地球・軌道が窓の外にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード等)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] カバー・イラスト1: 軌道が本当の円で、細長い楕円・つぶれた円になっていないか確認(最重要)
- [ ] カバー・イラスト1: 太陽のずれがごくわずかで、左向き(1月・近日点の側)か確認(最重要)
- [ ] イラスト1: 2つの地球の地軸が平行で、どちらもテラコッタの点(北極側)が左上に傾いているか確認。左(1月)は太陽から遠ざかる向き、右(7月)は太陽に向く向きか(最重要)
- [ ] イラスト1: ラベルの対応(左=1月の初めごろ・近日点・北半球は冬/右=7月の初めごろ・遠日点・北半球は夏)が正しいか確認
- [ ] イラスト1: 画像内の数字が 1・7・23.4 だけか確認(距離・km・%・日付・年が紛れ込んでいないか)
- [ ] イラスト1: 地軸の向き・軌道の形・太陽のずれが再生成でも直らない場合は、PIL で作図し直す
- [ ] イラスト2: 同じ懐中電灯・同じ5本の光の線・同じ距離で、右の光だけが横に広くうす暗いか確認(最重要)
- [ ] 全画像共通: 人物・手・目・太陽を見つめる表現が無いか確認。太陽・地球に顔が描かれていないか確認
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(太陽が黄色、地球が青、光が白になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(1億4700万km・1億5200万km・3%・1月3日・2027年・186日・ケプラー・オーストラリア等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/kinjitsuten.png` /
`illustrations/kinjitsuten-01.png`(ほぼ円の公転軌道・近日点と遠日点・同じ向きにかたむいた地軸)/
`illustrations/kinjitsuten-02.png`(懐中電灯を真上から/ななめから当てたときの比較)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/kinjitsuten-01.png` … `articles/kinjitsuten.md` 32行目の📎(「地球は、ほぼまん丸のコースを回っている」節の末尾)
- `illustrations/kinjitsuten-02.png` … `articles/kinjitsuten.md` 80行目の📎(「懐中電灯で考えてみよう」節、懐中電灯の説明の直後)
