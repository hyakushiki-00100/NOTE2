# Gemini用 画像生成プロンプト集

**案件**: note ブランド「せんせいのふしぎノート」記事「玉ねぎを切ると、なぜ涙が出るの?」(`articles/tamanegi-namida.md`)用イラスト一式
**確定タイトル**: 「玉ねぎを切ると、なぜ涙が出るの? 涙のもとは、切った瞬間に「2つの酵素のリレー」で生まれる」(45字。「?」と直後のスペースは半角。「2」は半角数字)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ライデンフロスト効果・お風呂で指がしわしわになるのはなぜ? 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(過去に、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・化学式・色コードを禁止している。
  タイトルとラベルに含まれる「2つ」「1番目」「2番目」の数字だけは、その語の一部としてのみ許可している。
- 矢印は「どこから出て、どこで終わるか」を具体的に書き、本数も指定している。
- 図2(酵素のリレー)はラベルが多い流れ図のため、ラベルを短く(「材料」「1番目の酵素」「途中の物質」「2番目の酵素」「涙のもと」)し、
  左から右への1列だけに並べている(折り返しの2段組にすると順番を取り違えやすいため)。確認ポイントの最重要は順番の取り違え。
- 左右に並べる図(イラスト1)は、左半分・右半分それぞれの中身を別の段落で書き分け、確認ポイントにも左右の取り違えを入れている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白とイラストとの非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **包丁**: 子どもが包丁を持つ姿は描かない。**人物の手・腕も描かない**(大人の手であっても生成AIでは年齢が曖昧になり、
  指の本数の誤りも起きやすいため)。包丁は**イラスト1の右側に小さく1本、まな板の上に寝かせて置いてあるだけ**にし、
  誰も持っていない構図にする。刃は淡い色で光沢・きらめき・鋭さを強調する表現をしない。**カバーと図2には包丁を描かない**
  (カバーは切った玉ねぎと涙のしずくが主役)。
- **人の顔・頭・全身は描かない。**泣いている子どもの顔は描かない。玉ねぎ・細胞・粒・酵素にも顔(目・口)を付けない
  (玉ねぎが泣いている擬人化にしない)。目は**図2の右端だけ**、顔の無い「目のアイコン」(アーモンド形の目1つ)として描く。
- 酵素は図2で「リレーの走者」のように擬人化するが、**顔の無い丸いかたまりに小さな手足**だけを付けた絵本表現にする。
- 本文にない数値・固有名詞は描かない。本文中の年(2002年・2008年・2013年・2019年・2025年)・研究者名・会社名・
  大学名・雑誌名・賞の名前・国名も**画像には一切入れない**。
- **成分名・酵素名は画像に入れない。**アリイナーゼ・催涙因子合成酵素・プロパンチアール-S-オキシド・硫化アリル・
  硫黄・アミノ酸などの名前、化学式、分子構造の図(六角形・玉と棒の模型など)は描かない。ラベルは本文の言い換え
  (「材料」「1番目の酵素」「途中の物質」「2番目の酵素」「涙のもと」)だけを使う。
- ニンニク・カレー・工場・研究室・実験器具は描かない(本文の後半の話題で、図の対象ではないため)。
- **仕組みを歪めない**:
  - 「まるごとの玉ねぎ」(カバーの丸ごとの玉ねぎ、イラスト1の左側)には、涙のもとを示す線・しずく・混ざった粒を描かない
    (本文8行目・22行目「まるごとの玉ねぎでは反応が起きません」)。
  - イラスト1の材料と酵素の「別々の場所」は、本文どおり名前を付けない(液胞などの細胞内の部位名は本文に無いため書かない)。
    本文22行目は「考えられています」という表現であり、図は模式図にとどめる。
  - イラスト1に描く酵素は📎の指示どおり「1番目の酵素」だけにし、ほかの種類の粒を描き足さない。
  - 図2では、途中の物質が**2番目の酵素を通らずに**涙のもとになる近道の矢印を描かない(本文92行目のとおり、
    2番目の酵素が働かないと途中の物質は涙のもとにならない)。
  - 涙のもとから目への矢印は「空気中を飛んでいく」ことが分かる波線にする(本文38行目「空気中に飛び出しやすい」)。
    神経・脳は図にしない(📎の指示にない)。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/tamanegi-namida.png`、1280×670) | ✅ 生成・保存済み。内容・ラベル・順番とも指定どおりで、画像編集なし |
| 解説イラスト1(`illustrations/tamanegi-namida-01.png`、切る前/切ったあとの玉ねぎの細胞の比較) | ✅ 生成・保存済み。内容・ラベル・順番とも指定どおりで、画像編集なし |
| 解説イラスト2(`illustrations/tamanegi-namida-02.png`、2つの酵素のリレー図) | ✅ 生成・保存済み。内容・ラベル・順番とも指定どおりで、画像編集なし |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, children, faces, heads, hands, arms or bodies of people anywhere in the image. Onions, cells, particles and all other objects never have faces, eyes or mouths, and are never shown crying. If an eye is requested, draw only one simple almond-shaped eye icon by itself, with no eyebrow, eyelashes, nose, face or head around it. If a kitchen knife is requested, it is small and plain, lies flat and still on a cutting board, is never held by anyone, and has a plain light blade with no shine, sparkles, glints or sharp highlights. Do not draw chemical formulas, molecular structure models, laboratory equipment, garlic, curry, factories or product packaging.
```

色の使い分け(3枚で統一): 玉ねぎの皮=テラコッタオレンジ(筋はテラコッタの陰影色)、玉ねぎの切り口=クリーム+淡いティールの層の線、
材料の粒=テラコッタオレンジ、1番目・2番目の酵素=ディープティール、途中の物質=テラコッタの陰影色、涙のもと=淡いティールの小さなもやもや、
涙のしずく=ディープティール+クリームの小さなハイライト、細胞=淡いティールの塗り+ダークブラウンの輪郭、
流れを示す矢印=テラコッタオレンジ、線・文字=ダークブラウン。

---

## 1. 記事カバー(`covers/tamanegi-namida.png`, 1280×670)

本文冒頭のフック(玉ねぎはまるごと置いてあるだけなら目にしみないのに、包丁を入れたとたんに目がしみてくる)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に玉ねぎの丸い窓**の
左右レイアウトにする。

**注意**: 包丁・手・人物の顔は描かない。玉ねぎに顔を付けない(泣いている玉ねぎの擬人化にしない)。
まるごとの玉ねぎと、縦半分に切った玉ねぎを並べ、**切った方からだけ**涙のもとを示す波線が立ちのぼるようにする
(まるごとでは反応が起きない、という本文の対比を崩さないため)。本文の年・人名・成分名はカバーに入れない。

```
A wide horizontal illustration for a 1280x670 pixel canvas (aspect ratio about 1.91 to 1), with a plain cream background.

On the right side of the image, occupying roughly the right 40 percent of the width, draw one large circle with a light teal (#92b5ab) fill and a thick dark brown outline, like a round window giving a close-up view. The circle is vertically centered and stays completely inside the image, with a clear margin from the top, bottom and right edges. In the lower part of the circle, draw one simple cutting board as a wide rounded rectangle with a cream fill and a dark brown outline, seen slightly from the front. No knife appears anywhere in the image.

On the cutting board, on the left, place one whole onion: a round bulb with a small pointed tip on top and a few short root lines at the bottom, its skin in terracotta orange (#e08454) with three or four thin curved lines in the shadow tone (#bf673c) running from the tip to the bottom. Nothing rises from the whole onion: no wavy lines, no drops and no particles around it.

On the cutting board, on the right, next to the whole onion and a little larger, place one half of an onion that was cut from top to bottom, with its flat cut face turned toward the viewer. The cut face is cream (#fbf3e4) and shows four or five nested arch-shaped layer lines in light teal, like the layers of an onion, with a thin terracotta orange skin edge around the outside and a small pointed tip on top. From the cut face, three soft wavy lines in light teal rise gently upward into the upper part of the circle, showing something invisible floating up into the air. Near the tops of these wavy lines, draw three teardrop shapes in deep teal (#3a6960), each with a tiny cream highlight, floating in the air by themselves. The teardrops do not come out of any eye or face, and neither onion has a face, eyes or a mouth. The wavy lines and teardrops stay inside the circle and do not touch its outline.

On the left side of the image, occupying roughly the left 58 percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
玉ねぎを切ると、
なぜ涙が出るの?
涙のもとは、切った瞬間に
「2つの酵素のリレー」で
生まれる
The full title, written in one line, is: 玉ねぎを切ると、なぜ涙が出るの? 涙のもとは、切った瞬間に「2つの酵素のリレー」で生まれる
Every character must match it exactly, with no characters added, removed or changed, including the Japanese corner brackets 「 and 」 around 2つの酵素のリレー. Choose a font size so that the longest lines, the third and fourth lines with twelve characters each, fit within the left area without touching the circle; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least 8 percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least 5 percent of the image width at the left edge and at least 8 percent of the image height below the last line. The title and the circle must not overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, children, faces, heads, hands, arms or bodies of people anywhere in the image. Onions, cells, particles and all other objects never have faces, eyes or mouths, and are never shown crying. If an eye is requested, draw only one simple almond-shaped eye icon by itself, with no eyebrow, eyelashes, nose, face or head around it. If a kitchen knife is requested, it is small and plain, lies flat and still on a cutting board, is never held by anyone, and has a plain light blade with no shine, sparkles, glints or sharp highlights. Do not draw chemical formulas, molecular structure models, laboratory equipment, garlic, curry, factories or product packaging.

The only text allowed in the image is the Japanese title above, written in those five lines. The digit 2 may appear only inside 「2つの酵素のリレー」 in the title. Do not draw any other text, letters, English words, numbers, chemical formulas, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(玉ねぎを切ると、/なぜ涙が出るの?/涙のもとは、切った瞬間に/「2つの酵素のリレー」で/生まれる)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「玉」「涙」「瞬間」「酵素」の字形崩れ、「「」「」」のかぎかっこの欠落、「2つ」の数字の誤り・欠落に特に注意)。「?」「2」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右の丸い窓が重なっていないか。
- **まるごとの玉ねぎからは何も立ちのぼっていないか**。波線と涙のしずくが、切った玉ねぎの上だけにあるか。
- 包丁・手・人物・顔が描かれていないか。玉ねぎに目・口が付いて泣いている擬人化になっていないか。
- 切った玉ねぎの切り口が玉ねぎに見えるか(層の線がある・とがった先がある)。
- 英字・数字(タイトルの「2」以外)・色コード・ロゴ・化学式が紛れ込んでいないか。

---

## 2. 解説イラスト1: 切る前/包丁で切ったあとの玉ねぎの細胞(`illustrations/tamanegi-namida-01.png`)

本文該当箇所: 26行目の📎(「涙のもとは、切った瞬間に生まれる」節の末尾)。要旨:
- **左「まるごとの玉ねぎ」**: 細胞(小さな部屋)の中で、「材料」と「1番目の酵素」が別々の場所にしまわれている(本文16〜22行目)。
  このため反応が起きない。
- **右「包丁で切ったあと」**: 細胞がこわれ、材料と酵素が出会って反応が始まる(本文24行目)。

**重要(内容面)**:
- 細胞は本文16行目の「小さな部屋」の例えに合わせ、角の丸い大きな四角(部屋)として描く。中の「別々の場所」は丸い袋2つで表し、
  部位名(液胞など)は書かない。
- 包丁は右側の小さな玉ねぎの絵の横に**寝かせて置いてあるだけ**。手・人物は描かない。刃を強調しない。
- 細胞が「こわれる」表現は、輪郭の一部が途切れる程度のおだやかなものにする(裂けた傷・血・汁が飛び散るような表現にしない)。
- 左右で細胞の大きさ・位置をそろえ、違いが「袋が閉じている/開いて中身が出会っている」だけに見えるようにする。

```
A wide horizontal illustration with a 16 to 9 aspect ratio and a plain cream background, divided into a left half and a right half by one thin vertical dark brown line placed exactly at the horizontal center of the image. It is a simple, picture-style diagram for children, not a microscope image or a textbook drawing.

Both halves are laid out the same way. A short Japanese label is at the top. Below it, in the left part of the half, there is a small picture of an onion on a small cream cutting board. In the right and middle part of the half, there is one large cell drawn as a big room-like rounded rectangle with a light teal (#92b5ab) fill and a thick dark brown outline. Two thin dotted dark brown lines spread from the small onion to the large cell, like a magnified close-up view of the inside of the onion. The two large cells have the same size and are at the same position and height in both halves. Inside the cells there are only two kinds of small things: material beads, drawn as small round beads in terracotta orange (#e08454) with a dark brown outline, and enzyme pieces, drawn as small deep teal (#3a6960) rounded blobs, each with one small V-shaped notch cut into one side, like a simple tool. Neither the beads nor the enzyme pieces have faces. Do not draw any other kind of particle.

At the top of the left half, write the Japanese label 「まるごとの玉ねぎ」. The small onion in the left half is one whole round onion with terracotta orange skin, a small pointed tip on top and thin shadow-tone (#bf673c) lines on its skin; nothing rises from it and there is no knife in the left half. Inside the left cell, there are two separate closed round pouches with a cream (#fbf3e4) fill and a dark brown outline, placed apart from each other with clear space between them: the pouch on the left holds six to eight terracotta material beads, and the pouch on the right holds four or five deep teal enzyme pieces. The pouches are completely closed and no beads or enzyme pieces are outside them. Below the left pouch, write the Japanese label 「材料」, and below the right pouch, write the Japanese label 「1番目の酵素」, each connected to its pouch with a thin dark brown line. At the bottom of the left cell, write the short Japanese note 「別々にしまわれている」 in smaller text.

At the top of the right half, write the Japanese label 「包丁で切ったあと」. The small onion in the right half is one onion cut in half from top to bottom, with its cream cut face showing nested arch-shaped layer lines in light teal; next to it, one small plain kitchen knife lies flat on the cutting board, with its blade pointing away from the onion, and nobody is holding it. The right cell has the same size and position as the left cell, but one part of its dark brown outline on the upper side has a clean gap, as if the room was opened by the cut; the gap looks neat and calm, not torn, and nothing splashes out. Inside the right cell, the two pouches are open: their outlines are drawn as short broken dashed pieces. The terracotta material beads and the deep teal enzyme pieces have come out and are mixed together in the middle of the cell, and several enzyme pieces are touching material beads with their notches. Around this mixed group, draw a few short dark brown motion lines to show that something is starting to happen. Write the Japanese label 「細胞がこわれる」 next to the gap in the outline, connected to it with a thin dark brown line, and write the Japanese label 「出会って反応が始まる」 below the mixed group, connected to it with a thin dark brown line.

Keep a margin of at least 8 percent of the image height above the top labels and below the cells, and at least 5 percent of the width on the left and right, so that no text, cell or shape touches the edges. Labels must not overlap the dotted lines or each other.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, children, faces, heads, hands, arms or bodies of people anywhere in the image. Onions, cells, particles and all other objects never have faces, eyes or mouths, and are never shown crying. If an eye is requested, draw only one simple almond-shaped eye icon by itself, with no eyebrow, eyelashes, nose, face or head around it. If a kitchen knife is requested, it is small and plain, lies flat and still on a cutting board, is never held by anyone, and has a plain light blade with no shine, sparkles, glints or sharp highlights. Do not draw chemical formulas, molecular structure models, laboratory equipment, garlic, curry, factories or product packaging.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「まるごとの玉ねぎ」「材料」「1番目の酵素」「別々にしまわれている」「包丁で切ったあと」「細胞がこわれる」「出会って反応が始まる」. The digit 1 may appear only inside 「1番目の酵素」. Do not draw any other text, letters, English words, numbers, chemical formulas, color codes or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **左右の取り違えがないか(最重要)**: 左「まるごとの玉ねぎ」=まるごとの玉ねぎ・包丁なし・細胞の輪郭が閉じている・袋2つが閉じて離れている/右「包丁で切ったあと」=切った玉ねぎと寝かせた包丁・細胞の輪郭に切れ目・袋が開いて粒が混ざっている。
- 左の「材料」の線がテラコッタの粒の袋を、「1番目の酵素」の線がティールの切れ込みのある粒の袋を指しているか(取り違えがないか)。
- 左の袋の外に粒がこぼれていないか(しまわれている状態が崩れていないか)。
- 粒の種類が2種類だけか(3種類目の粒や、涙のしずくが細胞の中に描き足されていないか)。
- 包丁が右側に1本だけ、寝かせて置かれているか。手・人物が描かれていないか。刃が光る・きらめく・大きく強調されていないか。
- 細胞の「こわれる」表現が、裂け目・傷・飛び散る汁のような怖い表現になっていないか。
- 粒・酵素・玉ねぎに顔が付いていないか。
- 7つの文字(まるごとの玉ねぎ/材料/1番目の酵素/別々にしまわれている/包丁で切ったあと/細胞がこわれる/出会って反応が始まる)が崩れていないか(「酵素」「細胞」「包丁」「反応」の字形に注意)、端で切れていないか。
- 英字・数字(「1番目」以外)・色コード・化学式・部位名(液胞など)が紛れ込んでいないか。

---

## 3. 解説イラスト2: 2つの酵素のリレー(`illustrations/tamanegi-namida-02.png`)

本文該当箇所: 44行目の📎(「2つの酵素のリレー」節の末尾)。要旨(左から右へ1列):
- 「材料」 →(「1番目の酵素」が切り分ける。本文30行目)→ 「途中の物質」(とても不安定。本文32行目)
  →(「2番目の酵素」が受け取って組みかえる。本文34行目)→ 「涙のもと」(空気中に飛び出しやすい。本文38行目)
  → 目に届いて涙が出る(本文40〜42行目)。
- 見出しとして上部中央に「2つの酵素のリレー」(本文28行目の見出しと同じ語)。

**重要(仕組みを歪めない)**:
- 順番は**材料 → 途中の物質 → 涙のもと → 目**の1列のみ。2段組・円形・折り返しにしない。
- 1番目の酵素は材料と途中の物質の間の矢印の上、2番目の酵素は途中の物質と涙のもとの間の矢印の上に**だけ**置く。
  涙のもとから目への矢印の上には酵素を置かない(本文で、目に届いたあとに酵素は出てこない)。
- 途中の物質から涙のもとへの近道の矢印、材料から涙のもとへ直接向かう矢印は描かない。
- 酵素は本文の「リレー」に合わせて、走者のように走るポーズにするが、**顔の無い丸いかたまりに小さな手足**だけ。
  人間の走者(人の体・ユニフォーム・ゼッケンの番号)にしない。ゼッケンや旗に数字が入るのを防ぐため、バトン・ゼッケンは描かない。
- 材料の粒はイラスト1と同じ見た目(テラコッタの丸い粒)、1番目の酵素もイラスト1と同じ見た目(切れ込みのあるティールのかたまり)にそろえる。
- 目は顔の無い「目のアイコン」1つだけ(まゆ・まつ毛・鼻・顔の輪郭なし)。涙のしずくは目の下に1つ。痛そう・怖そうに見せない。
- 成分名・酵素名(アリイナーゼ・催涙因子合成酵素・プロパンチアール-S-オキシド)は描かない。

```
A wide horizontal illustration with a 16 to 9 aspect ratio and a plain cream background. It is a simple, picture-book style flow diagram for children that reads in one single row from left to right. There is only one row; do not split it into two rows, a circle or a zigzag.

At the top center of the image, write the Japanese heading 「2つの酵素のリレー」 in bold dark brown text.

Across the middle of the image, from left to right, place exactly four items in one horizontal row at the same height, evenly spaced, in this order. The first item, at the far left, is a rounded rectangle with a cream (#fbf3e4) fill and a dark brown outline; in its upper part it shows a small cluster of five or six round beads in terracotta orange (#e08454) with dark brown outlines, and in its lower part it has the Japanese word 「材料」. The second item is a rounded rectangle of the same size and style; in its upper part it shows three or four smaller, uneven, wobbly pieces in the shadow tone (#bf673c), each with two short dark brown shake lines beside it so that they look unsteady and about to change, and in its lower part it has the Japanese word 「途中の物質」. The third item is a rounded rectangle of the same size and style; in its upper part it shows three or four small soft cloud-like puffs in light teal (#92b5ab) with dark brown outlines, as if they could float away into the air, and in its lower part it has the Japanese word 「涙のもと」. The fourth item, at the far right, is not a rectangle: it is one simple almond-shaped eye icon with a cream fill, a dark brown outline and a round deep teal (#3a6960) iris, with no eyebrow, no eyelashes, no nose and no face around it, and with one teardrop in deep teal with a tiny cream highlight falling just below the eye. Below the eye, write the Japanese words 「目に届いて」 on one line and 「涙が出る」 on the next line.

Between the items there are exactly three arrows, all pointing to the right. The first arrow is a bold straight arrow in terracotta orange that starts at the right edge of the 「材料」 rectangle and ends at the left edge of the 「途中の物質」 rectangle. The second arrow is a bold straight arrow in terracotta orange that starts at the right edge of the 「途中の物質」 rectangle and ends at the left edge of the 「涙のもと」 rectangle. The third arrow is a bold wavy dashed arrow in terracotta orange that starts at the right edge of the 「涙のもと」 rectangle and ends just to the left of the eye icon, showing the puffs floating through the air to the eye. There is no arrow before the first item and no arrow after the eye. There is no arrow that skips an item, no arrow that points to the left, and no arrow from 「材料」 or 「途中の物質」 directly to 「涙のもと」 or to the eye.

Two enzymes are drawn as friendly relay runners, in the style of a picture book. Each enzyme is a simple deep teal (#3a6960) rounded blob with a dark brown outline and one small V-shaped notch cut into its side, with short simple arms and legs in a running pose, facing right. The enzymes have no face, no eyes and no mouth, and they wear no clothes, no numbers and carry no batons or flags. The first enzyme stands directly above the middle of the first arrow, between 「材料」 and 「途中の物質」, and the Japanese label 「1番目の酵素」 is written directly above it. The second enzyme stands directly above the middle of the second arrow, between 「途中の物質」 and 「涙のもと」, and the Japanese label 「2番目の酵素」 is written directly above it. The second enzyme looks like the first one but is slightly larger, so that the two can be told apart. There is no enzyme above or near the third wavy arrow, and no enzyme anywhere else in the image.

Keep a margin of at least 8 percent of the image height above the heading and below the lowest text, and at least 5 percent of the width on the left and right, so that no text, arrow or shape touches the edges. The enzyme labels must not overlap the heading, the enzymes or the rectangles.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or dangerous. Do not draw any people, children, faces, heads, hands, arms or bodies of people anywhere in the image. Onions, cells, particles and all other objects never have faces, eyes or mouths, and are never shown crying. If an eye is requested, draw only one simple almond-shaped eye icon by itself, with no eyebrow, eyelashes, nose, face or head around it. If a kitchen knife is requested, it is small and plain, lies flat and still on a cutting board, is never held by anyone, and has a plain light blade with no shine, sparkles, glints or sharp highlights. Do not draw chemical formulas, molecular structure models, laboratory equipment, garlic, curry, factories or product packaging.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「2つの酵素のリレー」「材料」「途中の物質」「涙のもと」「目に届いて」「涙が出る」「1番目の酵素」「2番目の酵素」. The digits 1 and 2 may appear only inside 「2つの酵素のリレー」「1番目の酵素」「2番目の酵素」. Do not draw any other text, letters, English words, numbers, chemical formulas, color codes or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **順番の取り違えがないか(最重要)**: 左から「材料」→「途中の物質」→「涙のもと」→ 目のアイコン(「目に届いて/涙が出る」)の順に1列で並んでいるか。2段組・折り返しになっていないか。
- **酵素の位置の取り違えがないか(最重要)**: 「1番目の酵素」が「材料」と「途中の物質」の間の矢印の上、「2番目の酵素」が「途中の物質」と「涙のもと」の間の矢印の上にあるか。ラベルの「1番目」と「2番目」が入れかわっていないか。涙のもと→目の波線の上に酵素がいないか。
- 矢印がちょうど3本で、すべて右向きか。1本目・2本目が四角のふちからふちへ、3本目が波線で「涙のもと」から目の手前までか。近道・逆向き・余分な矢印が無いか。
- 各四角の中の絵とラベルの組み合わせが正しいか(材料=テラコッタの丸い粒/途中の物質=陰影色のぐらぐらした小片/涙のもと=淡いティールのもやもや)。
- 酵素に顔(目・口)が付いていないか。人間の走者・ユニフォーム・ゼッケン・番号・バトン・旗が描き足されていないか。
- 目が「目のアイコン」1つだけで、まゆ・まつ毛・鼻・顔の輪郭・人物が描かれていないか。充血・痛そうな表現になっていないか。
- 8つの文字(2つの酵素のリレー/材料/途中の物質/涙のもと/目に届いて/涙が出る/1番目の酵素/2番目の酵素)が崩れていないか(「酵素」「途中」「物質」「届」の字形に注意)、端で切れていないか。
- 英字・数字(「2つ」「1番目」「2番目」以外)・成分名・酵素名(アリイナーゼ等)・化学式・分子模型・色コードが紛れ込んでいないか。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラストは横1200px前後にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/tamanegi-namida.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/tamanegi-namida-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/tamanegi-namida-02.png').size)"
  ```
- [ ] 日本語テキスト(タイトル・見出し・ラベル・注記とも)が崩れていないか拡大して確認
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「玉ねぎを切ると、なぜ涙が出るの? 涙のもとは、切った瞬間に「2つの酵素のリレー」で生まれる」・45字。かぎかっこ「」と「2つ」の欠落に注意)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右の丸い窓に接していないか確認
- [ ] カバー: まるごとの玉ねぎからは何も立ちのぼらず、切った玉ねぎからだけ波線と涙のしずくが出ているか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード等)が画像に描き込まれていないか確認(過去に「STAGE 1/2/3」の描き込みがあったため)
- [ ] 全画像共通: 人物・顔・手・腕が描かれていないか確認。子どもが包丁を持つ絵、泣いている子どもの顔が無いか確認
- [ ] 全画像共通: 玉ねぎ・粒・酵素に顔(目・口)が付いていないか、泣いている擬人化になっていないか確認
- [ ] 包丁: イラスト1の右側に寝かせて置かれた1本だけで、カバーと図2には無いか。刃が光る・きらめく・強調されていないか確認
- [ ] イラスト1: 左右(まるごと=袋が閉じて離れている/切ったあと=袋が開いて粒が混ざる)とラベルの対応が正しいか確認(最重要)
- [ ] イラスト1: 「材料」「1番目の酵素」の線が正しい袋を指しているか、粒が2種類だけか確認
- [ ] イラスト2: 「材料 → 途中の物質 → 涙のもと → 目」の順で1列か、「1番目の酵素」「2番目の酵素」が正しい矢印の上にあるか確認(最重要)
- [ ] イラスト2: 矢印がちょうど3本・すべて右向き・近道の矢印が無いか、目が顔の無いアイコン1つだけか確認
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認
- [ ] 本文にない具体的な数値・固有名詞(年・研究者名・会社名・大学名・雑誌名・賞の名前・国名)、成分名・酵素名・化学式・分子模型が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/tamanegi-namida.png` /
`illustrations/tamanegi-namida-01.png`(切る前/包丁で切ったあとの玉ねぎの細胞の比較)/
`illustrations/tamanegi-namida-02.png`(2つの酵素のリレー図)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/tamanegi-namida-01.png` … `articles/tamanegi-namida.md` 26行目の📎(「涙のもとは、切った瞬間に生まれる」節の末尾)
- `illustrations/tamanegi-namida-02.png` … `articles/tamanegi-namida.md` 44行目の📎(「2つの酵素のリレー」節の末尾)
