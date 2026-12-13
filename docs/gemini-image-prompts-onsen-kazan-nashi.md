# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-10)の `articles/onsen-kazan-nashi.md` の行番号。整形後は `articles/onsen-kazan-nashi.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順に注意**: 本文では **イラスト2(`-02`、深さと温度の目盛り図)が先**(64行目)、**イラスト1(`-01`、左右の断面図)が後**(96行目)に出てくる。ファイル名は `writer` の📎マーカーのとおりにしてあり、入れ替えていない。

**案件**: note ブランド「せんせいのふしぎノート」記事「近くに火山がないのに、温泉がわくのはなぜ?」(`articles/onsen-kazan-nashi.md`)用イラスト一式
**確定タイトル**: 「近くに火山がないのに、温泉がわくのはなぜ? 地面の下の「温度の坂道」、目安は100mで3℃ほど」(47字。コードで計数。「?」と直後のスペースは半角。「100m」の数字と m も半角。「℃」は1文字の記号 U+2103)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・雲・犬の肉球 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字・m・℃)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・本数・目盛りの数など)はすべて英単語で書き**、
  アラビア数字は描かせたいラベル(カバーのタイトル内の「100m」「3℃」、イラスト2の「10m」「17℃」「100m」「3℃」「1000m」「30℃」)と色コードの中にしか出てこないようにしている。
  ラテン文字は単位の「m」(小文字)だけを例外として許可している。**イラスト1には数字を1つも描かない**(📎マーカーの「具体的な深さの数字は書かない」に従う)。
- **この記事の図は「地面の下は深いほど温かい」と「地下水の通り道」が主役で、科学的な正確さが最重要。**生成AIが崩しやすい次の点を具体的に書き、
  確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は **PIL で作図し直す**方針を各確認ポイントに明記している
  (帯・管・矢印・温度計・目盛りは長方形・線・円の組み合わせなので、座標計算と IPAゴシックで正確に描けるため)。
  1. **温かさの向きを逆にしない。**地面の下は4本の帯に分け、上から**淡ティール → クリーム → テラコッタ → テラコッタの陰影色**(下ほど暖色が濃い)に固定した。
     3枚とも同じ順番。グラデーションはブランドの配色ルール(パレット外の中間色を作らない)に反するので、📎マーカー(64行目)の「グラデーション」は**段々の帯**で表す。
     帯の段々が、そのまま「温かさの段階」に見える。
  2. **イラスト2の目盛りは等間隔(深さに比例)にする。**本文の数値は 10m・100m・1000m で、これを等間隔に並べると(対数目盛りになって)
     「温度の坂道」がまっすぐの坂に見えなくなる。そこで100mごとに等間隔の目盛りを十本引き、ラベルは「100m」「1000m」だけにした。
     「10m」は地面のすぐ下(1本目の目盛りまでの十分の一)を指す引き出し線で示す。
     温度計4本は1本目・4本目・7本目・10本目の目盛りの高さに置き、液の長さを**同じ量ずつ**長くして、液の先が一直線に並ぶようにした(=一定の割合で温かくなる「坂道」)。
  3. **「100mでおよそ3℃」は目安であることを図の中で示す。**ラベルは本文48行目どおり「目安は、100m深くなるごとに、」から始め、
     下に本文56行目の「あくまで目安。場所によって大きくちがいます」を描き込む。1000mの数値も本文50行目どおり「計算」と付ける。
  4. **火山がない側にマグマを描かない。**イラスト1の右の断面とカバーには、火山・山・丘・マグマ・赤く光る塊を1つも描かない、と明記した。
  5. **地下水の矢印の向き**: 雨や雪どけ水がしみこむ矢印は**ディープティール・下向き**、温められて上がる水は**テラコッタ・上向き**(クリームの通り道の中を、地面のほうへ)に色と向きを固定した。
     「下向きのテラコッタの矢印」「上向きのティールの矢印」は描かせない。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - イラスト2の目盛り「500m」は**描かない**。本文に500mの数値が無いため(本文にない数値を描かない)。目盛り自体は等間隔に十本あるが、ラベルは「100m」「1000m」だけ。
  - マーカーの「100mごとにおよそ+3℃(目安)」「およそ+30℃」「1年中ほぼ同じ温度」「目安。場所によって大きくちがう」は、本文の言い回しに合わせ、
    それぞれ「目安は、100m深くなるごとに、/およそ3℃上がる」(48行目)、「1000mもぐると、/30℃ほど上がる計算」(50行目)、「1年中ほとんど変わらない」(52行目)、
    「あくまで目安。場所によって大きくちがいます」(56行目)にした。「+」記号は本文に無いので使わない。数値(100m・3℃・1000m・30℃)は本文と一字一句同じ。
  - マーカーの「100mごとにおよそ+3℃(目安)の**矢印**」は、**矢じりの無い点線**(温度計の液の先を結ぶ「温度の坂道」の線)にした。
    下向きの矢印にすると、「熱が下へ流れていく」と読めてしまうため(本文34行目では、熱は地球の中から地面のほうへ、つまり**上へ**伝わってくる)。
  - マーカーの「東京・大阪で17℃くらい」は、本文52行目どおり「東京や大阪では、17℃くらい」にした。**東京・大阪は、この画像で描いてよい唯一の地名**とする。
    17℃は「その土地の年平均気温にほぼ等しい」値(本文185行目の注記)なので、地名を外して「17℃くらい」だけを描くと、どこでも17℃と読めてしまうため。
    マーカー自体も「地名は書かない」と言いつつ「東京・大阪」を指定しており、禁止の対象は温泉地の名前と判断した。
    **この判断が通らない場合は、「17℃」も地名も描かず、「1年中ほとんど変わらない」までにする**(地名なしで17℃だけを残すことはしない)。
  - イラスト1は、マーカーでは右の断面だけに「下ほど暖色が濃い地層」を指定しているが、**左右とも同じ4本の帯**にした。
    本文36行目「近くに火山がない場所でも、これは同じです」のとおり、深いほど温かいのは火山の近くでも同じなので、左だけ帯を無くすと
    「火山の地下は深くても温かくない」と読めてしまうため。左右の違いは「火山とマグマだまりがあるか」で見せ、パネルの下に
    左「マグマの熱で温められる」/右「深くなるほど温かい」と、温めるもとの違いを書き添える。
  - イラスト1の右の断面にも、雨や雪どけ水がしみこむ矢印を描く(依頼の指示どおり)。ただし本文の右側の説明(68〜90行目)は、深い地層の水がどこから来たかを
    書いておらず、雨水がしみこむことは22行目の一般的な説明として出てくるだけ。また有馬温泉のように、プレートから出た水がまじると考えられている例もある(108〜122行目)。
    **`note-qa` が「火山がない場所の温泉の水は、すべて雨水」と読めると判断した場合は、右の断面の雨の矢印とラベルを消す**(プロンプトの該当段落を削れば足りる)。
- **温泉マーク(♨)は使わない(判断)**。理由: (1) 湯気の立つ温泉の池の絵だけで温泉と分かり、記号を足す必要が無い。
  (2) ♨は地図記号・案内表示として使われる記号で、絵の中に置くと看板や施設の表示に見え、「施設名・温泉宿を描かない」方針とぶつかる。
  (3) 生成AIは♨の湯気の本数(3本)や楕円の形を崩しやすく、崩れた公共の記号は目立つ。描いてよい記号を増やさない方が検証も単純になる。
  Gemini が勝手に描き足さないよう、共通スタイルで「楕円に3本の波線の温泉マークを、アイコン・看板・印として描かない」と禁止している。
  温泉の池から立つ湯気は**2本**の波線にして、♨の記号と見分けやすくした。
