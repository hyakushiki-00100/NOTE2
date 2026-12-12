# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(2026-12-10、整形前)の `articles/kori-to-shio.md` の行番号。整形後は `articles/kori-to-shio.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**注記**: この文書中の「本文◯行目」は整形前の下書きの行番号。画像の挿入位置は `articles/kori-to-shio.paste-guide.md` を正とする。イラスト1左下のラベルは、生成後に「0℃より冷たくはならない」へ書き換えた(再生成する場合はプロンプトの「氷はとけるのをお休み」をこの文言に読み替える)。

**案件**: note ブランド「せんせいのふしぎノート」記事「氷に塩をかけると、とけるのに0℃より冷たくなるのはなぜ?」(`articles/kori-to-shio.md`)用イラスト一式
**確定タイトル**: 「氷に塩をかけると、とけるのに0℃より冷たくなるのはなぜ? 実は「とけるから」冷たくなる」(43字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・くすぐり・マンホールのふた 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・本数・個数・余白の目安など)はすべて英単語で書き**、
  アラビア数字は描かせたいラベル(「0℃」を含むもの)と色コードの中にしか出てこないようにしている。
  **画像に描いてよい数字は「0」だけ**(カバーのタイトル内の「0℃」、イラスト1・2のラベル内の「0℃」)。
- **この記事は「熱がどちらからどちらへ動くか」を取り違えると、仕組みが逆になる。**生成AIは「冷たいもの=冷気を出すもの」と描きがちで、
  氷や塩から外向きに冷気の矢印・雪の結晶・キラキラを出すことが多い。そのため次の点を具体的に書き、確認ポイントの**最重要**にしている。
  崩れていて再生成でも直らない場合は **PIL で作図し直す**方針を各確認ポイントに明記している(矢印・温度計の液柱の高さ・粒の並びは座標で正確に描けるため)。
  1. **熱の矢印は「まわり → とける氷」の向きだけ。**矢印は入れ物の外(まわり)から始まり、入れ物のふちを越えて、**矢じりが氷のかけらに触れて**終わる。
     矢じりが塩のつぶ・温度計に触れない。氷から外へ向かう矢印・塩から出る矢印は描かない(本文10行目「答えのカギは、塩よりも『とけていく氷』のほう」、
     42行目「氷は、まわりの熱を集めながらとけていきます」、98〜100行目「まわりから熱をうばい続けます。熱をうばわれるのは、氷のまわりの塩水や入れ物です」)。
  2. **「塩が熱をうばう」「塩が冷たい」ように見せない。**塩は共通スタイル指定で「矢印・光線・冷たさを表す線・キラキラ・雪の結晶を一切出さない、深いティールの小さな点」に固定している
     (本文116行目「氷をとかす熱を出しているのは、塩ではありません」、124行目「塩が水にとけるときの冷え」は比較できなかったので図にしない)。
     熱の矢印のラベルは、主語を入れて「氷はとけ続けて、まわりから熱をうばう」とし、うばっているのが氷であることを文字でも示している。
  3. **温度計の左右を逆にしない。**氷と水だけ(左)は液柱の先が目盛り「0℃」の線ぴったり、氷と塩(右)は線より**はっきり下**。
     2本の温度計は同じ大きさ・同じ位置・目盛りの線も同じ高さにして、比べやすくしている。
     目盛りは「0℃」の1本だけにし、それ以外の目盛り・数字(マイナスの数・21・80 等)を描かせない(本文にない温度を描き込まないため)。
  4. **水のつぶ・塩のつぶ(イラスト2)は、分子模型として不正確にならない程度に単純化**している。水のつぶは「同じ大きさの丸」1種類だけ
     (H₂O の3つの玉の模型・棒・文字は描かない。角度を誤って描くのを避けるため)、塩のつぶは「水のつぶと同じくらいの大きさの、色の違う丸」1種類だけ
     (+−の記号・Na・Cl の文字・立方体の結晶は描かない)。氷の中は同じ丸が「整った列」、液体の水は同じ丸が「ばらばらだが、すき間は小さい」並び
     (液体の水を気体のようにまばらに描かない)。塩のつぶは液体の中だけに置き、氷の中には入れない。
  5. **「はなれる」の矢印は左右で同じ数(3本)・同じ位置。「くっつく」の矢印だけが、塩のつぶにじゃまされて3本→1本に減る。**
     本文90行目「塩のつぶは、水のつぶが氷にくっつくのをじゃまします。でも、氷からはなれるほうは、じゃましません」のとおり、
     塩が「はなれる」を増やしているように見せない。
- 氷水の氷は**水面に浮かせる**(大部分が水の中、少しだけ水面の上に出る)。沈んでいる・水中に浮いている氷は、既出記事「氷はなぜ水に浮くのか」(本文22行目で言及)と矛盾するため。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の丸い窓との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・手・指・顔・目・手袋も含む)。とくに、**素手で寒剤(氷と塩)にさわる様子・入れ物を手で持つ様子は描かない**
  (本文140行目「とても冷たくなるので、素手で長くさわらないでくださいね」)。氷・塩・コップ・温度計にも顔を付けない(擬人化しない)。
- **道路の凍結防止剤・融雪剤、塩化カルシウムの袋・容器・薬品のびん、道路・雪景色・除雪車は描かない**(本文152行目「道路用の薬は、実験には使わないでください」。
  実験に使う道具だと誤解させないため)。危険マーク・警告表示も描かない。
- **食品会社の商品・パッケージ・ロゴ・ブランド名は描かない。**塩は「つぶ」だけで描き、塩の袋・塩の容器(ふりかけ用のびん)・ラベルは描かない。
  アイス・コーン・アイスの容器も描かない(商品を連想させるため。アイス作りの話は本文が文章で説明する)。
