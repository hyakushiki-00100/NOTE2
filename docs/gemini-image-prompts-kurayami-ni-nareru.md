# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-10)の `articles/kurayami-ni-nareru.md` の行番号。整形後は `articles/kurayami-ni-nareru.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「暗やみに目が慣れるのはなぜ?」(`articles/kurayami-ni-nareru.md`)用イラスト一式
**確定タイトル**: 「暗やみに目が慣れるのはなぜ? 「暗順応」は、目の中の2種類の細胞のバトンタッチ」(39字。コードで計数。「?」と直後のスペース、「2」は半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・雲・肉球 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と、指定した数字)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・細胞の数・曲線の位置の目安など)はすべて英単語で書き**、
  アラビア数字は描かせたい文字(カバーのタイトル内の「2」、イラスト2の「5〜10分ほどで交代」)と色コードの中にしか出てこないようにしている。
  イラスト1には数字を1つも描かない。
- **この記事の図は、網膜のどこに錐体・桿体があるかと、暗順応の曲線の形が主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を各確認ポイントに明記している(細胞の形・曲線・矢印・文字は座標計算と IPAゴシックで正確に描けるため。
  この環境の IPAGothic に「錐」「桿」「窩」「〜」の字形があることは描画して確認済み)。
  1. **中心窩に桿体を描かない。**イラスト1の拡大図では、まんなか(中心窩)の区間を**錐体だけ**にし、桿体を1本も置かない
     (本文120行目「錐体がぎっしり集まっていて、桿体はほとんどいません」、122行目「いちばん中心には、桿体がまったくいない部分もあります」)。
     左の目の模式図の中にも細胞は描かない。
  2. **桿体が多い所は「まんなかから少しはなれた所」にする。**拡大図は中心窩から「少しはなれた所」までの範囲だけを描き、その外側(網膜の遠いはし)は描かない。
     桿体の数は中心から外へ向かって増えていき、拡大図のはしで多くなる形にする(📎マーカー「まんなかから少しはなれると桿体が多くなる」)。
     網膜のいちばん遠いはしまで描いて「はしに行くほど桿体が多い」と読める図にはしない(本文134行目は「桿体がいちばん多い場所」があることを前提にしているため)。
  3. **盲点・視神経は描かない。**目の模式図の奥から管(視神経)を出さず、拡大図の細胞の並びにすき間(細胞のいない所)も作らない。
     盲点は本文で扱っておらず、描くと「桿体の多い所」や「中心窩」と取り違えられるおそれがあるため。
  4. **グラフの縦軸の向きは📎マーカー(本文108行目)のとおり「下にいくほど弱い光でも見える」に固定する。**
     縦軸の上のはしに「強い光でないと/見えない」、下のはしに「弱い光でも/見える」を書き、そのあいだに**下向きの太い矢印**を置く。
     縦軸の線そのものには矢じりを付けない(ふつうのグラフのように上向きの矢じりがあると「上ほど見える」と読めてしまうため)。
     曲線は2本とも**右へ行くほど下がる**(=時間がたつほど弱い光まで見える)。上がる部分は描かせない。
  5. **グラフは2段階の形にする**: 錐体の曲線(テラコッタ)が先にすばやく下がって平らになり、「折れ目」から桿体の曲線(ディープティール)がつながって、
     錐体の平らな高さより下へゆっくり下がっていく(本文94〜96行目)。折れ目のあとも錐体の曲線を**平らな点線**で少しのばし、
     「錐体だけなら、ここまで」と添えて、桿体の曲線がそれを下回ることを目で見せる(本文94行目「すぐに限界がきます」、96行目「錐体よりずっと弱い光まで」)。
  6. **グラフに本文にない数値を描かない。**目盛り・数値は入れず、時間の目安は📎マーカーどおり「5〜10分ほどで交代」だけ(本文100行目)。
     「40分」(本文104行目)、「10分以上」(本文106行目)は描かない。
- **決めたこと(`writer`/`note-qa` の確認対象)**:
  - **細胞は顔・手足のない形だけで描く**(📎マーカーは「キャラクター表現も可」としているが採らない)。顔や目のある細胞は「細胞が目で見ている」と読めるうえ、
    生成AIがキャラクターを人物のように描きやすいため。「色の見分け名人」「暗やみの見張り番」は凡例の文字で添える。
    錐体=テラコッタの「上がとがった細身の形」、桿体=ディープティールの「細長い棒の形」で3枚とも統一する(本文52行目の形の説明に合わせる)。
  - **桿体の曲線の、折れ目より前の部分は描かない。**実際の測定では桿体も暗い所に入った直後から慣れはじめているが、折れ目より前は錐体の曲線より上にあり、
    描くと線が交差して小学生には読みにくい。本文98行目のリレーのたとえ(途中でバトンを受けとって走る)とも合う。
    ただし「桿体は5〜10分たってから慣れはじめる」と読まれないよう、桿体のラベルは「ゆっくり慣れて」とし、「慣れはじめる」とは書かない。
  - 拡大図の細胞の向き(とがった先を上にして立てる)は模式図としての描き方で、目の中での実際の向きではない。細胞の数・大きさも模式なので、
    「細胞の数や大きさは、本物どおりではありません」と注記を描き込む。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の絵(暗い部屋のパネルと細胞)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・手・顔も含む)。**写実的な目・顔の中の目・まつげ・まぶた・虹彩の模様は描かない。**目を描くのはイラスト1の
  「半分に切って横から見た眼球の模式図」だけ(血管・筋肉・視神経は描かない)。カバーとイラスト2には目を描かない。
