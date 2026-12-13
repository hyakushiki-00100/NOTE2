# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は整形前の下書き(`articles/jibun-no-koe.md`、2026-12-10 時点)の行番号。整形後は、`note-formatter` が作る貼り付け手順ファイル(`articles/jibun-no-koe.paste-guide.md` の想定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「録音した自分の声が「なんか変」なのはなぜ?」(`articles/jibun-no-koe.md`)用イラスト一式
**確定タイトル**: 「録音した自分の声が「なんか変」なのはなぜ? 自分にだけ聞こえる「骨の道」の声が、録音には入らない」(48字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・雲・犬の肉球 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- **この記事の画像には数字を1つも描かない**(タイトルにも数字が無い)。プロンプト本文の数字が画像に紛れ込まないよう、
  比率・大きさ・余白・本数などは**すべて英単語で書き**、アラビア数字は色コードの中にしか出てこないようにしている。
- **この記事の図は、2本の矢印の「始点・通り道・終点」が主役で、科学的な正確さが最重要。**生成AIは矢印の向き・色の対応・
  つながる先を取り違えやすいため、次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を各確認ポイントに明記している(シルエット・管・らせん・矢印・文字は、多角形・楕円・点列・三角形と IPAゴシックで座標指定して描けるため)。
  1. **色の対応を3枚で固定**: 空気を通る矢印(空気の道)=**テラコッタオレンジ**、頭の中を通る矢印(骨の道)=**ディープティール**。
     矢印の途中で色を変えない。
  2. **空気の道の始点・終点**: 口から出る → 頭の外の空気の中を通る → 耳の穴に入る → 耳の通り道(短い管)→ 鼓膜 → 蝸牛で終わる
     (本文24〜26行目・40行目「口から外に出て、ぐるっと回って耳の穴から入る道」)。
     空気の道は**頭の上を回る経路**にした。顔の前を横切って耳へ向かわせると、耳の穴より手前(顔側)にある蝸牛の上を通ってから耳の穴に入る絵になり、
     あごの下を回らせると骨の道(のどから上がる矢印)と重なるため。頭の上を回る経路は本文40行目の「ぐるっと回って」とも合う。
  3. **骨の道の始点・終点**: のどの内側(あごのすぐ下、首の前のほう。声のふるえが生まれる場所を、文字ではなく小さな3本の短い線の印で示す)→
     頭の中を通る → **蝸牛に直接**、下側から届く(本文36行目「骨を伝わって蝸牛に直接届きます」、42行目「頭の中を通りぬけて、内側から耳の奥に届く道」)。
     骨の道は**頭の外に出ない・耳の穴/耳の通り道/鼓膜を通らない**。2本の矢印は交差させない(空気の道は蝸牛の左=耳の通り道の側から、骨の道は蝸牛の下から届く)。
     「声帯」「のど」は本文に無い語なので、文字にはしない(印だけにする)。
  4. **「骨の道は低い音だけ」と読める表現をしない**(本文72行目は「低いひびきは伝わりやすく、高いひびきは弱まりやすい」、82行目は
     「通る場所によって、伝わりやすい音の高さがちがう」、169行目の注記で「骨の道は低い音だけを伝える」とは書かないと明記)。
     そのため2本の矢印は**同じ太さ・同じなめらかな形**にし、波線・ギザギザ・波の大きさの違い・音符を描かせず、「低い」「高い」「低音」の文字も入れない。
  5. **マイクには空気の道だけが届く**(本文52〜54行目)。イラスト2の右コマには**ディープティールを一切使わない**。マイクとまわりの人に届く矢印はテラコッタだけ。
  6. **頭の中は「透視の模式図」**にする。📎マーカー(46行目)の「断面図」を文字どおり「切った頭」で描かせると、骨・脳・歯の断面が描かれやすいため、
     頭は淡ティール一色のシルエットのままにし、中には耳の穴・耳の通り道・鼓膜・蝸牛の4つだけを、実物よりずっと大きい単純な形で置く。
     鼓膜と蝸牛の間の小さな骨(耳小骨)は描かない(本文161行目の注記で、説明を省いたと明記しているため)。
  7. **横向き(📎マーカーの指定)の頭で、耳の通り道を「耳の穴から顔のほうへ伸びる短い管」として描く。**実物の耳の通り道は頭の内側へ向かうので、
     真横から見ると耳の穴・鼓膜・蝸牛はほぼ重なって見える。それを見分けられるよう、模式図として顔のほうへ少しずらして並べている。
     この描き方(ずらして並べた点・空気の道を頭の上で回した点)の是非は `writer`/`note-qa` の確認対象。
- **イラスト2の右コマの話し手には、頭の中の部品も矢印も描かない。**右コマは「マイクとまわりの人に届く声」を示すコマで、話し手自身の聞こえ方は左コマで示すため。
  「録音すると話し手の骨の道が消える」と誤読されないよう、右コマの見出しを「録音した声/まわりの人に聞こえる声」(📎マーカーの文言)とし、
  図の下に「骨の道の音は、マイクにもまわりの人の耳にも届かない」(本文52行目・60行目)を添えている。
- **「録音の声=まわりの人に聞こえる声」とは描かない。**本文62行目は「近い」で、163行目の注記で「同じ」としない理由を書いている。
  右コマは2つの見出しを1つのコマに並べるだけにし、「同じ」「=」の文字・記号は描かせない(どちらにも「空気の道だけ」が届く、という点だけを示す)。
- **まわりの人は正面向き**で描く。横向きにすると、話し手からの矢印がまわりの人の顔を横切って耳に届く絵になるため。正面向きなら、話し手側の耳に外から届く。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の絵(パネル)との非重複を明記している。

**人物・録音機器の扱い(全画像共通・重要)**:
- 人物は**顔の特徴のない、ピクトグラムのような平らなシルエット**(頭・首・肩の上だけ)。目・まゆ・くちびる・歯・舌・髪・服の柄・肌の質感は描かない。
  横向きは「鼻のゆるいふくらみ」「口の小さな切れこみ」「丸い耳の形」だけ、正面向きは「顔の無い丸い頭」と「左右の小さな耳」だけ。
  写実的な人物・実在の人物・特定の年齢や性別に見える人物にしない。**書き手(そら先生)も描かない**(話し手は読者の「あなた」。先生・教室・黒板は描かない)。
- 録音機器は、**実在の製品に似せない簡単なマイク**(丸みのあるカプセル形の頭+細い柄+小さな丸い台)。スマートフォン・ICレコーダー・パソコンは描かない
  (本文4行目は「録音して」で、機器の種類を書いていないため。製品の形に寄るのも避ける)。マイクにボタン・ランプ・コード・ロゴ・文字を付けない。
- 骨をふるわせて音を届けるイヤホン(本文130行目)は描かない(製品の形に寄るのを避けるため。図の主題からもそれる)。ヘッドホン・イヤホンも描かない。
- 耳をふさぐ体験(本文86〜98行目)の手、脳(本文28行目・134〜138行目)は描かない。

**安全・内容面の制約(全画像共通)**:
- **本文にない数値・固有名詞を描き込まない。**画像には数字を1つも入れない。年(2019年・2018年・2021年)、周波数(2kHz・1〜3kHz)、課題番号(17K18693・21K21314)、
  人名(米村美紀・落合・四本裕子・鳥谷輝樹・Kimura・Yotsumoto・Hosaka・Neel Bhatt)、機関名・媒体名(東京大学・情報処理学会・信州大学・JAIST・KAKEN・
  PLoS ONE・Scientific Reports・The Conversation・Popular Science・Wikipedia)、論文名は**画像には入れない**。
- 「気導音」「骨導音」「声帯」「のど」「側頭骨」「耳小骨」「聴覚皮質」「脳」「低音」「高音」「低い音」「高い音」「外耳道閉鎖効果」「オクルージョン効果」の語も画像には入れない
  (文字を必要最小限にするため。気導音・骨導音の言葉は本文30行目・38行目が文章で説明する)。
- 大声・叫び・耳の痛み・耳に指を入れるなど、こわい・痛い表現は描かない(本文96〜98行目で、耳はデリケートだと注意している)。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: クリーム・テラコッタオレンジ(陰影色)・ディープティール(淡色)・ダークブラウン。
  肌色・赤・ピンク・白・黒・灰色・青・黄色・グラデーション・光のぼかしなど新しい色は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/jibun-no-koe.png`、1280×670) | ✅ 生成済み(2026-12-13)。画像編集なし(生成画像が1280×670)。タイトル5行・一字一句一致、人物は顔の特徴のないシルエット、口からマイクへのテラコッタの矢印1本を確認 |
| 解説イラスト1(`illustrations/jibun-no-koe-01.png`、横向きの頭の透視の模式図に、口→外の空気→耳の穴→鼓膜→蝸牛の「空気の道」と、のどの内側→頭の中→蝸牛の「骨の道」を色分けした矢印) | ✅ 生成済み(2026-12-13)。生成画像では空気の道(テラコッタ)の矢じりが耳の通り道の中、鼓膜の手前で終わっていた(確認ポイントの「鼓膜の手前で終わっていないか」に当たる)。PIL で矢印の軸と耳の通り道を鼓膜の位置まで伸ばし、鼓膜を上から描き直し、矢じりを鼓膜のすぐ右へ動かして、先端が蝸牛の左側に入るようにした。骨の道は頭の外に出ず、耳の通り道・鼓膜を通らずに蝸牛の下側に届いていることを確認。Opus QA 1回目の指摘で、耳の通り道のクリーム色の継ぎ目を1色にそろえて消した。1152×864を1200×900に縮小 |
| 解説イラスト2(`illustrations/jibun-no-koe-02.png`、左「ふだん自分に聞こえる声」=空気の道+骨の道/右「録音した声/まわりの人に聞こえる声」=空気の道だけ、の2コマ比較) | ✅ 生成済み(2026-12-13)。生成画像では左コマの空気の道(テラコッタ)の矢じりが耳の外側で終わっていた(確認ポイントの「頭の外で終わる」に当たる)。PIL で矢印の軸を耳・耳の通り道・鼓膜の上を通して伸ばし、鼓膜を上から描き直し、矢じりを0.75倍に縮めて鼓膜のすぐ右に置き、先端が蝸牛の左側に入るようにした(耳の通り道は矢印の軸に隠れる)。右コマはテラコッタの矢印2本(口→マイク、口→まわりの人の話し手側の耳)だけで、ディープティールが無いことを確認。Opus QA 1回目の指摘で、矢印の軸の上下に残っていた耳の通り道の線の名残(灰色の細い線)をティールで消した。1344×756を1200×675に縮小 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, pink, skin color, white, black, gray, yellow or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, loud or gross. Whenever a person appears, draw the person only as a simple flat pictogram-like silhouette of a head, a neck and the tops of the shoulders, filled with flat light teal (#92b5ab) and outlined in dark brown. It is not a realistic person, it does not resemble any real person, and it has no age, gender or character details: no eyes, no eyebrows, no eyelashes, no cheeks, no lips, no teeth, no tongue, no hair, no hairstyle, no accessories, no clothes details and no skin texture. A person seen from the side has a smooth profile with one gentle bump for the nose, one small notch in the outline for the slightly open mouth, and one simple rounded ear shape on the side of the head. A person seen from the front has a plain round head with no face at all and one small simple rounded ear on each side of the head. Whenever the inside of a head is shown, it is a see-through flat diagram, not an anatomical drawing and not a cut-open head: the head stays one flat light teal shape, and only the ear opening, the ear canal, the eardrum and the cochlea are drawn inside it as small simple flat shapes. Never draw the skull, bones, teeth, the brain, blood, blood vessels, muscles, nerves, the inside of the throat or mouth, organs, cut surfaces or any realistic body parts. A traveling voice is drawn only as smooth, solid, gently curved arrows of even thickness with one arrowhead at the end: an arrow that travels through the air is always terracotta orange (#e08454), and an arrow that travels through the inside of the head is always deep teal (#3a6960); both have a thin dark brown outline and exactly the same thickness and style, and an arrow never changes its color along its length. Never draw sound as wavy lines, zigzags, wave patterns, rows of ripples, musical notes, speech bubbles, question marks or exclamation marks, unless this prompt explicitly asks for a small mark, and never make one arrow look lower or higher in pitch than the other. Whenever a microphone appears, draw it as one simple, generic picture-book microphone that does not look like any real product: a rounded capsule-shaped head with a cream fill, a dark brown outline and three short dark brown horizontal lines across it, on one thin straight dark brown stem standing on a small flat round dark brown base, with no buttons, lights, cable, logo, letters or numbers. Do not draw smartphones, voice recorders, computers, headphones, earphones, loudspeakers, hands, hands covering ears, a teacher, a classroom, a blackboard or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、人物のシルエット=淡ティール、空気の道の矢印=テラコッタオレンジ、骨の道の矢印=ディープティール、
耳の通り道・蝸牛=クリーム+ダークブラウンの線、耳の穴=ダークブラウンの小さな楕円、鼓膜=ダークブラウンの短い太線、のどの印=ダークブラウンの短い線3本、
マイク=クリームの頭+ダークブラウンの線・柄・台、イラスト2のコマ=クリーム地+ダークブラウンの線、
カバーのパネル=ディープティール(カバーには骨の道を描かないので、色の対応とはぶつからない)、カバーの机=テラコッタの陰影色、線・文字・引き出し線=ダークブラウン。

---

## 1. 記事カバー(`covers/jibun-no-koe.png`, 1280×670)

本文冒頭のフック(発表の練習で、自分の声を録音して聞いてみる。本文4〜6行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側にディープティールのパネルと、
横向きのシルエットがマイクに向かって話している絵**の左右レイアウトにする。

**注意**:
- 人物は顔の特徴のない横向きのシルエット1人だけ(上記「人物・録音機器の扱い」)。写実的な人物・実在の人物・先生らしい人物にしない。
- マイクは実在の製品に似せない簡単な形。スマートフォン・ICレコーダー・ヘッドホンは描かない。
- 口からマイクへは、テラコッタの短い矢印1本だけ(空気の道の色と合わせる)。カバーには頭の中の部品・骨の道の矢印を描かない(仕組みはイラスト1・2で説明する。
  小さい絵で矢印の始点・終点を誤って描くのを避けるため)。音符・波線・「?」マーク・吹き出しも描かない。
- タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a flat deep teal (#3a6960) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Across the bottom of the panel, draw one flat desk top as a wide horizontal strip in the shadow tone (#bf673c) with a dark brown outline, about one fifth of the panel's height tall.

In the left half of the panel, draw exactly one person, as described in the style notes below, seen from the side and facing right, as a large light teal (#92b5ab) silhouette of the head, the neck and the tops of the shoulders. The head is about two fifths of the panel's height tall, and the shoulders are hidden behind the desk top. The mouth is a small notch in the profile outline, slightly open as if the person is speaking. Do not draw any parts, lines or arrows inside the head.

In the right half of the panel, draw exactly one microphone, as described in the style notes below, standing on the desk top, with a stem just tall enough that the microphone head is at the height of the person's mouth, leaving a clear gap in front of the mouth. Between the mouth and the microphone head, draw one short straight terracotta orange (#e08454) arrow with a dark brown outline, pointing right, starting just in front of the mouth and ending with its arrowhead just touching the microphone head. The person, the desk top, the microphone and the arrow stay completely inside the panel. Do not draw a smartphone, a voice recorder, headphones, earphones, a computer, papers, a teacher, a classroom or any labels.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
録音した自分の声が
「なんか変」なのはなぜ?
自分にだけ聞こえる
「骨の道」の声が、
録音には入らない
The full title is 「録音した自分の声が「なんか変」なのはなぜ? 自分にだけ聞こえる「骨の道」の声が、録音には入らない」 and every character must match it exactly, with no characters added, removed or changed. The second line begins with one pair of Japanese corner brackets 「」 around なんか変, and the fourth line begins with one pair of Japanese corner brackets 「」 around 骨の道; all four brackets must be drawn. The character 入 in 入らない must be drawn as 入, not as 人. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest line, the second line with twelve characters including the two brackets and the question mark, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and no part of the person, the desk, the microphone or the arrow may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, pink, skin color, white, black, gray, yellow or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, loud or gross. Whenever a person appears, draw the person only as a simple flat pictogram-like silhouette of a head, a neck and the tops of the shoulders, filled with flat light teal (#92b5ab) and outlined in dark brown. It is not a realistic person, it does not resemble any real person, and it has no age, gender or character details: no eyes, no eyebrows, no eyelashes, no cheeks, no lips, no teeth, no tongue, no hair, no hairstyle, no accessories, no clothes details and no skin texture. A person seen from the side has a smooth profile with one gentle bump for the nose, one small notch in the outline for the slightly open mouth, and one simple rounded ear shape on the side of the head. A person seen from the front has a plain round head with no face at all and one small simple rounded ear on each side of the head. Whenever the inside of a head is shown, it is a see-through flat diagram, not an anatomical drawing and not a cut-open head: the head stays one flat light teal shape, and only the ear opening, the ear canal, the eardrum and the cochlea are drawn inside it as small simple flat shapes. Never draw the skull, bones, teeth, the brain, blood, blood vessels, muscles, nerves, the inside of the throat or mouth, organs, cut surfaces or any realistic body parts. A traveling voice is drawn only as smooth, solid, gently curved arrows of even thickness with one arrowhead at the end: an arrow that travels through the air is always terracotta orange (#e08454), and an arrow that travels through the inside of the head is always deep teal (#3a6960); both have a thin dark brown outline and exactly the same thickness and style, and an arrow never changes its color along its length. Never draw sound as wavy lines, zigzags, wave patterns, rows of ripples, musical notes, speech bubbles, question marks or exclamation marks, unless this prompt explicitly asks for a small mark, and never make one arrow look lower or higher in pitch than the other. Whenever a microphone appears, draw it as one simple, generic picture-book microphone that does not look like any real product: a rounded capsule-shaped head with a cream fill, a dark brown outline and three short dark brown horizontal lines across it, on one thin straight dark brown stem standing on a small flat round dark brown base, with no buttons, lights, cable, logo, letters or numbers. Do not draw smartphones, voice recorders, computers, headphones, earphones, loudspeakers, hands, hands covering ears, a teacher, a classroom, a blackboard or anything else that this prompt does not ask for. In this image, draw only the one person, the desk top, the one microphone and the one short arrow inside the panel; do not draw any ear parts, any arrow inside the head or any deep teal arrow.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(録音した自分の声が/「なんか変」なのはなぜ?/自分にだけ聞こえる/「骨の道」の声が、/録音には入らない)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「録」「音」「変」「骨」「聞」の字形崩れ、「入らない」の「入」が「人」になっていないか、
  かぎかっこ「」2組の欠落・片方だけ、「なぜ」「だけ」の濁点の欠落に特に注意)。「?」が全角で描かれる程度の差は許容。
  「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。人物・マイク・矢印・机がパネルからはみ出していないか。
- **人物(最重要)**: 顔の特徴のないシルエットか。目・まゆ・くちびる・歯・髪・服の柄・肌色が描かれていないか。写実的な人物・実在の人物・先生らしい人物(眼鏡・教室・黒板)に見えないか。
  特定の性別・年齢を強く感じさせる形(長い髪・ひげ等)になっていないか。崩れている場合は再生成する。
- **マイク(最重要)**: 実在の製品に強く似ていないか(メーカーらしいロゴ・ボタン・ランプ・特徴的な網目・コードが無いか)。スマートフォン・ICレコーダー・ヘッドホンになっていないか。
- 矢印が口からマイクの頭へ向かうテラコッタの1本だけか(向きが逆・ディープティールの矢印・頭の中の矢印・波線・音符・「?」マークが描かれていないか)。
- 肌色・白・黒・灰色・青が使われていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉)。

---

## 2. 解説イラスト1: 自分の声が自分の耳に届く「空気の道」と「骨の道」(`illustrations/jibun-no-koe-01.png`)

本文該当箇所: 46行目の📎(「自分の声には、もう1本の道がある」節の末尾、「ふだん聞いている自分の声は、この2本の道から届いた音がまざったものです。」の直後)。マーカーの文言:
「横向きの頭の断面図。口から出て空気中を回り、耳の穴→鼓膜→蝸牛へ届く「空気の道」と、頭の骨の中を通って蝸牛へ直接届く「骨の道」の2本を、色分けした矢印で示す」

本文との対応:
- 音の正体はふるえ。空気のふるえが耳に届き、鼓膜がふるえ、さらに奥の蝸牛へ伝わる(本文20〜26行目)。空気を通って耳に届く音=「空気の道」(本文30行目)。
- 声を出すと頭の骨もふるえ、そのふるえは骨を伝わって蝸牛に直接届く=「骨の道」(本文36〜38行目)。
- 空気の道は、口から外に出て、ぐるっと回って耳の穴から入る道。骨の道は、頭の中を通りぬけて、内側から耳の奥に届く道(本文40〜42行目)。
- ふだん聞いている自分の声は、2本の道から届いた音がまざったもの(本文44行目)→ 2本の矢印の矢じりが、同じ蝸牛で終わる。
- 「鼓膜(こまく)」「蝸牛(かぎゅう)」の読みは本文24・26行目のふりがなに合わせる。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **矢印の始点・終点(最重要)**: 上記「対策」2・3のとおり。空気の道=口 → 頭の上を回る外の空気 → 頭のうしろから耳の穴 → 耳の通り道 → 鼓膜 → 蝸牛の**左側**で終わる。
  骨の道=のどの内側(短い線3本の印)→ 頭の中 → 蝸牛の**下側**で終わる。骨の道は頭の外に出ず、耳の穴・耳の通り道・鼓膜を通らない。2本は交差しない。
- **画面の向きを固定する**: 人物は右向き(顔が右)。耳の通り道は耳の穴から**右(顔のほう)**へ伸び、その右端に鼓膜、そのすぐ右に蝸牛。
- 2本の矢印は同じ太さ・同じなめらかな形(上記「対策」4)。波線・音符・「低い」「高い」の文字を描かない。
- 頭は淡ティール一色のシルエット。骨・脳・歯・舌・血管・切り口は描かない(上記「対策」6)。耳小骨は描かない。部品の大きさ・位置は模式図であって、実物どおりではない(数値は描かない)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children that shows the two ways your own voice reaches your own ear, drawn as a flat see-through diagram of a head seen from the side. It is not a medical drawing and not a technical chart: there are no axes, no grids, no scales, no numbers and no sentences of explanation anywhere.

Slightly left of the center of the image, draw one person, as described in the style notes below, seen from the side and facing right, as one large flat light teal (#92b5ab) silhouette of the head, the neck and the tops of the shoulders. The head is a little less than half of the image height tall. Leave a clear empty space of about one fifth of the image height above the top of the head, a clear empty space of about one fifth of the image width to the right of the face, and a clear empty space of about one fifth of the image width to the left of the back of the head. The shoulders may be cut off by the bottom edge of the image. The mouth is a small notch in the profile outline on the right side of the face, slightly open as if the person is speaking. Draw one simple rounded ear shape on the side of the head, a little behind the middle of the head from front to back, and at about the middle of the head's height.

Inside the head, draw these small parts as see-through flat shapes, much larger than in real life so that children can see them. In the middle of the ear shape, draw the ear opening as one small dark brown oval. From the ear opening, draw the ear canal as one short straight horizontal tube with a cream fill and a dark brown outline that runs toward the right, that is, toward the face, about as long as the ear shape is tall. At the right end of the ear canal, draw the eardrum as one short thick dark brown line standing straight up across the end of the tube. Just to the right of the eardrum, almost touching it, draw the cochlea as one small snail-shell spiral with a cream fill and a dark brown spiral line, about half as tall as the ear shape. Do not draw any tiny bones between the eardrum and the cochlea, and do not draw any other parts inside the head.

Draw the air path as one long terracotta orange (#e08454) arrow. It starts at the mouth and goes out into the open air to the right of the face, then curves upward and goes back to the left above the top of the head, always in the open air with a clear gap from the head, then comes down in the open air behind the back of the head. At the height of the ear opening, it turns to the right, passes over the back part of the head and the outer ear, goes into the ear opening, runs through the ear canal and through the eardrum, and ends with its arrowhead touching the left side of the cochlea. Apart from this last part, from the back of the head to the cochlea, the air path never touches or crosses the head.

Draw the bone path as one deep teal (#3a6960) arrow with exactly the same thickness as the air path. It starts inside the neck, at the front of the throat just below the jaw, where three tiny short dark brown lines around its starting point show that the voice makes this place shake. From there it goes up through the inside of the head in one gentle curve and ends with its arrowhead touching the bottom of the cochlea. The whole bone path stays inside the silhouette: it never goes out into the air, never enters the ear canal, and never touches the ear opening or the eardrum. The air path and the bone path never cross each other, and both arrowheads end at the same cochlea.

In the open air to the upper right of the head, just outside the curve of the terracotta arrow and next to it, write 「空気の道」 in bold. To the right of the neck, outside the silhouette and below the level of the mouth, write 「骨の道」 in bold, and draw one thin dark brown leader line from this label to the middle of the deep teal arrow, ending on that arrow.

In the lower left part of the image, below the place where the terracotta arrow turns toward the ear and to the left of the neck, write three labels stacked from top to bottom, left-aligned, with a clear gap between them: 「耳の穴」, 「鼓膜(こまく)」 and 「蝸牛(かぎゅう)」, with full-width parentheses. From each label, draw one thin dark brown leader line that ends exactly on its own part: from 「耳の穴」 to the small dark brown oval of the ear opening, from 「鼓膜(こまく)」 to the lower end of the short thick line of the eardrum, and from 「蝸牛(かぎゅう)」 to the snail-shell spiral of the cochlea. The leader lines do not cross each other.

Keep a clear empty margin above the terracotta arrow, at the left and right edges and around every label, about one twentieth of the image height, so that no text or arrow touches or is cut off by the edges. The labels must not overlap the silhouette, the arrows or the ear parts, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, pink, skin color, white, black, gray, yellow or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, loud or gross. Whenever a person appears, draw the person only as a simple flat pictogram-like silhouette of a head, a neck and the tops of the shoulders, filled with flat light teal (#92b5ab) and outlined in dark brown. It is not a realistic person, it does not resemble any real person, and it has no age, gender or character details: no eyes, no eyebrows, no eyelashes, no cheeks, no lips, no teeth, no tongue, no hair, no hairstyle, no accessories, no clothes details and no skin texture. A person seen from the side has a smooth profile with one gentle bump for the nose, one small notch in the outline for the slightly open mouth, and one simple rounded ear shape on the side of the head. A person seen from the front has a plain round head with no face at all and one small simple rounded ear on each side of the head. Whenever the inside of a head is shown, it is a see-through flat diagram, not an anatomical drawing and not a cut-open head: the head stays one flat light teal shape, and only the ear opening, the ear canal, the eardrum and the cochlea are drawn inside it as small simple flat shapes. Never draw the skull, bones, teeth, the brain, blood, blood vessels, muscles, nerves, the inside of the throat or mouth, organs, cut surfaces or any realistic body parts. A traveling voice is drawn only as smooth, solid, gently curved arrows of even thickness with one arrowhead at the end: an arrow that travels through the air is always terracotta orange (#e08454), and an arrow that travels through the inside of the head is always deep teal (#3a6960); both have a thin dark brown outline and exactly the same thickness and style, and an arrow never changes its color along its length. Never draw sound as wavy lines, zigzags, wave patterns, rows of ripples, musical notes, speech bubbles, question marks or exclamation marks, unless this prompt explicitly asks for a small mark, and never make one arrow look lower or higher in pitch than the other. Whenever a microphone appears, draw it as one simple, generic picture-book microphone that does not look like any real product: a rounded capsule-shaped head with a cream fill, a dark brown outline and three short dark brown horizontal lines across it, on one thin straight dark brown stem standing on a small flat round dark brown base, with no buttons, lights, cable, logo, letters or numbers. Do not draw smartphones, voice recorders, computers, headphones, earphones, loudspeakers, hands, hands covering ears, a teacher, a classroom, a blackboard or anything else that this prompt does not ask for. In this image, do not draw a microphone, a second person or a desk.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「空気の道」「骨の道」「耳の穴」「鼓膜(こまく)」「蝸牛(かぎゅう)」. Do not draw any numbers, other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The arrows, the three small lines at the throat and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **空気の道(最重要)**: テラコッタの矢印が**口から始まり**、頭の外の空気の中を回って、**耳の穴 → 耳の通り道 → 鼓膜を通り、蝸牛で終わる**か。
  矢じりが蝸牛にふれているか(耳の穴の手前・鼓膜の手前で終わっていないか)。耳の穴に入るまでの部分が、顔・頭の中を通っていないか(頭のうしろから耳までの短い部分を除く)。
  - よくある崩れ: 矢印が耳から口へ向かう(向きが逆)/矢印が顔の中を横切って蝸牛の上を通ってから耳に入る/矢印が耳の穴で終わる/矢印が頭の外で終わる。いずれも**仕組みが誤って読める**ので不採用。
- **骨の道(最重要)**: ディープティールの矢印が**のどの内側(あごのすぐ下)から始まり**、頭の中だけを通って、**蝸牛に直接(下側から)**届いているか。
  頭の外に出ていないか、耳の穴・耳の通り道・鼓膜を通っていないか(鼓膜を通ると「骨の道も鼓膜から入る」と読めるので不採用)。のどの印(短い線3本)が始点にあるか。
- **色の対応(最重要)**: 空気の道=テラコッタ、骨の道=ディープティールか。ラベルの取り違え(テラコッタの矢印に「骨の道」)が無いか。矢印の途中で色が変わっていないか。
- **2本の矢印の形(最重要)**: 同じ太さ・同じなめらかな形か。どちらかが波線・ギザギザ・太さの変わる線になっていないか(「骨の道は低い音だけ」と読める表現にしない)。
  2本が交差していないか。2本の矢じりが同じ蝸牛で終わっているか。
- **耳の部品の並び**: 耳の穴(耳の形の中の小さな楕円)→ 右へ伸びる短い管 → 管の右端の短い太線(鼓膜)→ そのすぐ右のらせん(蝸牛)、の順か。
  左右の入れかわり(蝸牛が耳の穴より後ろ)・鼓膜と蝸牛の間の小さな骨・らせんが2つ、になっていないか。
- 頭の中に骨・頭蓋骨・脳・歯・舌・血管・切り口が描かれていないか。人物に目・髪・くちびる・肌色が無いか。写実的な人物・実在の人物に見えないか。
- 5個の文字(空気の道/骨の道/耳の穴/鼓膜(こまく)/蝸牛(かぎゅう))が崩れていないか(「骨」「穴」「鼓膜」「蝸牛」の字形、ふりがなの「こまく」「かぎゅう」、全角かっこの欠落に注意)、
  端で切れていないか。引き出し線がそれぞれの部品で終わっているか(「鼓膜」の線が蝸牛に、「蝸牛」の線が鼓膜に、などの取り違えが無いか)。
  数字・英字・色コード・「気導音」「骨導音」「低音」等が紛れ込んでいないか。
- **矢印の始点・終点・色・交差、耳の部品の並び、ラベルのどれかが崩れていて、再生成でも直らない場合は、図全体を PIL で作図し直す**
  (シルエット=楕円と多角形の組み合わせ、耳の通り道=角丸長方形、鼓膜=太線、蝸牛=らせんの点列、矢印=曲線の点列+三角形の矢じりで、座標指定で正確に描けるため。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。シルエットだけが良く矢印が崩れている場合は、Gemini に矢印・ラベル無しの版を生成させ、
  耳の部品・矢印・文字を PIL で描き込んでもよい。

---

## 3. 解説イラスト2: 「ふだん自分に聞こえる声」と「録音した声/まわりの人に聞こえる声」の2コマ比較(`illustrations/jibun-no-koe-02.png`)

本文該当箇所: 64行目の📎(「録音には「空気の道」しか入らない」節の末尾、「友だちが「いつもの声だよ」と言ったのは、そのためです。」の直後)。マーカーの文言:
「左右2コマの比較。左「ふだん自分に聞こえる声」=空気の道+骨の道の2本の矢印。右「録音した声/まわりの人に聞こえる声」=空気の道の矢印だけで、骨の道の矢印が消えている」

本文との対応:
- マイクは空気のふるえをキャッチして音を記録する。頭の骨の中を通る音は、マイクには届かない。録音されるのは「空気の道」の声だけ(本文52〜54行目)。
- いつも聞いている声から、「骨の道」の分がぬけ落ちる(本文56行目)。
- あなたの声は、友だちの耳にも空気を通って届く。頭の骨のふるえは、友だちの耳には届かない(本文60行目)。
- 録音の声は、まわりの人に聞こえている声に**近い**(本文62行目。163行目の注記で「同じ」としない理由を説明)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **左コマ**: イラスト1と同じ描き方(右向きのシルエット、耳の穴・耳の通り道・鼓膜・蝸牛、テラコッタの空気の道とディープティールの骨の道。始点・終点もイラスト1と同じ)。
- **右コマ(最重要)**: テラコッタの矢印2本だけ。1本は口からマイクの頭へ、もう1本はマイクの上を弧を描いて越え、正面向きのまわりの人の**話し手側の耳**へ、外から届く。
  **右コマにはディープティールを一切使わない**(骨の道の矢印・ティールのマイク・ティールの背景も無し)。話し手の頭の中には部品も矢印も描かない(上記「対策」のとおり)。
- 「同じ」「=」の文字・記号を描かない(本文62行目は「近い」)。「空気の道だけ」の文字で、右コマに届くのは空気の道だけであることを示す。
- 2コマの話し手は同じ大きさ・同じ向き(右向き)・同じ高さ。
- 図の下の文は、本文52行目(頭の骨の中を通る音は、マイクには届きません)と60行目(頭の骨のふるえは、友だちの耳には届きません)をまとめたもの。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly side-by-side comparison for children, not a technical chart: there are no axes, no grids, no scales and no numbers anywhere.

Draw two panels of exactly the same size side by side, each a rounded rectangle with a cream fill and a dark brown outline, with a clear gap between them. Above the left panel, centered on it, write 「ふだん自分に聞こえる声」 in bold. Above the right panel, centered on it, write 「録音した声」 on the first line and 「まわりの人に聞こえる声」 on the second line, both in bold. The heading of the left panel is at the same height as the second line of the heading of the right panel.

In the left panel, draw one person, as described in the style notes below, seen from the side and facing right, as a light teal (#92b5ab) silhouette of the head, the neck and the tops of the shoulders, a little left of the middle of the panel, with the shoulders resting on the bottom edge of the panel. Leave a clear empty space above the head and to the left and right of the person. Inside the head, draw small see-through parts as simple flat shapes, larger than in real life: one small dark brown oval for the ear opening in the middle of the ear shape, one short straight cream ear canal tube with a dark brown outline running from the ear opening toward the right, that is, toward the face, one short thick dark brown line for the eardrum at the right end of the ear canal, and one small cream snail-shell spiral with a dark brown line for the cochlea just to the right of the eardrum. Draw the air path as one terracotta orange (#e08454) arrow that starts at the mouth, goes out into the open air to the right of the face, curves upward and goes back to the left above the top of the head in the open air with a clear gap from the head, comes down in the open air behind the back of the head, turns right at the height of the ear opening, goes into the ear opening, runs through the ear canal and the eardrum, and ends with its arrowhead touching the left side of the cochlea. Draw the bone path as one deep teal (#3a6960) arrow with exactly the same thickness, which starts inside the neck at the front of the throat just below the jaw, where three tiny short dark brown lines mark its starting point, goes up through the inside of the head in one gentle curve, and ends with its arrowhead touching the bottom of the cochlea. The bone path stays completely inside the silhouette and never enters the ear canal or touches the eardrum, and the two arrows never cross each other. Write 「空気の道」 in bold in the open air to the upper right of the head, next to the terracotta arrow. Write 「骨の道」 in bold to the right of the neck, outside the silhouette, with one thin dark brown leader line ending on the middle of the deep teal arrow.

In the right panel, draw the same person, exactly the same size, seen from the side and facing right, in the left third of the panel, at the same height as in the left panel, with the shoulders resting on the bottom edge of the panel. In this panel, do not draw any ear parts inside this person's head and do not draw any arrow inside this person's head. In the middle of the right panel, in front of the person's mouth with a clear gap, draw one microphone, as described in the style notes below, standing on the bottom edge of the panel, with its head at the height of the person's mouth. Just below the microphone's base, inside the panel, write 「マイク」. In the right third of the right panel, draw one more person, seen from the front and facing the viewer, as a light teal silhouette of the head, the neck and the tops of the shoulders, with no face at all and one small rounded ear on each side of the head, the same size as the first person, with the shoulders resting on the bottom edge of the panel. Just above the head of this front-facing person, write 「まわりの人」.

In the right panel, draw exactly two terracotta orange arrows, with the same thickness as the arrows in the left panel, both starting at the mouth of the person facing right. The first arrow goes straight to the right through the open air and ends with its arrowhead touching the head of the microphone. The second arrow arcs gently upward over the microphone through the open air, then comes down and ends with its arrowhead touching, from the outside, the ear on the left side of the front-facing person, which is the ear nearer to the speaker. In the open air just above the arc of the second arrow, write 「空気の道だけ」 in bold. In the right panel there is no deep teal arrow, no deep teal color at all, and nothing drawn inside either head.

Below the two panels, centered across the whole image, write the sentence 「骨の道の音は、マイクにもまわりの人の耳にも届かない」 in dark brown.

Keep a clear empty margin above the headings, below the bottom sentence and at the left and right edges, about one twelfth of the image height, so that no text, panel or arrow touches or is cut off by the edges. The labels must not overlap the people, the microphone or the arrows, except for the thin leader line.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, pink, skin color, white, black, gray, yellow or blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, loud or gross. Whenever a person appears, draw the person only as a simple flat pictogram-like silhouette of a head, a neck and the tops of the shoulders, filled with flat light teal (#92b5ab) and outlined in dark brown. It is not a realistic person, it does not resemble any real person, and it has no age, gender or character details: no eyes, no eyebrows, no eyelashes, no cheeks, no lips, no teeth, no tongue, no hair, no hairstyle, no accessories, no clothes details and no skin texture. A person seen from the side has a smooth profile with one gentle bump for the nose, one small notch in the outline for the slightly open mouth, and one simple rounded ear shape on the side of the head. A person seen from the front has a plain round head with no face at all and one small simple rounded ear on each side of the head. Whenever the inside of a head is shown, it is a see-through flat diagram, not an anatomical drawing and not a cut-open head: the head stays one flat light teal shape, and only the ear opening, the ear canal, the eardrum and the cochlea are drawn inside it as small simple flat shapes. Never draw the skull, bones, teeth, the brain, blood, blood vessels, muscles, nerves, the inside of the throat or mouth, organs, cut surfaces or any realistic body parts. A traveling voice is drawn only as smooth, solid, gently curved arrows of even thickness with one arrowhead at the end: an arrow that travels through the air is always terracotta orange (#e08454), and an arrow that travels through the inside of the head is always deep teal (#3a6960); both have a thin dark brown outline and exactly the same thickness and style, and an arrow never changes its color along its length. Never draw sound as wavy lines, zigzags, wave patterns, rows of ripples, musical notes, speech bubbles, question marks or exclamation marks, unless this prompt explicitly asks for a small mark, and never make one arrow look lower or higher in pitch than the other. Whenever a microphone appears, draw it as one simple, generic picture-book microphone that does not look like any real product: a rounded capsule-shaped head with a cream fill, a dark brown outline and three short dark brown horizontal lines across it, on one thin straight dark brown stem standing on a small flat round dark brown base, with no buttons, lights, cable, logo, letters or numbers. Do not draw smartphones, voice recorders, computers, headphones, earphones, loudspeakers, hands, hands covering ears, a teacher, a classroom, a blackboard or anything else that this prompt does not ask for. In this image, do not draw a desk, and do not draw any sign that the two headings of the right panel mean exactly the same thing, such as an equals sign.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「ふだん自分に聞こえる声」「録音した声」「まわりの人に聞こえる声」「空気の道」「骨の道」「マイク」「まわりの人」「空気の道だけ」「骨の道の音は、マイクにもまわりの人の耳にも届かない」. Do not draw any numbers, other text, letters, English words, units, symbols used as text, equals signs or color codes anywhere in the image. The arrows, the three small lines at the throat and the leader line are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **左コマの2本の矢印(最重要)**: イラスト1と同じ基準で確認する。テラコッタ=口 → 外の空気 → 耳の穴 → 耳の通り道 → 鼓膜 → 蝸牛、ディープティール=のどの内側 → 頭の中 → 蝸牛に直接(下側から)。
  骨の道が頭の外に出ていないか、耳の通り道・鼓膜を通っていないか。2本が交差していないか。2本が同じ太さ・同じなめらかな形か。
- **右コマに骨の道が無いか(最重要)**: 右コマにディープティールの矢印・ディープティールの色が**1か所も無い**か。話し手の頭の中に部品・矢印が描かれていないか。
- **右コマの空気の道(最重要)**: テラコッタの矢印が**ちょうど2本**で、どちらも**話し手の口から始まり**、1本がマイクの頭で、もう1本がまわりの人の**話し手側の耳**で終わっているか。
  向きが逆(マイク → 口)になっていないか。まわりの人への矢印が顔の真ん中・頭の上で終わっていないか。
- **左右の取り違え(最重要)**: 左=「ふだん自分に聞こえる声」で矢印2色、右=「録音した声」「まわりの人に聞こえる声」で矢印テラコッタだけ、の対応か。見出しが入れかわっていないか。
- 「同じ」「=」など、録音の声とまわりの人に聞こえる声が「同じ」と読める文字・記号が無いか(本文62行目は「近い」)。
- 2コマの話し手が同じ大きさ・同じ右向き・同じ高さか。まわりの人が正面向きで、顔の特徴が無いか。人物に目・髪・くちびる・肌色が無いか。写実的な人物・実在の人物・先生らしい人物に見えないか。
- マイクが実在の製品に強く似ていないか(ロゴ・ボタン・ランプ・コードが無いか)。スマートフォン・ICレコーダー・ヘッドホン・机が描かれていないか。
- 9個の文字(ふだん自分に聞こえる声/録音した声/まわりの人に聞こえる声/空気の道/骨の道/マイク/まわりの人/空気の道だけ/骨の道の音は、マイクにもまわりの人の耳にも届かない)が崩れていないか
  (「録」「聞」「骨」「届」の字形、「ふだん」「だけ」の濁点、「マイク」の「イ」「ク」に注意)、端で切れていないか。数字・英字・色コード・音符・波線が紛れ込んでいないか。
- **矢印の始点・終点・本数・色、右コマのディープティールの混入、ラベルのどれかが崩れていて、再生成でも直らない場合は、図全体を PIL で作図し直す**
  (コマ=角丸長方形、シルエット=楕円と多角形、マイク=角丸長方形と線と楕円、耳の部品=角丸長方形・太線・らせんの点列、矢印=曲線の点列+三角形の矢じりで、座標指定で正確に描けるため。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1は1200×900px(4:3)、解説イラスト2は横1200px前後(16:9、1200×675px)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/jibun-no-koe.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/jibun-no-koe-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/jibun-no-koe-02.png').size)"
  ```
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすとシルエット・らせんがゆがむため)
- [ ] 日本語テキスト(タイトル・ラベル・文とも)が崩れていないか拡大して確認(「録」「骨」「聞」「鼓膜」「蝸牛」「届」の字形、「入」と「人」の取り違え、濁点・全角かっこの欠落)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「録音した自分の声が「なんか変」なのはなぜ? 自分にだけ聞こえる「骨の道」の声が、録音には入らない」・48字。かぎかっこ2組)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、人物・マイク・矢印・机がパネルの外にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「cochlea」「eardrum」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **イラスト1・2(左コマ): 空気の道(テラコッタ)が口 → 外の空気 → 耳の穴 → 耳の通り道 → 鼓膜 → 蝸牛、骨の道(ディープティール)がのどの内側 → 頭の中 → 蝸牛に直接、か。骨の道が頭の外に出ず、耳の穴・耳の通り道・鼓膜を通っていないか。2本が交差せず、同じ蝸牛で終わっているか(最重要)**
- [ ] **イラスト2(右コマ): テラコッタの矢印2本だけが話し手の口からマイクとまわりの人の耳へ届き、ディープティールが1か所も無いか(最重要)**
- [ ] **全画像共通: 2本の矢印が同じ太さ・同じなめらかな形で、波線・ギザギザ・音符・「低い」「高い」の文字など「骨の道は低い音だけ」と読める表現が無いか(最重要)**
- [ ] 全画像共通: 空気の道=テラコッタ、骨の道=ディープティールの色の対応が一致しているか。矢印の途中で色が変わっていないか
- [ ] 矢印の始点・終点・色・本数が再生成でも直らない場合は、PIL で作図し直す(イラスト1・2は図全体、または矢印・耳の部品・文字だけ。カバーはタイトルの文字だけ)
- [ ] 全画像共通: 人物が顔の特徴のないシルエットで、写実的な人物・実在の人物・書き手(そら先生)・先生らしい人物に見えないか。目・髪・くちびる・肌色が無いか
- [ ] 全画像共通: 頭の中に骨・頭蓋骨・脳・歯・血管・切り口・耳小骨が描かれていないか。手・耳をふさぐ手・イヤホン・ヘッドホン・スマートフォン・ICレコーダーが無いか
- [ ] 全画像共通: マイクが実在の製品に強く似ていないか(ロゴ・ボタン・ランプ・コードが無いか)
- [ ] 全画像共通: 画像内に数字が1つも無いか確認(周波数・年・課題番号が紛れ込んでいないか)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(肌色・白・黒・灰色・青になっていないか)
- [ ] 本文にない具体的な数値・固有名詞・用語(2kHz・1〜3kHz・2019年・17K18693・21K21314・東京大学・情報処理学会・信州大学・米村美紀・Kimura・気導音・骨導音・声帯・のど・側頭骨・耳小骨・脳・低音・高音・同じ・=等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/jibun-no-koe.png` /
`illustrations/jibun-no-koe-01.png`(横向きの頭の透視の模式図に、「空気の道」と「骨の道」を色分けした矢印)/
`illustrations/jibun-no-koe-02.png`(左「ふだん自分に聞こえる声」=空気の道+骨の道/右「録音した声/まわりの人に聞こえる声」=空気の道だけ、の2コマ比較)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/jibun-no-koe-01.png` … `articles/jibun-no-koe.md` 46行目の📎(「自分の声には、もう1本の道がある」節の末尾、「ふだん聞いている自分の声は、この2本の道から届いた音がまざったものです。」の直後)
- `illustrations/jibun-no-koe-02.png` … `articles/jibun-no-koe.md` 64行目の📎(「録音には「空気の道」しか入らない」節の末尾、「友だちが「いつもの声だよ」と言ったのは、そのためです。」の直後)
