# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は整形前の下書き(`articles/manhole-no-futa.md`、2026-12-10 時点)の行番号。整形後は、`note-formatter` が作る貼り付け手順ファイル(`articles/manhole-no-futa.paste-guide.md` の想定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「マンホールのふたは、なぜ丸いの?」(`articles/manhole-no-futa.md`)用イラスト一式
**確定タイトル**: 「マンホールのふたは、なぜ丸いの? 「ルーローの三角形」なら、丸でなくても穴に落ちない」(42字。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・ライデンフロスト効果・近日点・連濁 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字・cm)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・角度の目安など)はすべて英単語で書き**、
  アラビア数字は描かせたいラベル(「10cm」「11cm」「約14cm」「平行な2本の線」の「2」)と色コードの中にしか出てこないようにしている。
  ラテン文字はラベルの「cm」だけを例外として許可している。
- **この記事は図形そのものが主役で、幾何学的な正確さが最重要。**生成AIは図形の比率を崩しやすいため、次の点を具体的に書き、
  確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は **PIL で作図し直す**方針を各確認ポイントに明記している
  (円・直線・弧・平行線は座標計算で正確に描けるため)。
  1. **ルーローの三角形がただの「角の丸い三角形」や「おにぎり形の丸」にならないようにする。**「正三角形の各頂点を中心に、
     一辺の長さを半径とする弧で、向かい側の2頂点を結ぶ」という作り方そのものを英文で指定し、さらに「3つの角はとがっていて、
     角の大きさは約120度(英単語で指定)」「高さ(上の角から下の弧の最下点まで)と幅(下の2つの角の間)がちょうど同じ」
     「下の弧は下の2つの角より、幅の七分の一ほどしか下にふくらまない」と、目で確かめられる条件で書いている。
  2. **平行な2本の線の間で回しても幅が変わらない**ことを崩さないよう、イラスト2の下段は「コマごとに別々の線」ではなく
     **画像の横いっぱいに伸びる1組の平行線(線路の2本のレールのような)**の間に、向きの違う3つのルーローの三角形を並べる構成にした。
     線の組が1つなので、間かくがコマごとに変わる崩れが起きにくい。各図形が上下の線にふれる点に小さな点を付け、「ちゃんと両方にふれている」ことを目視で確認できるようにしている。
     向きは、生成AIが描き分けやすく、検証しやすい3つ(角が真上/角が真右で左の2つの角が縦に並ぶ/角が真下)に限定している。
  3. **穴とふたの大小関係を逆にしない。**「ふたの一辺(直径)が11、穴の一辺(直径)が10」の比を「穴はふたの十一分の十」と英単語で指定し、
     「ふたは必ず穴より少しだけ大きい。小さくも同じ大きさにもしない」と明記している。
  4. **正方形の対角線が一辺の約1.41倍**であること、**立てたふた(上から見ると細い棒)の長さ=ふたの一辺**が、対角線より短く穴の中に収まること
     (棒の両端と穴の角の間に、対角線の九分の一ほどのすき間が見える)、丸い穴では棒の両端が穴のふちから**はみ出す**こと
     (穴の直径の二十分の一ほど)を、すべて比で指定している。
  5. 遠近法(ななめから見た図)を使わず、**すべて「真上から見た図」または「正面から見た図」**にしている。遠近法を使うと
     正方形・円・比率が崩れ、正しいかどうかをコードで測れなくなるため。イラスト1には「上から見たところ」のラベルを付けている。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の絵(パネル)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・作業員・手・指・顔・目も含む)。**コンパスも手で持たせず、図として宙に置く。**
  本文34行目「本物のマンホールのふたは、開けたり、上で遊んだり、穴をのぞいたりしないでくださいね」と矛盾しないよう、
  ふたを開ける・上で遊ぶ・穴をのぞく場面は描かない。穴は平らな濃いティールの形にして、深い穴・暗い奈落のような怖い描き方にしない。
- **本物のマンホールのふたの模様・自治体のデザイン(ご当地マンホール等)・文字・ロゴ・紋章は描かない。**ふたは模様の無い単色の平らな形にする。
  格子模様・ボルト・穴・さびも描かない。
- **ルーローの三角形のふたが実際の道路に使われているようには描かない**(本文146行目「実際の道路でこの形のふたが使われているかどうかは、
  たしかな情報を確認できませんでした」)。カバーでも、道路・車・白線・建物は描かず、模様の無いパネルの上に置いた「形」として描く。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数値は、イラスト1の「10cm」「11cm」「約14cm」と、イラスト2の「平行な2本の線」の「2」だけ。
  「1.41倍」「√2」「三平方の定理」「定幅図形」「5cm」「15.7cm」「60度」「360度」、人名(フランツ・ルーロー/バルビエ)、
  「19世紀」「ドイツ」「イギリス」「50ペンス硬貨」、組織名(東京都下水道局・NTT東日本・乗りものニュース・現代ビジネス 等)、「ハンドホール」は**画像には入れない**。
- イラストの数字ラベルは本文と一字一句合わせる: 「10cm」(本文40・52・62行目)、「11cm」(本文40・52・56・60行目)、「約14cm」(本文52行目「対角線はおよそ14cm」、📎マーカー64行目「対角線(約14cm)」)。
  「cm」は半角の小文字で描く(「センチ」「㎝」にしない)。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、ふた=テラコッタオレンジ、穴=ディープティール、地面・パネル=淡ティール、
  線・文字=ダークブラウン。鉄のふたらしく見せるための灰色・銀色・黒・金属の光沢は使わない。黄色・白・青・グラデーションなど新しい色も使わない。
