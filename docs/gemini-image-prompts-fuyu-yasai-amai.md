# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-18)の `articles/fuyu-yasai-amai.md` の行番号。整形後は `articles/fuyu-yasai-amai.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「冬の野菜は、なぜ寒さで甘くなるの?」(`articles/fuyu-yasai-amai.md`)用イラスト一式
**確定タイトル**: 「冬の野菜は、なぜ寒さで甘くなるの? わざとハウスを開ける「寒締め」のほうれん草は、糖が夏の約9倍」(48字、空白を除くと47字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・雲・温泉・ポインセチア 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・個数・本数の目安など)はすべて英単語で書き**、
  アラビア数字は**カバーのタイトルの「約9倍」の「9」**と色コードの中にしか出てこないようにしている。
  **解説イラスト1・2には数字を1つも描かない。**ラテン文字は1つも許可していない。
- **この記事は「凍るとき、氷は細胞の外(すきま)にでき、水が細胞の中から外へ引き出されて細胞がしぼむ」「糖が多い細胞は水が外へぬけにくい」
  「寒締めはハウスを開けて寒さに当て、土が冷えて根が水を吸いにくくなる」という仕組みが主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を各確認ポイントに明記している(角の丸い四角・点・多角形・矢印・点線・文字は、座標計算と IPAゴシックで正確に描けるため)。
  1. **氷を細胞の中に描かない(イラスト1)。**冷凍食品の説明でよく見る「細胞の中に氷ができ、氷のとげが細胞をつき破る」絵に引っぱられやすい。
     本文94〜96行目は「自然の中でゆっくり冷えていくと、植物はふつう、細胞の外の水から凍りはじめます」「すきまに氷ができると、細胞の中の水が、膜を通って外へ引き出されていきます」。
     共通スタイルとプロンプトで「氷は細胞と細胞のすきまにだけ。細胞の中に氷・氷の結晶・とげを描かない。細胞を破れた・裂けた形にしない」と明記している。
  2. **水の矢印の向きを逆にしない(イラスト1)。**矢印は**細胞の中から始まり、細胞の輪郭(膜)を横切って、すきまの氷へ向かう**(左の細胞の矢印は右向き、右の細胞の矢印は左向き)。
     「細胞の中へ向かう矢印を1本も描かない」と明記している。
  3. **糖が多い細胞を「凍らない」絵にしない(イラスト1)。**本文は糖の働きを「凍ったときに水が外へぬけにくくなる」(110行目)、
     「凍ったときの水不足から細胞膜を守る要因の一つ」(114行目)と書き、凍る温度がどれだけ下がるかは「確認できませんでした」(124行目)としている。
     そのため**糖が多い細胞の段にも、すきまの氷をはっきり描かせ**、ちがいは「しぼみ方が小さい」「水の矢印が少ない」だけにしている。
     「凍らない」「凍りにくい」の文字は画像に入れない(許可する文字に含めていない)。
  4. **しぼみ方の大小を逆にしない(イラスト1)。**糖が少ない段の細胞は大きくしぼみ(もとの五分の三ほど)、糖が多い段の細胞は少しだけしぼむ(もとの六分の五ほど)。
     下記チェックリストの測定コマンドで、細胞の幅をピクセルで比べる。
  5. **ハウスを閉めた絵にしない(イラスト2)。**生成AIはビニールハウスを「全面がビニールでおおわれた形」で描きがちなので、
     左右の横のビニールを**肩の高さまで巻き上げてロール(丸い巻き)にし、ロールの下から地面までにはビニールが無く、骨組みのパイプだけ**、と形で指定した。
     冷たい空気の矢印は**開いた横からだけ入り**、屋根のビニールを通り抜けない。
  6. **根が水を吸う矢印にしない(イラスト2)。**本文80〜82行目は「根を5℃に冷やすと、根が吸う水の量がへりました」「根が水を吸いにくくなり」で、図は「吸いにくくなる」ところを示す。
     水が根に入る矢印・根や茎を上る矢印があると、「冷やすと根がよく水を吸う」と逆に読めるため、**土の中には矢印を1本も描かない**、**水のつぶは根にふれさせない**と明記している。
  7. **入口の描き方(イラスト2)。**入口はハウスの端の面(妻面)にあるため、ハウスを横に切った断面図には本来あらわれない。
     断面図に入口らしき扉を描かせると、奥行きが混ざって形が崩れやすいので、**右上に小さな枠を1つ設け、ハウスを端から見た絵(扉を横に寄せて開けた入口)**で示した(下記「📎マーカーから変えた点」)。
  8. **温度・日数の数字を描かせない。**生成AIは「寒さ」「育て方」の絵に温度計・「5℃」「−2℃」・カレンダーを描き足しがちなので、温度計・時計・カレンダー・数字を禁止している。
     本文の「5℃以下」「8℃以下」「1週間ほど」「2週間ほど」「5日間」は📎マーカーの範囲外で、資料によっても値がちがうので描かない。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **イラスト1**: マーカーは「糖の少ない細胞と、糖の多い細胞をならべてくらべる」。これを**2段×2コマ**(上段=糖が少ない細胞、下段=糖が多い細胞。左のコマ=凍る前、右のコマ=すきまに氷ができると)にした。
    「しぼむ」は大きさの変化なので、凍る前のコマが無いと伝わらないため。右のコマには、凍る前の大きさを**点線**(「もとの大きさ」)で重ねる。
  - **イラスト1の細胞壁は描かない。**📎は102行目で、細胞壁は132〜134行目で初めて出てくる。📎の位置の本文は「細胞=うすい膜のふくろ(水風船)」(90〜92行目)なので、それに合わせて膜の輪郭1本だけで描く。
    細胞壁を描くと、凍ったときに膜と壁のどちらがどう縮むかという、本文が扱っていない細部を絵で主張することになるため。核・葉緑体なども描かない(本文に無い)。
  - **イラスト1の「糖」は、細胞の中の小さなテラコッタの点**で表す。糖は実際には水にとけていて点として見えるわけではないので、点の数としぼみ方は目安であることを
    「しぼみ方や糖の点の数は、正確な比ではありません」と描き込む(雲の記事のイラスト2と同じ扱い)。上段・下段とも、凍る前と後で点の数は変えない(しぼんでも糖の量は同じ)。
  - **イラスト1の下段の説明文は「水が外へぬけにくい」**(マーカーの〈水がぬけにくい〉と本文110行目「水が外へぬけにくくなります」に合わせた)。上段は「水が引き出されて、しぼむ」(本文96〜98行目)。
    本文114行目の「細胞膜を守る」、100行目の「膜のいたみ」は、絵で表すと「膜が破れた絵」になりやすいので描かない。
  - **イラスト2の入口**は、上記7のとおり右上の小さな枠で示し、文字は「入口も開ける」とした(本文144行目「ハウスの入口や、横のビニールを開けます」)。
  - **イラスト2の冷たい空気の矢印の終点は、ハウスの中の地面**にした(マーカーの「冷たい外の空気が入り、土が冷えて」を矢印1本の流れで見せるため)。矢印は地面で止め、土の中には入れない。
  - **イラスト2に「土の中の水」のラベルを足した**(土の中の淡ティールのつぶが水であることを示すため。本文の言葉の範囲)。
  - **イラスト2の題は「わざとハウスを開けて、寒さに当てる」**(本文142行目「ハウスをしばらく開けて寒さに当て」、152行目「わざと開けて寒くする」)。
    マーカーの「寒締めハウスの断面図」の「断面図」は子ども向けには文字にせず、ハウスを切った絵で示す。
  - **カバーの改行の代案について**: 依頼の代案「「寒締め」の/ほうれん草は、糖が夏の約9倍」は、5行目が14字(「9」を含む)になり、
    基本案のいちばん長い4行目「「寒締め」のほうれん草は、」(13字)より**長くなる**ため、横幅が足りない場合の解決にならない(コードで計数)。
    そこで、代案のプロンプトは**6行**「冬の野菜は、/なぜ寒さで甘くなるの?/わざとハウスを開ける/「寒締め」の/ほうれん草は、/糖が夏の約9倍」(いちばん長い行は2行目の11字)にした。
    依頼の5行の代案も、行の分け方だけ差し替えれば使えるが、文字が小さくなるので推奨しない。
