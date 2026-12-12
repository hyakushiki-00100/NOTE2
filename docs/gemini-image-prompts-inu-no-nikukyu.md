# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は整形前の下書き(`articles/inu-no-nikukyu.md`、2026-12-10 時点)の行番号。整形後は、`note-formatter` が作る貼り付け手順ファイル(`articles/inu-no-nikukyu.paste-guide.md` の想定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「犬は雪の上をはだしで歩いても、なぜ足が冷えきりにくいの?」(`articles/inu-no-nikukyu.md`)用イラスト一式
**確定タイトル**: 「犬は雪の上をはだしで歩いても、なぜ足が冷えきりにくいの? 肉球の血管にかくれた「あたたかさの乗りかえ」」(51字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・くすぐり・マンホールのふた 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- **この記事の画像には数字を1つも描かない**(タイトルにも数字が無い)。プロンプト本文の数字が画像に紛れ込まないよう、
  比率・大きさ・本数・乗客の数などは**すべて英単語で書き**、アラビア数字は色コードの中にしか出てこないようにしている。
- **この記事の図は、血の流れの向きと熱の移る向きが主役で、科学的な正確さが最重要。**生成AIは矢印の向き・色の対応を
  取り違えやすいため、次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を各確認ポイントに明記している(管・矢印・バス・丸は図形の組み合わせなので、座標指定で正確に描けるため)。
  1. **色の対応を3枚で固定**: 動脈(体から肉球へ向かう、あたたかい血)=**テラコッタオレンジ**、静脈(肉球から体へもどる、冷えた血)=
     **ディープティール**。イラスト2のバスも、行きのバス(動脈)=テラコッタ、帰りのバス(静脈)=ディープティール。
     動脈と静脈の色を途中で変えない(グラデーションで温度を表すと、色の対応が崩れやすいため)。
  2. **流れの向き**: イラスト1は「上=体のほう/下=雪のほう」と画面の向きを固定し、動脈の矢印は**下向き**、静脈の矢印は**上向き**。
     イラスト2は「左=体/右=肉球」と固定し、行きのバスは**右向き**、帰りのバスは**左向き**。
  3. **熱の移る向き**: イラスト2の「乗りかえ」の矢印は**3本とも、上の行きのバス(動脈)から下の帰りのバス(静脈)へ向かう下向き**。
     上向き(静脈→動脈)の矢印を1本も描かせない。
  4. **「肉球側ほど冷たく、体側ほどあたたかく」(📎マーカーの指示)は、色のグラデーションではなく「バスに乗っているお客さんの数」と
     「両端のブロックの色」で表す。**色のグラデーションはブランドの配色ルール(パレット外の中間色を作らない)に反し、
     しかも動脈=テラコッタ/静脈=ティールという色の対応を崩すため。お客さん(窓の中の丸)の数を次のようにした:
     - 行きのバス(左→右): 六・四・二(肉球に近づくほど減る。肉球に着いても**ゼロにしない**=本文94行目「少し冷めています」、42行目「血が通わなければ、元気でいられません」)
     - 帰りのバス(左→右): 五・三・一(肉球を出たばかりは少なく、体に近づくほど増える。いちばん右も**ゼロにしない**=本文84行目「あまり乗っていません」)
     - どの位置でも**行きのバスのほうが、すぐ下の帰りのバスより1人多い**(本文100行目「となりの帰りの血のほうが、いつも少しだけ冷たい状態が続きます」)。
     - 数のつじつま: 行きのバスが減った分(六→四→二で2人ずつ)だけ帰りのバスが増え(一→三→五で2人ずつ)、肉球に着いた2人のうち1人だけが
       「雪に逃げる」(本文94行目「雪に逃げていくあたたかさが少なくなります」)。数字は画像に描かず、窓の数で見せる。
     この分け方(グラデーションをやめた点)の是非は `writer`/`note-qa` の確認対象。
- **イラスト1は、管がどこにつながるかを描かない。**拡大の窓の中では、動脈も静脈も窓の上の端から下の端まで通り抜け、窓の中では
  曲がらない・終わらない・つながらない。本文は「動脈のまわりを細い静脈が網のように取り囲んでいた」(66行目)までしか書いておらず、
  肉球の先で動脈と静脈がどうつながるか(PubMed の要旨にある、動脈と静脈を直接つなぐ血管など)は本文で扱っていないため。
  また窓の下の端を「肉球の表面」にすると、管が皮ふを突き抜けて雪に出ているように見えるので、窓の外の文字は「雪のほう」(向き)にした。
- イラスト1の「網のように取り囲む」は、縦の図(網の袋に包まれたびん)だけだと、静脈が動脈の左右に並んでいるだけに見えやすいため、
  右下に**「輪切りにすると」の小窓**(まん中にテラコッタの丸1つ、そのまわりをティールの小さな丸がぐるりと囲む)を添えた。
- **犬は「特定の実在犬種に強く似せない」**ため、犬種名はプロンプトに書かず(犬種名を書くと、否定文でもその犬種に寄ることがあるため)、
  外見を具体的に固定している: テラコッタ一色の短い毛・クリームの口元と胸・先が前に折れた短いたれ耳・短くまっすぐなしっぽ・
  模様やぶちなし・顔のマスク模様なし・しっぽの先の白なし。とくに、巻いたしっぽ+立ち耳(日本の柴犬に似る)、
  黒・茶・白の三色のぶち(2011年の研究で使われたと一部の記事が伝える犬種に似る。本文195行目の注記で犬種を書かないことにしている)、
  青い目・顔のマスク模様(本文120行目で名前が出る寒い土地の犬種に似る)を避ける。
- **犬は寒さに震えたり苦しそうにしたりしない**。笑顔で元気に歩く姿にする。いっぽうで「寒さに無敵」とも読めないよう(本文110行目)、
  吹雪・氷・つらら・氷点下を思わせる場面にはせず、「雪がつもった朝」(本文4行目)の穏やかな雪の日にする。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側の絵(パネル)との非重複を明記している。

**犬・血管の扱い(全画像共通・重要)**:
- 犬は絵本調の丸くてかわいい形。カバーとイラスト1で同じ姿(テラコッタの体・クリームの口元と胸・陰影色のたれ耳・ダークブラウンの鼻と点の目・
  口を閉じた笑顔・舌なし・脚4本・短くまっすぐなしっぽ1本)。**くつ・ブーツ・くつ下・服・マフラー・首輪・名札は描かない**
  (タイトルの「はだしで」と矛盾させない。首輪の名札に文字が入るのも避ける)。
- 震え線・鼻水・涙・霜・つらら・けが・包帯・赤くなった足など、寒くてつらい・痛い表現は描かない。
- **血管は、ストローのようななめらかな管の模式図**にする。赤い血・血のしずく・切り口・筋肉・骨・内臓・皮ふの質感は描かない。
  イラスト1も「犬を切った断面」ではなく、「肉球の中をのぞく拡大の窓」として描く(足を切った絵にしない)。
- **人物は描かない**(子ども・飼い主・研究者・手・顔も含む)。犬のリードも描かない(持つ人が必要になるため)。

**安全・内容面の制約(全画像共通)**:
- **本文にない数値・固有名詞を描き込まない。**画像には数字を1つも入れない。年(2011年・2013年・2016年・2018年)、頭数・本数(4頭・16本)、
  温度・「氷点下」、犬種名(ハスキー、一部の記事が伝える研究の犬種)、人名(Akiyama・Ninomiya)、機関名(ヤマザキ学園大学・ヤマザキ動物看護大学・麻布大学・
  コーネル大学・米国獣医師会・AVMA・PubMed・Britannica 等)、論文名・雑誌名は**画像には入れない**。
- 「対向流熱交換」「電子顕微鏡」「鋳型」「凍傷」「融雪剤」の語も画像には入れない(文字を必要最小限にするため。対向流熱交換の説明は本文70〜72行目が文章で行う)。
- 研究の場面(顕微鏡・研究室・プラスチックの鋳型)、凍傷・融雪剤(本文112〜138行目)、ペンギン・鳥・猫・クジラ・イルカ(本文140〜166行目)は描かない(図の主題からそれるため)。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: クリーム・テラコッタオレンジ(陰影色)・ディープティール(淡色)・ダークブラウン。
  雪はクリーム(イラスト1だけは後から淡ティールを薄めた色にした。下の「色の使い分け」参照)、雪の日の空は淡ティール。**血管を赤・ピンクにしない。**白・黒・灰色・青・黄色・グラデーション・光のぼかしなど新しい色は使わない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/inu-no-nikukyu.png`、1280×670) | ✅ 生成・保存済み。画像編集なし(生成画像が1280×670)。タイトル5行が確定タイトルと一致。犬は特定の犬種に寄せない絵本風で、震え・首輪・リードなし |
| 解説イラスト1(`illustrations/inu-no-nikukyu-01.png`、肉球の中で、動脈(行きの道)のまわりを細い静脈(帰りの道)が網のように取り囲む様子と、血の流れる向き) | ✅ 生成・保存済み。雪の部分がパレット外の純白だったため、PILでサブ色ティールを薄めた色(約 #E9F0EE)に塗り替えた(Opus QA 1・2回目の指摘。クリーム系では背景と見分けがつかなかった)。1344×756を1200×675に縮小。窓の中は、まん中の動脈(テラコッタ、下向きの矢印)を静脈(ディープティール、上向きの矢印)が網のように取り囲む。上=「体のほう」、下=「雪のほう」。「輪切りにすると」の小窓は、まん中の動脈のまわりを静脈8本が囲む |
| 解説イラスト2(`illustrations/inu-no-nikukyu-02.png`、行きのバス(動脈)と帰りのバス(静脈)が逆向きに並んで走り、あたたかさのお客さんが行きから帰りへ乗りかえるたとえ図) | ✅ 生成・保存済み。生成画像では帰りのバスのいちばん左のお客さんが4人だったため、PILで空いていた窓に1人足して5人にした(Opus QA 1回目の指摘)。1344×756を1200×675に縮小。行きのバス(テラコッタ、右向き)のお客さんは左から6・4・2人、帰りのバス(ディープティール、左向き)は左から5・3・1人。乗りかえの矢印3本は上のバスから下のバスへ。肉球から「雪に逃げる」矢印1本 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Snow is always drawn in cream. Do not introduce any other colors such as red, pink, white, black, gray, yellow or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, sad or dangerous. Do not draw any people, human faces, hands, human bodies, owners, children or scientists anywhere in the image, and do not draw a leash. Whenever a dog appears, draw it as one cute, simple, round picture-book dog that does not look like any particular real breed: a smooth short coat in one flat terracotta orange (#e08454) color with no spots, patches, saddle markings or face mask, a cream muzzle and chest, short soft ears that fold forward at the tips in the shadow tone (#bf673c), a small dark brown nose, two simple dark brown dot eyes, a gentle closed-mouth smile with no tongue, exactly four legs, and one short straight tail that is not curled over its back and has no white tip. The dog always looks happy and comfortable: it is never shivering, never hunched with cold, never crying and never hurt, and it has no shaking lines, frost, icicles, runny nose, wounds, bandages or red paws. It wears nothing: no shoes, no boots, no socks, no clothes, no scarf, no collar and no tag. Whenever blood vessels appear, draw them as smooth, soft, simple tubes like drinking straws, in a flat diagram style, never realistic: the artery, which carries warm blood from the body toward the paw pad, is always terracotta orange (#e08454), and the veins, which carry cooled blood from the paw pad back toward the body, are always deep teal (#3a6960); a tube never changes its color along its length. Never draw red blood, blood drops, cut surfaces, wounds, muscles, bones, organs or skin texture. Whenever a bus appears, draw it as a simple, friendly, side-view picture-book bus: a rounded box body in one flat color, a row of exactly six square windows with cream glass along its side, two round dark brown wheels, and no face, no driver, no people, no letters, no numbers, no route sign and no logo. Whenever warmth is shown as a passenger, draw it as one small round terracotta orange ball with a dark brown outline, with no face, no arms and no legs; it is not a person. Do not draw snowstorms, ice, icicles, thermometers, road salt, microscopes, laboratories, other animals such as cats, penguins, birds, whales or dolphins, or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、雪=クリーム(ただしイラスト1だけは、生成画像の雪に下側の輪郭線がなく、クリームでは背景に溶けてしまうため、後から淡ティールを薄めた色 約 #E9F0EE に塗った)、雪の日の空(カバーのパネル)=淡ティール、犬=テラコッタの体+クリームの口元と胸+陰影色の耳、
足あと=淡ティール、動脈=テラコッタオレンジ、静脈=ディープティール、拡大の窓・輪切りの小窓=クリーム地+太いダークブラウンの枠、
動脈の上の矢じり=クリーム、行きのバス=テラコッタオレンジ、帰りのバス=ディープティール、バスの窓=クリーム、
あたたかさのお客さん=テラコッタの丸、「乗りかえ」と「雪に逃げる」の矢印=テラコッタの陰影色、体のブロック=テラコッタ、
肉球のブロック=淡ティール、線・文字・引き出し線=ダークブラウン。

---

## 1. 記事カバー(`covers/inu-no-nikukyu.png`, 1280×670)

本文冒頭のフック(雪がつもった朝、犬がうれしそうに走り回っている。くつをはかず、肉球のまま歩いている。本文4〜10行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に淡ティールのパネル(雪の日)と
雪の上を元気に歩く犬**の左右レイアウトにする。

**注意**:
- 犬は1匹だけ。笑顔で、片方の前足を上げて元気に歩く。震え・つらそうな表情・霜・つららは描かない。くつ・服・首輪・リードは描かない。
- 特定の実在犬種に強く似せない(上記「犬・血管の扱い」の外見指定を守る)。
- 雪は穏やかに降る小さな丸い粒だけ。吹雪・氷・つらら・温度計は描かない(本文110行目「犬が寒さに無敵なわけではありません」と矛盾する、
  極端な寒さの場面にしないため)。
- カバーには血管・バス・お客さんを描かない(仕組みはイラスト1・2で説明する)。人物は描かない。
- タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a plain light teal (#92b5ab) fill and a thick dark brown outline, like a window onto a calm snowy morning. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. The lower third of the panel is soft, gently rolling snowy ground, drawn as flat cream (#fbf3e4) with a dark brown line along its top edge. In the light teal sky above the ground, scatter about a dozen small round cream dots as gently falling snowflakes; they are small and calm, not a snowstorm.

On the snowy ground, in the middle of the panel, draw exactly one dog, as described in the style notes below, seen from the side, walking happily and briskly toward the left, with one front paw lifted in mid-step, its head up, a cheerful closed-mouth smile and its short straight tail raised. The dog stands on top of the snow; its paws are not sunk deep into it. Behind the dog, to its right, draw a short trail of four small paw prints on the snow in light teal, each made of four small oval toe marks above one larger rounded pad mark. The dog, the paw prints and the snowflakes stay completely inside the panel. Do not draw shoes, boots, clothes, a scarf, a collar, a leash, a person, a thermometer, ice or icicles.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
犬は雪の上をはだしで
歩いても、なぜ足が
冷えきりにくいの?
肉球の血管にかくれた
「あたたかさの乗りかえ」
The full title is 「犬は雪の上をはだしで歩いても、なぜ足が冷えきりにくいの? 肉球の血管にかくれた「あたたかさの乗りかえ」」 and every character must match it exactly, with no characters added, removed or changed. The fifth line begins and ends with one pair of Japanese corner brackets 「」 around あたたかさの乗りかえ, and both brackets must be drawn. The question mark at the end of the third line may be drawn either narrow or full width. Choose a font size so that the longest line, the fifth line with twelve characters including the two brackets, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and no part of the dog, the paw prints or the snowflakes may appear in the title area.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Snow is always drawn in cream. Do not introduce any other colors such as red, pink, white, black, gray, yellow or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, sad or dangerous. Do not draw any people, human faces, hands, human bodies, owners, children or scientists anywhere in the image, and do not draw a leash. Whenever a dog appears, draw it as one cute, simple, round picture-book dog that does not look like any particular real breed: a smooth short coat in one flat terracotta orange (#e08454) color with no spots, patches, saddle markings or face mask, a cream muzzle and chest, short soft ears that fold forward at the tips in the shadow tone (#bf673c), a small dark brown nose, two simple dark brown dot eyes, a gentle closed-mouth smile with no tongue, exactly four legs, and one short straight tail that is not curled over its back and has no white tip. The dog always looks happy and comfortable: it is never shivering, never hunched with cold, never crying and never hurt, and it has no shaking lines, frost, icicles, runny nose, wounds, bandages or red paws. It wears nothing: no shoes, no boots, no socks, no clothes, no scarf, no collar and no tag. Whenever blood vessels appear, draw them as smooth, soft, simple tubes like drinking straws, in a flat diagram style, never realistic: the artery, which carries warm blood from the body toward the paw pad, is always terracotta orange (#e08454), and the veins, which carry cooled blood from the paw pad back toward the body, are always deep teal (#3a6960); a tube never changes its color along its length. Never draw red blood, blood drops, cut surfaces, wounds, muscles, bones, organs or skin texture. Whenever a bus appears, draw it as a simple, friendly, side-view picture-book bus: a rounded box body in one flat color, a row of exactly six square windows with cream glass along its side, two round dark brown wheels, and no face, no driver, no people, no letters, no numbers, no route sign and no logo. Whenever warmth is shown as a passenger, draw it as one small round terracotta orange ball with a dark brown outline, with no face, no arms and no legs; it is not a person. Do not draw snowstorms, ice, icicles, thermometers, road salt, microscopes, laboratories, other animals such as cats, penguins, birds, whales or dolphins, or anything else that this prompt does not ask for. In this image, do not draw any blood vessels, buses or warmth balls.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(犬は雪の上をはだしで/歩いても、なぜ足が/冷えきりにくいの?/肉球の血管にかくれた/「あたたかさの乗りかえ」)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「雪」「歩」「冷」「肉球」「血管」「乗」の字形崩れ、「はだし」の「だ」の濁点の欠落、
  「あたたかさ」の「た」の数(3つ)、かぎかっこ「」の欠落に特に注意)。「?」が全角で描かれる程度の差は許容。
  「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。犬・足あと・雪の粒がタイトル側にはみ出していないか。
- **犬の表情と様子(最重要)**: 笑顔で元気に歩いているか。震え線・縮こまった姿勢・涙・鼻水・霜・つらら・赤い足・けがが描かれていないか。舌(ピンク・赤)が出ていないか。
- **犬種(最重要)**: 特定の実在犬種に強く似ていないか。とくに、巻いたしっぽ+とがった立ち耳(柴犬風)、黒・茶・白の三色のぶち(ビーグル風)、
  青い目・顔のマスク模様(ハスキー風)になっていないか。似ている場合は再生成する(犬は PIL ではかわいく描けないため、作図し直しではなく再生成で直す)。
- 犬が1匹だけで、脚が4本・しっぽが1本・耳が2つか(脚が5本・しっぽが2本などの崩れに注意)。くつ・ブーツ・服・マフラー・首輪・名札・リードが無いか。
- 足あとが「指の跡4つ+大きな跡1つ」の形で、犬の後ろ(右側)に続いているか。人の足あとになっていないか。
- 雪が穏やかな小さい粒で、吹雪・氷・つらら・温度計・人物・他の動物が描かれていないか。血管・バス・お客さんの丸が描かれていないか。
- 赤・ピンク・白・黒・灰色・青が使われていないか(雪が白、空が青になっていないか)。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み)。

---

## 2. 解説イラスト1: 肉球の中で、動脈のまわりを静脈が網のように取り囲む様子(`illustrations/inu-no-nikukyu-01.png`)

本文該当箇所: 68行目の📎(「動脈のまわりを、静脈が取り囲んでいた」節、「行きの道に、帰りの道がぴったり寄りそっている形です。」の直後)。マーカーの文言:
「肉球の断面。中を通る動脈(行きの道)のまわりを、細い静脈(帰りの道)が網のように取り囲んでいる様子。血の流れる向きを矢印で示す」

本文との対応:
- 動脈=心臓から体のすみずみへ血を運ぶ管、「行きの道」(本文30行目)。体のあたたかい血が、行きの道を通って肉球に届く(本文34行目)。
- 静脈=体のすみずみから心臓へ血をもどす管、「帰りの道」(本文32行目)。帰りの血は、肉球で冷えた血(本文84行目)。
- 肉球の動脈のまわりを、細い静脈が網のように取り囲んでいた。行きの道に、帰りの道がぴったり寄りそっている(本文66行目)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **画面の向きを固定する**: 拡大の窓の上=「体のほう」、下=「雪のほう」。犬の脚が上から下へ肉球に向かうのと同じ向き。
- **色と矢印の向き(最重要)**: 動脈=テラコッタの太い管1本で、矢じりは**下向き**(体→肉球)。静脈=ディープティールの細い管(動脈の三分の一ほどの太さ)で、
  矢印は**上向き**(肉球→体)。凡例の矢印(ラベルの横)も同じ向き。
- **静脈は動脈より細く、網のように動脈を包む**(本文66行目「細い静脈が網のように」)。静脈が動脈の片側だけに並ぶ・静脈が動脈より太い、にはしない。
- 窓の中では、管は上の端から下の端まで通り抜け、**曲がらない・終わらない・つながらない**(上記「対策」のとおり、本文で扱っていない
  つながり方を描かないため)。動脈と静脈の色を途中で変えない。
- **熱の移る矢印はこの図には描かない**(本文の流れでは、熱のやりとりは70行目以降の「対向流熱交換」とバスのたとえで初めて説明するため。
  熱のやりとりはイラスト2で示す)。
- 「断面」は、犬の足を切った絵ではなく、**肉球の中をのぞく拡大の窓**として描く(血・切り口を生々しく描かないため)。
  右下の「輪切りにすると」の小窓も、管を輪切りにした「丸の並び」だけで、切り口の質感・赤い色は描かない。
- 管の太さ・本数は模式図であって、実際の大きさ・本数ではない(数値は描かない)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture for children that shows what is inside a dog's paw pad as a flat diagram, not a medical drawing and not a technical chart: there are no axes, no grids, no scales, no numbers and no sentences of explanation anywhere.

In the left part of the image, occupying roughly the left quarter of the width, draw a low mound of cream snow with a dark brown line along its top edge, and on it exactly one dog, as described in the style notes below, seen from the side, standing calmly and facing right, with a happy face. Around the bottom of the front paw that is nearer to the viewer, where the paw pad touches the snow, draw one small dashed dark brown circle. Above the dog, at the top left of the image, write the label 「肉球の中のようす」 in bold.

In the middle of the image, draw one tall rounded rectangle window with a cream fill and a thick dark brown outline, about two thirds of the image height tall and about one quarter of the image width wide. From the top and the bottom of the small dashed circle around the paw, draw two thin dashed dark brown lines to the upper left corner and the lower left corner of this window, showing that the window is a close-up of the inside of the paw pad. Just above the top edge of the window, centered, write 「体のほう」 with one small dark brown triangle pointing up just to its right. Just below the bottom edge of the window, centered, write 「雪のほう」 with one small dark brown triangle pointing down just to its right.

Inside the window, draw one artery as a thick straight terracotta orange (#e08454) tube with a dark brown outline that runs straight down the middle of the window, from the top edge of the window to the bottom edge, about one fifth of the window's width thick. Both ends of the tube are simply cut off by the window edges, as in a close-up; inside the window the tube does not end, does not turn and does not connect to anything. On this artery, draw three cream chevron arrowheads evenly spaced along it, all pointing down, toward the bottom of the window.

Around the artery, draw the veins as a loose net of thin deep teal (#3a6960) tubes with dark brown outlines, each about one third as thick as the artery. Three thin veins run straight up and down on the left side of the artery and three on the right side, close to it, from the top edge of the window to the bottom edge, and many short thin deep teal cross tubes join neighboring veins to each other, some of them passing in front of the artery from the left veins to the right veins, so that the artery looks as if it is wrapped in a loose string net bag. The artery stays clearly visible through the gaps of the net from top to bottom. The veins never join the artery. On the outermost vein on the left and the outermost vein on the right, draw two small cream chevron arrowheads each, all pointing up, toward the top of the window.

In the right part of the image, in its upper half, write two labels stacked from top to bottom with a clear gap between them, left-aligned. The first label is 「動脈(行きの道)」 with full-width parentheses; just to the left of it, draw one slim terracotta orange arrow pointing straight down, and from the label draw one thin dark brown leader line to the artery inside the window, ending on a part of the artery that is visible between the veins. The second label is 「静脈(帰りの道)」 with full-width parentheses; just to the left of it, draw one slim deep teal arrow pointing straight up, and from the label draw one thin dark brown leader line to the outermost vein on the right, ending on that vein.

In the right part of the image, in its lower half, draw one circle window with a cream fill and a thick dark brown outline, about one third of the image height in diameter. Across the middle height of the tall window, draw one short horizontal dashed dark brown line that crosses the whole bundle of tubes, and from the right end of this dashed line draw one thin dark brown line to the left edge of the circle window. Just above the circle window, write 「輪切りにすると」. Inside the circle window, show the tubes as they look when cut straight across and seen end-on, as simple flat circles: in the center, one terracotta orange circle with a dark brown outline, about one third of the circle window's diameter, which is the artery; around it, in one ring close to it, eight small deep teal circles with dark brown outlines, each about one third of the artery circle's diameter, evenly spaced all the way around it, which are the veins surrounding the artery. There are no arrows and no labels inside the circle window, and the circles are flat, with no texture, no shading and no red color.

Keep a clear empty margin above the top labels, below the bottom label and at the left and right edges, about one twelfth of the image height, so that no text, dog, window or tube touches or is cut off by the edges. The labels must not overlap the dog, the windows or the tubes, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Snow is always drawn in cream. Do not introduce any other colors such as red, pink, white, black, gray, yellow or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, sad or dangerous. Do not draw any people, human faces, hands, human bodies, owners, children or scientists anywhere in the image, and do not draw a leash. Whenever a dog appears, draw it as one cute, simple, round picture-book dog that does not look like any particular real breed: a smooth short coat in one flat terracotta orange (#e08454) color with no spots, patches, saddle markings or face mask, a cream muzzle and chest, short soft ears that fold forward at the tips in the shadow tone (#bf673c), a small dark brown nose, two simple dark brown dot eyes, a gentle closed-mouth smile with no tongue, exactly four legs, and one short straight tail that is not curled over its back and has no white tip. The dog always looks happy and comfortable: it is never shivering, never hunched with cold, never crying and never hurt, and it has no shaking lines, frost, icicles, runny nose, wounds, bandages or red paws. It wears nothing: no shoes, no boots, no socks, no clothes, no scarf, no collar and no tag. Whenever blood vessels appear, draw them as smooth, soft, simple tubes like drinking straws, in a flat diagram style, never realistic: the artery, which carries warm blood from the body toward the paw pad, is always terracotta orange (#e08454), and the veins, which carry cooled blood from the paw pad back toward the body, are always deep teal (#3a6960); a tube never changes its color along its length. Never draw red blood, blood drops, cut surfaces, wounds, muscles, bones, organs or skin texture. Whenever a bus appears, draw it as a simple, friendly, side-view picture-book bus: a rounded box body in one flat color, a row of exactly six square windows with cream glass along its side, two round dark brown wheels, and no face, no driver, no people, no letters, no numbers, no route sign and no logo. Whenever warmth is shown as a passenger, draw it as one small round terracotta orange ball with a dark brown outline, with no face, no arms and no legs; it is not a person. Do not draw snowstorms, ice, icicles, thermometers, road salt, microscopes, laboratories, other animals such as cats, penguins, birds, whales or dolphins, or anything else that this prompt does not ask for. In this image, do not draw any buses or warmth balls, and do not draw any arrows that show warmth moving between the tubes.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「肉球の中のようす」「体のほう」「雪のほう」「動脈(行きの道)」「静脈(帰りの道)」「輪切りにすると」. Do not draw any numbers, other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The arrows, chevrons, triangles, dashed lines and leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **色と流れの向き(最重要)**: 動脈(テラコッタの太い管)の矢じりが**すべて下向き**(体のほう→雪のほう)か。静脈(ディープティールの細い管)の矢じりが**すべて上向き**(雪のほう→体のほう)か。
  ラベル横の凡例の矢印も、「動脈(行きの道)」=テラコッタ・下向き/「静脈(帰りの道)」=ディープティール・上向きか。
  - よくある崩れ: 色とラベルの取り違え(テラコッタの管に「静脈」の引き出し線)/動脈の矢じりが上向き・静脈の矢じりが下向き/上下の向きの文字(体のほう/雪のほう)の取り違え/
    管の途中で色が変わる(テラコッタ→ティールのグラデーション)/静脈が赤・青、動脈が赤・ピンク。いずれも**科学的に誤り、または色の対応が崩れる**ので不採用。
- **網のように取り囲んでいるか(最重要)**: 静脈が動脈の**両側**にあり、横につなぐ細い管が動脈の手前を通って、網の袋に包まれたように見えるか。
  静脈が動脈より**細い**か(静脈の太さ÷動脈の太さが三分の一前後。半分を超えて太い・動脈と同じ太さは不採用)。動脈が網のすき間から上から下まで見えるか。
- **管がつながっていないか(最重要)**: 窓の中で、動脈と静脈がつながる・管が曲がって折り返す・管が窓の途中で終わる、になっていないか(本文で扱っていない構造を描かないため)。
- **輪切りの小窓(最重要)**: まん中にテラコッタの丸が1つ、そのまわりをディープティールの小さな丸がぐるりと**一周**囲んでいるか(片側だけ・半周だけは不採用)。
  ティールの丸がテラコッタの丸より小さいか。切り口の質感・赤い色・陰影が無いか。
- 犬の扱い: カバーと同じ外見で、笑顔か。震え・涙・霜・けが・くつ・首輪が無いか。脚4本・しっぽ1本か。実在の犬種(柴犬風・ビーグル風・ハスキー風)に強く似ていないか。
  点線の丸が前足の肉球のあたり(雪にふれるところ)を囲み、2本の点線が拡大の窓の左の上下の角へつながっているか。
- 犬の足を切った絵・血・切り口・筋肉・骨・爪の中身など、生々しい表現が無いか。熱の移る矢印(動脈→静脈)がこの図に描き込まれていないか。
- 6個の文字(肉球の中のようす/体のほう/雪のほう/動脈(行きの道)/静脈(帰りの道)/輪切りにすると)が崩れていないか(「脈」「静」「輪」「肉球」の字形、
  「動脈」と「静脈」の取り違え、かっこの欠落に注意)、端で切れていないか。数字・英字・色コードが紛れ込んでいないか。
- **色の対応・矢印の向き・網の形・輪切りの丸の並びのどれかが崩れていて、再生成でも直らない場合は、拡大の窓・凡例・輪切りの小窓を PIL で作図し直す**
  (管=太さを決めた長方形、網=細い縦線と横線の組み合わせ、矢じり=三角形、輪切り=円の配置で、座標指定で正確に描けるため。文字は IPAゴシックで描く。
  配色・文字・配置はこの指示に合わせる)。**左の犬の部分は Gemini の出力を使う**(犬は PIL ではかわいく描けないため。犬が崩れている場合は再生成する)。

---

## 3. 解説イラスト2: 行きのバスと帰りのバス、あたたかさの「乗りかえ」(`illustrations/inu-no-nikukyu-02.png`)

本文該当箇所: 102行目の📎(「あたたかさが、帰りのバスに『乗りかえる』」節の末尾、「だから、長い道のりのあいだずっと、乗りかえが続くのです。」の直後)。マーカーの文言:
「対向流熱交換のたとえ図。体→肉球へ向かう「行きのバス(動脈)」と、肉球→体へもどる「帰りのバス(静脈)」が逆向きに並んで走り、
あたたかさのお客さんが行きから帰りへ乗りかえていく様子。肉球側ほど色を冷たく、体側ほどあたたかく」

本文との対応:
- 行きのバス=動脈の血、体から肉球へ向かう。帰りのバス=静脈の血、肉球から体へもどる(本文78行目)。
- あたたかさは、お客さん。行きのバスに乗って肉球へ向かう(本文80行目)。すぐとなりを、帰りのバスが逆向きに走る(本文82行目)。
- 帰りのバスは肉球で冷えた血で、お客さんはあまり乗っていない(本文84行目)。あたたかさは冷たいほうへ移る(本文86行目)。
- お客さんの一部は、とちゅうで帰りのバスに乗りかえ、体へもどる(本文88〜90行目)。
- 肉球に着くころの血は少し冷めていて、雪に逃げていくあたたかさが少なくなる(本文94行目)。帰りの血はとちゅうであたためられて体にもどる(本文96行目)。
- 行きと帰りの向きが逆なので、となりの帰りの血のほうがいつも少しだけ冷たく、長い道のりのあいだずっと乗りかえが続く(本文98〜100行目)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **向きを固定する(最重要)**: 画像の左=「体」(テラコッタのブロック)、右=「肉球」(淡ティールのブロック、下に雪)。
  上の車線=行きのバス(テラコッタ)が**右向き**に走る。下の車線=帰りのバス(ディープティール)が**左向き**に走る。
  車線の横の長い矢印も、上=テラコッタ・右向き/下=ディープティール・左向き。
- **熱の移る向き(最重要)**: 「乗りかえ」の矢印は3本とも、**上の行きのバス(動脈)から、すぐ下の帰りのバス(静脈)へ向かう下向き**。
  上向き(帰り→行き)の矢印は1本も描かない。
- **お客さんの数(最重要)**: 上記「対策」4のとおり、行きのバスは左から六・四・二、帰りのバスは左から五・三・一。
  どの位置でも上のバスが下のバスより1人多い。いちばん右の2台もゼロにしない。
- 2つの車線は**すぐとなり**に並べる(本文82行目「すぐとなりを」)。車線のあいだは、乗りかえの矢印が入るだけの細いすき間にする。
- 肉球に着いた分のうち、雪に逃げるのは丸1つだけ(本文94行目「雪に逃げていくあたたかさが少なくなります」。ゼロにはしない。本文は「少なくなる」であって「逃げない」ではないため)。
- 📎マーカーの「肉球側ほど色を冷たく、体側ほどあたたかく」は、上記「対策」4のとおり、色のグラデーションではなく、両端のブロックの色(体=テラコッタ/肉球=淡ティール)・
  「あたたかい」「冷たい雪」のラベル・お客さんの数で表す。
- この図には血管の管・犬は描かない(バスが血管のたとえなので、両方を描くと対応が分かりにくくなるため)。バスに顔・運転手・行き先の文字・番号を付けない。
  お客さんは顔・手足の無い丸にする(人物にしない)。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that explains warmth changing buses on its way, not a technical chart: there are no axes, no grids, no scales, no numbers, no clocks and no thermometers anywhere.

At the left end of the image, draw one tall rounded rectangle block in terracotta orange (#e08454) with a dark brown outline, which stands for the warm body, and write 「体」 large and bold in dark brown in its center. Just below this block, write 「あたたかい」.

At the right end of the image, leaving a margin at the right edge of about one tenth of the image width, draw one tall soft rounded block in light teal (#92b5ab) with a dark brown outline, shaped like one plump rounded paw pad, which stands for the paw pad, and write 「肉球」 bold in dark brown in its center. The two blocks are the same height. Directly below the paw pad block, draw one low mound of cream snow with a dark brown outline, touching the bottom of the paw pad block, and write 「冷たい雪」 just below the snow mound.

Between the two blocks, draw a road made of two long straight horizontal lanes, one above the other, each running from the right side of the body block to the left side of the paw pad block. Each lane is a long strip with a cream fill and a dark brown outline. Between the two lanes there is one narrow empty gap about half as tall as a lane, so that the two lanes run right next to each other.

In the upper lane, draw three buses, all exactly the same size, evenly spaced from left to right, each with a terracotta orange body, all facing right and driving to the right, from the body toward the paw pad. Just above the upper lane, draw one long slim terracotta orange arrow pointing to the right, running along almost the whole length of the lane, and write 「行きのバス(動脈)」 with full-width parentheses just above the middle of this arrow.

In the lower lane, draw three buses of exactly the same size as the upper ones, each with a deep teal (#3a6960) body, all facing left and driving to the left, from the paw pad back toward the body. Each lower bus sits directly below one upper bus, so the buses form three pairs, one pair on the left, one in the middle and one on the right. Just below the lower lane, draw one long slim deep teal arrow pointing to the left, running along almost the whole length of the lane, and write 「帰りのバス(静脈)」 with full-width parentheses just below the middle of this arrow.

The warmth passengers sit in the bus windows, one warmth ball per window, and the other windows are empty cream glass. In the upper lane, from left to right, the three terracotta orange buses carry exactly six, four and two warmth balls, so they carry fewer and fewer passengers as they get closer to the paw pad, but the rightmost one still carries some. In the lower lane, from left to right, the three deep teal buses carry exactly five, three and one warmth balls, so the bus that has just left the paw pad carries only one passenger and the buses gain passengers as they get closer to the body. In every pair, the upper bus carries exactly one more warmth ball than the lower bus right below it.

In the gap between the two lanes, at each of the three pairs, draw one short curved arrow in the shadow tone (#bf673c) that starts at the bottom of the upper bus and points down to the top of the lower bus right below it, with one warmth ball halfway along the arrow, jumping down from the upper bus to the lower bus. There are exactly three of these arrows, and all three point downward, from an upper terracotta orange bus to a lower deep teal bus; none of them points up. Just to the right of the middle one of these arrows, write 「乗りかえ」 in bold.

Above the upper lane, near its left end and to the left of the lane label, write 「あたたかさのお客さん」, and draw one thin dark brown leader line from this label down to one warmth ball in a window of the leftmost upper bus.

On the right side of the paw pad block, draw one short curved arrow in the shadow tone that starts at the lower right edge of the paw pad block and points down into the snow mound, with exactly one warmth ball on it, and write 「雪に逃げる」 just to the right of this arrow. This is the only warmth ball outside the buses and the three jumping balls.

Keep a clear empty margin above the top labels, below the bottom labels and at the left and right edges, about one twelfth of the image height, so that no text, block, bus or arrow touches or is cut off by the edges. The labels must not overlap the buses, the blocks or the arrows, except for the thin leader line.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Snow is always drawn in cream. Do not introduce any other colors such as red, pink, white, black, gray, yellow or blue, and do not use gradients, glows or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful, sad or dangerous. Do not draw any people, human faces, hands, human bodies, owners, children or scientists anywhere in the image, and do not draw a leash. Whenever a dog appears, draw it as one cute, simple, round picture-book dog that does not look like any particular real breed: a smooth short coat in one flat terracotta orange (#e08454) color with no spots, patches, saddle markings or face mask, a cream muzzle and chest, short soft ears that fold forward at the tips in the shadow tone (#bf673c), a small dark brown nose, two simple dark brown dot eyes, a gentle closed-mouth smile with no tongue, exactly four legs, and one short straight tail that is not curled over its back and has no white tip. The dog always looks happy and comfortable: it is never shivering, never hunched with cold, never crying and never hurt, and it has no shaking lines, frost, icicles, runny nose, wounds, bandages or red paws. It wears nothing: no shoes, no boots, no socks, no clothes, no scarf, no collar and no tag. Whenever blood vessels appear, draw them as smooth, soft, simple tubes like drinking straws, in a flat diagram style, never realistic: the artery, which carries warm blood from the body toward the paw pad, is always terracotta orange (#e08454), and the veins, which carry cooled blood from the paw pad back toward the body, are always deep teal (#3a6960); a tube never changes its color along its length. Never draw red blood, blood drops, cut surfaces, wounds, muscles, bones, organs or skin texture. Whenever a bus appears, draw it as a simple, friendly, side-view picture-book bus: a rounded box body in one flat color, a row of exactly six square windows with cream glass along its side, two round dark brown wheels, and no face, no driver, no people, no letters, no numbers, no route sign and no logo. Whenever warmth is shown as a passenger, draw it as one small round terracotta orange ball with a dark brown outline, with no face, no arms and no legs; it is not a person. Do not draw snowstorms, ice, icicles, thermometers, road salt, microscopes, laboratories, other animals such as cats, penguins, birds, whales or dolphins, or anything else that this prompt does not ask for. In this image, do not draw a dog and do not draw any blood vessel tubes; the buses stand for the blood vessels.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「体」「あたたかい」「肉球」「冷たい雪」「行きのバス(動脈)」「帰りのバス(静脈)」「あたたかさのお客さん」「乗りかえ」「雪に逃げる」. Do not draw any numbers, other text, letters, English words, units, symbols used as text, route signs or color codes anywhere in the image. The arrows, balls and lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **向きと色の対応(最重要)**: 左=「体」(テラコッタ)、右=「肉球」(淡ティール、下に雪)か。上の車線のバスが**テラコッタで右向き**、下の車線のバスが**ディープティールで左向き**か。
  上の長い矢印=テラコッタ・右向き+「行きのバス(動脈)」、下の長い矢印=ディープティール・左向き+「帰りのバス(静脈)」か。
  - よくある崩れ: バスの向き(前後)と矢印の向きの食い違い/上下のラベルの取り違え(テラコッタのバスに「帰りのバス(静脈)」)/「体」と「肉球」の左右の入れかわり/
    バスの色が車線の中で混ざる。いずれも**仕組みが逆に読める**ので不採用。
- **乗りかえの矢印の向き(最重要)**: 3本とも、**上の行きのバス(テラコッタ)から下の帰りのバス(ディープティール)へ向かう下向き**か。
  1本でも上向き(帰り→行き)があると「冷たいほうからあたたかいほうへ熱が移る」ことになり**科学的に誤り**なので不採用。矢印の途中に丸が1つずつ乗っているか。
- **お客さんの数(最重要)**: 窓の中の丸の数が、上=左から六・四・二、下=左から五・三・一か(拡大して数える)。
  少なくとも「上は右へ行くほど減る」「下は左へ行くほど増える」「どの組も上のバスのほうが多い」「いちばん右の2台がゼロでない」の4点は必須。
  この4点のどれかが崩れていると、本文94〜100行目(肉球に着くころは少し冷めている/帰りの血はあたためられる/となりの帰りの血がいつも少し冷たい)と矛盾する。
- 「雪に逃げる」の矢印が肉球から雪へ**下向き**で、丸が**ちょうど1つ**か(0個・たくさん、は不採用)。逆向き(雪→肉球)になっていないか。
- 2つの車線がすぐとなりに並び、バスが上下でそろって3組になっているか。バスが各6窓で、同じ大きさか。
- バスに顔・運転手・人・行き先の文字・番号・ロゴが無いか。お客さんの丸に顔・手足が無く、人物に見えないか。犬・血管の管・温度計・人物が描かれていないか。
- 9個の文字(体/あたたかい/肉球/冷たい雪/行きのバス(動脈)/帰りのバス(静脈)/あたたかさのお客さん/乗りかえ/雪に逃げる)が崩れていないか
  (「脈」「静」「帰」「逃」「乗」の字形、「動脈」と「静脈」の取り違え、「バス」の濁点、かっこの欠落に注意)、端で切れていないか。数字・英字・色コードが紛れ込んでいないか。
- 赤・ピンク・白・黒・灰色・青・グラデーションが使われていないか(バスが途中で色の変わるグラデーションになっていないか)。
- **向き・色の対応・乗りかえの矢印・お客さんの数のどれかが崩れていて、再生成でも直らない場合は、図全体を PIL で作図し直す**
  (ブロック・車線=角丸長方形、バス=角丸長方形+正方形の窓6つ+円の車輪、お客さん=円、矢印=線と三角形で、座標指定で正確に描けるため。
  お客さんの数もコードで正確に配置できる。文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1・2は横1200px前後(16:9)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/inu-no-nikukyu.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/inu-no-nikukyu-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/inu-no-nikukyu-02.png').size)"
  ```
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと輪切りの丸が楕円になり、犬の形もゆがむため)
- [ ] 日本語テキスト(タイトル・ラベルとも)が崩れていないか拡大して確認(「脈」「静」「輪」「帰」「逃」「乗」「雪」の字形、「動脈」と「静脈」の取り違え、全角かっこの欠落)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「犬は雪の上をはだしで歩いても、なぜ足が冷えきりにくいの? 肉球の血管にかくれた「あたたかさの乗りかえ」」・51字。かぎかっこ1組)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、犬・足あと・雪の粒がパネルの外にはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード等)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **イラスト1: 動脈=テラコッタで矢じりが下向き(体→雪のほう)、静脈=ディープティールで矢じりが上向き(雪のほう→体)か。静脈が動脈より細く、両側から網のように包んでいるか。輪切りの小窓で、テラコッタの丸1つのまわりをティールの丸が一周しているか(最重要)**
- [ ] **イラスト2: 行きのバス=テラコッタで右向き(体→肉球)、帰りのバス=ディープティールで左向き(肉球→体)か。乗りかえの矢印3本がすべて下向き(行き→帰り=動脈→静脈)か。お客さんの数が上=六・四・二、下=五・三・一で、どの組も上が多く、右端の2台もゼロでないか(最重要)**
- [ ] 全画像共通(最重要): 動脈・行きのバス=テラコッタ、静脈・帰りのバス=ディープティールの色の対応が3枚で一致しているか。管・バスの途中で色が変わっていないか
- [ ] 色の対応・矢印の向き・網の形・お客さんの数が再生成でも直らない場合は、PIL で作図し直す(イラスト1は拡大の窓・凡例・輪切りの小窓、イラスト2は図全体。カバーはタイトルの文字だけ)
- [ ] 全画像共通: 犬が笑顔で元気か。震え・涙・霜・つらら・けが・赤い足が無いか。くつ・服・首輪・リードが無いか。脚4本・しっぽ1本か。実在の犬種(柴犬風・ビーグル風・ハスキー風)に強く似ていないか
- [ ] 全画像共通: 人物・手・研究者・顕微鏡・研究室・他の動物(猫・ペンギン・鳥・クジラ)が描かれていないか。血・切り口・筋肉・骨など生々しい表現が無いか
- [ ] 全画像共通: 画像内に数字が1つも無いか確認(年・頭数・本数・温度・お客さんの数の数字が紛れ込んでいないか)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(血管が赤・ピンク、雪が白、空が青になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(2011年・2013年・4頭・16本・氷点下・ビーグル・ハスキー・Akiyama・Ninomiya・ヤマザキ学園大学・麻布大学・コーネル大学・AVMA・対向流熱交換・凍傷・融雪剤等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/inu-no-nikukyu.png` /
`illustrations/inu-no-nikukyu-01.png`(肉球の中で、動脈(行きの道)のまわりを細い静脈(帰りの道)が網のように取り囲む様子と、血の流れる向き)/
`illustrations/inu-no-nikukyu-02.png`(行きのバス(動脈)と帰りのバス(静脈)が逆向きに並んで走り、あたたかさのお客さんが行きから帰りへ乗りかえるたとえ図)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/inu-no-nikukyu-01.png` … `articles/inu-no-nikukyu.md` 68行目の📎(「動脈のまわりを、静脈が取り囲んでいた」節、「行きの道に、帰りの道がぴったり寄りそっている形です。」の直後)
- `illustrations/inu-no-nikukyu-02.png` … `articles/inu-no-nikukyu.md` 102行目の📎(「あたたかさが、帰りのバスに『乗りかえる』」節の末尾、「だから、長い道のりのあいだずっと、乗りかえが続くのです。」の直後)
