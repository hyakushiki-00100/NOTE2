# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-18)の `articles/oni-henkan.md` の行番号。整形後は `articles/oni-henkan.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「「あたらしい」は、むかし「あらたし」だった?」(`articles/oni-henkan.md`。テーマは音位転換〈ことばの中の音の順番の入れかわり〉)用イラスト一式
**確定タイトル**: 「「あたらしい」は、むかし「あらたし」だった? 小さい子が「からだ」を「かだら」と言うのも、音が席がえする「音位転換」」(58字、空白除き57字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(連濁・雲・ハチの巣・指のしわ 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・ローマ字・数字・色コードを禁止している。
- **この記事の画像には数字を1つも描かない**(タイトル・ラベルとも数字を含まない)。プロンプト本文の数字が画像に紛れ込まないよう、
  **比率・大きさ・余白・カードの枚数・列の位置などの数はすべて英単語で書き**、アラビア数字は色コードの中にしか出てこないようにしている。
- **この記事は「かなのカードの文字と順番」そのものが図の主役。**生成AIは日本語の文字の取り違え・文字化け・並びの入れかえを起こしやすく、
  さらにこの記事には**わざと「ふつうの言い方」と違う並びのことば**(「あらたし」「かだら」「とうもころし」「エベレーター」)が出てくる。
  生成AIはこれを「まちがい」とみなして、ふつうの言い方(「あたらしい」「からだ」「とうもろこし」「エレベーター」)に“直して”しまうおそれがあるため、
  - 共通スタイル指定に「このプロンプトのことばには、わざとふつうと違う並びのものがある。直さない・並べかえない」と入れ、各プロンプトでも対象のことばを名指しして念を押している。
  - 1文字1枚のカードにして、**カードごとに文字と位置(何列目か)を指定**している(文字列のまま渡すより、1文字ずつの取り違えを確認しやすい)。
  - 入れかわる2枚のカードには色を付け、**同じ文字のカードは上下(左右)のことばで同じ色**にして、どのカードが動いたかを色で追えるようにしている。
  - **1文字ずつ濁点の有無を明記**している(例: 「た」は濁点なし・「だ」にしない。「タ」は「ダ」にしない)。
  - 確認ポイントの**最重要**を「カードの文字と順番を1枚ずつ確認」にし、崩れて再生成でも直らない場合は **PIL+IPAゴシックで作図し直す**方針を各確認ポイントに明記している
    (カード・矢印・文字は座標計算で正確に描ける。この環境の IPAGothic〈`/usr/share/fonts/opentype/ipafont-gothic/ipag.ttf`〉に、この文書で描く全文字〈「転」「換」「席」「ー」「ベ」等〉の字形があることを確認済み)。
- **カバーのタイトルはかぎかっこが5組あり、うち2組の中身(「あらたし」「かだら」)はわざとふつうと違う並び。**
  かぎかっこの欠落・片方だけと、2語の“直し”を確認ポイントの**最重要**にしている。5行の改行は、各行にかぎかっこがちょうど1組入る位置にしている(欠けた組を見つけやすい)。
- **「同じ母音どうしで入れかわる」を一般化しない。**本文104行目のとおり、これは寺尾康氏が**子どもの音位転換**を調べた結果で、すべての音位転換に当てはまるわけではない
  (本文の「ふいんき」は「ん」と「い」の入れかわりで、同じ母音ではない。「あらたし」についても本文122〜124行目は「同じしくみで起きたのかは、確かめられていません」としている)。
  そのためイラスト2は、見出しを本文98行目の「小さい子の言いまちがい」にして範囲を限り、**「音位転換は同じ母音どうしで起こる」のような決まりの文は描かない**。
  図に出すのは本文100〜114行目の3つの例と、それぞれの「のばすと『あー』『おー』『えー』」だけにしている。
- 矢印は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネルとの非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・大人・手・顔・口も含む)。今回は人物がいなくても図が成り立つため、シルエットも含めて描かせない
  (人物を描く必要が出た場合は、顔の特徴のないシルエット程度にとどめる)。実在の人物・研究者(寺尾康氏・神永曉氏・チョーサー等)は描かない。
  カードや吹き出しに顔を付けない(擬人化しない)。
- **子どもの言いまちがいをからかう表現を描かない。**笑う人・バツ印(×)・チェック印・正誤の丸印・赤い印・汗のしずく・「?」「!」の記号・注意マークを描かない。
  イラスト2の左右のことばに「正しい」「まちがい」の区別を付けない(矢印は無地のダークブラウン1本だけ)。
  本文130〜138行目のとおり、子どもの言いまちがいは「とちゅうのしるし」として書かれているので、それと矛盾する見せ方をしない。
- **本文にない数値・固有名詞を描き込まない。**画像に数字は描かない。人名(寺尾康・神永曉・チョーサー)、書名・辞書名(デジタル大辞泉・日本大百科全書)、
  機関名(国立国語研究所)、地名(関西・イギリス・中国)、「17世紀」「600年」は**画像には入れない**。
  本文の別の例(「新」「新た」「山茶花」「さざんか」「だらしない」「ふいんき」「雰囲気」「bird」「brid」「ask」「ax」「あたら(おしい)」)も、
  マーカーの範囲外なので描かない(サザンカの花・鳥・辞書の絵も描かない)。
- ラベルは本文と一字一句合わせる。描くラベルとその出どころ:
  - イラスト1: 「音位転換(おんいてんかん)」(本文26行目)、「奈良時代ごろ」(本文20行目)、「平安時代のはじめごろから」(本文22行目)、「席がえ」(本文30行目)。
    本文26行目のかっこは半角「()」だが、画像ではかっこの幅は問わない(全角に見えても許容)。
  - イラスト2: 「小さい子の言いまちがい」(本文98行目)、「のばすと」「あー」「おー」「えー」(本文108〜114行目)。
- イラスト1は、本文24行目「「ら」と「た」が、くるりと場所をかえた」の図。本文42〜44行目のとおり、実際には「あたらし(おしい)」との「とりちがえ」も重なっているが、
  その話は図の直後の節(本文36行目〜)が説明するので、図には描かない。そのかわり、図に「席がえだけで変わった」と言い切る文(「だけ」等)も書かない。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、カード=クリーム地+ダークブラウンの枠と文字(入れかわるカードだけ色付き)、
  線・文字=ダークブラウン。白・灰色・黒・赤・ピンク・黄色・緑・青・グラデーションなど新しい色は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/oni-henkan.png`、1280×670) | ✅ 生成済み(2026-12-21)。画像編集なし(生成画像が1280×670)。タイトル5行・一字一句一致(「あらたし」「かだら」が直されていない、かぎかっこ5組)、パネルのカード4枚の2・3枚目の入れかわりを確認 |
| 解説イラスト1(`illustrations/oni-henkan-01.png`、「あ・ら・た・し」の4枚のカードのうち「ら」と「た」が席がえをして「あ・た・ら・し」になる図) | ✅ 生成済み(2026-12-21)。画像編集なし。上の段「あ・ら・た・し」(奈良時代ごろ)、下の段「あ・た・ら・し」(平安時代のはじめごろから)、「ら」=テラコッタ・「た」=淡ティールで上下同じ色、X字の矢印2本、「席がえ」「音位転換(おんいてんかん)」を確認。1344×756を1200×675に縮小 |
| 解説イラスト2(`illustrations/oni-henkan-02.png`、「からだ→かだら」「とうもろこし→とうもころし」「エレベーター→エベレーター」の入れかわる2つの音と、共通の母音「あー」「おー」「えー」の色分け) | ✅ 作図済み(2026-12-21)。生成画像は「とうもころし/とうもろこし」の1例だけで、からだ・エレベーターの段・見出し・札が無く、指定していないとうもろこしの絵が描かれていたため、プロンプトの方針どおり図全体を PIL で作図し直した(IPA Pゴシック。カード30枚〈3・3/6・6/6・6〉、入れかわる2枚と札だけに色〈テラコッタ/淡ティール/ディープティール地にクリームの文字〉、左のことばの2枚の上に両はしに矢じりのある弧、無地の矢印、見出し「小さい子の言いまちがい」、札の上に「のばすと」)。Opus QA 1回目の指摘で、カードの文字を大きく太くした。1200×675 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Straight lines must be truly straight, and all positions and sizes must follow this prompt exactly. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, gray, black, red, pink, yellow, green or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or words other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, sad or mocking. Do not draw any people, children, silhouettes, human faces, eyes, mouths, hands or human bodies anywhere in the image, and never give a card, a letter or any other thing a face. Never draw anything that makes fun of how someone speaks or marks something as right or wrong: no laughing faces, no cross marks, no check marks, no circles or stars for right or wrong, no red marks, no sweat drops, no warning signs, and no question marks or exclamation marks except the one question mark inside the title when this prompt asks for a title. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly character by character as given in this prompt. Some words in this prompt are intentionally different from the usual words, because this picture is about sounds that changed places inside a word; never correct, fix, reorder, add, remove or replace any character, and keep every character exactly in the order given. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ベ; draw a dakuten only on the characters that have one in the text given in this prompt, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a letter card, draw it as a square tile with softly rounded corners and a dark brown outline, holding exactly one large character in its center, and all letter cards in the same image have exactly the same size. Do not draw books, dictionaries, maps, calendars, flowers, birds, speech bubbles, musical notes or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、ふつうのカード=クリーム地+ダークブラウンの枠と文字、線・文字・ことばの間の矢印=ダークブラウン。
入れかわるカードの色は図ごとに意味を決めている:
- カバー: パネル=淡ティール、入れかわる2枚の無地カード=テラコッタとディープティール(淡ティールのパネルに埋もれないよう、淡ティールのカードは使わない)、
  弧の矢印=それぞれのカードと同じ色。
- イラスト1: **色=どのカードか**(「ら」=テラコッタ、「た」=淡ティール。上の段と下の段で同じ文字は同じ色)。交差する矢印は「ら」=テラコッタ、「た」=ディープティール
  (淡ティールの矢印はクリーム地で見えにくいため、ディープティールにしている)。
- イラスト2: **色=共通の母音**(「あー」=テラコッタ、「おー」=淡ティール、「えー」=ディープティール地+クリームの文字)。入れかわる2枚のカードと、右はしの札を同じ色にする。

---

## 1. 記事カバー(`covers/oni-henkan.png`, 1280×670)

本文冒頭のフック(「あたらしい」はむかし「あらたし」だった/小さい子の「かだら」も同じなかま。本文4〜16行目)を受けて、「音が席がえする」を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に淡ティールのパネル**の左右レイアウトにする(既存カバーと同じ)。

**注意**:
- パネルの中は、**文字の無い4枚のカード**が横一列に並び、2枚目と3枚目が弧の矢印で場所を入れかえている絵にする。
  パネルの中には文字を描かない(タイトル以外の文字を減らして、文字崩れの確率を下げるため。文字入りのカードはイラスト1・2で見せる)。
- **タイトル中の「あらたし」「かだら」はわざとふつうと違う並び**(それが記事のテーマ)。生成AIが「あたらし」「からだ」に“直さない”よう、プロンプトで名指ししている。
- 人物・顔・いす・机・教室・本・花は描かない(「席がえ」から教室の絵に広げない)。タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, at its vertical middle, draw four blank square tiles with softly rounded corners, all exactly the same size, standing side by side in one straight horizontal row with small equal gaps, the whole row centered in the panel and about three quarters of the panel's width. These tiles are completely blank: no letters, no numbers, no symbols, no patterns and no faces. From left to right, the first tile is cream (#fbf3e4), the second tile is terracotta orange (#e08454), the third tile is deep teal (#3a6960), and the fourth tile is cream, and every tile has a thick dark brown outline. The second and third tiles are trading places. Above the row, draw one thick terracotta orange curved arrow with a dark brown outline that starts at the top middle of the second tile, arches up and over, and ends with its arrowhead pointing down at the top middle of the third tile. Below the row, draw one thick deep teal curved arrow with a dark brown outline that starts at the bottom middle of the third tile, arches down and under, and ends with its arrowhead pointing up at the bottom middle of the second tile. The first and fourth tiles have no arrows. Do not draw any other tiles, chairs, desks, classrooms, people, letters, labels or pictures in the panel, and the tiles and arrows stay completely inside the panel.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
「あたらしい」は、
むかし「あらたし」だった?
小さい子が「からだ」を
「かだら」と言うのも、
音が席がえする「音位転換」
The full title is 「「あたらしい」は、むかし「あらたし」だった? 小さい子が「からだ」を「かだら」と言うのも、音が席がえする「音位転換」」 and every character must match it exactly, with no characters added, removed, reordered or changed. The title contains five pairs of Japanese corner brackets 「」, exactly one pair on each of the five lines: 「あたらしい」 on the first line, 「あらたし」 on the second line, 「からだ」 on the third line, 「かだら」 on the fourth line and 「音位転換」 on the fifth line. Every opening bracket 「 and every closing bracket 」 must be drawn; none may be missing. The words 「あらたし」 and 「かだら」 are intentionally written with their sounds in a different order from the usual words; they are correct exactly as written, so do not change 「あらたし」 into 「あたらし」 or 「あたらしい」, and do not change 「かだら」 into 「からだ」. The small っ in だった must be drawn small. The question mark may be drawn either narrow or full width.

Dakuten in the title: exactly six kana in the title have a dakuten. They are 「だ」 in だった, 「が」 in 小さい子が, 「だ」 in からだ, 「だ」 in かだら, 「が」 in 音が, and 「が」 in 席がえ. No other kana has a dakuten or a small circle mark; in particular 「た」 in あたらしい and あらたし stays 「た」, 「か」 in からだ and かだら stays 「か」, and 「は」「し」「ら」「さ」「と」「も」「す」「る」 have none.

Choose a font size so that the longest lines, the second line and the fifth line with thirteen characters each including the brackets and the question mark, fit within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and no tile or arrow may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Straight lines must be truly straight, and all positions and sizes must follow this prompt exactly. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, gray, black, red, pink, yellow, green or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or words other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, sad or mocking. Do not draw any people, children, silhouettes, human faces, eyes, mouths, hands or human bodies anywhere in the image, and never give a card, a letter or any other thing a face. Never draw anything that makes fun of how someone speaks or marks something as right or wrong: no laughing faces, no cross marks, no check marks, no circles or stars for right or wrong, no red marks, no sweat drops, no warning signs, and no question marks or exclamation marks except the one question mark inside the title when this prompt asks for a title. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly character by character as given in this prompt. Some words in this prompt are intentionally different from the usual words, because this picture is about sounds that changed places inside a word; never correct, fix, reorder, add, remove or replace any character, and keep every character exactly in the order given. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ベ; draw a dakuten only on the characters that have one in the text given in this prompt, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a letter card, draw it as a square tile with softly rounded corners and a dark brown outline, holding exactly one large character in its center, and all letter cards in the same image have exactly the same size. Do not draw books, dictionaries, maps, calendars, flowers, birds, speech bubbles, musical notes or anything else that this prompt does not ask for. In this image, the four tiles in the panel are blank tiles, not letter cards, and nothing is written on them.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, romaji, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- **かぎかっこ5組が全部描かれているか(最重要)**: 各行にちょうど1組ずつ、「あたらしい」(1行目)/「あらたし」(2行目)/「からだ」(3行目)/「かだら」(4行目)/「音位転換」(5行目)。
  開き「「」・閉じ「」」の片方だけの欠落、行頭・行末のかっこの見切れ、かっこが「[ ]」「『』」「L」形に化けていないかを、1組ずつ拡大して確認する。
- **わざと違う並びの2語が“直されて”いないか(最重要)**: 2行目が「あらたし」(ら→た の順)で、「あたらし」「あたらしい」になっていないか。
  4行目が「かだら」(だ→ら の順)で、「からだ」になっていないか(3行目の「からだ」と4行目の「かだら」が同じになっていないか)。
- タイトルが指定どおり5行(「あたらしい」は、/むかし「あらたし」だった?/小さい子が「からだ」を/「かだら」と言うのも、/音が席がえする「音位転換」)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「音位転換」の「転」「換」、「席」の字形崩れ、「だった」の小さい「っ」が大きい「つ」になっていないか、
  「言う」の「言」の崩れに特に注意)。濁点があるのは「だ(だった)」「が(子が)」「だ(からだ)」「だ(かだら)」「が(音が)」「が(席がえ)」の**6文字だけ**で、
  「た」「か」に余計な濁点が付いていないか。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。カード・矢印がパネルからはみ出していないか。
- パネルの中: 無地のカードが**ちょうど4枚**で、左から クリーム/テラコッタ/ディープティール/クリーム か。弧の矢印が2本(上=テラコッタで2枚目→3枚目、下=ディープティールで3枚目→2枚目)か。
  カードに文字・数字・顔が描かれていないか。いす・机・人物・教室が描かれていないか。
- タイトル以外の英字・ローマ字・数字・色コードが紛れ込んでいないか。白・灰色・青など、パレット外の色が使われていないか。
- **タイトルのかぎかっこ・文字・並びが再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉)。パネル内が崩れている場合は、パネル内も PIL で描き直す
  (淡ティールの角丸長方形+角丸の正方形4枚+2本の弧の矢印)。

---

## 2. 解説イラスト1: 「あ・ら・た・し」の「ら」と「た」が席がえする(`illustrations/oni-henkan-01.png`)

本文該当箇所: 32行目の📎(「「あらたし」が「あたらし」に」節、「ことばの中にならんだ音が、となりの音と席がえをする。そんなイメージで覚えてください。」の直後)。マーカーの文言:
「「あ・ら・た・し」の4枚の音のカードのうち「ら」と「た」が席がえをして「あ・た・ら・し」になる図」

本文との対応:
- 上の段「あ・ら・た・し」: 奈良時代ごろの古いことばでは、「新しい」は「あらたし」(本文20行目)。
- 下の段「あ・た・ら・し」: 平安時代のはじめごろから、「あたらし」という形で使われるようになった(本文22行目)。
- 「ら」と「た」が、くるりと場所をかえた(本文24行目)。ひとつのことばの中で音の順番が入れかわること=「音位転換(おんいてんかん)」(本文26行目)。
- となりの音と席がえをする、というイメージ(本文30行目)。

**重要(カードの文字と順番・仕組みを歪めない)**:
- **カードの文字と順番(最重要)**: 上の段は左から「あ」「ら」「た」「し」、下の段は左から「あ」「た」「ら」「し」。4列にそろえ、「あ」は1列目・「し」は4列目のまま動かない。
  「ら」は上の段で2列目→下の段で3列目、「た」は上の段で3列目→下の段で2列目。
- 動くのは「ら」と「た」の**2枚だけ**。「あ」「し」には矢印を付けない。
- 同じ文字のカードは上下で同じ色(「ら」=テラコッタ、「た」=淡ティール)にして、どのカードがどこへ動いたかを色で追えるようにする。
- 下の段は「あたらし」(平安時代の形)で、今の「あたらしい」ではない。下の段に「い」のカードを足さない。
- カードに濁点は1つも無い(「た」を「だ」にしない)。「新」の漢字・「あたら(おしい)」・「新た(あらた)」は描かない(本文34・40〜44行目の話はマーカーの範囲外)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture for children that shows four sound cards trading seats inside one word. It is not a technical chart: there are no axes, no grids, no tables, no numbers and no sentences of explanation anywhere.

At the very top of the image, centered, write 「音位転換(おんいてんかん)」 in bold dark brown.

Below this title, draw two rows of letter cards, an upper row and a lower row, with a large empty gap between the two rows, about one and a half times the height of a card. Each row has exactly four letter cards side by side in one straight horizontal line with small equal gaps. The four cards of the lower row are placed exactly below the four cards of the upper row, so that the eight cards line up in four columns. The cards take up the middle and right part of the image; the left part of the image, about one third of the width, is kept for the row labels.

In the upper row, from left to right, the four cards are 「あ」「ら」「た」「し」. To the left of the upper row, vertically centered on it, write the label 「奈良時代ごろ」 in dark brown.

In the lower row, from left to right, the four cards are 「あ」「た」「ら」「し」. To the left of the lower row, vertically centered on it, write the label 「平安時代のはじめごろから」 in dark brown. The lower row has exactly four cards; do not add a fifth card.

So 「あ」 stays in the first column and 「し」 stays in the fourth column in both rows, while 「ら」 and 「た」 have traded places: 「ら」 is in the second column in the upper row and in the third column in the lower row, and 「た」 is in the third column in the upper row and in the second column in the lower row. The upper row reads あらたし and the lower row reads あたらし, and both are correct exactly as written; do not change either row into the other or into any other word.

Colors of the cards: both 「ら」 cards, the one in the upper row and the one in the lower row, have a terracotta orange (#e08454) fill. Both 「た」 cards have a light teal (#92b5ab) fill. The 「あ」 cards and the 「し」 cards have a cream fill. Every card has a dark brown outline and a dark brown character.

In the gap between the two rows, draw exactly two thick straight arrows that cross each other in an X shape. The first arrow is terracotta orange with a dark brown outline: it starts at the bottom middle of the upper 「ら」 card in the second column, goes down and to the right, and ends with its arrowhead touching the top middle of the lower 「ら」 card in the third column. The second arrow is deep teal (#3a6960) with a dark brown outline: it starts at the bottom middle of the upper 「た」 card in the third column, goes down and to the left, and ends with its arrowhead touching the top middle of the lower 「た」 card in the second column. Both arrows point downward, from the upper row to the lower row. There are no arrows and no lines under the 「あ」 cards or the 「し」 cards. To the right of the fourth column, at the height of the middle of the gap between the rows, write the small label 「席がえ」 in dark brown.

Dakuten: none of the eight cards has a dakuten or a small circle mark; 「あ」「ら」「た」「し」 stay exactly as written, and in particular 「た」 never becomes 「だ」 and 「し」 never becomes 「じ」. In the labels, only 「ご」 in 奈良時代ごろ, 「ご」 in はじめごろから, 「じ」 in はじめ and 「が」 in 席がえ have a dakuten; no other kana in the labels has a dakuten.

Keep a clear empty margin above the title, below the lower row and at the left and right edges, about one twentieth of the image height, so that no text, card or arrow touches or is cut off by the edges. Labels must not overlap the cards or the arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Straight lines must be truly straight, and all positions and sizes must follow this prompt exactly. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, gray, black, red, pink, yellow, green or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or words other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, sad or mocking. Do not draw any people, children, silhouettes, human faces, eyes, mouths, hands or human bodies anywhere in the image, and never give a card, a letter or any other thing a face. Never draw anything that makes fun of how someone speaks or marks something as right or wrong: no laughing faces, no cross marks, no check marks, no circles or stars for right or wrong, no red marks, no sweat drops, no warning signs, and no question marks or exclamation marks except the one question mark inside the title when this prompt asks for a title. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly character by character as given in this prompt. Some words in this prompt are intentionally different from the usual words, because this picture is about sounds that changed places inside a word; never correct, fix, reorder, add, remove or replace any character, and keep every character exactly in the order given. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ベ; draw a dakuten only on the characters that have one in the text given in this prompt, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a letter card, draw it as a square tile with softly rounded corners and a dark brown outline, holding exactly one large character in its center, and all letter cards in the same image have exactly the same size. Do not draw books, dictionaries, maps, calendars, flowers, birds, speech bubbles, musical notes or anything else that this prompt does not ask for. In this image there are exactly eight letter cards, four in each row, and no other pictures; do not draw the kanji 新 anywhere.

The only text allowed in the image is the following, each written exactly once: the title 「音位転換(おんいてんかん)」, whose parentheses may be drawn narrow or full width, the labels 「奈良時代ごろ」, 「平安時代のはじめごろから」 and 「席がえ」, and on the cards, exactly these hiragana in this order: in the upper row 「あ」「ら」「た」「し」, and in the lower row 「あ」「た」「ら」「し」. The arrows are drawn shapes, not text. Do not draw any other text, letters, English words, romaji, numbers, color codes, labels, logos or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **カードの文字と順番を1枚ずつ確認する(最重要)**: 上の段が左から「あ・ら・た・し」、下の段が左から「あ・た・ら・し」か。
  - 上下の段が同じ並びになっていないか(生成AIが「あたらし」にそろえてしまう、または両方を「あらたし」にしてしまう取り違えに注意)。
  - 文字そのものが化けていないか(「ら」が「う」「ち」「る」に、「た」が「な」「だ」に、「し」が「じ」「レ」に、「あ」が「お」「め」に化けていないか)。
  - カードが上下とも**ちょうど4枚**か(下の段に「い」を足して「あたらしい」にしていないか)。カードに濁点・半濁点が付いていないか。
- **色と矢印の対応(最重要)**: 「ら」のカードが上下ともテラコッタ、「た」のカードが上下とも淡ティールか(色が文字と入れちがっていないか)。
  テラコッタの矢印が上の「ら」(2列目)→下の「ら」(3列目)、ディープティールの矢印が上の「た」(3列目)→下の「た」(2列目)で、X字に交差しているか。
  矢じりが2本とも下の段を向いているか。「あ」「し」に矢印・線が付いていないか。上下の4列がそろっているか。
- ラベルの対応: 「奈良時代ごろ」が上の段(あらたし)の左、「平安時代のはじめごろから」が下の段(あたらし)の左にあるか(取り違えていないか)。「席がえ」が2つの段のあいだの右にあるか。
- 文字(音位転換/おんいてんかん/奈良時代ごろ/平安時代のはじめごろから/席がえ)が崩れていないか(「転」「換」「奈」「良」「安」「席」の字形、
  「ごろ」「はじめ」「席がえ」の濁点に注意)、端で切れていないか。「新」の漢字・「い」のカード・英字・ローマ字(「atarashi」等)・数字・色コードが紛れ込んでいないか。
- 人物・顔・いす・教室・本が描かれていないか。白・灰色・青など、パレット外の色が使われていないか。
- **カードの文字・順番・色・矢印のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (この図は角丸の正方形8枚・直線の矢印2本・文字だけなので、座標計算で正確に描ける。4列のカードの中心 x 座標を上下で共通にし、
  矢印は上の段のカードの下辺中央から下の段のカードの上辺中央へ引く。文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: 入れかわる2つの音は、のばすと同じ「あー」「おー」「えー」(`illustrations/oni-henkan-02.png`)

本文該当箇所: 116行目の📎(「どうして音は席がえするの?」節、「「エレベーター」の「レ」と「ベ」も、どちらも「えー」ですね。」の直後)。マーカーの文言:
「「からだ→かだら」「とうもろこし→とうもころし」「エレベーター→エベレーター」で、入れかわる2つの音と、その共通の母音「あ」「お」「え」を色分けして示す図」

本文との対応:
- 3つの例は本文100行目(「からだ」→「かだら」、「とうもろこし」→「とうもころし」、「エレベーター」→「エベレーター」)。
- 「からだ」の「ら」と「だ」は、のばすとどちらも「あー」(本文112行目)。「とうもろこし」の「ろ」と「こ」は、どちらも「おー」(本文112行目)。
  「エレベーター」の「レ」と「ベ」も、どちらも「えー」(本文114行目)。母音の説明は本文106〜110行目(「か」をのばすと「かあー」と最後に「あ」が残る)。
- 見出しは本文98行目「手がかりのひとつが、小さい子の言いまちがいです。」から「小さい子の言いまちがい」とした。

**重要(カードの文字と順番・一般化しすぎない)**:
- **カードの文字と順番(最重要)**: 各段の左右のことばを1枚ずつ指定している。色を付けるのは、入れかわる2枚だけ:
  - 上の段: 左「か・**ら**・**だ**」→ 右「か・**だ**・**ら**」(2・3枚目。テラコッタ)。札「あー」。
  - 中の段: 左「と・う・も・**ろ**・**こ**・し」→ 右「と・う・も・**こ**・**ろ**・し」(4・5枚目。淡ティール)。札「おー」。
  - 下の段: 左「エ・**レ**・**ベ**・ー・タ・ー」→ 右「エ・**ベ**・**レ**・ー・タ・ー」(2・3枚目。ディープティール地+クリームの文字)。札「えー」。
  - 「ー」(長音符)も1枚のカードにする(1文字1枚のきまりをそろえるため)。横書きなので横棒。
- 色を付けるのは本文が名指しした2つの音だけ。「からだ」の「か」、「とうもろこし」の「も」も母音は同じ段だが、本文は扱っていないので色を付けない。
- **一般化しすぎない**: 見出しで「小さい子の言いまちがい」に範囲を限り、「音位転換は同じ母音どうしで起こる」「いつも」「かならず」のような決まりの文は描かない。
  「母音」「寺尾」等の文字も描かない(母音の説明は本文が受け持つ。図は「のばすと」+「あー」「おー」「えー」だけで、本文108〜114行目の言い方に合わせる)。
- **からかう表現を描かない**: 左右のことばに正誤の印(○×・チェック・赤字・「まちがい」の札)を付けない。左右をつなぐ矢印は無地のダークブラウン1本。人物・顔・笑う表情を描かない。
- 濁点があるのは「だ」(上の段の左右で2枚)と「ベ」(下の段の左右で2枚)と、見出しの「が」だけ。「タ」を「ダ」に、「か」を「が」に、「こ」を「ご」にしない。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly word-card picture for children, not a worksheet: there are no grids, no tables, no axes, no numbers and no sentences of explanation anywhere.

At the very top of the image, centered, write 「小さい子の言いまちがい」 in bold dark brown.

Below this title, there are three horizontal bands stacked from top to bottom with clear equal gaps between them and no lines between them. Every band has the same layout from left to right: a word made of letter cards on the left, then one plain dark brown arrow pointing to the right, then the changed word made of letter cards, and at the right end one rounded tag. All letter cards in the image are the same size, small enough that six cards, the arrow, six more cards and the tag fit in one band across the width of the image. In every band, the left word starts at the same left position, the arrow is at the same position, the right word starts at the same position, and the three tags line up in one column at the right end. Just above the top tag, write the small label 「のばすと」 in dark brown.

In each band, exactly two neighboring cards in the left word and the same two sounds in the right word are colored; these are the two sounds that traded places. In each band, the two colored cards of the left word, the two colored cards of the right word and the tag all have the same fill color. All other cards have a cream fill. Every card has a dark brown outline. Above the two colored cards of the left word only, draw one small dark brown curved arrow with an arrowhead at each end, arching over the two cards, to show that these two cards trade places.

In the top band, the left word has exactly three cards: 「か」「ら」「だ」. The right word has exactly three cards: 「か」「だ」「ら」. Both three-card words start at the same left positions as the six-card words in the bands below, leaving empty space after them. The colored cards are the second and third cards of each word, 「ら」「だ」 on the left and 「だ」「ら」 on the right, with a terracotta orange (#e08454) fill and dark brown characters. The tag at the right end of the top band has a terracotta orange fill and holds the text 「あー」 in dark brown.

In the middle band, the left word has exactly six cards: 「と」「う」「も」「ろ」「こ」「し」. The right word has exactly six cards: 「と」「う」「も」「こ」「ろ」「し」. The colored cards are the fourth and fifth cards of each word, 「ろ」「こ」 on the left and 「こ」「ろ」 on the right, with a light teal (#92b5ab) fill and dark brown characters. The tag at the right end of the middle band has a light teal fill and holds the text 「おー」 in dark brown.

In the bottom band, the cards are katakana. The left word has exactly six cards: 「エ」「レ」「ベ」「ー」「タ」「ー」. The right word has exactly six cards: 「エ」「ベ」「レ」「ー」「タ」「ー」. Each 「ー」 card holds one long horizontal stroke, the katakana long vowel mark, drawn horizontally across the middle of the card. The colored cards are the second and third cards of each word, 「レ」「ベ」 on the left and 「ベ」「レ」 on the right, with a deep teal (#3a6960) fill and cream characters. The tag at the right end of the bottom band has a deep teal fill and holds the text 「えー」 in cream.

The right words 「かだら」「とうもころし」「エベレーター」 are intentionally different from the usual words; they are correct exactly as written. Do not correct them into 「からだ」「とうもろこし」「エレベーター」, and do not change the left words 「からだ」「とうもろこし」「エレベーター」 either. The left word and the right word in each band must be different, exactly as listed above.

Dakuten: on the cards, only 「だ」, which appears once in each word of the top band, and 「ベ」, which appears once in each word of the bottom band, have a dakuten. 「か」 never becomes 「が」, 「こ」 never becomes 「ご」, 「と」 never becomes 「ど」, 「し」 never becomes 「じ」, and 「タ」 never becomes 「ダ」. 「ら」「う」「も」「ろ」「エ」「レ」 have no dakuten and no small circle mark. In the text outside the cards, only 「が」 in the title and 「ば」 in のばすと have a dakuten; 「あー」「おー」「えー」 have none.

Do not mark either word as right or wrong: no circles, crosses, check marks, stars, red marks or extra words next to any word, and the arrow between the two words is one plain dark brown arrow. Keep a clear empty margin above the title, below the bottom band and at the left and right edges, about one twentieth of the image height, so that no text, card, arrow or tag touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Straight lines must be truly straight, and all positions and sizes must follow this prompt exactly. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, gray, black, red, pink, yellow, green or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or words other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, sad or mocking. Do not draw any people, children, silhouettes, human faces, eyes, mouths, hands or human bodies anywhere in the image, and never give a card, a letter or any other thing a face. Never draw anything that makes fun of how someone speaks or marks something as right or wrong: no laughing faces, no cross marks, no check marks, no circles or stars for right or wrong, no red marks, no sweat drops, no warning signs, and no question marks or exclamation marks except the one question mark inside the title when this prompt asks for a title. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly character by character as given in this prompt. Some words in this prompt are intentionally different from the usual words, because this picture is about sounds that changed places inside a word; never correct, fix, reorder, add, remove or replace any character, and keep every character exactly in the order given. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ベ; draw a dakuten only on the characters that have one in the text given in this prompt, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a letter card, draw it as a square tile with softly rounded corners and a dark brown outline, holding exactly one large character in its center, and all letter cards in the same image have exactly the same size. Do not draw books, dictionaries, maps, calendars, flowers, birds, speech bubbles, musical notes or anything else that this prompt does not ask for. In this image there are exactly thirty letter cards, six in the top band and twelve in each of the other two bands, three tags, and no other pictures such as a body, a corn cob or an elevator.

The only text allowed in the image is the following: the title 「小さい子の言いまちがい」 and the label 「のばすと」, each written exactly once; the tags 「あー」「おー」「えー」, each written exactly once; and on the cards, exactly these characters in this order: in the top band 「か」「ら」「だ」, then 「か」「だ」「ら」; in the middle band 「と」「う」「も」「ろ」「こ」「し」, then 「と」「う」「も」「こ」「ろ」「し」; in the bottom band 「エ」「レ」「ベ」「ー」「タ」「ー」, then 「エ」「ベ」「レ」「ー」「タ」「ー」. The arrows are drawn shapes, not text. Do not draw any other text, letters, English words, romaji, numbers, color codes, labels, logos or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **カードの文字と順番を1枚ずつ確認する(最重要)**: 上の「重要」の表と1枚ずつ照合する。特に、
  - 右のことばが“直されて”いないか: 上の段の右が「か・だ・ら」(「か・ら・だ」になっていないか)、中の段の右が「と・う・も・こ・ろ・し」(「とうもろこし」になっていないか)、
    下の段の右が「エ・ベ・レ・ー・タ・ー」(「エレベーター」になっていないか)。左右が同じことばになっていないか。
  - 左のことばが逆に入れかえられていないか(左が「かだら」等になって、左右がそっくり入れかわっていないか)。
  - カードの枚数が上の段 3・3、中の段 6・6、下の段 6・6(計30枚)か。「ー」のカードが抜けて5枚になっていないか、「ー」が縦棒・漢字の「一」より短い点などに化けていないか。
  - 文字そのものが化けていないか(「ろ」が「る」に、「こ」が「て」「に」に、「し」が「レ」に、「ら」が「う」に、「も」が「ま」に、「レ」が「し」に、「ベ」が「べ」〈ひらがな〉や「ペ」に、
    「タ」が「夕」「ダ」に化けていないか)。濁点があるのは「だ」2枚と「ベ」2枚だけか。
- **色の対応(最重要)**: 色の付いたカードが、上の段=「ら」「だ」(テラコッタ)、中の段=「ろ」「こ」(淡ティール)、下の段=「レ」「ベ」(ディープティール地にクリームの文字)の**各ことば2枚ずつだけ**か。
  色が入れかわる2枚以外(「か」「も」「ー」等)に付いていないか。右はしの札が同じ段のカードと同じ色で、上から「あー」「おー」「えー」の順か(段との取り違えが無いか)。
  左のことばの色付き2枚の上に、両はしに矢じりのある弧の矢印が1本ずつあるか。
- **一般化・からかいの表現が無いか(最重要)**: 「同じ母音」「いつも」「かならず」等の決まりの文、「母音」の文字が描かれていないか。○×・チェック・赤い印・「まちがい」の札・笑う顔・人物が描かれていないか。
- 文字(小さい子の言いまちがい/のばすと/あー/おー/えー)が崩れていないか(「言」の字形、「まちがい」「のばすと」の濁点に注意)、端で切れていないか。
  「ー」が「一」「—」「~」に見えても横棒なら許容。英字・ローマ字(「karada」等)・数字・色コード・からだ/とうもろこし/エレベーターの絵が紛れ込んでいないか。
- 白・灰色・赤・黄など、パレット外の色が使われていないか(ディープティールのカードの文字がクリームで読めるか)。
- **カードの文字・順番・色・枚数のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (この図は角丸の正方形30枚・矢印・札・文字だけなので、座標計算で正確に描ける。6枚分の枠の x 座標を3段で共通にし、上の段の3枚は左に寄せる。
  文字は IPAゴシックで描く〈「ー」も IPAゴシックの長音符を使う〉。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1・2は横1200px前後(16:9、1200×675px)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/oni-henkan.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/oni-henkan-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/oni-henkan-02.png').size)"
  ```
  (この文書の作成時点〈2026-12-18〉、この環境の `python3`〈3.11〉では PIL の読み込みが ImportError になった。その場合は `python3.12` で同じコマンドを実行する。)
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすとカードが正方形でなくなるため)
- [ ] **カバー(最重要): かぎかっこ5組(「あたらしい」「あらたし」「からだ」「かだら」「音位転換」)が各行に1組ずつ、欠けずに描かれているか。「あらたし」「かだら」が「あたらし」「からだ」に“直されて”いないか**
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「「あたらしい」は、むかし「あらたし」だった? 小さい子が「からだ」を「かだら」と言うのも、音が席がえする「音位転換」」・58字、空白除き57字)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、カード・矢印がパネルからはみ出していないか確認
- [ ] **イラスト1(最重要): 上の段が「あ・ら・た・し」、下の段が「あ・た・ら・し」で、4枚ずつ。「ら」=テラコッタ、「た」=淡ティールが上下でそろい、交差する矢印が「ら」2列目→3列目・「た」3列目→2列目か**
- [ ] **イラスト2(最重要): 3段の左右のことば(からだ→かだら/とうもろこし→とうもころし/エレベーター→エベレーター)がカード1枚ずつ指定どおりで、右のことばが“直されて”いないか。色付きのカードが入れかわる2枚だけで、札が「あー」「おー」「えー」の順か**
- [ ] イラスト2: 「同じ母音どうしで起こる」のような決まりの文や「母音」の文字が描かれていないか(本文の「子どもの言いまちがいの研究の結果」を図で一般化していないか)
- [ ] 濁点を1文字ずつ拡大して確認: カバーは6文字(だった・子が・からだ・かだら・音が・席がえ)、イラスト1はカードに無し(ラベルの「ご」「じ」「が」のみ)、イラスト2はカードの「だ」2枚・「ベ」2枚と見出しの「が」・ラベルの「ば」のみ
- [ ] 崩れが再生成でも直らない場合は、PIL+IPAゴシックで作図し直す(イラスト1・2は図全体、カバーはタイトルの焼き込みかパネル内)
- [ ] 日本語テキスト(タイトル・カード・ラベル)が崩れていないか拡大して確認(「転」「換」「席」「奈」「言」の字形、小さい「っ」、「ー」のカード)
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「dakuten」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] 全画像共通: 人物・シルエット・顔(カードの顔を含む)・笑う表情・○×・チェック・赤い印・「?」「!」(カバーのタイトル内の「?」を除く)が描かれていないか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(白・灰色・赤・青が使われていないか)
- [ ] 本文にない数値・固有名詞、マーカー範囲外の例(数字・寺尾・神永・チョーサー・デジタル大辞泉・国立国語研究所・新・山茶花・さざんか・だらしない・ふいんき・bird・ask 等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/oni-henkan.png` /
`illustrations/oni-henkan-01.png`(「あ・ら・た・し」の「ら」と「た」が席がえをして「あ・た・ら・し」になる図)/
`illustrations/oni-henkan-02.png`(からだ→かだら/とうもろこし→とうもころし/エレベーター→エベレーター の入れかわる2つの音と、のばすと同じ「あー」「おー」「えー」の色分け)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/oni-henkan-01.png` … `articles/oni-henkan.md` 32行目の📎(「「あらたし」が「あたらし」に」節、「ことばの中にならんだ音が、となりの音と席がえをする。そんなイメージで覚えてください。」の直後)
- `illustrations/oni-henkan-02.png` … `articles/oni-henkan.md` 116行目の📎(「どうして音は席がえするの?」節、「「エレベーター」の「レ」と「ベ」も、どちらも「えー」ですね。」の直後)