- **ほうれん草・水・氷・糖・土・冷たい空気の色の扱い(決定事項)**: ブランドの4色パレットに緑・白・水色は無いため、新しい色を足さず、次のように置き換える。
  - ほうれん草の葉の「緑」= **ディープティール**(葉のすじ・葉柄は淡ティール)。緑・黄緑を使わない。
  - **水(液体)= 淡ティール**(イラスト1の細胞の中身=「水風船」の中の水、すきまの水のつぶ、イラスト2の土の中の水のつぶ)。
  - **氷 = クリームのかたまり+ダークブラウンの線+淡ティールの短いハイライト1本**(既出「氷と塩」の記事と同じ表し方。白・水色にしない)。
  - **糖 = テラコッタオレンジの小さな点**(甘さ=温かみのある色。イラスト1だけに出す)。
  - **水が動く向き(イラスト1)= ディープティールの矢印**(細胞の中の淡ティールの上でも見えるよう、濃い色にした)。
  - **土 = テラコッタの陰影色 `#bf673c`**。土の中に置く文字は、読みやすさのためクリームの小さな角丸の札の上にダークブラウンで書く。
  - **冷たい外の空気(イラスト2)= ディープティールの太い矢印+ダークブラウンの線**。
  - **雪 = クリームの小さな雪の結晶+細いダークブラウンの線**(カバーと、イラスト2のハウスの外だけ)。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネル(ほうれん草と雪)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(農家の人・子ども・手・顔・目も含む)。ほうれん草・葉・細胞・氷・雪・ハウスに顔を描かない(擬人化しない。科学の図として描く)。動物・虫も描かない。
- **雪や霜は描いてよいが、怖い表現にしない。**吹雪・嵐・つらら・しおれた葉・凍って傷んだ株・ひび割れ・注意の看板は描かない。
  本文156行目(寒さで野菜がいたまないよう注意)は、傷んだ野菜の絵にせず、そもそも描かない。イラスト1の細胞も「破れる・裂ける」形にしない(しぼむだけ)。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数字は、カバーのタイトルの「約9倍」の「9」だけ。
  「100g」「2.8g」「0.3g」「約4倍」「5℃」「8℃」「20℃」「1℃」「10℃」「2℃」「1週間」「2週間」「5日間」「12日間」「7」「11」「4.5」「5.0」「2024年」、温度計の目盛り、
  機関名・地名・人名(岩手県・宮城県・鳥取県・福島県・岡山県・蒜山・農研機構・東北農業研究センター・岩手大学・東京工業大学・埼玉大学・北海道大学・アメリカ)、
  「ショ糖」「砂糖」「デンプン」「酵素」「麦芽糖」「シロイヌナズナ」「光合成」「糖度」「ビタミンC」「細胞膜」「細胞壁」「遺伝子」「浸透圧」「凍らない」「凍りにくい」
  「キャベツ」「雪下キャベツ」「大根」「白菜」「じゃがいも」「アクリルアミド」「1円玉」「おひたし」「みそしる」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、ほうれん草の葉=ディープティール(すじ・葉柄は淡ティール)、水=淡ティール、
  氷=クリーム+ダークブラウンの線+淡ティールのハイライト、糖=テラコッタの点、水が動く矢印=ディープティール、土=陰影色、冷たい空気の矢印=ディープティール、
  ハウスのビニール=淡ティール、ハウスの骨組み=ダークブラウン、雪=クリーム、カバーのパネル=淡ティール、線・文字=ダークブラウン。
  緑・黄緑・白・水色・青・灰色・黒・赤・ピンク・黄色・紫・グラデーション・光のぼかし・霜の質感など新しい色は使わない。
- 温度計・時計・カレンダー・暖房機・火・太陽・雲・トラクター・道具・ハウス以外の建物・ほかの野菜(キャベツ・大根・白菜・じゃがいも)・角砂糖・砂糖の袋・スプーン・料理(おひたし・なべ)・
  値札・お店の棚・商品の表示・ロゴ・地図・旗・虫めがねなど、指定していないものは描かない。ハウスはイラスト2だけ、雪はカバーとイラスト2のハウスの外だけ。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/fuyu-yasai-amai.png`、1280×670) | ✅ 生成済み(2026-12-22)。画像編集なし(生成画像が1280×670)。タイトルは6行版(「冬の野菜は、/なぜ寒さで甘くなるの?/わざとハウスを開ける/「寒締め」の/ほうれん草は、/糖が夏の約9倍」)で一字一句一致、数字は「9」だけ。右のパネルはほうれん草の株と雪の結晶、土を確認 |
| 解説イラスト1(`illustrations/fuyu-yasai-amai-01.png`、細胞のすきまに氷ができ、細胞から水が引き出されてしぼむ図。糖が少ない細胞〈上段〉と糖が多い細胞〈下段〉を、凍る前/すきまに氷ができると、の2コマずつでくらべる) | ✅ 生成済み(2026-12-22)。画像編集なし。2段×2コマ、氷は細胞の外のすきま、水の矢印は細胞から外へ、糖の多い段にも氷があり、しぼみ方は糖の少ない段のほうが大きい(目視。糖の点が重なるためコードでの幅の計測はできなかった)、注記「しぼみ方や糖の点の数は、正確な比ではありません」を確認。1152×864を1200×900に拡大。Opus QA 1回目の指摘で PIL 編集(2026-12-22、`scratchpad/fuyu/il1fix.py`): 凍る前の細胞4つで、外側の線の内側のクリームの帯と内側の細い線を、細胞の中の淡ティールで塗りつぶし、輪郭をダークブラウンの線1本にした(糖の点はそのまま)。しぼみ方の比は Opus QA 2回目の実測で、凍る前の細胞の幅が輪郭どうしで約140px、凍ったあとが上段約0.62〜0.64倍、下段約0.70〜0.75倍(1回目に修正前の画像で測った値は、凍る前117px、上段0.70〜0.73倍、下段0.79〜0.84倍)。画像内に「正確な比ではありません」の注記があるので許容。 |
| 解説イラスト2(`illustrations/fuyu-yasai-amai-02.png`、寒締めハウスの断面図。横のビニールを巻き上げ〈右上の小枠で入口も開ける〉、冷たい外の空気が入り、土が冷えて、根が水を吸いにくくなる) | ✅ 生成済み(2026-12-22)。画像編集なし。横のビニールが巻き上げられて開いている、冷たい空気の矢印は地面で止まり土の中に矢印なし、右上の枠で入口の扉が開いている、ラベルの対応を確認。1152×864を1200×900に拡大。Opus QA 1回目〜3回目の指摘で PIL 編集(2026-12-22、`scratchpad/fuyu/il2fix2.py`。生成画像から作り直し。3回目の後に、アーチ内側のパイプの右上の一部を淡ティールにしていたのをダークブラウンに直し、てっぺんの区切り線の下の明るい点を埋めた): ①骨組みのパイプ・アーチ内側のパイプ・ビニールの区切り線(てっぺんを含む3本)・右上の枠のハウスの輪郭と入口の枠の灰色をダークブラウン `#483628` に、ビニールの灰色の部分・ロール・扉・雪の結晶1つの灰色を淡ティール `#92B5AB` に置き換えた。②根のベージュをクリーム `#FBF3E4` に置き換えた(ダークブラウンのふちは残る)。③「土の中の水」の引き出し線(根を指していた)を土の色で消し、札からすぐ上の水のつぶへ引き直した。カバーの「緑」判定 2.83%(目安1%超え)と il2 の 1.45% は、ほうれん草の葉の `#487868` 前後(ディープティールに近い色)で、見た目はティールのため許容と Opus QA が確認。 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as green, yellow-green, white, light blue, sky blue, blue, gray, black, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Spinach leaves are always flat deep teal with light teal veins, on light teal leaf stalks, never green. Liquid water is always flat light teal. Ice is always drawn as cream chunks with a dark brown outline and one short light teal highlight line, never white or light blue. Sugar is always drawn as small flat terracotta orange dots. Soil is always flat shadow tone. Cold outside air is always shown by deep teal arrows with a dark brown outline. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline, never white or blue. Never give the spinach, a leaf, a cell, the ice, a snowflake, the greenhouse or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, farmers, children, hands, faces or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no blizzards, no storms, no icicles, no wilted, broken or damaged-looking plants, no cracks and no warning signs. Do not draw thermometers, clocks, calendars, heaters, fire, the Sun, clouds, tractors, tools, buildings other than a greenhouse that this prompt asks for, other vegetables such as cabbages, radishes, Chinese cabbages or potatoes, sugar cubes, sugar bags, spoons, cooked food, price tags, shop shelves, product labels, logos, maps, flags, magnifying glasses, or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、カバーのパネル=淡ティール、ほうれん草の葉=ディープティール+淡ティールのすじ・葉柄、土=陰影色、
雪=クリーム+細いダークブラウンの線、細胞の中身(水)=淡ティール、細胞の輪郭(膜)=太いダークブラウンの線、すきまの水・土の中の水のつぶ=淡ティール+ダークブラウンの線、
氷=クリームのかたまり+ダークブラウンの線+淡ティールのハイライト1本、糖=テラコッタの小さな点、水が動く矢印=ディープティール、
もとの大きさの点線・コマの間の矢印・引き出し線=ダークブラウン、ハウスの骨組み=ダークブラウンの太い線、ハウスのビニール(巻き上げたロールを含む)=淡ティール+ダークブラウンの線、
冷たい空気の矢印=ディープティール+ダークブラウンの線、土の中の文字の札=クリームの角丸の四角+ダークブラウンの線、文字=ダークブラウン。

