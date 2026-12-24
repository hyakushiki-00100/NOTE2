# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」は、作成時点(整形前、2026-12-24)の `articles/sakura-fuyu.md` の行番号。整形後は `articles/sakura-fuyu.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(`-01`、46行目)→ イラスト2(`-02`、78行目)→ イラスト3(`-03`、104行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」の桜の記事(`articles/sakura-fuyu.md`)用イラスト一式
**確定タイトル**: 暖かい春に咲く桜に、なぜ冬の寒さが必要なの? 花の芽を起こす「寒さの目覚まし」
(39字。コードで計数し、本文2行目との一致も確認。「?」と直後のスペースは半角。かぎかっこは題の一部なので描く)
**用途**: Gemini(画像生成)にそのまま貼り付けて使う。画像生成はオーナーが行う。文字入り版のみ。

**使い方**: 下の4つのコードブロックを、1つずつ丸ごとコピーして貼る。共通の画風(配色・線・背景・禁止事項)は、どのブロックにも全文入っている。

**このプロンプト集で入れている対策**:
- **花びらをピンクにしない。**「本物はピンクだが、この絵ではクリーム色」と理由ごと書いた。桜と書くだけでピンクになりやすいため。桜らしさは、5枚の花びらと、先の小さな切れこみで出す(切れこみが無いと梅に見える)。
- **目覚めた芽(図1の③)は、②の「そっくりの写し」と指定。**ちがいは、背景の淡ティール(寒さ)と時計だけ。本文42行目の「外から見ただけでは、目覚めたかどうかも分からない」に合わせる。
- **花の時期に葉をかかない。**葉は図1の夏だけ。夏の葉と春の花がまざると、4つの季節のちがいが分かりにくくなるため。
- **図2は左右とも春の絵。**「冬に咲いた」と読まれないよう、見出しを「〜冬のあと」にした。芽の場所は左右とも6か所で、場所ごとに状態を指定した。
- **目覚まし時計はたとえ。**点線の丸で囲み、「たとえ」と添える。鳴っている線はかかない(本文36行目「ジリリと1回鳴れば起きる、というものではありません」)。
- **数字は、図3の「5〜6輪さいた」だけ。**ほかの3枚には1つも入れない。時計は目もりと針だけ。プロンプトの数は英単語で書き、数字は色コードとこの1か所だけにした(コードで確認済み)。
- かぎかっこは、カバーの5行目だけに描く。イラスト3枚では「描かない」と明記した。

**📎マーカーから変えた・足した点(`writer`/`note-qa` の確認対象)**:
- **イラスト1**: 題「桜の花の芽の一年」、下の文「目覚めても、外から見ただけでは分からない」(本文42行目)、時計の「たとえ」を足した。③の背景だけ淡ティールにした。
- **イラスト1・2の花**: 1つの芽から、花が3つのまとまりで出る形にした(図1の④は、開いた花2つと丸いつぼみ1つ)。ソメイヨシノは、1つの花の芽から数輪が咲くため。**本文に無い点なので、`note-qa` で確認する。**
- **イラスト2**: 題「冬の寒さで、春の咲き方が変わる」と「冬が暖かい地方のソメイヨシノ」を足した。左右の見出しに「のあと」を足した。
- **イラスト3**: 題「桜の観察ノート」と「地面から見上げよう」(本文96行目)を足した。子どもは小さいノートを両手で持つ(手が枝へのびるのを防ぐため)。

**色の決定事項**(パレットの4色と陰影・淡色だけ。例外色は使わない):

| 描くもの | 色 |
|---|---|
| 花びら | クリーム `#fbf3e4`+ダークブラウンの線 |
| 花の中心 | テラコッタ `#e08454`、おしべの線はダークブラウン |
| 芽 | テラコッタ。ふくらんだ芽は、先だけクリーム |
| 枝・幹 | 陰影色 `#bf673c` |
| 葉(図1の夏だけ) | ディープティール `#3a6960` |
| 時計 | ディープティールの本体、クリームの文字ばん、テラコッタのベル |
| 寒さの背景(カバーの上半分、図1の③) | 淡ティール `#92b5ab` |
| 春の背景(カバーの下半分) | テラコッタ |
| 子ども(図3) | 肌はクリーム、上着はディープティール、髪とズボンはダークブラウン |
| 文字・線 | ダークブラウン `#483628` |

**安全・内容面の制約(全画像共通)**:
- 枝を折る、引っぱる、木に登る、幹にふれる、根もとをふむ絵は不採用(本文106〜108行目)。
- 人は図3の子ども1人だけ。実在の人や、既存のキャラクターに似た姿は不採用。
- 地名・年・日数・気温(2020年、鹿児島、10℃、2か月など)は画像に入れない。
- 商用製品名・ロゴ・研究機関の名前は入れない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| 記事カバー(`covers/sakura-fuyu.png`、1280×670) | 未生成 |
| 解説イラスト1(`illustrations/sakura-fuyu-01.png`、1200×900、花の芽の一年) | 未生成 |
| 解説イラスト2(`illustrations/sakura-fuyu-02.png`、1200×900、寒さが足りた冬と暖かすぎた冬) | 未生成 |
| 解説イラスト3(`illustrations/sakura-fuyu-03.png`、1200×900、観察ノートと見上げる子ども) | 未生成 |

生成後は、下の「生成後のチェックリスト」で確かめてから、`note-qa` にかける。

---

## 1. 記事カバー(`covers/sakura-fuyu.png`, 1280×670)

左にタイトル、右のパネルは上下2段。上は冬(かたい芽と目覚まし時計)、下は春(大きな花)。改行は次の5行。

- 大きく: 暖かい春に咲く桜に、/なぜ冬の寒さが/必要なの?
- 少し小さく(約8.5割): 花の芽を起こす/「寒さの目覚まし」

