# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-10)の `articles/kumo-ochinai.md` の行番号。整形後は `articles/kumo-ochinai.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「雲はなぜ空から落ちてこないの?」(`articles/kumo-ochinai.md`)用イラスト一式
**確定タイトル**: 「雲はなぜ空から落ちてこないの? 何百トンもの水のつぶが、実は「ゆっくり落ちている」」(41字。コードで計数。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・指のしわ・近日点・くすぐり・マンホール 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語(と数字・mm・cm・m)だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・本数の目安など)はすべて英単語で書き**、
  アラビア数字は描かせたいラベル(イラスト1の「0.01〜0.02mm」「1〜2mm」「100倍」「1秒に1cm」「0.02mm」「1秒に数m」)と色コードの中にしか出てこないようにしている。
  ラテン文字は単位の「mm」「cm」「m」(小文字の m と c)だけを例外として許可している。カバーとイラスト2には数字を1つも描かない(タイトルの「何百トン」も漢数字)。
- **この記事は「雲は浮いているのではなく、ゆっくり落ちながら上向きの風にささえられている」という仕組みが主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を各確認ポイントに明記している(円・矢印・文字は座標計算と IPAゴシックで正確に描けるため)。
  1. **雲つぶと雨つぶの大きさの比を誇張・縮小しない。**本文62行目「直径でくらべると、雨つぶは雲つぶの100倍ほど」に合わせ、
     イラスト1では**雨つぶの直径のちょうど百分の一の点**として雲つぶを描かせる(英単語で指定)。生成AIは小さすぎる物を
     見やすく大きく描きがちなので、「見やすくするために大きくしない。小ささがこの絵の要点」と明記し、点を丸・輪・虫めがねで囲むことも禁止した
     (囲みの輪が雲つぶの大きさに見えてしまうため)。見つけやすさは、ラベルから点の手前まで伸ばした細い線で補う。
  2. **矢印の向き**: つぶが落ちる矢印は**下向き・テラコッタ**、上昇気流の矢印は**上向き・ディープティール**に色と向きを固定し、
     「上向きの矢印を持つつぶは1つも描かない」と明記している(つぶ自体が上に飛んでいく絵にしない)。
  3. **「浮いている」ではなく「空気に対してゆっくり落ちている」**ことを示すため、イラスト2では**すべてのつぶに小さな下向きの矢印**を付け、
     矢印の無い「浮いたつぶ」を描かせない。さらに上昇気流の矢印より、雲つぶの落ちる矢印を短く(1・2コマ目)、雨つぶの落ちる矢印を長く(3コマ目)して、
     本文110〜118行目のエスカレーターのたとえ(歩く速さよりエスカレーターが速ければ上へ運ばれる)と同じ関係を絵で示している。
     上昇気流の矢印は3コマとも同じ大きさ・位置に固定し、「風が弱まったから落ちた」と読めないようにしている(本文130行目は「つぶが大きくなりすぎると、ささえきれない」)。
  4. **雲を水蒸気として描かない。**共通スタイルに「水蒸気は見えない。湯気・もや・煙のような筋・波線で水蒸気を表さない。『水蒸気』のラベルを付けない」と入れ、
     イラスト2は「雲の中のようす」として、**ひとつひとつ分かれた水のつぶ**で雲を描かせている(本文44〜46行目)。
  5. **雨つぶを涙の形(上がとがった形)にしない。**本文は雨つぶの形に触れておらず、涙形は実際の雨つぶの形とちがうとよく指摘される描き方なので、
     図に本文にない形の主張を持ち込まないよう、つぶはすべて「本当の円」で描かせる。
- **大きさの比が描ききれない場合の扱い(決定事項)**:
  - **イラスト1の大きさ比べは、正確な比(直径で百分の一)で描く。注記は入れない。**雨つぶを画像の高さの三分の一ほど(1200×900 に縮小して約300ピクセル)にすると、
    雲つぶは約3ピクセルの点になり、描ききれる。点が大きすぎた場合は PIL で点だけ正しい大きさに描き直す(下記の確認ポイント)。
    点が小さくて見えにくいという理由で点を大きくすることはしない(本文58行目「1つぶだけでは、目で見ることはできません」と同じことを絵で伝える)。
  - **イラスト1の落ちる速さの矢印は、正確な比で描けない**(本文96行目「雲つぶの何百倍も速い」。長い矢印を画像の高さの四分の一にすると、短い矢印は1ピクセル前後になり消える)。
    そのため矢印の長さは「はっきり長い/短い」の対比だけにし、**「矢印の長さは、正確な比ではありません」と注記を描き込む**。あわせて本文96行目の
    「雨つぶは、雲つぶの何百倍も速い」を添え、本当の差がもっと大きいことを文字で示す。
  - **イラスト2は、つぶの大きさ・矢印の長さとも正確な比で描けない**(雨つぶを雲つぶの百倍の直径にすると、コマに入らない)。そのため
    大小の**順番**(雲つぶ<くっついて大きくなったつぶ<雨つぶ)と、矢印の長短の**関係**だけを守り、**「つぶの大きさや矢印の長さは、正確な比ではありません」と注記を描き込む。**
    正確な大きさの比は直前のイラスト1で示しているので、2枚で役割を分けている。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネル(空と雲の絵)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・手・顔・目も含む)。雲・つぶに顔を描かない(擬人化しない。科学の図として描く)。