---

## 1. 記事カバー(`covers/fuyu-yasai-amai.png`, 1280×670)

本文冒頭のフック(冬のほうれん草のおひたしが甘い。冬の野菜が甘いのは気のせいではない。わざとハウスを開けて寒さに当てる農家がいる。本文4〜12行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に淡ティールのパネルと、土から生えたほうれん草1株・小さな雪の結晶6つほど**の左右レイアウトにする
(既存カバーと同じ)。

**注意**:
- ほうれん草はディープティール(緑にしない)。元気でまっすぐな株にする(しおれた・凍った・傷んだ株にしない)。顔を描かない。
- 雪は「冬」を示す小さな目印。ふわりと舞う小さな結晶だけにし、吹雪・雪山・つらら・霜で白くなった葉にしない。
- ハウス・氷・細胞・糖の点・矢印・ラベルはカバーには描かない(仕組みはイラスト1・2で示す)。
- 人物・手・顔・おひたしなどの料理・お店・値札は描かない。タイトル以外の文字・数字は入れない(数字はタイトルの「9」だけ)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right thirty-eight percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline, like a window looking out at a quiet winter field. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, along its bottom, draw one flat strip of soil in the shadow tone (#bf673c) with a straight top edge, about one fifth of the panel's height tall, staying inside the panel's rounded outline. Growing from the middle of this soil strip, draw exactly one whole spinach plant seen from the side, centered horizontally in the panel, about three fifths of the panel's height tall and about two thirds of the panel's width wide. It is one rosette of about nine leaves that all grow from one point at the soil and spread upward and outward like a fountain. Each leaf is a flat deep teal (#3a6960) leaf blade, a long oval with a slightly pointed tip, with one light teal center vein, on its own thin light teal leaf stalk. The leaves are healthy, fresh and upright: they are not wilted, frozen, curled, frosted or damaged. The roots stay hidden in the soil; do not draw roots. Above and around the plant, draw about six small, simple cream snowflakes with a thin dark brown outline, gently falling, spread out, not touching the plant, the soil, the panel's outline or each other. Do not draw snow piles, icicles, frost, a greenhouse, other plants, the Sun, clouds, people, labels or anything else in the panel.

On the left side of the image, occupying roughly the left sixty percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
冬の野菜は、
なぜ寒さで甘くなるの?
わざとハウスを開ける
「寒締め」のほうれん草は、
糖が夏の約9倍
The full title is 「冬の野菜は、なぜ寒さで甘くなるの? わざとハウスを開ける「寒締め」のほうれん草は、糖が夏の約9倍」 and every character must match it exactly, with no characters added, removed or changed. The fourth line contains one pair of Japanese corner brackets 「」 around 寒締め, and both brackets must be drawn. The kanji 締 and 糖 have many strokes; draw them carefully and correctly. The fifth line contains exactly one Arabic numeral, the nine in 約9倍; it must clearly be the numeral nine, not six, eight or zero, and not a kanji, and it may be drawn either narrow or full width. The question mark at the end of the second line may also be drawn either narrow or full width. Choose a font size so that the longest line, the fourth line with thirteen characters including the two corner brackets and the comma, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the plant, the soil and the snowflakes must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as green, yellow-green, white, light blue, sky blue, blue, gray, black, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Spinach leaves are always flat deep teal with light teal veins, on light teal leaf stalks, never green. Liquid water is always flat light teal. Ice is always drawn as cream chunks with a dark brown outline and one short light teal highlight line, never white or light blue. Sugar is always drawn as small flat terracotta orange dots. Soil is always flat shadow tone. Cold outside air is always shown by deep teal arrows with a dark brown outline. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline, never white or blue. Never give the spinach, a leaf, a cell, the ice, a snowflake, the greenhouse or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, farmers, children, hands, faces or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no blizzards, no storms, no icicles, no wilted, broken or damaged-looking plants, no cracks and no warning signs. Do not draw thermometers, clocks, calendars, heaters, fire, the Sun, clouds, tractors, tools, buildings other than a greenhouse that this prompt asks for, other vegetables such as cabbages, radishes, Chinese cabbages or potatoes, sugar cubes, sugar bags, spoons, cooked food, price tags, shop shelves, product labels, logos, maps, flags, magnifying glasses, or anything else that this prompt does not ask for. In this image, the only plant is the one spinach plant in the panel, the only snowflakes are the small ones in the panel, and there is no greenhouse, no ice, no sugar dots, no cells, no arrows and no labels.

The only text allowed in the image is the Japanese title above, written in those five lines, and the only number in the image is the single numeral nine in the fifth line. Do not draw any other text, letters, English words, numbers, temperatures, color codes, labels, logos or brand names anywhere in the image.
```

**代案(4行目が長く、文字が小さくなりすぎる・パネルに接する場合)**: タイトルを6行にした版。上のコードブロックと、タイトルの改行と「いちばん長い行」の指定だけがちがう。
いちばん長い行は2行目「なぜ寒さで甘くなるの?」(11字)。依頼の5行の代案「「寒締め」の/ほうれん草は、糖が夏の約9倍」は5行目が14字になり、基本案より横に長くなるので採らない(冒頭「📎マーカーから変えた点」参照)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right thirty-eight percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline, like a window looking out at a quiet winter field. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, along its bottom, draw one flat strip of soil in the shadow tone (#bf673c) with a straight top edge, about one fifth of the panel's height tall, staying inside the panel's rounded outline. Growing from the middle of this soil strip, draw exactly one whole spinach plant seen from the side, centered horizontally in the panel, about three fifths of the panel's height tall and about two thirds of the panel's width wide. It is one rosette of about nine leaves that all grow from one point at the soil and spread upward and outward like a fountain. Each leaf is a flat deep teal (#3a6960) leaf blade, a long oval with a slightly pointed tip, with one light teal center vein, on its own thin light teal leaf stalk. The leaves are healthy, fresh and upright: they are not wilted, frozen, curled, frosted or damaged. The roots stay hidden in the soil; do not draw roots. Above and around the plant, draw about six small, simple cream snowflakes with a thin dark brown outline, gently falling, spread out, not touching the plant, the soil, the panel's outline or each other. Do not draw snow piles, icicles, frost, a greenhouse, other plants, the Sun, clouds, people, labels or anything else in the panel.

On the left side of the image, occupying roughly the left sixty percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
冬の野菜は、
なぜ寒さで甘くなるの?
わざとハウスを開ける
「寒締め」の
ほうれん草は、
糖が夏の約9倍
The full title is 「冬の野菜は、なぜ寒さで甘くなるの? わざとハウスを開ける「寒締め」のほうれん草は、糖が夏の約9倍」 and every character must match it exactly, with no characters added, removed or changed. The fourth line contains one pair of Japanese corner brackets 「」 around 寒締め, and both brackets must be drawn. The kanji 締 and 糖 have many strokes; draw them carefully and correctly. The sixth line contains exactly one Arabic numeral, the nine in 約9倍; it must clearly be the numeral nine, not six, eight or zero, and not a kanji, and it may be drawn either narrow or full width. The question mark at the end of the second line may also be drawn either narrow or full width. Choose a font size so that the longest line, the second line with eleven characters including the question mark, fits within the left area without touching the panel, and so that all six lines fit between the top and bottom margins; all six lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the plant, the soil and the snowflakes must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as green, yellow-green, white, light blue, sky blue, blue, gray, black, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Spinach leaves are always flat deep teal with light teal veins, on light teal leaf stalks, never green. Liquid water is always flat light teal. Ice is always drawn as cream chunks with a dark brown outline and one short light teal highlight line, never white or light blue. Sugar is always drawn as small flat terracotta orange dots. Soil is always flat shadow tone. Cold outside air is always shown by deep teal arrows with a dark brown outline. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline, never white or blue. Never give the spinach, a leaf, a cell, the ice, a snowflake, the greenhouse or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, farmers, children, hands, faces or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no blizzards, no storms, no icicles, no wilted, broken or damaged-looking plants, no cracks and no warning signs. Do not draw thermometers, clocks, calendars, heaters, fire, the Sun, clouds, tractors, tools, buildings other than a greenhouse that this prompt asks for, other vegetables such as cabbages, radishes, Chinese cabbages or potatoes, sugar cubes, sugar bags, spoons, cooked food, price tags, shop shelves, product labels, logos, maps, flags, magnifying glasses, or anything else that this prompt does not ask for. In this image, the only plant is the one spinach plant in the panel, the only snowflakes are the small ones in the panel, and there is no greenhouse, no ice, no sugar dots, no cells, no arrows and no labels.

The only text allowed in the image is the Japanese title above, written in those six lines, and the only number in the image is the single numeral nine in the sixth line. Do not draw any other text, letters, English words, numbers, temperatures, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(冬の野菜は、/なぜ寒さで甘くなるの?/わざとハウスを開ける/「寒締め」のほうれん草は、/糖が夏の約9倍)〈代案なら6行〉で、文字が窮屈になっていないか。
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。特に「締」(糸へん+帝)が「綿」「諦」「緒」に、「糖」が「搪」「唐」「精」に、「菜」「寒」「甘」「約」「倍」の字形崩れ、
  「なぜ」「わざと」「ハウス」の濁点の欠落・「ハ」が「パ」になっていないか、「ほうれん草」の「ほ」が「は」になっていないか、かぎかっこ「」の欠落・片方だけ、に注意。
  **数字は「9」が1つだけ**で、「6」「8」「0」や漢数字「九」に化けていないか、ほかの数字(温度・グラム等)が描き足されていないか。
  「?」「9」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。株・土・雪がパネルからはみ出していないか。
- **配色(最重要)**: ほうれん草がディープティール(緑・黄緑になっていないか)、雪がクリーム(白・水色になっていないか)、パネルが淡ティール(空色・青になっていないか)、土が陰影色か。
  下記チェックリストの色チェックのコマンドでも確かめる。
- ほうれん草が1株で、元気にまっすぐ立っているか(しおれ・霜・凍った表現が無いか)。キャベツ・白菜・レタスのような丸い結球になっていないか。顔が描かれていないか。
- ハウス・氷・矢印・料理・人物・手・動物・温度計が描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- 配色がパレットから外れていて再生成でも直らない場合は、まず色ずれを PIL で置き換える
  (緑系の画素をディープティールに、白・水色系の画素をクリームに寄せる。線が消えないよう、ダークブラウンに近い画素は変えない)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行〈または6行〉を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉。「締」「糖」「菜」「寒」「甘」のグリフがあることも確認済み)。

---

## 2. 解説イラスト1: 細胞のすきまが凍ると、細胞から水が引き出される(糖が少ない細胞/多い細胞)(`illustrations/fuyu-yasai-amai-01.png`)

本文該当箇所: 102行目の📎(「凍ると、細胞から水が引き出される」節の末尾、「このとき、細胞膜がいたみやすくなります。研究者は、凍ったときの傷みの中心は、この膜のいたみだと考えています。」〈整形前の文言。今の本文の2文目は「研究者は、凍ったときに細胞がいたむおもな原因は、この膜がいたむことだと考えています。」〉の直後)。マーカーの文言:
「細胞のすきまに氷ができ、細胞の中の水が外へ引き出されて細胞がしぼむ図。糖の少ない細胞と、糖の多い細胞〈水がぬけにくい〉をならべてくらべる」

本文との対応:
- 植物の体は「細胞」という小さなつぶが集まってできていて、細胞は「細胞膜」といううすい膜につつまれている。うすい膜のふくろに水などがつまった、小さな水風船のようなもの(本文90〜92行目)。
- 自然の中でゆっくり冷えていくと、植物はふつう、細胞の外の水から凍りはじめる。細胞と細胞のすきまにある水(本文94行目)。
- すきまに氷ができると、細胞の中の水が、膜を通って外へ引き出されていく(本文96行目)。水を引き出された細胞は、しぼんで小さくなる(本文98行目)。
- 糖などが細胞の中にふえると、凍ったときに水が外へぬけにくくなる(本文110行目)。糖は、凍ったときの水不足から細胞膜を守る要因の一つ(本文114行目)。
- 糖がとけた水の凍る温度が下がるしくみはあるが、野菜の細胞の中の糖で何℃下がるかは確認できなかった。研究者は、細胞から水がぬけるのをへらし細胞膜を守る働きにも目を向けている(本文122〜128行目)。
  → **図は「凍らない」ではなく、「凍っても水がぬけにくい」を描く。**
- 本文100行目の膜のいたみ、130行目の遺伝子、132〜134行目の細胞壁は描かない(冒頭「📎マーカーから変えた点」)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **氷の場所(最重要)**: 氷は**細胞と細胞のすきま(細胞の外)にだけ**ある。細胞の中に氷・氷の結晶・とげを描かない。氷が細胞をつき破る・細胞が破れる・裂ける絵にしない。
- **水の矢印の向き(最重要)**: ディープティールの矢印は**細胞の中から始まり、細胞の輪郭を横切って、すきまの氷へ向かう**。細胞の中へ向かう矢印は1本も無い。
- **糖が多い細胞も凍る(最重要)**: 下段の右のコマ(糖が多い細胞・すきまに氷ができると)にも、すきまの氷をはっきり描く。「凍らない」「凍りにくい」の文字は入れない。
- **しぼみ方の大小(最重要)**: 上段(糖が少ない)の細胞は大きくしぼむ(幅・高さとも、もとの五分の三ほど)。下段(糖が多い)の細胞は少しだけしぼむ(もとの六分の五ほど)。
  上段の右のコマの水の矢印は細胞1つに2本、下段は細胞1つに1本(水が外へぬけにくい)。
- **糖の点の数**: 上段は細胞1つに3つ、下段は細胞1つに12ほど。凍る前と後で点の数を変えない(しぼんだ細胞では点どうしが近くなる)。点の大きさは上下で同じ。
- 凍る前のコマの、すきまの水のつぶは淡ティールの小さな丸(右のコマでは氷になっているので、水のつぶは描かない)。
- 右のコマの点線(「もとの大きさ」)は、左のコマの細胞と同じ大きさ・同じ位置。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, greatly magnified, what happens to the tiny cells inside a leaf when the leaf slowly freezes, comparing cells with little sugar and cells with a lot of sugar. It is not a technical chart: there are no axes, no grids, no scales, no tick marks, no step numbers and no numbers anywhere.

At the very top of the image, centered, write 「細胞のすきまが凍ると」 in bold dark brown.

Below the title, the image has a narrow left column for row labels, about one sixth of the image width, and to its right a middle column and a right column of the same width. Just below the title, above the frames of the middle column and centered on that column, write 「凍る前」 in bold; at the same height, above the frames of the right column and centered on that column, write 「すきまに氷ができると」 in bold.

There are two rows of frames, an upper row and a lower row, with a clear gap between them. In each row, draw two frames of exactly the same size, one in the middle column and one in the right column, each a rounded rectangle about one and a half times as wide as it is tall, with a cream fill and a dark brown outline. Between the two frames of each row, draw one thick dark brown arrow pointing right. In the left column, at the height of the middle of the upper row, write 「糖が少ない」 in bold on one line and 「細胞」 in bold on the next line. In the left column, at the height of the middle of the lower row, write 「糖が多い」 in bold on one line and 「細胞」 in bold on the next line.

Every cell in this picture is drawn like a soft water balloon: one rounded rectangle with softly rounded corners, filled with flat light teal (#92b5ab) water and outlined with one thick dark brown line, which is the thin skin of the cell. Each cell has only this one outline: there is no second box, wall or frame around any cell, and there is no nucleus or any other part inside a cell except the terracotta orange sugar dots described below. Sugar dots are small flat terracotta orange (#e08454) dots, all the same size in the whole image, spread out inside the cells and never touching a cell's outline.

In the middle frame of the upper row, draw two cells of the same size side by side, a left cell and a right cell, each about two fifths of the frame's width wide and about two thirds of the frame's height tall, centered vertically in the frame. Between them is a narrow vertical gap of cream, about one tenth of the frame's width wide, which is the gap between the cells. Inside each cell, draw exactly three sugar dots. In the gap, draw three tiny light teal round water drops with a dark brown outline, one above the other, not touching the cells. Inside the top part of this frame, just above the gap, write the small label 「すきまの水」 with one short thin dark brown leader line that ends on the top water drop. Inside the bottom part of this frame, below the left cell, write the small label 「糖」 with one thin dark brown leader line that ends on one sugar dot of the left cell.

In the right frame of the upper row, draw the same two cells after the gap has frozen. First, draw two thin dashed dark brown outlines exactly where the two cells were in the middle frame, with the same size and the same position, showing their former size; the dashed outlines have no fill. Each cell has now shrunk a lot: it is only about three fifths as wide and three fifths as tall as before, still filled with light teal and with a thick dark brown outline that is slightly wavy, and it sits at the center of its own dashed outline. Each shrunken cell still contains exactly three sugar dots, now closer together. The gap between the two shrunken cells is now much wider, and it is filled with ice: about six cream ice chunks with a dark brown outline and one short light teal highlight line each, stacked in the gap between the two cells, outside both cells; the ice chunks may overlap the dashed outlines but never touch or enter a light teal cell. There are no water drops in this frame. From inside each shrunken cell, draw exactly two short deep teal (#3a6960) arrows that start inside the cell, cross the cell's outline and point toward the ice in the gap: the two arrows of the left cell point right, and the two arrows of the right cell point left. Inside the top part of this frame, above the ice, write the small label 「氷」 with one short thin dark brown leader line that ends on the top ice chunk. Inside the bottom part of this frame, at the left, write the small label 「水が外へ」 with one thin dark brown leader line that ends on the lower arrow of the left cell. Inside the bottom part of this frame, at the right, write the small label 「もとの大きさ」 with one thin dark brown leader line that ends on the dashed outline of the right cell. Below this frame, centered on it, write 「水が引き出されて、しぼむ」 in bold.

In the middle frame of the lower row, draw two cells exactly like the two cells in the middle frame of the upper row, with the same size, the same position and the same narrow cream gap with three tiny light teal water drops, except that each cell contains about twelve sugar dots instead of three. There are no labels in this frame.

In the right frame of the lower row, draw these cells after the gap has frozen, in the same way as the right frame of the upper row, with two thin dashed dark brown outlines showing their former size and position, but each cell has shrunk only a little: it is about five sixths as wide and five sixths as tall as before, so it is clearly bigger than the shrunken cells in the upper row. Each cell still contains about twelve sugar dots. The gap between the two cells is a little wider than before freezing but clearly narrower than in the upper row, and it is also filled with ice: about four cream ice chunks with a dark brown outline and one short light teal highlight line each, outside both cells. This frame must clearly show ice in the gap. There are no water drops in this frame. From inside each cell, draw exactly one short deep teal arrow that starts inside the cell, crosses the cell's outline and points toward the ice in the gap: the arrow of the left cell points right, and the arrow of the right cell points left. There are no labels inside this frame. Below this frame, centered on it, write 「水が外へぬけにくい」 in bold.

At the bottom of the image, centered across the whole image, write 「しぼみ方や糖の点の数は、正確な比ではありません」 in small dark brown text.

The ice is only in the gaps between the cells, outside the cells. There is no ice, no ice crystal and no sharp ice spike inside any cell, no ice piercing or cutting a cell, and no cell is burst, torn, cracked or broken: the cells only shrink. Every deep teal arrow points out of a cell toward the ice; no arrow points into a cell.

Keep a clear empty margin above the title, below the bottom text and at the left and right edges, about one twentieth of the image height, so that no text, frame, cell or arrow touches or is cut off by the edges. Labels must not overlap the cells, the dots, the drops, the ice or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as green, yellow-green, white, light blue, sky blue, blue, gray, black, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Spinach leaves are always flat deep teal with light teal veins, on light teal leaf stalks, never green. Liquid water is always flat light teal. Ice is always drawn as cream chunks with a dark brown outline and one short light teal highlight line, never white or light blue. Sugar is always drawn as small flat terracotta orange dots. Soil is always flat shadow tone. Cold outside air is always shown by deep teal arrows with a dark brown outline. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline, never white or blue. Never give the spinach, a leaf, a cell, the ice, a snowflake, the greenhouse or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, farmers, children, hands, faces or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no blizzards, no storms, no icicles, no wilted, broken or damaged-looking plants, no cracks and no warning signs. Do not draw thermometers, clocks, calendars, heaters, fire, the Sun, clouds, tractors, tools, buildings other than a greenhouse that this prompt asks for, other vegetables such as cabbages, radishes, Chinese cabbages or potatoes, sugar cubes, sugar bags, spoons, cooked food, price tags, shop shelves, product labels, logos, maps, flags, magnifying glasses, or anything else that this prompt does not ask for. In this image, there are no plants, no leaves, no greenhouse, no soil, no snowflakes and no cold-air arrows; the only things drawn are the four frames, the cells, the sugar dots, the water drops, the ice chunks, the deep teal water arrows, the dashed outlines, the arrows between the frames and the text.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「細胞のすきまが凍ると」「凍る前」「すきまに氷ができると」「糖が少ない」「糖が多い」「すきまの水」「糖」「氷」「水が外へ」「もとの大きさ」「水が引き出されて、しぼむ」「水が外へぬけにくい」「しぼみ方や糖の点の数は、正確な比ではありません」, and 「細胞」, written exactly twice, once below 糖が少ない and once below 糖が多い. Do not draw any numbers, temperatures, step numbers, circled numbers, units, other text, letters, English words, the words 凍らない or 凍りにくい, chemical names, symbols used as text or color codes anywhere in the image. The arrows, the dashed outlines and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **氷の場所(最重要)**: 右の2コマで、氷のかたまりが**細胞と細胞のすきま(細胞の外)だけ**にあるか。淡ティールの細胞の中に氷・結晶・とげが無いか。
  氷が細胞をつき破っている・細胞が破れている・裂けている絵になっていたら不採用(本文94〜96行目と矛盾する)。
- **水の矢印の向き(最重要)**: ディープティールの矢印が**細胞の中から始まり、輪郭を横切って、すきまの氷へ向かっている**か(左の細胞=右向き、右の細胞=左向き)。
  細胞の中へ向かう矢印・すきまから細胞へ入る矢印が1本でもあれば不採用。矢印の本数が上段の右のコマで4本(細胞1つに2本)、下段の右のコマで2本(細胞1つに1本)か。
- **糖が多い細胞も凍っているか(最重要)**: 下段の右のコマのすきまに氷がはっきりあるか。氷が無い・「凍らない」「凍りにくい」の文字がある、になっていたら不採用
  (本文124行目「確認できませんでした」・128行目の整理と食い違い、「糖があれば凍らない」と誤読される)。
- **しぼみ方の大小(最重要)**: 上段の右のコマの細胞が、下段の右のコマの細胞より**はっきり小さい**か。下記チェックリストの測定コマンドで細胞の幅を測り、
  「右のコマの幅 ÷ 左のコマの幅」が上段でおよそ0.6、下段でおよそ0.83(上段が下段より0.1以上小さいこと)を目安にする。逆になっていたら不採用。
- **段のラベルと糖の点の数の対応(最重要)**: 「糖が少ない/細胞」の段の細胞に点が3つずつ、「糖が多い/細胞」の段に12ほどずつか。上下の取り違えが無いか。
  凍る前と後で点の数が大きく変わっていないか(数え直して、上段は3つのまま)。
- 右の2コマに、もとの大きさの点線が細胞のまわりにあるか。点線が凍る前の細胞と同じくらいの大きさか。「もとの大きさ」の線が点線を指しているか。
- ラベルの対応: 「すきまの水」→すきまの水のつぶ、「糖」→テラコッタの点、「氷」→すきまの氷、「水が外へ」→ディープティールの矢印、「もとの大きさ」→点線。
  上段の右のコマの下に「水が引き出されて、しぼむ」、下段の右のコマの下に「水が外へぬけにくい」があるか。列の見出し「凍る前」「すきまに氷ができると」が正しい列の上にあるか。
- 細胞のまわりに二重の枠(細胞壁のような箱)・核・葉緑体などが描き足されていないか(描き足されていても仕組みの誤りではないが、本文に無いので再生成か PIL で消す)。
- 文字(細胞/凍る前/すきまに氷ができると/糖が少ない/糖が多い/すきまの水/糖/氷/水が外へ/もとの大きさ/水が引き出されて、しぼむ/水が外へぬけにくい/注記)が崩れていないか
  (「細胞」の「胞」が「抱」「泡」に、「凍」が「陳」「東」に、「糖」が「唐」に、「氷」が「水」「永」に、「引」の字形、「ぼ」「ぬ」「ぎ」の濁点・字形に注意)、端で切れていないか。
  数字・英字・色コード・「凍らない」の文字が紛れ込んでいないか。注記「しぼみ方や糖の点の数は、正確な比ではありません」があるか。
- 配色: 細胞の中身が淡ティール、氷がクリーム(白・水色になっていないか)、糖がテラコッタ、水の矢印がディープティールか。
- 葉・ほうれん草・雪・温度計・人物・顔(細胞に目や口)が描かれていないか。
- **氷の場所・矢印の向き・下段の氷・しぼみ方の大小のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (コマ=角丸の四角、細胞=角丸の四角〈淡ティール+太い線〉、点線=短い線の並び、糖=小さな円、水のつぶ=円、氷=多角形+ハイライトの短い線、矢印=線と三角形で、座標計算で正確に描ける。
  上段の右のコマの細胞を凍る前の0.6倍、下段を0.83倍にする。文字は IPAゴシックで描く。IPAGothic に「細」「胞」「凍」「糖」「氷」「引」のグリフがあることは確認済み)。
  文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 3. 解説イラスト2: 寒締めハウスの断面図(`illustrations/fuyu-yasai-amai-02.png`)

本文該当箇所: 150行目の📎(「農家がわざと寒さに当てる「寒締め」」節の、「寒さに当てる期間の目安は、地域や時期でちがいます。東北農業研究センターの資料では、2週間ほどハウスを開けておく必要があるとしています。」の直後)。マーカーの文言:
「寒締めハウスの断面図。入口と横のビニールを開けて冷たい外の空気が入り、土が冷えて、根が水を吸いにくくなる様子」

本文との対応:
- 寒締めは、秋にたねをまいてハウスで育てた野菜に使う方法。冬に収穫のころをむかえたら、ハウスをしばらく開けて寒さに当て、品質を上げる(本文142行目)。
- 岩手県のやり方: ほうれん草が収穫できる大きさまで育ったら、ハウスの入口や、横のビニールを開ける(本文144行目)。→ 株は**収穫できる大きさ**で描く(芽ではない)。
- 根の温度がカギ。根を冷やすと根が吸う水の量がへった。土の温度を低くたもつと、根が水を吸いにくくなる(本文78〜82行目)。
- ハウスは、ふつうは野菜をあたためるためのもの。それを、わざと開けて寒くする(本文152行目)。
- 本文146〜148行目・158行目の温度・日数(5℃以下・1週間ほど・2週間ほど・5日間)、156行目の低温障害、72〜76行目の糖度・みそしるのたとえは描かない(マーカーの範囲外)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **ハウスが開いている(最重要)**: 断面の左右とも、横のビニールが**肩の高さで丸いロールに巻き上げられ**、ロールの下から地面までは**骨組みのパイプだけでビニールが無い**。
  屋根(ロールより上)はビニールでおおわれたまま。ハウス全体がビニールで閉じた絵にしない。
- **冷たい空気の向き(最重要)**: ディープティールの矢印は、左右とも**ハウスの外から、開いた横を通って中へ入り**、ほうれん草の上を低く通って、**ハウスの中の地面で止まる**。
  外へ出ていく矢印・上へ向かう矢印・屋根のビニールを通り抜ける矢印は描かない。
- **根が水を吸う矢印にしない(最重要)**: **土の中には矢印を1本も描かない。**根や茎を上る矢印、水のつぶから根へ向かう線も描かない。水のつぶは根にふれさせない。
- **入口(最重要)**: 右上の小さな枠に、ハウスを端から見た絵。入口の扉が横に寄せられて開いていて、ディープティールの矢印が1本、入口へ入っていく。その下に「入口も開ける」。
- ほうれん草は5株、同じ大きさで、元気に立っている(しおれ・霜・凍った表現にしない)。雪はハウスの外の左上だけ、ハウスの中・株の上には描かない。
- 温度計・数字・暖房機・人物は描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children showing a plastic greenhouse for spinach in winter, cut straight across so that we can see inside it and down into the soil, with its sides opened on purpose to let the cold outside air in. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「わざとハウスを開けて、寒さに当てる」 in bold dark brown.

The ground surface is one straight horizontal dark brown line across the full width of the image, at about three fifths of the image height from the top. Everything below this line, down to the bottom edge of the image, is soil: one flat band in the shadow tone (#bf673c) that spans the full width of the image.

Standing on the ground, centered horizontally, draw one plastic greenhouse seen exactly from its end and cut straight across. Its frame is one big half-circle arch, about three fifths of the image width wide and about two fifths of the image height tall, drawn as a thick dark brown pipe line whose two feet stand on the ground line. The upper part of the arch is covered with plastic film, drawn as a thick flat light teal (#92b5ab) band along the arch with dark brown edges. On both the left side and the right side, the film has been rolled up: at about one third of the arch's height above the ground, the light teal band ends in one round light teal roll, a circle with a dark brown outline, a little thicker than the band. Below each roll, down to the ground, there is no film at all, only the thin dark brown frame pipe, so both sides of the greenhouse are clearly open. The roof above the rolls stays covered. The inside of the greenhouse is plain cream, the same as the outside air.

Inside the greenhouse, standing on the ground line, draw one row of exactly five spinach plants, evenly spaced, all the same size, each about one quarter of the arch's height tall, seen from the side. Each plant is one rosette of about seven flat deep teal (#3a6960) leaves with light teal center veins, each leaf a long oval with a slightly pointed tip on its own light teal leaf stalk, all growing from one point at the ground and spreading upward and outward. The plants are full grown, healthy and upright: not wilted, frozen, frosted or damaged. Inside the greenhouse, above the middle plant and below the roof, write the small label 「ほうれん草」 with one short thin dark brown leader line that ends on the middle plant.

Below each plant, in the soil, draw a few thin dark brown roots going down from the base of the plant, about as long as the plant is tall. In the soil around the roots, draw about ten small light teal round water drops with a dark brown outline, scattered under the greenhouse. The water drops do not touch the roots. There are no arrows anywhere in the soil: nothing connects a water drop to a root, and nothing goes up the roots or the stems.

Show the cold outside air with thick, gently curved deep teal arrows with a dark brown outline. On the left side, two arrows start outside the greenhouse near the left edge of the image, at about the height of the open side, go in through the open side below the left roll, pass low over the spinach, and bend down so that each arrowhead ends touching the ground line inside the greenhouse, in a space between two plants. On the right side, two arrows do the same from near the right edge of the image, through the open side below the right roll. All four arrows point into the greenhouse and down to the ground; none points outward or upward, none goes through the plastic film of the roof, and none goes below the ground line into the soil.

To the left of the greenhouse, above the two left arrows, write 「冷たい外の空気」 in bold, near the tails of the arrows. Above that, also to the left of the greenhouse, write 「横のビニールを開ける」 in bold, with one thin dark brown leader line that ends on the left roll. In the upper left corner of the image, below the title and above these texts, outside the greenhouse, draw two or three small cream snowflakes with a thin dark brown outline; there are no snowflakes inside the greenhouse or on the plants.

In the upper right part of the image, below the title, above the right end of the greenhouse and not touching it, draw one small rounded rectangle frame with a cream fill and a dark brown outline, about one fifth of the image width wide and a little less tall. Inside this small frame, draw the same greenhouse seen from outside, from its front end: a small half-circle arch shape filled with flat light teal film and outlined in dark brown, standing on a short dark brown ground line. In the middle of this front end is the entrance: one tall rectangular doorway standing on the ground line, about one third of the arch's width wide and about two thirds of the arch's height tall. The doorway is open, so its inside is cream. The door itself, a light teal rectangle of the same size with a dark brown outline, has been slid to the right beside the doorway. One small deep teal arrow with a dark brown outline comes from the lower left, outside the greenhouse, and points into the open doorway. Just below the small frame, centered on it, write 「入口も開ける」 in bold.

In the soil, write three labels, each in dark brown on its own small cream rounded-rectangle label box with a dark brown outline, so that they are easy to read on the soil. Below the place where the left arrows touch the ground, write 「土が冷える」. Below the right part of the greenhouse, write 「土の中の水」 with one thin dark brown leader line that ends on one water drop. Near the bottom of the image, centered, write 「根が水を吸いにくくなる」 with one thin dark brown leader line that goes up and ends on one root of the middle plant. The label boxes do not cover the roots, the water drops or the ground line.

Keep a clear empty margin above the title, below the bottom label and at the left and right edges, about one twentieth of the image height, so that no text, label box, frame or arrowhead touches or is cut off by the edges. Labels must not overlap the plants, the roots, the drops, the rolls or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as green, yellow-green, white, light blue, sky blue, blue, gray, black, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Spinach leaves are always flat deep teal with light teal veins, on light teal leaf stalks, never green. Liquid water is always flat light teal. Ice is always drawn as cream chunks with a dark brown outline and one short light teal highlight line, never white or light blue. Sugar is always drawn as small flat terracotta orange dots. Soil is always flat shadow tone. Cold outside air is always shown by deep teal arrows with a dark brown outline. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline, never white or blue. Never give the spinach, a leaf, a cell, the ice, a snowflake, the greenhouse or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, farmers, children, hands, faces or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no blizzards, no storms, no icicles, no wilted, broken or damaged-looking plants, no cracks and no warning signs. Do not draw thermometers, clocks, calendars, heaters, fire, the Sun, clouds, tractors, tools, buildings other than a greenhouse that this prompt asks for, other vegetables such as cabbages, radishes, Chinese cabbages or potatoes, sugar cubes, sugar bags, spoons, cooked food, price tags, shop shelves, product labels, logos, maps, flags, magnifying glasses, or anything else that this prompt does not ask for. In this image, the only greenhouse is the one cut greenhouse and its small front view in the small frame, the only plants are the five spinach plants, there is no ice, there are no sugar dots and no cells, there is no snow on the ground, and there are no heaters, lamps, fans, water pipes, sprinklers, watering cans or people.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「わざとハウスを開けて、寒さに当てる」「ほうれん草」「冷たい外の空気」「横のビニールを開ける」「入口も開ける」「土が冷える」「土の中の水」「根が水を吸いにくくなる」. Do not draw any numbers, temperatures, degree signs, days, weeks, step numbers, units, other text, letters, English words, place names, symbols used as text or color codes anywhere in the image. The arrows, the rolls, the label boxes and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **ハウスが開いているか(最重要)**: 断面の左右とも、横のビニールが**丸いロールに巻き上げられ**、ロールの下から地面までが**パイプだけ(ビニールが無い)**か。
  ハウスがすべてビニールで閉じている・片側しか開いていない・屋根まで無くなっている、は不採用(本文144行目「横のビニールを開けます」、152行目「わざと開けて寒くする」)。
- **冷たい空気の矢印(最重要)**: ディープティールの矢印が左右から**外→開いた横→中**へ入り、矢じりが**ハウスの中の地面**で止まっているか。
  外へ出る矢印・上向きの矢印・屋根のビニールを通り抜ける矢印・土の中まで入りこむ矢印が無いか。矢印がテラコッタ(暖かい色)になっていないか。
- **根が水を吸う矢印になっていないか(最重要)**: 土の中に矢印が**1本も無い**か。水のつぶから根へ向かう矢印・線、根や茎を上る矢印が無いか。
  水のつぶが根にくっついて「吸いこまれている」ように見えないか。1つでもあれば、その部分を PIL で消す(土の色 `#bf673c` で塗りつぶす)か再生成する。
- **入口(最重要)**: 右上の小さな枠に、ハウスを端から見た絵があり、**入口が開いている**(扉が横に寄せられ、入口の中がクリーム)か。ディープティールの矢印が入口へ入っていくか。
  扉が閉まっている・入口が無い場合は再生成か PIL(入口の長方形をクリームで塗り、横に淡ティールの扉の長方形を描き足す)。「入口も開ける」が枠の下にあるか。
- ラベルの対応: 「冷たい外の空気」→左の矢印の根元近く、「横のビニールを開ける」→左のロールを指す線、「ほうれん草」→真ん中の株、「土が冷える」→矢印が地面に当たるあたりの下、
  「土の中の水」→水のつぶ、「根が水を吸いにくくなる」→真ん中の株の根。土の中の3つのラベルがクリームの札の上にあって読めるか。
- ほうれん草が5株、同じ大きさで、元気に立っているか(しおれ・霜・凍った表現・顔が無いか)。収穫できる大きさに見えるか(芽・双葉になっていないか)。
- 雪がハウスの外の左上だけか(ハウスの中・株の上・地面に雪が無いか)。
- **数字が無いか(最重要)**: 温度(「5℃」「8℃」「0℃」等)・度の記号・日数・週・温度計・時計・カレンダーが描かれていないか。
- 文字(わざとハウスを開けて、寒さに当てる/ほうれん草/冷たい外の空気/横のビニールを開ける/入口も開ける/土が冷える/土の中の水/根が水を吸いにくくなる)が崩れていないか
  (「ビニール」の「ビ」の濁点・長音「ー」、「ハウス」の「ハ」が「パ」に、「わざと」の濁点、「寒」「冷」「吸」「根」「入口」の字形、「入」が「人」「八」に化けていないかに注意)、端で切れていないか。
  英字・色コード・地名・「寒締め」以外の専門語(「糖度」「地温」等)が紛れ込んでいないか。
- 人物・農家の人・手・暖房機・照明・水まき道具が描かれていないか。緑・白・水色・青が使われていないか(ビニールが白・水色になりやすい)。
- **ハウスの開き方・冷たい空気の矢印・土の中の矢印・入口のどれかが再生成でも直らない場合は、該当部分を PIL で直す**
  (閉じた横のビニールはクリームで塗りつぶしてダークブラウンのパイプ線とロール〈淡ティールの円+線〉を描く、余計な矢印は背景色・土の色で塗りつぶす、
  冷たい空気の矢印は太い線と三角形で描き直す、入口は長方形の塗り分けで描く。文字は IPAゴシックで描く)。
  ほうれん草の株は PIL では描きにくいので、株が崩れている場合(しおれ・顔・緑色)は再生成を優先する。緑色だけの崩れは、緑系の画素をディープティールに置き換える。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1・2は1200×900px(4:3)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/fuyu-yasai-amai.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/fuyu-yasai-amai-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/fuyu-yasai-amai-02.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になることがある。その場合は `/usr/bin/python3` で実行する。2026-12-18 にも同じエラーを確認済み)
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと細胞の大きさの比・ハウスの半円がゆがむため)
- [ ] **色チェック(3枚とも)**: パレット外の緑・青(水色・空色)・白・赤・ピンク・黄色の画素の割合を測る。どれかが **1% を超えたら**、その色の部分を目視で確認し、パレットの色に置き換えるか再生成する
  (既存の採用済み画像〈雲・氷と塩・温泉のカバー、氷と塩のイラスト1・2、雲のイラスト2〉で試すと、緑は最大0.14%、白は最大0.37%、赤・ピンク・黄・青は0%だった。
  パレットの6色はどの判定にもかからないこと、緑・ほうれん草色・水色・空色・白・赤の見本色はそれぞれ検出されることを確認済み)
  ```bash
  for f in covers/fuyu-yasai-amai.png illustrations/fuyu-yasai-amai-01.png illustrations/fuyu-yasai-amai-02.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] **イラスト1の細胞の幅の測定**: 上段・下段それぞれ、細胞の真ん中を通る高さ(ラベルや点線にかからない高さ)の y 座標を目視で決め、横一列で「細胞の中(淡ティール+テラコッタの点)」の区間の幅を出す。
  各段で、左のコマの細胞2つ・右のコマの細胞2つの幅が順に並ぶので、「右のコマの幅 ÷ 左のコマの幅」を計算する(上段およそ0.6、下段およそ0.83。上段が下段より0.1以上小さければ合格)。
  下のコマンドの `Y1=` `Y2=` に、上段・下段の y 座標を入れて実行する(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。字下げがあると Python がエラーになる)。
  合成した図で動作確認済み。出力の例: `y=285: 細胞 295-455(161px) / 細胞 485-645(161px) / 細胞 805-897(93px) / 細胞 1045-1137(93px)`(→ 93÷161=0.58)
  水の矢印(ディープティール)が細胞の中にあると区間が途切れるので、矢印にかからない高さを選ぶか、途切れた区間を足し合わせる。

```bash
Y1=285; Y2=590
/usr/bin/python3 - illustrations/fuyu-yasai-amai-01.png $Y1 $Y2 <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size
P={'クリーム':(0xfb,0xf3,0xe4),'ティール':(0x3a,0x69,0x60),'線':(0x48,0x36,0x28),'淡ティール':(0x92,0xb5,0xab),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c)}
def nm(c):
    n=min(P,key=lambda k:sum((a-b)**2 for a,b in zip(c,P[k])))
    return '細胞' if n in ('淡ティール','テラコッタ') else n