IPAゴシックの仮組みでは、大68px・小58pxで、いちばん長い1行目の右端が x=740。パネル(x=805〜)に接しない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. One horizontal dark brown line divides the panel into two halves of the same height. The upper half is winter and has a flat light teal (#92b5ab) background. The lower half is spring and has a flat terracotta orange (#e08454) background.

In the upper half, one cherry twig comes in from the right edge of the panel, and on it sits exactly one large hard closed flower bud, tightly shut, with no petals showing. To the left of the bud stands one alarm clock, about as tall as the bud is or slightly taller. The clock is only a picture of an idea and does not touch the bud or the twig. There are no leaves and no flowers in the upper half.

In the lower half, the same cherry twig comes in from the right edge of the panel in the same way, and on it is exactly one very large open cherry blossom, seen from the front, filling most of the height of the lower half, with five cream petals, each with one small notch at its tip. There are no leaves, no buds and no clock in the lower half.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
暖かい春に咲く桜に、
なぜ冬の寒さが
必要なの?
花の芽を起こす
「寒さの目覚まし」
The first three lines are large and all the same size. The last two lines are slightly smaller, about eight and a half tenths of the size of the first three lines, and both the same size, with a slightly wider space between the third line and the fourth line. The corner brackets around the words in the fifth line are part of the title: draw one opening bracket at the start of the fifth line and one closing bracket at its end, exactly once, and draw no brackets or quotation marks anywhere else. Every character must match these five lines exactly, with no characters added, removed or changed. The word 寒さ appears twice, in the second line and in the fifth line. The character 暖, warm, has the sun radical 日 on its left. The character 寒, cold, has two short strokes at its bottom. The character 芽, bud, has the grass radical on top. The question mark at the end of the third line may be drawn either narrow or full width. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least four percent of the image width at the left edge. The title and the panel must not touch or overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as pink, pale pink, rose, magenta, purple, red, white, gray, black, yellow, gold, beige, tan, green, yellow-green, blue or sky blue, and do not use gradients, glows, sparkles, blush, soft shading, photo-like textures or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The plant parts are always drawn in the same fixed ways. Real cherry blossoms are pink, but in this image the petals are always flat cream (#fbf3e4) with a dark brown outline, with no pink at all, not even a faint tint. Every open flower is seen from the front and has exactly five petals of equal size, and each petal has one small V-shaped notch in the middle of its outer tip, as real cherry petals do; in the center of each flower there is one small terracotta orange dot with a few very short dark brown stamen lines around it. It must not look like a plum blossom with round petals without notches, and never has four, six or more petals. A hard closed flower bud is a small plump teardrop with a pointed tip, in flat terracotta orange with a dark brown outline and two or three curved dark brown lines for its overlapping scales. A twig is smooth and healthy, in flat shadow tone (#bf673c) with a dark brown outline; it is a living cherry twig, never gray, cracked, broken, thorny, twisted or dead-looking. Leaves, only where this prompt asks for them, are flat deep teal ovals with a pointed tip and a dark brown outline. Never give a bud, a flower, a leaf, a twig, a tree, a clock or anything else that is not a person a face, eyes, a mouth, arms, legs, a hat or a blanket, and never draw sleep marks: this is a science picture, not a character picture. The alarm clock is a simple round old-fashioned one with a deep teal case, a cream dial, two small terracotta orange bells on top and two short feet; its dial has only short tick marks and two hands, with no numbers and no letters, and it is quiet, with no ringing lines. Do not draw any people, children, teachers, hands, faces or bodies anywhere. The mood is calm, gentle and cheerful, and nothing should look sad, scary or dangerous. Do not draw snow, snowflakes, ice, wind, the Sun, the Moon, clouds, thermometers, calendars, maps, flags, birds, insects, animals, fruit, cherries, falling petals, picnic mats, lanterns, buildings, fences, scissors, saws, ladders, ropes, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos or stickers. In this image, there is exactly one closed bud, exactly one open flower and exactly one alarm clock, and there are no leaves and no arrows anywhere.

The only text allowed in the image is the Japanese title above, written once in those five lines. Do not draw any numbers, digits, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**検品**:
- [ ] **タイトルが一字一句同じか(最重要)**。まちがいやすい字: 「暖」→「曖」「緩」、「寒」→「塞」「実」、「芽」→「茅」、「桜」→「楼」、「咲」、「覚」→「党」、「起」、「必要」、「ぜ」の濁点
- [ ] 5行の改行が指定どおりか。5行目のかぎかっこが、はじめと終わりに1つずつあるか。ほかの行に無いか
- [ ] **花びらがクリーム色で5枚、先に切れこみがあるか(最重要)**。ピンクは不採用
- [ ] 上の芽がかたく閉じているか。花びらが見えていないか
- [ ] 時計に数字・顔・鳴っている線が無いか。芽に顔が無いか
- [ ] 文字がパネルや端に接していないか。題のほかに文字・数字・ロゴが無いか

**直し方**: 文字だけが崩れたときは、下の修正スクリプトの `cover` で左側のタイトルを焼き直す(右の絵は残る)。花がピンクのときは再生成する。

---

## 2. 解説イラスト1: 桜の花の芽の一年(`illustrations/sakura-fuyu-01.png`)

本文46行目の📎。対応する本文: 18行目(夏にできる)、24〜26行目(秋から冬に眠る)、32〜36行目(寒さで目覚める)、42行目(外からは分からない)、44行目(暖かさで育って咲く)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows one year in the life of the flower buds on one cherry twig, in four steps from left to right. It is not a technical chart: there are no axes, no grids and no numbers anywhere.

At the very top of the image, centered, write 「桜の花の芽の一年」 in bold dark brown.

Below the title, draw four tall rounded rectangle panels of exactly the same size in one row, with their tops and bottoms exactly lined up and with a small gap between them. In each gap, at the middle height, draw one small solid terracotta orange arrow pointing right, so there are exactly three arrows, all pointing right. The first, second and fourth panels have a cream background. Only the third panel has a flat light teal (#92b5ab) background, which means cold weather.

In every panel there is the same single cherry twig: the same shape, the same size and the same position, rising from the bottom edge of the panel almost straight up. On this twig there are exactly two places for flower buds, one on the left side a little above the middle and one on the right side a little below the middle, and these two places are the same in all four panels.

First panel, summer: the twig has six healthy deep teal leaves. At the two bud places, just where a leaf joins the twig, there are two very small, new, closed buds, about half as large as the buds in the second panel. They are small but clearly visible. No flowers.

Second panel, autumn to winter: all the leaves are gone. At the two bud places there are two hard, tightly closed buds. No leaves, no flowers.

Third panel, winter: the twig and its two buds are an exact copy of the second panel. The two buds have exactly the same size, the same shape, the same color and the same closed tip as in the second panel. They are not bigger, not rounder, not opening, and no petals show. The only differences from the second panel are the light teal background and one small alarm clock in the upper right part of the panel, inside a thin dashed dark brown circle, away from the twig. The clock is only a comparison, not a real clock hanging on the tree. Just below the dashed circle, write 「たとえ」 in small bold text.

Fourth panel, spring: at each of the same two bud places, a small bunch has grown out on short stalks: two open cherry blossoms with five notched cream petals each, and one round cream blossom that is still closed, with a small terracotta orange base. So there are four open flowers and two round closed blossoms in this panel. No leaves.

Above each panel, centered on it, write one season word in bold: above the first panel 「夏」, above the second 「秋から冬」, above the third 「冬」, above the fourth 「春」.

Below each panel, centered on it, write one short label in bold, in two lines. Below the first panel: first line 「花の芽が」, second line 「できる」. Below the second panel: first line 「眠る」, second line 「(休眠)」 with its round brackets. Below the third panel: first line 「寒さで」, second line 「目覚める」. Below the fourth panel: first line 「暖かさで」, second line 「育って咲く」.

At the bottom of the image, centered, write 「目覚めても、外から見ただけでは分からない」 in bold, in one line.

Keep a clear empty margin above the title, below the last line of text and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges of the image.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as pink, pale pink, rose, magenta, purple, red, white, gray, black, yellow, gold, beige, tan, green, yellow-green, blue or sky blue, and do not use gradients, glows, sparkles, blush, soft shading, photo-like textures or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The plant parts are always drawn in the same fixed ways. Real cherry blossoms are pink, but in this image the petals are always flat cream (#fbf3e4) with a dark brown outline, with no pink at all, not even a faint tint. Every open flower is seen from the front and has exactly five petals of equal size, and each petal has one small V-shaped notch in the middle of its outer tip, as real cherry petals do; in the center of each flower there is one small terracotta orange dot with a few very short dark brown stamen lines around it. It must not look like a plum blossom with round petals without notches, and never has four, six or more petals. A hard closed flower bud is a small plump teardrop with a pointed tip, in flat terracotta orange with a dark brown outline and two or three curved dark brown lines for its overlapping scales. A twig is smooth and healthy, in flat shadow tone (#bf673c) with a dark brown outline; it is a living cherry twig, never gray, cracked, broken, thorny, twisted or dead-looking. Leaves, only where this prompt asks for them, are flat deep teal ovals with a pointed tip and a dark brown outline. Never give a bud, a flower, a leaf, a twig, a tree, a clock or anything else that is not a person a face, eyes, a mouth, arms, legs, a hat or a blanket, and never draw sleep marks: this is a science picture, not a character picture. The alarm clock is a simple round old-fashioned one with a deep teal case, a cream dial, two small terracotta orange bells on top and two short feet; its dial has only short tick marks and two hands, with no numbers and no letters, and it is quiet, with no ringing lines. Do not draw any people, children, teachers, hands, faces or bodies anywhere. The mood is calm, gentle and cheerful, and nothing should look sad, scary or dangerous. Do not draw snow, snowflakes, ice, wind, the Sun, the Moon, clouds, thermometers, calendars, maps, flags, birds, insects, animals, fruit, cherries, falling petals, picnic mats, lanterns, buildings, fences, scissors, saws, ladders, ropes, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos or stickers. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there are exactly four panels, three arrows and one alarm clock.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「桜の花の芽の一年」「夏」「秋から冬」「冬」「春」「花の芽が」「できる」「眠る」「(休眠)」「寒さで」「目覚める」「暖かさで」「育って咲く」「たとえ」「目覚めても、外から見ただけでは分からない」. Do not draw any numbers, digits, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image. The arrows, the dashed circle and the tick marks on the clock are drawn shapes, not text.
```

**検品**:
- [ ] **②と③の芽が、同じ大きさ・同じ形・同じ場所か(最重要)**。③で芽がふくらむ、花びらが見える絵は不採用
- [ ] **4コマが左から 夏・秋から冬・冬・春 の順か(最重要)**。矢印が3本とも右向きか
- [ ] 4コマの枝の形と、芽の場所2つがそろっているか
- [ ] ①の芽が小さいか。葉があるのは①だけか。①に花が無いか
- [ ] 芽・時計に、顔・手足・ぼうし・毛布・「Z」が無いか
- [ ] 時計が点線の丸の中にあり、「たとえ」と書かれているか。数字が無いか
- [ ] 花びらがクリーム色で5枚、切れこみつきか。④に、丸いつぼみもあるか
- [ ] 文字が正しいか(「芽」→「茅」、「眠」→「眼」、「覚」→「党」、「暖」→「曖」、「休眠」、「育って」)。「眠る」の芽が枯れて見えないか

**直し方**: ③の芽だけがちがうときは、②の枝と芽を切り取って③に貼る方法もあるが、背景色がちがうので、色の境目を必ず見る。むずかしいときは、修正スクリプトの `01` で図全体を描き直す。

---

## 3. 解説イラスト2: 冬の寒さで、春の咲き方が変わる(`illustrations/sakura-fuyu-02.png`)

本文78行目の📎。対応する本文: 52行目(寒さが足りないと起きるのがおくれる)、56〜58行目(寒い地方と、冬が暖かい所のちがい)、64〜66行目(芽がそろわず、ばらばらに咲く)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that compares, side by side, the same cherry twig on a spring day after two different winters. Both pictures show spring, not winter. It is not a technical chart: there are no axes, no grids and no numbers anywhere.

At the very top of the image, centered, write 「冬の寒さで、春の咲き方が変わる」 in bold dark brown. Just below it, centered, in slightly smaller bold text, write 「冬が暖かい地方のソメイヨシノ」.

Below these two lines, draw two rounded rectangle panels of exactly the same size side by side, with a clear gap between them and with their tops and bottoms exactly lined up. Each panel is a little less than half of the image width wide and about half of the image height tall, with a cream background and a dark brown outline. There is no arrow between the panels.

Just above the left panel, centered on it, write 「寒さが足りた冬のあと」 in bold. Just above the right panel, centered on it, write 「暖かすぎた冬のあと」 in bold.

In both panels, draw exactly the same cherry twig: one main twig rising gently from the lower left edge of the panel toward the upper right, with one short side twig growing upward from its middle. The twig in the right panel is an exact copy of the twig in the left panel, with the same shape, the same direction, the same thickness and the same position, not a mirror image. On this twig there are exactly six bud places, at the same six positions in both panels, well apart from each other: the first above the main twig near its left end, the second below the main twig, the third at the tip of the side twig, the fourth below the main twig right of the middle, the fifth above the main twig near its right end, and the sixth at the right tip of the main twig. Nothing touches or crosses the edge of the panel except the left end of the main twig.

In the left panel, all six places have bloomed at the same time. At each of the six places there is one small bunch of three open cherry blossoms on short stalks, each flower with five notched cream petals. So there are exactly six bunches, and there are no closed buds at all.

In the right panel, the six places are at different stages. At the second and the fifth places, there is one small bunch of three open cherry blossoms, exactly like the bunches in the left panel. At the third and the sixth places, there is one swollen bud: about one and a half times as large as a hard closed bud, round and plump, with terracotta orange scales at its lower half and closed cream petals showing at its upper half. At the first and the fourth places, there is one small hard closed bud with no petals showing. So the right panel has exactly two bunches, two swollen buds and two hard closed buds, six in all. The three kinds are mixed along the twig, not sorted by kind. The twig in the right panel is just as healthy as the left one; its buds are only late, not dead. Do not draw withered, drooping, fallen or brown flowers.

There are no leaves in either panel.

Just below the left panel, centered on it, write 「そろって咲く」 in bold. Just below the right panel, centered on it, write two lines in bold: first 「おくれる」, and below it 「ばらばらに咲く」.

At the bottom of the image, centered, in smaller bold text, write 「寒い地方では、暖冬でも寒さが足りることが多い」 in one line.

Keep a clear empty margin above the title, below the last line of text and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges of the image.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as pink, pale pink, rose, magenta, purple, red, white, gray, black, yellow, gold, beige, tan, green, yellow-green, blue or sky blue, and do not use gradients, glows, sparkles, blush, soft shading, photo-like textures or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The plant parts are always drawn in the same fixed ways. Real cherry blossoms are pink, but in this image the petals are always flat cream (#fbf3e4) with a dark brown outline, with no pink at all, not even a faint tint. Every open flower is seen from the front and has exactly five petals of equal size, and each petal has one small V-shaped notch in the middle of its outer tip, as real cherry petals do; in the center of each flower there is one small terracotta orange dot with a few very short dark brown stamen lines around it. It must not look like a plum blossom with round petals without notches, and never has four, six or more petals. A hard closed flower bud is a small plump teardrop with a pointed tip, in flat terracotta orange with a dark brown outline and two or three curved dark brown lines for its overlapping scales. A twig is smooth and healthy, in flat shadow tone (#bf673c) with a dark brown outline; it is a living cherry twig, never gray, cracked, broken, thorny, twisted or dead-looking. Leaves, only where this prompt asks for them, are flat deep teal ovals with a pointed tip and a dark brown outline. Never give a bud, a flower, a leaf, a twig, a tree, a clock or anything else that is not a person a face, eyes, a mouth, arms, legs, a hat or a blanket, and never draw sleep marks: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, faces or bodies anywhere. The mood is calm, gentle and cheerful, and nothing should look sad, scary or dangerous. Do not draw snow, snowflakes, ice, wind, the Sun, the Moon, clouds, thermometers, calendars, maps, flags, birds, insects, animals, fruit, cherries, falling petals, picnic mats, lanterns, buildings, fences, scissors, saws, ladders, ropes, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos or stickers. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there are exactly two panels, and there are no clocks, no arrows and no leaves anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「冬の寒さで、春の咲き方が変わる」「冬が暖かい地方のソメイヨシノ」「寒さが足りた冬のあと」「暖かすぎた冬のあと」「そろって咲く」「おくれる」「ばらばらに咲く」「寒い地方では、暖冬でも寒さが足りることが多い」. Do not draw any numbers, digits, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image.
```

**検品**:
- [ ] **左右の枝が同じ形・同じ向きで、芽の場所が同じ数か(最重要)**。6か所でなくても、左右で同じ数・同じ場所ならよい。数がちがう、左右が鏡うつし、は不採用
- [ ] **左は全部咲いた花だけ、右は「花・ふくらんだ芽・かたい芽」の3種類がまじっているか(最重要)**。左右の取りちがえは不採用
- [ ] 右の3種類が、並べかえたように分かれず、まじっているか
- [ ] 右の枝が枯れて見えないか(灰色・ひび・しおれた花・落ちた花が無いか)
- [ ] 見出しが「〜冬のあと」か。雪など、冬の絵が無いか
- [ ] 「冬が暖かい地方のソメイヨシノ」と、下の「寒い地方では〜」が両方あるか。無いと「どこでも暖冬ならおくれる」と読める(本文54行目に反する)
- [ ] 花びらがクリーム色で5枚、切れこみつきか。葉が無いか
- [ ] 文字が正しいか(「足りた」、「暖かすぎた」、「暖冬」、「ソメイヨシノ」の「ソ」→「ン」・「シ」→「ツ」、「地方」)

**直し方**: 左右の数や形がずれて、2〜3回の再生成でも直らないときは、修正スクリプトの `02` で図全体を描き直す。

---

## 4. 解説イラスト3: 桜の観察ノート(`illustrations/sakura-fuyu-03.png`)

本文104行目の📎。対応する本文: 96行目(地面から見上げる。丸い芽と細い芽)、98行目(日付・芽のようす・気温)、100行目(5〜6輪)、106〜108行目(木を傷めない)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. On the left is one large open observation notebook with four sketches of a cherry tree. On the right is one child who stands a little away from a cherry tree and looks up at its branches without touching anything.

At the top of the left part, centered above the notebook, write 「桜の観察ノート」 in bold dark brown.

The open notebook fills roughly the left three fifths of the image width. It is seen straight from the front, with a deep teal cover edge, two cream pages side by side and one straight dark brown line between them. Each page has two sketches, one above the other, so there are exactly four sketches in a two by two arrangement. Each sketch has a short label below it in bold, and below the label two rows. The first row is the word 「日づけ」 followed by one long empty rectangle, and the second row is the word 「気温」 followed by one long empty rectangle. All eight rectangles are completely empty cream boxes with a thin dark brown outline: no numbers, no letters, no marks, no lines and no degree signs inside them, because the reader will fill them in.

Upper left sketch: a short piece of twig with one plump, round, closed flower bud, and below it the label 「丸い芽」. Upper right sketch: a short piece of twig with one closed bud that is clearly slender, about one third as wide as the round bud and about as tall, in the same terracotta orange, and below it the label 「細い芽」. Lower left sketch: a short piece of twig with one swollen bud, larger than the round bud, with terracotta orange scales at its lower half and closed cream petals showing at its upper half, and below it the label 「ふくらんだ芽」. Lower right sketch: a twig with exactly five open cherry blossoms on short stalks, each with five notched cream petals, and below it the label 「5〜6輪さいた」.

In the right two fifths of the image, draw a simple outdoor scene without a frame, on one thin flat dark brown ground line. At the far right stands one cherry tree with a smooth, healthy trunk in shadow tone (#bf673c), partly cut off by the right edge of the image. Its branches spread to the left, high above the child, with many small plump terracotta orange buds and a few open cream flowers on them. There are no leaves. The lowest branch is clearly higher than the child could reach.

The child stands on the left side of this scene, between the notebook and the tree, seen from the side, facing right, with the head tilted back a little, looking up at the branches and smiling softly. Between the child and the trunk there is a wide empty space, about as wide as the child is tall. The child stands on the flat ground, not on the roots. The child holds one small plain closed notebook against the chest with both hands, so both hands are busy and far away from the tree. The child does not touch, point at, reach for, pull or climb the trunk or any branch, and no branch touches the child.

The child is a very simple, original picture-book figure of elementary school age, not based on any real person or any existing character: a round head, short dark brown hair, a small dot eye, a tiny nose and a small smiling mouth, with cream skin, a plain deep teal coat, dark brown trousers and simple shadow tone shoes. No blush on the cheeks, no school uniform, no emblem, no name tag and no realistic facial details.

Below the scene on the right, centered under the child and the tree, write 「地面から見上げよう」 in bold, in one line.

Keep a clear empty margin above the title, below the last line of text and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges of the image. Only the trunk and the branches at the far right may touch the right edge.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as pink, pale pink, rose, magenta, purple, red, white, gray, black, yellow, gold, beige, tan, green, yellow-green, blue or sky blue, and do not use gradients, glows, sparkles, blush, soft shading, photo-like textures or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image. The plant parts are always drawn in the same fixed ways. Real cherry blossoms are pink, but in this image the petals are always flat cream (#fbf3e4) with a dark brown outline, with no pink at all, not even a faint tint. Every open flower is seen from the front and has exactly five petals of equal size, and each petal has one small V-shaped notch in the middle of its outer tip, as real cherry petals do; in the center of each flower there is one small terracotta orange dot with a few very short dark brown stamen lines around it. It must not look like a plum blossom with round petals without notches, and never has four, six or more petals. A hard closed flower bud is a small plump teardrop with a pointed tip, in flat terracotta orange with a dark brown outline and two or three curved dark brown lines for its overlapping scales. A twig is smooth and healthy, in flat shadow tone (#bf673c) with a dark brown outline; it is a living cherry twig, never gray, cracked, broken, thorny, twisted or dead-looking. Leaves, only where this prompt asks for them, are flat deep teal ovals with a pointed tip and a dark brown outline. Never give a bud, a flower, a leaf, a twig, a tree, a clock or anything else that is not a person a face, eyes, a mouth, arms, legs, a hat or a blanket, and never draw sleep marks: this is a science picture, not a character picture. The mood is calm, gentle and cheerful, and nothing should look sad, scary or dangerous. Do not draw snow, snowflakes, ice, wind, the Sun, the Moon, clouds, thermometers, calendars, maps, flags, birds, insects, animals, fruit, cherries, falling petals, picnic mats, lanterns, buildings, fences, scissors, saws, ladders, ropes, or anything else that this prompt does not ask for. Do not draw any brand names, product names, logos or stickers. The corner brackets 「 」 in this prompt only show where each piece of text begins and ends; never draw corner brackets, quotation marks or any other symbols around the text. In this image, there is exactly one child, one tree, one large open notebook with four sketches and eight empty boxes, and one small closed notebook in the child's hands. There are no other people, no clocks, no arrows and no pencils.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「日づけ」 and 「気温」 written exactly four times each, once under each sketch, and 「桜の観察ノート」「丸い芽」「細い芽」「ふくらんだ芽」「5〜6輪さいた」「地面から見上げよう」 written exactly once each. The digits in the one label 「5〜6輪さいた」 are the only digits allowed in the whole image. Do not draw any other numbers, dates, temperatures, degree signs, other text, letters, English words, corner brackets, symbols used as text or color codes anywhere in the image.
```

**検品**:
- [ ] **子どもが、枝・幹・根もとにふれていないか(最重要)**。木とのあいだに、広いすき間があるか。指さしで枝にとどきそうな絵も不採用
- [ ] **8つの空らんが、全部空か(最重要)**。日付・気温・「℃」・ななめ線があれば不採用か、クリームで塗りつぶす
- [ ] 「丸い芽」と「細い芽」の絵が逆でないか。細い芽が、ひと目で細いと分かるか
- [ ] 「5〜6輪さいた」の絵の花が、5つか6つか。4つ以下、7つ以上は不採用
- [ ] 「〜」が「-」や「~」、「5」「6」がほかの数字になっていないか。ほかに数字が無いか
- [ ] 子どもが、単純な絵本ふうか。実在の人や既存のキャラクターに似ていないか。校章・名札・ほおのピンクが無いか。両手の形が自然か
- [ ] 木が枯れて見えないか(芽と花があるか)。葉が無いか
- [ ] 文字が正しいか(「観察」、「芽」→「茅」、「輪」→「論」、「日づけ」の濁点、「気温」)

**直し方**: ノートの文字や空らんだけが崩れたときは、修正スクリプトの `03` で左側のノートだけを描き直す(右の子どもと木は残る)。子どもの姿勢や手が崩れたときは再生成する。子どもの代替の絵は、スクリプトには無い。

---

## 修正スクリプト(PIL)

下の内容を `fix_sakura.py` としてリポジトリの外に保存し、リポジトリの直下で `/usr/bin/python3` で実行する。**上書きするので、先に元の画像を残しておく。サイズも先に合わせておく。**

| 実行する引数 | 動き |
|---|---|
| `01 illustrations/sakura-fuyu-01.png` | 図1を全部描き直す。②と③の芽は同じ関数・同じ座標なので、必ず同じ形になる |
| `02 illustrations/sakura-fuyu-02.png` | 図2を全部描き直す。枝と芽の場所は左右で共通。実行すると、左右の数(6と6)が表示される |
| `03 illustrations/sakura-fuyu-03.png` | 左側(x=735まで)のノートだけを描き直す。子どもや木が x=735 より左にかかるときは使えない |
| `cover covers/sakura-fuyu.png` | 左側(x=775まで)を塗り、タイトルを焼き直す。パネルが x=775 より左まであるときは使えない |

`cover` は、画像が無い場所に書き出すと、右の絵も入った仮の図になる。`03` は、画像が無いとノートだけになるので、完成品には使わない。

主な座標(1200×900 での値):

- **図1**: 4コマは x=38・330・622・914 から幅248、y=185〜640。芽の場所は、コマの中央から (−9, y=385) と (+2, y=515)。時計は③の (+60, y=284)、半径30。
- **図2**: 枠は x=40〜580 と 620〜1160、y=202〜650。芽の6か所は `SPOT`(枠の左からの x、y=216 からの y、向き)。右の状態は `STATE` の2つ目の並びで変えられる。
- **図3**: ノートは x=30〜730、y=130〜850。

```python
import math, os, sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipag.ttf'
CR,TE,SH,DT,LT,BR='#fbf3e4','#e08454','#bf673c','#3a6960','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
kind,dst=sys.argv[1],sys.argv[2]
W,H=(1280,670) if kind=='cover' else (1200,900)
# cover と 03 は、もとの画像があれば読みこんで左側だけを直す
base=Image.open(dst).convert('RGB').resize((W*S,H*S),Image.LANCZOS) if kind in('cover','03') and os.path.exists(dst) else None
im=base or Image.new('RGB',(W*S,H*S),CR);d=ImageDraw.Draw(im)
def text(x,y,t,size,anchor='mm'):
    d.text((x*S,y*S),t,font=ImageFont.truetype(F,size*S),fill=BR,anchor=anchor,stroke_width=S,stroke_fill=BR)
def rect(x0,y0,x1,y1,r=0,fill=None,w=4):
    d.rounded_rectangle([v*S for v in(x0,y0,x1,y1)],r*S,fill=fill,outline=BR,width=w*S)
def dot(x,y,r,fill=CR,w=0):d.ellipse([(x-r)*S,(y-r)*S,(x+r)*S,(y+r)*S],fill=fill,outline=BR if w else None,width=w*S)
def line(p,w=3,col=BR):
    d.line([(x*S,y*S) for x,y in p],fill=col,width=round(w*S),joint='curve')
    for x,y in(p[0],p[-1]):dot(x,y,w/2,col)
def poly(p,fill,w=3):
    q=[(x*S,y*S) for x,y in p];d.polygon(q,fill=fill)
    if w:d.line(q+q[:2],fill=BR,width=round(w*S),joint='curve')
def bez(a,b,c,e,n=16):
    return [tuple((1-t)**3*a[i]+3*(1-t)**2*t*b[i]+3*(1-t)*t*t*c[i]+t**3*e[i] for i in(0,1)) for t in(k/n for k in range(n+1))]
def turn(p,x,y,deg):  # u=向いている方向、v=横。deg は 0が右、90が上
    a=math.radians(deg);c,s=math.cos(a),-math.sin(a)
    return [(x+u*c-v*s,y+u*s+v*c) for u,v in p]
def shape(L,h1,h2,tip=0):  # 左右対称の葉・芽・花びらの形
    r=bez((0,0),(L*.15,h1),(L*.75,h2),(L,tip))
    return r+[(u,-v) for u,v in reversed(r)]
def flower(x,y,r,deg=90):  # 花びらは5枚。先のまん中に切れこみ
    for k in range(5):
        p=shape(r,r*.42,r*.62,r*.15);p.insert(len(p)//2,(r*.8,0));poly(turn(p,x,y,deg+72*k),CR,max(2,r*.055))
    for k in range(5):
        q=turn([(0,0),(r*.38,0)],x,y,deg+36+72*k);line(q,max(1.4,r*.035));dot(*q[1],max(2.2,r*.06),BR)
    dot(x,y,r*.17,TE,2)
def bud(x,y,deg,L=46):  # かたい芽。眠っている芽も、目覚めたばかりの芽も、この1つの形だけを使う
    poly(turn(shape(L,L*.52,L*.36),x,y,deg),TE,3)
    line(turn(bez((L*.2,L*.27),(L*.45,L*.2),(L*.55,0),(L*.55,-L*.1)),x,y,deg),2.4)
    line(turn(bez((L*.5,L*.28),(L*.68,L*.2),(L*.78,L*.06),(L*.8,0)),x,y,deg),2.4)
def swell(x,y,deg,L=78):  # ふくらんだ芽。下はテラコッタのうろこ、先はクリーム色の花びら
    poly(turn(shape(L,L*.62,L*.56),x,y,deg),CR,3)
    for v in(-.3,.3):line(turn(bez((L*.45,L*v),(L*.65,L*v),(L*.9,L*v*.6),(L,0)),x,y,deg),2.4)
    r=bez((0,0),(L*.1,L*.40),(L*.3,L*.46),(L*.55,L*.42))
    poly(turn(r+[(L*.42,L*.14),(L*.6,0),(L*.42,-L*.14)]+[(u,-v) for u,v in reversed(r)],x,y,deg),TE,3)
def tsubomi(x,y,deg,r):  # 開く直前の、丸いつぼみ
    poly(turn(shape(r*1.5,r*.95,r*.8),x,y,deg),CR,2.4);line(turn(bez((r*.6,0),(r*.9,r*.2),(r*1.2,r*.15),(r*1.5,0)),x,y,deg),2)
    poly(turn(shape(r*.6,r*.55,r*.4),x,y,deg),TE,2.4)
def bunch(x,y,deg,r=34,last=False):  # 1つの芽から3つ。last=True なら、1つはまだ丸いつぼみ
    for i,(a,k) in enumerate(((-50,1.5),(50,1.5),(0,2.15))):
        c=last and i==0;q=turn([(0,0),(r*(1 if c else k),0)],x,y,deg+a);line(q,4,SH)
        if c:tsubomi(*q[1],deg+a,r*.8)
        else:flower(*q[1],r,deg+a)
def twig(p,w):
    line(p,w+6);line(p,w,SH)
def leaf(x,y,deg,L):
    poly(turn(shape(L,L*.36,L*.34),x,y,deg),DT,3);line(turn([(0,0),(L*.8,0)],x,y,deg),2.4,LT)
def clock(x,y,r):  # 文字ばんは目もりだけ。数字も顔もかかない
    for s in(-1,1):
        line([(x+s*r*.55,y+r*.7),(x+s*r*.8,y+r*1.12)],r*.16);b=turn(shape(r*.62,r*.5,r*.5),x,y,90-s*38)
        dot(x+s*r*.68,y-r*.86,r*.34,TE,3)
    dot(x,y,r,DT,3);dot(x,y,r*.76,CR,3)
    for k in range(12):line(turn([(r*.58,0),(r*.66,0)],x,y,30*k),1.6)
    line([(x,y),(x,y-r*.5)],3);line([(x,y),(x+r*.32,y+r*.12)],3);dot(x,y,r*.08,BR)
def ring(x,y,r,n=22):
    for k in range(n):line(turn([(r*math.cos(b),r*math.sin(b)) for b in(2*math.pi*(k+j/8)/n for j in range(5))],x,y,0),2.4)
def arrow(x0,x1,y,w=12):
    poly([(x0,y-w/2),(x1-18,y-w/2),(x1-18,y-w*1.3),(x1,y),(x1-18,y+w*1.3),(x1-18,y+w/2),(x0,y+w/2)],TE,2)
if kind=='cover':
    d.rectangle([0,0,775*S,H*S],fill=CR)
    y=112
    for t in('暖かい春に咲く桜に、','なぜ冬の寒さが','必要なの?'):text(60,y,t,68,'lm');y+=102
    y+=14
    for t in('花の芽を起こす','「寒さの目覚まし」'):text(60 if t[0]!='「' else 34,y,t,58,'lm');y+=88
    if not base:
        rect(805,40,1225,630,28,LT,6)
        d.rounded_rectangle([808*S,335*S,1222*S,627*S],25*S,fill=TE);d.rectangle([808*S,335*S,1222*S,370*S],fill=TE);rect(805,40,1225,630,28,None,6)
        line([(808,335),(1222,335)],6)
        twig([(1219,280),(1120,262),(1010,240)],14);bud(1080,252,100,100);clock(925,205,62)
        twig([(1219,585),(1120,567),(1010,545)],14);flower(1015,480,112)
elif kind=='01':
    text(600,62,'桜の花の芽の一年',54)
    P=[('夏','花の芽が','できる',CR),('秋から冬','眠る','(休眠)',CR),('冬','寒さで','目覚める',LT),('春','暖かさで','育って咲く',CR)]
    for i,(a,b,c,col) in enumerate(P):
        x=38+292*i;m=x+124
        text(m,150,a,40);rect(x,185,x+248,640,20,col);text(m,680,b,36);text(m,726,c,36)
        if i<3:arrow(x+252,x+288,412)
        # 枝の形と、2つの芽の場所は、4コマとも同じ
        twig([(m-16,634),(m-8,500),(m,370),(m-6,270 if i else 272)],11)
        A,B=(m-9,385,128),(m+2,515,52)
        if i==0:
            for q,g in((( m-4,300),50),((m-5,275),80),((m-3,340),160),((m-10,560),165)):leaf(*q,g,84)
            leaf(m-9,392,176,92);leaf(m+3,522,8,92)
            bud(*A,30);bud(*B,30)
        elif i<3:bud(*A,52);bud(*B,52)
        else:bunch(*A,35,True);bunch(*B,35,True)
        if i==2:
            ring(x+184,282,54);clock(x+184,284,30);text(x+184,360,'たとえ',26)
    text(600,820,'目覚めても、外から見ただけでは分からない',38)
elif kind=='02':
    text(600,58,'冬の寒さで、春の咲き方が変わる',50);text(600,116,'冬が暖かい地方のソメイヨシノ',34)
    # 枝の形も、芽の場所(6か所)も、左右で同じ。ちがうのは状態だけ
    SPOT=[(84,326,108),(150,310,-88),(240,140,100),(296,262,-75),(356,240,100),(412,219,-5)]
    STATE=(['花']*6,['かたい','花','ふくらみ','かたい','花','ふくらみ'])
    for x,t,st in((40,'寒さが足りた冬のあと',STATE[0]),(620,'暖かすぎた冬のあと',STATE[1])):
        text(x+270,172,t,38);rect(x,202,x+540,650,24,CR)
        y=216
        twig([(x+190,y+296),(x+222,y+215),(x+240,y+142)],9)
        twig([(x+10,y+346),(x+120,y+318),(x+300,y+262),(x+410,y+220)],14)
        for (a,b,g),s in zip(SPOT,st):
            {'花':bunch,'ふくらみ':swell,'かたい':bud}[s](x+a,y+b,g,*((33,) if s=='花' else ()))
        print(t,{k:st.count(k) for k in('花','ふくらみ','かたい')},'合計',len(st))
    text(310,692,'そろって咲く',40);text(890,692,'おくれる',40);text(890,742,'ばらばらに咲く',40)
    text(600,832,'寒い地方では、暖冬でも寒さが足りることが多い',32)
elif kind=='03':
    d.rectangle([0,0,735*S,H*S],fill=CR)
    text(380,70,'桜の観察ノート',50)
    rect(30,130,730,850,18,DT);rect(44,142,716,838,10,CR,3);line([(380,144),(380,836)],4)
    for i,t in enumerate(('丸い芽','細い芽','ふくらんだ芽','5〜6輪さいた')):
        x,y=(212,548)[i%2],142+348*(i//2)
        if i<3:twig([(x-70,y+165),(x+70,y+145)],9)
        if i==0:bud(x,y+148,90,78)
        elif i==1:
            poly(turn(shape(86,17,13),x,y+148,90),TE,3);line(turn(bez((20,9),(40,7),(50,2),(56,-6)),x,y+148,90),2.4)
        elif i==2:swell(x,y+148,90,104)
        else:
            twig([(x-120,y+150),(x,y+128),(x+120,y+92)],9)
            for a,b,e,f in((-92,92,-60,139),(-42,148,-40,135),(0,66,0,128),(62,144,50,114),(98,46,90,101)):line([(x+e,y+f),(x+a,y+b)],3.5,SH);flower(x+a,y+b,34)
        text(x,y+212,t,36)
        for k,u in enumerate(('日づけ','気温')):
            text(x-140,y+264+46*k,u,28,'lm');rect(x-46,y+246+46*k,x+140,y+284+46*k,4,CR,2)
im.resize((W,H),Image.LANCZOS).save(dst);print(dst,Image.open(dst).size)
```

---

## 生成後のチェックリスト

- [ ] **元の画像を残してから、サイズを合わせる。**カバーは 1280×670、イラストは 1200×900。縦横同じ倍率で拡大・縮小し、比のずれは中央を基準に切り落とす。引数は「元の画像・保存先・幅・高さ」。イラストでは最後を `1200 900` にする。切り落としが1割を超えるときは再生成する。

```bash
/usr/bin/python3 - covers/sakura-fuyu.png covers/sakura-fuyu.png 1280 670 <<'EOS'
import sys
from PIL import Image
src,dst,TW,TH=sys.argv[1],sys.argv[2],int(sys.argv[3]),int(sys.argv[4])
im=Image.open(src).convert('RGB');w,h=im.size
r=TW/TH
if abs(w/h-r)>0.001:
    if w/h>r:nw=round(h*r);im=im.crop(((w-nw)//2,0,(w-nw)//2+nw,h))
    else:nh=round(w/r);im=im.crop((0,(h-nh)//2,w,(h-nh)//2+nh))
    print('比を合わせるため切り落とし: %dx%d -> %dx%d'%(w,h,*im.size))
if im.size!=(TW,TH):print('倍率 %.3f'%(TW/im.size[0]));im=im.resize((TW,TH),Image.LANCZOS)
im.save(dst);print(dst,Image.open(dst).size)
EOS
```

- [ ] **サイズと色の確認**: ピンクは 0.3%、ほかの色は 1% を超えたら、目で確かめる。うすいピンクも拾うようにしてあるが、最後は必ず目で見る

```bash
/usr/bin/python3 - covers/sakura-fuyu.png illustrations/sakura-fuyu-0{1,2,3}.png <<'EOS'
import os,sys
from PIL import Image
R={'ピンク':lambda r,g,b:r>180 and r-g>18 and b>g-6,
   '緑':lambda r,g,b:g>r+25 and g>b+15,'青':lambda r,g,b:b>g+8 and b>r+30,
   '白':lambda r,g,b:min(r,g,b)>240,'黄':lambda r,g,b:r>180 and g>150 and b<0.6*g,
   '黒':lambda r,g,b:max(r,g,b)<45}
for f in sys.argv[1:]:
    if not os.path.exists(f):print(f,'まだ無い');continue
    im=Image.open(f).convert('RGB');size=im.size;im.thumbnail((400,400))
    b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)]
    v={k:100*sum(c(*p) for p in px)/len(px) for k,c in R.items()}
    ng=[k for k in v if v[k]>(0.3 if k=='ピンク' else 1)]
    print(f,size,' '.join('%s%.2f%%'%x for x in v.items()),'要確認: '+'・'.join(ng) if ng else '合格の目安')
EOS
```

- [ ] 文字が黒に近いときは、ダークブラウン `#483628` に寄せる
- [ ] イラストの題のまわりのかぎかっこ、英語、色コード、余計な数字が描かれていたら、背景色で塗りつぶす
- [ ] 4枚を並べて、花の色と形(クリーム色・5枚・切れこみ)、芽の色がそろっているか見る

## 📎マーカーとの対応

本文のマーカーのファイル名は、下の保存先と一致している(コードで確認済み)。実画像への差し替えは `note-formatter` が行う。

- `illustrations/sakura-fuyu-01.png` … 46行目
- `illustrations/sakura-fuyu-02.png` … 78行目
- `illustrations/sakura-fuyu-03.png` … 104行目
- `covers/sakura-fuyu.png` … カバー(本文にマーカーは無い)