- **雷・大雨・嵐・黒い雲・灰色の雲・洪水など、怖い天気の表現は描かない。**カバーの雲は晴れた日の積雲(白っぽいクリーム)にし、雨・稲妻を出さない。
  本文148〜152行目の積乱雲・ひょうの話は絵にしない。
- **空の青はパレットに無いので使わない。**空は淡ティール(カバー)かクリーム(イラスト)で表す。雲を白・灰色にせず、クリームで塗る。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数値は、イラスト1の「直径0.01〜0.02mmほど」(本文56行目)、「直径1〜2mmほど」(本文60行目)、
  「100倍ほど」(本文62行目)、「1秒に1cmほど」「直径0.02mmほど」(本文94行目)、「1秒に数m」(本文96行目)だけ。
  「500トン」「50万kg」「0.5g」「1km」「1立方メートル」「10億」「1円玉」「1L」「50万本」「100万倍」「100万個」「50〜100個」「1分」「60cm」「8分の1」、
  機関名(USGS・アメリカ地質調査所・気象庁)、「積雲」「積乱雲」「入道雲」「ひょう」「雪」「水蒸気」「雲粒」は**画像には入れない**。
- イラスト1の数字ラベルは本文と一字一句合わせる。📎マーカー(98行目)は「直径0.01〜0.02mm」「直径1〜2mm」と「ほど」を省いているが、
  本文56・60行目は「ほど」付きなので、**本文に合わせて「ほど」を付ける**。波ダッシュは本文と同じ「〜」(U+301C)。「mm」「cm」「m」は半角の小文字で描く(「ミリ」「㎜」「㎝」にしない)。
- 雲つぶの落ちる速さ「1秒に1cmほど」は、本文94行目では「直径0.02mmほどの雲つぶでも」の値で、これより小さい雲つぶはさらにゆっくり落ちる(本文222行目の注記)。
  「直径0.01〜0.02mmほど」のラベルの真下に「1秒に1cmほど」だけを置くと、0.01mmのつぶも1cmで落ちると読めるため、**「直径0.02mmほどのつぶで」を小さく添える。**
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、水のつぶ=淡ティール+ダークブラウンの線(イラスト1の雲つぶの点だけはディープティールの塗り)、
  落ちる矢印=テラコッタオレンジ、上昇気流の矢印=ディープティール、カバーの空=淡ティール、カバーの雲=クリーム、線・文字=ダークブラウン。
  空色・青・白・灰色・黒・黄色・グラデーション・光のぼかしなど新しい色は使わない。