- 温泉の池の湯は**テラコッタ**にした(青・水色にしない)。3枚とも「温かい水=テラコッタ/しみこむ冷たい雨水=ディープティール」に固定しているので、
  池だけ淡ティールにすると「わき出た水は冷たい」と読めてしまうため。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネル(地面の断面)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(入浴する人・子ども・作業する人・手・顔・目も含む)。源泉・湯気・噴気・池・管のそばに人や動物(サルなど)が近づく表現をしない。
  火山・温泉・管・池に顔を描かない(擬人化しない。科学の図として描く)。
- **噴火・噴煙・火山灰・溶岩・火・爆発・地震・地面が大きく割れる様子・ぐつぐつ煮え立つ湯・危険の看板は描かない。**火山は煙の出ていない静かな円すい形の山1つ(イラスト1の左だけ)。
- **施設名・地名・温泉宿・建物・小屋・湯船の囲い・柵・看板・おけ・タオル・ボーリングのやぐら・ポンプ・機械・道路・地図は描かない。**
  ボーリングは「地面に差しこんだ1本の管」だけで表す。地名はイラスト2の「東京や大阪では、17℃くらい」(上記の判断)だけが例外。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数値は、カバーのタイトル内の「100m」「3℃」と、イラスト2の「10m」(本文52行目)、「17℃」(52行目)、
  「100m」「3℃」(48行目)、「1000m」「30℃」(50行目)だけ。「500m」「25m」「1km」「2〜3℃」「2〜4℃」「40℃」「25℃」「60km」「1万年」「十数枚」、
  年(2007年・2019年・2020年・2022年・2024年)、地名・温泉名(有馬温泉・兵庫県・四国・神戸)、機関名(産総研・産業技術総合研究所・防災科学技術研究所・福岡管区気象台・気象庁・
  環境省・神戸大学・筑波大学・北海道大学)、雑誌名(地質ニュース)、「フィリピン海プレート」「プレート」「活火山」「地熱発電」「温泉法」「深層熱水」「地温勾配」「炭酸」「鉄」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景・空=クリーム、地面の下の帯=上から淡ティール・クリーム・テラコッタ・陰影色、
  温かい水(池・上がる矢印)・マグマだまり・温度計の液=テラコッタ、しみこむ雨水の矢印=ディープティール、火山=淡ティール、線・文字=ダークブラウン。
  赤・黄色・白・黒・灰色・青・水色・グラデーション・光のぼかしなど新しい色は使わない。
- 太陽・雲・雨つぶ・雪・木・月・鳥・動物など、指定していないものは描かない。温度計・湯たんぽ・布団はイラスト2だけ、火山・マグマだまりはイラスト1の左だけ。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/onsen-kazan-nashi.png`、1280×670) | ✅ 生成済み(2026-12-13)。画像編集なし(生成画像が1280×670)。タイトル5行・一字一句一致(「100m」「3℃」)、帯の順番、火山・マグマなし、通り道の矢印が上向き、池はテラコッタで湯気2本を確認 |
| 解説イラスト1(`illustrations/onsen-kazan-nashi-01.png`、火山の近くの温泉と火山がない場所の温泉を左右に並べた地下の断面図。本文では後に出る) | ✅ 生成済み(2026-12-13)。生成画像では左の断面の割れ目の通り道(クリーム、上向きのテラコッタの矢印)の下の端がマグマだまりの上の縁につながっており、マグマが地面まで上がってくると読めるため(確認ポイントの「火山や地面とつながる管が無いか」)、PIL で通り道の下の端を切ってダークブラウンの線でふたをし、マグマだまりの輪郭をつなぎ直して、あいだにすき間を空けた。ティールの矢印はマグマだまりにふれていない。右の断面は火山・マグマなし。右の断面の雨の矢印2本とラベル(「雨や雪どけ水が、/しみこむ」)は、Opus QA 1回目で「火山がない場所の温泉の水は、すべて雨水」と読めると判断されたため、方針どおり PIL で消した。ボーリングの管と断層の通り道の矢印は上向きを確認。1152×864を1200×900に縮小 |
| 解説イラスト2(`illustrations/onsen-kazan-nashi-02.png`、深さと温度の目盛り図〈等間隔の目盛り・温度計4本・「温度の坂道」・湯たんぽと布団のたとえ〉。本文では先に出る) | ✅ 生成済み(2026-12-13)。目盛りは10本で、地面から1本目までを含めて約45ピクセルの等間隔、温度計の液の先は約48ピクセルずつ右へ並ぶことをコードで確認。生成画像では「深さ10mくらい」の点が地面から約52m分の深さにあり「地面のすぐ下」になっていなかったため、PIL で古い点と引き出し線を消し、点を地面のすぐ下(約15m分の深さ)・右寄りに描き直して、ラベルへ引き出し線を引き直した(左寄りのままだと線が地面の線とほぼ重なるため)。温度計4本の高さは1・4・7・10本目の目盛りから最大十数ピクセルずれているが、液の長さが同じ量ずつ増える関係は保たれている。地面の上に小さな草が描かれている(指定外だがパレット内の色で、内容に影響しないため残した)。1152×864を1200×900に縮小 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: the ground is always shown as a flat cross-section seen straight from the side, like a slice of layered cake. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, yellow, white, black, gray, blue or sky blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no eruptions, no volcanic smoke or ash, no lava flows, no fire, no explosions, no earthquakes, no gaping cracks in the ground surface, no boiling or bubbling water and no warning signs. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image: no bathers, no workers and no one near the hot water, the steam, the pipe or the ground; never give anything a face; and do not draw animals such as monkeys or birds. Do not draw any buildings, inns, huts, bath houses, roofs, fences, signboards, buckets, towels, drilling towers, pumps, machines, roads, maps, place names, facility names or logos, and never draw the hot spring map symbol, an oval with three wavy lines, as an icon, a sign or a mark. Warmth always has the same colors: warm water and warm places are terracotta orange or its shadow tone, and cool rain water soaking into the ground is deep teal. Whenever the ground is shown in cross-section, the part below the ground line is divided by straight horizontal dark brown lines into four flat bands, filled from top to bottom with light teal (#92b5ab), cream (#fbf3e4), terracotta orange (#e08454) and its shadow tone (#bf673c), so that the deeper the band, the warmer its color; this order is never reversed, the deepest band is always the shadow tone, the bands are never mixed, and there is no smooth gradient between them. Whenever a hot spring appears on the ground surface, draw it as one small, shallow, rounded pool set into the ground line, filled with flat terracotta orange and outlined in dark brown, with exactly two short, soft, wavy dark brown steam lines rising gently above it. Whenever warm water rises from deep underground through a crack or a pipe, draw the crack or pipe as a narrow channel filled with cream and outlined in dark brown, and draw the water inside it as terracotta orange arrows with a dark brown outline that all point upward along the channel, toward the ground surface; warm water arrows never point down. Do not draw volcanoes, mountains, hills, magma, thermometers, hot water bottles, futons, the Sun, clouds, raindrops, snow, trees, the Moon or anything else, unless this prompt clearly asks for it.
```

