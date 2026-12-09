# Gemini用 画像生成プロンプト集

**案件**: note ブランド「せんせいのふしぎノート」記事「ハチの巣の部屋は、なぜ六角形なの?」(`articles/hachi-no-su.md`)用イラスト一式
**確定タイトル**: 「ハチの巣の部屋は、なぜ六角形なの? 「ハニカム予想」、証明まで2000年以上かかった数学の宿題」(47字。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(指のしわ・ライデンフロスト効果 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- **イラスト1は数字を描く必要がある**ため、描いてよい数字(60・90・120・6・4・3・100・114・93)と単位・記号(「度」「約」)を
  すべて列挙し、それ以外の数字を禁止している。さらに、プロンプト本文の数字が画像に紛れ込まないよう、
  イラスト1のプロンプトでは**ラベル以外の数(枚数・比率・余白など)をすべて英単語で書き**、アラビア数字は描かせたいラベルの中にしか出てこないようにしている。
- 生成AIは図形の辺の数・角の数を間違えやすいため、「正六角形は、同じ長さのまっすぐな辺が6本」のように
  **図形ごとに辺の数と形を具体的に書き**、確認ポイントで辺の数・集まる角の数・数字とラベルの対応を数えて確認するようにしている。
  崩れていた場合は PIL で作図し直す可能性を確認ポイントに明記している。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のハチの巣の絵との非重複を明記している。
  ハチの巣は右側の丸い窓の中に収め、タイトル領域(左側)に巣の部屋がはみ出さないようにしている。

**安全・内容面の制約(全画像共通)**:
- **ハチは絵本調のかわいいミツバチにする**(丸い体、テラコッタとダークブラウンのしま、点の目と小さな笑顔)。
  **針・刺す様子・怒った顔・大群・ハチに追われる場面は描かない。**おしりは丸くし、針を描かない。
  本文110行目の「ハチが刺すことがあります」は注意喚起の文であり、図にしない。
- **人物は描かない**(養蜂家・子ども・手も含む)。煙・火・炎・防護服・巣箱を開ける場面も描かない。
- **ハチの色はパレット内**(テラコッタオレンジ+ダークブラウンのしま、羽はクリーム)。黄色・黒など新しい色は使わない。
- 本文にない数値・固有名詞は描かない。本文中の年(1999年・2001年・2013年・2016年 等)、人名(ウァロ・パップス・ヘイルズ・
  ダーウィン 等)、大学名・雑誌名、角度の108度・324度・432度・360度も**画像には入れない**。
  カバーの「2000」はタイトルの一部なので例外として描く(タイトル以外の場所には描かない)。
- イラスト2は**温度などの数値を描かない**(本文に書いていないため)。温度計・炎・赤外線カメラの映像のような表現も描かない。
- イラスト2は「丸い部屋が六角形に変わる」説の模式図なので、**「この説では」の注記を必ず入れ**、
  もう一つの説(ハチが自分で六角形に形づくる)を同じ大きさの文字で併記する。もう一つの説を打ち消す表現
  (×印・取り消し線・小さすぎる文字)は使わない(本文102行目「まだ決着していません」に合わせる)。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/hachi-no-su.png`、1280×670) | ✅ 生成・保存済み。2匹のハチの腹の先に針のような三角があり、腹が配色パレット外の黄色だったため、PILで三角を背景色で消して輪郭を丸く閉じ、黄色をテラコッタ `#E08454` に置き換えた(Opus QA 1回目の指摘) |
| 解説イラスト1(`illustrations/hachi-no-su-01.png`、正三角形・正方形・正六角形のしきつめと、まわりの長さの比較) | ✅ 生成・保存済み。下の段「同じ広さの1部屋」の三角形・正方形・六角形が、生成画像では面積がそろっておらず(三角形が最小)、「約114」がいちばん長いという数字と見た目が逆に見えたため、PILで3つを同じ面積(約15,000ピクセル)で作図し直した |
| 解説イラスト2(`illustrations/hachi-no-su-02.png`、「丸い部屋が六角形に変わる」説の模式図) | ✅ 生成・保存済み。ハチの腹の先に針のような三角があったため、PILで三角を背景色で消して輪郭を丸く閉じた(Opus QA 1回目の指摘) |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Geometric shapes such as triangles, squares, pentagons and hexagons must have perfectly straight sides of equal length and exact corners, unless this prompt clearly says that a corner is rounded. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, human faces, hands or human bodies anywhere in the image. Whenever a bee appears, draw it as a small, cute, round picture-book honeybee: a round body with soft stripes of terracotta orange and dark brown, two small rounded cream wings outlined in dark brown, two short antennae, simple dot eyes and a small gentle smile. The rear end of every bee is smoothly rounded with no stinger, and no bee looks angry, aggressive or ready to sting. Do not draw stingers, stings, swarms, smoke, fire, flames, thermometers, beekeepers, protective suits or anything dangerous.
```

色の使い分け(3枚で統一): 背景=クリーム、ハチの巣の壁(蜜ろう)=テラコッタオレンジ、はちみつ=テラコッタオレンジ+陰影色、
ハチ=テラコッタオレンジとダークブラウンのしま・クリームの羽、丸い窓・図形のタイル=淡いティール、
集まる角の色分け=テラコッタオレンジ、まわりの長さを示す太い輪郭=ディープティール、流れを示す矢印=ディープティール、線・文字=ダークブラウン。

---

## 1. 記事カバー(`covers/hachi-no-su.png`, 1280×670)

本文冒頭のフック(図鑑や写真で見るミツバチの巣。小さな部屋がずらりと並び、どの部屋もきれいな六角形)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側にハチの巣の丸い窓**の
左右レイアウトにする。

**注意**: ハチの巣は右側の丸い窓の**内側だけ**に描き、窓の外(タイトル領域)には部屋を描かない(巣とタイトルが重なるのを防ぐ)。
ハチは2匹だけ、窓の内側に小さく描く。人物・針・煙は描かない。タイトル以外の数字(年・角度・長さの比率)はカバーに入れない。

```
A wide horizontal illustration for a 1280x670 pixel canvas (aspect ratio about 1.91 to 1), with a plain cream background.

On the right side of the image, occupying roughly the right 40 percent of the width, draw one large circle with a light teal (#92b5ab) fill and a thick dark brown outline, like a round window giving a close-up view of a honeybee comb. The circle is vertically centered and stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the circle, draw a honeycomb pattern of about twelve to sixteen cells packed side by side with no gaps. Every cell is a regular hexagon with exactly six straight sides of equal length, and all cells have the same size and the same orientation. The walls between the cells are terracotta orange (#e08454) with thin dark brown outlines, and neighboring cells share one straight wall. About half of the cells are filled with honey in terracotta orange with its shadow tone (#bf673c) and a tiny cream highlight; the other cells are empty with a cream inside. The honeycomb pattern is cut off neatly by the circle outline, and no cell, wall or honey goes outside the circle.

Inside the circle, in front of the honeycomb, draw exactly two small cute honeybees flying gently, one in the upper part and one in the lower part of the circle, both completely inside the circle. Each bee has a round body with soft stripes of terracotta orange and dark brown, two small rounded cream wings outlined in dark brown, two short antennae, simple dot eyes and a small gentle smile; the rear end of each body is smoothly rounded with no stinger. Do not draw any other bees, flowers, people, hands, honey jars, spoons, smoke or labels.

On the left side of the image, occupying roughly the left 58 percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
ハチの巣の部屋は、
なぜ六角形なの?
「ハニカム予想」、証明まで
2000年以上かかった
数学の宿題
The full title is 「ハチの巣の部屋は、なぜ六角形なの? 「ハニカム予想」、証明まで2000年以上かかった数学の宿題」 and every character must match it exactly, with no characters added, removed or changed. Choose a font size so that the longest line, the third line with thirteen characters, fits within the left area without touching the circle; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least 8 percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least 5 percent of the image width at the left edge and at least 8 percent of the image height below the last line. The title and the circle must not overlap, and no honeycomb cell or bee may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Geometric shapes such as triangles, squares, pentagons and hexagons must have perfectly straight sides of equal length and exact corners, unless this prompt clearly says that a corner is rounded. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, human faces, hands or human bodies anywhere in the image. Whenever a bee appears, draw it as a small, cute, round picture-book honeybee: a round body with soft stripes of terracotta orange and dark brown, two small rounded cream wings outlined in dark brown, two short antennae, simple dot eyes and a small gentle smile. The rear end of every bee is smoothly rounded with no stinger, and no bee looks angry, aggressive or ready to sting. Do not draw stingers, stings, swarms, smoke, fire, flames, thermometers, beekeepers, protective suits or anything dangerous.

The only text allowed in the image is the Japanese title above, written in those five lines; the only digits allowed are the four digits of 「2000」 inside the title. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(ハチの巣の部屋は、/なぜ六角形なの?/「ハニカム予想」、証明まで/2000年以上かかった/数学の宿題)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「巣」「部屋」「六角形」「予想」「証明」「宿題」の字形崩れ、「2000」の桁数(0が3つ)、かぎかっこ「」の欠落に特に注意)。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右の丸い窓が重なっていないか。巣の部屋やハチが窓の外(タイトル側)にはみ出していないか。
- 巣の部屋が**すべて六角形(辺が6本)**か。五角形・七角形・円がまざっていないか、部屋の大きさ・向きがそろっているか(数個を拡大して辺を数える)。
- ハチが**ちょうど2匹**で、絵本調のかわいい表現か。**針が無いか**、怒った顔・刺しそうな姿勢になっていないか。
- ハチの色がパレット内(テラコッタ+ダークブラウンのしま、クリームの羽)で、黄色・黒など新しい色が使われていないか。
- 人物・手・煙・花・はちみつの瓶・ロゴが描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。

---

## 2. 解説イラスト1: 正三角形・正方形・正六角形のしきつめと、まわりの長さ(`illustrations/hachi-no-su-01.png`)

本文該当箇所: 38行目の📎(「まずは、部屋をすき間なく並べてみよう」節の末尾)。要旨:
- 上段: 正三角形・正方形・正六角形を左から順に並べ、1つの点に集まる角を色で示す(本文30〜32行目)。
  - 正三角形: 1つの角が60度で、6枚集まる → ラベル「60度が6つ」
  - 正方形: 1つの角が90度で、4枚集まる → ラベル「90度が4つ」
  - 正六角形: 1つの角が120度で、3枚集まる → ラベル「120度が3つ」
- 下段: 同じ広さの1部屋のまわりの長さ。正方形を100とすると、正三角形は約114、正六角形は約93(本文50〜52行目)。
- 右上のおまけ: 正五角形を3枚並べるとすき間ができる(本文34行目)。角度の数値(108度・324度)は描かず、「すき間」を絵で示す。

**重要(内容面・図形の正確さ)**:
- 各しきつめは、数えやすいよう**最小限の枚数**にしている: 正三角形は1点のまわりにちょうど6枚、正方形は2×2のちょうど4枚、
  正六角形は1点で接するちょうど3枚。どれも中心の点に集まる角だけをテラコッタで塗る。
- 「360度」は本文にある数だが、図の文字を減らして数字の誤りを防ぐため描かない(中心の点のまわりが色の扇形で
  一周ぶん埋まる絵で示す)。描いてよい数字は 60・90・120・6・4・3・100・114・93 だけ。
- 下段の3つの部屋は**同じ広さに見える大きさ**にする(正六角形がいちばんコンパクト、正三角形がいちばん横に広い)。
  まわりの長さは太いディープティールの輪郭で示し、数字は図形の右横に置く。
- 正六角形の数字(約93)がいちばん小さいことが本文の結論(六角形は少ない壁で同じ広さを囲める)。
  「いちばん短い」等の文字は本文にないため足さない。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly geometry picture for children, not a math worksheet: there are no axes, no grids, no rulers, no tick marks and no measurement lines anywhere.

The image has a main area on the left, about four fifths of the width, and a small side box on the right, about one fifth of the width.

The main area is divided into three equal columns side by side. From left to right, the columns are about the equilateral triangle, the square and the regular hexagon, always in this order. Each column has the same layout from top to bottom: a Japanese label at the top, a small tiling picture below it, a short Japanese angle label below the picture, and, in the lower part of the image, one single room shape with a Japanese number label to its right.

In the upper part of each column, draw a small tiling picture made of light teal (#92b5ab) tiles with dark brown edges, with no gaps and no overlaps between the tiles, and with one small dark brown dot at the single point where the tiles meet in the middle. In every tile, fill only the small corner that touches this middle dot with terracotta orange (#e08454), like a small slice of pie, so that the terracotta corners together form a full colored circle around the dot, divided into slices by the dark brown edges. The rest of each tile stays light teal.
In the left column, write the label 「正三角形」 at the top. Its tiling picture is exactly six equilateral triangles, each with exactly three straight sides of equal length, all sharing the middle dot as one of their corners, so that the six terracotta corners around the dot are six equal slices. Below this picture, write 「60度が6つ」.
In the middle column, write the label 「正方形」 at the top. Its tiling picture is exactly four squares, each with exactly four straight sides of equal length and four square corners, arranged two by two so that all four squares share the middle dot as one of their corners; the four terracotta corners around the dot are four equal slices. Below this picture, write 「90度が4つ」.
In the right column, write the label 「正六角形」 at the top. Its tiling picture is exactly three regular hexagons, each with exactly six straight sides of equal length, fitted together around the middle dot so that each pair of hexagons shares one side and all three hexagons touch the dot with one corner each; the three terracotta corners around the dot are three equal slices. Below this picture, write 「120度が3つ」.
The three tiling pictures are about the same overall size and are at the same height.

Below the angle labels, draw one thin dark brown horizontal line across the full width of the main area to separate the upper part from the lower part. Just below this line, at the left of the main area, write the Japanese heading 「同じ広さの1部屋の、まわりの長さ」 followed on the same line by the smaller note 「(正方形を100とすると)」.

In the lower part, in each column, draw one single room shape with a cream (#fbf3e4) fill and a thick deep teal (#3a6960) outline, showing the length around the room. The three room shapes have the same area, so they must look about equally big: the equilateral triangle looks the widest and tallest, the square is in between, and the regular hexagon looks the most compact. All three room shapes sit on the same baseline. In the left column the room shape is one equilateral triangle with exactly three sides, and to its right write 「約114」. In the middle column the room shape is one square with exactly four sides, and to its right write 「100」. In the right column the room shape is one regular hexagon with exactly six sides, and to its right write 「約93」. These three number labels are bold, dark brown and of equal size, and each one is placed right next to its own shape so that it clearly belongs to it.

The small side box on the right is a rounded rectangle with a cream fill and a thin dark brown outline, placed beside the upper part of the main area, at the same height as the tiling pictures, and not overlapping the columns. At the top of the box, write the label 「正五角形」. Below it, draw a small picture, clearly smaller than the other tiling pictures, of exactly three regular pentagons, each with exactly five straight sides of equal length, in light teal with dark brown edges, placed around one small dark brown dot so that each pentagon touches the dot with one corner. The first and second pentagons share one side, and the second and third pentagons share one side, but between the third and the first pentagon there is a narrow empty wedge-shaped gap, like a thin missing slice of pie, about one third as wide as one pentagon corner. The gap is left empty with the cream color of the box and is not colored. Fill the three pentagon corners that touch the dot with terracotta orange, like in the other pictures. Write the small label 「すき間」 just outside the gap, on the side where the gap opens, and draw one short thin dark brown arrow that starts at this label and ends with its tip inside the gap. Below the picture, inside the box, write 「3枚だと、すき間ができる」.

Keep a clear empty margin above the top labels and below the lower room shapes, about one twelfth of the image height, and a clear margin at the left and right edges, so that no text, tile or shape touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Geometric shapes such as triangles, squares, pentagons and hexagons must have perfectly straight sides of equal length and exact corners, unless this prompt clearly says that a corner is rounded. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, human faces, hands or human bodies anywhere in the image. Whenever a bee appears, draw it as a small, cute, round picture-book honeybee: a round body with soft stripes of terracotta orange and dark brown, two small rounded cream wings outlined in dark brown, two short antennae, simple dot eyes and a small gentle smile. The rear end of every bee is smoothly rounded with no stinger, and no bee looks angry, aggressive or ready to sting. Do not draw stingers, stings, swarms, smoke, fire, flames, thermometers, beekeepers, protective suits or anything dangerous.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「正三角形」「正方形」「正六角形」「60度が6つ」「90度が4つ」「120度が3つ」「同じ広さの1部屋の、まわりの長さ」「(正方形を100とすると)」「約114」「100」「約93」「正五角形」「すき間」「3枚だと、すき間ができる」. The only numbers allowed are 60, 90, 120, 6, 4, 3, 100, 114 and 93, exactly where they appear in these words, and the only unit allowed is 「度」. Do not draw any other numbers, such as angle numbers on the shapes, totals, side lengths or percentages, and do not draw any other text, letters, English words, units, symbols used as text or color codes anywhere in the image.
```

**生成後の確認ポイント**:
- **列の順番と取り違えがないか(最重要)**: 左=正三角形・「60度が6つ」・「約114」/中=正方形・「90度が4つ」・「100」/右=正六角形・「120度が3つ」・「約93」。数字が別の図形の横に置かれていないか。
- **辺の数を1枚ずつ数える(最重要)**: 正三角形は辺3本、正方形は辺4本、正六角形は辺6本、正五角形は辺5本か。上段・下段・おまけの全図形について確認する。
- **中心に集まる枚数を数える(最重要)**: 正三角形はちょうど6枚、正方形はちょうど4枚、正六角形はちょうど3枚が中心の点で集まっているか。テラコッタの扇形の数が6/4/3で、中心の点のまわりをすき間なく一周しているか。しきつめにすき間・重なりができていないか。
- 正六角形のしきつめが「3枚が1点で接する」形になっているか(6枚の六角形が中心の1枚を囲む形に化けていると、中心に集まる角が3つと読めなくなる)。
- 正三角形6枚のしきつめは外形が六角形になるので、テラコッタの扇形6つと三角形の辺がはっきり見え、正六角形の列と見分けがつくか。
- 正五角形のおまけ: 五角形がちょうど3枚、すき間が1か所だけあり、そこが塗られずに空いているか。「すき間」の矢印がラベルから出て、すき間の中で終わっているか。
- 下段の3つの部屋が**同じくらいの広さに見えるか**(正六角形だけ極端に大きい/正三角形だけ極端に小さい、等になっていると「同じ広さ」の比較にならない)。
- 画像内の数字が 60・90・120・6・4・3・100・114・93 だけか。「360」「108」「324」「432」、辺の長さ、%、図形の上に書かれた角度の数字などが紛れ込んでいないか。数字の桁の誤り(「141」「39」等)や「約」の抜け・つけ過ぎ(「約100」等)が無いか。
- 14個の文字(正三角形/正方形/正六角形/60度が6つ/90度が4つ/120度が3つ/同じ広さの1部屋の、まわりの長さ/(正方形を100とすると)/約114/100/約93/正五角形/すき間/3枚だと、すき間ができる)が崩れていないか(「角」「形」「度」「広」「約」「枚」の字形に注意)、端で切れていないか。
- グラフの軸・方眼・目盛り・定規が描かれていないか。英字・色コードが紛れ込んでいないか。
- **辺の数・角の数・図形と数字の対応が崩れていて、再生成でも直らない場合は、PIL で作図し直す**(正多角形の頂点座標は計算で正確に出せるため、図形部分は PIL の方が確実。その場合も配色・文字はこの指示に合わせる)。

---

## 3. 解説イラスト2: 「丸い部屋が六角形に変わる」説の模式図(`illustrations/hachi-no-su-02.png`)

本文該当箇所: 92行目の📎(「ハチは六角形を『作っている』の?」節、1つめの説の説明の直後)。要旨:
- **左「はじめは丸い部屋」**: できたばかりの部屋は丸い(本文84行目)。丸い部屋の壁どうしが接し、3つの部屋が集まるところに小さなすき間がある。
- **右「角の丸い六角形に」**: 働きバチの体の熱でやわらかくなったロウが、部屋と部屋が接するところで流れ、壁がまっすぐになって
  角の丸い六角形になる(本文86〜88行目)。
- 左から右へ矢印。矢印のラベルは「温められたロウが流れる」(本文86行目「体の熱でロウを温めます。やわらかくなったロウは…流れます」の要約)。
- 左右の図をまとめて1つの枠で囲み、枠の左上に**「この説では」**のタグを付ける。枠の外の下に、もう一つの説
  「ハチが自分で六角形に形づくる、という説もある」を同じ大きさの文字で添える(本文94行目)。

**重要(仕組みを歪めない)**:
- 模式図。温度・時間・寸法の数値、目盛り、温度計、炎、赤外線カメラ風の色は描かない。
- 左右で部屋の**数・位置・大きさをそろえ**、違いが「丸 → 角の丸い六角形」「すき間がなくなり、となりと壁を共有する」だけに見えるようにする。
- 巣の一部を丸い窓からのぞく構図にし、部屋の並びが窓の外まで続いているように描く(この説では、となりの部屋と
  接するところで壁がまっすぐになる。いちばん外側の部屋の「となりが無い側」まで六角形に描くと説と合わないため、窓のふちで切る)。
- 右の六角形は**角が丸い**(論文題名どおり rounded hexagons。カーディフ大学のチームの報告に基づく本文84行目)。とがった完全な六角形にしない。
- 「表面張力」はラベルにしない(本文では説明しているが、図の文字を増やさないため)。
- もう一つの説を否定する描き方(×印・取り消し線・薄い色・極端に小さい文字)にしない。

```
A wide horizontal illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, picture-style diagram for children showing one idea about how honeybee comb cells get their shape. There are no numbers, no scales, no tick marks, no measurements, no thermometers and no flames anywhere.

Most of the image, the upper four fifths, is enclosed by one large rounded rectangle frame with a thin dark brown outline and a cream inside. On the top edge of this frame, near its left end, attach a small tab-shaped rounded label in deep teal (#3a6960) with the Japanese words 「この説では」 written in cream, like the tab of a folder, so that it is clear that everything inside the frame belongs to this one idea.

Inside the frame, on the left and on the right, draw two circles of the same size at the same height, each with a light teal (#92b5ab) fill and a dark brown outline, like round windows giving a close-up view of part of a honeycomb. The pattern of rooms continues beyond each window, so the rooms at the edge of each window are cut off neatly by the window outline. Both windows show the same rooms at exactly the same positions and sizes: one room in the center of the window and the rooms around it in a honeycomb arrangement.

Above the left window, write the Japanese label 「はじめは丸い部屋」. In the left window, every room is a round ring: a circular wall of terracotta orange (#e08454) wax with thin dark brown outlines and a cream inside. The rings of neighboring rooms just touch each other, and where three rings meet there is a small curved-triangle gap that shows the light teal of the window. Below the left window, write the small label 「ロウのかべ」 and draw one thin dark brown line that starts at this label and ends touching the terracotta ring of the room nearest to the label. Also write the small label 「すき間」 beside the left window, and draw one thin dark brown line that starts at this label and ends inside one of the small curved-triangle gaps near the window edge.

Above the right window, write the Japanese label 「角の丸い六角形に」. In the right window, the same rooms have changed shape: where two rooms touch, the wax wall between them has become one straight shared wall, so there are no gaps left and no light teal shows between the rooms. The inside of every room is a hexagon with exactly six straight sides and softly rounded corners, in cream, and the walls are terracotta orange with thin dark brown outlines. The walls have about the same thickness as in the left window.

Between the two windows, draw one bold deep teal arrow that starts just to the right of the left window and ends with its tip just to the left of the right window, pointing to the right. Directly above this arrow, write the short Japanese label 「温められたロウが流れる」 in smaller dark brown text. Do not draw any bee, heat waves, fire or temperature marks near the arrow.

Below the frame, outside it, in the bottom fifth of the image, draw one rounded rectangle with a cream fill and a thin dark brown outline, centered horizontally, containing the Japanese sentence 「ハチが自分で六角形に形づくる、という説もある」 in dark brown text of the same size as the labels above the windows. To the left of this sentence, inside the rounded rectangle, draw one small cute honeybee. This sentence is not crossed out, not faded and not smaller than the other labels.

Keep a clear empty margin above the frame, below the bottom rounded rectangle and at the left and right edges, so that no text, window or shape touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Geometric shapes such as triangles, squares, pentagons and hexagons must have perfectly straight sides of equal length and exact corners, unless this prompt clearly says that a corner is rounded. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, human faces, hands or human bodies anywhere in the image. Whenever a bee appears, draw it as a small, cute, round picture-book honeybee: a round body with soft stripes of terracotta orange and dark brown, two small rounded cream wings outlined in dark brown, two short antennae, simple dot eyes and a small gentle smile. The rear end of every bee is smoothly rounded with no stinger, and no bee looks angry, aggressive or ready to sting. Do not draw stingers, stings, swarms, smoke, fire, flames, thermometers, beekeepers, protective suits or anything dangerous.

All Japanese text must be crisp, correctly formed characters, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「この説では」「はじめは丸い部屋」「ロウのかべ」「すき間」「角の丸い六角形に」「温められたロウが流れる」「ハチが自分で六角形に形づくる、という説もある」. Do not draw any other text, letters, English words, numbers, units, temperatures, color codes or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **左右の取り違えがないか(最重要)**: 左「はじめは丸い部屋」=丸い輪の部屋で、3つの輪が集まるところに小さなすき間がある/右「角の丸い六角形に」=すき間がなく、となりと壁を共有する角の丸い六角形。矢印が左から右向きか。
- 右の部屋の内側が**辺6本の六角形**で、角が丸いか(五角形・四角形・円のままになっていないか、とがった完全な六角形になっていないか)。数個を拡大して辺を数える。
- 左右で部屋の数・位置・大きさがそろっているか。左の窓の部屋が窓のふちで切れていて、外側の部屋まで完全な形で浮いていないか。
- **「この説では」のタグが枠の左上にあり、枠が左右の図をまとめて囲んでいるか(最重要)**。
- **「ハチが自分で六角形に形づくる、という説もある」が枠の外の下にあり、ほかのラベルと同じくらいの大きさで、×印・取り消し線・薄い色で打ち消されていないか(最重要)**。
- 「ロウのかべ」の線がテラコッタの輪(壁)で終わっているか。「すき間」の線が輪と輪の間の小さなすき間で終わっているか(部屋の内側を指していないか)。
- 矢印が左の窓の右側から出て右の窓の左側で終わっているか。「温められたロウが流れる」が矢印の上にあるか。
- 温度・数字・温度計・炎・熱の波線・赤外線カメラ風の色が描かれていないか。
- ハチが下の注記の中の1匹だけで、針が無く、かわいい表現か。人物・手が描かれていないか。
- 7個の文字(この説では/はじめは丸い部屋/ロウのかべ/すき間/角の丸い六角形に/温められたロウが流れる/ハチが自分で六角形に形づくる、という説もある)が崩れていないか(「説」「温」「部屋」「形」の字形に注意)、端で切れていないか。英字・色コードが紛れ込んでいないか。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラストは横1200px前後にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/hachi-no-su.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/hachi-no-su-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/hachi-no-su-02.png').size)"
  ```
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「ハチの巣の部屋は、なぜ六角形なの? 「ハニカム予想」、証明まで2000年以上かかった数学の宿題」・47字。「2000」の0が3つか)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右の丸い窓に接していないか、巣の部屋やハチがタイトル側にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード等)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] 全画像共通: 図形の辺の数を数えて確認(巣の部屋・正六角形=6本、正方形=4本、正三角形=3本、正五角形=5本)
- [ ] 全画像共通: ハチが絵本調でかわいく、針・刺す様子・怒った顔・大群が無いか確認。人物・手・煙・炎が無いか確認
- [ ] イラスト1: 列の順番(正三角形/正方形/正六角形)と、角のラベル(60度が6つ/90度が4つ/120度が3つ)・まわりの長さ(約114/100/約93)の対応が正しいか確認(最重要)
- [ ] イラスト1: 中心に集まる枚数(6枚/4枚/3枚)とテラコッタの扇形の数が一致し、すき間・重なりなく一周しているか確認(最重要)
- [ ] イラスト1: 画像内の数字が 60・90・120・6・4・3・100・114・93 だけか確認(360・108・324・432等が紛れ込んでいないか)
- [ ] イラスト1: 正五角形のおまけがちょうど3枚で、すき間が1か所空いているか確認。下段の3部屋が同じくらいの広さに見えるか確認
- [ ] イラスト1: 辺の数・枚数・数字の対応が再生成でも直らない場合は、PIL で作図し直す(正多角形は座標計算で正確に描ける)
- [ ] イラスト2: 「この説では」のタグが左右の図をまとめた枠に付いているか、もう一つの説の注記が同じ大きさで打ち消されずに入っているか確認(最重要)
- [ ] イラスト2: 左(丸い部屋・すき間あり)/右(角の丸い六角形・すき間なし)の対応、左右で部屋の数・位置がそろっているか確認
- [ ] イラスト2: 温度などの数値・温度計・炎が無いか確認
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(ハチが黄色・黒になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(年・人名・大学名・雑誌名・温度・360度・108度等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「2000」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/hachi-no-su.png` /
`illustrations/hachi-no-su-01.png`(正三角形・正方形・正六角形のしきつめと、まわりの長さの比較)/
`illustrations/hachi-no-su-02.png`(「丸い部屋が六角形に変わる」説の模式図)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/hachi-no-su-01.png` … `articles/hachi-no-su.md` 38行目の📎(「まずは、部屋をすき間なく並べてみよう」節の末尾)
- `illustrations/hachi-no-su-02.png` … `articles/hachi-no-su.md` 92行目の📎(「ハチは六角形を『作っている』の?」節、1つめの説の説明の直後)