- 指定していないもの(車・道路の白線・建物・標識・下水の水・ネズミ等の動物・工具・はしご)は描かない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/manhole-no-futa.png`、1280×670) | ✅ 生成・保存済み。画像編集なし(生成画像が1280×670)。タイトル5行が確定タイトルと一致。丸いふたとルーローの三角形のふたの幅がほぼ同じ(239px・238px)で、ルーローの三角形の高さ÷幅は約0.97 |
| 解説イラスト1(`illustrations/manhole-no-futa-01.png`、四角いふたは対角線の向きで穴を通りぬけ、丸いふたはどう立てても通りぬけられない比較) | ✅ 生成・保存済み。四角いふたの段は画像編集なし(ふた183px:穴165pxで11:10、立てたふたの長さはふたの一辺とほぼ同じ)。丸いふたの段は、立てたふた(棒)が直径の約1.15倍の長さに描かれ、穴からのはみ出しが大きすぎたため、PILで穴・棒・点線の棒を描き直し、棒の長さをふたの直径(11cm分)と同じにした。1344×756を1200×675に縮小 |
| 解説イラスト2(`illustrations/manhole-no-futa-02.png`、ルーローの三角形の作り方と、平行な2本の線の間で回しても幅が変わらない様子) | ✅ 生成・保存済み。作り方の4コマ目(完成したルーローの三角形)に、三角形の中心にコンパスがあるような絵と、正三角形だけを塗った色分けがあり、作り方を誤解させるおそれがあったため、PILで4コマ目の中身を描き直した(正三角形の各頂点を中心に一辺を半径とする弧3本で囲んだ形を、テラコッタで塗った)。2〜3コマ目(針を置く角と弧の位置)、下段の回転の3コマはそのまま。1152×864を1200×900に拡大 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: every shape is drawn flat, seen straight from above or straight from the front, so that its true shape and size can be seen. Geometric accuracy is the most important thing in this image: circles must be truly round, straight lines must be truly straight, parallel lines must be truly parallel, squares must have four equal sides and four right angles, equilateral triangles must have three equal sides, arcs must be smooth parts of true circles, and all sizes must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, yellow or blue, and do not use gradients, metallic shine, textures, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous; a hole is drawn as a flat dark shape, never as a deep, dark pit. Do not draw any people, workers, human faces, eyes, hands, fingers or human bodies anywhere in the image. Whenever a manhole cover appears, draw it as a plain flat shape in one fill color with a dark brown outline; never copy the pattern, emblem, city design, letters, numbers or logo of any real manhole cover, and do not add grid patterns, bolts, holes, handles or rust. Do not draw cars, roads with lane markings, buildings, signs, water, animals, tools, ladders or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、ふた(丸・四角・ルーローの三角形)=テラコッタオレンジ、穴=ディープティール、
地面・カバーのパネル=淡ティール、線・文字・寸法線・矢印=ダークブラウン、正方形の対角線(点線)=クリーム、
イラスト2の正三角形=細いダークブラウンの線、いまかいている弧=太いテラコッタ、前にかいた弧=太いダークブラウン、
完成したルーローの三角形(上段)=淡ティールの塗り、下段のルーローの三角形=テラコッタの塗り、コンパス=ディープティール、
図形が線にふれる点=ディープティールの小さな点。

---

## 1. 記事カバー(`covers/manhole-no-futa.png`, 1280×670)

本文冒頭のフック(マンホールのふたはなぜ丸い? じつは、おにぎりのような形のふたでも穴に落ちないように作れる。本文4〜18行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に淡ティールのパネルと
2つのふた(上=丸いふた/下=ルーローの三角形のふた)**の左右レイアウトにする。

**注意**:
- ふたは2つとも模様の無いテラコッタの平らな形。本物のふたの模様・自治体のデザイン・文字・ロゴは描かない。
- **ルーローの三角形は、角の丸い三角形にしない**(作り方を英文で指定済み)。丸いふたの直径とルーローの三角形の幅は同じにする
  (どちらも「どの向きでも幅が同じ」形であることを、さりげなく示すため)。
- 道路・車・白線は描かない(ルーローの三角形のふたが実際の道路にあるように見せないため。本文146行目)。人物は描かない。
- タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a plain light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Nothing is drawn on the panel except the two covers described below: no road, no lane markings, no cars, no buildings, no hole and no pattern.

Inside the panel, draw two plain manhole covers seen from straight above, stacked one above the other with a clear gap between them and both centered horizontally in the panel. Both covers are flat terracotta orange (#e08454) shapes with a thick dark brown outline and a thin shadow tone (#bf673c) rim just inside the outline, and nothing else is drawn on them: no pattern, no emblem, no letters, no numbers, no grid, no bolts and no holes.

The upper cover is a true round circle, as round as a coin seen straight from the front, with a diameter of about one third of the image height.

The lower cover is a Reuleaux triangle, which is not a rounded triangle and not a circle. Construct it exactly like this: start from an equilateral triangle with one corner pointing straight up and the other two corners at the bottom left and bottom right. Replace each of the three straight sides with an arc that bulges outward; each arc is part of a circle whose center is the corner opposite that side and whose radius is exactly the side length of the triangle. Do not draw the triangle itself, only the outline made of the three arcs. The result has three sharp pointed corners, each with an angle of about one hundred and twenty degrees, and three gently bulging sides. The corners must not be rounded off, and the sides must not bulge so much that the shape looks like a circle: the bottom arc dips below the two bottom corners by only about one seventh of the width. The height of this shape, from the top corner down to the lowest point of the bottom arc, is exactly equal to its width, from the bottom left corner to the bottom right corner. Its width is exactly the same as the diameter of the round cover above it.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
マンホールのふたは、
なぜ丸いの?
「ルーローの三角形」なら、
丸でなくても
穴に落ちない
The full title is 「マンホールのふたは、なぜ丸いの? 「ルーローの三角形」なら、丸でなくても穴に落ちない」 and every character must match it exactly, with no characters added, removed or changed. The third line contains one pair of Japanese corner brackets 「」 around ルーローの三角形, and both brackets must be drawn. The long vowel marks ー in マンホール and ルーロー are horizontal bars and must all be drawn: マンホール has one and ルーロー has two. The question mark may be drawn either narrow or full width. Choose a font size so that the longest line, the third line with thirteen characters, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and both covers must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: every shape is drawn flat, seen straight from above or straight from the front, so that its true shape and size can be seen. Geometric accuracy is the most important thing in this image: circles must be truly round, straight lines must be truly straight, parallel lines must be truly parallel, squares must have four equal sides and four right angles, equilateral triangles must have three equal sides, arcs must be smooth parts of true circles, and all sizes must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, yellow or blue, and do not use gradients, metallic shine, textures, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous; a hole is drawn as a flat dark shape, never as a deep, dark pit. Do not draw any people, workers, human faces, eyes, hands, fingers or human bodies anywhere in the image. Whenever a manhole cover appears, draw it as a plain flat shape in one fill color with a dark brown outline; never copy the pattern, emblem, city design, letters, numbers or logo of any real manhole cover, and do not add grid patterns, bolts, holes, handles or rust. Do not draw cars, roads with lane markings, buildings, signs, water, animals, tools, ladders or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- **ルーローの三角形の形(最重要)**: 角の丸い三角形・おにぎり形の丸・ふつうの三角形になっていないか。
  - 3つの角が**とがっている**か(丸められていないか)。辺が外側に**ゆるく**ふくらんでいるか(ふくらみすぎて円に近くなっていないか、まっすぐでないか)。
  - **高さ(上の角〜下の弧の最下点)と幅(左下の角〜右下の角)がほぼ同じ**か(コードで測る目安: 高さ÷幅が0.97〜1.03)。
  - 下の弧の最下点が、下の2つの角より幅の約0.13倍だけ下にあるか(0.2倍以上だと、ふくらみすぎ)。
  - 上の角が真上を向いているか。左右対称か。
- 丸いふたが本当の円か(横長・縦長の楕円になっていないか)。丸いふたの直径とルーローの三角形の幅がほぼ同じか。
- ふたに模様・文字・ロゴ・格子・ボルト・穴が描かれていないか。灰色・銀色・金属の光沢になっていないか(テラコッタの単色か)。
- 道路・白線・車・建物・人物・手が描かれていないか。ふたが2つだけか。
- タイトルが指定どおり5行(マンホールのふたは、/なぜ丸いの?/「ルーローの三角形」なら、/丸でなくても/穴に落ちない)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「丸」「穴」「落」「三角形」の字形崩れ、かぎかっこ「」の欠落、
  長音「ー」の欠落・縦棒化(「マンホル」「ルロー」「ルーロ」等)、「ルーロー」が「ルーロ一」「ルーロ－」等に化けていないかに特に注意)。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。
- タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- **ルーローの三角形の形が再生成でも直らない場合は、PIL で作図し直す**(パネル内を淡ティールで塗りつぶし、丸いふたと
  ルーローの三角形を座標計算で描く。ルーローの三角形は、正三角形の3頂点それぞれを中心に半径=一辺の弧を60度ずつ描いてつなぐ。
  配色・大きさ・配置はこの指示に合わせる)。**タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**
  (Gemini にはタイトル無し・左側を空けた版を生成させ、左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み)。

---

## 2. 解説イラスト1: 四角いふたは通りぬけ、丸いふたは通りぬけられない(`illustrations/manhole-no-futa-01.png`)

本文該当箇所: 64行目の📎(「四角いふただと、どうなる?」節の末尾)。マーカーの文言:
「左=一辺11cmの四角いふたを立て、一辺10cmの四角い穴の対角線(約14cm)の向きに合わせると通りぬけてしまう様子。
右=直径11cmの丸いふたは、どう立てても幅11cmのままで、直径10cmの穴を通らない様子」

マーカーは「左/右」だが、ラベルの文字数が多く、左右2パネルでは矢印の横にラベルが入らないため、**上下2段**(上段=四角いふた/下段=丸いふた)で描く。
各段は左から「段の名前 → 寝かせたふた(11cm)→ 矢印 → 穴(10cm)と、その上に立てたふた → 結果のラベル」の順に並べ、1段で1つの話が左から右へ読めるようにする。
挿入位置・内容(四角が先、丸が後)はマーカーと同じなので、本文の変更は不要。

本文との対応:
- 上段: 一辺10cmの正方形の穴、一辺11cmの正方形のふた(本文40行目)。ふたを立てて、対角線に合わせてななめに入れる(本文44行目)。
  対角線は一辺のおよそ1.41倍(本文48行目。画像には「1.41」を書かず、比で描く)、一辺10cmの穴なら対角線はおよそ14cm、ふたの幅は11cm(本文52行目)。
  → 通りぬけてしまう(本文54行目)。
- 下段: 穴の直径10cm、ふたの直径11cm(本文56行目)。どう立てても、どう回しても幅は11cmのまま(本文60行目)。
  穴のいちばん広いところは10cm → 通りぬけられない(本文62行目)。

**重要(幾何学的な正確さ・仕組みを歪めない)**:
- **すべて真上から見た図**にする。立てたふたは、真上から見ると「細い棒」に見える(ふたの厚みの分だけの幅で、長さはふたの一辺/直径と同じ)。
  これを分かりやすくするため、画像の上に「上から見たところ」のラベルを置き、矢印に「立てて、ななめに入れる」「立てて入れる」と添える。
- **大小関係**: ふた(一辺/直径=11)は穴(一辺/直径=10)より**少しだけ大きい**。上段と下段は同じ縮尺で、四角いふたの一辺=丸いふたの直径、四角い穴の一辺=丸い穴の直径。
- **上段**: 対角線は一辺の約1.41倍。立てたふた(棒)の長さ=ふたの一辺=穴の一辺の1.1倍で、対角線の約0.78倍。
  棒は対角線の上にまっすぐ乗り、**両端と穴の角の間にすき間が見える**(対角線の約九分の一ずつ)。棒は穴の中に完全に収まる。
  (棒の厚みを穴の一辺の二十分の一ほどにすれば、棒の四すみも穴の内側に収まることを計算で確認済み。厚くしすぎると穴からはみ出して見えるので注意。)
- **下段**: 立てたふた(棒)の長さ=ふたの直径=穴の直径の1.1倍。**両端が穴のふちから少しはみ出して**、淡ティールの地面に乗る(穴の直径の約二十分の一ずつ)。
  「どう立てても」を示すため、同じ長さの棒をもう1本、別の向き(点線の輪郭だけ)で描く。どちらの向きでも、はみ出す長さは同じ。
- 四角い穴の向きは、ふた(寝かせたもの)と同じ向き(辺が水平・垂直)。穴を45度回した「ひし形」にしない。
- 穴は平らな濃いティールの形にして、深い穴・暗い奈落・中の様子(下水の水・はしご等)を描かない。ふたは模様の無い単色。
- 本文にない数値(1.41・√2・ふたの重さ・実際のふたの大きさ)は描かない。数字ラベルは「11cm」「10cm」「約14cm」と、「どう立てても11cmのまま」の「11cm」だけ。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture for children that compares a square cover and a round cover, not a technical drawing: there are no axes, no grids, no rulers, no protractors and no tick marks other than the small measurement lines described below.

Everything in this image is seen from straight above, like a map, with no perspective at all. At the very top of the image, centered, write the small label 「上から見たところ」 in dark brown.

Below this label, draw two long rounded rectangle rows stacked one above the other with a clear gap between them, both the same size, each spanning almost the full width of the image, each with a light teal (#92b5ab) fill, which stands for the ground, and a thick dark brown outline. The upper row is about the square cover and the lower row is about the round cover. Inside each row, from left to right, there are five parts in this order: a row name, a cover lying flat, an arrow, a hole with the cover standing up in it, and a result label. The parts of the two rows line up vertically.

Both rows use exactly the same scale. The square cover's side and the round cover's diameter are both the same length, about one quarter of the image height; call this length the cover size. Each hole is a little smaller than its cover: the square hole's side and the round hole's diameter are both exactly ten elevenths of the cover size. The cover must always be slightly bigger than its hole, never smaller and never the same size.

In the upper row, at the left end, write the row name 「四角いふた」 in bold dark brown. To the right of it, draw the square cover lying flat: a terracotta orange (#e08454) square with a dark brown outline, with four equal sides and four right angles, its sides horizontal and vertical, and nothing drawn on it. Directly below this square, draw one thin dark brown measurement line exactly as long as its bottom side, with short end ticks, and write 「11cm」 just below that line.

To the right of the square cover, draw the square hole: a flat deep teal (#3a6960) square with a dark brown outline, with four equal sides and four right angles, its sides horizontal and vertical like the cover, not turned into a diamond. Its side is ten elevenths of the cover's side. Just above the upper left corner of the hole, write 「穴」. Directly below the hole, draw one thin dark brown measurement line exactly as long as its bottom side, with short end ticks, and write 「10cm」 just below that line. Inside the hole, draw one dashed cream (#fbf3e4) line from the lower left corner exactly to the upper right corner: this is the diagonal, and it is about one point four one times as long as the side of the hole. Just outside the upper right corner of the hole, at the end of the dashed line, write 「約14cm」.

On this diagonal, draw the square cover standing up on its edge, as it looks from straight above: one thin straight terracotta orange bar with a dark brown outline, about one twentieth of the hole's side thick, lying exactly along the dashed diagonal and centered on the middle of the hole. The bar is exactly as long as the side of the flat square cover, which makes it a little longer than the side of the hole but clearly shorter than the diagonal. Between each end of the bar and the nearest corner of the hole there is a visible gap, about one ninth of the diagonal, where the dashed line can still be seen. The whole bar lies inside the hole and does not touch the edges of the hole, which shows that the cover can slip through.

Between the flat square cover and the square hole, draw one straight dark brown arrow pointing right, from the cover toward the hole, and write 「立てて、ななめに入れる」 just above this arrow in small dark brown text. At the right end of the upper row, to the right of the hole, write the result label 「通りぬけてしまう」 in bold dark brown.

In the lower row, at the left end, write the row name 「丸いふた」 in bold dark brown. To the right of it, draw the round cover lying flat: a terracotta orange circle with a dark brown outline, a true round circle with nothing drawn on it, exactly as wide as the square cover above it. Directly below this circle, draw one thin dark brown measurement line exactly as long as its diameter, with short end ticks, and write 「11cm」 just below that line.

To the right of the round cover, draw the round hole: a flat deep teal true round circle with a dark brown outline, whose diameter is ten elevenths of the cover's diameter. Just above the upper left edge of the hole, write 「穴」. Directly below the hole, draw one thin dark brown measurement line exactly as long as its diameter, with short end ticks, and write 「10cm」 just below that line.

Across this hole, draw the round cover standing up on its edge, as it looks from straight above: one thin straight terracotta orange bar with a dark brown outline, exactly the same length and thickness as the bar in the upper row, passing through the center of the hole from lower left to upper right. Because the bar is exactly as long as the cover's diameter, it is a little longer than the hole is wide: both of its ends stick out beyond the edge of the hole by a small but clearly visible amount, about one twentieth of the hole's diameter, and rest on the light teal ground. Also draw one more bar of exactly the same length and thickness passing through the center of the hole from upper left to lower right, drawn only as a thin dashed dark brown outline with no fill, to show the same cover standing in another direction; its ends also stick out beyond the edge of the hole by the same small amount.

Between the flat round cover and the round hole, draw one straight dark brown arrow pointing right, from the cover toward the hole, and write 「立てて入れる」 just above this arrow in small dark brown text. At the right end of the lower row, to the right of the hole, write two lines of text, left-aligned: first 「どう立てても11cmのまま」 in small dark brown text, and below it the result label 「通りぬけられない」 in bold dark brown.

Keep a clear empty margin above the top label, below the lower row and at the left and right edges, about one twentieth of the image height, so that no text, cover, hole or row touches or is cut off by the edges. Labels must not overlap the covers, the holes or the bars.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: every shape is drawn flat, seen straight from above or straight from the front, so that its true shape and size can be seen. Geometric accuracy is the most important thing in this image: circles must be truly round, straight lines must be truly straight, parallel lines must be truly parallel, squares must have four equal sides and four right angles, equilateral triangles must have three equal sides, arcs must be smooth parts of true circles, and all sizes must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, yellow or blue, and do not use gradients, metallic shine, textures, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous; a hole is drawn as a flat dark shape, never as a deep, dark pit. Do not draw any people, workers, human faces, eyes, hands, fingers or human bodies anywhere in the image. Whenever a manhole cover appears, draw it as a plain flat shape in one fill color with a dark brown outline; never copy the pattern, emblem, city design, letters, numbers or logo of any real manhole cover, and do not add grid patterns, bolts, holes, handles or rust. Do not draw cars, roads with lane markings, buildings, signs, water, animals, tools, ladders or anything else that this prompt does not ask for.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is the following: 「上から見たところ」 once; in the upper row 「四角いふた」「11cm」「穴」「10cm」「約14cm」「立てて、ななめに入れる」「通りぬけてしまう」, each once; in the lower row 「丸いふた」「11cm」「穴」「10cm」「立てて入れる」「どう立てても11cmのまま」「通りぬけられない」, each once. The only numbers allowed are 10, 11 and 14, exactly where they appear in these words, and the only Latin letters allowed are the lowercase c and m in cm. Do not draw any other numbers, such as one point four one, weights or angles, and do not draw any other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The arrows, measurement lines and dashed lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **穴とふたの大小関係(最重要)**: 上段・下段とも、寝かせたふた(11cm)が穴(10cm)より**少しだけ大きい**か。逆(穴の方が大きい)や同じ大きさになっていないか。
  コードで測る目安: ふたの一辺(直径)÷穴の一辺(直径)が1.05〜1.15。上段と下段で、ふたの大きさ・穴の大きさがそろっているか。
- **上段の対角線と棒(最重要)**:
  - 四角い穴が正方形(縦横の比がほぼ1)で、辺が水平・垂直か(ひし形になっていないか)。
  - 点線が穴の左下の角から右上の角までを結んでいるか。対角線の長さ÷穴の一辺がほぼ1.41(1.36〜1.46)か。
  - 棒(立てたふた)が対角線の上にまっすぐ乗っているか。棒の長さが寝かせたふたの一辺とほぼ同じか(穴の一辺の約1.1倍)。
  - **棒の両端と穴の角の間に、すき間が見えるか**(棒の長さ÷対角線がおよそ0.78。0.9を超えて角に届いていたり、穴からはみ出していたりすると「通りぬける」が伝わらない)。
  - 棒が太すぎて、四すみが穴のふちからはみ出していないか(棒の厚みは穴の一辺の二十分の一ほど)。
- **下段の棒(最重要)**: 実線の棒・点線の棒とも、**両端が穴のふちから少しはみ出している**か(穴の中に収まっていると「通りぬけられない」と矛盾する)。
  2本の棒が同じ長さで、穴の中心を通っているか。はみ出す長さが左右でほぼ同じか。丸いふた・丸い穴が本当の円か(楕円になっていないか)。
- ラベルの対応: 上段=四角いふた/11cm(ふたの下)/穴/10cm(穴の下)/約14cm(対角線の右上の端)/立てて、ななめに入れる/通りぬけてしまう。
  下段=丸いふた/11cm/穴/10cm/立てて入れる/どう立てても11cmのまま/通りぬけられない。上下の取り違え(四角に「通りぬけられない」等)や、10cm と 11cm の取り違えが無いか。
- 文字(上から見たところ/四角いふた/丸いふた/穴/立てて、ななめに入れる/立てて入れる/通りぬけてしまう/通りぬけられない/どう立てても11cmのまま)が崩れていないか(「穴」「角」「通」「立」の字形、「ぬ」「め」の取り違えに注意)、端で切れていないか。
  「約14cm」が「14cm」「約1.4cm」「約41cm」等になっていないか。「cm」が「㎝」「センチ」「CM」になっていないか。
- 「1.41」「√2」・重さ・角度などの数字、ふたの模様・文字・ロゴ、人物・手、下水の水・はしご・深い穴の陰影が描かれていないか。英字(cm 以外)・色コードが紛れ込んでいないか。灰色・銀色・黒が使われていないか。
- **大小関係・対角線の比・棒の長さ(すき間/はみ出し)のどれかが崩れていて、再生成でも直らない場合は、PIL で作図し直す**
  (正方形・円・対角線・棒の長さは座標計算で正確に描けるため、図の部分は PIL の方が確実。文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: ルーローの三角形の作り方と、回しても幅が変わらない様子(`illustrations/manhole-no-futa-02.png`)

本文該当箇所: 122行目の📎(「おにぎりのような形『ルーローの三角形』」節、作り方の説明の直後)。マーカーの文言:
「上=正三角形の各角にコンパスの針を置き、向かい側の2つの角を結ぶ弧をかいて、ルーローの三角形を作る手順。
下=ルーローの三角形を平行な2本の線ではさみ、回しても線と線の間かくが変わらない様子を数コマで」

本文との対応:
- 上段(4コマ、左→右): ①正三角形をかく(本文114行目)。②③④ コンパスの針を三角形の角の1つに刺し、一辺の長さに開いて、
  向かい側の2つの角を結ぶ弧をかく(本文116行目)。これを3つの角すべてでやると、辺がぷっくりふくらんだ三角形ができる(本文120行目)。
  ②=針は上の角→下の弧/③=針は左下の角→右の弧/④=針は右下の角→左の弧、で完成。④の下に「ルーローの三角形」。
- 下段: 平行な2本の線(本文90行目。線路の2本のレールのよう=本文92行目)ではさみ、回しても線と線の間かくが変わらない(本文94・132行目)。
  片方の線はいつも3つの角のどれかにさわり、もう片方は向かい側の弧にさわる(本文126行目)。

**重要(幾何学的な正確さ・仕組みを歪めない)**:
- **ルーローの三角形の作り方(最重要)**: 各弧は「向かい側の角を中心」「半径=一辺」。弧は**外側に**ふくらむ(内側にへこませない)。
  3つの角はとがったまま(約120度)。完成形の高さ=幅。
- **コンパスの2つの先の間かく=一辺の長さ**(本文116行目「コンパスを一辺の長さに開いて」)。針の先はちょうど三角形の角に、鉛筆の先はちょうど弧の端(もう1つの角)に置く。
  コンパスは手で持たせず、図として置く。
- **下段の平行線**: 画像の横いっぱいに伸びる**1組だけ**の水平な平行線の間に、同じ大きさのルーローの三角形を3つ、向きを変えて並べる。
  どれも**上の線と下の線の両方にちょうどふれる**(すき間を空けない・線を突き抜けない)。向きは次の3つに限定する:
  - 左: 角が真上。上の線に角がふれ、下の線に下の弧のまん中がふれる。
  - 中: 少し回して(一周の十二分の一、反時計回り)、角が真右を向く。左側の2つの角が縦に並び、上の角が上の線に、下の角が下の線にふれる。
  - 右: さらに回して(最初から一周の六分の一)、角が真下。下の線に角がふれ、上の線に上の弧のまん中がふれる。
  - このため、3つの図形の中心の高さは**そろわない**(左は低め、中は線のまん中、右は高め)。生成AIが中心をそろえようとして図形の大きさを変えたり、線から浮かせたりしないよう明記している。
- 図形が線にふれる点に、ディープティールの小さな点を付ける(「ふれている」ことを目視で確認しやすくするため)。
- 本文にない数値(一辺5cm・15.7cm・60度・120度等)・人名・「定幅図形」の語は描かない。「平行な2本の線」の「2」以外の数字は描かない。
  ステップ番号(①②③④)も描かない(コマの間の矢印で順番を示す)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children that shows how to draw a Reuleaux triangle and how it behaves between two parallel lines. It is not a technical chart: there are no axes, no grids, no rulers, no protractors, no step numbers and no angle marks anywhere.

The image has an upper half and a lower half with a clear gap between them.

The upper half is a row of four small square frames of the same size, side by side and evenly spaced, each with a thin dark brown rounded outline and a cream inside. Between each pair of neighboring frames, draw one small dark brown arrow pointing right, to show the order from left to right. All four frames show the same equilateral triangle at the same size and position: one corner points straight up, and the other two corners are at the bottom left and bottom right, with the bottom side horizontal. Its three sides are thin solid dark brown straight lines of exactly equal length, and each corner has one small dark brown dot. The triangle is placed a little above the middle of each frame so that there is room below it for the bottom arc.

In this image, every arc is part of a true circle whose center is one corner of the triangle and whose radius is exactly the side length of the triangle, and it joins the other two corners, bulging outward, away from the triangle. The arc whose center is the top corner joins the two bottom corners and bulges downward. The arc whose center is the bottom left corner joins the top corner and the bottom right corner and bulges toward the upper right. The arc whose center is the bottom right corner joins the top corner and the bottom left corner and bulges toward the upper left. Each arc bulges only gently: its middle is only about one seventh of the side length away from the straight side it replaces.

Wherever a compass appears, draw it as a simple drawing compass in deep teal (#3a6960) with a dark brown outline, made of two straight thin legs joined at a hinge with a small round knob on top, shaped like a narrow upside-down wedge. One leg ends in a sharp needle point and the other leg ends in a short pencil tip. The distance between the needle point and the pencil tip is exactly the side length of the triangle. The compass stands by itself like in a diagram; no hand, no fingers and no person hold it.

In the first frame, draw only the triangle. Below this frame, write 「正三角形」.

In the second frame, the needle point of the compass sits exactly on the top corner, and the pencil tip sits exactly on the bottom right corner. The arc whose center is the top corner is drawn as a thick terracotta orange (#e08454) curved line from the bottom left corner to the bottom right corner, bulging downward. Write the small label 「針」 beside the needle leg, outside the triangle, with one thin dark brown line from the label to the needle leg.

In the third frame, the arc from the second frame is now a thick dark brown curved line. The needle point of the compass sits exactly on the bottom left corner, and the pencil tip sits exactly on the top corner. The arc whose center is the bottom left corner is drawn as a thick terracotta orange curved line from the bottom right corner to the top corner, bulging toward the upper right.

In the fourth frame, the two earlier arcs are thick dark brown curved lines. The needle point of the compass sits exactly on the bottom right corner, and the pencil tip sits exactly on the bottom left corner, with the compass hinge above the bottom side. The arc whose center is the bottom right corner is drawn as a thick terracotta orange curved line from the top corner to the bottom left corner, bulging toward the upper left. Now the three arcs form one closed shape, the Reuleaux triangle, and the inside of this shape is filled with light teal (#92b5ab), with the thin triangle lines still visible inside it. The finished shape has three sharp pointed corners, each with an angle of about one hundred and twenty degrees, not rounded off, and three gently bulging sides; it is not a circle and not a rounded triangle. Its height, from the top corner to the lowest point of the bottom arc, is exactly equal to its width, from the bottom left corner to the bottom right corner. Below this frame, write 「ルーローの三角形」.

The lower half shows two long straight horizontal dark brown lines that run across almost the whole width of the image, exactly parallel to each other, like the two rails of a railway track. There is only this one pair of lines, and the distance between them is the same everywhere. Between these two lines, draw three Reuleaux triangles, each a terracotta orange shape with a dark brown outline, all exactly the same size, evenly spaced from left to right, with a small curved dark brown arrow between each pair of neighboring shapes showing a turn counterclockwise. Each shape is built exactly like the finished shape in the upper half: three sharp corners of about one hundred and twenty degrees, and three gentle arcs, each centered on the opposite corner with a radius equal to the side length. The width of each shape is exactly the distance between the two lines, so every shape touches the upper line and the lower line at the same time, with no gap and without crossing either line.

The left shape has one corner pointing straight up. This top corner touches the upper line, and the middle of its bottom arc touches the lower line. The middle shape is the same shape turned counterclockwise by one twelfth of a full turn: one corner points straight to the right, and the other two corners are on its left side, one exactly above the other. Its upper left corner touches the upper line, and its lower left corner touches the lower line. The right shape is the first shape turned counterclockwise by one sixth of a full turn: one corner points straight down and touches the lower line, and the middle of its top arc touches the upper line. Because of this, the three shapes do not sit at the same height: the left one sits a little lower, and the right one sits a little higher, and that is correct. Do not change the size of any shape, and do not leave any gap between a shape and a line. At every point where a shape touches a line, put one small deep teal dot, so there are exactly six such dots.

Above the upper line, near its left end, write the small label 「平行な2本の線」 in dark brown, with one thin dark brown line from the label to the upper line, and one more thin dark brown line from the label down to the lower line, passing to the left of the left shape. Below the lower line, centered across the image, write 「回しても、線と線の間かくは変わらない」 in bold dark brown.

Keep a clear empty margin above the frames, below the bottom label and at the left and right edges, about one twentieth of the image height, so that no text, frame, line, compass or shape touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: every shape is drawn flat, seen straight from above or straight from the front, so that its true shape and size can be seen. Geometric accuracy is the most important thing in this image: circles must be truly round, straight lines must be truly straight, parallel lines must be truly parallel, squares must have four equal sides and four right angles, equilateral triangles must have three equal sides, arcs must be smooth parts of true circles, and all sizes must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, yellow or blue, and do not use gradients, metallic shine, textures, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous; a hole is drawn as a flat dark shape, never as a deep, dark pit. Do not draw any people, workers, human faces, eyes, hands, fingers or human bodies anywhere in the image. Whenever a manhole cover appears, draw it as a plain flat shape in one fill color with a dark brown outline; never copy the pattern, emblem, city design, letters, numbers or logo of any real manhole cover, and do not add grid patterns, bolts, holes, handles or rust. Do not draw cars, roads with lane markings, buildings, signs, water, animals, tools, ladders or anything else that this prompt does not ask for. In this image, the only tool is the compass described above, and there are no manhole covers or holes.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「正三角形」「針」「ルーローの三角形」「平行な2本の線」「回しても、線と線の間かくは変わらない」. The only number allowed is the single 2 in 「平行な2本の線」. Do not draw any other numbers, such as step numbers, lengths or angles, and do not draw any other text, letters, English words, units, symbols used as text, brand names on the compass or color codes anywhere in the image. The arrows, dots and lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **ルーローの三角形の形(最重要)**: 上段④・下段3つとも、ただの「角の丸い三角形」「おにぎり形の丸」「ふつうの三角形」になっていないか。
  - 3つの角が**とがっている**か。辺が外側に**ゆるく**ふくらんでいるか(内側にへこんでいないか、ふくらみすぎて円に近くなっていないか)。
  - **高さ(角〜向かいの弧の最も遠い点)と幅がほぼ同じ**か(コードで測る目安: 上段④・下段左右の図形の外接長方形の高さ÷幅が0.97〜1.03)。
  - 弧のふくらみが一辺の約0.13倍か(0.2倍以上だと円に近すぎる)。
- **作り方の手順(最重要)**: 各コマで、**針が置かれた角の向かい側**に弧がかかれているか(②針=上の角→下の弧/③針=左下の角→右の弧/④針=右下の角→左の弧)。
  - よくある崩れ: 針を置いた角に接する辺に弧をかいている/弧の両端が三角形の角に届いていない・角を通り過ぎている/弧が内側にへこんでいる/コンパスの開きが一辺より明らかに短い・長い。
  - コンパスの針の先が角にぴったり乗っているか。鉛筆の先が弧の端(もう1つの角)に乗っているか。
  - 弧の色分け(いまかいている弧=テラコッタ、前にかいた弧=ダークブラウン)が②〜④で順に積み上がっているか。④で淡ティールに塗られているか。
- **下段の平行線と幅(最重要)**:
  - 2本の線が**平行**か(コードで測る目安: 各線の左端と右端の高さの差が数ピクセル以内)。線の組が1組だけか(コマごとに別の線になっていないか)。
  - 3つの図形が**すべて上の線と下の線の両方にふれている**か(すき間が空いていないか、線を突き抜けていないか)。ふれる点の小さな点がちょうど6つで、それぞれ接点にあるか。
  - 3つの図形が同じ大きさか。向きが「左=角が真上/中=角が真右(左の2つの角が縦に並ぶ)/右=角が真下」になっているか。
  - 3つの図形の高さがそろって、中心が線のまん中に並んでいる場合は、図形の大きさを変えたか線から浮いている可能性が高いので、接点を拡大して確認する。
- 人物・手・指がコンパスを持っていないか。コンパスにブランド名・目盛り・文字が無いか。ステップ番号(①〜④・1〜4)が描かれていないか。
- 5個の文字(正三角形/針/ルーローの三角形/平行な2本の線/回しても、線と線の間かくは変わらない)が崩れていないか(「針」「角」「形」「間」の字形、
  「ルーロー」の長音「ー」の欠落・縦棒化、「かく」が「かく」以外に化けていないかに注意)、端で切れていないか。「2」以外の数字・英字・色コードが紛れ込んでいないか。
- ふた・穴・マンホール・道路・硬貨・人物・肖像が描かれていないか。
- **ルーローの三角形の形・弧の中心・平行線・接し方のどれかが崩れていて、再生成でも直らない場合は、図全体を PIL で作図し直す**
  (弧・平行線・回転は座標計算で正確に描けるため、この図は PIL の方が確実。コンパスは直線と円の組み合わせで単純に描き、手は描かない。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1は横1200px前後(16:9)、解説イラスト2は横1200px前後(4:3)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/manhole-no-futa.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/manhole-no-futa-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/manhole-no-futa-02.png').size)"
  ```
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。図形を引き伸ばすと円が楕円に、ルーローの三角形の高さ=幅が崩れるため)
- [ ] 日本語テキスト(タイトル・ラベルとも)が崩れていないか拡大して確認
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「マンホールのふたは、なぜ丸いの? 「ルーローの三角形」なら、丸でなくても穴に落ちない」・42字。かぎかっこ1組、長音「ー」3つ)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、ふたがパネルの外にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「Reuleaux」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **カバー・イラスト2: ルーローの三角形が「角の丸い三角形」になっていないか。角がとがり、高さ÷幅が0.97〜1.03か(最重要)**
- [ ] **イラスト1: ふた(11cm)が穴(10cm)より少しだけ大きいか。上段の対角線÷一辺が約1.41で、棒(立てたふた)が穴の中に収まり両端と角の間にすき間があるか。下段の棒の両端が穴からはみ出しているか(最重要)**
- [ ] **イラスト2: 各弧が「針を置いた角の向かい側」にかかれているか。下段の2本の線が平行で、3つの図形がすべて両方の線にふれているか(最重要)**
- [ ] イラスト1: 数字ラベルが本文と一字一句一致しているか(「10cm」「11cm」「約14cm」「どう立てても11cmのまま」)。上段・下段のラベルの取り違えが無いか
- [ ] 幾何学的な崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1・2は図全体、カバーはパネル内の2つのふた)
- [ ] 全画像共通: 人物・手・指・作業員が描かれていないか。コンパスを手で持っていないか
- [ ] 全画像共通: ふたに本物のマンホールの模様・自治体のデザイン・文字・ロゴ・格子・ボルトが描かれていないか。道路・車・深い穴の陰影・下水の水が描かれていないか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(ふたが灰色・銀色・黒、穴が黒になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(1.41・√2・三平方の定理・定幅図形・5cm・15.7cm・60度・フランツ・ルーロー・バルビエ・19世紀・ドイツ・イギリス・50ペンス・東京都下水道局・NTT東日本・ハンドホール等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「ルーローの三角形」と、イラスト2の「ルーローの三角形」ラベルは除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/manhole-no-futa.png` /
`illustrations/manhole-no-futa-01.png`(四角いふたは対角線の向きで穴を通りぬけ、丸いふたはどう立てても通りぬけられない比較)/
`illustrations/manhole-no-futa-02.png`(ルーローの三角形の作り方と、平行な2本の線の間で回しても幅が変わらない様子)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/manhole-no-futa-01.png` … `articles/manhole-no-futa.md` 64行目の📎(「四角いふただと、どうなる?」節の末尾、「だから、丸いふたは穴を通りぬけられないのです。」の直後)
- `illustrations/manhole-no-futa-02.png` … `articles/manhole-no-futa.md` 122行目の📎(「おにぎりのような形『ルーローの三角形』」節、「おにぎりのような形ですね。」の直後)