色の使い分け(3枚で統一): 背景・空=クリーム、地面の下の帯=上から淡ティール/クリーム/テラコッタ/テラコッタの陰影色(3枚とも同じ順番)、
温泉の池の湯=テラコッタ+ダークブラウンの線、湯気=ダークブラウンの波線2本、上がる水の通り道(割れ目・ボーリングの管)=クリーム地+ダークブラウンの線、
上がる温かい水の矢印=テラコッタ(上向き)、しみこむ雨や雪どけ水の矢印=ディープティール(下向き)、火山=淡ティール、マグマだまり=テラコッタ+太いダークブラウンの線、
温かい水をふくんだ地層=陰影色の地にクリームの小さな点、温度計=クリームの管+テラコッタの液、布団=帯と同じ4色、湯たんぽ=テラコッタ、
草=ディープティール、文字・目盛り・引き出し線・「温度の坂道」の点線=ダークブラウン。

---

## 1. 記事カバー(`covers/onsen-kazan-nashi.png`, 1280×670)

本文冒頭のフック(温泉は火山の熱で温められていると思いがちだが、近くに火山が見当たらない場所でも温泉が出ている。本文4〜12行目)と、
タイトル後半の「温度の坂道」を絵にする。タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、
**左側にタイトル、右側に「平らな地面の上で湯気の立つ温泉と、その下で深いほど暖色が濃くなる地面の断面」のパネル**の左右レイアウトにする。

**注意**:
- 地面は**真っ平ら**。火山・山・丘・マグマ・赤く光る塊を描かない(タイトルの「近くに火山がないのに」と矛盾させないため)。
- 地面の下は4本の帯(上から淡ティール・クリーム・テラコッタ・陰影色)。**下ほど暖色が濃い**順番を逆にしない。
- 深い帯から池の底まで、クリームの割れ目の通り道を1本通し、中にテラコッタの**上向き**の矢印を描く(深いところの温かい水が上がってくる)。
  雨の矢印・温度計・ラベルはカバーには描かない(仕組みはイラスト1・2で示す)。
- 人物(入浴する人を含む)・動物・建物・看板・おけ・♨の記号・地名は描かない。タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a thick dark brown outline, showing a cross-section of the ground seen straight from the side, like a slice of layered cake. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the panel, about one third of the way down from its top, draw the ground line as one straight horizontal thick dark brown line across the whole width of the panel. The ground is completely flat: there is no volcano, no mountain and no hill. Above the ground line is empty cream sky. Below the ground line, draw the four flat bands described in the style notes below, all of equal height, filling the rest of the panel: light teal at the top, then cream, then terracotta orange, then the shadow tone at the bottom, with straight horizontal dark brown lines between them, so that the colors get warmer and deeper toward the bottom.

In the middle of the ground line, draw one hot spring pool as described in the style notes below, about one third of the panel's width wide, with its two soft wavy steam lines rising into the cream sky. From the middle of the bottom band, a little to the left of the panel's center, draw one narrow, slightly zigzag crack channel, filled with cream and outlined in dark brown, that goes up and slightly to the right through the three bands above it and ends at the bottom of the pool. Inside the channel, draw three terracotta orange arrows with a dark brown outline, all pointing up along the channel toward the pool. The channel does not split the ground surface; it ends at the bottom of the pool. There is no magma, no red-hot blob, no rain, no downward arrow, no thermometer and no label anywhere in the panel.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
近くに火山がないのに、
温泉がわくのはなぜ?
地面の下の「温度の坂道」、
目安は100mで
3℃ほど
The full title is 「近くに火山がないのに、温泉がわくのはなぜ? 地面の下の「温度の坂道」、目安は100mで3℃ほど」 and every character must match it exactly, with no characters added, removed or changed. The third line contains one pair of Japanese corner brackets 「」 around 温度の坂道, and both brackets must be drawn. In 100m, the number is written with ordinary half-width Arabic numerals and the m is one lowercase Latin letter m. The 3 in the fifth line is followed by the degree Celsius sign ℃. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest line, the third line with thirteen characters including the two brackets and the comma, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the pool, the steam lines and the crack channel must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: the ground is always shown as a flat cross-section seen straight from the side, like a slice of layered cake. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, yellow, white, black, gray, blue or sky blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no eruptions, no volcanic smoke or ash, no lava flows, no fire, no explosions, no earthquakes, no gaping cracks in the ground surface, no boiling or bubbling water and no warning signs. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image: no bathers, no workers and no one near the hot water, the steam, the pipe or the ground; never give anything a face; and do not draw animals such as monkeys or birds. Do not draw any buildings, inns, huts, bath houses, roofs, fences, signboards, buckets, towels, drilling towers, pumps, machines, roads, maps, place names, facility names or logos, and never draw the hot spring map symbol, an oval with three wavy lines, as an icon, a sign or a mark. Warmth always has the same colors: warm water and warm places are terracotta orange or its shadow tone, and cool rain water soaking into the ground is deep teal. Whenever the ground is shown in cross-section, the part below the ground line is divided by straight horizontal dark brown lines into four flat bands, filled from top to bottom with light teal (#92b5ab), cream (#fbf3e4), terracotta orange (#e08454) and its shadow tone (#bf673c), so that the deeper the band, the warmer its color; this order is never reversed, the deepest band is always the shadow tone, the bands are never mixed, and there is no smooth gradient between them. Whenever a hot spring appears on the ground surface, draw it as one small, shallow, rounded pool set into the ground line, filled with flat terracotta orange and outlined in dark brown, with exactly two short, soft, wavy dark brown steam lines rising gently above it. Whenever warm water rises from deep underground through a crack or a pipe, draw the crack or pipe as a narrow channel filled with cream and outlined in dark brown, and draw the water inside it as terracotta orange arrows with a dark brown outline that all point upward along the channel, toward the ground surface; warm water arrows never point down. Do not draw volcanoes, mountains, hills, magma, thermometers, hot water bottles, futons, the Sun, clouds, raindrops, snow, trees, the Moon or anything else, unless this prompt clearly asks for it. In this image, do not draw any volcano, mountain, hill, magma, rain arrow, thermometer, hot water bottle or futon at all.

The only text allowed in the image is the Japanese title above, written in those five lines. The only numbers allowed are the 100 and the 3 in the title, the only Latin letter allowed is the lowercase m right after 100, and the only symbol allowed besides Japanese punctuation and the corner brackets is the degree Celsius sign ℃ right after the 3. Do not draw any other text, letters, English words, numbers, units, color codes, labels, logos, brand names or symbols anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(近くに火山がないのに、/温泉がわくのはなぜ?/地面の下の「温度の坂道」、/目安は100mで/3℃ほど)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「火山」「温泉」「坂道」「目安」の字形崩れ、かぎかっこ「」の欠落・片方だけ、「がわく」「なぜ」の濁点の欠落に特に注意)。
  **数字と単位(最重要)**: 「100m」が「10m」「1000m」「100M」「100メートル」に、「3℃」が「30℃」「3度」「3C」「3°」に化けていないか。
  「℃」が「°C」(度の記号+大文字C)で描かれる程度の差は、見た目が同じなので許容。「?」が全角で描かれる程度の差も許容。
  「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。池・湯気・通り道がパネルからはみ出していないか。
