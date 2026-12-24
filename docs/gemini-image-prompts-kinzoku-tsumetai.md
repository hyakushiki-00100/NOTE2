# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-24)の `articles/kinzoku-tsumetai.md` の行番号。整形後は `articles/kinzoku-tsumetai.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(`-01`、20行目)→ イラスト2(`-02`、42行目)→ イラスト3(`-03`、70行目)。ファイル名の番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「金属は、なぜ木より冷たく感じるの?」(`articles/kinzoku-tsumetai.md`)用イラスト一式
**確定タイトル**: 「金属は、なぜ木より冷たく感じるの? 温度は同じでも、氷を速くとかすのは金属のほう」(40字。コードで計数し、本文2行目との一致も確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成はオーナーが行う。
**方針**: 過去記事と同様、**文字入り版のみ**を用意する。

**使い方**: 下の4つのコードブロックを、1つずつ丸ごとコピーして貼る。共通の画風(配色・線・背景・禁止事項)は、どのブロックにも全文入っている。

**このプロンプト集で入れている対策**:
- **2枚の板は、金属も木も同じクリーム色で塗る。**ちがいは模様だけ(金属=ななめの短い線、木=木目の線)と、文字のラベルで示す。
  金属を淡ティール、木をテラコッタや茶色にすると、「金属は冷たい色、木は温かい色」と読めて、本文8行目「温度がほとんど同じです」と正反対の絵になるため。
- **熱の矢印は、図2と図3で向きが逆。**図2は**手 → 板**(下向き)、図3は**板 → 氷**(上向き)。どちらも矢印の根もとと先の位置を文で指定し、図の中にも「矢印は、手から板へうつる熱」「矢印は、板から氷へうつる熱」と書く。
- **冷気は描かない。**ティールや青の矢印、霜、雪の結晶、冷たい風の線を禁止した。流れるのは熱だけで、色はテラコッタ1色。
- **数字は4枚とも1つも描かない。**本文18行目の「24℃くらい」も入れない。温度計に数字があると、書きまちがいや左右のくいちがいが起きやすいため。同じ温度であることは、目もりの高さと点線で見せる。
  プロンプト本文の数も英単語で書き、アラビア数字は色コードの中だけにした(コードで確認済み)。
- 英大文字の見出しや番号は、画像に描き込まれた例があるので使っていない。
- 過去に、題のまわりへ「 」が描き込まれた例があるので、「かぎかっこは文字の範囲を示すだけで、描かない」と明記した。

**📎マーカーから変えた・足した点(`writer`/`note-qa` の確認対象)**:
- **イラスト1**: 1つの部屋を表す枠と机、同じ高さを示す点線、「同じ高さ」の文字を足した。題は「金属も木も、温度はほとんど同じ」(本文8行目)。
- **イラスト2**: 手は、人さし指の先でふれる形にした。熱が1か所から広がる様子を見せやすく、2つの手をそろえやすいため。題は本文26行目の見出しの前半と同じ言葉。
- **イラスト3**: 「はじめの大きさ」の点線を両方に足した。今の氷だけでは、もとが同じ大きさだったと伝わらないため。条件の文「同じ大きさの氷を同時にのせて、しばらくたったとき」も足した(本文92〜96行目)。
- **カバー**: 図3と同じ場面を、矢印なしで簡単に描く。板の見分けのため、タイトルのほかに「金属」「木」の2語だけを許可した。

**色の決定事項**(パレットの4色と陰影・淡色だけ。黄色などの例外色は使わない):

| 描くもの | 色 |
|---|---|
| 金属の板・木の板 | どちらもクリーム `#fbf3e4`+ダークブラウンの線 |
| 手 | クリーム+ダークブラウンの線 |
| 熱の矢印・温度計の液 | テラコッタ `#e08454` |
| 氷・とけた水 | 淡ティール `#92b5ab` |
| 図1・2の枠の中 | 淡ティール(左右とも同じ) |
| 図1の机 | 陰影色 `#bf673c` |
| カバーのパネル | ディープティール `#3a6960` |
| 文字・線 | ダークブラウン `#483628` |

**安全・内容面の制約(全画像共通)**:
- 人は描かない。体で描くのは、イラスト2の手だけ(顔・腕・そでは無し)。
- 商用製品名・ロゴ・大学や科学館の名前は入れない。
- 熱い金属、火、こおった金属、金属にはりついた手や舌は描かない(本文88・100・102行目の注意に反する絵になるため)。
- 「2分以内」(本文72行目)は図3に入れない。オレゴン大学の実演でくらべた相手は断熱用の板で、木の板ではない(本文139行目)。「約500分の1」「自由電子」「熱伝導」も入れない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` をそのまま使う。作り直さない |
| 記事カバー(`covers/kinzoku-tsumetai.png`、1280×670) | ✅ 生成済み(2026-12-24)。画像編集なし。タイトルは6行で確定タイトルと一字一句一致(「?」は全角に見える)。ほかの字は「金属」「木」だけ |
| 解説イラスト1(`illustrations/kinzoku-tsumetai-01.png`、1200×900、温度計が同じ高さを指す) | ✅ 生成済み(2026-12-24)。1152×864を1200×900に拡大。PIL 編集: 木目をダークブラウンに塗りかえた。2本の温度計は同じ高さ |
| 解説イラスト2(`illustrations/kinzoku-tsumetai-02.png`、1200×900、手から板へうつる熱) | ✅ 生成済み(2026-12-24)。1152×864を1200×900に拡大。PIL 編集: 肌色(パレット外)の手と爪をクリームに、木目をダークブラウンに置きかえた。矢印は手から板へ |
| 解説イラスト3(`illustrations/kinzoku-tsumetai-03.png`、1200×900、板から氷へうつる熱) | ✅ 生成済み(2026-12-24)。1152×864を1200×900に拡大。PIL 編集: 木目をダークブラウンに塗りかえた。矢印は板から氷へ |

生成後は、下の「生成後のチェックリスト」で確かめてから、`note-qa` にかける。

---

## 1. 記事カバー(`covers/kinzoku-tsumetai.png`, 1280×670)

左にタイトル、右に「金属の上の小さくなった氷」と「木の上の大きい氷」。改行は次の6行。

- 大きく: 金属は、/なぜ木より/冷たく感じるの?
- 小さめに(約7割): 温度は同じでも、/氷を速くとかすのは/金属のほう

IPAゴシックの仮組みでは、大80px・小56pxで右端が x=664。右のパネル(x=832〜)に接しない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a flat deep teal (#3a6960) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, draw two flat cream plates of exactly the same size, one above the other, both horizontal, both centered, with a wide space between them. The upper plate is the metal plate, with its short slanted shine lines. The lower plate is the wooden plate, with its thin wavy grain lines. On the front of the upper plate, in the middle, write 「金属」 in bold dark brown. On the front of the lower plate, in the middle, write 「木」 in bold dark brown.

On top of the metal plate, in the middle, one ice cube has melted until it is very small, and it stands in a wide thin puddle of melted water that spreads over most of the plate. On top of the wooden plate, in the middle, one ice cube is still big, with only a very small thin puddle under it. The big ice cube on the wood is more than two times as wide and as tall as the small ice cube on the metal, so the difference is obvious at a glance. Do not draw anything else in the panel: no hand, no thermometer, no arrows, no dashed lines and no table.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
金属は、
なぜ木より
冷たく感じるの?
温度は同じでも、
氷を速くとかすのは
金属のほう
The first three lines are large and all the same size. The last three lines are smaller, about seven tenths of the size of the first three lines, and all the same size, with a slightly wider space between the third line and the fourth line. The full title is 「金属は、なぜ木より冷たく感じるの? 温度は同じでも、氷を速くとかすのは金属のほう」 and every character must match it exactly, with no characters added, removed or changed. The word 金属 appears twice. The character 氷, ice, has one extra short stroke at its upper left and must not become 水, water. The character 冷 has two short strokes on its left side. The question mark at the end of the third line may be drawn either narrow or full width. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least five percent of the image width at the left edge. The title and the panel must not touch or overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as blue, light blue, sky blue, white, gray, silver, black, yellow, gold, beige, tan, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, photo-like textures, chrome reflections or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The things in this picture are drawn in fixed ways. The metal plate and the wooden plate are always exactly the same size, the same shape and the same thickness, seen straight from the front as a long flat slab with slightly rounded corners, and both are filled with exactly the same flat cream (#fbf3e4) with a dark brown outline. Only their line patterns are different: the metal plate is smooth, with just two short slanted parallel dark brown shine lines near its left end and two near its right end, and the wooden plate has a few thin, gently wavy dark brown grain lines near its left end and near its right end. The metal plate is not colder than the wooden plate, so never make it look cold: never color it teal, blue, silver or gray, and never put frost, ice crystals, snowflakes, icicles, cold mist, cold air, wind lines or water beads on it or around it. Never make the wooden plate look warmer than the metal plate, and never color it orange or brown. Heat is shown only with solid straight arrows in flat terracotta orange with a thin dark brown outline, and only where this prompt asks for them; there are never any teal or blue arrows, because cold does not flow. Ice, only where this prompt asks for it, is a chunky cube with rounded corners in flat light teal (#92b5ab) with a dark brown outline and one or two short cream highlight lines, and melted water is a flat, thin, light teal puddle with a dark brown outline, with no splashes and no dripping. Never give a plate, an ice cube, a thermometer, a hand, an arrow or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, faces, heads or bodies anywhere, and no animals. The mood is calm, gentle and cheerful, and nothing should look scary, painful or dangerous. Do not draw fire, flames, stoves, heaters, burners, steam, smoke, the Sun, windows, snow, freezers, refrigerators, doors, door knobs, pots, trays, knives, food, cups, bottles, blankets, playground slides, clocks, calendars, rulers, magnifying glasses, maps, flags, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos, stickers or price tags. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there are exactly two plates, exactly two ice cubes and exactly two puddles, and there are no hands, no thermometers and no arrows anywhere.

The only text allowed in the image is the Japanese title above, written once in those six lines, and the two small labels 「金属」 on the upper plate and 「木」 on the lower plate. Do not draw any numbers, digits, degree signs, units, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image.
```

**検品**:
- [ ] **タイトルが一字一句同じか(最重要)**。まちがいやすい字: 「氷」→「水」「永」、「冷」→「令」「泠」、「速」→「遠」、「属」の字形、「感」、「温度」、「木」→「本」、「ぜ」「じ」の濁点
- [ ] 6行の改行と、大3行・小3行の大きさが指定どおりか。端やパネルに接していないか
- [ ] **金属=小さい氷と広い水、木=大きい氷か(最重要)**。逆なら不採用
- [ ] 「金属」が上の板、「木」が下の板に書かれているか
- [ ] 2枚の板が同じ大きさ・同じクリーム色か。金属に霜・青・銀色がついていないか
- [ ] タイトルと「金属」「木」のほかに、文字・数字・かぎかっこ・ロゴが無いか

**直し方**: 文字だけが崩れたときは、下の修正スクリプトの `cover` で左側のタイトルを焼き直す(右の絵は残る)。氷の大小が逆なら再生成する。

---

## 2. 解説イラスト1: 金属も木も、温度はほとんど同じ(`illustrations/kinzoku-tsumetai-01.png`)

本文20行目の📎。マーカーの文言: 「同じ部屋に長く置いた金属の板と木の板。それぞれの温度計が、同じ高さの目もりを指している」
対応する本文: 8行目(温度がほとんど同じ)、16〜18行目(長い時間がたつと部屋とほぼ同じ温度。温度計でくらべても同じ)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children. It shows a metal plate and a wooden plate that have been left for a long time in the same room, and two thermometers that show the same temperature for both. It is not a technical chart: there are no axes, no grids and no numbers anywhere.

At the very top of the image, centered, write 「金属も木も、温度はほとんど同じ」 in bold dark brown.

Below the title, draw one single wide frame that stands for one room: a rounded rectangle about nine tenths of the image width wide and about two thirds of the image height tall, with a flat light teal (#92b5ab) fill and a dark brown outline. The frame is not divided: both plates are in the same room. Near the bottom of the frame, draw one long low table top, a thin horizontal bar in flat shadow tone (#bf673c) with a dark brown outline, running almost the whole width of the frame.

On this one table, side by side with a clear gap between them, lie two cream plates of exactly the same size at exactly the same height. The left plate is the metal plate, with its short slanted shine lines, and on its front, in the middle, write 「金属の板」 in bold. The right plate is the wooden plate, with its thin wavy grain lines, and on its front, in the middle, write 「木の板」 in bold.

On each plate stands one thermometer, exactly upright, in the middle of the plate, with its round bulb touching the top surface of the plate. The two thermometers are exactly the same: the same size, the same shape and the same height, each one a long thin cream tube with a dark brown outline and a round terracotta orange (#e08454) bulb at the bottom. On the right side of each tube, draw exactly five short horizontal dark brown tick marks, evenly spaced, at the same heights on both thermometers, with no numbers next to them. In each tube, a terracotta orange column rises from the bulb and ends exactly at the middle tick mark. The two columns end at exactly the same height in the picture. The thermometer on the metal plate is not lower than the thermometer on the wooden plate.

Draw one thin horizontal dashed dark brown line that runs straight across the frame at the height where both columns end, so that children can see that the two levels are the same. In the gap between the two thermometers, just above this dashed line, write 「同じ高さ」 in bold.

Below the frame, centered, write 「同じ部屋に、長く置いたとき」 in bold.

Keep a clear empty margin above the title, below the bottom text and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as blue, light blue, sky blue, white, gray, silver, black, yellow, gold, beige, tan, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, photo-like textures, chrome reflections or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The things in this picture are drawn in fixed ways. The metal plate and the wooden plate are always exactly the same size, the same shape and the same thickness, seen straight from the front as a long flat slab with slightly rounded corners, and both are filled with exactly the same flat cream (#fbf3e4) with a dark brown outline. Only their line patterns are different: the metal plate is smooth, with just two short slanted parallel dark brown shine lines near its left end and two near its right end, and the wooden plate has a few thin, gently wavy dark brown grain lines near its left end and near its right end. The metal plate is not colder than the wooden plate, so never make it look cold: never color it teal, blue, silver or gray, and never put frost, ice crystals, snowflakes, icicles, cold mist, cold air, wind lines or water beads on it or around it. Never make the wooden plate look warmer than the metal plate, and never color it orange or brown. Heat is shown only with solid straight arrows in flat terracotta orange with a thin dark brown outline, and only where this prompt asks for them; there are never any teal or blue arrows, because cold does not flow. Ice, only where this prompt asks for it, is a chunky cube with rounded corners in flat light teal (#92b5ab) with a dark brown outline and one or two short cream highlight lines, and melted water is a flat, thin, light teal puddle with a dark brown outline, with no splashes and no dripping. Never give a plate, an ice cube, a thermometer, a hand, an arrow or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, faces, heads or bodies anywhere, and no animals. The mood is calm, gentle and cheerful, and nothing should look scary, painful or dangerous. Do not draw fire, flames, stoves, heaters, burners, steam, smoke, the Sun, windows, snow, freezers, refrigerators, doors, door knobs, pots, trays, knives, food, cups, bottles, blankets, playground slides, clocks, calendars, rulers, magnifying glasses, maps, flags, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos, stickers or price tags. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there are exactly two plates and exactly two thermometers in one room, and there are no hands, no ice, no water and no arrows anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「金属も木も、温度はほとんど同じ」「金属の板」「木の板」「同じ高さ」「同じ部屋に、長く置いたとき」. Do not draw any numbers, digits, degree signs, units, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image. The tick marks and the dashed line are drawn shapes, not text.
```

**検品**:
- [ ] **2本の液の上の端が、同じ高さ・同じ目もりか(最重要)**。金属だけ低い絵は不採用。下の測定コマンドでも確かめる
- [ ] **2枚の板が同じクリーム色か(最重要)**。金属だけ青・銀・灰色、木だけオレンジ・茶色は不採用
- [ ] 2枚が1つの部屋・1つの机の上にあるか。仕切り、窓、太陽、ストーブが無いか(本文22行目)
- [ ] 温度計の先が板にふれているか。目もりの数と間隔が左右で同じか
- [ ] 数字・「℃」・手・矢印・氷が無いか
- [ ] 文字が正しいか(「温度」「属」「板」→「坂」、「同じ」「部屋」「置いた」)

**直し方**: 液の高さだけのずれは、液の上の部分をクリームかテラコッタで塗って、点線の高さにそろえる。板の色や文字も崩れたときは、修正スクリプトの `01` で図全体を描き直す。

---

## 3. 解説イラスト2: 手の熱が、にげていく速さがちがう(`illustrations/kinzoku-tsumetai-02.png`)

本文42行目の📎。マーカーの文言: 「金属にふれた手と木にふれた手。金属では熱の矢印が太く、おくまで広がる。木では矢印が細く、ふれたところの近くにとどまる」
対応する本文: 28〜30行目(熱は温かいほうから冷たいほうへ。手の熱がさわった物へうつる)、36〜40行目(金属は速く、おくへ。木はゆっくり)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, side by side, a hand touching a metal plate and the same hand touching a wooden plate. The hand is warmer than both plates, so heat flows out of the hand and into the plate in both pictures. It is not a technical chart: there are no axes, no grids and no numbers anywhere.

At the very top of the image, centered, write 「手の熱が、にげていく速さがちがう」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and a little more than half of the image height tall, with a flat light teal (#92b5ab) fill and a dark brown outline. Just above the left frame, centered on it, write 「金属の板」 in bold. Just above the right frame, centered on it, write 「木の板」 in bold. There is no arrow and no line between the two frames.

In the lower half of each frame, draw one thick cream plate, almost as wide as the frame and thick enough to show arrows inside it. The left plate is the metal plate, with its short slanted shine lines near its two ends. The right plate is the wooden plate, with its thin wavy grain lines near its two ends. The two plates are the same size and at the same height.

In each frame, one human hand comes down from the top of the frame, with the wrist cut off by the top edge of the frame. The hand is flat cream with a dark brown outline and has a natural, simple shape with four fingers and one thumb. The index finger points straight down, and its fingertip touches the middle of the top surface of the plate; the other fingers are gently folded. There is no gap between the fingertip and the plate, and the finger does not sink into the plate. The two hands are exactly the same: the same shape, the same size, the same color and the same position. The hand on the metal plate is not blue, not shivering and not hurt. No sleeve, no arm and no person is visible.

Now draw the heat arrows. In both frames, every arrow starts at the fingertip and points away from the hand, down into the plate. No arrow ever points up, and no arrow ever points toward the hand.

In the metal plate on the left, draw exactly three very thick, long terracotta orange arrows that spread out like a fan from the place where the fingertip touches the plate. The middle arrow has its tail inside the fingertip, crosses the touching place and points straight down, with its arrowhead near the bottom of the plate. The left arrow goes far down to the left, with its arrowhead near the left end of the plate. The right arrow goes far down to the right, with its arrowhead near the right end of the plate. The heat reaches deep and far through the whole plate.

In the wooden plate on the right, draw exactly three thin, short terracotta orange arrows that also spread out like a small fan from the place where the fingertip touches the plate: one straight down, with its tail inside the fingertip, one down to the left and one down to the right. They all end very close to the fingertip, in the upper third of the plate, and the rest of the wooden plate has no arrows at all. The arrows in the metal are at least three times as thick and at least three times as long as the arrows in the wood.

Inside each plate, in an empty place next to the arrows, write 「熱」 in bold, without covering any arrow.

Just below the left frame, centered on it, write 「熱を速く、おくまで運ぶ」 in bold. Just below the right frame, centered on it, write 「熱は、ふれたところの近くに」 in bold. At the bottom of the image, centered, write 「矢印は、手から板へうつる熱」 in bold.

Keep a clear empty margin above the title, below the bottom text and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as blue, light blue, sky blue, white, gray, silver, black, yellow, gold, beige, tan, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, photo-like textures, chrome reflections or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The things in this picture are drawn in fixed ways. The metal plate and the wooden plate are always exactly the same size, the same shape and the same thickness, seen straight from the front as a long flat slab with slightly rounded corners, and both are filled with exactly the same flat cream (#fbf3e4) with a dark brown outline. Only their line patterns are different: the metal plate is smooth, with just two short slanted parallel dark brown shine lines near its left end and two near its right end, and the wooden plate has a few thin, gently wavy dark brown grain lines near its left end and near its right end. The metal plate is not colder than the wooden plate, so never make it look cold: never color it teal, blue, silver or gray, and never put frost, ice crystals, snowflakes, icicles, cold mist, cold air, wind lines or water beads on it or around it. Never make the wooden plate look warmer than the metal plate, and never color it orange or brown. Heat is shown only with solid straight arrows in flat terracotta orange with a thin dark brown outline, and only where this prompt asks for them; there are never any teal or blue arrows, because cold does not flow. Ice, only where this prompt asks for it, is a chunky cube with rounded corners in flat light teal (#92b5ab) with a dark brown outline and one or two short cream highlight lines, and melted water is a flat, thin, light teal puddle with a dark brown outline, with no splashes and no dripping. Never give a plate, an ice cube, a thermometer, a hand, an arrow or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, faces, heads or bodies anywhere, and no animals. The mood is calm, gentle and cheerful, and nothing should look scary, painful or dangerous. Do not draw fire, flames, stoves, heaters, burners, steam, smoke, the Sun, windows, snow, freezers, refrigerators, doors, door knobs, pots, trays, knives, food, cups, bottles, blankets, playground slides, clocks, calendars, rulers, magnifying glasses, maps, flags, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos, stickers or price tags. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there are exactly two hands, exactly two plates and exactly six arrows, three thick ones in the metal and three thin ones in the wood, all pointing from the hand into the plate; there are no thermometers, no ice and no water anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「熱」 written exactly twice, once in each plate, and 「手の熱が、にげていく速さがちがう」「金属の板」「木の板」「熱を速く、おくまで運ぶ」「熱は、ふれたところの近くに」「矢印は、手から板へうつる熱」 written exactly once each. Do not draw any numbers, digits, degree signs, units, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image. The arrows are drawn shapes, not text.
```

**検品**:
- [ ] **6本の矢印がすべて、手から板へ向いているか(最重要)**。矢じりが手の側にある矢印が1本でもあれば不採用
- [ ] **金属の矢印は太く、板のはしや底の近くまで届くか。木の矢印は細く短く、指先の近くで終わるか(最重要)**。左右の取りちがえは不採用
- [ ] 木にも矢印があるか(木は熱がゆっくり伝わるだけで、ゼロではない)
- [ ] ティールや青の矢印、冷気、霜、雪の結晶、ふるえの線、汗が無いか
- [ ] 手の指が5本で、形が自然か。左右の手が同じ形・同じ色か。金属の側だけ青くなっていないか
- [ ] 指先が板にふれているか(うきあがり・めりこみが無いか)
- [ ] 顔・体・腕・そでが無いか。2枚の板が同じクリーム色か
- [ ] 文字が正しいか(「熱」→「熟」「勢」、「速さ」、「運ぶ」→「連ぶ」、「矢印」→「失印」)

**直し方**: 手がきれいで、矢印の向きや太さだけがちがうときは、修正スクリプトの `02` で板と矢印だけを描き直す。手の形が崩れたときは再生成を優先する。何度も崩れるなら、もとの画像を別の場所へ移してから `02` を実行すると、指1本だけの簡単な図を最初から描ける。

---

## 4. 解説イラスト3: 氷を速くとかすのは、金属(`illustrations/kinzoku-tsumetai-03.png`)

本文70行目の📎。マーカーの文言: 「同じ大きさの氷をのせた金属の板と木の板。金属の上の氷は小さくなって水が広がり、木の上の氷はまだ大きい。板から氷へ向かう熱の矢印は、金属のほうが太い」
対応する本文: 62〜68行目(熱が板から氷へ流れる。金属は板のあちこちの熱を氷の下へ速く運ぶ。木は、はなれたところの熱がなかなかとどかない)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, side by side, an ice cube on a metal plate and an ice cube on a wooden plate. The two ice cubes were the same size at the start and were put on the plates at the same time; now some time has passed. Both plates are much warmer than ice, so heat flows out of the plate and up into the ice in both pictures. It is not a technical chart: there are no axes, no grids and no numbers anywhere.

At the very top of the image, centered, write 「氷を速くとかすのは、金属」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and a little more than half of the image height tall, with a flat cream fill and a dark brown outline. Just above the left frame, centered on it, write 「金属の板」 in bold. Just above the right frame, centered on it, write 「木の板」 in bold. There is no arrow and no line between the two frames.

In the lower part of each frame, draw one thick cream plate, almost as wide as the frame and thick enough to show arrows inside it. The left plate is the metal plate, with its short slanted shine lines near its two ends. The right plate is the wooden plate, with its thin wavy grain lines near its two ends. The two plates are the same size and at the same height.

On top of each plate, in the middle, draw one square outline made of a thin dashed dark brown line, standing on the plate. The two dashed squares are exactly the same size and show how big the ice cubes were at the start. In the upper left corner of each frame, write 「はじめの大きさ」 in small bold text, with one thin straight dark brown line from the text to the dashed square.

In the left frame, the ice cube on the metal has melted a lot: it is small, less than half as wide and less than half as tall as the dashed square, and it stands at the bottom middle of the dashed square. A wide thin puddle of melted water spreads out from it over most of the top of the metal plate. In the right frame, the ice cube on the wood is still big: it fills almost the whole dashed square, only a little smaller than it, and there is only a very small thin puddle under it.

Now draw the heat arrows. In both frames, every arrow starts inside the plate and points up toward the ice, with its arrowhead ending at the top surface of the plate directly under the ice. No arrow ever points down, no arrow ever points away from the ice, and no arrow comes out of the ice.

In the metal plate on the left, draw exactly three very thick, long terracotta orange arrows that come together under the ice: one starts near the lower left end of the plate and points up to the right toward the ice, one starts near the bottom middle of the plate and points straight up toward the ice, and one starts near the lower right end of the plate and points up to the left toward the ice. The heat comes from the whole plate.

In the wooden plate on the right, draw exactly three thin, short terracotta orange arrows, side by side, directly under the ice, all pointing straight up toward the ice. They start only a short way below the ice, in the upper third of the plate, and the rest of the wooden plate has no arrows at all. The arrows in the metal are at least three times as thick as the arrows in the wood.

Inside each plate, in an empty place next to the arrows, write 「熱」 in bold, without covering any arrow.

Just below the left frame, centered on it, write 「氷は速くとける」 in bold. Just below the right frame, centered on it, write 「氷はまだ大きい」 in bold. At the bottom of the image, centered, write two lines: first 「同じ大きさの氷を同時にのせて、しばらくたったとき」, and below it 「矢印は、板から氷へうつる熱」.

Keep a clear empty margin above the title, below the last line and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as blue, light blue, sky blue, white, gray, silver, black, yellow, gold, beige, tan, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, photo-like textures, chrome reflections or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The things in this picture are drawn in fixed ways. The metal plate and the wooden plate are always exactly the same size, the same shape and the same thickness, seen straight from the front as a long flat slab with slightly rounded corners, and both are filled with exactly the same flat cream (#fbf3e4) with a dark brown outline. Only their line patterns are different: the metal plate is smooth, with just two short slanted parallel dark brown shine lines near its left end and two near its right end, and the wooden plate has a few thin, gently wavy dark brown grain lines near its left end and near its right end. The metal plate is not colder than the wooden plate, so never make it look cold: never color it teal, blue, silver or gray, and never put frost, ice crystals, snowflakes, icicles, cold mist, cold air, wind lines or water beads on it or around it. Never make the wooden plate look warmer than the metal plate, and never color it orange or brown. Heat is shown only with solid straight arrows in flat terracotta orange with a thin dark brown outline, and only where this prompt asks for them; there are never any teal or blue arrows, because cold does not flow. Ice, only where this prompt asks for it, is a chunky cube with rounded corners in flat light teal (#92b5ab) with a dark brown outline and one or two short cream highlight lines, and melted water is a flat, thin, light teal puddle with a dark brown outline, with no splashes and no dripping. Never give a plate, an ice cube, a thermometer, a hand, an arrow or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, faces, heads or bodies anywhere, and no animals. The mood is calm, gentle and cheerful, and nothing should look scary, painful or dangerous. Do not draw fire, flames, stoves, heaters, burners, steam, smoke, the Sun, windows, snow, freezers, refrigerators, doors, door knobs, pots, trays, knives, food, cups, bottles, blankets, playground slides, clocks, calendars, rulers, magnifying glasses, maps, flags, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos, stickers or price tags. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there are exactly two plates, exactly two ice cubes and exactly six arrows, three thick ones in the metal and three thin ones in the wood, all pointing up from the plate toward the ice; there are no hands and no thermometers anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「熱」 and 「はじめの大きさ」 written exactly twice each, once in each frame, and 「氷を速くとかすのは、金属」「金属の板」「木の板」「氷は速くとける」「氷はまだ大きい」「同じ大きさの氷を同時にのせて、しばらくたったとき」「矢印は、板から氷へうつる熱」 written exactly once each. Do not draw any numbers, digits, degree signs, units, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image. The arrows and the dashed squares are drawn shapes, not text.
```

**検品**:
- [ ] **6本の矢印がすべて、板から氷へ向いているか(最重要)**。図2と同じ下向きになっていたら不採用
- [ ] **金属の氷が小さく水が広い、木の氷が大きいか(最重要)**。左右の取りちがえは不採用
- [ ] **金属の矢印が太く、板のはしからも集まっているか。木の矢印は細く、氷の真下だけか(最重要)**
- [ ] 「はじめの大きさ」の点線が、左右で同じ大きさか。引き出し線が点線の四角を指しているか
- [ ] 木の氷も少しはとけているか(小さい水たまりがあるか)
- [ ] 氷から出る矢印、冷気、霜、火、湯気、ヒーターが無いか。2枚の板が同じクリーム色か
- [ ] 数字・時計が無いか
- [ ] 文字が正しいか(「氷」→「水」、「熱」→「熟」、「板」→「坂」、「速く」→「遠く」)

**直し方**: 矢印の向き、氷の大きさ、板の色のどれかが崩れて、再生成でも直らないときは、修正スクリプトの `03` で図全体を描き直す。

---

## 修正スクリプト(PIL)

下の内容を `fix_kinzoku.py` としてリポジトリの外に保存し、リポジトリの直下で実行する。**上書きするので、先に元の画像を残しておく。サイズも先に合わせておく。**

| 実行する引数 | 動き |
|---|---|
| `cover covers/kinzoku-tsumetai.png` | 左側(x=780まで)をクリームで塗り、タイトルを焼き直す。パネルが x=780 より左まであるときは使えない |
| `01 illustrations/kinzoku-tsumetai-01.png` | 図1を全部描き直す |
| `02 illustrations/kinzoku-tsumetai-02.png 440 310 890` | 図2の板と矢印だけを描き直す。3つの数は、板の上の面の y、左の指先の x、右の指先の x。画像を見て合わせる |
| `03 illustrations/kinzoku-tsumetai-03.png` | 図3を全部描き直す |

`02` は、枠が左 x=40〜580、右 x=620〜1160、下の端 y=690 の位置にある前提。生成画像の枠がずれているときは、スクリプトの `x` と `672` `650` を合わせる。もとの矢印の根もとが指の中に残るときは、先にそこをクリームで塗る。

```python
import math, os, sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipag.ttf'
CR,TE,SH,DT,LT,BR='#fbf3e4','#e08454','#bf673c','#3a6960','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
kind,dst=sys.argv[1],sys.argv[2]
W,H=(1280,670) if kind=='cover' else (1200,900)
# 図2と cover は、もとの画像があれば読みこんで上から直す
base=Image.open(dst).convert('RGB').resize((W*S,H*S),Image.LANCZOS) if kind in('02','cover') and os.path.exists(dst) else None
im=base or Image.new('RGB',(W*S,H*S),CR);d=ImageDraw.Draw(im)
def text(x,y,t,size,anchor='mm'):
    d.text((x*S,y*S),t,font=ImageFont.truetype(F,size*S),fill=BR,anchor=anchor,stroke_width=S,stroke_fill=BR)
def rect(x0,y0,x1,y1,r=0,fill=None,w=4):
    d.rounded_rectangle([v*S for v in(x0,y0,x1,y1)],r*S,fill=fill,outline=BR,width=w*S)
def line(pts,w=3,col=BR):d.line([(x*S,y*S) for x,y in pts],fill=col,width=w*S,joint='curve')
def dash(pts,w=3,n=10):
    for (x0,y0),(x1,y1) in zip(pts,pts[1:]):
        k=max(1,round(math.hypot(x1-x0,y1-y0)/(2*n)))
        for i in range(k):
            a,b=(i+.2)/k,(i+.75)/k
            line([(x0+(x1-x0)*a,y0+(y1-y0)*a),(x0+(x1-x0)*b,y0+(y1-y0)*b)],w)
def arrow(x0,y0,x1,y1,w):  # (x0,y0) が根もと、(x1,y1) が矢じりの先
    L=math.hypot(x1-x0,y1-y0);c,s=(x1-x0)/L,(y1-y0)/L;h=min(w*1.7,L*.55)
    p=[(0,w/2),(L-h,w/2),(L-h,w*1.25),(L,0),(L-h,-w*1.25),(L-h,-w/2),(0,-w/2)]
    q=[((x0+c*a-s*b)*S,(y0+s*a+c*b)*S) for a,b in p]
    d.polygon(q,fill=TE);d.line(q+q[:2],fill=BR,width=2*S,joint='curve')
def metal(x0,y0,x1,y1):  # 板の色は金属も木も同じクリーム。ちがうのは模様だけ
    rect(x0,y0,x1,y1,8,CR)
    for x in(x0+22,x0+38,x1-52,x1-36):line([(x,y0+42),(x+14,y0+16)],3)
def wood(x0,y0,x1,y1):
    rect(x0,y0,x1,y1,8,CR);h=y1-y0
    for k in(.2,.5,.8):
        for a,b in((x0+12,x0+(x1-x0)*.24),(x1-(x1-x0)*.24,x1-12)):
            line([(a+(b-a)*i/20,y0+h*k+4*math.sin(i/20*6.28)) for i in range(21)],2)
def ice(cx,yb,s):
    rect(cx-s/2,yb-s,cx+s/2,yb,s*.16,LT)
    line([(cx-s*.32,yb-s*.5),(cx-s*.32,yb-s*.78)],5,CR);line([(cx-s*.32,yb-s*.8),(cx-s*.12,yb-s*.8)],5,CR)
def water(cx,y,w,h):d.ellipse([(cx-w/2)*S,(y-h)*S,(cx+w/2)*S,(y+h*.3)*S],fill=LT,outline=BR,width=3*S)
if kind=='cover':
    d.rectangle([0,0,780*S,H*S],fill=CR)
    y=106
    for t in('金属は、','なぜ木より','冷たく感じるの?'):text(64,y,t,80,'lm');y+=100
    y+=6
    for t in('温度は同じでも、','氷を速くとかすのは','金属のほう'):text(64,y,t,56,'lm');y+=74
    if not base:
        rect(832,40,1216,630,28,DT,6)
        for y,f,s,t in((230,metal,70,'金属'),(545,wood,170,'木')):
            f(872,y-10,1176,y+50)
            water(1024,y-8,240 if s<100 else 192,16);ice(1024,y-14,s);text(1024,y+21,t,36)
elif kind=='01':
    text(600,75,'金属も木も、温度はほとんど同じ',52)
    rect(60,150,1140,740,26,LT);rect(100,650,1100,682,8,SH)
    for x,f,t in((190,metal,'金属の板'),(650,wood,'木の板')):
        f(x,560,x+360,650);text(x+180,605,t,36);c=x+180
        rect(c-17,215,c+17,520,17,CR,3)
        d.ellipse([(c-28)*S,(502)*S,(c+28)*S,(558)*S],fill=TE,outline=BR,width=3*S)
        d.rectangle([(c-8)*S,360*S,(c+8)*S,515*S],fill=TE)
        for i in range(5):line([(c+17,280+40*i),(c+38,280+40*i)],3)
    dash([(130,360),(330,360)]);dash([(420,360),(790,360)]);dash([(880,360),(1070,360)])
    text(600,325,'同じ高さ',36);text(600,800,'同じ部屋に、長く置いたとき',40)
elif kind=='02':
    # 引数を足すと調整できる: 板の上の面の y、左の指先の x、右の指先の x(1200×900 での値)
    Y,c1,c2=[int(v) for v in sys.argv[3:6]] if len(sys.argv)>5 else (440,310,890)
    if not base:
        text(600,70,'手の熱が、にげていく速さがちがう',50)
        for x,t in((40,'金属の板'),(620,'木の板')):
            text(x+270,150,t,40);rect(x,185,x+540,690,24,LT)
            rect(x+225,250,x+315,Y,44,CR);d.rectangle([(x+225)*S,187*S,(x+315)*S,300*S],fill=CR)
            for q in(x+227,x+313):line([(q,187),(q,302)],4)
        text(310,735,'熱を速く、おくまで運ぶ',36);text(890,735,'熱は、ふれたところの近くに',36)
        text(600,825,'矢印は、手から板へうつる熱',36)
    for x,c,f in((40,c1,metal),(620,c2,wood)):
        d.rectangle([(x+8)*S,Y*S,(x+532)*S,672*S],fill=LT)
        f(x+30,Y,x+510,650)
        if f is metal:
            arrow(c-18,Y+22,x+65,590,30);arrow(c+18,Y+22,x+475,590,30);arrow(c,Y-45,c,630,30);text(c+70,612,'熱',36)
        else:
            arrow(c-10,Y+16,c-48,Y+50,9);arrow(c+10,Y+16,c+48,Y+50,9);arrow(c,Y-35,c,Y+72,9);text(c+80,Y+35,'熱',36)
elif kind=='03':
    text(600,70,'氷を速くとかすのは、金属',52)
    for x,f,t,s in((40,metal,'金属の板',90),(620,wood,'木の板',190)):
        text(x+270,150,t,40);rect(x,185,x+540,690,24,CR)
        f(x+30,480,x+510,650);c=x+270;b=474
        water(c,480,400 if s<100 else 236,14 if s<100 else 10)
        ice(c,b,s);dash([(c-104,b),(c-104,b-208),(c+104,b-208),(c+104,b)])
        text(x+20,215,'はじめの大きさ',28,'lm');line([(x+100,234),(c-104,b-170)],2)
        if f is metal:
            arrow(c-215,625,c-48,492,30);arrow(c+215,625,c+48,492,30);arrow(c,630,c,488,30);text(c+75,610,'熱',36)
        else:
            for k in(-45,0,45):arrow(c+k,540,c+k,488,9)
            text(c+95,530,'熱',36)
    text(310,735,'氷は速くとける',38);text(890,735,'氷はまだ大きい',38)
    text(600,795,'同じ大きさの氷を同時にのせて、しばらくたったとき',32)
    text(600,850,'矢印は、板から氷へうつる熱',32)
im.resize((W,H),Image.LANCZOS).save(dst);print(dst,Image.open(dst).size)
```

---

## 生成後のチェックリスト

- [ ] **元の画像を残してから、サイズを合わせる。**カバーは 1280×670、イラストは 1200×900。下のコマンドは縦横同じ倍率で拡大・縮小し、比のずれは中央を基準に切り落とす。引数は「元の画像・保存先・幅・高さ」。イラストでは最後を `1200 900` にする。切り落としが1割を超えるときは再生成する。
  (`python3` では PIL が読み込めないことがあるので、`/usr/bin/python3` を使う)

```bash
/usr/bin/python3 - covers/kinzoku-tsumetai.png covers/kinzoku-tsumetai.png 1280 670 <<'EOF'
import sys
from PIL import Image
src,dst,TW,TH=sys.argv[1],sys.argv[2],int(sys.argv[3]),int(sys.argv[4])
im=Image.open(src).convert('RGB');w,h=im.size
r=TW/TH
if abs(w/h-r)>0.001:
    if w/h>r:nw=round(h*r);im=im.crop(((w-nw)//2,0,(w-nw)//2+nw,h))
    else:nh=round(w/r);im=im.crop((0,(h-nh)//2,w,(h-nh)//2+nh))
    print('比を合わせるため切り落とし: %dx%d -> %dx%d'%(w,h,*im.size))
cw,ch=im.size
if (cw,ch)==(TW,TH):print('サイズ変更なし')
else:print('%s: %dx%d -> %dx%d(倍率 %.3f)'%('拡大' if TW>cw else '縮小',cw,ch,TW,TH,TW/cw));im=im.resize((TW,TH),Image.LANCZOS)
im.save(dst);print(dst,Image.open(dst).size)
EOF
```

- [ ] サイズの最終確認:
  ```bash
  for f in covers/kinzoku-tsumetai.png illustrations/kinzoku-tsumetai-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;print(sys.argv[1],Image.open(sys.argv[1]).size)" $f; done
  ```
- [ ] **温度計・矢印・氷の測定**: 図1は液の高さの差、図2・3は熱の矢印の面積と広がり、図3は氷の高さを、左(金属)と右(木)でくらべる。仮の図では、正しい図が「合格の目安」、左の液だけ低い図1と左右を入れかえた図2・3が「要確認」になった。
  **矢印の向きは、このコマンドでは分からない。必ず目で見る。**

```bash
/usr/bin/python3 - <<'EOF'
import sys
from PIL import Image
P='illustrations/kinzoku-tsumetai-0%d.png' if len(sys.argv)<2 else sys.argv[1]
TE,LT=(0xe0,0x84,0x54),(0x92,0xb5,0xab)
def pts(im,col,xa,xb,ya,yb):
    px=im.load();return [(x,y) for y in range(ya,yb) for x in range(xa,xb) if sum((a-b)**2 for a,b in zip(px[x,y],col))<900]
def rng(v):v=sorted(v);k=len(v)//200;return v[k],v[-1-k]
for n in(1,2,3):
    try:im=Image.open(P%n).convert('RGB')
    except FileNotFoundError:print(P%n,': まだ無い');continue
    W,H=im.size;ya,yb=int(H*.2),int(H*.78)
    a,b=[pts(im,TE,xa,xb,ya,yb) for xa,xb in((0,W//2),(W//2,W))]
    if min(len(a),len(b))<100:print(n,': テラコッタが見つからない',len(a),len(b));continue
    if n==1:
        t=[rng([y for x,y in p])[0] for p in(a,b)];ok=abs(t[0]-t[1])<=H*.01
        print('図1 液の上の端: 左 y=%d / 右 y=%d →'%tuple(t),'合格の目安' if ok else '要確認');continue
    s=[(lambda r:r[1]-r[0])(rng([x for x,y in p])) for p in(a,b)]
    ok=len(a)>2.5*len(b) and s[0]>1.8*s[1]
    print('図%d 熱の矢印: 面積 左%d・右%d(%.1f倍) / 横の広がり 左%dpx・右%dpx →'%(n,len(a),len(b),len(a)/len(b),*s),'合格の目安' if ok else '要確認')
    if n==3:
        t=[rng([y for x,y in pts(im,LT,xa,xb,ya,yb)])[0] for xa,xb in((0,W//2),(W//2,W))]
        print('図3 氷の上の端: 左 y=%d / 右 y=%d →'%tuple(t),'合格の目安' if t[0]-t[1]>H*.07 else '要確認(左の氷が小さくない)')
EOF
```

- [ ] **色チェック**: パレット外の色が 1% を超えたら、目で確かめる。金属の灰色・銀色はこの判定にかからないので、必ず目でも見る
  ```bash
  for f in covers/kinzoku-tsumetai.png illustrations/kinzoku-tsumetai-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] 文字が黒に近いときは、ダークブラウン `#483628` に寄せる
- [ ] 題のまわりのかぎかっこ、英語、色コード、数字が描かれていたら、背景色で塗りつぶす
- [ ] **図2と図3を並べて、矢印の向きが逆(図2は下向き、図3は上向き)になっているか見る(最重要)**
- [ ] 4枚を並べて、金属と木の板の色・模様がそろっているか見る

## 📎マーカーとの対応

本文のマーカーのファイル名は、下の保存先と一致している(コードで確認済み)。実画像への差し替えは `note-formatter` が行う。

- `illustrations/kinzoku-tsumetai-01.png` … 20行目
- `illustrations/kinzoku-tsumetai-02.png` … 42行目
- `illustrations/kinzoku-tsumetai-03.png` … 70行目
- `covers/kinzoku-tsumetai.png` … カバー(本文にマーカーは無い)