- **本文にない数値・固有名詞を描き込まない。**画像に描いてよい数字は「0」(「0℃」の中)だけ。「マイナス21℃」(本文108行目。底の温度で、イラスト1の右の温度計の値ではない)、
  「80℃」「1g」「80カロリー」「334kJ」、化学式(NaCl・H₂O・CaCl₂)、「融解熱」「凝固点降下」「寒剤」「凍結防止剤」などの用語、
  人名(Senese・Pollock 等)、機関名(神奈川県・大阪教育大学・エディンバラ大学・イリノイ大学・NOAA 等)は**画像には入れない**。
- 温度計の数字ラベルは本文と一字一句合わせる: 「0℃」(本文6・18・26行目ほか)、「0℃で止まる」(本文18行目「0℃あたりで止まります」、📎マーカー28行目「温度計は0℃で止まり」)、
  「0℃より下がる」(本文102行目「0℃より下へ、どんどん下がっていく」、📎マーカー28行目「0℃より下を指し」)。「℃」は1文字の記号で描く(「度」「°」「C」にしない)。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、氷=クリーム+淡ティールのハイライト、水=淡ティール、塩=ディープティール、
  熱の矢印=テラコッタの陰影色、温度計の液=テラコッタオレンジ、線・文字=ダークブラウン。氷を白・水色、水を青、温度計の液を赤にしない。
  グラデーション・霜の質感・キラキラ・光のぼかしなど新しい色も使わない。
