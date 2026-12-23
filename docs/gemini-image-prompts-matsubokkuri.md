# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-23)の `articles/matsubokkuri.md` の行番号。整形後は `articles/matsubokkuri.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(`-01`、開いた姿と閉じた姿の比較、14行目)→ イラスト2(`-02`、うろこ1枚の断面、50行目)→ イラスト3(`-03`、びんに入れる2コマ、104行目)。ファイル名の番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「松ぼっくりは、なぜ雨の日に閉じるの?」(`articles/matsubokkuri.md`)用イラスト一式
**確定タイトル**: 「松ぼっくりは、なぜ雨の日に閉じるの? びんの口より大きく開く松ぼっくりを、中に入れる方法も」(45字、空白を除くと44字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・温泉・ポインセチア・冬の野菜・霜柱・鳥肌 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**数(比率・大きさ・角度・余白・個数など)はすべて英単語で書き**、アラビア数字は色コードの中にしか出てこないようにしている。
  **この記事の画像には、カバー・イラスト3枚とも数字を1つも描かない**(確定タイトルにも数字は無い)。ラテン文字も1つも許可していない。
- **カバーのタイトルの改行と文字の大きさを、コードで検討した**(IPAゴシックで 1280×670 に仮に組んで測定。仮組みは scratchpad のみ)。条件: 左の文字エリア=画像幅の58%から左余白5%と右の間を引いた662px、上下余白8%、行の送り=文字の大きさの1.3倍。
  - **採用: 5行**「松ぼっくりは、/なぜ雨の日に閉じるの?/びんの口より大きく開く/松ぼっくりを、/中に入れる方法も」。いちばん長い行は2・3行目の11字で、**文字の大きさは約60px**(横幅で決まる。右端は x=724 で、パネル〈x=793〜〉に接しない)。
  - 不採用: 4行(4行目が15字になり約44px)、6行(3行目の11字が残り60pxで変わらない)、7行(約64pxに上がるが、行が高さいっぱいになり、「びんの口より/大きく開く」と語のまとまりも切れる)。
- **この記事は「うろこは2つの層でできていて、外側の層が内側の層よりよくのび縮みするので、ぬれると内側へ曲がり、乾くと外へそり返る」が主役で、向きの正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。
  1. **うろこの「外側/内側」の取り違え(イラスト2)。**外側=閉じたときに外から見える面、内側=タネがのる側で、松ぼっくりのまん中を向く面(本文38〜40行目)。
     図では左に「まん中」の棒を立て、**内側の層(せんい・ディープティール)は棒と上の側、外側の層(テラコッタ)はその反対の下・右の側**と、2コマとも固定した。
  2. **曲がる向きの逆転(イラスト2)。**ぬれる=**まん中のほうへ**曲がって先が上を向く(本文46行目)。乾く=**まん中から離れるほうへ**そり返って先が横を向く(本文48行目)。
     ぬれたときに外へ反る絵は、本文と正反対なので不採用。
  3. **水を片面にしか描かない(イラスト2)。**紙のたとえ(片面だけぬらす)に引っぱられやすいが、本文52行目は「松ぼっくりは外側も内側もしめります」。
     ぬれるコマの水のしずくは、**内側に3つ・外側に3つ**と同じ数にした。
  4. **松ぼっくりの形がくずれる(カバー・イラスト1・3)。**ヤシの実・ブロッコリー・パイナップル・アーティチョーク・花・もみの木(クリスマスツリー)の形にしないと、共通スタイルで名指しで禁止した。
  5. **びんの口と松ぼっくりの大きさの関係(カバー・イラスト3)。**閉じた松ぼっくりの幅は**口より細い**(口の約4分の3)、開いた松ぼっくりの幅は**口より太い**(口の約1.5倍)、
     開いた幅はびんの胴より細い(本文90行目「開くと口を通らず、閉じると通る大きさを選びます」)。
  6. **びんに水を入れてしまう(カバー・イラスト3)。**水の中で開いた松ぼっくりは、本文と正反対になる。びん・容器の中に水を描かないと明記し、びんの中はクリーム(淡ティールで塗らない)にした。
  7. **余計なものを描き足す(全画像)。**水しぶき・水たまり・人の顔・手・リス・クリスマスの飾りを禁止した(松ぼっくりは、かわいい顔やクリスマス飾りと一緒に描かれやすい)。
  8. **色ずれ・文字色(全画像)。**過去の生成では、指定の色が薄いまだらになったり、文字がほぼ黒で描かれたりした。ぼかし・質感を禁止し、下のチェックリストで色を測る。
  9. **「2つの状態の差」が小さくなる(イラスト2)。**鳥肌の記事では、左右で変えるはずの毛の角度がほとんど同じに生成された。今回は「ぬれると=縦に長い曲がり」「乾くと=横に長い曲がり」と、
     **ひと目で分かる差**にすると明記し、測定コマンドで確かめる。
- **📎マーカーから変えた・足した点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **イラスト1**: マーカーの「晴れた日」は、本文6行目「晴れて乾くと」に合わせて見出しを「晴れて乾いた日」にした。天気の目印に、左は太陽(テラコッタ。黄色は使わない)、右は雲と雨のしずくを足した。
    題は「同じ松ぼっくりでも、形がかわる」。木の枝・マツの葉は描かない(落ちた松ぼっくりの話のため。本文8行目)。
  - **イラスト2**: 左に松ぼっくりの「まん中」(棒)を足した(内側・外側の基準が無いと、向きが読めないため)。2つの層は、外側=テラコッタ、内側=ディープティール+クリームの細い線2本(せんい)で色分けした。
    **「あまりのびない」と書き、「のびない」「変わらない」とは書かない**(本文44行目「あまりのびません」、74行目「「片方は変わらない板」と言い切れるほど、単純ではない」)。
    **「かんたんにした図です」を足した**(本文68行目「「2つの層」という説明は、仕組みをつかむための、かんたんな形です」)。
    曲がる向きの矢印・のびる矢印は描かない(生成AIが向きを逆にしやすく、形と言葉で向きが分かるため)。タネ・翼は描かない(内側は「まん中」の棒で示す)。
  - **イラスト3**: 手や人は描かず、「口から入れる」は下向きの矢印で表す。「口から出せない」は、びんの口の両はしから下へのびる点線より、開いた松ぼっくりがはみ出すことで示す。
    コマの下の説明は、本文92〜94行目の手順にそって「水につけて閉じたら、/水気をふいて、そっと入れる」「乾いて開くと、/口から出せなくなる」。
    2コマのあいだに「ふたをせずに/風通しのよい/場所で乾かす」(本文94行目)、いちばん下に**「電子レンジや火は使わないでね」**(本文102行目。図だけ見た子が急いで乾かさないように。電子レンジや火の絵は描かない)を足した。
    「1時間ほど」「2〜3日ほど」(本文96行目)は、大きさや天気で変わる(本文98行目)ので、図には書かない。
  - **カバー**: びんの中で開いた松ぼっくりだけを描く。雨・雲・閉じた松ぼっくりは足さない(びんの中に雨が降る絵になりやすいため)。
- **色の扱い(決定事項)**: ブランドの4色パレットだけを使う。**黄色(ポインセチアだけの例外)と、パレット外の緑(ストループだけの例外)は使わない。**
  - **松ぼっくり = うろこは陰影色 `#bf673c`+ダークブラウンの線、うろこの外の端の小さなひし形はテラコッタ `#e08454`、下の短い柄はダークブラウン**(カバー・イラスト1・3で同じ)。
  - **イラスト2のうろこの断面**: 外側の層=テラコッタ、内側の層=ディープティール+クリームの細い線2本、まん中の棒=陰影色。どれもダークブラウンのふち。
  - **水のしずく・雲 = 淡ティール `#92b5ab`+ダークブラウンの線**。太陽 = テラコッタ+ダークブラウンの線。
  - **びん = 中はクリーム、ダークブラウンの太い線、淡ティールの細い反射の線**(透明の目印。水ではない)。ふたは描かない。
  - **カバーのパネル = 淡ティール**(中のびんはクリーム)。背景=クリーム、線・文字=ダークブラウン。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(顔・手・指・全身も)。松ぼっくり・太陽・雲・しずく・びんに顔を描かない。動物(リス・鳥・虫)も描かない。
- **危ないことをすすめる絵にしない。**びんに松ぼっくりを押しこむ絵・割れたびん・ひび、電子レンジ・オーブン・火・ドライヤー・ストーブは描かない。閉じた松ぼっくりは、口に**すき間を残して**通る大きさにする(本文100行目「きつくて入らないときは、むりに押しこまないで」)。
- **本文にない数値・固有名詞・専門語を描き込まない。**数字は1つも描かない。
  「種鱗(しゅりん)」「翼(よく)」「アカマツ」「クロマツ」「フライブルク大学」「北海道大学」「国立公園」「特別保護地区」、年(1997・2012・2022・2025)、「1時間」「2〜3日」は**画像には入れない**(画像では「うろこ」とよぶ。本文20行目)。
- 紙の実験(本文28〜32行目)、スポンジ・細胞(本文58〜62行目)、タネが飛ぶ様子(本文80〜82行目)、建物への応用(本文114行目)は描かない(📎マーカーの範囲外)。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png`(500×500)をそのまま流用。作り直さない |
| 記事カバー(`covers/matsubokkuri.png`、1280×670) | ✅ 生成済み(2026-12-23)。画像編集なし(JPEG を PNG に変換、生成画像が1280×670)。タイトルは5行版で確定タイトルと一字一句一致(「?」は全角に見える)。右は淡ティールのパネルに、口より大きく開いた松ぼっくりが入ったびん |
| 解説イラスト1(`illustrations/matsubokkuri-01.png`、同じ松ぼっくりの、晴れて乾いた日の開いた姿と、雨の日の閉じた姿) | ✅ 生成済み(2026-12-23)。画像編集なし。1152×864を1200×900に拡大。左「晴れて乾いた日」(大きく開く)、右「雨の日」(ぴったり閉じる) |
| 解説イラスト2(`illustrations/matsubokkuri-02.png`、うろこ1枚の断面。ぬれると内側へ曲がり、乾くと外へそり返る) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集: ほぼ黒の文字をダークブラウンに寄せた(black 1.61% → 0%)。ぬれると内側へ曲がり、乾くと外へそり返る向きは本文と一致。凡例「外側の層:水を吸うとよくのびる/内側の層:せんいがあって、あまりのびない」 |
| 解説イラスト3(`illustrations/matsubokkuri-03.png`、閉じた松ぼっくりをびんに入れる → 乾いて開き、出せなくなる2コマ) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集: 題のかぎかっこを消した。右のびんを左と同じびんに置きかえ、開いた松ぼっくりを幅164px・高さ168px にした(口の外側の幅は約120px、閉じた姿は幅約87px・高さ約146px)。口の両はしからの点線も引き直した。松ぼっくりの左下に残っていた小さい影も消した。閉じた松ぼっくりを入れ、開くと口から出せなくなる2コマ。「電子レンジや火は使わないでね」 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, mustard, green, olive, tan, beige, white, gray, black, light blue, sky blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, wood grain textures, glass glare or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The things in this picture are drawn in fixed ways. Whenever a whole pine cone appears, it is a cone of a Japanese pine tree: a hard, woody cone made of many thick, stiff woody scales arranged all around one central core, with one very short stubby dark brown stalk at its bottom end and its tip at the top. The scales are flat shadow tone (#bf673c) with dark brown outlines, and the outer end of each scale has one small terracotta orange diamond-shaped knob. An open pine cone is wide and round: every scale sticks out sideways, away from the central core, with a thick blunt outer end and clear gaps between neighbouring scales, so that its outline is bumpy with many scale ends; it is widest a little below the middle and rounded at the top, not a pointed triangle. A closed pine cone is slim, like a long egg: every scale is pressed tightly against the cone with its outer end pointing up toward the tip, no scale sticks out, there are no gaps, and the diamond knobs form a neat net pattern on its smooth outline. An open cone and a closed cone in the same picture are the very same cone: the same height, the same colors, the same stalk, standing the same way up with the stalk at the bottom. A pine cone is never drawn like broccoli, cauliflower, a pineapple, an artichoke, a flower or a rose, a palm fruit, a coconut, an acorn, hops, a fir tree or Christmas tree, a long thin spruce cone, or a ball covered with dots. It has no leaf crown, no pine needles, no leaves, no branch and no seeds. Water drops, only where this prompt asks for them, are small simple teardrop shapes in flat light teal (#92b5ab) with a dark brown outline; never draw splashes, ripples, puddles, streams of water, or water inside any container. Never give a pine cone, a scale, the Sun, a cloud, a water drop, a bottle or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, feet, faces or human bodies anywhere, and do not draw squirrels, birds, insects or any other animals. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no broken glass, no cracks, no fire, no flames, no microwave oven, no oven, no stove, no heater and no hair dryer. Do not draw Christmas decorations, ribbons, holly, snow, trees, forests, buildings, fences, signs, tables, windows, bowls, cups, buckets, taps, towels, rulers, measuring scales, clocks, calendars, thermometers, magnifying glasses, maps, flags, logos, or anything else that this prompt does not ask for.
```

---

## 1. 記事カバー(`covers/matsubokkuri.png`, 1280×670)

本文のフック(びんの口より大きく開く松ぼっくりが、びんの中に入っている。本文10行目・88行目「口より大きな松ぼっくりが、びんの中に入っているのです」)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。**左側にタイトル(5行)、右側に淡ティールのパネルと、開いた松ぼっくりが入った透明なびん**の左右レイアウトにする。

**注意**:
- 開いた松ぼっくりの幅は、**びんの口より明らかに太く**(約1.5倍)、びんの胴より細い。
- びんに**水を入れない**。ふたをしない。びんの中はクリーム。
- 雨・雲・しずく・人物・手は描かない。タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right thirty-five percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, draw one large clear empty bottle standing upright, seen from the front. The bottle has a wide round body, sloping shoulders and a short neck with an open mouth at the top. It is filled with flat cream so that it reads as see-through, with a thick dark brown outline, two short thin light teal lines around the neck and one long thin light teal reflection line down the left side of the body. The mouth is open: there is no cap and no lid anywhere. The mouth is narrow compared with the body: the width of the mouth is about one third of the panel's width, and the body is a little more than twice as wide as the mouth. There is no water and no liquid in the bottle, and no water line.

Inside the bottle, standing on its stalk at the bottom, draw one large fully open pine cone. The open pine cone is clearly much wider than the mouth of the bottle, about one and a half times as wide as the mouth, so that anyone can see it could never pass through the mouth. It is still narrower than the body of the bottle, so it fits completely inside without touching the sides, and it is about as tall as it is wide. Do not draw anything else in the panel: no second pine cone, no rain, no water drops, no cloud, no arrows, no dashed lines and no labels.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
松ぼっくりは、
なぜ雨の日に閉じるの?
びんの口より大きく開く
松ぼっくりを、
中に入れる方法も
The full title is 「松ぼっくりは、なぜ雨の日に閉じるの? びんの口より大きく開く松ぼっくりを、中に入れる方法も」 and every character must match it exactly, with no characters added, removed or changed. The word 松ぼっくり appears twice, and each time it is the kanji 松 followed by ぼっくり with the voiced mark on ぼ and a small っ. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest lines, the second and third lines with eleven characters each, fit within the left area without touching the panel; all five lines use the same font size, and the text should be as large as this allows. Leave a clear empty margin above the first line equal to at least eight percent of the image height, a margin of at least five percent of the image width at the left edge, and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the bottle and the pine cone must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, mustard, green, olive, tan, beige, white, gray, black, light blue, sky blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, wood grain textures, glass glare or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The things in this picture are drawn in fixed ways. Whenever a whole pine cone appears, it is a cone of a Japanese pine tree: a hard, woody cone made of many thick, stiff woody scales arranged all around one central core, with one very short stubby dark brown stalk at its bottom end and its tip at the top. The scales are flat shadow tone (#bf673c) with dark brown outlines, and the outer end of each scale has one small terracotta orange diamond-shaped knob. An open pine cone is wide and round: every scale sticks out sideways, away from the central core, with a thick blunt outer end and clear gaps between neighbouring scales, so that its outline is bumpy with many scale ends; it is widest a little below the middle and rounded at the top, not a pointed triangle. A closed pine cone is slim, like a long egg: every scale is pressed tightly against the cone with its outer end pointing up toward the tip, no scale sticks out, there are no gaps, and the diamond knobs form a neat net pattern on its smooth outline. An open cone and a closed cone in the same picture are the very same cone: the same height, the same colors, the same stalk, standing the same way up with the stalk at the bottom. A pine cone is never drawn like broccoli, cauliflower, a pineapple, an artichoke, a flower or a rose, a palm fruit, a coconut, an acorn, hops, a fir tree or Christmas tree, a long thin spruce cone, or a ball covered with dots. It has no leaf crown, no pine needles, no leaves, no branch and no seeds. Water drops, only where this prompt asks for them, are small simple teardrop shapes in flat light teal (#92b5ab) with a dark brown outline; never draw splashes, ripples, puddles, streams of water, or water inside any container. Never give a pine cone, a scale, the Sun, a cloud, a water drop, a bottle or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, feet, faces or human bodies anywhere, and do not draw squirrels, birds, insects or any other animals. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no broken glass, no cracks, no fire, no flames, no microwave oven, no oven, no stove, no heater and no hair dryer. Do not draw Christmas decorations, ribbons, holly, snow, trees, forests, buildings, fences, signs, tables, windows, bowls, cups, buckets, taps, towels, rulers, measuring scales, clocks, calendars, thermometers, magnifying glasses, maps, flags, logos, or anything else that this prompt does not ask for. In this image, there is exactly one bottle and exactly one pine cone, the pine cone is open and inside the bottle, and there are no water drops, no Sun, no cloud and no arrows anywhere.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image, and no label on the bottle.
```

**生成後の確認ポイント**:
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。「松」が「枝」「柗」「私」に、「ぼ」が「ほ」「ぽ」に、小さい「っ」が大きい「つ」に、「閉」が「開」「閑」に(**「閉じる」が「開じる」になりやすいので必ず拡大して見る**)、
  「開く」が「閉く」に、「雨」が「雪」に、「法」の字形、「じ」「び」「ぜ」の濁点の欠落に注意。「?」が全角で描かれる程度の差は許容。数字が1つも無いか。
- タイトルが指定の5行で、上端・左端・右のパネルに接していないか。
- **大きさの関係(最重要)**: 松ぼっくりの幅が、びんの口より**明らかに太い**(1.3倍以上が目安)か。口と同じくらい・口より細いと、「出せない」が伝わらないので不採用。胴からはみ出していないか。
- **松ぼっくりの形(最重要)**: 開いた松ぼっくり(かたいうろこが横へ張り出し、すき間がある)に見えるか。ヤシの実・ブロッコリー・パイナップル・花・もみの木の形、葉の冠、マツの葉の描き足しは不採用。
- **びん(最重要)**: 中に**水が無い**か(水面の線・淡ティールの塗り・しずくがあれば不採用)。ふたが無いか。びんがふさがっていないか(口が開いた形か)。
- 人物・顔(松ぼっくりの顔を含む)・手・リス・雪・リボン・クリスマスの飾りが無いか。びんにラベルや文字が無いか。
- 再生成でも直らない場合の対処:
  - **タイトルの文字**: Gemini にはタイトル無し・左側を空けた版を生成させ、左側に IPAゴシックで5行を PIL で焼き込む(目安: 文字の大きさ60px、行の送り78px、左端 x=64、5行の中心が y=179・257・335・413・491。この大きさで右端が x=724 になり、パネル〈x=793〜〉に接しないことを仮組みで確認済み)。
  - **大きさの関係・松ぼっくりの形**: 合格したイラスト1の「開いた松ぼっくり」の部分を切り出し、**縦横同じ倍率**で拡大・縮小して、びんの中へ PIL で貼る(びんは角丸の多角形と線で描き直せる。仮組みの目安: パネル x=793〜1240 / y=40〜630、びんの口の幅150〈x=941〜1091〉・上の端 y=110、胴の幅330・下の端 y=590、松ぼっくりの幅約240・下の端 y=580)。

---

## 2. 解説イラスト1: 同じ松ぼっくりでも、形がかわる(`illustrations/matsubokkuri-01.png`)

本文該当箇所: 14行目の📎(冒頭の「一緒に見ていきましょう。」の直後)。マーカーの文言:
「同じ松ぼっくりの比較。左は晴れた日で大きく開いた姿、右は雨の日でぴったり閉じた姿」

本文との対応:
- 雨の日の松ぼっくりは、きゅっと閉じて、細長い形になっていることがある(本文4行目)。
- 晴れて乾くと、同じ松ぼっくりが、また大きく開く(本文6行目)。
- 木から落ちた松ぼっくりの話(本文8行目)。→ 枝にはつけず、地面の線の上に立たせる。

**重要**:
- **左=晴れて乾いた日=開いた姿、右=雨の日=閉じた姿**(取り違えは不採用)。
- **同じ松ぼっくり**: 高さ・色・柄・立て方は同じ。ちがうのは、うろこの開き方と、そのための幅だけ。開いた幅は、閉じた幅の約2倍。
- 雨のしずくは**松ぼっくりに重ねない**。水しぶき・水たまりは描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that compares the same pine cone on two different days, side by side: on the left a sunny dry day, when the pine cone is wide open, and on the right a rainy day, when the pine cone is tightly closed. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「同じ松ぼっくりでも、形がかわる」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about two thirds of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「晴れて乾いた日」 in bold. Just above the right frame, centered on it, write 「雨の日」 in bold. Just below the left frame, centered on it, write 「大きく開く」 in bold. Just below the right frame, centered on it, write 「ぴったり閉じる」 in bold. There is no arrow and no line between the two frames.

In both frames, draw one short straight dark brown ground line near the bottom of the frame, at exactly the same height in both frames, and stand one pine cone upright on it, on its short stalk, in the middle of the frame. Both pine cones are the very same cone and have exactly the same height, a little more than half of the frame's height.

The pine cone in the left frame is fully open: all of its scales stick out sideways with clear gaps between them, and it is wide and round, about as wide as it is tall. The pine cone in the right frame is tightly closed: all of its scales are pressed flat against it with their ends pointing up, there are no gaps at all, and it is slim, like a long egg, only about half as wide as it is tall. The open cone is about twice as wide as the closed cone, so the difference is obvious at a glance.

In the upper left corner of the left frame, draw one small simple Sun: a round terracotta orange (#e08454) disk with a dark brown outline and eight short straight terracotta rays, with no face. There is no cloud and there are no water drops in the left frame.

In the upper left corner of the right frame, draw one small simple rain cloud in flat light teal (#92b5ab) with a dark brown outline and no face. Draw about seven small water drops falling, spread out in the upper part and along both sides of the right frame. No drop touches or covers the pine cone, and there are no splashes and no puddle on the ground. There is no Sun in the right frame.

Keep a clear empty margin above the title, below the bottom captions and at the left and right edges, about one twentieth of the image height, so that no text, frame or cone touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, mustard, green, olive, tan, beige, white, gray, black, light blue, sky blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, wood grain textures, glass glare or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The things in this picture are drawn in fixed ways. Whenever a whole pine cone appears, it is a cone of a Japanese pine tree: a hard, woody cone made of many thick, stiff woody scales arranged all around one central core, with one very short stubby dark brown stalk at its bottom end and its tip at the top. The scales are flat shadow tone (#bf673c) with dark brown outlines, and the outer end of each scale has one small terracotta orange diamond-shaped knob. An open pine cone is wide and round: every scale sticks out sideways, away from the central core, with a thick blunt outer end and clear gaps between neighbouring scales, so that its outline is bumpy with many scale ends; it is widest a little below the middle and rounded at the top, not a pointed triangle. A closed pine cone is slim, like a long egg: every scale is pressed tightly against the cone with its outer end pointing up toward the tip, no scale sticks out, there are no gaps, and the diamond knobs form a neat net pattern on its smooth outline. An open cone and a closed cone in the same picture are the very same cone: the same height, the same colors, the same stalk, standing the same way up with the stalk at the bottom. A pine cone is never drawn like broccoli, cauliflower, a pineapple, an artichoke, a flower or a rose, a palm fruit, a coconut, an acorn, hops, a fir tree or Christmas tree, a long thin spruce cone, or a ball covered with dots. It has no leaf crown, no pine needles, no leaves, no branch and no seeds. Water drops, only where this prompt asks for them, are small simple teardrop shapes in flat light teal (#92b5ab) with a dark brown outline; never draw splashes, ripples, puddles, streams of water, or water inside any container. Never give a pine cone, a scale, the Sun, a cloud, a water drop, a bottle or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, feet, faces or human bodies anywhere, and do not draw squirrels, birds, insects or any other animals. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no broken glass, no cracks, no fire, no flames, no microwave oven, no oven, no stove, no heater and no hair dryer. Do not draw Christmas decorations, ribbons, holly, snow, trees, forests, buildings, fences, signs, tables, windows, bowls, cups, buckets, taps, towels, rulers, measuring scales, clocks, calendars, thermometers, magnifying glasses, maps, flags, logos, or anything else that this prompt does not ask for. In this image, there are exactly two pine cones, the open one on the left and the closed one on the right, one Sun only in the left frame, and one cloud and the water drops only in the right frame; there is no bottle and there are no arrows and no leader lines.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「同じ松ぼっくりでも、形がかわる」「晴れて乾いた日」「雨の日」「大きく開く」「ぴったり閉じる」. Do not draw any numbers, units, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**生成後の確認ポイント**:
- **開閉の取り違え(最重要)**: 左(太陽・「晴れて乾いた日」)が開き、右(雨・「雨の日」)が閉じているか。「大きく開く」が左、「ぴったり閉じる」が右か。
- **松ぼっくりの形(最重要)**: 2つとも松ぼっくりに見えるか。開いた姿が**もみの木(三角の段)・花・アーティチョーク・ブロッコリー**に、閉じた姿が**ヤシの実・パイナップル(葉の冠)・どんぐり・点のついた玉**になっていたら不採用。
- **うろこの向き(最重要)**: 開いた姿のうろこは**横へ張り出して**いるか(下へ垂れて閉じた屋根がわらのようになっていないか)。閉じた姿のうろこは先が**上向き**で、すき間が無いか。
- **同じ松ぼっくりに見えるか**: 色・柄・高さがそろっているか。下のチェックリストの「松ぼっくりの幅の測定」で、幅の比1.4以上、高さの比1.2以下を目安にする。
- **水しぶき・顔(最重要)**: 水しぶき・水たまり・松ぼっくりにかぶるしずく、太陽・雲・松ぼっくりの顔、人物・手・リスが描かれていないか。
- 文字(同じ松ぼっくりでも、形がかわる/晴れて乾いた日/雨の日/大きく開く/ぴったり閉じる)が崩れていないか(「乾」が「幹」に、「閉」が「開」に、「晴」が「睛」「清」に、小さい「っ」、「ぼ」「じ」「で」の濁点)。
- 配色: 松ぼっくりが陰影色+テラコッタのひし形(黄色っぽい茶・緑になっていないか)、太陽がテラコッタ(黄色・赤になっていないか)、雲・しずくが淡ティール(空色・青・灰色になっていないか)。
- **再生成でも直らない場合の対処**: 松ぼっくりは PIL で自然に描くのが難しいので、**まず再生成を優先する**。余計なしぶき・顔・飾りはクリームで塗りつぶす。片方の姿だけがよい場合は、よいコマを残して、もう一度生成した絵のよいコマと PIL で入れかえる。
  太陽・雲・しずく・文字だけの崩れは、その部分をクリームで塗りつぶして、円・しずく形・IPAゴシックで描き直す。

---

## 3. 解説イラスト2: うろこは、なぜ曲がるの?(うろこ1枚の断面)(`illustrations/matsubokkuri-02.png`)

本文該当箇所: 50行目の📎(「外側と内側で、のび方がちがう」節の、「乾くと、のびていた外側の層が縮みます。すると、うろこは外へそり返って、松ぼっくりが開くのです。」の直後)。マーカーの文言:
「うろこ1枚の断面。外側の層と内側の層を色分けし、ぬれると内側へ曲がり、乾くと外へ反る様子を並べる」

本文との対応:
- うろこが外へそり返ると松ぼっくりは開き、内側へ曲がると閉じる(本文22行目)。
- 閉じたときに外から見える面が外側、内側はタネがのる側(本文38〜40行目)。
- 外側の層は水を吸うとよくのびる。内側の層には繊維が通っていて、水を吸ってもあまりのびない(本文42〜44行目)。
- 雨の日は外側だけがぐっとのび、うろこは内側へ曲がる(本文46行目)。乾くと外側の層が縮み、外へそり返る(本文48行目)。
- 松ぼっくりは外側も内側もしめる。曲がるのは、2つの層の「のびる量」がちがうから(本文52〜54行目)。
- 「2つの層」はかんたんな形で、本物にはほかの組織もある(本文68行目)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **層の位置(最重要)**: **内側の層(ディープティール・せんいの線)は、まん中の棒の側・上の側**。**外側の層(テラコッタ)は、その反対の下・右の側**。2コマとも同じで、入れかわらない。
- **曲がる向き(最重要)**: 左「ぬれると」= まん中のほうへ曲がり、**先がまっすぐ上**を向く(縦に長い形)。右「乾くと」= まん中から離れるほうへそり返り、**先が右の横**を向く(横に長い形)。
- **水のしずく(最重要)**: 左のコマだけ。**内側に3つ、外側に3つ**。片面だけにしない。右のコマには水が無い。
- 2コマのうろこは、付け根の位置・太さ・長さがほぼ同じ。層の厚さは半分ずつ。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows one single scale of a pine cone, cut lengthwise and seen from the side, in two states side by side: on the left when it is wet, and on the right when it is dry. The scale is made of two layers lying side by side along its whole length. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「うろこは、なぜ曲がるの?」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about three fifths of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「ぬれると」 in bold. Just above the right frame, centered on it, write 「乾くと」 in bold. There is no arrow and no line between the two frames.

In both frames, near the left side of the frame, draw one thick upright bar with rounded ends in flat shadow tone (#bf673c) with a dark brown outline, about four fifths as tall as the frame's inside: this is the central core of the pine cone. Just above each bar, inside the frame, write 「まん中」 in small bold text.

In both frames, exactly one scale grows out of the right side of the bar, low down, at the same place in both frames. At its start it goes up and to the right, at about fifty degrees from the horizontal. The scale is one long, smoothly curved band of even thickness, with the same length and the same thickness in both frames, clearly thick enough to see its two layers, which share the thickness half and half. The first layer is the inner layer: it is flat deep teal (#3a6960) with two thin cream lines running all along it, which are the fibers, and it is always on the side of the scale that faces the central bar and faces up. The second layer is the outer layer: it is flat terracotta orange (#e08454) with no lines, and it is always on the opposite side of the scale, away from the bar, facing right and down. Both layers have dark brown outlines, lie tightly together with no gap, and never swap sides, never cross and never twist.

In the left frame, the wet scale curves toward the central bar: starting up and to the right, it bends more and more upward, so that at its free end it points straight up, running up beside the bar without touching it there. The whole wet scale looks tall and narrow. The terracotta orange layer is on the longer side of this curve, on the right, and the deep teal layer is on the shorter side of the curve, on the left next to the bar.

In the right frame, the dry scale bends away from the central bar: starting up and to the right, it bends more and more to the right, so that at its free end it points flat to the right. The whole dry scale looks wide and low. The deep teal layer is on top, on the longer side of this curve, and the terracotta orange layer is underneath, on the shorter side of the curve.

The difference between the two shapes must be obvious at a glance: the wet scale points up, and the dry scale points to the side.

In the left frame only, draw exactly six small water drops around the wet scale: exactly three of them in the space between the central bar and the deep teal layer, and exactly three of them in the open space to the right of the terracotta orange layer. Both sides of the scale are equally wet. The drops do not cover the scale, the bar or any text. There are no water drops at all in the right frame.

In both frames, write 「内側」 in bold near the deep teal layer, with one thin straight dark brown leader line that ends on the deep teal layer, and write 「外側」 in bold near the terracotta orange layer, with one thin straight dark brown leader line that ends on the terracotta orange layer. Leader lines do not cross each other. Near the bottom of the left frame, inside it, centered, write 「内側へ曲がって、閉じる」 in bold. Near the bottom of the right frame, inside it, centered, write 「外へそり返って、開く」 in bold.

Below the two frames, draw a simple key on two rows, centered in the image. On the first row, a small square filled with terracotta orange with a dark brown outline, followed by 「外側の層:水を吸うとよくのびる」. On the second row, a small square filled with deep teal with a dark brown outline, followed by 「内側の層:せんいがあって、あまりのびない」. Below the key, centered, write 「かんたんにした図です」 in small text.

Keep a clear empty margin above the title, below the last line and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, mustard, green, olive, tan, beige, white, gray, black, light blue, sky blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, wood grain textures, glass glare or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The things in this picture are drawn in fixed ways. Whenever a whole pine cone appears, it is a cone of a Japanese pine tree: a hard, woody cone made of many thick, stiff woody scales arranged all around one central core, with one very short stubby dark brown stalk at its bottom end and its tip at the top. The scales are flat shadow tone (#bf673c) with dark brown outlines, and the outer end of each scale has one small terracotta orange diamond-shaped knob. An open pine cone is wide and round: every scale sticks out sideways, away from the central core, with a thick blunt outer end and clear gaps between neighbouring scales, so that its outline is bumpy with many scale ends; it is widest a little below the middle and rounded at the top, not a pointed triangle. A closed pine cone is slim, like a long egg: every scale is pressed tightly against the cone with its outer end pointing up toward the tip, no scale sticks out, there are no gaps, and the diamond knobs form a neat net pattern on its smooth outline. An open cone and a closed cone in the same picture are the very same cone: the same height, the same colors, the same stalk, standing the same way up with the stalk at the bottom. A pine cone is never drawn like broccoli, cauliflower, a pineapple, an artichoke, a flower or a rose, a palm fruit, a coconut, an acorn, hops, a fir tree or Christmas tree, a long thin spruce cone, or a ball covered with dots. It has no leaf crown, no pine needles, no leaves, no branch and no seeds. Water drops, only where this prompt asks for them, are small simple teardrop shapes in flat light teal (#92b5ab) with a dark brown outline; never draw splashes, ripples, puddles, streams of water, or water inside any container. Never give a pine cone, a scale, the Sun, a cloud, a water drop, a bottle or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, feet, faces or human bodies anywhere, and do not draw squirrels, birds, insects or any other animals. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no broken glass, no cracks, no fire, no flames, no microwave oven, no oven, no stove, no heater and no hair dryer. Do not draw Christmas decorations, ribbons, holly, snow, trees, forests, buildings, fences, signs, tables, windows, bowls, cups, buckets, taps, towels, rulers, measuring scales, clocks, calendars, thermometers, magnifying glasses, maps, flags, logos, or anything else that this prompt does not ask for. In this image, there is no whole pine cone, no bottle, no Sun, no cloud, no paper, no seed, no wing and no arrows of any kind; the only deep teal is the inner layer of the two scales and the one small square in the key; the only terracotta orange is the outer layer of the two scales and the other small square in the key; and the water drops are only in the left frame.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences: 「まん中」「内側」「外側」 written exactly twice each, once in each frame, and 「うろこは、なぜ曲がるの?」「ぬれると」「乾くと」「内側へ曲がって、閉じる」「外へそり返って、開く」「外側の層:水を吸うとよくのびる」「内側の層:せんいがあって、あまりのびない」「かんたんにした図です」 written exactly once each. The colons and the question mark may be drawn either narrow or full width. Do not draw any numbers, units, other text, letters, English words, the word 種鱗, symbols used as text or color codes anywhere in the image. The leader lines, the frames and the small squares are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **外側・内側の取り違え(最重要)**: 2コマとも、ディープティール(せんいの線)の層が**まん中の棒の側・上**、テラコッタの層が**反対の下・右**にあるか。どちらか1コマでも入れかわっていたら不採用。「内側」の線がティール、「外側」の線がテラコッタを指しているか。凡例の四角の色と言葉の組み合わせが合っているか。
- **曲がる向きの逆転(最重要)**: 「ぬれると」のうろこが**棒のほうへ曲がって先が上**、「乾くと」が**棒から離れて先が横**か。逆・左右のコマの取り違え・2コマがほぼ同じ形、は不採用。
  下のチェックリストの「うろこの層の測定」が、2コマとも「合格の目安」になるか。
- **水(最重要)**: 左のコマの、棒とうろこのあいだ(内側)と、うろこの右(外側)の**両方**にしずくがあるか。片面だけは不採用(数が3つずつでなくても、両側にほぼ同じだけあればよい。違う場合は PIL で足すか消す)。右のコマに水が無いか。水しぶき・水たまりが無いか。
- 矢印・タネ・翼・紙・松ぼっくり全体の絵が描き足されていないか。顔が無いか。
- 文字(上の列挙)が崩れていないか(「側」が「則」「測」に、「曲」が「由」「典」に、「層」が「曽」「僧」に、「乾」が「幹」に、「閉」が「開」に、「吸」が「級」に、「図」が「回」「区」に、「そり返って」の「返」、「ぬ」が「め」に)。
- **再生成でも直らない場合の対処**: 層の位置・曲がる向き・水のどれかが崩れたら、**図全体を下の PIL スクリプトで作図し直す**(この図は四角・弧・しずく・文字だけなので、正確に描ける。このスクリプトで描いた図は、下の測定コマンドで2コマとも「合格の目安」になり、層を入れかえた図は「要確認」になることを確認済み)。
  実行: `/usr/bin/python3 fix02.py illustrations/matsubokkuri-02.png`(下の内容を `fix02.py` としてリポジトリの外に保存する)。文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

```python
import math, sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipag.ttf'
CR,TE,SH,DT,LT,BR='#fbf3e4','#e08454','#bf673c','#3a6960','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
im=Image.new('RGB',(1200*S,900*S),CR);d=ImageDraw.Draw(im)
P=lambda pts:[(x*S,y*S) for x,y in pts]
def text(x,y,t,size,anchor='mm'):
    d.text((x*S,y*S),t,font=ImageFont.truetype(F,size*S),fill=BR,anchor=anchor,stroke_width=S,stroke_fill=BR)
def rect(box,r=0,**kw):
    if 'width' in kw: kw['width']*=S
    d.rounded_rectangle([v*S for v in box],r*S,**kw)
def line(pts,w,col=BR):d.line(P(pts),fill=col,width=w*S,joint='curve')
def arc(x0,y0,a0,a1,length=340,n=120):
    """付け根から長さ length の弧。向きは水平からの角度で a0 度から a1 度へ変わる"""
    pts,angs=[(x0,y0)],[math.radians(a0)]
    for i in range(1,n+1):
        a=math.radians(a0+(a1-a0)*i/n);x,y=pts[-1]
        pts.append((x+length/n*math.cos(a),y-length/n*math.sin(a)));angs.append(a)
    return pts,angs
def offset(pts,angs,o):  # o が正なら内側(左上)、負なら外側(右下)
    return [(x-o*math.sin(a),y-o*math.cos(a)) for (x,y),a in zip(pts,angs)]
def drop(x,y,r=10):
    for rr,col in ((r,BR),(r-3,LT)):
        d.polygon(P([(x,y-rr*2.1),(x-rr*0.9,y-rr*0.4),(x+rr*0.9,y-rr*0.4)]),fill=col)
        d.ellipse([(x-rr)*S,(y-rr)*S,(x+rr)*S,(y+rr)*S],fill=col)

text(600,70,'うろこは、なぜ曲がるの?',52)
for x0,head,cap,end in ((40,'ぬれると','内側へ曲がって、閉じる',92),(620,'乾くと','外へそり返って、開く',-5)):
    rect((x0,200,x0+540,710),24,outline=BR,width=4)
    text(x0+270,162,head,44);text(x0+270,672,cap,34);text(x0+72,221,'まん中',26)
    rect((x0+50,240,x0+95,630),18,fill=SH,outline=BR,width=4)
    pts,angs=arc(x0+92,585,50,end)
    for a,b,col in ((34,0,DT),(0,-34,TE)):
        poly=offset(pts,angs,a)+offset(pts,angs,b)[::-1]
        d.polygon(P(poly),fill=col);line(poly+poly[:1],4)
    for o in (11,23):line(offset(pts,angs,o)[8:-8],2,CR)
for x,y in ((165,315),(160,395),(150,470),(330,330),(345,420),(315,510)):drop(x,y)  # 内側三つ・外側三つ
text(196,247,'内側',34);text(430,470,'外側',34)
text(815,300,'内側',34);text(990,575,'外側',34)
wet=arc(132,585,50,92);dry=arc(712,585,50,-5)
line([(190,268),offset(*wet,17)[85]],3);line([(395,470),offset(*wet,-17)[70]],3)
line([(815,320),offset(*dry,17)[80]],3);line([(970,555),offset(*dry,-17)[80]],3)
rect((250,735,290,765),fill=TE,outline=BR,width=3);text(310,750,'外側の層:水を吸うとよくのびる',32,'lm')
rect((250,785,290,815),fill=DT,outline=BR,width=3);text(310,800,'内側の層:せんいがあって、あまりのびない',32,'lm')
text(600,850,'かんたんにした図です',28)
im.resize((1200,900),Image.LANCZOS).save(sys.argv[1])
```

---

## 4. 解説イラスト3: びんの中の松ぼっくり(2コマ)(`illustrations/matsubokkuri-03.png`)

本文該当箇所: 104行目の📎(「びんの中の松ぼっくりを作ってみよう」節の末尾、「早く乾かそうとして、電子レンジや火を使ってはいけません。小さい人は、大人の人といっしょにためしてください。」の直後)。マーカーの文言:
「閉じた松ぼっくりを透明な容器に入れる様子と、乾いて開き、口から出せなくなった様子の2コマ」

本文との対応:
- とうめいな空きペットボトルや空きびんを使う。開くと口を通らず、閉じると通る大きさを選ぶ(本文90行目)。
- 水につけて閉じるのを待ち、水気をふいて、そっと口から入れ、ふたをせずに風通しのよい場所で乾かす(本文92〜94行目)。
- びんに入れたあと、開いて出せなくなる例がある(本文96行目)。
- きつくて入らないときは、むりに押しこまない(本文100行目)。電子レンジや火を使ってはいけない(本文102行目)。

**重要**:
- **大きさの関係(最重要)**: 閉じた松ぼっくりの幅は口の約4分の3(すき間を残して通る)。開いた松ぼっくりの幅は口の約1.5倍(通らない)。胴より細い。**2つのコマのびんは、同じ大きさ**。
- **水を入れない(最重要)**: どちらのびんにも水が無い。水につける場面は描かず、文字だけで伝える。
- ふたをしない。手・人は描かない(入れる動作は下向きの矢印)。
- コマの順番は左「入れる」→ 右「出せない」。あいだの矢印は右向き。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, in two frames from left to right, how to put a pine cone inside a clear bottle: first a closed pine cone goes in through the mouth, and later, after it has dried and opened inside the bottle, it can no longer come out. It is not a technical chart: there are no axes, no grids, no scales, no tick marks, no step numbers and no numbers anywhere.

At the very top of the image, centered, write 「びんの中の松ぼっくり」 in bold dark brown.

Below the title, draw two frames of exactly the same size, a left frame and a right frame, with their tops and bottoms exactly lined up and with a wide gap between them, about one sixth of the image width. Each frame is a rounded rectangle about two fifths of the image width wide and about two thirds of the image height tall, with a cream fill and a dark brown outline.

In each frame draw one clear empty bottle standing upright, seen from the front, in the lower three fifths of the frame, leaving room above it. The two bottles are exactly the same size and shape and stand at the same height. Each bottle has a wide body, sloping shoulders and a short neck with an open mouth at the top, a cream inside, a thick dark brown outline, two short thin light teal (#92b5ab) lines around the neck and one long thin light teal reflection line down the left side of the body. The mouth is open: there is no cap and no lid anywhere. The body is about three fifths as wide as the frame and about two times as wide as the mouth. There is no water and no liquid in either bottle.

In the left frame, the bottle is empty, and a tightly closed pine cone is in the air straight above the mouth, upright, not yet inside. The closed pine cone is clearly narrower than the mouth, about three quarters as wide as the mouth, so there is a visible gap on both sides when it passes through. Between the pine cone and the mouth, draw one short thick dark brown arrow pointing straight down.

In the right frame, the same pine cone is now fully open and stands at the bottom of the bottle. The open pine cone is clearly much wider than the mouth, about one and a half times as wide as the mouth, but narrower than the body of the bottle, and about as tall as the closed cone in the left frame. Draw two thin dashed dark brown vertical lines that start at the left edge and the right edge of the mouth and go straight down to about the middle of the open pine cone, so that children can see that the cone sticks out wider than the mouth on both sides.

In the gap between the two frames, draw one thick dark brown arrow pointing to the right, at about the middle of the frames' height. Above this arrow, centered in the gap, write 「ふたをせずに」 on the first line, 「風通しのよい」 on the second line and 「場所で乾かす」 on the third line. The text stays inside the gap and does not touch the frames or the arrow.

Below the left frame, centered on it, write 「水につけて閉じたら、」 on the first line and 「水気をふいて、そっと入れる」 on the second line, in bold. Below the right frame, centered on it, write 「乾いて開くと、」 on the first line and 「口から出せなくなる」 on the second line, in bold. At the very bottom of the image, centered, write 「電子レンジや火は使わないでね」. This last sentence is only text: do not draw a microwave oven, a fire or any warning sign.

Keep a clear empty margin above the title, below the bottom sentence and at the left and right edges, about one twentieth of the image height, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, widths, directions and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, mustard, green, olive, tan, beige, white, gray, black, light blue, sky blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, wood grain textures, glass glare or transparency effects that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The things in this picture are drawn in fixed ways. Whenever a whole pine cone appears, it is a cone of a Japanese pine tree: a hard, woody cone made of many thick, stiff woody scales arranged all around one central core, with one very short stubby dark brown stalk at its bottom end and its tip at the top. The scales are flat shadow tone (#bf673c) with dark brown outlines, and the outer end of each scale has one small terracotta orange diamond-shaped knob. An open pine cone is wide and round: every scale sticks out sideways, away from the central core, with a thick blunt outer end and clear gaps between neighbouring scales, so that its outline is bumpy with many scale ends; it is widest a little below the middle and rounded at the top, not a pointed triangle. A closed pine cone is slim, like a long egg: every scale is pressed tightly against the cone with its outer end pointing up toward the tip, no scale sticks out, there are no gaps, and the diamond knobs form a neat net pattern on its smooth outline. An open cone and a closed cone in the same picture are the very same cone: the same height, the same colors, the same stalk, standing the same way up with the stalk at the bottom. A pine cone is never drawn like broccoli, cauliflower, a pineapple, an artichoke, a flower or a rose, a palm fruit, a coconut, an acorn, hops, a fir tree or Christmas tree, a long thin spruce cone, or a ball covered with dots. It has no leaf crown, no pine needles, no leaves, no branch and no seeds. Water drops, only where this prompt asks for them, are small simple teardrop shapes in flat light teal (#92b5ab) with a dark brown outline; never draw splashes, ripples, puddles, streams of water, or water inside any container. Never give a pine cone, a scale, the Sun, a cloud, a water drop, a bottle or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, teachers, hands, fingers, feet, faces or human bodies anywhere, and do not draw squirrels, birds, insects or any other animals. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no broken glass, no cracks, no fire, no flames, no microwave oven, no oven, no stove, no heater and no hair dryer. Do not draw Christmas decorations, ribbons, holly, snow, trees, forests, buildings, fences, signs, tables, windows, bowls, cups, buckets, taps, towels, rulers, measuring scales, clocks, calendars, thermometers, magnifying glasses, maps, flags, logos, or anything else that this prompt does not ask for. In this image, there are exactly two bottles and exactly two pine cones, the closed one above the bottle in the left frame and the open one inside the bottle in the right frame; there are no hands, no water drops, no Sun, no cloud and no wind lines anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「びんの中の松ぼっくり」「ふたをせずに」「風通しのよい」「場所で乾かす」「水につけて閉じたら、」「水気をふいて、そっと入れる」「乾いて開くと、」「口から出せなくなる」「電子レンジや火は使わないでね」. Do not draw any numbers, units, other text, letters, English words, symbols used as text or color codes anywhere in the image, and no label on the bottles. The arrows, the dashed lines and the frames are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **大きさの関係(最重要)**: 左の閉じた松ぼっくりが**口より細い**か(口の0.9倍以下)。右の開いた松ぼっくりが**口より太い**か(口の1.3倍以上)。2本のびんが同じ大きさか。開いた松ぼっくりが胴からはみ出していないか。
  下のチェックリストの「松ぼっくりの幅の測定」の幅と、画像で読み取った口の内側の幅をくらべる。
- **開閉の取り違え(最重要)**: 左=閉じた姿が口の上、右=開いた姿がびんの底か。右のコマの松ぼっくりが閉じている・左が開いている、は不採用。矢印が下向き(左)と右向き(あいだ)か。
- **松ぼっくりの形(最重要)**: ヤシの実・ブロッコリー・パイナップル・花・もみの木の形になっていないか。2つが同じ松ぼっくりに見えるか。
- **水・ふた(最重要)**: びんの中に水・水面の線・しずくが無いか。ふた・コルクが無いか。水しぶきが無いか。
- **人・危ない絵(最重要)**: 手・指・顔・人物が描かれていないか。電子レンジ・火・ドライヤー・割れたびん・押しこむ絵が無いか。
- 文字(上の列挙)が崩れていないか(「閉」が「開」に、「乾」が「幹」に、「風通し」の「通」、「場」の字形、「水気」が「水汽」に、「電子レンジ」の小さくない「ン」「ジ」の濁点、「そっと」の小さい「っ」)。
- 配色: びんの中がクリーム(水色・淡ティールの塗りになっていないか)、松ぼっくりが陰影色+テラコッタ。
- **再生成でも直らない場合の対処**: **大きさの関係だけが崩れた場合は、松ぼっくりの部分を切り出し、縦横同じ倍率で拡大・縮小して貼り直す**(周りはクリーム。点線は描き直す)。松ぼっくりの形が崩れた場合は、合格したイラスト1の閉じた姿・開いた姿を切り出して、同じようにはめ込む。
  びん・矢印・点線・文字は PIL で描ける(1200×900 の仮組みの目安: コマ x=40〜500 / 700〜1160、y=130〜720。びんの口の幅140〈中心 x=270 / 930〉・上の端 y=390、胴の幅300・下の端 y=700。閉じた松ぼっくりは幅105・高さ175で下の端 y=335。開いた松ぼっくりは幅220・高さ180で下の端 y=682。
  点線は x=860・1000 を y=392〜600。右向きの矢印は (525, 430) → (682, 430)、その上の3行は中心 x=600・y=302/340/378(大きさ28)。説明の文は y=755・797、いちばん下の文は y=855、文字の大きさ30〜32)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラスト1・2・3は **1200×900px**(4:3)に合わせる。生成画像のサイズを先に確かめる:
  ```bash
  for f in covers/matsubokkuri.png illustrations/matsubokkuri-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;print(sys.argv[1],Image.open(sys.argv[1]).size)" $f; done
  ```
  (この環境では `python3` で PIL の読み込みがエラーになることを過去の記事で確認済み。`/usr/bin/python3` で実行する)
- [ ] **拡大か縮小かを取り違えない**: 生成画像が目標より**小さければ拡大**、**大きければ縮小**する。過去の Gemini の解説イラストは **1152×864** で出力されており、
  これを1200×900にするのは**拡大**(倍率およそ1.04)。カバーは過去に1280×670ちょうどで出力された例がある(その場合はサイズ変更なし)。
  下のコマンドは、比がずれていれば中央を基準に上下か左右を少しだけ切り落として比を合わせ、拡大・縮小のどちらをしたかを表示する。
  引き伸ばす(縦横を別々の倍率にする)と、うろこの曲がりや松ぼっくりの形がゆがむので使わない。
  **切り落としが元の1割を超える場合(正方形で出力された等)はリサイズせずに再生成する。**上書きする前に元の画像を残しておく。引数は「元の画像・保存先・幅・高さ」。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)

```bash
/usr/bin/python3 - covers/matsubokkuri.png covers/matsubokkuri.png 1280 670 <<'EOF'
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
- [ ] **色チェック(4枚とも)**: パレット外の緑・青・白・赤・ピンク・黄色の画素の割合を測る。どれかが **1% を超えたら**目視で確認し、パレットの色に置き換えるか再生成する
  (この記事では、松ぼっくりが黄色っぽい茶や緑に、雲・しずく・びんが空色や白に描かれやすい。ベージュ・灰色はこの判定にかからないので目視でも確かめる)
  ```bash
  for f in covers/matsubokkuri.png illustrations/matsubokkuri-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] **イラスト2の「うろこの層の測定」(最重要)**: 左右のコマそれぞれで、テラコッタ(外側)の中心がディープティール(内側)の中心から見てどちら側にあるかと、うろこの縦横を出す。
  合格の目安: 左(ぬれると)は、テラコッタが**右**にあり、うろこが**縦長**。右(乾くと)は、テラコッタが**下**にあり、うろこが**横長**。
  仮の作図で確認済み(正しい図は1152×864の JPEG〈画質70〉を経て拡大しても合格、層を入れかえた図は「要確認」)。色がパレットから大きくずれた画像では「見つからない」と出るので、目視で確かめる。

```bash
/usr/bin/python3 - illustrations/matsubokkuri-02.png <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size;px=im.load()
TE=(0xe0,0x84,0x54);DT=(0x3a,0x69,0x60)
near=lambda c,p:sum((a-b)**2 for a,b in zip(c,p))<1200
for name,xa,xb in (('左(ぬれると)',0,W//2),('右(乾くと)',W//2,W)):
    te=[];dt=[]
    for y in range(int(H*0.22),int(H*0.78)):
        for x in range(xa,xb):
            c=px[x,y]
            if near(c,TE):te.append((x,y))
            elif near(c,DT):dt.append((x,y))
    if len(te)<200 or len(dt)<200:print(name,': 層の色が見つからない',len(te),len(dt));continue
    m=lambda p,i:sum(q[i] for q in p)/len(p)
    dx=m(te,0)-m(dt,0);dy=m(te,1)-m(dt,1)
    both=te+dt
    n=len(both);k=n//200
    xs=sorted(q[0] for q in both);ys=sorted(q[1] for q in both)
    w=xs[-1-k]-xs[k];h=ys[-1-k]-ys[k]
    if xa==0:ok=dx>5 and h>w
    else:ok=dy>5 and w>h
    print('%s: 外側(テラコッタ)の中心は内側(ティール)より 右へ%+dpx・下へ%+dpx / うろこの幅%dpx・高さ%dpx → %s'%(name,dx,dy,w,h,'合格の目安' if ok else '要確認'))
EOF
```
- [ ] **イラスト1・3の「松ぼっくりの幅の測定」**: 左半分・右半分の陰影色(松ぼっくりのうろこ)の幅と高さを出す。合格の目安: イラスト1は幅の比1.4以上・高さの比1.2以下。
  イラスト3は、この幅と、画像で読み取った口の内側の幅をくらべる(閉じた姿は口の0.9倍以下、開いた姿は口の1.3倍以上)。
  最後の引数は、上から何割を読み飛ばすか(イラスト1は太陽のふちが陰影色に読まれることがあるので 0.35、イラスト3は 0.15)。仮の作図で、幅の比が出ることを確認済み。

```bash
/usr/bin/python3 - illustrations/matsubokkuri-01.png 0.35 <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size;px=im.load()
SH=(0xbf,0x67,0x3c)
res=[]
top=int(H*float(sys.argv[2])) if len(sys.argv)>2 else 0
for name,xa,xb in (('左',0,W//2),('右',W//2,W)):
    pts=[(x,y) for y in range(top,H) for x in range(xa,xb) if sum((a-b)**2 for a,b in zip(px[x,y],SH))<1200]
    if len(pts)<200:print(name,': 陰影色がほとんどない');continue
    xs=sorted(p[0] for p in pts);ys=sorted(p[1] for p in pts);n=len(pts)
    w=xs[-1-n//500]-xs[n//500];h=ys[-1-n//500]-ys[n//500]
    res.append((w,h))
    print('%s: 松ぼっくりの幅 %dpx (x=%d-%d) / 高さ %dpx'%(name,w,xs[n//500],xs[-1-n//500],h))
if len(res)==2:
    (a,b),(c,d)=res
    print('幅の比(広いほう÷細いほう) %.2f / 高さの比 %.2f'%(max(a,c)/min(a,c),max(b,d)/min(b,d)))
EOF
/usr/bin/python3 - illustrations/matsubokkuri-03.png 0.15 <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size;px=im.load()
SH=(0xbf,0x67,0x3c)
res=[]
top=int(H*float(sys.argv[2])) if len(sys.argv)>2 else 0
for name,xa,xb in (('左',0,W//2),('右',W//2,W)):
    pts=[(x,y) for y in range(top,H) for x in range(xa,xb) if sum((a-b)**2 for a,b in zip(px[x,y],SH))<1200]
    if len(pts)<200:print(name,': 陰影色がほとんどない');continue
    xs=sorted(p[0] for p in pts);ys=sorted(p[1] for p in pts);n=len(pts)
    w=xs[-1-n//500]-xs[n//500];h=ys[-1-n//500]-ys[n//500]
    res.append((w,h))
    print('%s: 松ぼっくりの幅 %dpx (x=%d-%d) / 高さ %dpx'%(name,w,xs[n//500],xs[-1-n//500],h))
if len(res)==2:
    (a,b),(c,d)=res
    print('幅の比(広いほう÷細いほう) %.2f / 高さの比 %.2f'%(max(a,c)/min(a,c),max(b,d)/min(b,d)))
EOF
```
- [ ] 日本語テキストが崩れていないか拡大して確認(**「閉」と「開」の取り違え**、「松」「乾」「側」「層」「曲」、濁点、小さい「っ」)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか(「松ぼっくりは、なぜ雨の日に閉じるの? びんの口より大きく開く松ぼっくりを、中に入れる方法も」・45字〈空白除き44字〉。数字なし)。指定の5行で、上端・左端・パネルに接していないか
- [ ] プロンプトの指示文(英語の文・色コード・「pine」「scale」等の英単語)が画像に描き込まれていないか
- [ ] **イラスト2: 外側(テラコッタ)と内側(ディープティール)が2コマとも正しい位置か。ぬれると棒のほうへ曲がり、乾くと離れるか。しずくが両側にあるか(最重要)**
- [ ] **イラスト1: 左=開いた姿(晴れて乾いた日)、右=閉じた姿(雨の日)か。同じ松ぼっくりに見えるか(最重要)**
- [ ] **カバー・イラスト3: 閉じた姿は口より細く、開いた姿は口より太いか。びんに水・ふたが無いか(最重要)**
- [ ] **全画像共通: 松ぼっくりがヤシの実・ブロッコリー・パイナップル・花・もみの木の形になっていないか。水しぶき・水たまり・顔・手・人物・動物・クリスマスの飾りが描き足されていないか(最重要)**
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内か。黄色・緑が使われていないか。文字がほぼ黒になっている場合は、暗い画素をダークブラウン `#483628` に寄せる
- [ ] 本文にない数値・固有名詞・専門語(種鱗・翼・アカマツ・クロマツ・大学名・年・1時間・2〜3日等)が紛れ込んでいないか
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか

保存先の目安: `covers/matsubokkuri.png` /
`illustrations/matsubokkuri-01.png`(晴れて乾いた日の開いた姿と、雨の日の閉じた姿)/
`illustrations/matsubokkuri-02.png`(うろこ1枚の断面。ぬれると内側へ曲がり、乾くと外へそり返る)/
`illustrations/matsubokkuri-03.png`(閉じた松ぼっくりをびんに入れる → 開いて出せなくなる2コマ)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/matsubokkuri-01.png` … `articles/matsubokkuri.md` 14行目の📎
- `illustrations/matsubokkuri-02.png` … `articles/matsubokkuri.md` 50行目の📎
- `illustrations/matsubokkuri-03.png` … `articles/matsubokkuri.md` 104行目の📎