- 太陽・虹・鳥・飛行機(本文22行目に出てくるが描かない)・建物・傘・やかん(本文48行目の湯気のたとえ。描かない)・温度計・氷の結晶・雪の結晶など、指定していないものは描かない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/kumo-ochinai.png`、1280×670) | ✅ 生成済み(2026-12-13)。画像編集なし(生成画像が1280×670)。タイトル5行・一字一句一致、雲はクリーム1つ、パネルは淡ティールを確認 |
| 解説イラスト1(`illustrations/kumo-ochinai-01.png`、雲つぶと雨つぶの大きさ比べ〈正確な比〉と、落ちる速さの矢印の対比) | ✅ 生成済み(2026-12-13)。生成画像の雲つぶの点が直径約17ピクセル(雨つぶ259ピクセルの約15分の1)で比が合わなかったため、PIL で点を消して直径約2.7ピクセル(縮小後の雨つぶ約270ピクセルの百分の一)のディープティールの点を、雨つぶの最下点と同じ高さに描き直した。1152×864を1200×900に縮小 |
| 解説イラスト2(`illustrations/kumo-ochinai-02.png`、上昇気流が雲つぶをささえる → ぶつかってくっつき大きくなる → ささえきれずに雨として落ちる、の3コマ) | ✅ 生成済み(2026-12-13)。生成画像では3コマ目の雨つぶの矢印が上昇気流の矢印の約1.1倍しかなく「はっきり長い」になっていなかったため、PIL で矢印の軸を伸ばし、雨つぶのすぐ下から始めて約1.36倍にした(矢じり・太さ・色は元のまま。最初の編集で雨つぶの円の下側を切ってしまったため、Opus QA 1回目の指摘で元画像から作り直した)。つぶは1コマ目5個(プロンプトの指定は6個)・2コマ目5個・3コマ目3個の計13個で、13個すべてに下向きの矢印があり、上昇気流は3コマとも同じことを確認(当初「14個」と記録したのは数え違い。拡大して数え直して訂正)。1344×756を1200×675に縮小 |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and lengths must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as sky blue, blue, white, gray, black, yellow or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The sky is never blue: wherever sky appears, it is flat light teal or flat cream. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no thunderclouds, no lightning, no heavy rain, no storms, no dark or gray clouds and no floods. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never give a cloud, a drop or any other thing a face. Whenever a whole cloud appears, draw it as one puffy cumulus cloud with a flat bottom and rounded bumps on top, filled with flat cream and outlined in dark brown, with no face, no gray or dark parts, and no rain, drops or lightning coming out of it. Whenever water drops appear, draw each drop as a simple true round circle, never as a teardrop shape with a pointed top; water drops are filled with light teal and outlined in dark brown, unless this prompt says otherwise. Water vapor is invisible, so never draw steam, mist, fog, smoke-like wisps, wavy vapor lines or puffs that stand for water vapor, and never label anything as water vapor. Do not draw ice crystals, snowflakes, hail, the Sun, rainbows, birds, airplanes, buildings, umbrellas, kettles, thermometers, measuring instruments or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景=クリーム、カバーの空(パネル)=淡ティール、カバーの雲=クリーム+ダークブラウンの線、
水のつぶ(雨つぶ・雲つぶ)=淡ティール+ダークブラウンの線(つやはクリームの小さな弧)、イラスト1の雲つぶの点=ディープティールの塗り(小さすぎて線を付けられないため)、
落ちる矢印=テラコッタオレンジ+ダークブラウンの線、上昇気流の矢印=ディープティール+ダークブラウンの線、
イラスト2のコマ=クリーム地+ダークブラウンの線、ぶつかった印の短い線・コマの間の矢印・引き出し線・寸法線・文字=ダークブラウン。

---

## 1. 記事カバー(`covers/kumo-ochinai.png`, 1280×670)

本文冒頭のフック(わたあめみたいにふわふわで軽そうに見える雲に、何百トンもの水がつまっている。本文4〜14行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側に淡ティールの空のパネルと、もくもくした積雲1つ**の左右レイアウトにする。

**注意**:
- 空は淡ティールのパネルで表す(空色・青は使わない)。雲はクリームの塗り+ダークブラウンの線。灰色の影・黒い雲にしない。
- 雲は晴れた日の積雲(底が平らで、上がもくもく)。たて・よこがほぼ同じくらいの形にする(本文20行目の「たて・よこ・高さがそれぞれ1kmほど」の雲のイメージ。数値は描かない)。
  入道雲(積乱雲)のように極端に背が高い形・かなとこ形にしない(雷雨を連想させるため)。
- 雨・つぶ・矢印・稲妻を雲から出さない(タイトルの「ゆっくり落ちている」を矢印で描くと、雨が降っている絵と誤読されるため。仕組みはイラスト1・2で示す)。
- 人物・顔・太陽・鳥・飛行機・地面・建物は描かない。タイトル以外の文字・数字は入れない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline, like a window looking out at the sky. This light teal is the color of the sky in this picture; do not use any blue. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, draw exactly one large puffy cumulus cloud, centered horizontally in the panel and placed a little above the middle of the panel. Its width is about three quarters of the panel's width, and it is about as tall as it is wide. Its bottom edge is flat and straight, and its top is made of several big rounded bumps piled up like cotton candy, with smaller rounded bumps on its left and right sides. The cloud is filled with flat cream (#fbf3e4) and outlined in a thick dark brown line, with a few short curved dark brown lines inside it to show the bumps. It is a calm, fair-weather cloud: it is not a tall thundercloud, it has no flat anvil top, no face, no gray or dark parts and no shading in other colors, and nothing comes out of it: no rain, no drops, no lightning and no arrows. Below the cloud, the rest of the panel is empty light teal sky. Do not draw any other clouds, ground, hills, the Sun, birds, airplanes, buildings, people or labels in the panel.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
雲はなぜ空から
落ちてこないの?
何百トンもの
水のつぶが、実は
「ゆっくり落ちている」
The full title is 「雲はなぜ空から落ちてこないの? 何百トンもの水のつぶが、実は「ゆっくり落ちている」」 and every character must match it exactly, with no characters added, removed or changed. The fifth line is wrapped in one pair of Japanese corner brackets 「」, and both brackets must be drawn. The small っ in ゆっくり must be drawn small. The question mark may be drawn either narrow or full width. Choose a font size so that the longest line, the fifth line with eleven characters including the two brackets, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the cloud must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and lengths must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as sky blue, blue, white, gray, black, yellow or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The sky is never blue: wherever sky appears, it is flat light teal or flat cream. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no thunderclouds, no lightning, no heavy rain, no storms, no dark or gray clouds and no floods. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never give a cloud, a drop or any other thing a face. Whenever a whole cloud appears, draw it as one puffy cumulus cloud with a flat bottom and rounded bumps on top, filled with flat cream and outlined in dark brown, with no face, no gray or dark parts, and no rain, drops or lightning coming out of it. Whenever water drops appear, draw each drop as a simple true round circle, never as a teardrop shape with a pointed top; water drops are filled with light teal and outlined in dark brown, unless this prompt says otherwise. Water vapor is invisible, so never draw steam, mist, fog, smoke-like wisps, wavy vapor lines or puffs that stand for water vapor, and never label anything as water vapor. Do not draw ice crystals, snowflakes, hail, the Sun, rainbows, birds, airplanes, buildings, umbrellas, kettles, thermometers, measuring instruments or anything else that this prompt does not ask for. In this image, do not draw any water drops at all.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(雲はなぜ空から/落ちてこないの?/何百トンもの/水のつぶが、実は/「ゆっくり落ちている」)で、文字が窮屈になっていないか。
- タイトルの文言が確定タイトルと一字一句一致しているか(「雲」「落」「何百」「実」の字形崩れ、「ゆっくり」の小さい「っ」が大きい「つ」になっていないか、
  「トン」の「ト」「ン」の崩れ、かぎかっこ「」の欠落・片方だけ、「つぶ」の濁点の欠落に特に注意)。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。雲がパネルからはみ出していないか。
- **雲の描き方(最重要)**: 底が平らで上がもくもくした積雲が**1つだけ**か。クリームの塗りで、白・灰色・黒の部分や影が無いか。
  背の高い入道雲・かなとこ形・黒い雨雲になっていないか。雨・つぶ・稲妻・矢印が雲から出ていないか。顔が描かれていないか。
- **空の色(最重要)**: パネルが淡ティールで、空色・青・グラデーションになっていないか。
- 太陽・鳥・飛行機・地面・人物が描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- 配色がパレットから外れていて再生成でも直らない場合は、パネル内を PIL で描き直す(淡ティールのパネル+クリームの積雲。積雲は円を重ねた輪郭で描き、底を水平に切る)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉)。

---

## 2. 解説イラスト1: 雲つぶと雨つぶの大きさ比べと、落ちる速さ(`illustrations/kumo-ochinai-01.png`)

本文該当箇所: 98行目の📎(「小さなつぶほど、ゆっくり落ちる」節の末尾)。マーカーの文言:
「雲つぶ(直径0.01〜0.02mm)と雨つぶ(直径1〜2mm)の大きさ比べ。雲つぶは1秒に1cmほど、雨つぶは1秒に数mで落ちる様子を矢印の長さで対比」

本文との対応:
- 大きさ: 雲つぶの直径は0.01〜0.02mmほど(本文56行目)、雨つぶの直径は1〜2mmほど(本文60行目)、直径でくらべると雨つぶは雲つぶの100倍ほど(本文62行目)。
  1つぶだけでは目で見ることはできない(本文58行目)。
- 落ちる速さ: 直径0.02mmほどの雲つぶでも1秒に1cmほど(本文94行目)、雨つぶは1秒に数m・雲つぶの何百倍も速い(本文96行目)。
- この図は、**動いていない空気の中を落ちる速さ**の比較(本文66〜96行目)。上昇気流は次の節(本文100行目〜)の話なので、この図には描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **大きさの比(最重要)**: 雲つぶの点の直径は、雨つぶの円の直径の**ちょうど百分の一**。雨つぶの円を画像の高さの三分の一ほどにする
  (1200×900 で約300ピクセル → 点は約3ピクセル)。点を見やすく大きくしない・輪で囲まない。ラベルから点の手前まで細い線を伸ばして、場所だけ示す。
  ラベルの範囲(0.01〜0.02mm と 1〜2mm)から計算すると、比は50〜200倍の幅がありうる。図は本文62行目の「100倍ほど」に合わせ、百分の一を狙う。
- **落ちる矢印は両方とも下向き**(雲つぶも、ちゃんと落ちている。本文102行目「雲つぶは、ゆっくりですが、ちゃんと落ちています」)。雲つぶの矢印を省かない。
- 矢印の長さは正確な比で描けないため、「矢印の長さは、正確な比ではありません」を描き込む(冒頭の決定事項)。2本の矢印は同じ高さから始め、太さをそろえ、長さだけを変える。
- 雨つぶは本当の円で描く(涙形にしない)。雨つぶの円の中に、直径を示す細い寸法線を1本だけ引く(「直径」の意味を目で見せるため。本文56行目「つぶのはしからはしまでの長さ」)。
- 上昇気流・雲の形・水蒸気・ものさし・ほこり・自転車(本文の別のたとえ)は描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture for children comparing a cloud droplet and a raindrop, not a technical chart: there are no axes, no grids, no rulers, no scales and no tick marks anywhere, except the one short measurement line across the raindrop described below. This picture shows drops falling through still air, so do not draw any wind, any upward arrows or any cloud shapes.

At the very top of the image, centered, write the sentence 「直径でくらべると、雨つぶは雲つぶの100倍ほど」 in dark brown.

Below this sentence, the image is divided into a left column and a right column of the same width, with no frame and no dividing line between them. Near the top of the left column, centered in the column, write 「雲つぶ」 in bold, and just below it write 「直径0.01〜0.02mmほど」 in smaller text. Near the top of the right column, at the same height, centered in the column, write 「雨つぶ」 in bold, and just below it write 「直径1〜2mmほど」 in smaller text.

In the right column, below its labels, draw the raindrop as one large true round circle, centered in the column, with a diameter of about one third of the image height. It is filled with light teal (#92b5ab), outlined in dark brown, and has one small curved cream highlight near its upper left. It is a round circle, not a teardrop shape with a pointed top. Across the middle of this circle, from its left edge exactly to its right edge, draw one thin straight horizontal dark brown measurement line with short end ticks, showing its diameter.

In the left column, draw the cloud droplet as one tiny solid deep teal (#3a6960) dot, centered in the column, at exactly the same height as the lowest point of the raindrop circle. Its diameter is exactly one hundredth of the raindrop circle's diameter, so it is only a tiny speck. Do not enlarge it to make it easier to see, because its tiny size is the point of this picture. To help the reader find it, draw one thin straight dark brown line that starts just below the label 「直径0.01〜0.02mmほど」 and goes straight down, ending a little above the dot without touching it. Do not draw any circle, ring, frame, bubble or magnifying glass around the dot, and do not draw any other dots in the left column.

Just below the lowest point of the raindrop circle, draw two downward arrows that both start at exactly the same height, one in each column. Both arrows are terracotta orange (#e08454) with a dark brown outline, both have exactly the same width, and both point straight down. The left arrow is directly below the tiny dot and is very short, about one twentieth of the image height. The right arrow is directly below the center of the raindrop and is long, about one quarter of the image height, so it is about five times as long as the left arrow.

To the right of the short left arrow, write three lines of text, left-aligned: first 「落ちる速さ」 in small text, then 「1秒に1cmほど」 in bold, then 「直径0.02mmほどのつぶで」 in small text. To the right of the long right arrow, near its upper part, write two lines of text, left-aligned: first 「落ちる速さ」 in small text, then 「1秒に数m」 in bold.

At the bottom of the image, below the long arrow, centered across the whole image, write 「雨つぶは、雲つぶの何百倍も速い」 in bold, and just below it write 「矢印の長さは、正確な比ではありません」 in small text.

Keep a clear empty margin above the top sentence, below the bottom text and at the left and right edges, about one twentieth of the image height, so that no text, circle or arrow touches or is cut off by the edges. Labels must not overlap the raindrop, the dot or the arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and lengths must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as sky blue, blue, white, gray, black, yellow or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The sky is never blue: wherever sky appears, it is flat light teal or flat cream. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no thunderclouds, no lightning, no heavy rain, no storms, no dark or gray clouds and no floods. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never give a cloud, a drop or any other thing a face. Whenever a whole cloud appears, draw it as one puffy cumulus cloud with a flat bottom and rounded bumps on top, filled with flat cream and outlined in dark brown, with no face, no gray or dark parts, and no rain, drops or lightning coming out of it. Whenever water drops appear, draw each drop as a simple true round circle, never as a teardrop shape with a pointed top; water drops are filled with light teal and outlined in dark brown, unless this prompt says otherwise. Water vapor is invisible, so never draw steam, mist, fog, smoke-like wisps, wavy vapor lines or puffs that stand for water vapor, and never label anything as water vapor. Do not draw ice crystals, snowflakes, hail, the Sun, rainbows, birds, airplanes, buildings, umbrellas, kettles, thermometers, measuring instruments or anything else that this prompt does not ask for. In this image, do not draw any cloud at all, and the only drops are the one raindrop and the one tiny dot described above.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences: 「直径でくらべると、雨つぶは雲つぶの100倍ほど」「雲つぶ」「直径0.01〜0.02mmほど」「雨つぶ」「直径1〜2mmほど」「1秒に1cmほど」「直径0.02mmほどのつぶで」「1秒に数m」「雨つぶは、雲つぶの何百倍も速い」「矢印の長さは、正確な比ではありません」, each written exactly once, and 「落ちる速さ」, written exactly twice, once beside each arrow. The only numbers allowed are 100, 0.01, 0.02, 1 and 2, exactly where they appear in these words, and the only Latin letters allowed are the lowercase m and c in the units mm, cm and m. Do not draw any other numbers, such as weights, volumes, times, percentages or arrow lengths, and do not draw any other text, letters, English words, units, symbols used as text or color codes anywhere in the image. The arrows, the measurement line and the pointer line are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **大きさの比(最重要)**: 雨つぶの円の直径 ÷ 雲つぶの点の直径が**およそ100**か。点は数ピクセルで測りにくいので、拡大して点の幅をピクセルで数える。
  目安は70〜140。**50未満(点が雨つぶの五十分の一より大きい)なら不採用**(ラベルの範囲から考えても大きすぎる)。
  点が大きすぎる・輪や虫めがねで囲まれている・点が複数ある場合は、再生成するか、**PIL で点だけを描き直す**
  (元の点と囲みをクリームで塗りつぶし、雨つぶの円の直径をコードで測って、その百分の一の直径のディープティールの円を、雨つぶの最下点と同じ高さに描く)。
- 雨つぶが**本当の円**か(涙形・上がとがった形・横長の楕円になっていないか)。寸法線が円の左端から右端までの水平線か。
- **矢印の向きと長さ(最重要)**: 2本とも**下向き**で、同じ高さから始まり、同じ太さか。雲つぶの矢印が省かれていないか(省かれていると「雲つぶは浮いている」と読めてしまう)。
  雨つぶの矢印が雲つぶの矢印よりはっきり長いか。上向きの矢印・風・雲が描かれていないか。
- **注記が描かれているか(最重要)**: 「矢印の長さは、正確な比ではありません」が欠けていると、「何百倍」と矢印の長さ(約5倍)が食い違って見えるので不採用。
- ラベルの対応: 左=雲つぶ/直径0.01〜0.02mmほど/落ちる速さ・1秒に1cmほど・直径0.02mmほどのつぶで、右=雨つぶ/直径1〜2mmほど/落ちる速さ・1秒に数m。
  左右の取り違え(雲つぶに「1〜2mm」等)が無いか。
- 数字ラベルが本文と一字一句一致しているか:「0.01〜0.02mm」が「0.1〜0.2mm」「0.01-0.02mm」「1〜2mm」等に、「100倍」が「10倍」「1000倍」に、
  「1cm」が「1mm」「10cm」に、「数m」が「数mm」「数cm」に化けていないか。「〜」が「-」「~」に、「mm」「cm」が「㎜」「㎝」「ミリ」「センチ」「MM」になっていないか。
  「ほど」の欠落が無いか。
- 文字(雲つぶ/雨つぶ/直径/落ちる速さ/何百倍/正確な比ではありません)が崩れていないか(「径」「速」「確」「比」の字形、「つぶ」の濁点に注意)、端で切れていないか。
  数字・英字(m と c 以外)・色コードが紛れ込んでいないか。
- 人物・顔・雲・ものさし・ほこり・水蒸気の筋が描かれていないか。空色・白・灰色が使われていないか。
- **大きさの比・矢印の向き・ラベルのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (この図は円2つ・矢印2本・寸法線・文字だけなので、座標計算で正確に描ける。雨つぶの直径を約300ピクセル、点の直径をその百分の一〈約3ピクセル〉にする。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 3. 解説イラスト2: 上昇気流がささえる → ぶつかってくっつく → ささえきれずに雨になる(`illustrations/kumo-ochinai-02.png`)

本文該当箇所: 132行目の📎(「つぶがくっつくと、雨になる」節の、「大きくなりすぎると、上向きの風ではささえきれません。」の段落の直後)。マーカーの文言:
「上昇気流が小さな雲つぶをささえる → 雲つぶ同士がぶつかってくっつき大きくなる → 上昇気流でささえきれなくなり雨として落ちる、の流れ図」

本文との対応:
- 1コマ目: 雲つぶはゆっくり落ちている(本文102行目)。上向きの空気の流れ=上昇気流(本文104行目)。上向きの風に運ばれて、空にとどまっている(本文116行目)。
  「とてもゆっくり落ちながら、下からささえられている」(本文118行目)。
- 2コマ目: 雲つぶ同士がぶつかってくっつく(本文122行目)。くっつくと少し大きくなり、落ちる速さも少し速くなる(本文124行目)。
  まわりのゆっくり落ちる小さなつぶに追いついて、またぶつかる(本文126行目)。
- 3コマ目: 大きくなりすぎると上向きの風ではささえきれない。こうして落ちてきたものが雨(本文130行目)。
- 本文132〜134行目(雨が降ると上空の乾いた空気が入りこみ、雲が消えることがある)は、マーカーの範囲外なので描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **すべてのつぶに下向きのテラコッタの矢印**を付ける(つぶは空気に対していつも落ちている。矢印の無い「浮いたつぶ」・上向きの矢印を持つつぶを描かない)。
- **上昇気流の矢印は上向き・ディープティールで、3コマとも同じ大きさ・同じ位置**(風は変わらず、変わるのはつぶの大きさだけ)。
- 矢印の長さの関係(エスカレーターのたとえと同じ):
  - 1コマ目の雲つぶの矢印=上昇気流の矢印の約五分の一(風の方がずっと速い → とどまる)
  - 2コマ目の大きくなったつぶの矢印=約五分の二(少し速くなるが、まだ風の方が速い)
  - 3コマ目の雨つぶの矢印=約一・五倍(つぶの方が速い → ささえきれずに落ちる)
- 2コマ目は、**大きくなったつぶが上、小さなつぶがその真下**でふれ合う配置にする(大きいつぶの方が速く落ちて、下の小さなつぶに追いつく。本文126行目)。
  小さなつぶが下から大きいつぶに飛び込むような配置にしない。
- 大きさの順番は 雲つぶ<大きくなったつぶ<雨つぶ。正確な比では描けないため、「つぶの大きさや矢印の長さは、正確な比ではありません」を描き込む(冒頭の決定事項)。
- 雲は「水蒸気」ではなく、ひとつひとつ分かれた水のつぶとして描く。コマの中に湯気・もや・波線を描かない。氷のつぶ・雪・ひょう(本文138行目〜の話)は描かない。
- コマの番号(①②③・1〜3)は描かない(コマの間の矢印で順番を示す)。数字は1つも描かない。

```
A wide horizontal landscape illustration with a sixteen to nine aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, in three steps from left to right, how raindrops are made inside a cloud. It is not a technical chart: there are no axes, no grids, no scales, no tick marks, no step numbers and no numbers anywhere.