- **帯の順番(最重要)**: 地面の下が上から淡ティール・クリーム・テラコッタ・陰影色の4本で、**いちばん下が最も濃い暖色**か。順番が逆・帯が混ざる・グラデーションになっていないか。
- **火山・マグマが無いか(最重要)**: 山・丘・火山・赤く光る塊・溶岩が描かれていないか(タイトルの「近くに火山がないのに」と矛盾する)。
- **矢印の向き(最重要)**: 通り道の中のテラコッタの矢印がすべて**上向き**(池のほう)か。下向きの矢印が無いか。通り道が池の底で終わり、地面を大きく割っていないか。
- 池がテラコッタの湯で、湯気が2本の波線か。♨の記号・看板・建物・おけ・人物(入浴する人を含む)・動物が描かれていないか。煮え立つ泡・噴気・煙が無いか。
- タイトル以外の英字・数字・色コードが紛れ込んでいないか。赤・黄色・白・青・水色・灰色が使われていないか。
- 配色・帯・矢印がパレットから外れていて再生成でも直らない場合は、パネル内を PIL で描き直す(4本の帯=長方形、池=半円、湯気=サイン波の線、通り道=折れ線の帯、矢印=線と三角形)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済みで、「℃」のグリフがあることも確認済み)。

---

## 2. 解説イラスト1: 火山の近くの温泉と、火山がない場所の温泉(`illustrations/onsen-kazan-nashi-01.png`)

本文該当箇所: 96行目の📎(「深いところの温かい水が、地上に出てくるまで」節の末尾、「今は火山が見当たらなくても、地下には昔の熱が残っていて、温泉ができることもあるのですね。」の直後)。
**本文ではイラスト2より後に出てくる。**マーカーの文言:
「地下の断面図を左右に並べる。左「火山の近くの温泉」=火山の地下にマグマだまり(赤・オレンジ)、地面からしみこむ雨や雪どけ水の青い矢印、マグマの熱で温められて割れ目を通ってわき出す矢印。
右「火山がない場所の温泉」=火山もマグマもなく、下へいくほど暖色が濃くなる地層(深いほど温かい)、地層のすき間の温かい水を「ボーリングでくみ上げる」縦の管と、
「断層の割れ目を通ってわき上がる」ななめの矢印の2つの道。具体的な深さの数字・温泉名・地名は書かない」

本文との対応:
- 左: 火山の地下の深いところに「マグマだまり」があると考えられている(本文18行目)。雨や雪どけ水は地面にしみこんで地下水になり、マグマの熱で温められる(22行目)。
  温められた水は、地下の割れ目などを通って、地面の上にわき出す(26行目)。
- 右: 地面の下は深くなるほど温度が高い。近くに火山がない場所でも同じ(36行目)。地下の深いところには、温められた水をふくんでいる地層がある(68行目)。
  地上に出てくる道は2つ(74行目): 人が深い穴を掘ってくみ上げる「ボーリング」(76〜78行目)と、断層の割れ目を通って自然にわき上がる道(84〜90行目)。
- 本文92〜94行目(むかし火山があった場所に熱が残っていることがある)と、有馬温泉・プレートの話(98行目〜)は、マーカーの範囲外なので描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **右の断面に火山・山・丘・マグマだまり・赤く光る塊を描かない(最重要)**。右の地面は真っ平ら。
- **帯は左右とも同じ4本・同じ高さ**(上記「📎マーカーから変えた点」のとおり。深いほど温かいのは火山の近くでも同じ)。順番は上から淡ティール・クリーム・テラコッタ・陰影色。
- **矢印の向きと色(最重要)**: しみこむ雨や雪どけ水=ディープティール・**下向き**(地面から地下へ)。温められて上がる水=テラコッタ・**上向き**(クリームの通り道の中を、地面のほうへ)。
  - 左: ティールの矢印は火山の左の斜面から下へ進み、マグマだまりの左上で**すき間を残して止まる**(水がマグマの中に入る絵にしない。水はマグマの「熱」で温められる)。
    テラコッタの矢印はマグマだまりの右上から、割れ目の通り道を通って、火山の右のふもとの温泉の池へ上がる。
  - 右: ティールの矢印は地面から真下へ進み、温かい水をふくんだ地層の上の端で止まる。テラコッタの矢印は、地層から地面へ差しこんだボーリングの管の中と、
    地層から地面へななめに上がる断層の割れ目の中を、**どちらも上向き**に進む。
- マグマだまりは火山の真下の深いところ(いちばん下の帯)に置き、**火山や地面とつながる管・溶岩の通り道を描かない**(噴火を連想させないため。本文も扱っていない)。火山は煙の出ていない静かな山。
- ボーリングは「地面に差しこんだ1本の管」だけ。やぐら・ポンプ・機械・人を描かない。管の下の端は、温かい水をふくんだ地層の中で終わる(マグマには届かない。右にはマグマが無い)。
- 断層は「岩がずれ動いたところ」(本文86行目)だが、ずれた地層・地震・地面の割れ目は描かず、ななめの細い通り道(本文88行目「細いトンネルのような通り道」)として描く。
- 数字は1つも描かない(深さ・温度・距離)。温泉名・地名・施設名・♨の記号を描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children comparing two hot springs side by side, each shown as a cross-section of the ground seen straight from the side. It is not a technical chart: there are no axes, no grids, no rulers, no scales, no tick marks and no numbers anywhere.

Draw two panels of exactly the same size side by side, each a tall rounded rectangle with a thick dark brown outline, with a clear gap between them. Above the left panel, centered on it, write 「火山の近くの温泉」 in bold. Above the right panel, centered on it, write 「火山がない場所の温泉」 in bold. Below the left panel, centered on it, write 「マグマの熱で温められる」 in bold. Below the right panel, centered on it, write 「深くなるほど温かい」 in bold.

In both panels, the ground line is one straight horizontal thick dark brown line across the whole width of the panel, about one third of the way down from the top of the panel, at exactly the same height in both panels; above it is empty cream sky. Below the ground line, both panels show exactly the same four flat bands described in the style notes below, all of equal height and at exactly the same heights in both panels, filling the rest of each panel: light teal at the top, then cream, then terracotta orange, then the shadow tone at the bottom, with straight horizontal dark brown lines between them. The ground gets warmer with depth in both places.