for y in map(int,sys.argv[2:]):
    segs=[];prev=None
    for x in range(W):
        n=nm(im.getpixel((x,y)))
        if n!=prev:segs.append([n,x,x]);prev=n
        else:segs[-1][2]=x
    print('y=%d:'%y,' / '.join('%s %d-%d(%dpx)'%(n,a,b,b-a+1) for n,a,b in segs if b-a+1>=4 and n=='細胞'))
EOF
```
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認(「締」「糖」「細胞」「凍」「氷」「吸」「根」の字形、「ビニール」「ハウス」「わざと」「ぼ」の濁点・半濁点、長音、
  かぎかっこの欠落)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「冬の野菜は、なぜ寒さで甘くなるの? わざとハウスを開ける「寒締め」のほうれん草は、糖が夏の約9倍」・48字〈空白除き47字〉。かぎかっこ1組。数字は「9」だけ)
- [ ] カバーのタイトルが指定の5行(代案なら6行)で、上端・左端・右のパネルに接していないか、株・土・雪がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「spinach」「greenhouse」「ice」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **イラスト1: 氷がすきま(細胞の外)だけにあり、細胞の中に氷・とげが無いか。細胞が破れていないか(最重要)**
- [ ] **イラスト1: 水の矢印がすべて細胞の中→外(氷)の向きか。下段の右のコマにも氷があるか。上段の細胞が下段よりはっきり大きくしぼんでいるか(最重要)**
- [ ] イラスト1: 糖の点が上段3つずつ・下段12ほどずつで、凍る前と後で変わっていないか。注記「しぼみ方や糖の点の数は、正確な比ではありません」があるか
- [ ] **イラスト2: 左右の横のビニールがロールに巻き上げられ、その下が開いているか。冷たい空気の矢印が外→中→地面か。土の中に矢印が1本も無いか(最重要)**
- [ ] **イラスト2: 右上の小さな枠で入口が開いていて、矢印が入口へ入っているか(最重要)**
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1は図全体、イラスト2はハウスの開き方・矢印・入口の部分、カバーはタイトルの焼き込みか色の置き換え。文字だけの崩れは IPAゴシックで書き直し)
- [ ] 全画像共通: 人物・手・顔(ほうれん草・細胞・氷・雪・ハウスの顔を含む)・動物・虫が描かれていないか
- [ ] 全画像共通: ほうれん草がディープティールで、しおれ・霜・凍って傷んだ表現が無いか。吹雪・つらら・ひび割れ・注意の看板など怖い表現が無いか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(葉が緑、氷・雪・ビニールが白・水色になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(100g・2.8g・0.3g・約4倍・5℃・8℃・1週間・2週間・5日間・2024年・温度計の目盛り・岩手県・宮城県・農研機構・東北農業研究センター・岩手大学・東京工業大学・
  ショ糖・デンプン・酵素・シロイヌナズナ・糖度・細胞膜・細胞壁・浸透圧・凍らない・キャベツ・大根・白菜・じゃがいも等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「約9倍」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/fuyu-yasai-amai.png` /
`illustrations/fuyu-yasai-amai-01.png`(細胞のすきまに氷ができ、細胞から水が引き出されてしぼむ図。糖が少ない細胞と糖が多い細胞を、凍る前/すきまに氷ができると、でくらべる)/
`illustrations/fuyu-yasai-amai-02.png`(寒締めハウスの断面図。横のビニールと入口を開け、冷たい外の空気が入り、土が冷えて、根が水を吸いにくくなる)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/fuyu-yasai-amai-01.png` … `articles/fuyu-yasai-amai.md` 102行目の📎(「凍ると、細胞から水が引き出される」節の末尾、「このとき、細胞膜がいたみやすくなります。研究者は、凍ったときの傷みの中心は、この膜のいたみだと考えています。」〈整形前の文言。今の本文の2文目は「研究者は、凍ったときに細胞がいたむおもな原因は、この膜がいたむことだと考えています。」〉の直後)
- `illustrations/fuyu-yasai-amai-02.png` … `articles/fuyu-yasai-amai.md` 150行目の📎(「農家がわざと寒さに当てる「寒締め」」節の、「寒さに当てる期間の目安は、地域や時期でちがいます。東北農業研究センターの資料では、2週間ほどハウスを開けておく必要があるとしています。」の直後)