At the very top of the image, centered, write 「雲の中のようす」 in bold dark brown.

Below this title, draw three frames of exactly the same size, side by side and evenly spaced, each a rounded rectangle a little taller than it is wide, with a cream fill and a dark brown outline. Between each pair of neighboring frames, draw one dark brown arrow pointing right, to show the order from left to right. Below each frame, centered on it, write its caption in two lines in dark brown.

Every frame shows the same upward wind in the same way: two wide deep teal (#3a6960) arrows with a dark brown outline, pointing straight up, one in the left part and one in the right part of the frame, each starting at the bottom edge of the frame and reaching up to about one third of the frame's height. These two wind arrows are exactly the same size, shape and position in all three frames, because the upward wind does not change. There is a clear empty space between the two wind arrows in the middle of each frame. In the first frame only, write the small label 「上昇気流」 in the empty space between the two wind arrows.

Every drop in this image is slowly falling through the air, so every single drop has its own small terracotta orange (#e08454) arrow with a dark brown outline, pointing straight down and starting just below the drop. No drop is drawn without a down arrow, no drop has an arrow pointing up, and no drop overlaps a wind arrow. All drops are true round circles filled with light teal (#92b5ab) and outlined in dark brown; none of them is a teardrop shape. The drops are separate from each other unless this prompt says they touch.

In the first frame, in the upper two thirds of the frame, draw six small cloud droplets, all exactly the same size, each about one fifteenth of the frame's width in diameter, spread out evenly and not touching each other. The down arrow of each cloud droplet is very short, about one fifth as long as a wind arrow, so the wind arrows are clearly much longer. Write the small label 「雲つぶ」 near the upper left of the frame, with one thin dark brown line from the label to one of the droplets. Next to one droplet in the middle of the frame, write the small label 「ゆっくり落ちる」 just to the right of its short down arrow. The caption below the first frame is 「上昇気流が、」 on the first line and 「雲つぶをささえる」 on the second line.

In the second frame, in the upper two thirds of the frame, draw one bigger drop near the middle, about one and a half times the diameter of the small cloud droplets. Its down arrow is longer than the arrows of the small droplets, about two fifths as long as a wind arrow, but still clearly shorter than the wind arrows. Directly below this bigger drop and slightly to its left, draw one small cloud droplet, the same size as in the first frame, that touches the lower left edge of the bigger drop, with three tiny short dark brown lines around the point where they touch, showing that the bigger drop has caught up with it and bumped into it. Draw three more small cloud droplets elsewhere in the upper part of the frame, not touching anything. Every small droplet in this frame, including the one that is touching, has its own very short down arrow, the same as in the first frame. The caption below the second frame is 「ぶつかって、くっついて」 on the first line and 「大きくなる」 on the second line.

In the third frame, near the top of the frame and centered horizontally, draw one big raindrop, about four times the diameter of the small cloud droplets, a true round circle with one small curved cream highlight. Its down arrow is long: it starts just below the raindrop and goes straight down through the empty space between the two wind arrows, ending a little above the bottom edge of the frame, and it is clearly longer than the wind arrows, about one and a half times as long. Write the small label 「雨つぶ」 to the left of the raindrop, with one thin dark brown line from the label to the raindrop. In the upper left and upper right corners of the frame, draw two small cloud droplets, the same size as in the first frame, each with its own very short down arrow. The caption below the third frame is 「ささえきれずに、」 on the first line and 「雨として落ちる」 on the second line.

Below the three captions, centered across the whole image, write 「つぶの大きさや矢印の長さは、正確な比ではありません」 in small dark brown text.

Keep a clear empty margin above the title, below the bottom note and at the left and right edges, about one twentieth of the image height, so that no text, frame, drop or arrow touches or is cut off by the edges. Labels must not overlap the drops or the arrows, and every drop and arrow stays completely inside its frame.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism and no perspective. Circles must be truly round, straight lines must be truly straight, and all sizes and lengths must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as sky blue, blue, white, gray, black, yellow or pink, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The sky is never blue: wherever sky appears, it is flat light teal or flat cream. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary or dangerous: no thunderclouds, no lightning, no heavy rain, no storms, no dark or gray clouds and no floods. Do not draw any people, human faces, eyes, hands or human bodies anywhere in the image, and never give a cloud, a drop or any other thing a face. Whenever a whole cloud appears, draw it as one puffy cumulus cloud with a flat bottom and rounded bumps on top, filled with flat cream and outlined in dark brown, with no face, no gray or dark parts, and no rain, drops or lightning coming out of it. Whenever water drops appear, draw each drop as a simple true round circle, never as a teardrop shape with a pointed top; water drops are filled with light teal and outlined in dark brown, unless this prompt says otherwise. Water vapor is invisible, so never draw steam, mist, fog, smoke-like wisps, wavy vapor lines or puffs that stand for water vapor, and never label anything as water vapor. Do not draw ice crystals, snowflakes, hail, the Sun, rainbows, birds, airplanes, buildings, umbrellas, kettles, thermometers, measuring instruments or anything else that this prompt does not ask for. In this image, do not draw a whole cloud shape around or behind the frames; the frames show the inside of a cloud.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「雲の中のようす」「上昇気流」「雲つぶ」「ゆっくり落ちる」「上昇気流が、」「雲つぶをささえる」「ぶつかって、くっついて」「大きくなる」「ささえきれずに、」「雨として落ちる」「雨つぶ」「つぶの大きさや矢印の長さは、正確な比ではありません」. Do not draw any numbers, step numbers, circled numbers, units, other text, letters, English words, symbols used as text or color codes anywhere in the image. The arrows, the bump lines and the pointer lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **矢印の向き(最重要)**: 上昇気流の矢印が3コマとも**上向き・ディープティール**、つぶの矢印がすべて**下向き・テラコッタ**か。色と向きの取り違え(上向きのテラコッタ、下向きのティール)が無いか。
- **すべてのつぶに下向きの矢印があるか(最重要)**: 矢印の無いつぶがあると「雲つぶは浮いている」と読めてしまう(本文118行目「ただ浮いているわけではありません」と矛盾)。
  1コマ目6つ・2コマ目5つ(大きいつぶ1+小さいつぶ4)・3コマ目3つ(雨つぶ1+小さいつぶ2)の、合計14本の下向きの矢印があるか。上向きの矢印を持つつぶ・上に飛んでいくつぶが無いか。
- **矢印の長さの関係(最重要)**: 1コマ目の雲つぶの矢印が上昇気流の矢印より**ずっと短い**か。2コマ目の大きくなったつぶの矢印が、小さなつぶより長く、上昇気流よりは短いか。
  3コマ目の雨つぶの矢印が上昇気流の矢印より**はっきり長い**か。この関係が逆になっている(雲つぶの矢印が風より長い、雨つぶの矢印が風より短い)と仕組みと矛盾するので不採用。
- **上昇気流が3コマとも同じか(最重要)**: 3コマ目だけ風の矢印が小さい・細い・無いと「風が弱まったから落ちた」と読めてしまうので不採用。
- **大きさの順番**: 雲つぶ<2コマ目の大きくなったつぶ<雨つぶになっているか。小さな雲つぶの大きさが3コマでそろっているか。
- 2コマ目で、大きくなったつぶが**上**、ぶつかる小さなつぶがその**下**にあり、ふれ合っているか(小さなつぶが上から落ちてきて大きいつぶに当たる配置になっていないか)。
- つぶが本当の円か(涙形・とがった形になっていないか)。コマの中に湯気・もや・波線・雲の形・氷の結晶・雪・ひょうが描かれていないか。
- 注記「つぶの大きさや矢印の長さは、正確な比ではありません」が描かれているか。
- キャプションの対応: 1コマ目=上昇気流が、/雲つぶをささえる、2コマ目=ぶつかって、くっついて/大きくなる、3コマ目=ささえきれずに、/雨として落ちる。順番の取り違えが無いか。
- 12個の文字(雲の中のようす/上昇気流/雲つぶ/ゆっくり落ちる/上昇気流が、/雲つぶをささえる/ぶつかって、くっついて/大きくなる/ささえきれずに、/雨として落ちる/雨つぶ/つぶの大きさや矢印の長さは、正確な比ではありません)が崩れていないか
  (「昇」「気流」「矢印」「確」の字形、「ぶつかって」「くっついて」の小さい「っ」、「つぶ」「ぶつ」の濁点に注意)、端で切れていないか。数字・コマ番号・英字・色コードが紛れ込んでいないか。
- 人物・顔・稲妻・黒い雲・大雨が描かれていないか。空色・白・灰色が使われていないか。
- **矢印の向き・本数・長さの関係・上昇気流の一致のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (コマ・円・矢印は座標計算で正確に描け、矢印の長さの関係〈雲つぶ=風の五分の一、大きくなったつぶ=五分の二、雨つぶ=一・五倍〉もコードで指定できる。
  文字は IPAゴシックで描く。配色・文字・配置はこの指示に合わせる)。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは1280×670pxにリサイズ、解説イラスト1は1200×900px(4:3)、解説イラスト2は横1200px前後(16:9、1200×675px)にリサイズ
  ```bash
  python3 -c "from PIL import Image;print(Image.open('covers/kumo-ochinai.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kumo-ochinai-01.png').size)"
  python3 -c "from PIL import Image;print(Image.open('illustrations/kumo-ochinai-02.png').size)"
  ```
- [ ] リサイズは縦横比を保つ(生成画像の比が指定とずれている場合は、上下か左右を少しだけ切り落としてから縮小する。引き伸ばすと円が楕円になるため)
- [ ] **イラスト1は縮小後に大きさの比を測り直す**(縮小で雲つぶの点がにじんで消えたり、大きくなったりしていないか。消えた・大きくなった場合は、縮小後の画像に PIL で点を描き直す)
- [ ] 日本語テキスト(タイトル・ラベル・注記とも)が崩れていないか拡大して確認(小さい「っ」、「つぶ」の濁点、「雲」「径」「昇」「確」の字形)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「雲はなぜ空から落ちてこないの? 何百トンもの水のつぶが、実は「ゆっくり落ちている」」・41字。かぎかっこ1組)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、雲がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「cumulus」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **イラスト1: 雨つぶの直径 ÷ 雲つぶの点の直径がおよそ100(目安70〜140、50未満は不採用)か。点を輪・虫めがねで囲んでいないか(最重要)**
- [ ] **イラスト1: 2本の矢印がどちらも下向きで、雲つぶの矢印も描かれているか。「矢印の長さは、正確な比ではありません」の注記があるか(最重要)**
- [ ] イラスト1: 数字ラベルが本文と一字一句一致しているか(「直径0.01〜0.02mmほど」「直径1〜2mmほど」「100倍ほど」「1秒に1cmほど」「直径0.02mmほどのつぶで」「1秒に数m」「何百倍」)。左右の取り違えが無いか
- [ ] **イラスト2: すべてのつぶ(14個)に下向きのテラコッタの矢印があり、上昇気流の矢印は3コマとも同じ上向きのディープティールか。矢印の長さの関係(雲つぶ<風、大きくなったつぶ<風、雨つぶ>風)が守られているか(最重要)**
- [ ] イラスト2: 大きさの順番(雲つぶ<大きくなったつぶ<雨つぶ)と、「つぶの大きさや矢印の長さは、正確な比ではありません」の注記があるか
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1・2は図全体、イラスト1の点だけの修正も可、カバーはタイトルの焼き込みかパネル内)
- [ ] 全画像共通: つぶが本当の円か(涙形になっていないか)。湯気・もや・波線など水蒸気を表す描写や「水蒸気」の文字が無いか
- [ ] 全画像共通: 人物・顔(雲・つぶの顔を含む)・稲妻・黒い雲・灰色の雲・大雨・嵐が描かれていないか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内に収まっているか確認(空が空色・青、雲が白・灰色になっていないか)
- [ ] 本文にない具体的な数値・固有名詞(500トン・50万kg・0.5g・1km・10億・1円玉・1L・100万倍・100万個・1分・60cm・USGS・気象庁・積雲・積乱雲・ひょう・雪・水蒸気等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「何百トン」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/kumo-ochinai.png` /
`illustrations/kumo-ochinai-01.png`(雲つぶと雨つぶの大きさ比べ〈正確な比〉と、落ちる速さの矢印の対比)/
`illustrations/kumo-ochinai-02.png`(上昇気流が雲つぶをささえる → ぶつかってくっつき大きくなる → ささえきれずに雨として落ちる、の3コマ)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/kumo-ochinai-01.png` … `articles/kumo-ochinai.md` 98行目の📎(「小さなつぶほど、ゆっくり落ちる」節の末尾、「雨つぶは、1秒に数mの速さで落ちてきます。雲つぶの何百倍も速いのです。」の直後)
- `illustrations/kumo-ochinai-02.png` … `articles/kumo-ochinai.md` 132行目の📎(「つぶがくっつくと、雨になる」節の、「大きくなりすぎると、上向きの風ではささえきれません。」の段落の直後)
