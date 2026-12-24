# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(2026-12-24)の `articles/choco-kuchidoke.md` の行番号。`note-formatter` が `articles/choco-kuchidoke.paste-guide.md` を作ったあとは、挿入位置はそちらを正とする。
**本文での登場順**: イラスト1(`-01`、温度の目もり、30行目)→ イラスト2(`-02`、2通りの並び方、54行目)→ イラスト3(`-03`、つやのあるチョコと白っぽいチョコ、84行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「チョコは、なぜ口の中でとけるの?」(`articles/choco-kuchidoke.md`)用イラスト一式
**確定タイトル**: 「チョコは、なぜ口の中でとけるの? 中の油は、「並び方」によってとける温度が変わる」(40字、空白を除くと39字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角。いちばん外のかぎかっこは描かず、「並び方」のかぎかっこだけ描く)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。生成はオーナーが Gemini で行う。文字入り版のみを用意する。

**使い方**: 下の1〜4のコードブロックを、1つずつまるごとコピーして貼る。共通の画風は、どのプロンプトにも全文入れてある。

**生成AIが崩しやすい点と、入れてある対策**:
1. **目もりの間隔が等しくなる(イラスト1)。**本当の間隔は、下から 8:5:4(20→28→33→37℃)。英文では「17等分して、8・13・17段目」と書いた。生成後に、下の測定コマンドで必ず確かめる。
2. **28〜33℃に境目の線が入る(イラスト1)。**なめらかなぼかしは、パレットにない中間色ができるので使わない。淡ティールの地に、テラコッタの点がだんだん大きくなる帯にした。
3. **コマの数・大きさが左右でちがう(イラスト2)。**左右とも「4こ × 3列 = 12こ」と決めた。
4. **くずれやすい列が、ちらばった絵になる(イラスト2)。**左も「きちんとした列」にする。結晶は規則正しく並んだもの(本文46行目)で、ばらばらだと「とけたあと」の絵になってしまう。
5. **ブルームがカビに見える(イラスト3)。**平らで細長い、ふぞろいなすじにする。丸いかたまり・ふわふわ・厚み・灰色や緑は禁止。
6. **チョコの色が別の茶色になる(カバー・イラスト1・3)。**チョコは `#483628` だけ。みぞは陰影色 `#bf673c` の細い線、つやは淡ティール(カバーだけは、パネルが淡ティールなのでクリーム)。
7. **本物の商品に似る・字が入る。**ロゴ・刻印・包み紙・銀紙を禁止した。四角は大きめで数を少なくし(カバー4つ、イラスト3は6つ)、棒の形・三角の山・細かいコマ割りを避けた。実在の商品と1つずつくらべたわけではないので、生成後に目で確かめる。
8. **とけたチョコが別の物に見える。**もり上がったうず・かたまりを禁止し、「四角の形が残ったまま、下だけが低く広がる」形にした。
9. **指示の文字・数字が画像に入る。**英文の数はすべて英単語で書いた。アラビア数字は、色コードとイラスト1の4つの温度だけに出てくる。

**📎マーカーから変えた点(`writer`/`note-qa` の確認対象)**:
- **イラスト2は、積み木をやめて「すごろくのコマの列」にした。**理由は3つ。(1) 本文のたとえは「朝礼の列」(46・48・52行目)で、積み木は本文に出てこない。(2) 積み木は「重さで上からくずれる」絵に見えやすく、「温度でくずれる」話とずれる。
  (3) 四角い積み木をぎっしり並べると、本物の結晶の図に見えやすい。人は描かず、顔のないコマで列を表す。見出しは本文52行目の「くずれやすい列」「くずれにくい列」を使った。
  本文は変更していない。マーカーの文言を直すなら、次の案を使う(提案):
  `同じ形・同じ数のコマを、2通りに並べた比較。左は、あいだが広い「くずれやすい列」=低い温度でとける。右は、すき間なくそろった「くずれにくい列」=高い温度でとける。「同じ油・ちがう並び方」「朝礼の列を、コマでたとえた絵です」「本物の結晶の形ではありません」と添える`
- **イラスト1**: 題は本文24行目の見出しから「口の中は、とける温度より少しあたたかい」。いちばん下に「とけやすさは、チョコの種類によっても変わります」(本文38行目)を足した。
- **イラスト3**: 「白くなっても、多くの場合、カビではありません」(本文78行目)と「迷ったら食べずに、大人に見せてください」(本文88行目)を足した。絵だけを見た子が「白くても、いつも食べてよい」と受けとらないようにするため。

**安全・内容面の制約(全画像共通)**:
- 人・顔・手・犬・猫は描かない。口・舌・歯も描かず、口の中は「口の中」の文字だけで表す。火・湯気・なべも描かない。
- 数字は、イラスト1の 20・28・33・37 だけ。17℃・36℃・10℃・50℃、「6種類」「V型」「VI型」「テンパリング」「ココアバター」、会社名・大学名は画像に入れない。
- 図2では、右を「よい並び方」に見せない(○×・星をつけない)。口どけがよいのは、いちばん高い温度でとける形ではなく2番目(本文64行目)のため。
- 配色はパレットの4色と、指定の陰影色・淡色だけ。黄色(ポインセチアの例外)・緑(ストループの例外)は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| 記事カバー(`covers/choco-kuchidoke.png`、1280×670) | ✅ 生成済み(2026-12-24)。PIL 編集: 赤茶色(パレット外)のチョコを、ダークブラウンに置きかえ、ふちのテラコッタの陰影を直線で描き直した。タイトルは6行で確定タイトルと一字一句一致 |
| 解説イラスト1(`illustrations/choco-kuchidoke-01.png`、1200×900、温度の目もり) | ✅ 生成済み(2026-12-24)。1152×864を1200×900に拡大。PIL 編集: ほぼ等間隔だった目もりを、1℃=約24.4px の比例に直した(37℃ y=267.5、33℃ 364.9、28℃ 486.7、20℃ 681.5)。28〜33℃の点の帯と「固いチョコ」も描き直し、「とろりとしたチョコ」の中央の線2本を消し、チョコの色をパレットに置きかえた |
| 解説イラスト2(`illustrations/choco-kuchidoke-02.png`、1200×900、コマの列でたとえた2通りの並び方) | ✅ 生成済み(2026-12-24)。1152×864を1200×900に拡大。画像編集なし。コマは左右とも12こ |
| 解説イラスト3(`illustrations/choco-kuchidoke-03.png`、1200×900、つやのあるチョコと白っぽくなったチョコ) | ✅ 生成済み(2026-12-24)。1152×864を1200×900に拡大。PIL 編集: 左右の板を同じ形で描き直した。右の白は、細かいクリームの点の大きさで濃さを変えたまだら(板の約3割) |

プロフィールアイコンは既存の `profile/icon.png` を使い、作り直さない。生成後は下のチェックリストで確かめ、`note-qa` にかける。

---

## 1. 記事カバー(`covers/choco-kuchidoke.png`, 1280×670)

左にタイトル6行、右に「上は固く、下はとろりととけた、1つのチョコ」。固いのに口の中でとける、という本文4〜8行目のふしぎを絵にする。

**改行**: 大きく3行「チョコは、/なぜ口の中で/とけるの?」、小さく3行「中の油は、/「並び方」によって/とける温度が変わる」。
1280×670 に IPAゴシックで仮組みし、大92px・小56px で、右端 x=612(パネルは x=793〜)、上下の余白8%以上におさまることを確認した。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right thirty-five percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, draw one single thick piece of plain dark brown chocolate, seen from the front, standing upright and centered, about two thirds as wide as the panel. Its upper part is still solid: it has straight sides, neat rounded corners and exactly four large, almost square blocks, two across and two down, separated by thin shadow tone (#bf673c) grooves, with two short cream (#fbf3e4) gloss marks on the upper left block. Its lower part is melting: below the blocks the grooves disappear, the straight sides turn into soft smooth curves, and the chocolate flows down as one broad connected shape into a low, wide, smooth puddle at the bottom of the panel, with one short curved cream gloss line on the puddle. The solid part and the melted part are clearly one and the same piece. The melted part spreads as one wide curtain and never looks like separate legs. In this picture the gloss marks are cream, not light teal, because the panel is light teal. Do not draw anything else in the panel: no arrows, no labels, no thermometer and no drops in the air.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
チョコは、
なぜ口の中で
とけるの?
中の油は、
「並び方」によって
とける温度が変わる
The first three lines are large. The last three lines are smaller, about six tenths of the character size of the first three lines, and there is a slightly wider gap between the third line and the fourth line, so that the title reads as one big question followed by one smaller explanation. The six lines read in order must match this title exactly, with no characters added, removed or changed:
チョコは、なぜ口の中でとけるの? 中の油は、「並び方」によってとける温度が変わる
In the second line, 口 is the kanji for mouth. In the fifth line, the pair of corner brackets around 並び方 is part of the title and must be drawn, one opening bracket and one closing bracket; do not draw any other brackets or quotation marks, and do not put brackets around the whole title. The question mark at the end of the third line may be drawn either narrow or full width. The longest large line has six characters and the longest small lines have nine characters; make the text as large as possible while every line stays inside the left area. Leave a clear empty margin above the first line and below the last line equal to at least eight percent of the image height, and a margin of at least four percent of the image width at the left edge. The title and the panel must not overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines, for all text and for chocolate. Do not introduce any other colors such as a second brown, milk chocolate brown, reddish brown, caramel, tan, beige, yellow, mustard, gold, silver, green, olive, white, gray, black, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures or transparency effects that create new colors. All text is dark brown (#483628), never black. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Chocolate, wherever this prompt asks for it, is drawn in a fixed way. Its whole body is flat dark brown (#483628). The grooves between its squares are thin lines in the shadow tone (#bf673c), so that the squares can be seen on the dark brown. Its gloss is only one or two short, straight, clean-edged diagonal marks. The chocolate is a plain, generic, made-up shape: large, simple, almost square blocks with rounded corners and completely empty surfaces. It must not look like the product of any real company: no sticks or fingers, no triangular peaks, no narrow oblong blocks in many rows, no letters, no logo, no emblem, no stamped pattern and no picture on its surface, and there is no wrapper, no foil, no paper, no box, no label and no price tag anywhere. Melted chocolate is the same flat dark brown, low, wide and smooth with a gently wavy edge; it is never a tall swirled heap, never a coil and never separate lumps. Never give a piece of chocolate, a game piece or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, faces, lips, tongues, teeth or human bodies anywhere, do not draw bite marks, and do not draw dogs, cats or any other animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, dirty or dangerous. There is no fire, no flame, no stove, no pot, no hot water, no steam and no smoke. Do not draw hearts, ribbons, gift boxes, flowers, cocoa beans, cocoa pods, nuts, milk, butter, plates, cups, tables, rooms, windows, the Sun, snow, flags, magnifying glasses, chemical symbols, molecules, check marks, crosses, stars, or anything else that this prompt does not ask for. In this image, there is exactly one panel and exactly one piece of chocolate, solid at the top and melted at the bottom.

The only text allowed in the image is the Japanese title above, written in those six lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**検品チェックリスト(カバー)**:
- [ ] **タイトルが一字一句同じか(最重要)。**「口」が「ロ」「国」に、「油」が「抽」「由」に、「並」が「普」に、「温」「度」「変」の字形、「ぜ」「で」「び」の濁点、「チョコ」の小さい「ョ」、「によって」の小さい「っ」
- [ ] 指定の6行で、前半3行が大きく、後半3行が小さいか。「並び方」のかぎかっこが1組だけあり、題全体のかぎかっこ・数字・ほかの字が無いか
- [ ] チョコが1つで、上が固く、下がとけて見えるか。とけた部分が足・うず・かたまりに見えないか
- [ ] ロゴ・刻印・包み紙が無く、特定の商品に見えないか。口・歯形・ハート・リボン・火・湯気が無いか
- [ ] スマホの一覧の大きさ(幅320px くらい)に縮めても、前半3行が読めるか
- 直らないとき: 文字だけなら、下のスクリプトの `title` で左側のタイトルを焼き直す(右の絵が x=760 より左に出ていないことを先に確かめる)

---

## 2. 解説イラスト1: 温度の目もり(`illustrations/choco-kuchidoke-01.png`, 1200×900)

挿入位置: 本文30行目の📎(「20℃くらいの部屋では、とける温度までとどきません。」のあと)。
本文との対応: 33℃くらいでとけ、口の中は37℃くらい(26行目)/部屋は20℃くらい(28行目)/28℃前後で形がくずれはじめる(36行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children with one large upright temperature bar. Four marks on the bar show a cool room at the bottom, then the temperature where chocolate begins to soften, then the temperature where the oil in chocolate melts, and the inside of the mouth near the top. The inside of the mouth is shown only by words; do not draw a mouth.

At the very top of the image, centered, on one line, write 「口の中は、とける温度より少しあたたかい」 in bold dark brown.

Below the title, a little to the left of the center of the image, draw one single tall upright bar with fully rounded ends and a dark brown outline, about one fifteenth of the image width wide and about three quarters of the image height tall. It is a plain flat bar, not a glass thermometer: it has no round bulb at the bottom and no liquid column.

On the right side of the bar, draw exactly four short thick horizontal dark brown marks. Each mark starts at the right edge of the bar and points right, outside the bar; no mark and no line crosses the inside of the bar. The heights of the four marks follow the real temperatures, so the gaps between them are not equal. Call the lowest mark the room mark and the highest mark the mouth mark. The room mark is a little above the bottom end of the bar and the mouth mark is a little below the top end of the bar. Divide the distance from the room mark up to the mouth mark into seventeen equal small steps. The softening mark is exactly eight steps above the room mark, which is just under halfway up. The melting mark is exactly thirteen steps above the room mark, which is a little more than three quarters of the way up. The mouth mark is seventeen steps above the room mark. So the lowest gap is the largest, with eight steps; the middle gap has five steps; and the top gap is the smallest, with four steps. Do not draw the small steps, and do not draw any other marks.

To the right of each mark, at the same height, write its temperature in large bold text, and after a small space its meaning in slightly smaller bold text on the same line. From top to bottom: at the mouth mark 「37℃くらい」 and then 「口の中」; at the melting mark 「33℃くらい」 and then 「油がとける」; at the softening mark 「28℃前後」 and then 「やわらかくなりはじめる」; at the room mark 「20℃くらい」 and then 「部屋」. The four temperatures are lined up on their left edges, and the four meanings are lined up on their left edges.

The inside of the bar is colored like this. Below the softening mark it is plain flat light teal (#92b5ab). Above the melting mark it is plain flat terracotta orange (#e08454). Between the softening mark and the melting mark the color changes little by little, and there is no boundary line anywhere: on the light teal, draw neat rows of small round terracotta orange dots that are tiny and far apart at the softening mark and become bigger and bigger toward the melting mark, until they join together into plain terracotta orange. Use only these two flat colors for the dots and the background, never a mixed color in between.

On the left side of the bar, draw exactly two small pictures. At the height of the room mark, draw one solid piece of chocolate: one single almost square dark brown block with neat rounded corners, one thin shadow tone (#bf673c) inner line parallel to its edges and one short light teal gloss mark; just below it write 「固いチョコ」. At the height of the mouth mark, draw the same single block while it is melting: its corners have become very round, its thin inner line and one gloss mark can still be seen on its upper part, and its lower part has spread into a low, wide, smooth puddle; just below it write 「とろりとしたチョコ」. There are no pictures next to the softening mark and the melting mark.

At the very bottom of the image, centered, write 「とけやすさは、チョコの種類によっても変わります」 in smaller text.

Keep a clear empty margin above the title, below the bottom sentence and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines, for all text and for chocolate. Do not introduce any other colors such as a second brown, milk chocolate brown, reddish brown, caramel, tan, beige, yellow, mustard, gold, silver, green, olive, white, gray, black, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures or transparency effects that create new colors. All text is dark brown (#483628), never black. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Chocolate, wherever this prompt asks for it, is drawn in a fixed way. Its whole body is flat dark brown (#483628). The grooves between its squares are thin lines in the shadow tone (#bf673c), so that the squares can be seen on the dark brown. Its gloss is only one or two short, straight, clean-edged diagonal marks. The chocolate is a plain, generic, made-up shape: large, simple, almost square blocks with rounded corners and completely empty surfaces. It must not look like the product of any real company: no sticks or fingers, no triangular peaks, no narrow oblong blocks in many rows, no letters, no logo, no emblem, no stamped pattern and no picture on its surface, and there is no wrapper, no foil, no paper, no box, no label and no price tag anywhere. Melted chocolate is the same flat dark brown, low, wide and smooth with a gently wavy edge; it is never a tall swirled heap, never a coil and never separate lumps. Never give a piece of chocolate, a game piece or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, faces, lips, tongues, teeth or human bodies anywhere, do not draw bite marks, and do not draw dogs, cats or any other animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, dirty or dangerous. There is no fire, no flame, no stove, no pot, no hot water, no steam and no smoke. Do not draw hearts, ribbons, gift boxes, flowers, cocoa beans, cocoa pods, nuts, milk, butter, plates, cups, tables, rooms, windows, the Sun, snow, flags, magnifying glasses, chemical symbols, molecules, check marks, crosses, stars, or anything else that this prompt does not ask for. In this image, there is exactly one bar with exactly four marks, and there are exactly two pieces of chocolate, the melting one at the upper left and the solid one at the lower left; there are no arrows anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「口の中は、とける温度より少しあたたかい」「37℃くらい」「口の中」「33℃くらい」「油がとける」「28℃前後」「やわらかくなりはじめる」「20℃くらい」「部屋」「とろりとしたチョコ」「固いチョコ」「とけやすさは、チョコの種類によっても変わります」. The corner brackets 「 」 in this prompt only show where each text begins and ends; never draw any corner brackets in the image. The only digits allowed in the image are the ones inside the four temperature labels above, each label written once with the single symbol ℃. Do not write any other numbers, and do not write a zero mark, step numbers, other text, letters, English words or color codes anywhere in the image.
```

**検品チェックリスト(イラスト1)**:
- [ ] **目もりの間隔が 8:5:4 か(最重要)。**4つの目もりの y 座標を読み、下の「目もりの測定」で、ずれがどれも 0.5℃以内
- [ ] **数字と言葉の組み合わせ(最重要)**: 上から 37℃くらい=口の中/33℃くらい=油がとける/28℃前後=やわらかくなりはじめる/20℃くらい=部屋。ほかの数字・目もりが無いか
- [ ] **28〜33℃がだんだん変わる帯か(最重要)。**線や段で切れていないか。点が28℃で小さく、33℃で大きいか(逆でないか)
- [ ] 目もりの線が、帯の中を横切っていないか
- [ ] 左上がとろりとしたチョコ、左下が固いチョコか。それぞれ37℃・20℃と同じ高さか
- [ ] 口・舌・歯・湯気・火が描かれていないか。棒の下に温度計の丸い玉が無いか
- [ ] 文字の崩れ(「℃」が「°C」「度」に、「溶」などの別の漢字、「固」「類」「屋」の字形)
- 直らないとき: **下のスクリプトの `1` で図全体を作り直す。**

目もりの測定(引数は、上から順に4つの目もりの y 座標。例は代替スクリプトの図の値で、ずれは0になる):

```bash
/usr/bin/python3 -c "import sys;a,b,c,e=map(float,sys.argv[1:]);f=lambda y:20+17*(e-y)/(e-a);print('33℃の目もり: %.1f℃(ずれ %+.1f)/ 28℃の目もり: %.1f℃(ずれ %+.1f)'%(f(b),f(b)-33,f(c),f(c)-28))" 192 328 498 770
```

**代替案の座標(1200×900)**: 1℃=34px、`y = 770 - 34×(温度 - 20)`。

| 温度 | y 座標 | 右に書く言葉 | 左の絵 |
|---|---|---|---|
| 37℃くらい | 192 | 口の中 | とろりとしたチョコ(中心 x=200) |
| 33℃くらい | 328 | 油がとける | なし |
| 28℃前後 | 498 | やわらかくなりはじめる | なし |
| 20℃くらい | 770 | 部屋 | 固いチョコ(x=140〜260、y=655〜775) |

棒は x=400〜480・y=140〜820・角丸40。目もりの線は x=482〜522。温度の字は x=540 から44px、言葉は x=775 から34px。帯の色は y=498 より下が淡ティール、y=328 より上がテラコッタ、あいだは点が半径1.5pxから9.5pxへ大きくなる。題は y=62、いちばん下の文は y=862。

---

## 3. 解説イラスト2: 同じ油・ちがう並び方(`illustrations/choco-kuchidoke-02.png`, 1200×900)

挿入位置: 本文54行目の📎(「くずれやすい列と、くずれにくい列があるのですね。」のあと)。
本文との対応: 朝礼の列のたとえ(46・48行目)/並び方がちがうと、とける温度もちがう(50行目)/くずれやすい列と、くずれにくい列(52行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book comparison for children. It uses toy game pieces standing in rows, like pupils lined up at a morning assembly, as a comparison for how the tiny grains of an oil can line up in different ways. The same game pieces stand in two different ways, side by side. It must clearly look like toys, not like a scientific drawing of a crystal: there are no molecules, no balls joined by sticks, no lattice lines, no cubes and no gem shapes.

At the very top of the image, centered, write 「同じ油・ちがう並び方」 in bold dark brown, with one small round dot in the middle.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and a little more than half of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「くずれやすい列」 in bold. Just above the right frame, centered on it, write 「くずれにくい列」 in bold. Just below the left frame, centered on it, write 「低い温度でとける」 in bold. Just below the right frame, centered on it, write 「高い温度でとける」 in bold.

The game piece is the simple pawn of a board game: a small round ball on top, a plain cone-shaped body that becomes wider toward the bottom, and a flat round base. It is flat terracotta orange (#e08454) with a dark brown outline, seen straight from the front, completely plain, with no face, no hair, no clothes, no arms and no legs. Every game piece in the image is exactly the same: the same shape, the same size and the same color in both frames. Every game piece stands upright; none is falling, lying down or tilted. The game pieces never overlap one another.

In each frame there are exactly twelve game pieces, in three straight horizontal rows of exactly four pieces.

In the left frame, the pieces stand far apart: the empty space between neighbours in a row is about as wide as one game piece, there is also a wide empty space between the rows, and the middle row is shifted sideways by a quarter of the distance between two neighbours, so that the three rows make a gentle zigzag. The pieces are still in neat, regular rows with equal spaces; they are not scattered and not messy. They fill most of the frame.

In the right frame, the same twelve pieces stand close together: neighbours in a row almost touch at their bases, the rows are close behind one another with almost no empty space, and the pieces of all three rows line up exactly in straight columns. Together they make one compact block in the middle of the frame, with wide empty cream space around the block.

Do not draw any arrows, check marks, circles or crosses that would make one side look correct or better: both frames are simply two different ways to line up.

Below the captions, at the bottom of the image, centered, write 「朝礼の列を、コマでたとえた絵です」 on one line and 「本物の結晶の形ではありません」 on the next line, in slightly smaller text that is still easy to read.

Keep a clear empty margin above the title, below the last line and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines, for all text and for chocolate. Do not introduce any other colors such as a second brown, milk chocolate brown, reddish brown, caramel, tan, beige, yellow, mustard, gold, silver, green, olive, white, gray, black, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures or transparency effects that create new colors. All text is dark brown (#483628), never black. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Chocolate, wherever this prompt asks for it, is drawn in a fixed way. Its whole body is flat dark brown (#483628). The grooves between its squares are thin lines in the shadow tone (#bf673c), so that the squares can be seen on the dark brown. Its gloss is only one or two short, straight, clean-edged diagonal marks. The chocolate is a plain, generic, made-up shape: large, simple, almost square blocks with rounded corners and completely empty surfaces. It must not look like the product of any real company: no sticks or fingers, no triangular peaks, no narrow oblong blocks in many rows, no letters, no logo, no emblem, no stamped pattern and no picture on its surface, and there is no wrapper, no foil, no paper, no box, no label and no price tag anywhere. Melted chocolate is the same flat dark brown, low, wide and smooth with a gently wavy edge; it is never a tall swirled heap, never a coil and never separate lumps. Never give a piece of chocolate, a game piece or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, faces, lips, tongues, teeth or human bodies anywhere, do not draw bite marks, and do not draw dogs, cats or any other animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, dirty or dangerous. There is no fire, no flame, no stove, no pot, no hot water, no steam and no smoke. Do not draw hearts, ribbons, gift boxes, flowers, cocoa beans, cocoa pods, nuts, milk, butter, plates, cups, tables, rooms, windows, the Sun, snow, flags, magnifying glasses, chemical symbols, molecules, check marks, crosses, stars, or anything else that this prompt does not ask for. In this image, there is no chocolate at all, there are exactly twenty-four game pieces, twelve in the left frame and twelve in the right frame, and the only terracotta orange is the game pieces.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「同じ油・ちがう並び方」「くずれやすい列」「くずれにくい列」「低い温度でとける」「高い温度でとける」「朝礼の列を、コマでたとえた絵です」「本物の結晶の形ではありません」. The corner brackets 「 」 in this prompt only show where each text begins and ends; never draw any corner brackets in the image. Do not draw any numbers, units, other text, letters, English words or color codes anywhere in the image.
```

**検品チェックリスト(イラスト2)**:
- [ ] **コマが左右とも12こ(4こ × 3列)か(最重要)。**拡大して数える
- [ ] **コマの形・大きさ・色が左右で同じか(最重要)。**
- [ ] **左=あいだが広い列=「くずれやすい列」「低い温度でとける」、右=すき間のない列=「くずれにくい列」「高い温度でとける」か(最重要)。**
- [ ] 左もきちんとした列か。ちらばる・たおれる・かたむくコマが無いか
- [ ] コマに顔・手足・服が無いか。人に見えないか
- [ ] 本物の結晶や分子の図(玉と棒、格子の線、宝石の形)に見えないか。○×・矢印が無いか
- [ ] 「朝礼の列を、コマでたとえた絵です」「本物の結晶の形ではありません」の2行があり、読める大きさか
- [ ] 文字の崩れ(「並」「列」「低」「温」「朝礼」の「礼」、「結晶」の「晶」)
- 直らないとき: 下のスクリプトの `2` で図全体を作り直す。コマは幅56・高さ92。左は横108px・縦160pxおき(まん中の列だけ30px右)、右は横60px・縦98pxおき。枠は x=40〜580 / 620〜1160、y=185〜695

---

## 4. 解説イラスト3: つやのあるチョコと、白っぽくなったチョコ(`illustrations/choco-kuchidoke-03.png`, 1200×900)

挿入位置: 本文84行目の📎(「どちらも、食べても害はないとされますが、口どけや味は落ちます。」のあと)。
本文との対応: 表面につやが出る(66行目)/白っぽくなるのは「ブルーム」で、多くの場合カビではない(76〜78行目)/ふわふわしたものはカビかもしれない、迷ったら大人に見せる(86〜88行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book comparison for children that shows two chocolate bars of exactly the same shape, side by side: on the left a glossy one, and on the right one whose surface has turned whitish with a flat, dry, powdery pattern.

At the very top of the image, centered, write 「同じ形のチョコ、どこがちがう?」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about three fifths of the image height tall, with a cream fill and a dark brown outline.

In the middle of each frame, draw one plain chocolate bar seen straight from above, standing upright, a little more than half as wide as the frame and about three quarters as tall as the frame. Both bars have exactly the same outline, the same size and the same dark brown (#483628) color, with exactly six large, almost square blocks, two across and three down, separated by thin shadow tone (#bf673c) grooves. Neither bar is broken, melted or bitten.

The bar in the left frame is glossy: on each of its six blocks there are two short, straight, clean-edged diagonal gloss marks in flat light teal (#92b5ab), all slanting in the same direction. There is no cream and no pale pattern on the left bar.

The bar in the right frame has lost its gloss: there are no gloss marks on it. Instead, a pale pattern in flat cream (#fbf3e4) lies on its surface: several thin, uneven, gently wavy streaks of different lengths, spread over all six blocks, with a few very tiny specks between them, as if a little dry powder had been lightly rubbed onto it. The dark brown chocolate still covers clearly more than half of the bar's surface, and the grooves can still be seen between the streaks. The pattern is completely flat and thin, like marks printed on the surface: it never sticks out, it never reaches past the edge of the bar, and it has no outline and no shadow. It must not look like mold: no fluff, no fuzz, no hair, no cotton, no round colonies, no rings, no raised spots, and no green, gray or blue. It must not look like clouds, snow, melted cream, icing or drawn letters either.

Just below the left frame, centered on it, write 「つやのあるチョコ」 in bold. Just below the right frame, centered on it, write 「白っぽくなったチョコ」 in bold, and directly under that, in smaller text, write 「ブルームといいます」. There are no leader lines and no arrows.

At the bottom of the image, centered, write 「白くなっても、多くの場合、カビではありません」 on one line and 「迷ったら食べずに、大人に見せてください」 on the next line, both the same size and easy to read. These sentences are only text: do not draw mold, a warning sign, a check mark or a cross.

Keep a clear empty margin above the title, below the last line and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines, for all text and for chocolate. Do not introduce any other colors such as a second brown, milk chocolate brown, reddish brown, caramel, tan, beige, yellow, mustard, gold, silver, green, olive, white, gray, black, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures or transparency effects that create new colors. All text is dark brown (#483628), never black. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Chocolate, wherever this prompt asks for it, is drawn in a fixed way. Its whole body is flat dark brown (#483628). The grooves between its squares are thin lines in the shadow tone (#bf673c), so that the squares can be seen on the dark brown. Its gloss is only one or two short, straight, clean-edged diagonal marks. The chocolate is a plain, generic, made-up shape: large, simple, almost square blocks with rounded corners and completely empty surfaces. It must not look like the product of any real company: no sticks or fingers, no triangular peaks, no narrow oblong blocks in many rows, no letters, no logo, no emblem, no stamped pattern and no picture on its surface, and there is no wrapper, no foil, no paper, no box, no label and no price tag anywhere. Melted chocolate is the same flat dark brown, low, wide and smooth with a gently wavy edge; it is never a tall swirled heap, never a coil and never separate lumps. Never give a piece of chocolate, a game piece or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, faces, lips, tongues, teeth or human bodies anywhere, do not draw bite marks, and do not draw dogs, cats or any other animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, dirty or dangerous. There is no fire, no flame, no stove, no pot, no hot water, no steam and no smoke. Do not draw hearts, ribbons, gift boxes, flowers, cocoa beans, cocoa pods, nuts, milk, butter, plates, cups, tables, rooms, windows, the Sun, snow, flags, magnifying glasses, chemical symbols, molecules, check marks, crosses, stars, or anything else that this prompt does not ask for. In this image, there are exactly two chocolate bars, the glossy one on the left and the whitish one on the right, light teal appears only as the gloss marks on the left bar, and there is no terracotta orange (#e08454) area at all.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「同じ形のチョコ、どこがちがう?」「つやのあるチョコ」「白っぽくなったチョコ」「ブルームといいます」「白くなっても、多くの場合、カビではありません」「迷ったら食べずに、大人に見せてください」. The corner brackets 「 」 in this prompt only show where each text begins and ends; never draw any corner brackets in the image. The question mark may be drawn either narrow or full width. Do not draw any numbers, units, other text, letters, English words or color codes anywhere in the image.
```

**検品チェックリスト(イラスト3)**:
- [ ] **右の白がカビに見えないか(最重要)。**ふわふわ・毛・丸いかたまり・輪・厚み・影・緑や灰色があれば不採用。白が板のふちからはみ出していないか
- [ ] **2つの板が同じ形・同じ大きさ・同じ数の四角(横2 × 縦3)か(最重要)。**
- [ ] 左=つや(淡ティールの短い線)、右=白いもよう(クリーム)で、左右が逆でないか。左に白いもようが無いか
- [ ] 右の板も、地のダークブラウンが半分より多く見えるか(ホワイトチョコや、クリームをぬったお菓子に見えないか)
- [ ] ロゴ・刻印・包み紙・銀紙・歯形が無く、特定の商品に見えないか。白いすじが文字に見えないか
- [ ] **「白くなっても、多くの場合、カビではありません」の「多くの場合」が抜けていないか(最重要)。**「迷ったら食べずに、大人に見せてください」があるか
- [ ] 文字の崩れ(「白っぽく」の「ぽ」が「ぼ」に、「ブルーム」が「ブレーム」「プルーム」に、「迷」「場合」の字形)
- 直らないとき: 白いもようだけなら、もようをダークブラウンで塗りつぶして、下のスクリプトの `suji` で描き直す。全体なら `3` で作り直す(板は幅300・高さ420、左上が (160, 180) と (740, 180))

---

## 代替案: PIL で描き直すスクリプト

Gemini で直らないときに使う。3枚とも 1200×900 で描けること、`title` がカバーの仮の絵で動くことを、実際に実行して確認済み。見た目は Gemini より簡素なので、イラスト2・3 はまず再生成を優先する。
下の内容を `fix_choco.py` としてリポジトリの外に保存し、次のように実行する:

```bash
/usr/bin/python3 fix_choco.py 1 illustrations/choco-kuchidoke-01.png   # 2・3も同じ
/usr/bin/python3 fix_choco.py title 元のカバー.png covers/choco-kuchidoke.png
```

```python
import math, sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipag.ttf'
CR,TE,SH,DT,LT,BR='#fbf3e4','#e08454','#bf673c','#3a6960','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
def new(w,h):
    global im,d
    im=Image.new('RGB',(w*S,h*S),CR);d=ImageDraw.Draw(im)
def text(x,y,t,size,anchor='mm',bold=1):
    d.text((x*S,y*S),t,font=ImageFont.truetype(F,size*S),fill=BR,anchor=anchor,stroke_width=bold*S,stroke_fill=BR)
def rect(x0,y0,x1,y1,r=0,fill=None,outline=BR,width=4):
    d.rounded_rectangle([x0*S,y0*S,x1*S,y1*S],r*S,fill=fill,outline=outline,width=width*S)
def oval(x,y,rx,ry,fill,outline=None,width=4):
    d.ellipse([(x-rx)*S,(y-ry)*S,(x+rx)*S,(y+ry)*S],fill=fill,outline=outline,width=width*S)
def line(pts,w,col=BR):d.line([(x*S,y*S) for x,y in pts],fill=col,width=w*S,joint='curve')

def tamari(x,y,rx,ry):
    """とけたチョコ。ふちが波うつ、平らなたまり"""
    q=[]
    for i in range(180):
        a=i*math.pi/90;k=1+0.10*math.sin(3*a+0.6)+0.06*math.sin(5*a+1.5);q.append(((x+rx*k*math.cos(a))*S,(y+ry*k*math.sin(a))*S))
    d.polygon(q,fill=BR)
def suji(x,y,w,h,p):
    """ブルームの白。平らで細長い、ふぞろいなすじ"""
    up,lo=[],[]
    for i in range(61):
        t=i/60;m=y+7*math.sin(5*t+p);k=h/2*math.sin(math.pi*t)**0.6*(1+0.35*math.sin(11*t+2*p))
        up.append(((x+w*t)*S,(m-k)*S));lo.append(((x+w*t)*S,(m+k)*S))
    d.polygon(up+lo[::-1],fill=CR)

def fig1(out):
    """温度の目もり。1℃=34px。y=770-34×(温度-20)"""
    new(1200,900);Y=lambda t:770-34*(t-20)
    text(600,62,'口の中は、とける温度より少しあたたかい',48)
    bar=Image.new('RGB',im.size,LT);b=ImageDraw.Draw(bar)
    b.rectangle([0,0,1200*S,Y(33)*S],fill=TE)          # 33℃より上は全部テラコッタ
    y,row=Y(33),0
    while y<Y(28):                                      # 28〜33℃は、点がだんだん大きくなる帯
        r=1.5+8*(Y(28)-y)/(Y(28)-Y(33))
        for i in range(-1,8):
            x=400+i*16+(8 if row%2 else 0);b.ellipse([(x-r)*S,(y-r)*S,(x+r)*S,(y+r)*S],fill=TE)
        y+=14;row+=1
    m=Image.new('L',im.size,0);ImageDraw.Draw(m).rounded_rectangle([400*S,140*S,480*S,820*S],40*S,fill=255)
    im.paste(bar,(0,0),m);rect(400,140,480,820,40)
    for t,num,word in ((37,'37℃くらい','口の中'),(33,'33℃くらい','油がとける'),(28,'28℃前後','やわらかくなりはじめる'),(20,'20℃くらい','部屋')):
        line([(482,Y(t)),(522,Y(t))],6);text(540,Y(t),num,44,'lm');text(775,Y(t),word,34,'lm')
    tamari(200,212,122,24);rect(150,135,250,222,26,BR)  # とろりとしたチョコ(角が丸くなり、下がたまりに広がる)
    rect(166,150,234,200,14,None,SH,3);line([(176,172),(188,160)],5,LT)
    text(200,264,'とろりとしたチョコ',30)
    rect(140,655,260,775,14,BR);rect(158,673,242,757,8,None,SH,3);line([(170,700),(187,683)],6,LT)  # 固いチョコ
    text(200,806,'固いチョコ',30)
    text(600,862,'とけやすさは、チョコの種類によっても変わります',28)
    im.resize((1200,900),Image.LANCZOS).save(out)

def koma(x,y):
    """すごろくのコマ。(x,y) は底のまん中。幅56・高さ92"""
    P=lambda q:[((x+a)*S,(y+b)*S) for a,b in q]
    d.polygon(P([(-11,-60),(11,-60),(26,-12),(-26,-12)]),fill=TE,outline=BR,width=4*S)
    rect(x-28,y-16,x+28,y,6,TE);oval(x,y-72,20,20,TE,BR)

def fig2(out):
    """たとえの絵。左右とも同じコマを12こ(4こ×3列)"""
    new(1200,900)
    text(600,62,'同じ油・ちがう並び方',52)
    for x0,head,cap in ((40,'くずれやすい列','低い温度でとける'),(620,'くずれにくい列','高い温度でとける')):
        text(x0+270,145,head,42);rect(x0,185,x0+540,695,24);text(x0+270,742,cap,42)
    for r in range(3):
        for c in range(4):
            koma(40+93+c*108+(30 if r%2 else 0),320+r*160)   # 左: あいだが広く、1列おきにずれる
            koma(620+270+(c-1.5)*60,390+r*98)                # 右: となりとも前後とも、ほぼすき間なし
    text(600,805,'朝礼の列を、コマでたとえた絵です',32);text(600,850,'本物の結晶の形ではありません',32)
    im.resize((1200,900),Image.LANCZOS).save(out)

def ita(x0,y0):
    """板チョコ(横2×縦3の大きな四角)。幅300・高さ420"""
    rect(x0,y0,x0+300,y0+420,22,BR)
    for c in range(2):
        for r in range(3):rect(x0+16+c*138,y0+15+r*132,x0+16+c*138+130,y0+15+r*132+126,12,None,SH,3)

def fig3(out):
    new(1200,900)
    text(600,62,'同じ形のチョコ、どこがちがう?',48)
    for x0,cap in ((40,'つやのあるチョコ'),(620,'白っぽくなったチョコ')):
        rect(x0,115,x0+540,665,24);ita(x0+120,180);text(x0+270,712,cap,40)
    for x in (205,343):
        for y in (232,364,496):line([(x,y+26),(x+34,y-8)],9,LT);line([(x+24,y+26),(x+44,y+6)],5,LT)   # つや
    for x,y,w,h,p in ((752,222,115,20,0),(790,268,80,13,2),(905,240,110,18,1),(925,292,95,14,3),(748,345,95,15,4),(775,392,125,22,1),
                      (915,365,105,20,5),(940,415,80,12,0),(757,470,120,18,2),(780,520,85,13,3),(750,562,90,14,0),(900,480,100,16,4),(915,535,115,22,2)):suji(x,y,w,h,p)
    for x,y in ((870,205),(885,300),(772,315),(900,340),(1022,340),(870,440),(765,430),(890,575),(1022,270),(845,325),(1012,585),(865,560),(1020,450),(900,440)):oval(x,y,3,3,CR)
    text(890,757,'ブルームといいます',32)
    text(600,815,'白くなっても、多くの場合、カビではありません',34)
    text(600,858,'迷ったら食べずに、大人に見せてください',34)
    im.resize((1200,900),Image.LANCZOS).save(out)

def title(src,out):
    """カバーのタイトルだけを焼き直す。左側(x=0〜760)をクリームで塗り、6行を書く"""
    global im,d
    im=Image.open(src).convert('RGB').resize((1280*S,670*S),Image.LANCZOS);d=ImageDraw.Draw(im)
    d.rectangle([0,0,760*S,670*S],fill=CR)
    for y,t in ((112,'チョコは、'),(222,'なぜ口の中で'),(332,'とけるの?')):text(60,y,t,92,'lm',2)
    for y,t in ((440,'中の油は、'),(512,'「並び方」によって'),(584,'とける温度が変わる')):text(60,y,t,56,'lm',1)
    im.resize((1280,670),Image.LANCZOS).save(out)

if __name__=='__main__':
    k=sys.argv[1]
    if k=='title':title(sys.argv[2],sys.argv[3])
    else:{'1':fig1,'2':fig2,'3':fig3}[k](sys.argv[2])
```

---

## 共通の検品(4枚とも)

- [ ] **サイズ**: カバー 1280×670、イラスト 1200×900。先に確かめる:

```bash
for f in covers/choco-kuchidoke.png illustrations/choco-kuchidoke-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;print(sys.argv[1],Image.open(sys.argv[1]).size)" $f; done
```

- [ ] ちがうときは、下のコマンドで合わせる(引数: 元の画像・保存先・幅・高さ)。縦横を別々の倍率にしない。過去の Gemini の解説イラストは 1152×864 で、1200×900 へは**拡大**になる。切り落としが元の1割を超えるときは、合わせずに再生成する。元の画像は残しておく。

```bash
/usr/bin/python3 - 元の画像.png illustrations/choco-kuchidoke-01.png 1200 900 <<'EOF'
import sys
from PIL import Image
src,dst,TW,TH=sys.argv[1],sys.argv[2],int(sys.argv[3]),int(sys.argv[4])
im=Image.open(src).convert('RGB');w,h=im.size;r=TW/TH
if abs(w/h-r)>0.001:
    if w/h>r:nw=round(h*r);im=im.crop(((w-nw)//2,0,(w-nw)//2+nw,h))
    else:nh=round(w/r);im=im.crop((0,(h-nh)//2,w,(h-nh)//2+nh))
    cut=1-im.size[0]*im.size[1]/(w*h);print('切り落とし %.1f%%'%(100*cut))
    if cut>0.1:sys.exit('1割を超えるので保存しません。再生成してください')
print('%dx%d -> %dx%d(倍率 %.3f)'%(*im.size,TW,TH,TW/im.size[0]))
im.resize((TW,TH),Image.LANCZOS).save(dst);print(dst,Image.open(dst).size)
EOF
```

- [ ] **色**: 下のコマンドで、パレットごとの割合と、パレット外の色を出す。**「パレット外」が8%を超える、または1つの色が2%を超えたら**、目で確かめて直すか再生成する。ほかの茶色(ミルクチョコの色など)で塗られると、ここに出る。
  目安の根拠: 仮の図4枚は2〜5%、合格済みの過去の画像6枚は2〜7%(1色では1.2%まで)、チョコを `#6b4226` で塗った図は24%。

```bash
/usr/bin/python3 - covers/choco-kuchidoke.png illustrations/choco-kuchidoke-0{1,2,3}.png <<'EOF'
import sys
from PIL import Image
P={'クリーム':(0xfb,0xf3,0xe4),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c),'ティール':(0x3a,0x69,0x60),'淡ティール':(0x92,0xb5,0xab),'ダークブラウン':(0x48,0x36,0x28)}
for f in sys.argv[1:]:
    im=Image.open(f).convert('RGB').resize((400,300),Image.NEAREST);b=im.tobytes();n=len(b)//3
    c=dict.fromkeys(P,0);far=black=0;other={}
    for i in range(0,len(b),3):
        p=tuple(b[i:i+3]);k=min(P,key=lambda q:sum((x-y)**2 for x,y in zip(p,P[q])));e=sum((x-y)**2 for x,y in zip(p,P[k]))
        if max(p)<52:black+=1
        elif e>900:far+=1;o=tuple(v//24*24+12 for v in p);other[o]=other.get(o,0)+1
        else:c[k]+=1
    print(f,' '.join('%s%.1f%%'%(k,100*v/n) for k,v in c.items()),'| ほぼ黒%.1f%%'%(100*black/n),'| パレット外%.1f%%'%(100*far/n),
          '多い順:',' '.join('#%02x%02x%02x(%.1f%%)'%(*o,100*v/n) for o,v in sorted(other.items(),key=lambda q:-q[1])[:3]))
EOF
```

- [ ] 「ほぼ黒」が多いときは、暗い画素をダークブラウン `#483628` に寄せる(過去の生成で、字がほぼ黒になった例がある)
- [ ] 許可した文字以外(英語・色コード・余計な数字・題のかぎかっこ)が描かれていないか
- [ ] 人・顔・手・犬・猫・口・歯・ロゴ・包み紙が描かれていないか
- [ ] ファイル名が本文の📎と一致しているか: `-01`=30行目、`-02`=54行目、`-03`=84行目