In the left panel, draw exactly one volcano standing on the ground line: one simple, calm, cone-shaped mountain with straight sloping sides and a small flat top, filled with flat light teal (#92b5ab) and outlined in dark brown. Its base on the ground line spans from about one fifth to about two thirds of the panel's width, and its top is about one eighth of the panel's height below the top of the panel. Write 「火山」 in dark brown inside the cone. The volcano is quiet: there is no smoke, steam, ash, fire, glow, lava or crater light anywhere on it. Directly below the top of the volcano, in the bottom band, draw one magma chamber as one wide rounded blob, about two fifths of the panel's width wide, filled with flat terracotta orange (#e08454) and outlined with a thick dark brown line so that it stands out clearly from the shadow-tone band around it; its top reaches a little up into the third band. Write 「マグマだまり」 in dark brown inside the blob. Nothing connects the blob to the volcano or to the ground surface: no tube, no channel and no lava path goes up from it.

In the left panel, on the left slope of the volcano, draw two deep teal (#3a6960) arrows with a dark brown outline that start at the surface of the slope and go down and to the right through the upper bands, ending in the third band just above and to the left of the magma chamber, each stopping a small gap away from the blob without touching it. In the empty cream sky at the upper left of the panel, to the left of the volcano, write 「雨や雪どけ水が、」 on one line and 「しみこむ」 on the next line.

In the left panel, on the flat ground to the right of the volcano's right foot, at about four fifths of the way across the panel, draw one hot spring pool as described in the style notes below. From just above and to the right of the magma chamber, a small gap away from it, draw one narrow, slightly zigzag crack channel, filled with cream and outlined in dark brown, that goes up and to the right through the bands and ends at the bottom of this pool. Inside the channel, draw three terracotta orange arrows with a dark brown outline, all pointing up along the channel toward the pool. In the empty cream sky at the upper right of the panel, to the right of the volcano and above the pool's steam lines, write 「割れ目などを通って、」 on one line and 「わき出す」 on the next line.

In the right panel, the ground line is completely flat: there is no volcano, no mountain, no hill, no magma chamber and no terracotta blob anywhere in this panel. In the bottom band, across the whole width of the panel, draw one layer that holds warm water: a horizontal strip about half as tall as the band, in the middle of the band, edged above and below by two dashed dark brown lines, filled with the shadow tone and with many small cream dots spread evenly inside it, like a wet sponge seen from the side. At the left end of this layer, inside it, draw one small cream rounded label box with a thin dark brown outline, and write 「温められた水を」 on one line and 「ふくんでいる地層」 on the next line inside the box.

In the right panel, about one sixth of the way across the panel, draw two deep teal arrows with a dark brown outline, side by side, that start at the ground surface and go straight down through the upper three bands, ending at the top edge of the warm water layer. In the empty cream sky at the upper left of the panel, above these arrows, write 「雨や雪どけ水が、」 on one line and 「しみこむ」 on the next line.

In the right panel, about halfway across the panel, draw one straight vertical boring pipe as a narrow channel filled with cream and outlined in dark brown, from a little above the ground line straight down through the upper three bands, ending in the middle of the warm water layer. Inside the pipe, draw three terracotta orange arrows with a dark brown outline, all pointing straight up. The top of the pipe is a simple open end sticking out a little above the ground line, with two short soft wavy dark brown steam lines rising from it; there is no tower, no pump, no machine, no valve and no person at the top of the pipe. In the empty cream sky above the pipe, above its steam lines, write 「ボーリングで」 on one line and 「くみ上げる」 on the next line.

In the right panel, on the ground line at about seven eighths of the way across the panel, draw one hot spring pool as described in the style notes below. From the warm water layer at about two thirds of the way across the panel, draw one narrow, slightly zigzag crack channel, filled with cream and outlined in dark brown, that goes up and to the right through the upper three bands and ends at the bottom of this pool. Inside the channel, draw three terracotta orange arrows with a dark brown outline, all pointing up along the channel toward the pool. In the empty cream sky at the upper right of the panel, above the pool's steam lines, write 「断層の割れ目を」 on the first line, 「通って、」 on the second line and 「わき上がる」 on the third line.

Keep a clear empty margin above the top labels, below the bottom labels and at the left and right edges, about one twentieth of the image height, so that no text, panel, arrow or steam line touches or is cut off by the edges. Labels must not overlap the arrows, the channels, the pipe, the volcano or the pools, and every arrow, channel, pipe, pool and steam line stays completely inside its panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: the ground is always shown as a flat cross-section seen straight from the side, like a slice of layered cake. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, yellow, white, black, gray, blue or sky blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no eruptions, no volcanic smoke or ash, no lava flows, no fire, no explosions, no earthquakes, no gaping cracks in the ground surface, no boiling or bubbling water and no warning signs. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image: no bathers, no workers and no one near the hot water, the steam, the pipe or the ground; never give anything a face; and do not draw animals such as monkeys or birds. Do not draw any buildings, inns, huts, bath houses, roofs, fences, signboards, buckets, towels, drilling towers, pumps, machines, roads, maps, place names, facility names or logos, and never draw the hot spring map symbol, an oval with three wavy lines, as an icon, a sign or a mark. Warmth always has the same colors: warm water and warm places are terracotta orange or its shadow tone, and cool rain water soaking into the ground is deep teal. Whenever the ground is shown in cross-section, the part below the ground line is divided by straight horizontal dark brown lines into four flat bands, filled from top to bottom with light teal (#92b5ab), cream (#fbf3e4), terracotta orange (#e08454) and its shadow tone (#bf673c), so that the deeper the band, the warmer its color; this order is never reversed, the deepest band is always the shadow tone, the bands are never mixed, and there is no smooth gradient between them. Whenever a hot spring appears on the ground surface, draw it as one small, shallow, rounded pool set into the ground line, filled with flat terracotta orange and outlined in dark brown, with exactly two short, soft, wavy dark brown steam lines rising gently above it. Whenever warm water rises from deep underground through a crack or a pipe, draw the crack or pipe as a narrow channel filled with cream and outlined in dark brown, and draw the water inside it as terracotta orange arrows with a dark brown outline that all point upward along the channel, toward the ground surface; warm water arrows never point down. Do not draw volcanoes, mountains, hills, magma, thermometers, hot water bottles, futons, the Sun, clouds, raindrops, snow, trees, the Moon or anything else, unless this prompt clearly asks for it. In this image, the only volcano and the only magma chamber are the ones in the left panel described above, and there are no thermometers, hot water bottles, futons, clouds or raindrops.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「火山の近くの温泉」「火山がない場所の温泉」「マグマの熱で温められる」「深くなるほど温かい」「火山」「マグマだまり」「割れ目などを通って、」「わき出す」「温められた水を」「ふくんでいる地層」「ボーリングで」「くみ上げる」「断層の割れ目を」「通って、」「わき上がる」, and 「雨や雪どけ水が、」 and 「しみこむ」, each written exactly twice, once in each panel. Do not draw any numbers, units, depths, temperatures, other text, letters, English words, symbols used as text or color codes anywhere in the image. The arrows, channels, pipe, dots, dashed lines and steam lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **右に火山・マグマが無いか(最重要)**: 右のパネルの地面が真っ平らで、山・丘・火山・マグマだまり・テラコッタの塊が無いか。左右の取り違え(右に火山)が無いか。
- **帯の順番と一致(最重要)**: 左右とも、地面の下が上から淡ティール・クリーム・テラコッタ・陰影色の4本で、いちばん下が最も濃い暖色か。左右で帯の高さがそろっているか。
  順番が逆・グラデーション・左だけ帯が無い、になっていないか。
- **矢印の向きと色(最重要)**: ティールの矢印がすべて**下向き**(地面→地下)、テラコッタの矢印がすべて**上向き**(地下→地面)か。上向きのティール・下向きのテラコッタが1本も無いか。
  - 左: ティールの矢印がマグマだまりに**ふれずに**手前で止まっているか(水がマグマに入っていく絵は誤り)。テラコッタの矢印が割れ目の通り道の中を池へ上がっているか。
  - 右: ティールの矢印が温かい水の地層の上の端で止まっているか。ボーリングの管と断層の通り道の中のテラコッタの矢印が、どちらも上向きか。管の下の端が地層の中にあるか。
- マグマだまりが火山の真下・いちばん下の帯にあり、火山や地面とつながる管・溶岩が無いか。火山から煙・火・溶岩・噴気が出ていないか。
- 温泉の池が左に1つ(火山の右のふもと)、右に1つ(右寄り)で、どちらもテラコッタの湯・2本の湯気か。ボーリングの管の上にやぐら・ポンプ・機械・人が無いか。
- ラベルの対応: 左=火山/マグマだまり/雨や雪どけ水が、しみこむ/割れ目などを通って、わき出す、パネルの下=マグマの熱で温められる。
  右=雨や雪どけ水が、しみこむ/ボーリングで、くみ上げる/断層の割れ目を、通って、わき上がる/温められた水を、ふくんでいる地層、パネルの下=深くなるほど温かい。
  「ボーリング」と「断層」のラベルの取り違え(管に「断層」、ななめの通り道に「ボーリング」)が無いか。
- 文字(火山/温泉/場所/マグマだまり/温められる/雪どけ水/割れ目/断層/地層/ボーリング)が崩れていないか(「層」「断」「割」「温」の字形、「ボーリング」「だまり」の濁点、「どけ」の濁点に注意)、
  端で切れていないか。数字・英字・色コード・♨の記号・温泉名・地名が紛れ込んでいないか。
- 人物・動物・建物・看板・おけ・柵・煮え立つ泡・地面の大きな割れ目・地震の表現が無いか。赤・黄色・白・青・水色・灰色が使われていないか。
- **右の火山・マグマ、帯の順番、矢印の向き・色、ラベルの対応のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (パネル・帯=長方形、火山=台形、マグマだまり=楕円、通り道=折れ線の帯、管=細い長方形、矢印=線と三角形、池=半円、湯気=サイン波の線、地層の点=小さな円の並びで、
  座標指定で正確に描けるため。文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: 深さと温度の目盛り図(`illustrations/onsen-kazan-nashi-02.png`)

本文該当箇所: 64行目の📎(「地面の下は、深くなるほど温かい」節の末尾、「…防災科学技術研究所の資料で紹介されています。」の直後)。**本文ではイラスト1より先に出てくる。**マーカーの文言:
「深さと温度の目盛り図。地面から下へ深さの目盛り(10m、100m、500m、1000m)を取り、横に温度計を並べる。深さ10mあたりは「1年中ほぼ同じ温度(東京・大阪で17℃くらい)」、
そこから「100mごとにおよそ+3℃(目安)」の矢印、1000mあたりに「およそ+30℃」。下にいくほど暖色が濃くなるグラデーション。脇に小さく「湯たんぽと重ねた布団」のたとえ絵。
「目安。場所によって大きくちがう」と注記を入れる。具体的な温泉の温度や地名は書かない」

本文との対応:
- 見出し「地面の下は、深くなるほど温かい」(本文32行目)。地球の中の熱が地面のほうへ伝わってくるので、深くなるほど温度が高い(34〜36行目)。
- 湯たんぽと重ねた布団のたとえ: 下の布団ほど温かい。湯たんぽ=地球の中の熱、重ねた布団=地面の下の岩や土(38〜42行目)。
- 「温度の坂道」(44行目)。目安は、100m深くなるごとに、およそ3℃(48行目)。1000mもぐると30℃ほど上がる計算(50行目)。
- 深さ10mくらいの地面の温度は1年中ほとんど変わらない。東京や大阪では17℃くらい(52行目)。
- 「100mごとに3℃」はあくまで目安。場所によって大きくちがう(56行目)。
- 本文54行目の「40℃をこえます」、58行目の「100mで2〜3℃」、48行目の「25mプール」、46行目の「地温勾配」の語、60〜62行目の地下水の流れの話は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **向き(最重要)**: 深さは**下向き**に増える(地面が上、深いところが下)。帯の色も、温度計の液の長さも、**下ほど温かい**。上下を逆にしない。
- **目盛りは等間隔(最重要)**: 100mごとの目盛りを十本、等間隔に引く。地面から1本目までの間隔も同じ。ラベルは「100m」(1本目)と「1000m」(10本目)だけ。
  10m・100m・1000m を等間隔に並べた目盛りにしない(上記「対策」2のとおり、坂道がまっすぐに見えなくなるため)。
- **10mの位置**: 「深さ10mくらい」の引き出し線は、地面から1本目の目盛りまでの**十分の一**の深さ(地面のすぐ下)を指す。1本目の目盛り(100m)を指さない。
- **温度計4本の液の長さ(最重要)**: 1本目・4本目・7本目・10本目の目盛りの高さに、同じ大きさの温度計を横向きに置く。液の長さは管の長さの
  五分の二・五分の三弱・四分の三ほど・二十分の十九ほど(液は上から順に**同じ量ずつ**長くなる)。液の先を結ぶと一直線になり、これを点線で「温度の坂道」として示す。
  この長さは、東京・大阪の17℃に100mごと3℃を足した値(およそ20・29・38・47℃)を、目盛りの数字の無い温度計(左端=0℃、右端=50℃のつもり)で表したもの。
  **温度計には目盛りも数字も描かない**(本文にない数値を描かないため)。正確な目盛りの温度計ではなく、「下ほど長い」「同じ量ずつ長くなる」が伝わればよい。
- **「温度の坂道」の点線には矢じりを付けない**(上記「📎マーカーから変えた点」のとおり。熱が下へ流れると読めないようにするため)。
- **「目安」が分かるラベル(最重要)**: 割合のラベルは「目安は、」から始め、画像の下に「あくまで目安。場所によって大きくちがいます」を描き込む。1000mのラベルには「計算」を付ける。
- 帯の境目は、となり合う温度計のちょうど中間(1本目と4本目、4本目と7本目、7本目と10本目の目盛りの中間)に置き、どの温度計も1本の帯の中に収まるようにする。
- 湯たんぽと布団のたとえ絵は、右側の小窓に小さく描く。布団は4枚で、色は帯と同じ順番(上から淡ティール・クリーム・テラコッタ・陰影色)。湯たんぽはいちばん下(本文40行目)。
  寝ている人・枕・ベッドは描かない。湯たんぽは日本の昔ながらの、横に波のような筋のある平たい形を、シンプルにした形にする。
- 温泉・池・湯気・水の矢印・火山はこの図には描かない(この図は「地面の温度」の話で、温泉の話はイラスト1)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children showing that the ground gets warmer the deeper you go. It is not a technical chart: apart from the one depth ruler described below, there are no axes, no grids and no graph lines anywhere, and there are no hot springs, pools, steam lines, water arrows or volcanoes in this picture.

At the very top of the image, centered, write 「地面の下は、深くなるほど温かい」 in bold dark brown.

In the left part of the image, below the title, draw one tall cross-section of the ground as a rectangle with a dark brown outline. Its left side is about one tenth of the image width from the left edge of the image, leaving room for labels to its left, and its right side is at about six tenths of the image width. It reaches from just below the title down to about seven eighths of the image height. About one twelfth of the way down this rectangle, draw the ground line as one straight horizontal thick dark brown line across the whole rectangle. Above the ground line is empty cream sky with a few tiny deep teal grass tufts standing on the line, and nothing else. Just to the left of the left end of the ground line, outside the rectangle, write 「地面」.

Just inside the left edge of the rectangle, draw one vertical depth ruler as a straight dark brown line that starts at the ground line and goes straight down. Along the ruler, draw exactly ten short horizontal tick marks, evenly spaced. The distance from the ground line to the first tick is exactly the same as the distance between any two neighboring ticks, so every step from one tick to the next is the same depth. The tenth tick is about half a step above the bottom of the rectangle. Just to the left of the first tick, outside the rectangle, write 「100m」. Just to the left of the tenth tick, outside the rectangle, write 「1000m」. Do not write anything next to the other ticks.

Below the ground line, the rectangle is divided into the four flat bands described in the style notes below, by three straight horizontal dark brown lines: the first line is exactly halfway between the first and fourth ticks, the second line is exactly halfway between the fourth and seventh ticks, and the third line is exactly halfway between the seventh and tenth ticks. So, from top to bottom, the bands are light teal from the ground line down to the first line, cream down to the second line, terracotta orange down to the third line, and the shadow tone down to the bottom of the rectangle. The deeper the band, the warmer its color.

Draw exactly four thermometers of exactly the same size, each lying on its side, one in each band: their center lines are at exactly the heights of the first, fourth, seventh and tenth ticks. Each thermometer is a long thin straight tube with rounded ends and one round bulb at its left end, with a cream inside and a dark brown outline. All four bulbs are lined up one above another just to the right of the ruler, and all four tubes extend to the right and end at the same point, at about four fifths of the way across the rectangle. Each bulb is about half a step in diameter, and each tube is about one third of a step thick. The thermometers have no scale marks, no numbers and no letters. In each thermometer, flat terracotta orange liquid fills the bulb and continues into the tube from the left. In the top thermometer, the liquid fills two fifths of the tube's length; in the second thermometer, a little less than three fifths; in the third thermometer, about three quarters; and in the bottom thermometer, almost all of it, about nineteen twentieths. Each thermometer's liquid is longer than the one above it by exactly the same amount, so the right ends of the four liquids lie on one straight slanted line going down to the right. Through the right ends of the four liquids, draw one straight dashed dark brown line, starting a little above the top thermometer and ending a little below the bottom thermometer, with no arrowhead at either end. In the empty space between the second and third thermometers, just to the right of this dashed line, draw one small cream rounded label box with a thin dark brown outline and write 「温度の坂道」 in bold inside it.

To the right of the rectangle, write these labels in dark brown, left-aligned, from top to bottom, with clear gaps between the groups.

The first group is at the height of the ground line: 「深さ10mくらい」 in bold on the first line, 「1年中ほとんど変わらない」 on the second line and 「東京や大阪では、17℃くらい」 on the third line. From the left end of the first line, draw one thin straight dark brown leader line that goes left across the rectangle, just below the ground line and above the top thermometer, and ends with one small dark brown dot on the ruler, at one tenth of the distance from the ground line to the first tick, just below the ground line.

The second group is at the height of the space between the top and second thermometers: 「目安は、100m深くなるごとに、」 on the first line and 「およそ3℃上がる」 in bold on the second line. From the left end of the first line, draw one thin straight dark brown leader line that ends on the dashed line, between the top and second thermometers.

Below the second group, at about the height of the second and third thermometers, draw one small rounded rectangle frame with a cream fill and a thin dark brown outline, as wide as the label area. At the top inside the frame, write 「湯たんぽと重ねた布団」 in bold. In the left half of the frame, draw a stack of exactly four flat futons, each a flat rounded rectangle of the same size with a dark brown outline, lying one on top of another, colored from top to bottom light teal, cream, terracotta orange and the shadow tone, in the same order as the bands. Directly under the bottom futon, touching it, draw one hot water bottle: a flat rounded oval in terracotta orange with a dark brown outline, a few short wavy dark brown ridges across it and one small round cap at one end. There is no pillow, no bed, no person and no face. In the right half of the frame, write 「布団(地面の下の岩や土)」 with one thin dark brown leader line to the stack of futons, and below it write 「湯たんぽ(地球の中の熱)」 with one thin dark brown leader line to the hot water bottle; both use full-width parentheses.

The third group is at the height of the bottom thermometer: 「1000mもぐると、」 on the first line and 「30℃ほど上がる計算」 in bold on the second line. From the left end of the first line, draw one thin straight dark brown leader line that ends at the right end of the liquid in the bottom thermometer.

At the bottom of the image, below the rectangle, centered across the whole image, write 「あくまで目安。場所によって大きくちがいます」 in bold dark brown.

Keep a clear empty margin above the title, below the bottom note and at the left and right edges, about one twentieth of the image height, so that no text, rectangle, thermometer or frame touches or is cut off by the edges. Labels must not overlap the thermometers, the ruler, the dashed line or the futons, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective: the ground is always shown as a flat cross-section seen straight from the side, like a slice of layered cake. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as red, yellow, white, black, gray, blue or sky blue, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no eruptions, no volcanic smoke or ash, no lava flows, no fire, no explosions, no earthquakes, no gaping cracks in the ground surface, no boiling or bubbling water and no warning signs. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image: no bathers, no workers and no one near the hot water, the steam, the pipe or the ground; never give anything a face; and do not draw animals such as monkeys or birds. Do not draw any buildings, inns, huts, bath houses, roofs, fences, signboards, buckets, towels, drilling towers, pumps, machines, roads, maps, place names, facility names or logos, and never draw the hot spring map symbol, an oval with three wavy lines, as an icon, a sign or a mark. Warmth always has the same colors: warm water and warm places are terracotta orange or its shadow tone, and cool rain water soaking into the ground is deep teal. Whenever the ground is shown in cross-section, the part below the ground line is divided by straight horizontal dark brown lines into four flat bands, filled from top to bottom with light teal (#92b5ab), cream (#fbf3e4), terracotta orange (#e08454) and its shadow tone (#bf673c), so that the deeper the band, the warmer its color; this order is never reversed, the deepest band is always the shadow tone, the bands are never mixed, and there is no smooth gradient between them. Whenever a hot spring appears on the ground surface, draw it as one small, shallow, rounded pool set into the ground line, filled with flat terracotta orange and outlined in dark brown, with exactly two short, soft, wavy dark brown steam lines rising gently above it. Whenever warm water rises from deep underground through a crack or a pipe, draw the crack or pipe as a narrow channel filled with cream and outlined in dark brown, and draw the water inside it as terracotta orange arrows with a dark brown outline that all point upward along the channel, toward the ground surface; warm water arrows never point down. Do not draw volcanoes, mountains, hills, magma, thermometers, hot water bottles, futons, the Sun, clouds, raindrops, snow, trees, the Moon or anything else, unless this prompt clearly asks for it. In this image, the only thermometers are the four described above, the only hot water bottle and futons are the ones in the small frame, and there are no hot spring pools, steam lines, pipes, cracks, water arrows, volcanoes or magma at all.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「地面の下は、深くなるほど温かい」「地面」「100m」「1000m」「温度の坂道」「深さ10mくらい」「1年中ほとんど変わらない」「東京や大阪では、17℃くらい」「目安は、100m深くなるごとに、」「およそ3℃上がる」「湯たんぽと重ねた布団」「布団(地面の下の岩や土)」「湯たんぽ(地球の中の熱)」「1000mもぐると、」「30℃ほど上がる計算」「あくまで目安。場所によって大きくちがいます」. The only numbers allowed are 100, 1000, 10, 1, 17, 3 and 30, exactly where they appear in these words; the only Latin letter allowed is the lowercase m in 100m, 1000m and 10m; and the only symbol allowed besides Japanese punctuation and full-width parentheses is the degree Celsius sign ℃ right after 17, 3 and 30. Do not draw any other numbers, such as other depths, temperatures, scale numbers on the thermometers, tick numbers or years, and do not draw any other text, letters, English words, units, place names other than the ones in these words, symbols used as text or color codes anywhere in the image. The ruler, ticks, thermometers, dashed lines, leader lines and dots are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **向き(最重要)**: 地面が上、深いところが下か。帯が上から淡ティール・クリーム・テラコッタ・陰影色で、**いちばん下が最も濃い暖色**か。温度計の液が**下ほど長い**か。
  上下のどれかが逆(上ほど暖色・上ほど液が長い)だと**科学的に誤り**なので不採用。
- **目盛りが等間隔か(最重要)**: 十本の目盛りが等間隔で、地面から1本目までの間隔も同じか(ものさしで測るように、ピクセルで確認する)。
  「100m」が1本目、「1000m」が10本目に付いているか。ほかの目盛りに数字(200m・500m 等)が付いていないか。目盛りが十本でない(本数の崩れ)場合は再生成か PIL。
- **10mの位置(最重要)**: 「深さ10mくらい」の引き出し線の点が、地面の**すぐ下**(1本目の目盛りまでの十分の一ほど)にあるか。1本目の目盛り(100m)や、その近くを指していないか。
- **温度計の液(最重要)**: 4本とも同じ大きさで、1本目・4本目・7本目・10本目の目盛りの高さにあるか。液の長さが上から順に長くなり、**長くなる量がほぼ同じ**で、液の先がほぼ一直線に並ぶか
  (液の先の x 座標を測り、となり合う差がそろっているか。差のばらつきが大きく、坂道が曲がって見える場合は再生成か PIL)。温度計に目盛り・数字が無いか。
- **「温度の坂道」の点線**: 液の先を通る直線の点線で、矢じりが付いていないか。
- **「目安」の表示(最重要)**: 「目安は、100m深くなるごとに、」「およそ3℃上がる」と、画像の下の「あくまで目安。場所によって大きくちがいます」があるか。1000mのラベルに「計算」があるか。
- 数字ラベルが本文と一字一句一致しているか:「10m」が「100m」に、「17℃」が「7℃」「71℃」に、「3℃」が「30℃」「2〜3℃」に、「30℃」が「3℃」「+30℃」に、
  「1000m」が「100m」「1km」に化けていないか。「℃」が「度」「C」になっていないか(「°C」の見た目は許容)。「+」記号・「500m」・「40℃」が描き込まれていないか。
- ラベルの対応: いちばん上=深さ10mくらい/1年中ほとんど変わらない/東京や大阪では、17℃くらい、2番目=目安は、100m深くなるごとに、/およそ3℃上がる、
  いちばん下=1000mもぐると、/30℃ほど上がる計算。高さの取り違え(1000mのラベルが上にある等)が無いか。
- 湯たんぽと布団: 布団が4枚で、色が帯と同じ順番(上から淡ティール・クリーム・テラコッタ・陰影色)か。湯たんぽが**いちばん下**にあるか。人・枕・ベッド・顔が無いか。
  「布団(地面の下の岩や土)」の線が布団へ、「湯たんぽ(地球の中の熱)」の線が湯たんぽへ向いているか(取り違えに注意)。
- 文字(地面/深さ/温度の坂道/年中/東京や大阪/目安/湯たんぽ/布団/岩や土/地球/計算/場所)が崩れていないか(「坂」「度」「湯」「布団」「岩」「熱」「算」の字形、
  「ぽ」の半濁点、「ちがいます」の濁点に注意)、端で切れていないか。英字(m 以外)・色コード・ほかの地名・温泉名が紛れ込んでいないか。
- 温泉・池・湯気・水の矢印・火山・人物・建物が描かれていないか。赤・黄色・白・青・灰色・グラデーションが使われていないか。
- **向き・目盛りの等間隔・10mの位置・液の長さの関係・ラベルのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (断面=長方形、帯=長方形、目盛り=等間隔の短い線、温度計=角丸長方形+円、液の長さ=管の長さの0.40・0.58・0.76・0.94、点線=液の先を結ぶ直線、
  布団=角丸長方形、湯たんぽ=楕円+波線で、座標計算で正確に描ける。文字は IPAゴシックで描く〈「℃」のグリフがあることは確認済み〉。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1・2は1200×900px(4:3)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/onsen-kazan-nashi.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/onsen-kazan-nashi-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/onsen-kazan-nashi-02.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になることがある。その場合は `/usr/bin/python3` で実行する)
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと温度計の球・目盛りの間隔がゆがむため)
- [ ] **イラスト2は縮小後に目盛りの間隔と液の先の位置を測り直す**(等間隔・液の長さが同じ量ずつ増えるか。崩れた場合は PIL で描き直す)
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認(「坂」「層」「断」「割」「湯」「布団」の字形、かぎかっこ・全角かっこの欠落、濁点・半濁点)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「近くに火山がないのに、温泉がわくのはなぜ? 地面の下の「温度の坂道」、目安は100mで3℃ほど」・47字。かぎかっこ1組、「100m」「3℃」)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、池・湯気・通り道がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「cross-section」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **全画像共通: 地面の下の帯が上から淡ティール・クリーム・テラコッタ・陰影色で、下ほど暖色が濃いか。順番が逆・グラデーションになっていないか(最重要)**
- [ ] **カバー・イラスト1の右: 火山・山・丘・マグマ・赤く光る塊が無いか(最重要)**
- [ ] **全画像共通: しみこむ水=ディープティール・下向き、上がる温かい水=テラコッタ・上向きか。イラスト1の左で、ティールの矢印がマグマだまりにふれていないか(最重要)**
- [ ] **イラスト2: 目盛りが等間隔(十本)で、「10m」が地面のすぐ下を指し、温度計4本の液が下ほど同じ量ずつ長いか。「目安は、」と「あくまで目安。場所によって大きくちがいます」があるか(最重要)**
- [ ] イラスト2: 数字ラベルが本文と一字一句一致しているか(「深さ10mくらい」「東京や大阪では、17℃くらい」「目安は、100m深くなるごとに、」「およそ3℃上がる」「1000mもぐると、」「30℃ほど上がる計算」「100m」「1000m」)。「500m」「+」「40℃」が無いか
- [ ] イラスト1: 画像内に数字が1つも無いか確認
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1・2は図全体、カバーはパネル内かタイトルの焼き込み)
- [ ] 全画像共通: 人物(入浴する人・作業する人を含む)・手・顔・動物(サル等)が描かれていないか。源泉・湯気・管に人が近づく表現が無いか
- [ ] 全画像共通: 噴火・噴煙・溶岩・火・地震・地面の大きな割れ目・煮え立つ泡・危険の看板が無いか
- [ ] 全画像共通: 建物・温泉宿・小屋・看板・柵・おけ・タオル・ボーリングのやぐら・ポンプ・機械・♨の記号・温泉名・地名(イラスト2の「東京や大阪」を除く)が無いか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(マグマが赤・黄色、湯や雨の矢印が青・水色、空が水色になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(500m・25m・1km・2〜3℃・2〜4℃・40℃・25℃・60km・1万年・年号・有馬温泉・兵庫県・四国・神戸・産総研・防災科学技術研究所・福岡管区気象台・気象庁・環境省・神戸大学・筑波大学・地質ニュース・フィリピン海プレート・活火山・地熱発電・温泉法・深層熱水・地温勾配等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「100m」「3℃」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/onsen-kazan-nashi.png` /
`illustrations/onsen-kazan-nashi-01.png`(火山の近くの温泉と火山がない場所の温泉を左右に並べた地下の断面図)/
`illustrations/onsen-kazan-nashi-02.png`(深さと温度の目盛り図〈等間隔の目盛り・温度計4本・「温度の坂道」・湯たんぽと布団のたとえ〉)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です)。**本文では 02 が先、01 が後に出てくる**:
- `illustrations/onsen-kazan-nashi-02.png` … `articles/onsen-kazan-nashi.md` 64行目の📎(「地面の下は、深くなるほど温かい」節の末尾、「…この2つでは、深さによる温度の上がり方がちがうと、防災科学技術研究所の資料で紹介されています。」の直後)
- `illustrations/onsen-kazan-nashi-01.png` … `articles/onsen-kazan-nashi.md` 96行目の📎(「深いところの温かい水が、地上に出てくるまで」節の末尾、「今は火山が見当たらなくても、地下には昔の熱が残っていて、温泉ができることもあるのですね。」の直後)
