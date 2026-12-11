# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前)の `articles/kusuguri.md` の行番号。整形後は `articles/kusuguri.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「自分でくすぐっても、くすぐったくないのはなぜ?」(`articles/kusuguri.md`)用イラスト一式
**確定タイトル**: 「自分でくすぐっても、くすぐったくないのはなぜ? ロボットで「一瞬の遅れ」を入れると、くすぐったさが強くなる」(53字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・連濁 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- **この記事の画像には数字を1つも描かない**(タイトルにも数字が無い)。プロンプト本文の数字が画像に紛れ込まないよう、
  比率・大きさ・本数・メーターの目安などは**すべて英単語で書き**、アラビア数字は色コードの中にしか出てこないようにしている。
- **人の体の描き方を固定している(この記事で最も崩れやすい点)**。下の「人物の扱い」のとおり、全画像とも
  **「袖口から先の手だけ」**を描き、顔・頭・胴体・わきの下・おなかは描かない。手の本数・袖の色・どこから画面に入るかを
  画像ごとに指定し、同じ人の手は同じ袖の色、別の人の手は別の袖の色にして、「自分の手」か「人の手」かを色で区別できるようにしている。
  生成AIは指の本数を間違えやすいため、「親指と4本の指」を英単語で指定し、確認ポイントに入れている。
- **脳の部位は描かない**。📎マーカーは「『小脳』と『体性感覚野』をラベルで示してよい」(任意)としているが、生成AIは部位の位置を
  誤りやすく(小脳を前側に描く等)、解剖学的な誤りを子ども向けの図に入れる危険の方が大きい。そのため脳は**真上から見た脳全体のアイコン**
  (左右の半分に分かれた丸い形。真上からなので、小脳の位置を誤って描きようがない)にし、「脳」とだけラベルを付ける。
  これにより、マーカーの「『小脳だけ』に見えない描き方にする」も満たす(部位を1つも強調しない)。
- イラスト1は、左右のパネルで**レイアウト・脳の大きさ・くすぐられる手の位置をそろえ**、ちがいを「予告の有無」と「感覚の矢印の太さ・色」だけにしている。
  左の矢印も**細いが、ちゃんと届く**ように描かせる(本文40行目「まったくのゼロになるのではありません」と矛盾させない)。
- イラスト2の3段階は、**遅れの長さだけ**で並べた(遅れなし/少し遅れる/もっと遅れる)。📎マーカーでは3段階目を
  「もっと遅れる/向きがずれる」としていたが、本文84行目は「向きのずれが大きいほど、くすぐったくなった」であり、
  「向きがずれる」を「もっと遅れる」と同じ最上段に置くと、小さな向きのずれでも最もくすぐったいと読めてしまう。
  そのため向きのずれは、メーターの下に**1行の注記**(本文84行目の言いかえ)として分けた。
- イラスト2のメーターは**目盛り・区切り・数字の無い横長のバー**にし、塗る量は「少し/半分ほど/ほとんど」と順序だけを示す
  (本文に数値が無いため。塗る量は実験の数値ではない)。いちばん左も**空にしない**(本文76行目「あまりくすぐったくありませんでした」で、ゼロではないため)。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の丸い窓との非重複を明記している。

**人物の扱い(全画像共通・重要)**:
- **描くのは「袖口から先の手」だけ。**手は絵本調のやわらかい形(クリームの塗り+ダークブラウンの線、爪・しわ・皮ふの質感なし)で、
  年齢や肌の色を連想させない。手は必ず画面(パネル・窓)の端から短い無地の袖口つきで入ってきて、腕の残り・体は画面の外にある
  (手首で切れて宙に浮いた手は不気味に見えるため、袖口と画面の端でつなぐ)。
- **顔・頭・目・口・胴体・わきの下・おなか・素肌の腕は描かない。**子どもの体を描かない。手に顔を付けない(擬人化しない)。
- くすぐったさは、さわられている場所のまわりの**小さなくねくね線**だけで表す。汗・涙・赤み・ひっかき傷など、痛そう・苦しそう・いやがっている表現は描かない
  (顔が無いので表情で表す必要も無い)。
- くすぐる場所は**手のひら**にする(本文のロボット実験で、なでられるのが右の手のひらであるため。本文冒頭の「わきの下やおなか」は描かない)。
- 袖の色: くすぐられる本人(イラスト1の両パネル・イラスト2・カバー)=テラコッタオレンジ。イラスト1右パネルの「人」=ディープティール。
- **ロボットは研究用の簡単な装置**として描く(机の上の箱形の台+直線と丸い関節だけの細いうで)。人型・家庭用・おもちゃ風にしない。
  顔・目・画面・記号入りのボタン・ロゴを付けず、実在の製品に似せない。
- **研究者の肖像は描かない**(ブレイクモア氏を含め、人物は一切描かない)。研究室・病院・脳を調べる装置・白衣も描かない。

**安全・内容面の制約(全画像共通)**:
- **本文にない数値・固有名詞を描き込まない。**画像には数字を1つも入れない。年(1998年・1999年・2003年・2013年・2014年・2016年)、
  遅れの長さ(秒・ミリ秒。本文82行目の注記どおり原典で確認できていない)、向きのずれの角度、「1秒」、人名(ブレイクモア)、
  機関名(UCL・ユニバーシティ・カレッジ・ロンドン・モナシュ大学・フンボルト大学ベルリン)、論文名・雑誌名は**画像には入れない**。
- 脳の部位名(小脳・体性感覚野・大脳・前帯状皮質)は描かない(上記の理由)。
- 時計・砂時計・ストップウォッチは描かない(数字や「長い待ち時間」を連想させ、「1秒にも満たない、ほんの一瞬」と食い違うため)。
- 羽根・ネズミ(ラット)・動物は描かない(羽根は本文に無い道具で、ラットは本文の別の節の話のため)。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: クリーム・テラコッタオレンジ(陰影色)・ディープティール(淡色)・ダークブラウン。
  脳をピンクにしない。肌色・赤・白・黒・灰色・グラデーション・光のぼかしなど新しい色は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/kusuguri.png`、1280×670) | ✅ 生成・保存済み。画像編集なし(生成画像が1280×670)。タイトル5行が確定タイトルと一致。袖口から先の手だけで、顔・体・はだの露出なし。ロボットは箱形の装置 |
| 解説イラスト1(`illustrations/kusuguri-01.png`、「自分でくすぐる」と「人にくすぐられる」の比較。予告の有無と、感覚の矢印の太さ) | ✅ 生成・保存済み。手がパレット外の肌色(ピーチ系)だったため、PILで手の形の範囲だけ塗りをクリーム系に塗り替えた(Opus QA 1回目の指摘、2回目で塗り替え範囲を手だけに限定)。1344×756を1200×675に縮小。左「自分でくすぐる」は脳から「命令」の矢印がくすぐる手へ、「予告」の枠、手のひらから脳へ細い「弱めて受け取る」の矢印。右「人にくすぐられる」は「予告なし」、太い「そのまま強く届く」の矢印、くすぐる手は別の人(ディープティールの袖)。脳は真上から見た全体で、部位のラベルなし |
| 解説イラスト2(`illustrations/kusuguri-02.png`、ロボットの遅れ実験の装置と、遅れの長さごとのくすぐったさメーター) | ✅ 生成・保存済み。手がパレット外の肌色だったため、PILで手の形の範囲だけ塗りをクリーム系に塗り替え、装置の正面のモニター画面に見えるクリームの四角を内側の枠線ごと箱に近いティールで塗りつぶした(Opus QA 1回目の指摘。2回目で塗り替え範囲を手だけに限定し、枠線ごとの塗りつぶしに変更。3回目〜4回目でロボットの左右の球を塗り替え範囲から外した)。1344×756を1200×675に縮小。左手でロボットのうでを動かし、ロボットが右の手のひらをなでる装置。メーターは遅れなし<少し遅れる<もっと遅れるの順に長く、遅れなしも空ではない。向きのずれは下の注記。秒数・角度なし |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, red, skin tones, yellow, white, black, gray or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, uncomfortable or unpleasant. Do not draw any people, faces, heads, eyes, mouths, bodies, bellies, armpits, bare arms, children, scientists or portraits of people anywhere in the image. The only human body parts allowed are hands, and only where this prompt asks for them. Whenever a hand appears, draw it as a soft, simple, rounded picture-book hand with one thumb and four fingers, filled with cream (#fbf3e4) and outlined in dark brown, never realistic, with no fingernails, no wrinkles and no skin texture, so that it does not suggest any particular age or skin color. Each hand comes into the picture from an edge with a short, plain sleeve cuff in the color that this prompt gives, and the rest of the arm and the body are always outside the picture. Hands never have faces, never look hurt and never have sweat drops, tears, red marks or scratches. Show ticklishness only with small, playful wiggly lines drawn near the touched place, never with pain marks. Whenever a robot appears, draw it as a simple research machine on a desk, not a home robot, not a toy and not a humanoid: a low box-shaped base and thin arms made of straight parts and round joints, in deep teal (#3a6960) with cream panels and a dark brown outline, with no face, no eyes, no screen, no buttons with symbols, no logo and no resemblance to any real product. Whenever a brain appears, draw it as one simple whole brain icon seen from straight above: a rounded oval divided into a left half and a right half by one line running down its middle, with a few soft wavy lines on each half, filled with light teal (#92b5ab) with deep teal wavy lines and a dark brown outline, with no separately colored or highlighted parts, no labels for its parts, no blood vessels, no head around it and nothing realistic. Do not draw hospitals, medical machines, brain scanners, white coats, laboratories, clocks, hourglasses, stopwatches, feathers, rats, animals or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、手=クリーム+ダークブラウンの線、くすぐられる本人の袖口=テラコッタオレンジ、
イラスト1右パネルの「人」の袖口=ディープティール、ロボット=ディープティール+クリームのパネル(なでる先端はクリーム)〈採用したイラスト2では、パネルを箱に近いティールに塗りつぶした〉、
脳=淡ティール+ディープティールのしわの線、「命令」の矢印=ディープティール、感覚の矢印=テラコッタの陰影色
(弱い=細いクリーム地+陰影色の線/強い=太い陰影色の塗り)、くすぐったさのくねくね線=陰影色、
メーター=クリーム地+テラコッタオレンジの塗り、カバーの丸い窓・イラスト2の机=淡ティール、線・文字=ダークブラウン。

---

## 1. 記事カバー(`covers/kusuguri.png`, 1280×670)

タイトル後半のフック(ロボットで「一瞬の遅れ」を入れると、くすぐったさが強くなる)の実験場面を絵にする。タイトルは確定済みなので、
そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に丸い窓(ロボットと2つの手)**の左右レイアウトにする。

**注意**:
- 窓の中は、本文72行目の実験(左手でロボットのうでを動かす→ロボットが右の手のひらをなでる)を、文字なしで描く。
  手は2つだけ(同じ人なので袖口は両方テラコッタ)。顔・体は描かない。
- 「一瞬の遅れ」を絵で示す時計・砂時計は描かない(数字や長い待ち時間を連想させるため。遅れはタイトルの文字で伝える)。
- タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one large circle with a light teal (#92b5ab) fill and a thick dark brown outline, like a round window giving a close-up view. The window is vertically centered and stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the window, in the middle of its lower half, draw one simple research robot standing on a flat desk top: a low box-shaped base in deep teal (#3a6960) with a cream panel and a dark brown outline. The robot has exactly two thin arms made of straight parts and round joints. Its left arm rises from the left side of the base, reaches toward the left and ends in one small round knob. Its right arm rises from the right side of the base, bends over toward the right and ends in one small soft round tip in cream.

One hand, the left hand of a person, comes into the window from the lower left part of the window outline with a short plain terracotta orange (#e08454) sleeve cuff, and gently holds the round knob of the robot's left arm, with its fingers curled around the knob. One more hand, the right hand of the same person, comes into the window from the lower right part of the window outline with the same terracotta orange sleeve cuff. It lies open with its palm facing up toward the viewer, with the thumb and four fingers relaxed and slightly spread. The soft round tip of the robot's right arm gently touches the middle of this palm. Around this palm, draw four or five small playful wiggly lines in the shadow tone (#bf673c), showing that the palm feels ticklish.

There are exactly two hands in the image, both with the same terracotta orange sleeve cuff, and nothing else of the person is shown. The robot, both hands and the wiggly lines stay completely inside the window. Do not draw a brain, a face, a clock, an hourglass, a feather, arrows, numbers or labels anywhere.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
自分でくすぐっても、
くすぐったくないのはなぜ?
ロボットで
「一瞬の遅れ」を入れると、
くすぐったさが強くなる
The full title is 「自分でくすぐっても、くすぐったくないのはなぜ? ロボットで「一瞬の遅れ」を入れると、くすぐったさが強くなる」 and every character must match it exactly, with no characters added, removed or changed. The title contains one pair of Japanese corner brackets 「」 around 一瞬の遅れ, and both brackets must be drawn. The question mark may be drawn either narrow or full width. Choose a font size so that the longest lines, the second line and the fourth line with thirteen characters each, fit within the left area without touching the window; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the window must not overlap, and no robot part, hand or wiggly line may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, red, skin tones, yellow, white, black, gray or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, uncomfortable or unpleasant. Do not draw any people, faces, heads, eyes, mouths, bodies, bellies, armpits, bare arms, children, scientists or portraits of people anywhere in the image. The only human body parts allowed are hands, and only where this prompt asks for them. Whenever a hand appears, draw it as a soft, simple, rounded picture-book hand with one thumb and four fingers, filled with cream (#fbf3e4) and outlined in dark brown, never realistic, with no fingernails, no wrinkles and no skin texture, so that it does not suggest any particular age or skin color. Each hand comes into the picture from an edge with a short, plain sleeve cuff in the color that this prompt gives, and the rest of the arm and the body are always outside the picture. Hands never have faces, never look hurt and never have sweat drops, tears, red marks or scratches. Show ticklishness only with small, playful wiggly lines drawn near the touched place, never with pain marks. Whenever a robot appears, draw it as a simple research machine on a desk, not a home robot, not a toy and not a humanoid: a low box-shaped base and thin arms made of straight parts and round joints, in deep teal (#3a6960) with cream panels and a dark brown outline, with no face, no eyes, no screen, no buttons with symbols, no logo and no resemblance to any real product. Whenever a brain appears, draw it as one simple whole brain icon seen from straight above: a rounded oval divided into a left half and a right half by one line running down its middle, with a few soft wavy lines on each half, filled with light teal (#92b5ab) with deep teal wavy lines and a dark brown outline, with no separately colored or highlighted parts, no labels for its parts, no blood vessels, no head around it and nothing realistic. Do not draw hospitals, medical machines, brain scanners, white coats, laboratories, clocks, hourglasses, stopwatches, feathers, rats, animals or anything else that this prompt does not ask for. In this image, do not draw a brain at all.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(自分でくすぐっても、/くすぐったくないのはなぜ?/ロボットで/「一瞬の遅れ」を入れると、/くすぐったさが強くなる)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「瞬」「遅」「強」の字形崩れ、「くすぐっ」の小さい「っ」が大きい「つ」になっていないか、「ぐ」の濁点の欠落、かぎかっこ「」の欠落、「ロボット」の「ッ」の大きさに特に注意)。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右の丸い窓が重なっていないか。ロボット・手・くねくね線がタイトル側にはみ出していないか。
- **人物の扱い(最重要)**: 手が**ちょうど2つ**で、どちらもテラコッタの袖口つきで窓のふちから入っているか。顔・頭・体・素肌の腕が描かれていないか。指の本数が親指を含めて5本か(6本・4本になっていないか。左手は握っているので見える指が少なくてよい)。爪・しわ・肌色(ピンク・ベージュ)になっていないか。
- 左手がロボットの左のうでの先(丸いつまみ)を持ち、ロボットの右のうでの先(やわらかい丸い先端)が右の手のひらに触れているか。左手が直接右手に触れていないか。
- ロボットが机の上の箱形の装置で、人型・顔・目・画面・ロゴ・実在の製品に似た形になっていないか。
- くねくね線が手のひらのまわりにあり、汗・涙・赤み・傷に見えないか。時計・砂時計・羽根・脳が描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシック等の日本語フォントで5行を描く。この環境には IPAGothic がインストール済み)。

---

## 2. 解説イラスト1: 「自分でくすぐる」と「人にくすぐられる」の比較(`illustrations/kusuguri-01.png`)

本文該当箇所: 46行目の📎(「脳は、動く前に『予告』を出している」節の末尾)。要旨:
- 左「自分でくすぐる」: 脳が手に「命令」を出し(本文30行目)、同時に「予告」を作る(本文32行目)。予告どおりの感覚が手から届くと、
  脳はそれを弱めて受け取る(本文38行目)。ただし、ゼロにはならない(本文40行目「さわられたことは、ちゃんと分かります。ただ、ずっと弱く感じる」)。
- 右「人にくすぐられる」: 自分の脳には予告が作れないので、感覚は弱められず、そのまま強く届く(本文44行目)。
- 📎マーカーの指示: 左=小さな矢印・うすい色、右=大きな矢印・こい色。

**重要(仕組みを歪めない)**:
- 左右のパネルで、脳の大きさ・位置、くすぐられる手(テラコッタの袖口)の位置をそろえる。ちがいは「くすぐる手が自分か人か(袖口の色)」「命令の矢印と予告のカードの有無」「感覚の矢印の太さ・色」「くねくね線の数」だけにする。
- 左の感覚の矢印は**細くうすいが、脳まで届く**。矢印を途中で止めたり消したりしない(「感じない」と誤解させないため)。
- 「命令」の矢印は脳から**くすぐる側の手**へ、感覚の矢印は**くすぐられる手のひら**から脳へ向かう。向きを取り違えない。
- 右パネルには「命令」の矢印を描かない(くすぐっている人の脳はこの図に出てこないため)。
- **脳の部位(小脳・体性感覚野)は描かず、ラベルも付けない。**脳は真上から見た脳全体のアイコンで、「脳」とだけ書く。
  (📎マーカーは部位のラベルを「示してよい」としているが任意。生成AIが部位の位置を誤る危険を避ける。小脳の働きは直後の本文48〜66行目が文章で説明する)
- くすぐる場所は手のひら(わきの下・おなかは描かない)。手は「袖口から先」だけ。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, picture-style comparison for children, not a technical chart: there are no axes, no grids, no scales, no numbers and no sentences of explanation anywhere.

Draw two panels of the same size side by side, each a rounded rectangle with a cream fill and a dark brown outline, with a clear gap between them. Above the left panel, centered on it, write the Japanese label 「自分でくすぐる」 in bold. Above the right panel, centered on it, write the Japanese label 「人にくすぐられる」 in bold. Both panels use the same layout, so that they are easy to compare.

In each panel, in the upper middle, draw one brain icon, the same size and at the same position in both panels, and write the small label 「脳」 just to the left of it. In the lower middle of each panel, at the same position in both panels, one open hand comes up into the panel from the bottom edge of the panel with a short plain terracotta orange (#e08454) sleeve cuff, with its palm facing the viewer and its thumb and four fingers relaxed and slightly spread. This is the hand that is being tickled.

In the left panel, the person tickles their own palm: one more hand comes into the panel from the lower left corner of the panel with the same terracotta orange sleeve cuff, and the tip of its pointing finger gently touches the middle of the open palm, with its other fingers curled. Both hands in the left panel have the same terracotta orange sleeve cuff, so it is clear that they belong to the same person.

In the right panel, someone else tickles the palm: one hand comes into the panel from the right edge of the panel with a short plain deep teal (#3a6960) sleeve cuff, a different color from the terracotta orange sleeve cuff of the open hand, and the tip of its pointing finger gently touches the middle of the open palm, with its other fingers curled.

In the left panel only, draw one deep teal arrow that starts at the lower left of the brain and ends with its tip at the sleeve cuff of the tickling hand that comes from the lower left corner, and write the small label 「命令」 beside the middle of this arrow, on its left. Also in the left panel only, to the right of the brain, draw one small rounded card with a cream fill and a dashed deep teal outline containing the word 「予告」, joined to the brain by one short thin deep teal line.

In the right panel, there is no arrow going from the brain to any hand and there is no card. In the place where the left panel has the card, to the right of the brain, write only the small words 「予告なし」 in dark brown, with no card or frame around them.

In both panels, draw one arrow that starts at the middle of the open palm and goes straight up to the bottom of the brain, ending with its tip touching the brain. In the left panel this arrow is thin and pale: a slim arrow with a cream fill and a thin shadow tone (#bf673c) outline, so that the feeling arrives weakened but still clearly reaches the brain. Just to the right of this thin arrow, write the small label 「弱めて受け取る」. In the right panel this arrow is thick and strong: a wide arrow filled solid with the shadow tone (#bf673c), about three times as wide as the thin arrow in the left panel. Just to the left of this thick arrow, write the small label 「そのまま強く届く」.

Around the touched palm in the left panel, draw only two small, short wiggly lines in the shadow tone. Around the touched palm in the right panel, draw five or six larger wiggly lines in the shadow tone. This shows that the tickle is felt weakly in the left panel and strongly in the right panel.

There are exactly two brains and exactly four hands in the image: two hands in the left panel, both with terracotta orange sleeve cuffs, and two hands in the right panel, one with a terracotta orange sleeve cuff and one with a deep teal sleeve cuff. There is exactly one card, in the left panel. Do not label, color or highlight any part of the brain. Keep a clear empty margin above the top labels, below the panels and at the left and right edges, about one twelfth of the image height, so that no text, hand, arrow or panel touches or is cut off by the edges. The labels must not overlap the hands, the arrows or the brains.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, red, skin tones, yellow, white, black, gray or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, uncomfortable or unpleasant. Do not draw any people, faces, heads, eyes, mouths, bodies, bellies, armpits, bare arms, children, scientists or portraits of people anywhere in the image. The only human body parts allowed are hands, and only where this prompt asks for them. Whenever a hand appears, draw it as a soft, simple, rounded picture-book hand with one thumb and four fingers, filled with cream (#fbf3e4) and outlined in dark brown, never realistic, with no fingernails, no wrinkles and no skin texture, so that it does not suggest any particular age or skin color. Each hand comes into the picture from an edge with a short, plain sleeve cuff in the color that this prompt gives, and the rest of the arm and the body are always outside the picture. Hands never have faces, never look hurt and never have sweat drops, tears, red marks or scratches. Show ticklishness only with small, playful wiggly lines drawn near the touched place, never with pain marks. Whenever a robot appears, draw it as a simple research machine on a desk, not a home robot, not a toy and not a humanoid: a low box-shaped base and thin arms made of straight parts and round joints, in deep teal (#3a6960) with cream panels and a dark brown outline, with no face, no eyes, no screen, no buttons with symbols, no logo and no resemblance to any real product. Whenever a brain appears, draw it as one simple whole brain icon seen from straight above: a rounded oval divided into a left half and a right half by one line running down its middle, with a few soft wavy lines on each half, filled with light teal (#92b5ab) with deep teal wavy lines and a dark brown outline, with no separately colored or highlighted parts, no labels for its parts, no blood vessels, no head around it and nothing realistic. Do not draw hospitals, medical machines, brain scanners, white coats, laboratories, clocks, hourglasses, stopwatches, feathers, rats, animals or anything else that this prompt does not ask for. In this image, do not draw a robot at all.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words: 「自分でくすぐる」「人にくすぐられる」「命令」「予告」「予告なし」「弱めて受け取る」「そのまま強く届く」, each written exactly once, and 「脳」, written exactly twice, once in each panel. Do not draw any brain part names, numbers, other text, letters, English words, units, symbols used as text or color codes anywhere in the image.
```

**生成後の確認ポイント**:
- **左右の取り違えがないか(最重要)**: 左「自分でくすぐる」=くすぐる手も袖口がテラコッタ(同じ人)・「命令」の矢印あり・「予告」のカードあり・細くうすい感覚の矢印・「弱めて受け取る」/右「人にくすぐられる」=くすぐる手の袖口がディープティール(別の人)・命令の矢印なし・「予告なし」・太くこい感覚の矢印・「そのまま強く届く」。
- **矢印の向き(最重要)**: 「命令」の矢印が脳→くすぐる手(左下から入る手)に向いているか。感覚の矢印が左右とも、くすぐられる手のひら→脳に向いているか(逆向きになっていないか)。
- **左の感覚の矢印が脳まで届いているか(最重要)**: 途中で切れている・点線で消えかけている・描かれていない場合は不採用(本文40行目「まったくのゼロになるのではありません」と矛盾するため)。右の矢印が左よりはっきり太く、こい色か。
- **脳の部位が描かれていないか(最重要)**: 脳が真上から見た全体のアイコンで、一部だけ色が違う・丸で囲まれている・「小脳」「体性感覚野」「大脳」等の文字が付いていない、か。横から見た脳(小脳のふくらみが見える形)になっている場合は、位置が正しくても不採用にして再生成する(部位を誤って描く危険を避ける方針のため)。
- **人物の扱い(最重要)**: 手が**ちょうど4つ**(各パネル2つ)で、すべて袖口つきでパネルの端から入っているか。顔・頭・体・素肌の腕・わきの下・おなかが描かれていないか。指の本数が親指を含めて5本か(くすぐる手は人さし指以外を曲げているので、見える指が少なくてよい)。肌色・爪・しわが無いか。
- くねくね線が左は少なく小さく、右は多く大きいか。汗・涙・赤み・傷に見えないか。
- 脳がちょうど2つで、左右で同じ大きさ・同じ位置か。ピンク・赤になっていないか。
- 9個の文字(自分でくすぐる/人にくすぐられる/脳(2か所)/命令/予告/予告なし/弱めて受け取る/そのまま強く届く)が崩れていないか(「脳」「令」「予」「弱」「届」の字形、「くすぐ」の濁点に注意)、端で切れていないか。数字・英字・色コードが紛れ込んでいないか。

---

## 3. 解説イラスト2: ロボットの遅れ実験と、くすぐったさのメーター(`illustrations/kusuguri-02.png`)

本文該当箇所: 92行目の📎(「ロボットを使うと、自分でくすぐれる?」節の末尾)。要旨:
- 上の段: 左手でロボットのうでを動かす → ロボットが右の手のひらをなでる(本文72〜74行目)。
- 下の段: 遅れの長さごとのくすぐったさを、メーター3つで示す。
  - 遅れなし=あまりくすぐったくない(本文76行目「左手を動かしたとたんに右手がなでられると、あまりくすぐったくありませんでした」)
  - 少し遅れる=くすぐったい(本文78〜82行目「遅れを入れたのです」「くすぐったさが強くなりました」)
  - もっと遅れる=もっとくすぐったい(本文82行目「遅れを長くするほど、くすぐったく感じたのです」)
- メーターの下に注記: なでる向きをずらしたときも、ずれが大きいほどくすぐったい(本文84行目)。

**重要(仕組みを歪めない)**:
- **具体的な秒数・角度は書かない**(📎マーカーの指示。本文の注記のとおり、原典で数値を確認できていない)。時計・砂時計・目盛りも描かない。
- 📎マーカーの3段階目「もっと遅れる/向きがずれる」は、**「もっと遅れる」だけにして、向きのずれは注記に分けた**。本文84行目は
  「ずれが大きいほど、くすぐったくなりました」であり、「向きがずれる」を最上段に置くと、小さなずれでも最もくすぐったいと読めるため。
  (この分け方の是非は `writer`/`note-qa` の確認対象。マーカーどおりの表記に戻す場合は、注記を消して3段階目のラベルを「もっと遅れる/向きがずれる」にする)
- メーターの塗る量は「少し/半分ほど/ほとんど」と**順序だけ**を示す目安で、実験の数値ではない。左のメーターも空にしない(「あまりくすぐったくない」はゼロではないため)。
- 実験の装置は本文の言い方(「ロボットのうで」「右の手のひらをなでる」)に合わせ、ロボットは1台、うでは2本(左手が持つうで/手のひらをなでるうで)にする。
  なでる先端は「やわらかい丸い先」とし、羽根やブラシなど本文に無い道具にしない。
- 手は同じ人の左手と右手の2つだけ(袖口は両方テラコッタ)。顔・体は描かない。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple picture for children, not a technical chart: there are no axes, no grids, no scales, no tick marks, no angle marks, no clocks, no timers, no hourglasses and no numbers anywhere.

The upper half of the image shows the robot experiment. Across the upper half, draw one long flat desk top in light teal (#92b5ab) with a dark brown outline. In the middle of the desk top, draw one simple research robot: a low box-shaped base in deep teal (#3a6960) with a cream panel and a dark brown outline. The robot has exactly two thin arms made of straight parts and round joints. Its left arm reaches out to the left and ends in one small round knob. Its right arm reaches out to the right, bends down and ends in one small soft round tip in cream.

On the left, the left hand of a person comes into the picture from the left edge of the image with a short plain terracotta orange (#e08454) sleeve cuff, and gently holds the round knob of the robot's left arm, with its fingers curled around the knob. Next to this hand, draw one short curved deep teal double-headed arrow showing that the hand moves the robot's arm back and forth. Below this hand, write the Japanese label 「左手で、ロボットのうでを動かす」.

On the right, the right hand of the same person comes into the picture from the right edge of the image with the same terracotta orange sleeve cuff. It rests on the desk top, open, with its palm facing up toward the viewer and its thumb and four fingers relaxed and slightly spread. The soft round tip of the robot's right arm gently strokes the middle of this palm; next to the tip, draw one short curved deep teal double-headed arrow showing the stroking movement, and around the palm draw three small playful wiggly lines in the shadow tone (#bf673c). Below this hand, write the Japanese label 「ロボットが、右の手のひらをなでる」.

There are exactly two hands in the image, both with the same terracotta orange sleeve cuff, and nothing else of the person is shown. The left hand does not touch the right hand.

Below the robot scene, draw one thin dark brown horizontal line across the image to separate the upper half from the lower half. In the lower half, draw three tickle meters side by side, evenly spaced, all exactly the same size and at the same height. Each tickle meter is one long horizontal rounded bar with a dark brown outline and a cream inside, like a progress bar, with no tick marks, no segments, no dividing lines, no scale and no numbers. Part of each bar, starting from its left end, is filled with terracotta orange (#e08454). Above each meter, centered on it, write its condition in bold, and below each meter, centered on it, write its result.

The left meter is filled only a little, about one fifth of its length, but it is not empty. Above it write 「遅れなし」 and below it write 「あまりくすぐったくない」. The middle meter is filled about half of its length. Above it write 「少し遅れる」 and below it write 「くすぐったい」. The right meter is filled almost completely, about four fifths of its length, but not entirely. Above it write 「もっと遅れる」 and below it write 「もっとくすぐったい」. The filled part grows clearly from left to right.

Below the three meters, centered across the whole image, draw one rounded rectangle with a cream fill and a thin dark brown outline containing the Japanese sentence 「なでる向きをずらしたときも、ずれが大きいほどくすぐったい」 in dark brown.

Keep a clear empty margin above the desk top, below the bottom rounded rectangle and at the left and right edges, about one twelfth of the image height, so that no text, hand, robot part or meter touches or is cut off by the edges, except that the two sleeve cuffs touch the left and right edges where the hands come in. The labels must not overlap the hands, the robot or the meters.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, red, skin tones, yellow, white, black, gray or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, uncomfortable or unpleasant. Do not draw any people, faces, heads, eyes, mouths, bodies, bellies, armpits, bare arms, children, scientists or portraits of people anywhere in the image. The only human body parts allowed are hands, and only where this prompt asks for them. Whenever a hand appears, draw it as a soft, simple, rounded picture-book hand with one thumb and four fingers, filled with cream (#fbf3e4) and outlined in dark brown, never realistic, with no fingernails, no wrinkles and no skin texture, so that it does not suggest any particular age or skin color. Each hand comes into the picture from an edge with a short, plain sleeve cuff in the color that this prompt gives, and the rest of the arm and the body are always outside the picture. Hands never have faces, never look hurt and never have sweat drops, tears, red marks or scratches. Show ticklishness only with small, playful wiggly lines drawn near the touched place, never with pain marks. Whenever a robot appears, draw it as a simple research machine on a desk, not a home robot, not a toy and not a humanoid: a low box-shaped base and thin arms made of straight parts and round joints, in deep teal (#3a6960) with cream panels and a dark brown outline, with no face, no eyes, no screen, no buttons with symbols, no logo and no resemblance to any real product. Whenever a brain appears, draw it as one simple whole brain icon seen from straight above: a rounded oval divided into a left half and a right half by one line running down its middle, with a few soft wavy lines on each half, filled with light teal (#92b5ab) with deep teal wavy lines and a dark brown outline, with no separately colored or highlighted parts, no labels for its parts, no blood vessels, no head around it and nothing realistic. Do not draw hospitals, medical machines, brain scanners, white coats, laboratories, clocks, hourglasses, stopwatches, feathers, rats, animals or anything else that this prompt does not ask for. In this image, do not draw a brain at all.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「左手で、ロボットのうでを動かす」「ロボットが、右の手のひらをなでる」「遅れなし」「少し遅れる」「もっと遅れる」「あまりくすぐったくない」「くすぐったい」「もっとくすぐったい」「なでる向きをずらしたときも、ずれが大きいほどくすぐったい」. Do not draw any numbers, seconds, units, angles, percentages, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**生成後の確認ポイント**:
- **秒数・角度・数字が描かれていないか(最重要)**: 「秒」「ms」「度」、数字、時計・砂時計・ストップウォッチ・目盛り・メーターの区切り線が紛れ込んでいないか。
- **メーターの順序(最重要)**: 塗った部分が左→中→右の順にはっきり増えているか。左のメーターが空になっていないか(「あまりくすぐったくない」はゼロではない)。ラベルの対応が 遅れなし=あまりくすぐったくない/少し遅れる=くすぐったい/もっと遅れる=もっとくすぐったい で、取り違えていないか。3つのメーターが同じ大きさ・同じ高さか。
- **装置の対応(最重要)**: 左手がロボットの左のうでの先(丸いつまみ)を持ち、ロボットの右のうでの先が**右の手のひら**をなでているか。左右が逆(右手がうでを動かし、左の手のひらがなでられる)になっていないか。左手が右手に直接触れていないか。ロボットが1台、うでが2本か。
- **人物の扱い(最重要)**: 手が**ちょうど2つ**で、両方テラコッタの袖口つきで画像の左右の端から入っているか。顔・頭・体・素肌の腕が描かれていないか。指の本数が親指を含めて5本か(左手は握っているので見える指が少なくてよい)。肌色・爪・しわが無いか。
- ロボットが机の上の箱形の装置で、人型・顔・目・画面・ロゴ・実在の製品に似た形になっていないか。なでる先端が羽根・ブラシになっていないか。
- 9個の文字(左手で、ロボットのうでを動かす/ロボットが、右の手のひらをなでる/遅れなし/少し遅れる/もっと遅れる/あまりくすぐったくない/くすぐったい/もっとくすぐったい/なでる向きをずらしたときも、ずれが大きいほどくすぐったい)が崩れていないか(「遅」「動」「向」の字形、小さい「っ」、「ぐ」「ず」の濁点に注意)、端で切れていないか。注記の文が途中で切れていないか。英字・色コードが紛れ込んでいないか。
- メーターや文字が再生成でも崩れる場合は、下の段(メーター3つ・ラベル・注記)を PIL で作図し直す(バーの長さ・塗る量・文字は座標指定で正確に描けるため。上の段の装置の絵は Gemini の出力を使う。配色・文字はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラストは横1200px前後にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/kusuguri.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kusuguri-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kusuguri-02.png').size)"
  ```
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認(小さい「っ」、「ぐ」「ず」の濁点、「瞬」「遅」「脳」「届」の字形)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「自分でくすぐっても、くすぐったくないのはなぜ? ロボットで「一瞬の遅れ」を入れると、くすぐったさが強くなる」・53字。かぎかっこ1組)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右の丸い窓に接していないか、ロボット・手がタイトル側にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード等)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **全画像共通(最重要): 人物の扱い** — 手の数(カバー2・イラスト1は4・イラスト2は2)、すべて袖口つきで端から入っているか。顔・頭・体・素肌の腕・わきの下・おなか・子どもの体が描かれていないか。指の本数・肌色・爪・しわ。汗・涙・赤み・傷など痛そう/いやがっている表現が無いか
- [ ] 全画像共通: 袖口の色(本人=テラコッタ/イラスト1右の「人」=ディープティール)が指定どおりか
- [ ] 全画像共通: ロボットが研究用の簡単な装置で、人型・家庭用・おもちゃ風・顔・画面・ロゴ・実在の製品に似た形になっていないか
- [ ] イラスト1: 左右の対応(命令の矢印・予告のカード・細い矢印・「弱めて受け取る」は左だけ/「予告なし」・太い矢印・「そのまま強く届く」は右だけ)、矢印の向き、左の細い矢印が脳まで届いているか確認(最重要)
- [ ] イラスト1: 脳が真上から見た全体のアイコンで、部位の色分け・強調・部位名(小脳・体性感覚野等)が無いか確認(最重要)
- [ ] イラスト2: 左手がうでを動かし、右の手のひらがなでられているか(左右が逆でないか)。メーターが左→右に増え、左が空でないか。ラベルの対応が正しいか(最重要)
- [ ] 全画像共通: 画像内に数字が1つも無いか確認(秒・ミリ秒・角度・年・%が紛れ込んでいないか)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(手が肌色・ピンク、脳がピンクになっていないか)
- [ ] 本文にない具体的な数値・固有名詞(1998年・1999年・2003年・2013年・2016年・ブレイクモア・UCL・モナシュ大学・フンボルト大学ベルリン・遅れの秒数・ずれの角度等)、時計・砂時計・羽根・ネズミ・研究者の肖像が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/kusuguri.png` /
`illustrations/kusuguri-01.png`(「自分でくすぐる」と「人にくすぐられる」の比較。予告の有無と、感覚の矢印の太さ)/
`illustrations/kusuguri-02.png`(ロボットの遅れ実験の装置と、遅れの長さごとのくすぐったさメーター)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/kusuguri-01.png` … `articles/kusuguri.md` 46行目の📎(「脳は、動く前に『予告』を出している」節の末尾)
- `illustrations/kusuguri-02.png` … `articles/kusuguri.md` 92行目の📎(「ロボットを使うと、自分でくすぐれる?」節の末尾)
