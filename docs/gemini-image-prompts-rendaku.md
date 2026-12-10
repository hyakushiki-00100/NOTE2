# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は整形前の下書きの行番号。画像の挿入位置は `articles/rendaku.paste-guide.md` を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「「本棚」は「ほんだな」なのに、「春風」はなぜ「はるがぜ」にならないの?」(`articles/rendaku.md`)用イラスト一式
**確定タイトル**: 「「本棚」は「ほんだな」なのに、「春風」はなぜ「はるがぜ」にならないの? 「ライマンの法則」、答えは「かぜ」の中にある」(58字。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・ライデンフロスト効果 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・ローマ字・数字・色コードを禁止している。
- **この記事は文字(ひらがな・濁点)そのものが図の主役。**生成AIは日本語の文字、特に濁点「゛」の有無を間違えやすいため、
  - 描く文字を最小限にしている(イラスト1はひらがなのタイル+ラベル2つ、イラスト2はタイル5枚+短いラベル4つ)。
  - **1文字ずつ濁点の有無を明記**している(例: 「ほんだな」の「だ」は濁点あり、「はるかぜ」の「か」は濁点なし・「ぜ」は濁点あり)。
  - カバーのタイトルは**わざと「はるがぜ」(「が」に濁点あり)と書く**。イラスト1・2の「はるかぜ」(「か」に濁点なし)と逆なので、
    プロンプト内で「タイトルの『はるがぜ』は意図的な表記なので直さない」と明記している。
  - 1文字1枚のタイルにして、タイルごとに文字を指定している(文字列のまま渡すより、1文字ずつの取り違えを確認しやすい)。
  - 濁点は(擬人化キャラクターも含めて)テラコッタオレンジで描かせ、どこに濁点があるかを色で目立たせている。
  - 確認ポイントの**最重要**を「濁点の有無を1文字ずつ確認」にし、崩れた場合はタイルの文字だけを PIL で描き直す手順を書いている。
- 「てんてん」を擬人化したキャラクター(以下「てんてんキャラ」)は、**濁点「゛」の2本の線そのものの形**にしている
  (ふっくらした2本の短い線が右に少し傾いて並ぶ。それぞれに点の目と小さな笑顔。足・服・髪は無し)。
  「てんてんキャラ1人=2本1組」と定義し、匹数の取り違えを防いでいる。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の絵との非重複を明記している。
  絵は右側の2枚のパネルの内側に収め、タイトル領域(左側)にはみ出さないようにしている。
- 画像内に数字を描く必要が無いため、プロンプト本文にもアラビア数字を一切書いていない(比率・割合もすべて英単語)。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(ライマンの肖像・子ども・手も含む)。地図・年号・カレンダー・文字の書かれた本も描かない。
- 本文にない数値・固有名詞は描かない。本文中の固有名詞(ライマン本人・開拓使・北海道・賀茂真淵・本居宣長・バンス・国立国語研究所・
  筑波大学)や年(1894年・2015年)も**画像には入れない**。カバーの「ライマンの法則」はタイトルの一部なので例外として描く
  (タイトル以外の場所には描かない)。
- **「必ずそうなる」と読める表現を入れない。**「ぜったい」「かならず」「100%」などの文字は描かない。
  本文42行目のとおりライマンの法則は「たいていそうなる」という傾向であり、例外(なわばしご)もある。
- イラスト2の通せんぼは本文44〜46行目の**例え**なので、「たとえると」のタグを付けて、例えであることを画像の中でも示す。
- てんてんキャラは怒った顔・けんか・ぶつかり合い・痛そうな様子にしない(通せんぼは「やさしく止める」表現にする)。
- 配色はブランドの4色パレット(`CLAUDE.md`「配色」節: クリーム `#FBF3E4`・テラコッタ `#E08454`/陰影 `#BF673C`・
  ディープティール `#3A6960`/淡色 `#92B5AB`・ダークブラウン `#483628`)の範囲内。桜の花びらのピンクなど新しい色は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/rendaku.png`、1280×670) | ✅ 生成・保存済み。画像編集なし(生成画像は1398×736で、縦横比をそろえるため上下2ピクセルずつ切り落としてから1280×670に縮小)。タイトルは5行・一字一句一致、濁点5文字(だ・ぜ・が・ぜ・ぜ)を拡大して確認。てんてんキャラは各パネル1人、花びらはクリームとテラコッタ |
| 解説イラスト1(`illustrations/rendaku-01.png`、「ほん」+「たな」→「ほんだな」と「はる」+「かぜ」→「はるかぜ」の言葉ブロック) | ✅ 生成・保存済み。画像編集なし。タイル2・2・4枚×2段、濁点は「だ」と「ぜ」(2か所)だけで、「た」「か」に濁点が無いことを拡大して確認。丸印は下段2番目のブロックの「ぜ」の濁点だけを囲む |
| 解説イラスト2(`illustrations/rendaku-02.png`、「かぜ」の中の「てんてん」が入り口で通せんぼする例えの図+「なふだ」) | ✅ 生成・保存済み。画像編集なし。入り口は「か」の側、通せんぼ役は部屋の中で入り口と「か」の間、外の1人は入り口の外で止まっている。「か」「ふ」に濁点なし、「ぜ」「だ」に濁点あり。「ここにも」の矢印の先は「だ」のタイルの上で、濁点の真上よりわずかに左 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, yellow, red, blue or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, angry, sad or painful. Do not draw any people, human faces, hands or human bodies anywhere in the image, and do not draw portraits, maps, calendars, dates or books with writing on them. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly as given in this prompt. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ぜ. Draw a dakuten only on the characters where this prompt says it is present, never leave out a dakuten where this prompt says it is present, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a dakuten mascot, draw it as a small cute pair of twins shaped exactly like the dakuten mark: two short, plump, rounded strokes standing close together side by side and leaning slightly to the right, like two little teardrops, in terracotta orange (#e08454) with a dark brown outline. Each of the two strokes has two tiny dot eyes and a small gentle smile, and may have tiny stubby arms, but there are no legs, no other body parts, no clothes, no hats and no hair, so that the two-stroke dakuten shape stays clearly recognizable. One dakuten mascot always means one such pair of two strokes. No dakuten mascot ever looks angry, scared or hurt, and dakuten mascots never fight or crash into each other.
```

色の使い分け(3枚で統一): 背景=クリーム、文字タイル=クリーム地+ダークブラウンの枠と文字、**濁点・てんてんキャラ=テラコッタオレンジ**、
「濁った」タイルの枠=テラコッタ、「濁らない」タイル=淡いティール地+ディープティールの枠、印の丸・矢印・タグ=ディープティール、
カバーの本棚=テラコッタ+陰影色、本の背表紙=ティール系とクリーム(文字なし)、パネル=淡いティール、線・文字=ダークブラウン。

---

## 1. 記事カバー(`covers/rendaku.png`, 1280×670)

本文冒頭のフック(「本棚」は「ほんだな」と濁るのに、「春風」は「はるがぜ」にならない)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが58字と長いため5行に分け、**左側にタイトル、右側に上下2枚のパネル**
(上=本棚の上に乗ったてんてんキャラ/下=春風を横から見ているてんてんキャラ)の左右レイアウトにする。

**注意**:
- 絵は右側の2枚のパネルの**内側だけ**に描き、タイトル領域にはみ出さない。パネルの中には文字を描かない(本の背表紙も無地)。
- タイトル以外の文字(「ほんだな」「はるかぜ」のラベル等)は描かない。カバーの文字はタイトルだけにして、文字崩れの確率を下げる。
- **タイトル中の「はるがぜ」は「が」に濁点ありが正しい**(「なぜ『はるがぜ』にならないの?」という問いなので)。イラスト1・2とは逆。
- 春風の花びらは桜を思わせる小さな丸い形にするが、色はピンクにせずクリームとテラコッタにする。

```
A wide horizontal illustration with an aspect ratio of about one point nine to one, like a wide banner, with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw two rounded rectangle panels stacked one above the other with a small gap between them, each with a light teal (#92b5ab) fill and a thick dark brown outline. Both panels stay completely inside the image, with a clear margin from the top, bottom and right edges.

In the upper panel, draw one small, simple wooden bookshelf in terracotta orange (#e08454) with its shadow tone (#bf673c), with two shelves holding neat rows of plain books in deep teal, light teal and cream. The book spines are completely blank, with no letters, titles, numbers or patterns. On top of the bookshelf sits one happy dakuten mascot, smiling, as if it has happily joined the bookshelf.

In the lower panel, draw a gentle spring breeze: three or four soft, curving swirl lines in cream and deep teal (#3a6960) flowing from left to right across the panel, carrying a few small round flower petals in cream and terracotta orange. Near the left end of the lower panel, standing beside the breeze but not inside it, draw one dakuten mascot that looks at the breeze with a small curious tilt of its head and a gentle smile.

There are exactly two dakuten mascots in the whole image, one in each panel, and both stay completely inside their panels. Do not draw trees, branches, whole flowers, people, hands, labels or any letters inside the panels.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
「本棚」は「ほんだな」なのに、
「春風」はなぜ
「はるがぜ」にならないの?
「ライマンの法則」、
答えは「かぜ」の中にある
The full title is 「「本棚」は「ほんだな」なのに、「春風」はなぜ「はるがぜ」にならないの? 「ライマンの法則」、答えは「かぜ」の中にある」 and every character must match it exactly, with no characters added, removed or changed. The title contains eight pairs of Japanese corner brackets 「」, and every one of them must be drawn. The question mark may be drawn either narrow or full width.

Dakuten in the title: exactly five kana in the title have a dakuten. They are 「だ」 in ほんだな, 「ぜ」 in なぜ, 「が」 and 「ぜ」 in はるがぜ, and 「ぜ」 in かぜ. The title intentionally writes はるがぜ with 「が」 that has a dakuten, because the title asks why the word is not read that way; keep 「が」 exactly as written and do not change it to 「か」. In the last line, 「か」 in かぜ has no dakuten. No other kana in the title has a dakuten or a small circle mark; in particular 「ほ」「ん」「な」「の」「に」「は」「る」「ら」「い」「え」「あ」 and the katakana 「ラ」「イ」「マ」「ン」 have none.

Choose a font size so that the longest line, the first line with fifteen characters, fits within the left area without touching the panels; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panels must not overlap, and no bookshelf, breeze, petal or dakuten mascot may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, yellow, red, blue or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, angry, sad or painful. Do not draw any people, human faces, hands or human bodies anywhere in the image, and do not draw portraits, maps, calendars, dates or books with writing on them. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly as given in this prompt. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ぜ. Draw a dakuten only on the characters where this prompt says it is present, never leave out a dakuten where this prompt says it is present, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a dakuten mascot, draw it as a small cute pair of twins shaped exactly like the dakuten mark: two short, plump, rounded strokes standing close together side by side and leaning slightly to the right, like two little teardrops, in terracotta orange (#e08454) with a dark brown outline. Each of the two strokes has two tiny dot eyes and a small gentle smile, and may have tiny stubby arms, but there are no legs, no other body parts, no clothes, no hats and no hair, so that the two-stroke dakuten shape stays clearly recognizable. One dakuten mascot always means one such pair of two strokes. No dakuten mascot ever looks angry, scared or hurt, and dakuten mascots never fight or crash into each other.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, romaji, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- **濁点の有無を1文字ずつ確認する(最重要)**: 濁点があるのは「ほんだな」の「だ」/「なぜ」の「ぜ」/「はるがぜ」の「が」と「ぜ」/「かぜ」の「ぜ」の**5文字だけ**。
  - 「はるがぜ」の「が」に濁点が**ある**か(AIが「はるかぜ」に“直して”いないか)。
  - 5行目「かぜ」の「か」に濁点が**無い**か。「ほ」「ん」「な」「は」「る」「ラ」「イ」「マ」「ン」等に余計な濁点・半濁点(゜)が付いていないか。
  - 「だ」が「た」に、「ぜ」が「せ」に化けていないか。
- タイトルが指定どおり5行(「本棚」は「ほんだな」なのに、/「春風」はなぜ/「はるがぜ」にならないの?/「ライマンの法則」、/答えは「かぜ」の中にある)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「棚」「春」「風」「法則」「答」の字形崩れ、かぎかっこ「」8組の欠落、「ライマン」が「ライマソ」等に化けていないかに特に注意)。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。本棚・風・花びら・てんてんキャラがタイトル側にはみ出していないか。
- てんてんキャラが**ちょうど2人**(上のパネルに1人・下のパネルに1人)で、それぞれ「゛」の2本線の形に見えるか。足・服・髪が付いて濁点に見えなくなっていないか。
- 本の背表紙が無地か(文字・数字・ロゴが描かれていないか)。花びらがピンクになっていないか。人物・手が描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- **タイトルの濁点・文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシック等の日本語フォントで5行を描く。この環境には IPAGothic がインストール済み)。

---

## 2. 解説イラスト1: 「ほんだな」と「はるかぜ」の言葉ブロック(`illustrations/rendaku-01.png`)

本文該当箇所: 28行目の📎(「くっつくと『てんてん』がつく言葉」節の末尾)。要旨:
- 上段: 「ほん」+「たな」→「ほんだな」。つなぎ目の「た」に「てんてん」がついて「だ」になる(本文6行目・26行目)。
- 下段: 「はる」+「かぜ」→「はるかぜ」。「か」は濁らないまま(本文10行目)。
- 下段の「かぜ」ブロックの「ぜ」の「てんてん」に印(丸)をつける(次の節の34行目「2文字目の『ぜ』に、もう『てんてん』がついていますね」への伏線)。

**文字ごとの濁点の有無(このイラストに出てくる全文字)**:
- 上段: 「ほ」なし/「ん」なし/「た」なし(左から2番目のブロック)/「な」なし/結合後の「だ」**あり**(結合後ブロックの3文字目)
- 下段: 「は」なし(半濁点「゜」も無し)/「る」なし/「か」**なし**(2番目のブロックでも結合後ブロックでも)/「ぜ」**あり**(2番目のブロックと結合後ブロックの2か所とも)
- ラベル: 「にごる」= に(なし)・ご(**あり**)・る(なし)/「にごらない」= に(なし)・ご(**あり**)・ら(なし)・な(なし)・い(なし)

**重要(内容面)**:
- 「にごる」「にごらない」のラベルは本文の「濁る」(22〜24行目)に合わせた。小学生向けにひらがなにしている。
- 「ぜ」の濁点の印には説明ラベルを付けない(文字を増やさないため。理由は直後の本文30〜40行目が説明する)。
- てんてんキャラはこの図には出さない(文字タイルの濁点と混同させないため)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly word-block picture for children, not a worksheet: there are no grids, no tables, no axes and no sentences of explanation anywhere.

The picture shows two rows of word blocks, one upper row and one lower row, with the same layout, and a clear gap between the two rows. Every word block is made of square letter tiles with softly rounded corners, placed side by side and touching each other, and each tile holds exactly one large hiragana character in dark brown, centered in the tile. All tiles in the image have the same size. Unless this prompt says otherwise, a tile has a cream fill and a dark brown outline. In each row, from left to right, there is a block of two tiles, then one bold dark brown plus sign, then another block of two tiles, then one bold deep teal (#3a6960) arrow pointing to the right, and then a block of four tiles that shows the joined word. The two rows are aligned so that their blocks, plus signs and arrows line up vertically.

In this image, every dakuten on a tile is drawn in terracotta orange (#e08454) instead of dark brown so that it stands out, while the rest of each character stays dark brown.

In the upper row, the first block has the two tiles 「ほ」「ん」, the second block has the two tiles 「た」「な」, and the joined block on the right has the four tiles 「ほ」「ん」「だ」「な」. In the upper row, the only character with a dakuten is 「だ」, the third tile of the joined block. 「た」 in the second block has no dakuten, and 「ほ」「ん」「な」 have no dakuten anywhere. The 「だ」 tile in the joined block has a cream fill with a thick terracotta orange outline to show that it changed. Directly below this 「だ」 tile, write the small label 「にごる」 in dark brown.

In the lower row, the first block has the two tiles 「は」「る」, the second block has the two tiles 「か」「ぜ」, and the joined block on the right has the four tiles 「は」「る」「か」「ぜ」. In the lower row, the only character with a dakuten is 「ぜ」, which appears twice, once as the second tile of the second block and once as the fourth tile of the joined block, and both times it has its dakuten. 「か」 has no dakuten anywhere: in the joined block it stays 「か」 and does not become 「が」. 「は」 and 「る」 have no dakuten and no small circle mark. In the joined block, the 「か」 tile has a light teal (#92b5ab) fill with a thick deep teal outline to show that it stayed the same. Directly below this 「か」 tile, write the small label 「にごらない」 in dark brown.

In the second block of the lower row, the 「か」「ぜ」 block, draw one thick deep teal circle ring around the dakuten of 「ぜ」 only, like a teacher circling something important. The ring encloses just the two dakuten strokes at the upper right of 「ぜ」, does not cover the rest of the character, and may stick out slightly beyond the tile edge. There is no other ring, circle or highlight mark anywhere in the image.

There are no dakuten mascots, animals, people or other pictures in this image. Keep a clear empty margin of about one twelfth of the image height above the upper row and below the labels of the lower row, and a clear margin at the left and right edges, so that no tile, label, plus sign or arrow touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, yellow, red, blue or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, angry, sad or painful. Do not draw any people, human faces, hands or human bodies anywhere in the image, and do not draw portraits, maps, calendars, dates or books with writing on them. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly as given in this prompt. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ぜ. Draw a dakuten only on the characters where this prompt says it is present, never leave out a dakuten where this prompt says it is present, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a dakuten mascot, draw it as a small cute pair of twins shaped exactly like the dakuten mark: two short, plump, rounded strokes standing close together side by side and leaning slightly to the right, like two little teardrops, in terracotta orange (#e08454) with a dark brown outline. Each of the two strokes has two tiny dot eyes and a small gentle smile, and may have tiny stubby arms, but there are no legs, no other body parts, no clothes, no hats and no hair, so that the two-stroke dakuten shape stays clearly recognizable. One dakuten mascot always means one such pair of two strokes. No dakuten mascot ever looks angry, scared or hurt, and dakuten mascots never fight or crash into each other.

The only text allowed in the image is the following. On the tiles, exactly these hiragana in this order: in the upper row 「ほ」「ん」, then 「た」「な」, then 「ほ」「ん」「だ」「な」; in the lower row 「は」「る」, then 「か」「ぜ」, then 「は」「る」「か」「ぜ」. Below the tiles, the two small labels 「にごる」 and 「にごらない」, each written exactly once. The plus signs and arrows are drawn shapes, not text. Do not draw any other text, letters, English words, romaji, numbers, color codes, labels, logos or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **濁点の有無を1文字ずつ確認する(最重要)**: 上の「文字ごとの濁点の有無」の表と1タイルずつ照合する。特に、
  - 上段の結合後ブロックが「ほ・ん・**だ**・な」で、「だ」に濁点が**ある**か。左から2番目のブロックの「た」に濁点が**無い**か。
  - 下段の「か」(2か所)に濁点が**無い**か(「が」に化けていないか)。「ぜ」(2か所)に濁点が**ある**か(「せ」に化けていないか)。
  - 「は」「る」「ほ」「ん」「な」に余計な濁点・半濁点(゜)が付いていないか。ラベルの「ご」に濁点があるか(「こ」になっていないか)。
- タイルの文字そのものが正しいか(「ん」が「h」や「ル」に、「る」が「ろ」に、「ほ」が「は」に、「な」が「た」に化けていないか)。タイルの枚数が上段 2・2・4、下段 2・2・4 か。
- 濁点がテラコッタで描かれているか。**印の丸が、下段2番目のブロック(「か」「ぜ」)の「ぜ」の濁点だけを囲んでいるか**(結合後ブロックの「ぜ」や「か」を囲んでいないか)。
- 「だ」タイルがテラコッタ枠、結合後の「か」タイルが淡いティール地+ディープティール枠になっているか。「にごる」が「だ」の真下、「にごらない」が「か」の真下にあるか(取り違えていないか)。
- 「+」と「→」が各段に1つずつで、左から「2文字ブロック・+・2文字ブロック・→・4文字ブロック」の順か。
- てんてんキャラ・人物・動物・方眼・表が描かれていないか。英字・ローマ字(「hon」「tana」等)・数字・色コードが紛れ込んでいないか。
- **濁点の有無やタイルの文字が再生成でも直らない場合は、タイルの文字だけを PIL で描き直す**(タイル・+・→・色分け・丸印の
  レイアウトは Gemini の出力を使い、各タイルの内側をクリーム(または淡いティール)で塗りつぶしてから、IPAゴシック等で正しい文字を描く。
  濁点はテラコッタで描き分ける必要があるため、濁点の無い字形(「た」「せ」)を描いたうえで濁点の2本線を別に描く方法が確実。
  それでもレイアウトが崩れている場合は、図全体を PIL で作図する。配色・文字はこの指示に合わせる)。

---

## 3. 解説イラスト2: 「かぜ」の中の「てんてん」が入り口で通せんぼする(`illustrations/rendaku-02.png`)

本文該当箇所: 48行目の📎(「濁らない言葉には、もう『てんてん』がいる」節の末尾)。要旨:
- 「かぜ」のブロックを部屋に見立て、入り口は「か」の側(左)にある。
- 中にいる「てんてん」(てんてんキャラ)が、入り口で両手を広げて通せんぼし、外から入ろうとする「てんてん」をやさしく止めている(本文44行目)。
- 通せんぼ役の吹き出しは「もう中にいるよ」(本文46行目「てんてんは、もう中にいるよ。入り口には来なくていいよ」の短縮)。
- 右側に小さく「なふだ」(「ふだ」の中にも「だ」という「てんてん」つきの音がある。本文36〜38行目)。

**文字ごとの濁点の有無(このイラストに出てくる全文字)**:
- 「かぜ」のタイル: 「か」**なし**/「ぜ」**あり**
- 「なふだ」のタイル: 「な」なし/「ふ」**なし**(「ぶ」にしない)/「だ」**あり**
- ラベル: 「たとえると」「入り口」「もう中にいるよ」「ここにも」は、どの文字にも濁点が無い

**重要(仕組みを歪めない)**:
- これは本文46行目のとおり「覚えやすくするための例え」なので、図全体を枠で囲み、左上に**「たとえると」のタグ**を付ける。
- 通せんぼ役のてんてんキャラは「ぜ」の濁点を表す(同じテラコッタ色で結びつける)。ただし**「ぜ」のタイルからは濁点を消さない**
  (消すと「かせ」と読めてしまい、言葉そのものが誤りになるため)。
- 外のてんてんキャラは「入り口」の前で止まっていて、「か」のタイルに触れない(「か」は濁らないまま)。
- 「ぜったい」「かならず」などの文字は入れない(ライマンの法則は傾向で、例外の「なわばしご」もあるため)。
- 「なふだ」の横には「名」「札」の漢字や、なふだ(名札)の絵は描かない(文字を増やさない)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, picture-style comparison for children that shows one idea as a friendly little scene. It is not a technical diagram: there are no numbers, no scales, no grids and no sentences of explanation anywhere.

The image has a main scene on the left, about three quarters of the width, and a small side box on the right, about one quarter of the width, with a clear gap between them.

The main scene is enclosed by one large rounded rectangle frame with a thin dark brown outline and a cream inside. On the top edge of this frame, near its left end, attach a small tab-shaped rounded label in deep teal (#3a6960) with the Japanese words 「たとえると」 written in cream, like the tab of a folder, so that it is clear that everything inside the frame is a comparison picture.

Inside the frame, in the middle, draw one word block shaped like a long, low room: a rounded rectangle with a thick dark brown outline and a cream inside. Inside this room, in its right half, stand two large square letter tiles with softly rounded corners, side by side and touching: the left tile is 「か」 and the right tile is 「ぜ」, with dark brown characters on cream tiles with dark brown outlines. 「か」 has no dakuten. 「ぜ」 has its dakuten, drawn in terracotta orange (#e08454) so that it stands out, while the rest of the character is dark brown. The left wall of the room, on the side of 「か」, has one open doorway: a gap in the outline about as tall as one tile, so that the room is open only on its left side. Directly below this doorway, outside the room, write the small label 「入り口」 in dark brown.

Inside the room, between the doorway and the 「か」 tile, stands one dakuten mascot as the guard. It faces left toward the doorway and spreads its tiny arms wide to the sides to block the doorway, like a child gently playing a blocking game; it smiles calmly and is not angry. It is the same terracotta orange as the dakuten of 「ぜ」. Above the guard, draw one rounded speech bubble with a cream fill and a thin dark brown outline, with its small pointer touching the guard, containing the short words 「もう中にいるよ」.

Outside the room, just to the left of the doorway, draw one more dakuten mascot of the same size as the visitor. It has come walking from the left toward the doorway and has stopped right in front of the guard, with a small, surprised but friendly face. Behind the visitor, on its left, draw two or three short dark brown motion lines to show that it was moving to the right. The visitor does not touch the guard, does not touch the 「か」 tile and does not enter the room. There are exactly two dakuten mascots in the whole image: the guard inside the room and the visitor outside it.

The small side box on the right is a rounded rectangle with a cream fill and a thin dark brown outline, vertically centered. Inside it, draw three small square letter tiles side by side and touching, clearly smaller than the tiles in the main scene: 「な」「ふ」「だ」, with dark brown characters on cream tiles with dark brown outlines. 「な」 has no dakuten. 「ふ」 has no dakuten: it stays 「ふ」 and does not become 「ぶ」. 「だ」 has its dakuten, drawn in terracotta orange. Above the tiles, inside the box, write the small label 「ここにも」 in dark brown, and draw one short thin dark brown arrow that starts at this label and ends with its tip just above the dakuten of 「だ」. There are no dakuten mascots in the side box.

Keep a clear empty margin above the tab, below the frame and the side box, and at the left and right edges, so that no text, tile, mascot or frame touches or is cut off by the edges. Do not draw any other tiles, words or pictures, such as name tags, kanji words or the word 「はる」.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, yellow, red, blue or black, and do not use gradients that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, angry, sad or painful. Do not draw any people, human faces, hands or human bodies anywhere in the image, and do not draw portraits, maps, calendars, dates or books with writing on them. All Japanese text must be drawn as correct, standard, clearly printed characters, like the letters in a children's school textbook, in a thick, rounded, easy-to-read font, copied exactly as given in this prompt. The voiced sound mark, called dakuten, is the small pair of two short slanted strokes at the upper right of a kana character, as in だ or ぜ. Draw a dakuten only on the characters where this prompt says it is present, never leave out a dakuten where this prompt says it is present, and never add a dakuten, a small circle mark or any other extra mark to any other character. Whenever this prompt asks for a dakuten mascot, draw it as a small cute pair of twins shaped exactly like the dakuten mark: two short, plump, rounded strokes standing close together side by side and leaning slightly to the right, like two little teardrops, in terracotta orange (#e08454) with a dark brown outline. Each of the two strokes has two tiny dot eyes and a small gentle smile, and may have tiny stubby arms, but there are no legs, no other body parts, no clothes, no hats and no hair, so that the two-stroke dakuten shape stays clearly recognizable. One dakuten mascot always means one such pair of two strokes. No dakuten mascot ever looks angry, scared or hurt, and dakuten mascots never fight or crash into each other.

The only text allowed in the image is the following, each written exactly once: the tab 「たとえると」, the tiles 「か」 and 「ぜ」, the label 「入り口」, the speech bubble 「もう中にいるよ」, the small tiles 「な」「ふ」「だ」, and the label 「ここにも」. None of the characters in 「たとえると」「入り口」「もう中にいるよ」「ここにも」 has a dakuten. The arrow and the motion lines are drawn shapes, not text. Do not draw any other text, letters, English words, romaji, numbers, color codes, labels, logos or symbols used as text anywhere in the image.
```

**生成後の確認ポイント**:
- **濁点の有無を1文字ずつ確認する(最重要)**: 「か」に濁点が**無い**か(「が」に化けていないか)/「ぜ」に濁点が**ある**か(通せんぼ役を描いた結果、「ぜ」の濁点が消えて「せ」になっていないか)/「ふ」に濁点が**無い**か(「ぶ」になっていないか)/「だ」に濁点が**ある**か。「たとえると」「入り口」「もう中にいるよ」「ここにも」の文字に余計な濁点・半濁点が付いていないか(「と」→「ど」、「こ」→「ご」等)。
- タイルの並びが左から「か・ぜ」、右の箱が「な・ふ・だ」の順か。タイルの文字が化けていないか(「ふ」「ぜ」の字形に特に注意)。
- **入り口が「か」の側(部屋の左)にあり、通せんぼ役が部屋の中・入り口と「か」の間にいるか(最重要)**。外のてんてんキャラが入り口の外で止まっていて、「か」に触れていないか。
- てんてんキャラが**ちょうど2人**で、それぞれ「゛」の2本線の形に見えるか。怒った顔・ぶつかり合い・押し合いになっていないか(やさしく止めている表情か)。
- 吹き出しのしっぽが通せんぼ役を指しているか(外のてんてんキャラのセリフに見えていないか)。
- 「たとえると」のタグが大きな枠の左上にあり、通せんぼの場面全体を囲んでいるか。
- 「ここにも」の矢印が「だ」の濁点の上で終わっているか(「ふ」や「な」を指していないか)。
- 「ぜったい」「かならず」等の文字、名札の絵、「名札」の漢字、「はる」のブロックが描かれていないか。英字・数字・色コードが紛れ込んでいないか。
- **濁点の有無やタイルの文字が再生成でも直らない場合は、タイルとラベルの文字だけを PIL で描き直す**(場面・キャラクターは Gemini の出力を使い、
  タイルの内側を塗りつぶしてから IPAゴシック等で描く。濁点はテラコッタで別に描く)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラストは横1200px前後にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/rendaku.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/rendaku-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/rendaku-02.png').size)"
  ```
- [ ] **全画像共通(最重要): 濁点の有無を1文字ずつ拡大して確認**
  - カバー: 濁点があるのは「だ(ほんだな)」「ぜ(なぜ)」「が・ぜ(はるがぜ)」「ぜ(かぜ)」の5文字だけ。「はるがぜ」の「が」に濁点があり、「かぜ」の「か」に濁点が無いか
  - イラスト1: 「だ」(上段の結合後)と「ぜ」(下段2か所)だけに濁点。「た」「か」に濁点が無いか。ラベルの「ご」に濁点があるか
  - イラスト2: 「ぜ」「だ」だけに濁点。「か」「ふ」に濁点が無いか
- [ ] 濁点・文字が再生成でも直らない場合は、該当する文字だけを PIL で描き直す(カバーはタイトル無し版を生成してタイトルを PIL で焼き込む)
- [ ] 日本語テキスト(タイトル・タイル・ラベル)が崩れていないか拡大して確認
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「「本棚」は「ほんだな」なのに、「春風」はなぜ「はるがぜ」にならないの? 「ライマンの法則」、答えは「かぜ」の中にある」・58字。かぎかっこ8組)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、絵がタイトル側にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「dakuten」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] てんてんキャラの人数: カバー2人(各パネル1人)/イラスト1は0人/イラスト2は2人(中の通せんぼ役・外の1人)。どれも「゛」の2本線の形に見えるか
- [ ] イラスト1: 印の丸が下段2番目のブロック(「か」「ぜ」)の「ぜ」の濁点だけを囲んでいるか。「にごる」が「だ」の下、「にごらない」が「か」の下にあるか
- [ ] イラスト2: 入り口が「か」の側にあり、通せんぼ役が中、もう1人が外で止まっているか。「たとえると」のタグがあるか。「ぜ」の濁点が消えていないか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(花びらがピンクになっていないか)
- [ ] 全画像共通: 人物・手・肖像・地図・文字入りの本が無いか確認
- [ ] 本文にない具体的な数値・固有名詞、「必ずそうなる」と読める表現(年・人名・地名・「ぜったい」「かならず」等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「ライマンの法則」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/rendaku.png` /
`illustrations/rendaku-01.png`(「ほん」+「たな」→「ほんだな」と「はる」+「かぜ」→「はるかぜ」の言葉ブロック)/
`illustrations/rendaku-02.png`(「かぜ」の中の「てんてん」が入り口で通せんぼする例えの図+「なふだ」)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/rendaku-01.png` … `articles/rendaku.md` 28行目の📎(「くっつくと『てんてん』がつく言葉」節の末尾)
- `illustrations/rendaku-02.png` … `articles/rendaku.md` 48行目の📎(「濁らない言葉には、もう『てんてん』がいる」節の末尾)