- **暗やみを怖く描かない。**暗い部屋はディープティールの平らな塗りで静かに描き、おばけ・光る目・人影・暗がりにひそむものは描かない(トーンの「不必要に怖がらせる表現」を避ける)。
- **スマホ・画面・電球・ライト・懐中電灯(赤いライトを含む)は描かない**(本文114行目のスマホ、152行目の赤い光のライトは絵にしない。商品に見えるものを避ける)。
  映画館(本文24〜28行目)、星空・そらし目(本文116〜136行目)、赤い花・葉(本文140〜150行目)、ビタミンA・食べ物(本文156〜160行目)も描かない。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数字は、カバーのタイトル内の「2」と、イラスト2の「5〜10分ほどで交代」の「5」「10」だけ。
  「40分」「10分以上」「20〜40分」「30分」「2021年」「2019年」「約8度」「3つの種類」、物質名(ロドプシン・ビタミンA・レチナール・オプシン)、
  現象名(プルキンエ現象・夜盲症・そらし目)、機関名・人名(環境省・大阪大学・Webvision・Curcio・Alexander 等)、「盲点」「視神経」「瞳孔」「ひとみ」は**画像には入れない**。
- イラスト2の「5〜10分」の波ダッシュは本文と同じ「〜」(U+301C)。「-」(ハイフン)や「~」(半角チルダ)にしない。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、暗い部屋=ディープティール、錐体・錐体の曲線=テラコッタオレンジ、
  桿体・桿体の曲線=ディープティール、網膜=テラコッタの陰影色、線・文字=ダークブラウン。**暗さを黒・紺・グラデーションで表さない。**
  黒・灰色・白・青・紫・黄色・赤・ピンク・光のぼかしなど新しい色は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/kurayami-ni-nareru.png`、1280×670) | ✅ 生成済み(2026-12-21)。画像編集なし(生成画像が1280×670)。タイトル5行・一字一句一致、暗い部屋はディープティールの平らな塗りと淡ティールの線の家具、錐体(テラコッタ)→桿体(ディープティール)の矢印を確認 |
| 解説イラスト1(`illustrations/kurayami-ni-nareru-01.png`、目の模式図と、網膜を拡大した錐体と桿体の分布〈中心窩は錐体ばかり、少しはなれると桿体が多い〉) | ✅ 生成済み(2026-12-21)。生成時点では画像編集なしで採用したが、Opus QA 1回目で下記の修正を行った。細胞の並びを色でコード判定し、左から「桿桿錐桿桿/錐桿錐桿錐桿/錐×9/桿錐桿錐桿錐/桿桿錐桿桿」(まんなか錐体9・交互6・桿体4+錐体1、左右鏡写し)を確認。盲点・視神経なし、点線の光がレンズを通って中心窩のくぼみの手前まで届く。生成画像では中心窩のくぼみが裏返し(帯がレンズ側へ出っぱり、くぼみが外側)だったため、Opus QA 1回目の指摘で、PIL で帯の内側のふちだけを外側へへこませて描き直し、引き出し線をくぼみの上のふちまで延ばした。1344×756を1200×675に縮小 |
| 解説イラスト2(`illustrations/kurayami-ni-nareru-02.png`、暗い所に入ってからの時間と、どれくらい弱い光まで見えるかの2段階のグラフ〈数値目盛りなし、「5〜10分ほどで交代」だけ〉) | ✅ 生成済み(2026-12-21)。画像編集なし。縦軸の矢印は下向き、2本の曲線は右へ下がり、錐体の線が平らになって折れ目(横軸の約4分の1)で桿体の線につながり、錐体の点線より下へ下がることを確認。目盛り・数値は「5〜10分ほどで交代」以外なし。1344×756を1200×675に縮小 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and positions must follow the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as black, gray, white, blue, navy, purple, yellow, red or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. Darkness is always shown with flat deep teal, never with black, navy blue or a gradient. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: darkness is quiet and safe, with no monsters, no ghosts, no glowing eyes, no shadows of people and nothing hiding in the dark. Do not draw any people, human faces, hands or human bodies anywhere in the image, and never draw a realistic eye, an eye on a face, an iris pattern, eyelashes or eyelids. Whenever an eyeball appears, draw it only as a simple flat diagram of an eyeball cut in half and seen from the side, exactly as described in this prompt, never as a realistic or anatomical drawing, and with no blood vessels, no muscles and no nerve. Whenever a cone cell appears, draw it as one simple terracotta orange (#e08454) shape with a dark brown outline: a slender upright body with a rounded bottom and a pointed cone-shaped top. Whenever a rod cell appears, draw it as one simple deep teal (#3a6960) shape with a dark brown outline: a long, thin, straight upright rod with rounded ends, a little taller than a cone cell and about half as wide. Cells never have faces, eyes, mouths, arms, legs or clothes; they are simple shapes, not characters. Do not draw smartphones, screens, lamps, light bulbs, flashlights, stars, the Moon, movie theaters, flowers, food, carrots, vitamins, logos or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、カバーの暗い部屋のパネル=ディープティール(家具は淡ティールの細い線だけ)、
錐体=テラコッタオレンジ+ダークブラウンの線、桿体=ディープティール+ダークブラウンの線、バトン=クリーム+ダークブラウンの線、
バトンを渡す矢印=テラコッタの陰影色、眼球の模式図=クリーム地+太いダークブラウンの線、水晶体(レンズ)=淡ティール、網膜=テラコッタの陰影色の帯、
拡大図の枠=クリーム地+太いダークブラウンの線、細胞が立つ土台の帯=淡ティール、グラフの錐体の曲線=テラコッタオレンジ(折れ目のあとは同色の点線)、
グラフの桿体の曲線=ディープティール、軸・点線・矢印・引き出し線・文字=ダークブラウン。

---

## 1. 記事カバー(`covers/kurayami-ni-nareru.png`, 1280×670)

本文冒頭のフック(寝る前に電気を消すと、はじめは真っ暗で何も見えないが、しばらくすると机やカーテンの形がぼんやり浮かんでくる。本文4〜8行目)と、
タイトルの「2種類の細胞のバトンタッチ」(本文20行目、98行目のリレーのたとえ)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側の上に暗い部屋のパネル、その下に錐体と桿体がバトンを渡す絵**の左右レイアウトにする。

**注意**:
- 暗い部屋はディープティールの平らな塗り。カーテン・机・いすは**淡ティールの細い線だけ(塗りなし)**で、「ぼんやり浮かんできた」ように描く。黒・紺・グラデーションで暗さを表さない。
- 部屋には人物・ベッドで寝ている人・電気スタンド・電球・スマホ・画面・光るもの・窓の外の星や月(カーテンは閉じる)・おばけ・光る目・人影を描かない。
- 細胞は顔・目・手足のない形だけ。錐体(テラコッタ、上がとがった細身の形)が左、桿体(ディープティール、細長い棒)が右で、バトンは**錐体 → 桿体**の向きに渡す(本文98行目「最初に走るのが錐体、途中でバトンを受けとって長い距離を走るのが桿体」)。
- 人物の顔・目は描かない(写実的な目も模式図の目も、カバーには描かない)。グラフ・眼球はカバーに描かない(仕組みはイラスト1・2で示す)。
- タイトル以外の文字は入れない。数字はタイトルの「2」だけ。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one rounded rectangle panel in the upper part, starting a clear margin below the top edge and ending a little below the middle of the image height, at about three fifths of the image height from the top. The panel has a flat deep teal (#3a6960) fill and a thick dark brown outline, and it shows a quiet bedroom at night with the light switched off, seen straight from the front. Inside the panel, draw only these few simple things, all with thin light teal (#92b5ab) outlines and no fill, so that they look faint, as if they are just starting to appear in the dark: on the back wall, one window covered by two closed curtains hanging in soft folds; on the floor below it, one simple desk with one simple chair beside it; and one thin light teal line where the wall meets the floor. Everything else in the panel is plain flat deep teal. The room is calm and safe: no bed, no person, no lamp, no light bulb, no glowing object, no smartphone or screen, no stars or Moon, no monsters, no glowing eyes and no shadows of people. The panel stays completely inside the image, with a clear margin from the top and right edges.

Below the panel, on the cream background and still within the right forty percent of the width, draw the two kinds of cells passing a baton like runners in a relay race. On the left, draw exactly one cone cell, as described in the style notes below, standing upright, about one fifth of the image height tall. On the right, with a clear gap, draw exactly one rod cell, as described in the style notes below, standing upright, a little taller than the cone cell and about half as wide. Between the two cells, at about their middle height, draw one relay baton: a short cream (#fbf3e4) tube with rounded ends and a dark brown outline, lying horizontally and floating in the air. Just above the baton, draw one curved arrow in the shadow tone (#bf673c) with a dark brown outline that starts at the right side of the cone cell, arcs over the baton and ends with its arrowhead pointing at the left side of the rod cell, showing that the baton is being passed from the cone cell to the rod cell. The cells have no faces, no eyes, no arms and no legs. The cells, the baton and the arrow do not overlap the panel, and they stay above a clear margin from the bottom edge.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
暗やみに目が
慣れるのはなぜ?
「暗順応」は、
目の中の2種類の細胞の
バトンタッチ
The full title is 「暗やみに目が慣れるのはなぜ? 「暗順応」は、目の中の2種類の細胞のバトンタッチ」 and every character must match it exactly, with no characters added, removed or changed. The third line begins with one pair of Japanese corner brackets 「」 around 暗順応, and both brackets must be drawn. The small ゃ in 暗やみ and the small ッ in バトンタッチ must be drawn small. The question mark may be drawn either narrow or full width, and the digit in the fourth line may be drawn either narrow or full width. Choose a font size so that the longest line, the fourth line with eleven characters including the digit, fits within the left area without touching the panel or the cells; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title must not overlap the panel, the cells, the baton or the arrow.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and positions must follow the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as black, gray, white, blue, navy, purple, yellow, red or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. Darkness is always shown with flat deep teal, never with black, navy blue or a gradient. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: darkness is quiet and safe, with no monsters, no ghosts, no glowing eyes, no shadows of people and nothing hiding in the dark. Do not draw any people, human faces, hands or human bodies anywhere in the image, and never draw a realistic eye, an eye on a face, an iris pattern, eyelashes or eyelids. Whenever an eyeball appears, draw it only as a simple flat diagram of an eyeball cut in half and seen from the side, exactly as described in this prompt, never as a realistic or anatomical drawing, and with no blood vessels, no muscles and no nerve. Whenever a cone cell appears, draw it as one simple terracotta orange (#e08454) shape with a dark brown outline: a slender upright body with a rounded bottom and a pointed cone-shaped top. Whenever a rod cell appears, draw it as one simple deep teal (#3a6960) shape with a dark brown outline: a long, thin, straight upright rod with rounded ends, a little taller than a cone cell and about half as wide. Cells never have faces, eyes, mouths, arms, legs or clothes; they are simple shapes, not characters. Do not draw smartphones, screens, lamps, light bulbs, flashlights, stars, the Moon, movie theaters, flowers, food, carrots, vitamins, logos or anything else that this prompt does not ask for. In this image, do not draw any eyeball and any graph, and draw exactly one cone cell and exactly one rod cell.

The only text allowed in the image is the Japanese title above, written in those five lines; the only digit allowed is the single 「2」 in 「2種類」 in the fourth line. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(暗やみに目が/慣れるのはなぜ?/「暗順応」は、/目の中の2種類の細胞の/バトンタッチ)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「暗」「慣」「順応」「種類」「細胞」の字形崩れ、「暗やみ」の小さい「ゃ」・「バトンタッチ」の小さい「ッ」が大きくなっていないか、
  「バトン」の濁点の欠落、かぎかっこ「」の欠落・片方だけ、「2」の欠落や「3」「二」への化けに特に注意)。
  「?」「2」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネル・細胞が重なっていないか。
- **暗い部屋(最重要)**: パネルがディープティールの平らな塗りで、黒・紺・グラデーションになっていないか。家具が淡ティールの細い線だけで描かれているか。
  人物・ベッドで寝ている人・電気スタンド・電球・スマホ・画面・光るもの・星・月・おばけ・光る目・人影が描かれていないか。
- **細胞とバトンの向き(最重要)**: 左が錐体(テラコッタ、上がとがった形)、右が桿体(ディープティール、細長い棒)で、矢印が**錐体 → 桿体**を向いているか。
  色と形の取り違え(テラコッタの棒・ティールのとがった形)、矢印の逆向きは本文98行目のリレーの順番と矛盾するので不採用。細胞に顔・目・手足が無いか。
- 眼球・写実的な目・グラフ・人物が描かれていないか。タイトル以外の英字・数字(「2」以外)・色コードが紛れ込んでいないか。白・黒・灰色・青が使われていないか。
- 配色がパレットから外れていて再生成でも直らない場合は、右側を PIL で描き直す(ディープティールの角丸長方形+淡ティールの線の家具、細胞=多角形と角丸長方形、バトン=角丸長方形、矢印=弧と三角形)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉)。

---

## 2. 解説イラスト1: 網膜の錐体と桿体の分布(`illustrations/kurayami-ni-nareru-01.png`)

本文該当箇所: 56行目の📎(「目の奥には、光を受け止める細胞が2種類ある」節の末尾、夜の公園で服の色が分かりにくい段落の直後)。マーカーの文言:
「網膜の錐体と桿体の分布。網膜のまんなか〈中心窩〉には錐体がぎっしり集まり、桿体はほとんどいない。まんなかから少しはなれると桿体が多くなる。錐体=色の見分け名人、桿体=暗やみの見張り番のキャラクター表現も可」

本文との対応:
- 目の奥に網膜という薄い膜がある(本文36行目)。網膜には光を受け止める視細胞がびっしりならぶ(本文38行目)。
- 錐体=明るい所で働いて色を見分ける「色の見分け名人」(本文42・46行目)。桿体=わずかな光にも反応する「暗やみの見張り番」(本文48・50行目)。
- 形: 錐体は円すい形、桿体は細長い棒の形(本文52行目)。
- 中心窩=網膜のまんなかの小さなくぼみ。物をじっと見つめるとき、その光が集まる場所(本文118行目)。錐体がぎっしり、桿体はほとんどいない(本文120行目)。
  いちばん中心には桿体がまったくいない部分もある(本文122行目)。
- まんなかから少しはなれると桿体が多くなる(📎マーカー。本文128行目「少しだけ視線をずらしてみます。すると星の光が、桿体のいる場所に届く」)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **中心窩の区間は錐体だけ(最重要)**: 拡大図のまんなかの区間には錐体を9個すき間なく並べ、**桿体は1本も置かない**。
- **桿体は外へ行くほど増える(最重要)**: まんなか → となりの区間(錐体と桿体が1つずつ交互、各側6個)→ はしの区間(桿体4本ごとに錐体1個、各側14個)。
  左右は鏡写し。拡大図の範囲は「中心窩から少しはなれた所」までで、網膜の遠いはしは描かない(上記「対策」2)。ラベルは右側のはしの区間の下にだけ付ける。
- **盲点・視神経は描かない(最重要)**: 眼球の奥から管を出さない。拡大図の細胞の並びにすき間・細胞のいない区間を作らない(上記「対策」3)。
- 中心窩は眼球の模式図で**レンズの真向かい(奥のまんなか)**に小さなくぼみとして描き、レンズの中心を通る点線(見つめた物の光)がそこに届くようにする(本文118行目)。
  点線は1本だけで、光の屈折(レンズで曲がる様子)は描かない(本文で扱っていないため)。
- 錐体と桿体は顔・手足のない形だけ(上記「決めたこと」)。名前のあとに「色の見分け名人」「暗やみの見張り番」を凡例で添える。
- 眼球は「半分に切って横から見た」模式図。虹彩の模様・まぶた・まつげ・血管・筋肉・視神経は描かない。
- 細胞の数・大きさ・向きは模式なので、「細胞の数や大きさは、本物どおりではありません」を描き込む。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture for children that shows where the two kinds of light-catching cells are in the back of the eye. It is not a medical drawing and not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

In the left part of the image, occupying roughly the left thirty percent of the width, draw one simple eyeball diagram, as if the eyeball were cut in half and seen from the side: one true round circle, about one half of the image height in diameter, vertically centered, filled with cream and with a thick dark brown outline. The left side of the circle is the front of the eye: just inside the leftmost point of the circle, draw one small light teal (#92b5ab) lens shaped like a narrow upright oval with a dark brown outline. The right half of the circle is the back of the eye: along the inside of the right half of the circle, following its curve, draw one thick band in the shadow tone (#bf673c), which is the retina. At the rightmost point of the circle, exactly opposite the lens and level with it, draw one small shallow dip in this band, which is the fovea. Draw no cells inside the eyeball. Do not draw anything else in or on the eyeball: no iris pattern, no eyelid, no eyelashes, no blood vessels, no muscles, and no nerve, stalk, tube or hole coming out of the back of the eyeball.

Draw one thin dashed dark brown straight line that starts a little outside the eyeball on the left, level with the lens, goes to the right through the center of the lens and straight across the inside of the eyeball, and ends with a small arrowhead exactly at the dip of the fovea. Just above the middle of this dashed line, inside the eyeball, write 「見つめた物の光」 in small text. Above the eyeball, write 「網膜」, with one thin dark brown leader line from the label to the upper part of the retina band. Below the eyeball, write 「中心窩(ちゅうしんか)」 with full-width parentheses, with one thin dark brown leader line from the label to the dip of the fovea. Around the dip of the fovea, draw one small dashed dark brown circle.

In the right part of the image, occupying roughly the right sixty percent of the width, draw one large rounded rectangle frame with a cream fill and a thick dark brown outline, about one half of the image height tall. Just above the frame, centered on it, write 「網膜を大きくすると」 in bold. From the small dashed circle around the fovea, draw two thin dashed dark brown lines to the upper left corner and the lower left corner of this frame, showing that the frame is a close-up of the retina around the fovea.

Inside the frame, at about its middle height, draw one long, thin, horizontal light teal band with a dark brown outline, running from near the left inside edge of the frame to near the right inside edge. On top of this band, draw one single row of cells standing upright side by side, all standing on the band with their tips pointing up. The row is centered in the frame and the left half and the right half of the row are mirror images of each other. The row has three kinds of zones. In the center zone, draw exactly nine cone cells packed tightly side by side, touching each other, with no rod cells at all among them. On each side of the center zone there is a middle zone of exactly six cells in which rod cells and cone cells alternate one by one, starting with a rod cell next to the center zone, so each middle zone has three rod cells and three cone cells. Beyond each middle zone, out to the end of the band, there is an outer zone where rod cells are crowded together and cone cells are few: four rod cells, then one cone cell, then four rod cells, then one cone cell, then four rod cells. All cone cells are the same size and all rod cells are the same size. Every cell stands on the band; no cell floats, lies down or overlaps another cell, and there are no gaps or empty places without cells along the row.

Inside the frame, above the center of the row, write 「中心窩」 in bold, and just below it draw one small dark brown triangle pointing down at the center zone. Inside the frame, below the band, directly under the center zone, write two lines, centered: 「錐体がぎっしり」 and 「桿体はほとんどいない」. Inside the frame, below the band, directly under the outer zone on the right side, write two lines, centered: 「少しはなれると」 and 「桿体が多くなる」. Do not write any label under the left zones.

Below the frame, centered under it, draw a legend in one row with a clear gap between its two parts. In the left part, draw one small cone cell and, just to its right, write two lines: 「錐体」 in bold and 「色の見分け名人」 below it. In the right part, draw one small rod cell and, just to its right, write two lines: 「桿体」 in bold and 「暗やみの見張り番」 below it. At the bottom of the image, below the legend, centered under the frame, write 「細胞の数や大きさは、本物どおりではありません」 in small text.

Keep a clear empty margin above the top labels, below the bottom note and at the left and right edges, about one twentieth of the image height, so that no text, circle, frame or cell touches or is cut off by the edges. Labels must not overlap the cells, the eyeball's lines or the frame's outline, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and positions must follow the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as black, gray, white, blue, navy, purple, yellow, red or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. Darkness is always shown with flat deep teal, never with black, navy blue or a gradient. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: darkness is quiet and safe, with no monsters, no ghosts, no glowing eyes, no shadows of people and nothing hiding in the dark. Do not draw any people, human faces, hands or human bodies anywhere in the image, and never draw a realistic eye, an eye on a face, an iris pattern, eyelashes or eyelids. Whenever an eyeball appears, draw it only as a simple flat diagram of an eyeball cut in half and seen from the side, exactly as described in this prompt, never as a realistic or anatomical drawing, and with no blood vessels, no muscles and no nerve. Whenever a cone cell appears, draw it as one simple terracotta orange (#e08454) shape with a dark brown outline: a slender upright body with a rounded bottom and a pointed cone-shaped top. Whenever a rod cell appears, draw it as one simple deep teal (#3a6960) shape with a dark brown outline: a long, thin, straight upright rod with rounded ends, a little taller than a cone cell and about half as wide. Cells never have faces, eyes, mouths, arms, legs or clothes; they are simple shapes, not characters. Do not draw smartphones, screens, lamps, light bulbs, flashlights, stars, the Moon, movie theaters, flowers, food, carrots, vitamins, logos or anything else that this prompt does not ask for. In this image, the only eyeball is the diagram on the left, and do not draw any graph, baton or room.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「見つめた物の光」「網膜」「中心窩(ちゅうしんか)」「網膜を大きくすると」「中心窩」「錐体がぎっしり」「桿体はほとんどいない」「少しはなれると」「桿体が多くなる」「錐体」「色の見分け名人」「桿体」「暗やみの見張り番」「細胞の数や大きさは、本物どおりではありません」. Do not draw any numbers, other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The arrows, triangles, dashed lines and leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **中心窩に桿体がいないか(最重要)**: 「中心窩」の三角の真下の区間が**錐体(テラコッタ・とがった形)だけ**で、桿体(ディープティールの棒)が1本も混ざっていないか。
  まんなかに桿体がある・まんなかが桿体ばかり、は本文120〜122行目と矛盾するので不採用。
- **桿体の増え方(最重要)**: まんなかから外へ向かって、桿体が**だんだん増えて**、はしの区間で多数派になっているか(まんなか=錐体だけ → 交互 → 桿体が多い)。
  逆(まんなかに桿体が多く、はしが錐体ばかり)・全体が同じ混ざり方・まんなかの区間がはしに寄っている、は不採用。左右がほぼ鏡写しか。
- **盲点・視神経が描かれていないか(最重要)**: 眼球の奥から管・柄・穴が出ていないか。細胞の並びにすき間(細胞のいない区間)が無いか。
  描かれていると「盲点」と「中心窩」「桿体の多い所」の取り違えにつながるので、再生成するか PIL で消す。
- 中心窩のくぼみが眼球の**奥のまんなか(レンズの真向かい)**にあり、点線(見つめた物の光)がレンズの中心を通ってそこに届いているか。点線がレンズで折れ曲がっていないか。
  「中心窩(ちゅうしんか)」の引き出し線がくぼみに、「網膜」の引き出し線が奥の帯に届いているか。網膜の帯が眼球の**奥(右半分)**にあるか(手前のレンズ側に描かれていないか)。
- 拡大の点線2本が、くぼみのまわりの点線の丸から右の枠の左上・左下の角へつながっているか。
- 細胞の形と色: 錐体=テラコッタで上がとがった形、桿体=ディープティールの細長い棒で錐体より細いか。凡例の色・形が拡大図と一致しているか(凡例の取り違え〈テラコッタの横に「桿体」〉が無いか)。
  細胞に顔・目・手足が無いか。
- 眼球が模式図(丸+レンズ+帯)で、虹彩の模様・まぶた・まつげ・血管・写実的な目になっていないか。人物・顔が無いか。
- 14個の文字(見つめた物の光/網膜/中心窩(ちゅうしんか)/網膜を大きくすると/中心窩/錐体がぎっしり/桿体はほとんどいない/少しはなれると/桿体が多くなる/
  錐体/色の見分け名人/桿体/暗やみの見張り番/細胞の数や大きさは、本物どおりではありません)が崩れていないか
  (**「錐」「桿」「窩」「膜」の字形**、「錐体」と「桿体」の取り違え、「ちゅうしんか」の読み、全角かっこの欠落、「見張り番」の「張」に特に注意)、端で切れていないか。
  数字・英字・色コード・「盲点」「視神経」の文字が紛れ込んでいないか。
- 白・黒・灰色・赤・ピンクが使われていないか(網膜の帯が赤・ピンクになっていないか)。
- **中心窩の区間・桿体の増え方・盲点の有無・ラベルのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (眼球=円+楕円+弧の帯、細胞=とがった多角形と角丸長方形を座標で並べる、点線・三角=線と多角形で、細胞の並び〈まんなか錐体9・交互6・桿体4+錐体1の繰り返し〉もコードで正確に指定できる。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: 暗い所での見え方が2段階で変わるグラフ(`illustrations/kurayami-ni-nareru-02.png`)

本文該当箇所: 108行目の📎(「慣れ方には『2つの段階』がある」節、環境省の「10分以上」の段落の直後)。マーカーの文言:
「暗い所に入ってからの時間〈横軸〉と、どれくらい弱い光まで見えるようになるか〈縦軸・下にいくほど弱い光が見える〉のグラフ。はじめに錐体の曲線がすばやく下がって平らになり、5〜10分ごろの「折れ目」から桿体の曲線がゆっくり下がっていく2段階の形。数値の目盛りは入れず、時間の目安〈5〜10分で交代〉だけ添える」

本文との対応:
- 錐体はすばやく慣れるが、もともと暗い所が得意ではないので、すぐに限界がくる(本文94行目)。
- 桿体は慣れるのがゆっくりだが、時間をかけて錐体よりずっと弱い光まで感じとれるようになる(本文96行目)。
- リレーのたとえ: 最初に走るのが錐体、途中でバトンを受けとって長い距離を走るのが桿体(本文98行目)。
- 暗い所に入ってから、だいたい5分から10分ほどで、主役が錐体から桿体に交代する(本文100行目)。
- 本文102〜106行目の「40分」「10分以上」は、資料によって幅がある数字として本文で文章で扱っているので、グラフには描かない(上記「対策」6)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **縦軸の向き(最重要)**: 📎マーカーどおり「**下にいくほど弱い光でも見える**」。縦軸の上のはし=「強い光でないと/見えない」、下のはし=「弱い光でも/見える」、
  そのあいだに**下向きの太い矢印**。縦軸の線には矢じりを付けない(上記「対策」4)。
- **曲線の向き(最重要)**: 曲線は2本とも右へ行くほど**下がる**か平らになるだけで、**上がる部分は無い**(慣れるほど弱い光まで見える=下へ行く。縦軸の向きと一致させる)。
- **2段階の形(最重要)**: 錐体(テラコッタ)の実線=左上から急に下がり、横軸の八分の一ほどで平らになり、五分の一ほどの「折れ目」まで平ら。
  桿体(ディープティール)の実線=折れ目でつながり、そこから**錐体の平らな高さより下へ**ゆっくり下がって、右のほうで平らに近づく。
  折れ目のあと、錐体は**平らな点線**で横軸の半分ほどまでのばし、「錐体だけなら、ここまで」と添える。桿体の線は点線より上に出ない。
- 折れ目から横軸へ点線を下ろし、横軸の下に「5〜10分ほどで交代」。折れ目に点と「バトンタッチ」。数値の目盛り・「分」の目盛り・「40分」は描かない。
- 桿体の折れ目より前の部分は描かない(上記「決めたこと」)。桿体のラベルは「ゆっくり慣れて」で、「慣れはじめる」とは書かない。
- 曲線の高さ・位置は模式で、実際の測定値の比ではない(縦軸に数値が無いので、注記は入れない)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture-book graph for children that shows how the eye gets used to the dark in two steps. It has two axes, but there are no numbers on the axes, no tick marks, no grid lines and no scale marks anywhere.

At the very top of the image, centered, write 「暗い所に入ってからの、目の慣れ方」 in bold dark brown.

Below the title, draw the graph. Leave the left part of the image, about one fifth of the width, for the labels of the vertical axis. Draw the vertical axis as one thick straight dark brown vertical line with no arrowhead at either end. Draw the horizontal axis as one thick straight dark brown horizontal line that starts at the bottom end of the vertical axis and goes to the right, ending in one arrowhead pointing right. The area between the two axes is the plot area; it is plain cream with no grid and no shading.

To the left of the vertical axis, near its top end, write two lines, right-aligned: 「強い光でないと」 and 「見えない」. To the left of the vertical axis, near its bottom end, write two lines, right-aligned: 「弱い光でも」 and 「見える」. Between these two labels, to the left of the vertical axis, draw one thick dark brown arrow pointing straight down, from just below the top label to just above the bottom label. This means that lower in the graph is better: the lower a line is, the weaker the light the eye can see. Just below the horizontal axis, near its right end, write 「暗い所に入ってからの時間」, ending under the arrowhead.

In the plot area, draw two thick smooth lines that together make one continuous two-step shape. Both lines only go down or stay flat as they go to the right; no part of either line ever goes up.

The first line is for the cone cells and is terracotta orange (#e08454). It starts at the left end of the plot area, right next to the vertical axis, at about one tenth of the plot height below the top of the plot area. It drops steeply and smoothly, then bends and becomes flat at about four tenths of the plot height below the top, reaching this flat level at about one eighth of the plot width from the vertical axis. It stays flat until about one fifth of the plot width from the vertical axis; this point is the turning point. After the turning point, the cone line continues only as a thin dashed terracotta orange line, perfectly flat at the same height, until about one half of the plot width, and ends there. Just below the right part of this dashed line, write 「錐体だけなら、ここまで」 in small text.

The second line is for the rod cells and is deep teal (#3a6960). It starts exactly at the turning point, joined to the end of the solid terracotta orange line, so that the solid lines form one continuous path with a clear bend at the turning point. From the turning point it goes down again, at first fairly quickly and then more and more gently, always staying below the dashed terracotta orange line, and it becomes almost flat at about nine tenths of the plot height below the top, at about four fifths of the plot width; then it continues almost flat to near the right end of the plot area, without touching the horizontal axis. There is no deep teal line to the left of the turning point.

At the turning point, draw one small dark brown dot. From this dot, draw one thin dashed dark brown vertical line straight down to the horizontal axis. Just below the horizontal axis, centered under this dashed line, write 「5〜10分ほどで交代」 in bold. Inside the plot area, below and to the left of the turning point, in the empty space under the flat part of the terracotta orange line, write 「バトンタッチ」, with one thin dark brown leader line from the label to the dot.

In the upper part of the plot area, to the right of the steep part of the terracotta orange line and above its flat part, draw one small cone cell, as described in the style notes below, and just to its right write two lines: 「錐体」 in bold and 「すばやく慣れる」 below it. In the lower right part of the plot area, above the flat part of the deep teal line and to the right of the end of the dashed line, draw one small rod cell, as described in the style notes below, and just to its right write three lines: 「桿体」 in bold, then 「ゆっくり慣れて」, then 「もっと弱い光まで見える」. These labels must not overlap any line.

Keep a clear empty margin above the title, below the labels under the horizontal axis and at the left and right edges, about one twentieth of the image height, so that no text, line or arrow touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and positions must follow the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as black, gray, white, blue, navy, purple, yellow, red or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. Darkness is always shown with flat deep teal, never with black, navy blue or a gradient. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: darkness is quiet and safe, with no monsters, no ghosts, no glowing eyes, no shadows of people and nothing hiding in the dark. Do not draw any people, human faces, hands or human bodies anywhere in the image, and never draw a realistic eye, an eye on a face, an iris pattern, eyelashes or eyelids. Whenever an eyeball appears, draw it only as a simple flat diagram of an eyeball cut in half and seen from the side, exactly as described in this prompt, never as a realistic or anatomical drawing, and with no blood vessels, no muscles and no nerve. Whenever a cone cell appears, draw it as one simple terracotta orange (#e08454) shape with a dark brown outline: a slender upright body with a rounded bottom and a pointed cone-shaped top. Whenever a rod cell appears, draw it as one simple deep teal (#3a6960) shape with a dark brown outline: a long, thin, straight upright rod with rounded ends, a little taller than a cone cell and about half as wide. Cells never have faces, eyes, mouths, arms, legs or clothes; they are simple shapes, not characters. Do not draw smartphones, screens, lamps, light bulbs, flashlights, stars, the Moon, movie theaters, flowers, food, carrots, vitamins, logos or anything else that this prompt does not ask for. In this image, do not draw any eyeball, room or baton; the only cells are the one small cone cell and the one small rod cell beside the labels.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「暗い所に入ってからの、目の慣れ方」「強い光でないと」「見えない」「弱い光でも」「見える」「暗い所に入ってからの時間」「錐体だけなら、ここまで」「5〜10分ほどで交代」「バトンタッチ」「錐体」「すばやく慣れる」「桿体」「ゆっくり慣れて」「もっと弱い光まで見える」. The only numbers allowed are 5 and 10, exactly where they appear in 「5〜10分ほどで交代」. Do not draw any other numbers, such as minutes, tick labels, percentages or light levels, and do not draw any other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The axes, arrows, dots, dashed lines and leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **縦軸の向き(最重要)**: 縦軸の上のはしに「強い光でないと/見えない」、下のはしに「弱い光でも/見える」があり、そのあいだの太い矢印が**下向き**か。
  上下のラベルの入れかわり・矢印が上向き・縦軸の線の上端に矢じりがある、のどれかがあると「上ほどよく見える」と読めて曲線の向きと矛盾するので不採用。
- **曲線の向き(最重要)**: 2本の曲線が右へ行くほど**下がる**か平らなだけで、上がる部分が無いか。曲線が右上がりに描かれていたら、縦軸の向きと矛盾するので不採用。
- **2段階の形(最重要)**: 錐体(テラコッタ)の実線が先に急に下がって**平らになり**、折れ目で桿体(ディープティール)の実線につながって、**平らな高さより下へ**ゆっくり下がっているか。
  折れ目がはっきり見えるか(1本のなめらかな曲線になっていると2段階が読めない)。錐体の点線が折れ目のあと平らにのび、桿体の実線がずっとその**下**にあるか。
  - よくある崩れ: 錐体と桿体の色の取り違え(先に下がる線がティール)/桿体の線が錐体の点線より上/桿体の線が折れ目より左から始まる・錐体の線と交差する/折れ目が無い/
    錐体の線が平らにならずに下がり続ける。いずれも**本文94〜100行目と矛盾する**ので不採用。
- **折れ目と時間の目安**: 折れ目が横軸の左寄り(五分の一ほど)にあり、そこから横軸へ下ろした点線の下に「5〜10分ほどで交代」があるか。「バトンタッチ」の引き出し線が折れ目の点に届いているか。
  横軸に目盛り・数値・「40分」等が描かれていないか。
- ラベルの対応: テラコッタの線の近くに錐体の形+「錐体/すばやく慣れる」、ティールの線の近くに桿体の形+「桿体/ゆっくり慣れて/もっと弱い光まで見える」か。取り違えが無いか。
  「錐体だけなら、ここまで」が点線の近くにあるか。
- 14個の文字(暗い所に入ってからの、目の慣れ方/強い光でないと/見えない/弱い光でも/見える/暗い所に入ってからの時間/錐体だけなら、ここまで/5〜10分ほどで交代/バトンタッチ/
  錐体/すばやく慣れる/桿体/ゆっくり慣れて/もっと弱い光まで見える)が崩れていないか(**「錐」「桿」の字形**、「慣」「弱」「交代」、「バトンタッチ」の小さい「ッ」と濁点に注意)、端で切れていないか。
  「5〜10」が「5-10」「5~10」「510」「15」等になっていないか。ほかの数字・英字(「min」「t」等)・色コードが紛れ込んでいないか。
- 眼球・人物・部屋・バトンの絵・白・黒・灰色・青が描かれていないか。
- **縦軸の向き・曲線の向き・2段階の形・ラベルのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (軸=線と三角形、曲線=座標の列を結んだ折れ線〈錐体: 急な下降→平ら、桿体: 折れ目から指数関数的に下がって平らに近づく〉、点線=短い線分の繰り返しで正確に描ける。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1・2は横1200px前後(16:9、1200×675px)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/kurayami-ni-nareru.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kurayami-ni-nareru-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kurayami-ni-nareru-02.png').size)"
  ```
  (この環境では、既定の `python3`〈/usr/local/bin〉で PIL が読み込めなかった〈2026-12-10 確認。`ImportError: cannot import name '_imaging'`〉。その場合は `/usr/bin/python3` で実行する)
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと眼球の円が楕円になり、曲線の形も変わるため)
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認(**「錐」「桿」「窩」「膜」「慣」の字形**、「錐体」と「桿体」の取り違え、小さい「ゃ」「ッ」、全角かっこ・かぎかっこの欠落)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「暗やみに目が慣れるのはなぜ? 「暗順応」は、目の中の2種類の細胞のバトンタッチ」・39字。かぎかっこ1組、数字は「2」だけ)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネル・細胞に接していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「cone」「rod」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **カバー: 暗い部屋がディープティールの平らな塗りで、家具が淡ティールの線だけか。人物・スマホ・電球・光るもの・おばけ・光る目が無いか。バトンの矢印が錐体(テラコッタ・とがった形)→桿体(ディープティール・棒)の向きか(最重要)**
- [ ] **イラスト1: 中心窩の区間が錐体だけで、桿体が1本もないか。外へ行くほど桿体が増え、はしの区間で多数派か。眼球の奥から視神経の管が出ていないか、細胞の並びにすき間が無いか(最重要)**
- [ ] イラスト1: 中心窩のくぼみが眼球の奥のまんなか(レンズの真向かい)にあり、見つめた物の光の点線がそこに届いているか。凡例の色・形が拡大図と一致しているか
- [ ] **イラスト2: 縦軸が「上=強い光でないと見えない/下=弱い光でも見える」で矢印が下向きか。曲線が右へ行くほど下がり(上がる部分なし)、錐体が先に平らになって、折れ目から桿体が錐体の点線より下へ続く2段階の形か(最重要)**
- [ ] イラスト2: 数字が「5〜10分ほどで交代」の 5・10 だけか(目盛り・40分・10分以上が紛れ込んでいないか)
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1・2は図全体、カバーはタイトルの焼き込みか右側の絵)
- [ ] 全画像共通: 細胞に顔・目・手足が無いか。錐体=テラコッタのとがった形、桿体=ディープティールの棒の対応が3枚で一致しているか
- [ ] 全画像共通: 人物・顔・写実的な目・まつげ・まぶた・血管が描かれていないか(目はイラスト1の模式図だけ)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(暗さが黒・紺・グラデーション、網膜が赤・ピンクになっていないか)
- [ ] 本文にない具体的な数値・固有名詞(40分・10分以上・2021年・2019年・約8度・ロドプシン・ビタミンA・プルキンエ・夜盲症・そらし目・盲点・視神経・環境省・大阪大学等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「2」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/kurayami-ni-nareru.png` /
`illustrations/kurayami-ni-nareru-01.png`(目の模式図と、網膜を拡大した錐体と桿体の分布〈中心窩は錐体ばかり、少しはなれると桿体が多い〉)/
`illustrations/kurayami-ni-nareru-02.png`(暗い所に入ってからの時間と、どれくらい弱い光まで見えるかの2段階のグラフ〈数値目盛りなし、「5〜10分ほどで交代」だけ〉)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/kurayami-ni-nareru-01.png` … `articles/kurayami-ni-nareru.md` 56行目の📎(「目の奥には、光を受け止める細胞が2種類ある」節の末尾、「夜の公園で、友だちの服の色が分かりにくかったことはありませんか。…」の段落の直後)
- `illustrations/kurayami-ni-nareru-02.png` … `articles/kurayami-ni-nareru.md` 108行目の📎(「慣れ方には『2つの段階』がある」節、「星空を観察するときの目安として、環境省は…」の段落の直後)