- 雪の結晶・冷気のもやもや線・湯気・水滴・霜は描かない(「冷たさが出てくる」ように見えるため。また本文にない現象のため)。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/kori-to-shio.png`、1280×670) | ✅ 生成・保存済み(1280×670)。温度計の液がコップのふちより上まであり「冷たい」と読みにくかったため、PILで液をふちのすぐ下までに短くした(Opus QA 1回目の指摘。2回目の指摘で、管の外の線を削らないよう元画像から作り直した)。タイトル5行が確定タイトルと一致。熱の矢印3本は入れ物の外から氷へ向かい、塩からは何も出ていない。温度計は目盛りなし |
| 解説イラスト1(`illustrations/kori-to-shio-01.png`、氷と水だけ/氷と塩の2つの入れ物の比較。温度計と、まわり→とける氷の熱の矢印) | ✅ 生成・保存済み。左下のラベル「氷はとけるのをお休み」は、部屋の熱が入れば氷は少しずつとけるので不正確だったため、PILで「0℃より冷たくはならない」に書き換えた(IPA Pゴシック。Opus QA 1回目の指摘。2回目・3回目の指摘で線の太さを右のラベルにそろえた)。1344×756を1200×675に縮小。左「氷と水だけ」は氷が水に浮き、温度計の液の先が「0℃」の目盛りぴったり。右「氷と塩」は液の先が「0℃」より下、「熱」の矢印3本が外から氷へ。右下のラベル「氷はとけ続けて、まわりから熱をうばう」は本文の言葉に合う |
| 解説イラスト2(`illustrations/kori-to-shio-02.png`、氷の表面のアップ。水のつぶの「はなれる」「くっつく」のつり合いと、塩のつぶがくっつくのをじゃまする様子) | ✅ 生成・保存済み。画像編集なし(1344×756を1200×675に縮小)。「はなれる」の矢印は左右とも3本、「くっつく」の矢印は左3本・右1本。塩のつぶは液体の中だけ。液体の水のつぶの間かくはやや広め(気体ほどではない) |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, blue, red, yellow, black or gray, and do not use gradients, glows, sparkles, frost textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands, fingers, gloves or human bodies anywhere in the image, and do not give faces to the ice, the salt, the cups or the thermometers. Whenever pieces of ice appear, draw them as cream (#fbf3e4) chunks with a dark brown outline and one short light teal (#92b5ab) highlight line, never white or light blue. Whenever salt appears, draw it only as tiny deep teal (#3a6960) grains or particles; nothing ever comes out of the salt: no arrows, rays, cold lines, mist, sparkles or snowflakes, so that the salt never looks cold by itself and never looks as if it gives out or takes away heat. Whenever a thermometer appears, draw it as a simple glass stick thermometer: a long thin upright tube with a cream inside and a dark brown outline, a round bulb at the bottom filled with terracotta orange (#e08454), and a terracotta orange liquid column rising from the bulb; it has no numbers, scale or tick marks except those that this prompt explicitly asks for. Do not draw snowflakes, cold mist lines, steam, water drops, frost or sparkles anywhere. Do not draw salt shakers, salt bags, packages, boxes, bottles, labels, logos, brand names or products of any food company, and do not draw ice cream, cones, roads, snow scenes, road de-icing salt or its bags, chemical bags or bottles, warning signs, chemical formulas, plus or minus signs, or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、氷のかけら=クリーム+ダークブラウンの線+淡ティールのハイライト1本、水(液体)=淡ティール、
塩(つぶ)=ディープティール、温度計=クリームの管+ダークブラウンの線、温度計の液・球=テラコッタオレンジ、熱の矢印=テラコッタの陰影色、
カバーの丸い窓=淡ティール、線・文字・目盛り=ダークブラウン。
イラスト2のみ: 氷の部分=淡ティールの地、液体の部分=クリームの地、水のつぶ=クリームの丸+ダークブラウンの線、塩のつぶ=ディープティールの丸、
「はなれる(とける)」の矢印=テラコッタオレンジ、「くっつく(凍る)」の矢印=ダークブラウン。

---

## 1. 記事カバー(`covers/kori-to-shio.png`, 1280×670)

本文冒頭のフック(氷に塩をかけると、とけているのに温度計は0℃より下まで下がる。本文4〜8行目)と、タイトル後半の答え(とけるから冷たくなる)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に丸い窓(氷と塩を入れたコップ・温度計・熱の矢印)**の左右レイアウトにする。

**注意**:
- 窓の中は、イラスト1の右の入れ物と同じ内容(くだいた氷+塩のつぶ+温度計+まわりから氷へ向かう熱の矢印)を、文字なしで描く。
  温度計には目盛り・数字を付けず、液柱を低くして「冷えている」ことだけを示す(カバーでは「0℃」の目盛りを描かない。タイトル以外の文字を入れないため)。
- 熱の矢印は**窓の中の、コップの外から → 氷のかけら**の向きだけ。塩から出る矢印・冷気・雪の結晶は描かない。
- 人物・手・手袋、食品会社の商品・ロゴ、塩の容器・袋、道路の融雪剤は描かない。
- タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one large circle with a light teal (#92b5ab) fill and a thick dark brown outline, like a round window giving a close-up view. The window is vertically centered and stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the window, a little below its center, draw one plain glass cup seen straight from the front: a simple tall cup shape, slightly wider at the top, drawn only as a thick dark brown outline with a slightly thicker rim, with no fill of its own, no pattern, no handle, no letters and no logo. The cup is filled almost to the rim with a pile of many small crushed ice chunks, each a cream rounded irregular chunk with a dark brown outline and one short light teal highlight line, piled closely together. On and between the ice chunks, sprinkle about fifteen tiny deep teal (#3a6960) dots, which are the salt grains; they are small and do not hide the ice.

One thermometer stands straight up in the cup, a little to the right of the cup's center. Its bulb is buried among the ice chunks near the bottom of the cup, and its upper part sticks out above the rim by about two thirds of the height of the cup. Its terracotta orange (#e08454) liquid column is short: it rises from the bulb and stops only a little above the rim of the cup, so most of the tube above the rim is empty cream, showing that it is cold. The thermometer has no tick marks, no scale and no numbers at all.

Draw exactly three thick straight arrows in the shadow tone (#bf673c) with a dark brown outline that show heat moving from the surroundings into the ice. Two arrows start on the light teal area to the left of the cup, one higher and one lower, and one arrow starts on the light teal area to the right of the cup. Each arrow points inward, crosses the outline of the cup, and ends with its arrowhead touching one ice chunk inside the cup. Every arrowhead touches an ice chunk, not a salt grain and not the thermometer. All three arrows point toward the ice; none points away from the ice or out of the cup, and no arrow starts at a salt grain. The cup, the thermometer and the arrows stay completely inside the window.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
氷に塩をかけると、
とけるのに0℃より
冷たくなるのはなぜ?
実は「とけるから」
冷たくなる
The full title is 「氷に塩をかけると、とけるのに0℃より冷たくなるのはなぜ? 実は「とけるから」冷たくなる」 and every character must match it exactly, with no characters added, removed or changed. In the second line, 「0℃」 is the digit zero followed by the single degree Celsius symbol; do not replace the zero with the letter O and do not replace the symbol with other characters. The fourth line contains one pair of Japanese corner brackets 「」 around とけるから, and both brackets must be drawn. The question mark may be drawn either narrow or full width. Choose a font size so that the longest line, the third line with ten characters, fits within the left area without touching the window; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the window must not overlap, and no ice, arrow or thermometer may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, blue, red, yellow, black or gray, and do not use gradients, glows, sparkles, frost textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands, fingers, gloves or human bodies anywhere in the image, and do not give faces to the ice, the salt, the cups or the thermometers. Whenever pieces of ice appear, draw them as cream (#fbf3e4) chunks with a dark brown outline and one short light teal (#92b5ab) highlight line, never white or light blue. Whenever salt appears, draw it only as tiny deep teal (#3a6960) grains or particles; nothing ever comes out of the salt: no arrows, rays, cold lines, mist, sparkles or snowflakes, so that the salt never looks cold by itself and never looks as if it gives out or takes away heat. Whenever a thermometer appears, draw it as a simple glass stick thermometer: a long thin upright tube with a cream inside and a dark brown outline, a round bulb at the bottom filled with terracotta orange (#e08454), and a terracotta orange liquid column rising from the bulb; it has no numbers, scale or tick marks except those that this prompt explicitly asks for. Do not draw snowflakes, cold mist lines, steam, water drops, frost or sparkles anywhere. Do not draw salt shakers, salt bags, packages, boxes, bottles, labels, logos, brand names or products of any food company, and do not draw ice cream, cones, roads, snow scenes, road de-icing salt or its bags, chemical bags or bottles, warning signs, chemical formulas, plus or minus signs, or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written in those five lines; the only digit allowed is the single 「0」 in 「0℃」 in the second line of the title. Do not draw any other text, letters, English words, numbers, temperatures, minus signs, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- **熱の矢印の向き(最重要)**: 3本とも、窓の淡ティールの部分(コップの外)から始まり、コップのふちを越えて、**矢じりが氷のかけらに触れて**いるか。
  氷やコップから外へ向かう矢印、塩のつぶから出る矢印、塩のつぶ・温度計に矢じりが触れている矢印が無いか。矢印がちょうど3本か。
- **塩の描き方(最重要)**: 塩が小さなディープティールの点だけで、塩のまわりに冷気の線・キラキラ・雪の結晶・矢印が無いか。塩の容器・袋・ふりかけ用のびんが描かれていないか。
- 温度計の液柱が低く(コップのふちの少し上まで)、目盛り・数字が描かれていないか。温度計の液が赤・球が赤になっていないか(テラコッタか)。
- 氷が白・水色でなくクリーム+ダークブラウンの線か。雪景色・道路・アイス・人物・手・手袋・顔が描かれていないか。
- タイトルが指定どおり5行(氷に塩をかけると、/とけるのに0℃より/冷たくなるのはなぜ?/実は「とけるから」/冷たくなる)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「氷」「塩」「冷」「実」の字形崩れ、「0℃」が「O℃」「0°」「0度」「℃」の欠落になっていないか、
  かぎかっこ「」の欠落、「とける」の「け」が「け」以外に化けていないかに特に注意)。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右の丸い窓が重なっていないか。コップ・矢印・温度計がタイトル側にはみ出していないか。
- タイトル以外の英字・数字(「0」以外)・マイナス記号・色コードが紛れ込んでいないか。
- **熱の矢印の向き・塩の描き方が再生成でも直らない場合は、窓の中を PIL で作図し直す**(窓を淡ティールで塗り、コップ・氷・塩の点・温度計・矢印を座標で描く。
  配色・大きさ・配置はこの指示に合わせる)。**タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**
  (Gemini にはタイトル無し・左側を空けた版を生成させ、左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み)。

---

## 2. 解説イラスト1: 氷と水だけ/氷と塩の2つの入れ物の比較(`illustrations/kori-to-shio-01.png`)

本文該当箇所: 28行目の📎(「氷水は、0℃より冷たくならない」節の末尾、「すると温度計の目もりは、0℃をこえて、するすると下がっていきます。」の直後)。マーカーの文言:
「2つの入れ物の比較。左=氷と水だけ。温度計は0℃で止まり、氷は『とけるのをお休み』。右=氷と塩。温度計は0℃より下を指し、氷はとけ続けて、まわりから熱をうばう矢印が氷へ向かう」

本文との対応:
- 左「氷と水だけ」: コップに氷と水、温度計は0℃あたりで止まる(本文18〜20行目)。まわりが0℃まで冷えると、氷はとけるのをお休みする(本文56行目)。
- 右「氷と塩」: 細かくくだいた氷に塩をふりかけて混ぜる(本文26行目)。温度計は0℃をこえて下がる(本文26・102行目)。
  塩をかけた氷は0℃より下でもとけ続け、まわりから熱をうばい続ける(本文98行目)。熱をうばわれるのは、氷のまわりの塩水や入れ物(本文100行目)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **熱の矢印の向き(最重要)**: 右の入れ物だけに、テラコッタの陰影色の太い矢印を3本。どれも**入れ物の外(まわり)から始まり、ふちを越えて、矢じりが氷のかけらに触れる**。
  氷から外へ、塩から外へ、入れ物から外へ向かう矢印は描かない(「冷たさが出ていく」「塩が熱をうばう」と誤解させないため)。
  矢じりは塩のつぶ・温度計に触れさせない。ラベルは主語入りの「氷はとけ続けて、まわりから熱をうばう」と、矢印の根元の「熱」。
- **温度計の左右(最重要)**: 左=液柱の先が「0℃」の目盛りの線ぴったり/右=線より**はっきり下**(目盛りの線と液柱の先の間に、クリームのすき間が見える)。
  2本の温度計は同じ大きさ・同じ位置で、目盛りの線も同じ高さ。逆(左が下・右が0℃)は不採用。
- **目盛りは「0℃」の1本だけ。**右の温度計に「マイナス21℃」など本文にない値・本文にあっても別の意味の値(底の温度)を描かない。
  「何℃まで下がるか」は本文110行目のとおり条件で変わるため、図では「0℃より下」とだけ示す。
- 左の入れ物には矢印を描かない(本文56行目「熱をうばう係がお休みする」)。塩も入れない。
- 左の氷は**水面に浮く**(大部分が水の中、少しだけ水面の上)。
- 右の入れ物は、マーカーどおり「氷と塩」だけ(水の層・氷のキューブは描かない)。塩は小さなディープティールの点。
- 入れ物は手で持たせない。手袋・人物・塩の容器・袋・道路の薬は描かない。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, picture-style comparison for children, not a technical chart: there are no axes, no grids, no graphs and no numbers anywhere except in the labels listed at the end of this prompt.

Draw two panels of the same size side by side, each a rounded rectangle with a cream fill and a dark brown outline, with a clear gap between them. Above the left panel, centered on it, write the Japanese label 「氷と水だけ」 in bold. Above the right panel, centered on it, write the Japanese label 「氷と塩」 in bold. Both panels use the same layout: one plain glass cup in the lower middle of the panel, seen straight from the front, and one thermometer standing upright in the cup. The two cups are exactly the same size and at the same position in their panels, and the two thermometers are exactly the same size and at the same position, so that they are easy to compare.

Each cup is a simple tall cup shape, slightly wider at the top, drawn only as a thick dark brown outline with a slightly thicker rim, with no fill of its own, no pattern, no handle, no letters and no logo. Each thermometer stands straight up inside its cup, a little to the right of the cup's center. Its bulb is near the bottom of the cup, and its upper part sticks out above the rim by about as much as the height of the cup. Each thermometer has exactly one short horizontal dark brown tick mark across the tube, at exactly the same height in both panels, about halfway between the rim of the cup and the top end of the thermometer. Just to the left of this tick mark, write 「0℃」 in small dark brown text. There are no other tick marks, numbers or scale on either thermometer.

In the left panel, the cup is about two thirds full of water, drawn as a flat light teal (#92b5ab) fill with a straight horizontal surface line. Three ice cubes float at the surface of the water: each is a cream rounded cube with a dark brown outline and one short light teal highlight line, with most of the cube under the water and only a small part sticking up above the surface. The ice cubes float; they do not sink to the bottom and do not hang in the middle of the water. The thermometer's bulb is in the water below the ice. The terracotta orange (#e08454) column of this thermometer rises from the bulb and stops exactly at the tick mark, neither above it nor below it. Just to the right of the top of this column, write 「0℃で止まる」. There is no salt and there are no arrows of any kind in the left panel. Below the cup, centered in the panel, write 「氷はとけるのをお休み」.

In the right panel, the cup is filled almost to the rim with a pile of many small crushed ice chunks, each a cream rounded irregular chunk with a dark brown outline and one short light teal highlight line, piled closely together with small gaps between them. On and between the ice chunks, sprinkle about twenty tiny deep teal (#3a6960) dots, which are the salt grains; they are small and do not hide the ice. There is no water layer and there are no ice cubes in this cup. The thermometer's bulb is buried among the ice chunks near the bottom of the cup. The terracotta orange column of this thermometer is clearly shorter than the one in the left panel: it stops clearly below the tick mark, about halfway between the tick mark and the rim of the cup, so that a clearly visible empty cream part of the tube remains between the top of the column and the tick mark. Just to the right of the top of this column, draw one small dark brown arrow pointing straight down, and write 「0℃より下がる」 beside it.

In the right panel only, draw exactly three thick straight arrows in the shadow tone (#bf673c) with a dark brown outline, showing heat moving from the surroundings into the melting ice. Two arrows start on the cream area to the left of the cup, one higher and one lower, and one arrow starts on the cream area to the right of the cup. Each arrow points inward, crosses the outline of the cup, and ends with its arrowhead touching one ice chunk inside the cup; the arrow from the right ends on an ice chunk between the right wall of the cup and the thermometer. Every arrowhead touches an ice chunk, not a salt grain and not the thermometer. All three arrows point toward the ice; none points away from the ice or out of the cup, and no arrow starts at a salt grain. Just beside the tail of the upper arrow on the left, outside the cup, write the small label 「熱」. Below the cup, centered in the panel, write 「氷はとけ続けて、まわりから熱をうばう」.

Keep a clear empty margin above the top labels, below the panels and at the left and right edges, about one twelfth of the image height, so that no text, cup, thermometer or arrow touches or is cut off by the edges. The labels must not overlap the cups, the thermometers or the arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, blue, red, yellow, black or gray, and do not use gradients, glows, sparkles, frost textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands, fingers, gloves or human bodies anywhere in the image, and do not give faces to the ice, the salt, the cups or the thermometers. Whenever pieces of ice appear, draw them as cream (#fbf3e4) chunks with a dark brown outline and one short light teal (#92b5ab) highlight line, never white or light blue. Whenever salt appears, draw it only as tiny deep teal (#3a6960) grains or particles; nothing ever comes out of the salt: no arrows, rays, cold lines, mist, sparkles or snowflakes, so that the salt never looks cold by itself and never looks as if it gives out or takes away heat. Whenever a thermometer appears, draw it as a simple glass stick thermometer: a long thin upright tube with a cream inside and a dark brown outline, a round bulb at the bottom filled with terracotta orange (#e08454), and a terracotta orange liquid column rising from the bulb; it has no numbers, scale or tick marks except those that this prompt explicitly asks for. Do not draw snowflakes, cold mist lines, steam, water drops, frost or sparkles anywhere. Do not draw salt shakers, salt bags, packages, boxes, bottles, labels, logos, brand names or products of any food company, and do not draw ice cream, cones, roads, snow scenes, road de-icing salt or its bags, chemical bags or bottles, warning signs, chemical formulas, plus or minus signs, or anything else that this prompt does not ask for.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「氷と水だけ」「氷と塩」「0℃で止まる」「0℃より下がる」「氷はとけるのをお休み」「氷はとけ続けて、まわりから熱をうばう」「熱」, each written exactly once, and 「0℃」, written exactly twice, once beside the tick mark of each thermometer. The only digit allowed is 「0」, exactly where it appears in these words, and 「0℃」 is always the digit zero followed by the single degree Celsius symbol. Do not draw any other numbers, such as negative temperatures, minus signs, weights or other temperatures, and do not draw any other text, letters, English words, units, chemical formulas, symbols used as text or color codes anywhere in the image. The arrows and the tick marks are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **熱の矢印の向き(最重要)**: 右のパネルだけに矢印がちょうど3本あり、3本とも**入れ物の外のクリームの部分から始まり、コップのふちを越えて、矢じりが氷のかけらに触れて**いるか。
  - よくある崩れ: 矢印が氷・コップから外へ向いている(冷気が出ていく描き方)/矢印が塩のつぶから出ている・塩のつぶに刺さっている/矢じりが温度計に触れている/両向き矢印になっている/左のパネルにも矢印がある。いずれも**科学的に誤り**(または本文と矛盾)なので不採用。
  - 「熱」のラベルが矢印の根元(コップの外)にあり、氷の側に付いていないか(氷から熱が出ているように読めないか)。
- **温度計の左右(最重要)**: 左「氷と水だけ」=液柱の先が「0℃」の目盛りの線とそろっている/右「氷と塩」=液柱の先が目盛りの線より**はっきり下**で、線との間にクリームのすき間が見える。
  逆(右の方が高い・左が下)、右も0℃ちょうど、右が線より上、になっていないか。2本の温度計が同じ大きさで、目盛りの線が同じ高さか(コードで測る目安: 2本の目盛りの線の高さの差が画像の高さの百分の二以内)。
- **塩の描き方(最重要)**: 塩が小さなディープティールの点だけで、塩から矢印・冷気の線・キラキラ・雪の結晶が出ていないか。塩の容器・袋・びん・ラベルが描かれていないか。
- 目盛りが「0℃」の1本ずつだけか。ほかの目盛り・数字(マイナスの数・21・10 等)・マイナス記号が描かれていないか。「0℃」が「O℃」「0°」「0度」になっていないか(「0°C」と2文字で書かれている程度は見た目がほぼ同じなので許容)。
- 左の氷が水面に浮いているか(大部分が水の中、少しだけ水面の上)。沈んでいる・水中に浮いている・水の外に置かれているだけ、になっていないか。左に塩が無いか。
- 右の入れ物がくだいた氷と塩だけで、水の層・氷のキューブが無いか。氷のかけらが白・水色になっていないか。
- 人物・手・手袋・顔・道路・雪・アイス・食品のパッケージ・ロゴ・水滴・霜・湯気が描かれていないか。温度計の液が赤になっていないか(テラコッタか)。
- 9個の文字(氷と水だけ/氷と塩/0℃(2か所)/0℃で止まる/0℃より下がる/氷はとけるのをお休み/氷はとけ続けて、まわりから熱をうばう/熱)が崩れていないか(「氷」「塩」「熱」「続」「止」の字形、「うばう」が「うぱう」等に化けていないかに注意)、端で切れていないか。英字・色コードが紛れ込んでいないか。
- **熱の矢印の向き・温度計の液柱の高さのどちらかが崩れていて、再生成でも直らない場合は、PIL で作図し直す**(コップ・氷・温度計・目盛り・矢印は座標で正確に描けるため、
  図の部分は PIL の方が確実。文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: 氷の表面のアップ(はなれる/くっつく のつり合い)(`illustrations/kori-to-shio-02.png`)

本文該当箇所: 86行目の📎(「2つめのカギ:塩水は、0℃では凍らない」節、「塩のつぶは、このボールのような役わりをしています。」の直後)。マーカーの文言:
「氷の表面のアップ。水のつぶが氷から『はなれる(とける)』矢印と『くっつく(凍る)』矢印。左=水だけで、2つの矢印が同じ数でつり合う。右=塩のつぶが混ざり、『くっつく』矢印がじゃまされて減り、『はなれる』矢印のほうが多い」

本文との対応:
- 氷の表面では、水のつぶが氷からはなれたり(とける)、くっついたり(凍る)している(本文60行目)。
- 左「水だけ」: 0℃では、はなれる数とくっつく数がちょうど同じ(本文62行目)。
- 水が凍るときは、水のつぶが決まった形に順番に並ぶ(本文80行目)→ 氷の中は整った列で描く。
- 右「塩が混ざると」: 塩のつぶは、くっつくのをじゃまするが、はなれるほうはじゃましない(本文90行目)。はなれるほうが多くなり、0℃より冷たくなってもとけ続ける(本文92行目)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **「はなれる」の矢印は左右とも3本で、同じ位置(最重要)。**右で「はなれる」を増やさない(本文90行目「はなれるほうは、じゃましません」)。
  「くっつく」の矢印だけが、左3本 → 右1本に減る。減った2か所には、塩のつぶが氷の表面に乗って、水のつぶとの間をふさいでいる。
  ×印・止まれマーク・折れた矢印は描かない(文字や記号に化けやすいため。「矢印が無い」ことで示す)。
- 矢印の向き: 「はなれる(とける)」=氷の表面の列のつぶ → 上(液体の中)へ。「くっつく(凍る)」=液体の中のつぶ → 下(氷の表面)へ。取り違えない。
- **水のつぶは、氷の中も液体の中も同じ丸(同じ大きさ・同じ色)。**ちがいは並び方だけ(氷=整った列/液体=ばらばらだが、すき間は小さい)。
  液体の水を気体のようにまばらにしない。H₂O の模型(大小の玉・棒)・文字は描かない。
- **塩のつぶは液体の中だけ**(氷の中に入れない)。水のつぶと同じくらいの大きさの、ディープティールの丸。+−の記号・Na・Cl の文字・立方体の結晶にしない。
  塩のつぶから矢印・冷気・キラキラを出さない。
- 温度計は描かない。温度は下のラベルの「0℃では」「0℃より冷たくなっても」(本文62・92行目の言いかえ)だけで示す。
- 「体育の列とボール」(本文82〜84行目)は書き手のたとえなので、人物・ボールの絵は描かない(粒の図だけにする)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, picture-style close-up for children of the surface of a piece of ice, as if seen through a very strong magnifying glass. It is not a technical chart and not a chemistry diagram: there are no axes, no graphs, no chemical symbols, no letters inside the particles, no plus or minus signs, no sticks or bonds between particles and no numbers anywhere except in the labels listed at the end of this prompt.

Draw two panels of the same size side by side, each a rounded rectangle with a dark brown outline, with a clear gap between them. Above the left panel, centered on it, write the Japanese label 「水だけ」 in bold. Above the right panel, centered on it, write the Japanese label 「塩が混ざると」 in bold.

Both panels show exactly the same ice. The lower part of each panel, about the lower two fifths, is the ice: a flat light teal (#92b5ab) area with a straight horizontal top edge, which is the surface of the ice. Inside the ice, the water particles are lined up neatly in exactly three straight rows of nine particles each, evenly spaced, touching or nearly touching their neighbors. Write the small label 「氷」 in the lower left corner of the ice area of each panel. The upper part of each panel, above the ice, is liquid water and has a plain cream (#fbf3e4) background.

Every water particle, both in the ice and in the liquid, is the same simple round circle with a cream fill and a dark brown outline, and all water particles are exactly the same size. The ice and the liquid water are made of the same particles; only their arrangement is different. Do not draw the water particles as molecule models with smaller attached balls, sticks, letters or faces. In the liquid part of each panel, draw about fourteen water particles in a jumbled, irregular arrangement, close together with only small gaps between them: not in rows, not stuck together in one lump, and not spread far apart like a gas.

Two kinds of arrows show what happens at the surface of the ice. A leaving arrow is a short, thick, straight arrow filled with terracotta orange (#e08454) with a dark brown outline; it starts at one water particle in the top row of the ice and points straight up into the liquid, showing that particle leaving the ice. A joining arrow is a short, thick, straight arrow filled with dark brown (#483628); it starts just below one water particle in the liquid right above the ice and points straight down, ending with its arrowhead touching the top edge of the ice, showing that particle joining the ice.

In the left panel, draw exactly three leaving arrows and exactly three joining arrows, evenly spaced along the surface of the ice and alternating from left to right: leaving, joining, leaving, joining, leaving, joining. There are just as many leaving arrows as joining arrows, so the two kinds are balanced. There is no salt in the left panel. In the upper right corner of the liquid area of the left panel, write the small label 「水のつぶ」, with one thin dark brown line from the label to one water particle in the liquid.

The right panel has the same ice as the left panel and exactly the same three leaving arrows at exactly the same positions as in the left panel, but salt particles are mixed into the liquid. Draw exactly five salt particles, each a round circle filled with deep teal (#3a6960) with a dark brown outline, about the same size as a water particle, scattered among the water particles in the liquid. No salt particle is inside the ice. At the two positions where the left panel has its first and second joining arrows, a salt particle sits directly on the surface of the ice, between the ice and a water particle just above it, blocking the way, and there is no joining arrow at these two positions. Only one joining arrow remains, at the position of the third joining arrow of the left panel. So the right panel has exactly three leaving arrows and exactly one joining arrow, and the leaving arrows are more than the joining arrows. Do not draw any crosses, stop marks or broken arrows; the blocked places simply have no arrow. No arrow starts at a salt particle or ends at a salt particle. In the upper right corner of the liquid area of the right panel, write the small label 「塩のつぶ」, with one thin dark brown line from the label to one salt particle that is not on the surface of the ice.

Below the left panel, centered on it, write 「0℃では、はなれる数と、くっつく数が同じ」. Below the right panel, centered on it, write two lines: first 「はなれるほうが多い」 in bold, and below it 「0℃より冷たくなっても、とけ続ける」.

Below these labels, centered across the whole image, draw one rounded rectangle with a cream fill and a thin dark brown outline as a key. Inside it, from left to right: one small terracotta orange arrow pointing up followed by the words 「はなれる(とける)」, then a small gap, then one small dark brown arrow pointing down followed by the words 「くっつく(凍る)」. These two small arrows in the key are outside the panels and are not part of the arrows in the panels.

Keep a clear empty margin above the top labels, below the key and at the left and right edges, about one twentieth of the image height, so that no text, panel, particle or arrow touches or is cut off by the edges. The labels must not overlap the particles or the arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round and straight lines must be truly straight, unless this prompt clearly says otherwise. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, blue, red, yellow, black or gray, and do not use gradients, glows, sparkles, frost textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous. Do not draw any people, human faces, eyes, hands, fingers, gloves or human bodies anywhere in the image, and do not give faces to the ice, the salt, the cups or the thermometers. Whenever pieces of ice appear, draw them as cream (#fbf3e4) chunks with a dark brown outline and one short light teal (#92b5ab) highlight line, never white or light blue. Whenever salt appears, draw it only as tiny deep teal (#3a6960) grains or particles; nothing ever comes out of the salt: no arrows, rays, cold lines, mist, sparkles or snowflakes, so that the salt never looks cold by itself and never looks as if it gives out or takes away heat. Whenever a thermometer appears, draw it as a simple glass stick thermometer: a long thin upright tube with a cream inside and a dark brown outline, a round bulb at the bottom filled with terracotta orange (#e08454), and a terracotta orange liquid column rising from the bulb; it has no numbers, scale or tick marks except those that this prompt explicitly asks for. Do not draw snowflakes, cold mist lines, steam, water drops, frost or sparkles anywhere. Do not draw salt shakers, salt bags, packages, boxes, bottles, labels, logos, brand names or products of any food company, and do not draw ice cream, cones, roads, snow scenes, road de-icing salt or its bags, chemical bags or bottles, warning signs, chemical formulas, plus or minus signs, or anything else that this prompt does not ask for. In this image, the ice is the close-up light teal area described above, not chunks, and there are no cups, no thermometers, no balls and no people lining up; the salt particles are the deep teal circles described above.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「水だけ」「塩が混ざると」「水のつぶ」「塩のつぶ」「0℃では、はなれる数と、くっつく数が同じ」「はなれるほうが多い」「0℃より冷たくなっても、とけ続ける」「はなれる(とける)」「くっつく(凍る)」, each written exactly once, and 「氷」, written exactly twice, once in the ice area of each panel. The only digit allowed is 「0」, exactly where it appears in these words, and 「0℃」 is always the digit zero followed by the single degree Celsius symbol. Do not draw any other numbers, counts, temperatures, minus signs, chemical symbols or formulas, and do not draw any other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The arrows are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **矢印の本数と位置(最重要)**: パネルの中の矢印(下の「見本」の2本を除く)が、左=テラコッタ(はなれる)3本+ダークブラウン(くっつく)3本、右=テラコッタ3本+ダークブラウン1本か。
  - **右の「はなれる」(テラコッタ)が左と同じ3本で、同じ位置か。**右で増えている・減っている場合は不採用(本文90行目「はなれるほうは、じゃましません」と矛盾する)。
  - 右の「くっつく」が1本だけで、矢印の無い2か所に塩のつぶ(ディープティールの丸)が氷の表面に乗っているか。×印・折れた矢印が描かれていないか。
- **矢印の向き(最重要)**: テラコッタの矢印が氷の表面の列のつぶから**上向き**、ダークブラウンの矢印が液体の中のつぶから**下向き**で、矢じりが氷の表面に触れているか。
  向きの取り違え、両向き矢印、塩のつぶから出る・塩のつぶで終わる矢印が無いか。下の見本(はなれる(とける)=上向きのテラコッタ/くっつく(凍る)=下向きのダークブラウン)の色・向きがパネルの中と一致しているか。
- **粒の描き方(最重要)**: 水のつぶが氷の中も液体の中も同じ大きさ・同じクリームの丸か(氷の中だけ色や大きさが違う、になっていないか)。氷の中が整った3列で、液体の中がばらばら(列になっていない)か。
  液体のつぶが気体のようにまばらになっていないか。H₂O の模型(大小の玉・棒)、+−の記号、Na・Cl・H・O などの文字、立方体の塩の結晶が描かれていないか。
  **塩のつぶが氷の中(淡ティールの部分)に入っていないか。**塩のつぶがちょうど5つで、右のパネルだけにあるか。
- 左右で氷の部分(列の数・つぶの数・表面の高さ)がそろっているか。温度計・コップ・ボール・人物・顔が描かれていないか。
- ラベルの対応: 左=水だけ/水のつぶ/0℃では、はなれる数と、くっつく数が同じ。右=塩が混ざると/塩のつぶ/はなれるほうが多い/0℃より冷たくなっても、とけ続ける。取り違えが無いか。
- 11個の文字(水だけ/塩が混ざると/氷(2か所)/水のつぶ/塩のつぶ/0℃では、はなれる数と、くっつく数が同じ/はなれるほうが多い/0℃より冷たくなっても、とけ続ける/はなれる(とける)/くっつく(凍る))が崩れていないか
  (「凍」「混」「続」「数」の字形、小さい「っ」、かっこ「(」「)」の欠落に注意)、端で切れていないか。「0」以外の数字・英字・色コードが紛れ込んでいないか。
- **矢印の本数・向き・塩のつぶの位置のどれかが崩れていて、再生成でも直らない場合は、図全体を PIL で作図し直す**(粒の列・矢印の位置は座標で正確に描けるため、
  この図は PIL の方が確実。文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラストは横1200px前後(16:9)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/kori-to-shio.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kori-to-shio-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kori-to-shio-02.png').size)"
  ```
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと粒の丸が楕円になるため)
- [ ] 日本語テキスト(タイトル・ラベルとも)が崩れていないか拡大して確認(「氷」「塩」「凍」「熱」「続」の字形、小さい「っ」、かっこ)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「氷に塩をかけると、とけるのに0℃より冷たくなるのはなぜ? 実は「とけるから」冷たくなる」・43字。かぎかっこ1組、「0℃」)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右の丸い窓に接していないか、コップ・矢印・温度計がタイトル側にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード等)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **カバー・イラスト1: 熱の矢印が「入れ物の外(まわり)→ とける氷」の向きだけで、矢じりが氷のかけらに触れているか。氷・塩・コップから外へ向かう矢印、塩から出る矢印が無いか(最重要)**
- [ ] **全画像共通: 塩が小さなディープティールの点・丸だけで、冷気の線・キラキラ・雪の結晶・矢印が出ていないか(「塩が冷たい」「塩が熱をうばう」に見えないか)(最重要)**
- [ ] **イラスト1: 左(氷と水だけ)の温度計が「0℃」の目盛りの線ぴったり、右(氷と塩)が線よりはっきり下か。左右が逆になっていないか(最重要)**
- [ ] **イラスト2: 「はなれる」(テラコッタ・上向き)が左右とも3本で同じ位置、「くっつく」(ダークブラウン・下向き)が左3本・右1本か。塩のつぶが液体の中だけにあり、矢印の無い2か所で氷の表面に乗っているか(最重要)**
- [ ] イラスト1: 左の氷が水面に浮いているか。目盛りが「0℃」1本ずつだけで、ほかの数字・マイナス記号が無いか
- [ ] イラスト2: 水のつぶが氷の中も液体の中も同じ丸で、H₂O の模型・+−・化学記号が描かれていないか
- [ ] 熱の矢印の向き・温度計の高さ・矢印の本数のどれかが再生成でも直らない場合は、PIL で作図し直す(カバーは窓の中、イラスト1・2は図全体)
- [ ] 全画像共通: 人物・手・指・手袋が描かれていないか(素手で寒剤にさわる様子が無いか)
- [ ] 全画像共通: 道路の融雪剤・凍結防止剤・塩化カルシウムの袋・薬品のびん・道路・雪景色が描かれていないか。食品会社の商品・パッケージ・ロゴ・塩の容器・アイスが描かれていないか
- [ ] 全画像共通: 画像内の数字が「0」(「0℃」の中)だけか確認(マイナス21・80・1g・334 等が紛れ込んでいないか)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(氷が白・水色、水が青、温度計の液が赤になっていないか)
- [ ] 本文にない具体的な数値・固有名詞・用語(マイナス21℃・80℃・1g・80カロリー・334kJ・NaCl・H₂O・CaCl₂・融解熱・凝固点降下・寒剤・凍結防止剤・Senese・Pollock・神奈川県・大阪教育大学・エディンバラ大学・イリノイ大学・NOAA 等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/kori-to-shio.png` /
`illustrations/kori-to-shio-01.png`(氷と水だけ/氷と塩の2つの入れ物の比較。温度計と、まわり→とける氷の熱の矢印)/
`illustrations/kori-to-shio-02.png`(氷の表面のアップ。水のつぶの「はなれる」「くっつく」のつり合いと、塩のつぶがくっつくのをじゃまする様子)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/kori-to-shio-01.png` … `articles/kori-to-shio.md` 28行目の📎(「氷水は、0℃より冷たくならない」節の末尾、「すると温度計の目もりは、0℃をこえて、するすると下がっていきます。」の直後)
- `illustrations/kori-to-shio-02.png` … `articles/kori-to-shio.md` 86行目の📎(「2つめのカギ:塩水は、0℃では凍らない」節、「塩のつぶは、このボールのような役わりをしています。」の直後)
