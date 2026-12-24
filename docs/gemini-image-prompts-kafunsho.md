# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(2026-12-24、整形前)の `articles/kafunsho.md` の行番号。
**本文での登場順**: イラスト1(`-01`、見張り役、24行目)→ イラスト2(`-02`、4段階の流れ、44行目)→ イラスト3(`-03`、4つのふだ、74行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「花粉症になる人、ならない人」(`articles/kafunsho.md`)用のカバー1枚と解説イラスト3枚
**確定タイトル**: 「同じ花粉でも、花粉症になる人とならない人がいるのはなぜ? 体の「見張り役」と、まだとけないなぞ」(47字、空白を除くと46字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角。いちばん外のかぎかっこは描かず、「見張り役」のかぎかっこだけ描く)
**用途**: オーナーが Gemini に1つずつ貼り付けて画像を作る。各コードブロックを丸ごと1回コピーすれば足りる(共通の画風は、全部のプロンプトに埋め込み済み)。
**方針**: 文字入り版のみ。イラスト2・3は、Gemini で崩れたときのために PIL の描画スクリプトを付けた。

## この記事で特に守ること

1. **花粉は黄色で描かない(全画像)。**黄色 `#E0B84C` はポインセチアの記事だけの例外。花粉は**テラコッタ `#E08454` の、つるつるの丸いつぶ**にそろえる。スギの木(カバーだけ)はディープティールと陰影色で描く。
2. **花粉を悪者に見せない(全画像)。**本文12〜16行目「花粉は、毒ではない」。顔・目・とげ・でこぼこを禁止した(とげがあると、ウイルスに見える)。
3. **見張り役は、まちがえているだけ(イラスト1)。**怒る・戦う絵にしない。武器は持たせず、手を上げて止める・虫めがねでのぞく・笛を下げる、にした。
   姿は木の人形(こけし型)のような単純なオリジナル。警官・兵士・医師・血液の細胞に見える姿、既存の漫画・アニメ・ゲームに似た姿は不採用。
4. **矢印の順序(イラスト2)。**①→②は右向き、準備→反応は下向き、③→④は右向き。外側の太い矢印はこの3本だけ。
5. **センサー(抗体)の向き(イラスト2)。**「Y」の**足が細胞につき、開いた2本のうでが外を向く**。花粉をとらえるのは、うでの先。逆さまは科学的なまちがいなので不採用。
6. **「準備ができたら、必ず症状が出る」と見せない(イラスト2)。**本文48・52行目のとおり、抗体があっても症状が出ない人がいる。図の中に「準備ができても、ベルが鳴らない人もいる」を入れた。
7. **4つのふだを、まったく同じ大きさ・色・線にする(イラスト3)。**本文70・72行目「どれがどのくらい関わるのか、はっきりした答えは出ていません」。線に矢じりを付けない(「これが原因だ」と読めるため)。
8. **花粉症の人をからかう絵、苦しそうな絵にしない(カバー・イラスト2)。**本文90行目。くしゃみは、目を閉じて無地のハンカチを当てる落ち着いた姿で表す。鼻水・赤い鼻・大口のくしゃみは描かない。
   カバーのもう1人は正面を向かせ、友だちを見て笑っているように見せない。
9. **医療の絵を描かない。**薬・注射・マスク・ティッシュの箱・病院・医師・十字の印を、全プロンプトで禁止した(布は無地のハンカチ1枚だけ)。

**📎マーカーから足した点・変えた点(`writer`/`note-qa` の確認対象)**:
- イラスト1: 図だけ見ても「花粉=悪者」と読まれないように「花粉は、毒ではない」(本文12行目の見出し)を足した。下に「見張り役は免疫、門は体の入口のたとえです」と書いた。**「門=体の入口」は本文に無い言葉**(門はマーカーにある)なので、確認してほしい。
- イラスト2: 「準備ができても、ベルが鳴らない人もいる」(本文52行目)と、「ひし形はヒスタミン。形や大きさは、かんたんにした図です」を足した。①〜④のほかに数字は使わない。
- イラスト3: 各ふだに小さい絵(人のしるし・花粉3つ・家・「?」)を足した。マーカーの「(?)」は字に付けず、絵の「?」にした。上に「ちがいを生む理由は、ひとつではない」(本文56行目の見出し)、下に「どれがどのくらい関わるかは、まだはっきりしていません」(本文70行目)を入れた。
  「生まれつきの体質」に親子の絵は使わない(親のせいに見えるため。本文88行目「だれのせいでもない」)。

**色の使い分け**(ブランドの4色と陰影・淡色だけ。黄色・緑の例外色は使わない):
- 背景・顔・ハンカチ=クリーム `#FBF3E4` / 線・文字・髪=ダークブラウン `#483628`
- 花粉=テラコッタ `#E08454`(この色は花粉だけに使う) / 木の幹・門の扉・ベル・ひし形・屋根=陰影 `#BF673C`
- 見張り役・センサー・スギの葉・子どもの服=ディープティール `#3A6960` / カバーのパネル・細胞・ふだ・門の壁=淡ティール `#92B5AB`

**画像に入れないもの**: 「IgE」「アイジーイー」、「37.0%」「9.7%」などの数値、年、県名・市名・研究機関名、コップの絵(本文76〜86行目)、サル(108行目)、薬や治療の話。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` を流用。作り直さない |
| 記事カバー(`covers/kafunsho.png`、1280×670) | 未生成 |
| 解説イラスト1(`illustrations/kafunsho-01.png`、1200×900。花粉を敵とまちがえる見張り役) | 未生成 |
| 解説イラスト2(`illustrations/kafunsho-02.png`、1200×900。くしゃみが出るまでの4段階) | 未生成 |
| 解説イラスト3(`illustrations/kafunsho-03.png`、1200×900。子どもと、同じ大きさの4つのふだ) | 未生成 |

生成後、下の検品チェックリストで確かめ、Opus QA(`note-qa`)にかけること。

---

## 1. 記事カバー(`covers/kafunsho.png`、1280×670)

左にタイトル、右に淡ティールのパネル。パネルの中に、同じ空気の中にいる子ども2人(本文4行目)と、左右に同じ数の花粉を描く。

**タイトルの改行(5行)**:
```
同じ花粉でも、
花粉症になる人と
ならない人がいるのはなぜ?
体の「見張り役」と、
まだとけないなぞ
```
いちばん長い3行目(13字)が文字の大きさを決める。IPAPゴシックで仮に組むと、60pxで3行目の右端が x=771 になり、パネル(x=825〜)に接しない。
Gemini の字は1字の幅がこれより広いことが多いので、プロンプトでは約51px(画像の高さの13分の1)を目安にした。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

In the lower half of the panel, two children stand side by side, seen from the chest up, facing the front, exactly the same height and the same size, with a small gap between them. They have different simple hairstyles. The child on the left wears deep teal (#3a6960) clothes and gently holds one small plain cream handkerchief over the nose and mouth with both hands; this child's eyes are softly closed, as if politely catching a small sneeze, and the child looks calm, not sick and not in pain. The child on the right wears shadow tone (#bf673c) clothes, has open eyes and a small, quiet, closed-mouth smile, and looks straight ahead, not at the other child. Neither child is larger, brighter or more important than the other.

In the upper half of the panel, exactly in the middle between the two children and behind them, draw one simple Japanese cedar tree: a tall, narrow, rounded cone shape in flat deep teal with a dark brown outline and a short straight trunk in shadow tone. It has no star, no ornaments, no lights, no snow, no flowers and no fruit, so it does not look like a Christmas tree.

Around the tree and above the children, draw exactly eight pollen grains, all exactly the same size, floating gently in the air: exactly four in the left half of the panel and exactly four in the right half, spread in the same way, like a mirror image. Both children are in the very same air with the very same amount of pollen. The grains do not touch the children's faces and are not lined up like fruit on the tree. Do not draw arrows, wind lines, bubbles or labels in the panel, and do not draw a guard or any other character.

On the left side of the image, occupying roughly the left sixty percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
同じ花粉でも、
花粉症になる人と
ならない人がいるのはなぜ?
体の「見張り役」と、
まだとけないなぞ
The full title is 同じ花粉でも、花粉症になる人とならない人がいるのはなぜ? 体の「見張り役」と、まだとけないなぞ and every character must match it exactly, with no characters added, removed or changed. In the fourth line, the Japanese corner brackets 「 and 」 around 見張り役 are part of the title and must be drawn, one opening bracket and one closing bracket; there are no other brackets anywhere, and no brackets around the whole title. The word 花粉 appears twice, first in 花粉 and then in 花粉症. The first line and the fourth line end with the Japanese comma 、 and the last line has no punctuation at the end. The question mark at the end of the third line may be drawn either narrow or full width. All five lines use the same font size. The third line is the longest, with thirteen characters; choose the largest font size at which the third line still fits on one line within the left area without touching the panel, about one thirteenth of the image height. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least five percent of the image width at the left edge. The title and the panel do not overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, counts and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, gold, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Never put corner brackets, quotation marks or a frame around the title or around any other text, unless this prompt says that a bracket is part of the text. Pollen is drawn in one fixed way everywhere: each pollen grain is a plain, smooth, perfectly round small ball in flat terracotta orange with a thin dark brown outline. A pollen grain is never yellow, and it has no face, no eyes, no spikes, no knobs, no horns, no dots, no arms, no legs and no angry or evil look; it must not look like a virus, a germ, a monster, a fruit or a flower. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon children who do not resemble any real person: a cream face with a dark brown outline, two small dark brown eyes, a small simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes without letters or logos. Everyone looks calm. Nobody looks sick, weak, in pain, crying hard, sad, lonely, embarrassed, dirty or ugly, nobody has a red or running nose, nobody points at, laughs at, stares at or moves away from anyone else, and no one is made to look strange or funny. Do not draw the inside of a body, organs, blood, blood vessels, bones, a cutaway of a head or a nose, or realistic cells. Do not draw viruses, germs, monsters, weapons, swords, shields, guns, fighting, explosions, fire, medicine, pills, bottles, syringes, face masks, doctors, nurses, hospitals, clinics, red crosses, tissue boxes, product packages, brand names, logos, flags, signs, posters, books, clocks, calendars, check marks, crosses, prohibition signs, skulls, warning signs, or anything else that this prompt does not ask for. In this image, there are exactly two children, one cedar tree, one plain handkerchief and eight pollen grains.

The only text allowed in the image is the Japanese title above, written once in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**検品チェックリスト(カバー)**:
- [ ] タイトルが確定タイトルと一字一句同じで、指定の5行か。拡大して1字ずつ見る
- [ ] **かぎかっこは「見張り役」の1組だけか。**片方だけの欠け、題全体を囲むかぎかっこが無いか
- [ ] 「粉」「症」「張」「役」「体」の字の形(「症」が「病」「痘」に、「張」が「帳」に、「役」が「投」になりやすい)。「じ」「で」「が」「ぜ」「だ」「ぞ」の濁点
- [ ] 1行目と4行目の終わりに「、」があるか。3行目の「?」があるか(全角でもよい)。ほかの文字・数字・英字が無いか
- [ ] **花粉がテラコッタの丸いつぶか**(黄色・とげ・顔があれば不採用)。**左右の数が同じか**(4つずつが目安。左右で同じなら3つや5つでもよい)
- [ ] **2人が同じ大きさか。**くしゃみの子が、苦しそう・みじめ・こっけいに見えないか。もう1人が、指さす・笑う・横目で見る・離れる、になっていないか
- [ ] ハンカチが無地か。鼻水・赤い鼻・マスク・ティッシュの箱が無いか
- [ ] 木がクリスマスツリー(星・飾り)や、実のなる木に見えないか
- [ ] 文字がパネルや端に接していないか

**直らないときの代替**: 絵が合格でタイトルだけ崩れた場合は、1280×670に合わせたあと、左側を塗り直して文字を描く(パネルが x=800 より右にあることを先に確かめる)。
下を `title.py` としてリポジトリの外に保存し、`/usr/bin/python3 title.py 元の画像 保存先` で実行する。

```python
import sys
from PIL import Image, ImageDraw, ImageFont
im=Image.open(sys.argv[1]).convert('RGB');assert im.size==(1280,670)
d=ImageDraw.Draw(im);f=ImageFont.truetype('/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf',60)
d.rectangle([0,0,800,670],fill='#fbf3e4')   # 左側を背景色で塗り直す(パネルが x=800 より右にあることを先に確かめる)
L=['同じ花粉でも、','花粉症になる人と','ならない人がいるのはなぜ?','体の「見張り役」と、','まだとけないなぞ']
assert ''.join(L)=='同じ花粉でも、花粉症になる人とならない人がいるのはなぜ? 体の「見張り役」と、まだとけないなぞ'.replace(' ','')
for y,l in zip((163,249,335,421,507),L):
    d.text((64,y),l,font=f,fill='#483628',anchor='lm',stroke_width=1,stroke_fill='#483628')
    r=d.textbbox((64,y),l,font=f,anchor='lm',stroke_width=1)[2];assert r<800;print(l,'右端 x=%d'%r)
im.save(sys.argv[2]);print(sys.argv[2],im.size)
```

---

## 2. 解説イラスト1: 花粉を、敵とまちがえる(`illustrations/kafunsho-01.png`、1200×900)

本文該当箇所: 24行目の📎(「この見張り役が、害のない花粉を「敵だ!」とまちがえてしまうことがあります。これが、花粉症の始まりです。」の直後)。
本文との対応: 花粉は毒ではない(12〜16行目)/ 免疫は体の中の見張り役(20行目)/ 害のない花粉を敵とまちがえる(22行目)。吹き出しの「敵かな?」は📎マーカーの言葉。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is one simple, gentle picture-book scene for children: a friendly guard stands in front of a gate and, by mistake, wonders whether some harmless round pollen grains might be enemies. It is a make-believe scene, not a picture of the inside of a body.

At the very top of the image, centered, write 花粉を、敵とまちがえる in large bold text.

On the right side of the image, draw one simple gate: a plain low wall in flat light teal (#92b5ab) with a dark brown outline, and in it one round-topped doorway with two plain open doors in shadow tone (#bf673c). Through the doorway there is only flat cream; nothing is drawn inside. The gate has no roof ornament, no sign, no flag, no bars and no writing, and it does not look like a shrine gate, a castle, a school, a hospital or a mouth.

In front of the gate, a little to the left of the doorway, stands the guard, about two fifths of the image height tall. The guard is an original, very simple make-believe figure shaped like a wooden peg doll: a round cream head with two small dot eyes, a smooth bell-shaped body in flat deep teal (#3a6960) with no legs showing, two short rounded arms, a plain round light teal cap without a brim and without any badge, and one small plain shadow tone whistle hanging on a cord around the neck. The guard does not resemble any character from existing comics, animation, games, films or toys, and does not look like a police officer, a soldier, a knight, a doctor or a blood cell. The guard faces left, toward the pollen. One arm is raised with an open hand, as if to say please wait, and the other hand holds one simple round magnifying glass with a cream lens, a dark brown rim and a dark brown handle. The guard looks careful and a little puzzled, not angry, not scared and not foolish. The guard has no weapon of any kind.

On the left side of the image, exactly seven pollen grains of the same size float softly through the air toward the gate, each about as large as the guard's hand, with three or four short, gently curved light teal wind lines behind them. The pollen grains are just drifting; they are not attacking. None of them touches the guard, and there are no arrows.

Just above the guard's head, draw one rounded cream speech bubble with a dark brown outline and one small tail pointing to the guard, and write 敵かな? inside it in large bold text. Below the pollen grains, on the left side, write 花粉は、毒ではない in bold. Just below the guard, write 見張り役 in bold. At the very bottom of the image, centered, write 見張り役は免疫、門は体の入口のたとえです on one line.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that nothing touches or is cut off by the edges. Text does not overlap the guard, the gate or the pollen.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, counts and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, gold, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Never put corner brackets, quotation marks or a frame around the title or around any other text, unless this prompt says that a bracket is part of the text. Pollen is drawn in one fixed way everywhere: each pollen grain is a plain, smooth, perfectly round small ball in flat terracotta orange with a thin dark brown outline. A pollen grain is never yellow, and it has no face, no eyes, no spikes, no knobs, no horns, no dots, no arms, no legs and no angry or evil look; it must not look like a virus, a germ, a monster, a fruit or a flower. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon children who do not resemble any real person: a cream face with a dark brown outline, two small dark brown eyes, a small simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes without letters or logos. Everyone looks calm. Nobody looks sick, weak, in pain, crying hard, sad, lonely, embarrassed, dirty or ugly, nobody has a red or running nose, nobody points at, laughs at, stares at or moves away from anyone else, and no one is made to look strange or funny. Do not draw the inside of a body, organs, blood, blood vessels, bones, a cutaway of a head or a nose, or realistic cells. Do not draw viruses, germs, monsters, weapons, swords, shields, guns, fighting, explosions, fire, medicine, pills, bottles, syringes, face masks, doctors, nurses, hospitals, clinics, red crosses, tissue boxes, product packages, brand names, logos, flags, signs, posters, books, clocks, calendars, check marks, crosses, prohibition signs, skulls, warning signs, or anything else that this prompt does not ask for. In this image, there are no children and no other people: there is exactly one guard, one gate, one magnifying glass, one whistle, one speech bubble and seven pollen grains.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these five Japanese phrases, each written exactly once and without any quotation marks or brackets: 花粉を、敵とまちがえる / 敵かな? / 花粉は、毒ではない / 見張り役 / 見張り役は免疫、門は体の入口のたとえです. The slashes only separate the phrases here; do not draw them. The question mark after 敵かな is part of the text. Do not draw any numbers, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**検品チェックリスト(イラスト1)**:
- [ ] **花粉が、顔・とげ・でこぼこの無い、テラコッタの丸いつぶか。**おそってくるように見えないか(黄色・ウイルス形は不採用)
- [ ] **見張り役が、既存のキャラクターに似ていないか。**少しでも思い当たる姿があれば、使わずに再生成する。警官・兵士・医師・赤血球や白血球の姿も不採用
- [ ] **武器・たて・こぶしが無いか。**手を上げて止める+虫めがね+笛になっているか。怒った顔・こわがる顔でないか
- [ ] 体の中(内臓・血管・鼻や口の断面)に見えないか。門が、鳥居・城・学校・病院・口に見えないか。門の中に何も描かれていないか
- [ ] 文字は5つだけか(花粉を、敵とまちがえる/敵かな?/花粉は、毒ではない/見張り役/見張り役は免疫、門は体の入口のたとえです)。かぎかっこ・斜線・数字・英字が無いか
- [ ] 「疫」「敵」「毒」「門」「張」の字の形(「疫」が「疲」「症」に、「敵」が「適」「摘」に、「毒」が「母」「青」になりやすい)。「まちがえる」「たとえ」の仮名
- [ ] 吹き出しのしっぽが見張り役を向いているか(花粉がしゃべっているように見えないか)

**直らないときの代替**: 人物の姿や花粉の形が崩れたら再生成する(この場面は PIL では自然に描きにくい)。文字だけの崩れは、その部分を背景色で塗りつぶし、IPAPゴシックで書き直す
(目安: 見出しは中心(600, 70)・大きさ52、いちばん下は中心(600, 850)・大きさ32。「見張り役」「花粉は、毒ではない」は大きさ36。色は `#483628`)。余分な花粉は背景色で消す。

---

## 3. 解説イラスト2: くしゃみが出るまでの流れ(`illustrations/kafunsho-02.png`、1200×900)

本文該当箇所: 44行目の📎(「守ろうとする力が、強く出すぎているのですね。」の直後)。
本文との対応: ①②=抗体ができ、マスト細胞につく。ここまでが準備で、くしゃみは出ない(28〜34行目)/ ③④=次の花粉をセンサーがとらえ、ヒスタミンなどが出て、くしゃみ・鼻水・涙(36〜40行目)。

**図の約束**: 細胞=淡ティールの丸 / センサー(抗体)=ディープティールの「Y」の形 / 花粉=テラコッタの丸 / ヒスタミン=陰影色の小さいひし形とベル。4コマを横1列にすると字が小さくなるため、2段×2コマにした。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that explains, in four steps, how pollen leads to a sneeze. The upper row is the preparation and has the first and second steps. The lower row is the reaction and has the third and fourth steps. Everything is drawn with simple symbols, not realistically.

At the very top of the image, centered, write くしゃみが出るまでの流れ in bold.

Below the title, arrange two rows of the same height. At the left end of each row there is one narrow upright rounded label in flat light teal (#92b5ab) with a dark brown outline, as tall as the row. In the upper label write 準備 vertically in large bold text, and in the lower label write 反応 vertically in large bold text. To the right of each label there are two rounded rectangle frames side by side, with a cream fill and a dark brown outline. All four frames are exactly the same size. The caption of each frame is inside the frame, at its bottom, below the drawing.

There are exactly three thick dark brown arrows that show the order, and no others outside the frames. The first goes from the upper left frame to the upper right frame, pointing right. The second goes from the upper label down to the lower label, pointing straight down. The third goes from the lower left frame to the lower right frame, pointing right. No arrow points left or up, and there is no diagonal arrow.

The symbols are always the same. The cell is one plain round circle in flat light teal with a dark brown outline and nothing inside it: no face, no nucleus and no grains. A sensor is a small figure shaped like the letter Y in flat deep teal (#3a6960) with a dark brown outline: one straight foot and two short arms that open in a fork. When a sensor is on the cell, its single foot touches the surface of the cell and its two open arms point outward, away from the cell. It is never upside down with the arms on the cell. In every frame that has a cell, the cell is the same size and has exactly eight sensors, evenly spaced all around it.

Upper left frame, the first step: on the right, one child seen from the chest up, facing the front, calm and smiling softly, wearing deep teal clothes. On the left, exactly five pollen grains floating, and one small thin arrow pointing right from the grains toward the child's face. There is no cell and no sensor. The caption is ① 花粉が入る.

Upper right frame, the second step: in the middle, the round cell with its eight sensors. To the left of it, exactly two loose sensors float near the cell, about to attach. There is no pollen, no child and no bell in this frame. To the right, write センサー(抗体) with one thin straight line that ends on one of the sensors on the cell, and below it write マスト細胞 with one thin straight line that ends on the round cell. The caption is ② センサー(抗体)ができて、マスト細胞につく, on two lines.

Lower left frame, the third step: the same round cell with its eight sensors. Exactly three pollen grains are caught by the sensors: each caught grain touches the tips of the open arms, out at the ends of the sensors, and none of them touches the round cell itself. On the left, exactly three more pollen grains are floating in. There is no child and no bell in this frame. The caption is ③ また花粉が入り、センサーがとらえる, on two lines.

Lower right frame, the fourth step: on the left, the same round cell with its eight sensors and three caught pollen grains. Between the cell and the child, exactly four very small diamond-shaped pieces in shadow tone (#bf673c) have come out of the cell, with one small simple bell in shadow tone above them and one small thin arrow pointing right from the cell toward the child. On the right, the very same child as in the first step, now with softly closed eyes, gently holding one small plain cream handkerchief over the nose and mouth with both hands, with one tiny deep teal teardrop beside one eye. The child looks calm and tidy, not sick and not in pain. The caption is ④ 警報ベル(ヒスタミン)が鳴り、くしゃみ・鼻水・涙, on two lines.

In the gap between the two rows, to the right of the downward arrow, write 準備ができても、ベルが鳴らない人もいる in medium-sized text. At the very bottom of the image, centered, write ひし形はヒスタミン。形や大きさは、かんたんにした図です in small text.

Keep a clear empty margin at all four edges, so that nothing touches or is cut off by the edges. Text does not overlap any drawing.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, counts and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, gold, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Never put corner brackets, quotation marks or a frame around the title or around any other text, unless this prompt says that a bracket is part of the text. Pollen is drawn in one fixed way everywhere: each pollen grain is a plain, smooth, perfectly round small ball in flat terracotta orange with a thin dark brown outline. A pollen grain is never yellow, and it has no face, no eyes, no spikes, no knobs, no horns, no dots, no arms, no legs and no angry or evil look; it must not look like a virus, a germ, a monster, a fruit or a flower. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon children who do not resemble any real person: a cream face with a dark brown outline, two small dark brown eyes, a small simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes without letters or logos. Everyone looks calm. Nobody looks sick, weak, in pain, crying hard, sad, lonely, embarrassed, dirty or ugly, nobody has a red or running nose, nobody points at, laughs at, stares at or moves away from anyone else, and no one is made to look strange or funny. Do not draw the inside of a body, organs, blood, blood vessels, bones, a cutaway of a head or a nose, or realistic cells. Do not draw viruses, germs, monsters, weapons, swords, shields, guns, fighting, explosions, fire, medicine, pills, bottles, syringes, face masks, doctors, nurses, hospitals, clinics, red crosses, tissue boxes, product packages, brand names, logos, flags, signs, posters, books, clocks, calendars, check marks, crosses, prohibition signs, skulls, warning signs, or anything else that this prompt does not ask for. In this image, there is one child in the first step and the same child in the fourth step, three cells, one in each of the second, third and fourth steps, and one bell. There is no guard and no magnifying glass.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese phrases, without any quotation marks or corner brackets: くしゃみが出るまでの流れ / 準備 / 反応 / ① 花粉が入る / ② センサー(抗体)ができて、マスト細胞につく / ③ また花粉が入り、センサーがとらえる / ④ 警報ベル(ヒスタミン)が鳴り、くしゃみ・鼻水・涙 / センサー(抗体) / マスト細胞 / 準備ができても、ベルが鳴らない人もいる / ひし形はヒスタミン。形や大きさは、かんたんにした図です. The slashes only separate the phrases here; do not draw them. Each phrase in this list is written exactly once. The round parentheses around 抗体 and ヒスタミン are part of the text. The circled numbers ①, ②, ③ and ④ at the start of the four captions are the only numbers allowed, each used exactly once. Do not draw any other numbers, other text, letters, English words, symbols used as text or color codes anywhere in the image. The sensors look like the letter Y but are drawn shapes, not text.
```

**検品チェックリスト(イラスト2)**:
- [ ] **順序: 左上①→右上②→左下③→右下④か。**①②が「準備」、③④が「反応」の段にあるか
- [ ] **太い矢印が3本だけで、右・下・右を向いているか。**左向き・上向き・ななめの矢印があれば不採用
- [ ] **「Y」の足が細胞につき、開いた側が外を向いているか**(逆さまは不採用)。センサーの数は8つでなくてもよいが、3コマでほぼ同じか
- [ ] **②のコマに花粉が無いか。**①に細胞・センサーが無いか。③に子ども・ベルが無いか
- [ ] **③④で、花粉がセンサーのうでの先にふれているか**(細胞に直接くっつく、細胞の中に入る絵は不採用)
- [ ] ④で、ひし形が細胞から子どもの側へ出ているか(花粉から出ていないか)。①の子どもが、もうくしゃみをしていないか
- [ ] **「準備ができても、ベルが鳴らない人もいる」が入っているか**
- [ ] ④の子どもが、落ち着いて見えるか。鼻水・赤い鼻・大泣き・苦しそうな顔が無いか。ハンカチが無地か
- [ ] 細胞に顔が無いか。内臓・血管・鼻の断面が無いか
- [ ] 文字: 「抗体」(「杭体」「抗休」)、「細胞」(「細砲」)、「警報」、「鳴り」、「鼻水」、「涙」、「準備」、「反応」、「ヒスタミン」「マスト」の字の形。①②③④が1つずつで、ほかの数字・「IgE」・かぎかっこ・斜線が無いか

### 代替案: PIL で描く(Gemini で崩れたとき)

2回生成しても、矢印・「Y」の向き・文字のどれかが直らない場合は、こちらに切り替える。下を `fix02.py` としてリポジトリの外に保存し、`/usr/bin/python3 fix02.py illustrations/kafunsho-02.png` で実行する。1200×900 で出力される。実行して、順序・向き・文字の見切れが無いことを目視で確認済み。

座標(1200×900、単位はピクセル):

| 部品 | 位置と大きさ |
|---|---|
| 見出し | 中心(600, 42)、大きさ42 |
| 「準備」「反応」のたて札 | x=30〜102。y=78〜430(準備)、y=492〜844(反応) |
| コマ(4つとも 490×352) | 左の列 x=115〜605、右の列 x=680〜1170。上の段 y=78〜430、下の段 y=492〜844 |
| 太い矢印3本 | (612, 254)→(674, 254)、(66, 434)→(66, 488)、(612, 668)→(674, 668) |
| 段のあいだの言葉 | 左の端 x=115、中心 y=461、大きさ30 |
| ①の子ども / 花粉 / 小さい矢印 | 顔の中心(415, 188) / x=160〜240 に5つ / (270, 198)→(340, 198) |
| 細胞の中心(半径52) | ②(880, 208)、③(385, 624)、④(814, 624)。センサーは45度おきに8つ |
| ④のベル / ひし形 / 子ども | (970, 560) / x=930〜994・y=664〜724 に4つ / 顔の中心(1085, 602) |
| 説明の文字 | ①〜④の字は大きさ36、文は大きさ31。コマの上の端から282と324(①は302の1行) |
| いちばん下の言葉 | 中心(600, 871)、大きさ28 |

```python
import math, sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CR,TE,SH,DT,LT,BR='#fbf3e4','#e08454','#bf673c','#3a6960','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
im=Image.new('RGB',(1200*S,900*S),CR);d=ImageDraw.Draw(im)
def text(x,y,t,size,anchor='mm'):
    f=ImageFont.truetype(F,size*S)
    d.text((x*S,y*S),t,font=f,fill=BR,anchor=anchor,stroke_width=S,stroke_fill=BR)
    b=d.textbbox((x*S,y*S),t,font=f,anchor=anchor,stroke_width=S)
    assert b[0]>=30*S and b[2]<=1170*S and b[3]<=890*S,('文字が余白に入った',t)
def rect(x0,y0,x1,y1,r,fill,w=4):d.rounded_rectangle([x0*S,y0*S,x1*S,y1*S],r*S,fill=fill,outline=BR,width=w*S)
def circle(x,y,r,fill,w=4):d.ellipse([(x-r)*S,(y-r)*S,(x+r)*S,(y+r)*S],fill=fill,outline=BR,width=w*S)
def line(p,w,col=BR):
    d.line([(x*S,y*S) for x,y in p],fill=col,width=w*S,joint='curve')
    for x,y in (p[0],p[-1]):d.ellipse([(x-w/2)*S,(y-w/2)*S,(x+w/2)*S,(y+w/2)*S],fill=col)
def arrow(x0,y0,x1,y1,w=12,h=22):  # (x0,y0)から出て、(x1,y1)が矢印の先
    a=math.atan2(y1-y0,x1-x0);c,s=math.cos(a),math.sin(a);bx,by=x1-h*c,y1-h*s
    d.line([x0*S,y0*S,bx*S,by*S],fill=BR,width=w*S)
    d.polygon([(x1*S,y1*S),((bx-h*.8*s)*S,(by+h*.8*c)*S),((bx+h*.8*s)*S,(by-h*.8*c)*S)],fill=BR)
def grain(x,y,r=20):circle(x,y,r,TE,3)
def sensor(x,y,deg):
    """「Y」の形。(x,y)=足の先(細胞につく側)。deg の向きへ、2本のうでが開く"""
    p=lambda x,y,g,l:(x+l*math.cos(math.radians(g)),y-l*math.sin(math.radians(g)))
    m=p(x,y,deg,20);a,b=p(*m,deg-42,22),p(*m,deg+42,22)
    for w,col in ((13,BR),(7,DT)):line([(x,y),m],w,col);line([a,m,b],w,col)
def cell(x,y,r=52,grains=()):
    for k in range(8):
        g=math.radians(45*k);sensor(x+r*math.cos(g),y-r*math.sin(g),45*k)
    circle(x,y,r,LT)
    for deg in grains:   # となりあう2つのセンサーのうでの先で、花粉をはさむ
        g=math.radians(deg);grain(x+(r+47)*math.cos(g),y-(r+47)*math.sin(g))
def child(x,y,sneeze=False):
    """(x,y)=顔の中心。架空の、単純な子ども"""
    d.rounded_rectangle([(x-62)*S,(y+48)*S,(x+62)*S,(y+170)*S],40*S,fill=DT,outline=BR,width=4*S)
    d.rectangle([(x-70)*S,(y+112)*S,(x+70)*S,(y+175)*S],fill=CR);line([(x-62,y+112),(x+62,y+112)],4)
    circle(x,y-6,60,BR);circle(x,y+4,52,CR)
    d.chord([(x-52)*S,(y-52)*S,(x+52)*S,(y+36)*S],195,345,fill=BR)
    if sneeze:   # 目をとじ、無地のハンカチを鼻と口に当てる。涙は1つぶ
        for e in (-22,22):d.arc([(x+e-9)*S,(y-4)*S,(x+e+9)*S,(y+10)*S],0,180,fill=BR,width=4*S)
        d.polygon([((x+38)*S,(y+8)*S),((x+33)*S,(y+19)*S),((x+43)*S,(y+19)*S)],fill=DT)
        d.ellipse([(x+32)*S,(y+15)*S,(x+44)*S,(y+27)*S],fill=DT)
        rect(x-27,y+20,x+27,y+62,8,CR);circle(x-30,y+50,11,CR);circle(x+30,y+50,11,CR)
    else:
        for e in (-20,20):circle(x+e,y+4,4,BR)
        d.arc([(x-13)*S,(y+14)*S,(x+13)*S,(y+32)*S],20,160,fill=BR,width=4*S)

text(600,42,'くしゃみが出るまでの流れ',42)
A,B=115,680            # 左のコマ・右のコマの左端(幅490)
for y0,name in ((78,'準備'),(492,'反応')):
    rect(30,y0,102,y0+352,16,LT)
    for i,c in enumerate(name):text(66,y0+148+i*54,c,46)
    for x0 in (A,B):rect(x0,y0,x0+490,y0+352,20,CR)
    arrow(612,y0+176,674,y0+176)       # 左のコマ → 右のコマ
arrow(66,434,66,488,14,24)             # 準備の札 → 反応の札
text(115,461,'準備ができても、ベルが鳴らない人もいる',30,'lm')
def cap(x0,y0,n,*ls):
    text(x0+18,y0+(302 if len(ls)==1 else 282),n,36,'lm')
    for i,l in enumerate(ls):text(x0+64,y0+(302 if len(ls)==1 else 282+i*42),l,31,'lm')
# ① 花粉が入る
y=78
child(A+300,y+110)
for gx,gy in ((50,60),(95,120),(45,180),(125,190),(125,50)):grain(A+gx,y+gy)
arrow(A+155,y+120,A+225,y+120,8,18)
cap(A,y,'①','花粉が入る')
# ② センサーができて、マスト細胞につく
cell(B+200,y+130);sensor(B+62,y+72,130);sensor(B+62,y+190,230)   # 左の2つは、これからつくセンサー
text(B+315,y+50,'センサー',29,'lm');text(B+315,y+84,'(抗体)',29,'lm');line([(B+308,y+62),(B+264,y+76)],3)
text(B+315,y+190,'マスト細胞',29,'lm');line([(B+308,y+188),(B+228,y+150)],3)
cap(B,y,'②','センサー(抗体)ができて、','マスト細胞につく')
# ③ また花粉が入り、センサーがとらえる
y=492
cell(A+270,y+132,grains=(157.5,22.5,-22.5))
for gx,gy in ((45,60),(85,125),(40,190)):grain(A+gx,y+gy)
cap(A,y,'③','また花粉が入り、','センサーがとらえる')
# ④ 警報ベルが鳴り、くしゃみ・鼻水・涙
cell(B+134,y+132,grains=(157.5,112.5,-157.5))
for gx,gy in ((250,172),(282,196),(314,170),(290,232)):   # ヒスタミンのつぶ(ひし形)
    x,yy=B+gx,y+gy;d.polygon([(x*S,(yy-11)*S),((x+11)*S,yy*S),(x*S,(yy+11)*S),((x-11)*S,yy*S)],fill=SH,outline=BR,width=3*S)
arrow(B+245,y+135,B+318,y+135,8,18)
bx,by=B+290,y+68       # ベル
circle(bx,by+32,8,BR,1);d.pieslice([(bx-24)*S,(by-24)*S,(bx+24)*S,(by+24)*S],180,360,fill=SH,outline=BR,width=3*S)
d.polygon([((bx-24)*S,by*S),((bx+24)*S,by*S),((bx+32)*S,(by+26)*S),((bx-32)*S,(by+26)*S)],fill=SH,outline=BR,width=3*S)
d.rectangle([(bx-20)*S,(by-3)*S,(bx+20)*S,(by+4)*S],fill=SH);circle(bx,by-27,5,BR,1)
child(B+405,y+110,True)
cap(B,y,'④','警報ベル(ヒスタミン)が鳴り、','くしゃみ・鼻水・涙')
text(600,871,'ひし形はヒスタミン。形や大きさは、かんたんにした図です',28)
im.resize((1200,900),Image.LANCZOS).save(sys.argv[1]);print(sys.argv[1],Image.open(sys.argv[1]).size)
```

---

## 4. 解説イラスト3: ちがいを生む理由は、ひとつではない(`illustrations/kafunsho-03.png`、1200×900)

本文該当箇所: 74行目の📎(「どれか1つを見て「あなたはなる」「ならない」とは言えないのです。」の直後)。
本文との対応: 生まれつきの体質(60〜64行目)/ 花粉の量(66〜68行目)/ くらしの環境=食生活の変化や、感染症がへったことなどの候補(70行目)/ まだ分かっていないこと(54・70行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a very simple, friendly picture-book diagram for children: one child is in the middle, and four cards of exactly equal size and equal importance are placed around the child. It is not a technical chart: there are no axes, no grids, no scales and no numbers anywhere.

At the very top of the image, centered, write ちがいを生む理由は、ひとつではない in large bold text.

In the exact center of the image, draw one child seen from the chest up, facing the front, with short dark brown hair and plain deep teal (#3a6960) clothes. The child has open eyes and a small, calm, closed-mouth smile, holds nothing, and shows no sign of sneezing, tears or being ill. The child is about one third of the image height tall.

Around the child, draw exactly four rounded rectangle cards: one at the upper left, one at the upper right, one at the lower left and one at the lower right, placed symmetrically at the same distance from the child. All four cards have exactly the same width, exactly the same height, the same flat light teal (#92b5ab) fill, the same dark brown outline and the same text size. Each card is a little more than one quarter of the image width wide and about one quarter of the image height tall. No card is larger, darker, brighter, thicker, tilted, closer to the child or decorated more than the others, and the cards do not overlap the child or each other.

Each card has one small simple picture in its upper part, all four pictures being the same height, and its words centered below the picture. The upper left card has one plain cream head-and-shoulders person symbol without a face, and the words 生まれつきの体質. The upper right card has exactly three pollen grains, and the words 花粉の量. The lower left card has one simple small cream house with a shadow tone (#bf673c) roof and a deep teal door, and the words くらしの環境. The lower right card has one plain cream circle with one question mark ? inside it, and the words まだ分かっていないこと. Longer words may be broken into two lines inside the card.

Draw exactly four straight dark brown lines, all with the same thickness and the same length: one from the inner corner of each card toward the child, each ending just before the child. The lines have no arrowheads and no labels, are not dashed, and do not cross each other or touch any text.

At the bottom of the image, centered below the lower cards, write どれがどのくらい関わるかは、まだはっきりしていません on one line in bold.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that nothing touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, counts and positions must keep the proportions given in this prompt. Use only these colors: cream (#fbf3e4) for the background, terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, gold, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Never put corner brackets, quotation marks or a frame around the title or around any other text, unless this prompt says that a bracket is part of the text. Pollen is drawn in one fixed way everywhere: each pollen grain is a plain, smooth, perfectly round small ball in flat terracotta orange with a thin dark brown outline. A pollen grain is never yellow, and it has no face, no eyes, no spikes, no knobs, no horns, no dots, no arms, no legs and no angry or evil look; it must not look like a virus, a germ, a monster, a fruit or a flower. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon children who do not resemble any real person: a cream face with a dark brown outline, two small dark brown eyes, a small simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes without letters or logos. Everyone looks calm. Nobody looks sick, weak, in pain, crying hard, sad, lonely, embarrassed, dirty or ugly, nobody has a red or running nose, nobody points at, laughs at, stares at or moves away from anyone else, and no one is made to look strange or funny. Do not draw the inside of a body, organs, blood, blood vessels, bones, a cutaway of a head or a nose, or realistic cells. Do not draw viruses, germs, monsters, weapons, swords, shields, guns, fighting, explosions, fire, medicine, pills, bottles, syringes, face masks, doctors, nurses, hospitals, clinics, red crosses, tissue boxes, product packages, brand names, logos, flags, signs, posters, books, clocks, calendars, check marks, crosses, prohibition signs, skulls, warning signs, or anything else that this prompt does not ask for. In this image, there is exactly one child, four cards, four lines and three pollen grains, and there is no guard, no handkerchief, no tree and no arrow. The person symbol on the upper left card is a symbol, not a second child.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these six Japanese phrases, each written exactly once and without any quotation marks or brackets: ちがいを生む理由は、ひとつではない / 生まれつきの体質 / 花粉の量 / くらしの環境 / まだ分かっていないこと / どれがどのくらい関わるかは、まだはっきりしていません. The slashes only separate the phrases here; do not draw them. The one question mark on the lower right card is also allowed. Do not draw any numbers, percentages, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**検品チェックリスト(イラスト3)**:
- [ ] **ふだが4枚で、同じ大きさ・同じ色・同じ線の太さか**(下の `cards03.py` で、差が5%以内か)。1枚だけ濃い・大きい・ななめは不採用
- [ ] **4本の線が、同じ太さ・ほぼ同じ長さか。矢じりが無いか**
- [ ] 絵とふだの言葉が合っているか(人のしるし=生まれつきの体質、花粉=花粉の量、家=くらしの環境、「?」=まだ分かっていないこと)
- [ ] 子どもが、まん中にいて、落ち着いた顔か。くしゃみ・涙・ハンカチ・マスクが無いか
- [ ] 花粉がテラコッタの丸いつぶか。「生まれつきの体質」に、親子・遺伝子・病気の絵が無いか
- [ ] 文字: 「質」「量」「境」「環」「関」の字の形(「環」が「還」に、「境」が「鏡」「壊」になりやすい)、「分かって」の小さい「っ」、「はっきり」
- [ ] 数字・%・英字・かぎかっこ・斜線が無いか。「?」が1つだけか

**ふだの大きさを測るコマンド**(`cards03.py` としてリポジトリの外に保存し、`/usr/bin/python3 cards03.py illustrations/kafunsho-03.png` で実行)。
仮の図で確認済み: 正しい図は「合格の目安」(1152×864 の JPEG を経て拡大した図でも同じ)、1枚だけ幅を30px広げた図は「要確認」になる。色がパレットから大きくずれた画像では測れないので、目視で確かめる。

```python
import sys
import numpy as np
from PIL import Image
im=np.asarray(Image.open(sys.argv[1]).convert('RGB'),float);H,W,_=im.shape
m=np.sqrt(((im-np.array((0x92,0xb5,0xab)))**2).sum(2))<40      # 淡ティール=ふだ
ws,hs=[],[]
for name,ys,xs in (('左上',(0,H//2),(0,W//2)),('右上',(0,H//2),(W//2,W)),('左下',(H//2,H),(0,W//2)),('右下',(H//2,H),(W//2,W))):
    q=m[ys[0]:ys[1],xs[0]:xs[1]]
    r=np.where(q.sum(1)>W*0.05)[0];c=np.where(q.sum(0)>H*0.05)[0]
    if len(r)==0 or len(c)==0:sys.exit(name+': ふだが見つからない。要確認')
    w,h=c[-1]-c[0]+1,r[-1]-r[0]+1;ws.append(w);hs.append(h);print('%s: 幅%d 高さ%d'%(name,w,h))
rw,rh=max(ws)/min(ws),max(hs)/min(hs)
print('いちばん大きい÷小さい: 幅%.2f 高さ%.2f → %s'%(rw,rh,'合格の目安' if rw<=1.05 and rh<=1.05 else '要確認'))
```

### 代替案: PIL で描く(Gemini で大きさがそろわないとき)

2回生成しても、ふだの大きさ・線がそろわない場合は、こちらに切り替える。下を `fix03.py` としてリポジトリの外に保存し、`/usr/bin/python3 fix03.py illustrations/kafunsho-03.png` で実行する。1200×900 で出力される。実行して、上の `cards03.py` で「合格の目安」になることを確認済み。

座標(1200×900、単位はピクセル):

| 部品 | 位置と大きさ |
|---|---|
| 見出し | 中心(600, 75)、大きさ48 |
| ふだ(4枚とも 320×240、淡ティール) | 左上の角が (60, 140)・(820, 140)・(60, 530)・(820, 530) |
| ふだの中の絵 / 文字 | 絵の中心は、ふだの上から63。文字は大きさ44で、1行なら上から175、2行なら150と200 |
| 線4本(太さ6) | 中心(600, 455)から見て、横±228・縦±95 → 横±128・縦±53 |
| 子ども | 顔の中心(600, 423)、体の下の端 y=597 |
| いちばん下の言葉 | 中心(600, 835)、大きさ36 |

```python
import sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CR,TE,SH,DT,LT,BR='#fbf3e4','#e08454','#bf673c','#3a6960','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
im=Image.new('RGB',(1200*S,900*S),CR);d=ImageDraw.Draw(im)
def text(x,y,t,size):
    f=ImageFont.truetype(F,size*S)
    d.text((x*S,y*S),t,font=f,fill=BR,anchor='mm',stroke_width=S,stroke_fill=BR)
    b=d.textbbox((x*S,y*S),t,font=f,anchor='mm',stroke_width=S)
    assert b[0]>=50*S and b[2]<=1150*S,('文字が左右の余白に入った',t)
def circle(x,y,r,fill,w=4):d.ellipse([(x-r)*S,(y-r)*S,(x+r)*S,(y+r)*S],fill=fill,outline=BR,width=w*S)
W,H=320,240                                   # ふだの大きさ(4枚とも同じ)
CARDS=[(60,140,('生まれつきの','体質')),(820,140,('花粉の量',)),
       (60,530,('くらしの環境',)),(820,530,('まだ分かって','いないこと'))]
CX,CY=600,455                                 # 子どもの中心
# 線: ふだの、子どもに近い角のそばから、子どものまわりの円まで。4本とも同じ太さ・同じ長さ
for sx in (-1,1):
    for sy in (-1,1):
        d.line([(CX+sx*228)*S,(CY+sy*95)*S,(CX+sx*128)*S,(CY+sy*53)*S],fill=BR,width=6*S)
for x,y,ls in CARDS:
    d.rounded_rectangle([x*S,y*S,(x+W)*S,(y+H)*S],22*S,fill=LT,outline=BR,width=5*S)
    for i,l in enumerate(ls):text(x+W/2,y+(175 if len(ls)==1 else 150+i*50),l,44)
# 絵のしるし(4つとも、高さ90ほど)。中心は、ふだの上から63
x,y=60+W/2,140+63      # 体質: 顔のない人のしるし1つ
d.pieslice([(x-44)*S,(y+4)*S,(x+44)*S,(y+92)*S],180,360,fill=CR,outline=BR,width=4*S);circle(x,y-20,24,CR)
x,y=820+W/2,140+63     # 花粉: 丸いつぶ3つ
for gx,gy in ((-30,18),(30,18),(0,-22)):circle(x+gx,y+gy,22,TE)
x,y=60+W/2,530+63      # くらし: 家
d.rectangle([(x-36)*S,(y-4)*S,(x+36)*S,(y+45)*S],fill=CR,outline=BR,width=4*S)
d.polygon([(x*S,(y-45)*S),((x+52)*S,y*S),((x-52)*S,y*S)],fill=SH,outline=BR,width=4*S)
d.rectangle([(x-11)*S,(y+16)*S,(x+11)*S,(y+45)*S],fill=DT,outline=BR,width=4*S)
x,y=820+W/2,530+63     # まだ分かっていないこと: 「?」
circle(x,y,45,CR);text(x,y,'?',62)
# 子ども(架空の、単純な顔)。(x,y)=顔の中心
x,y=CX,CY-38
d.rounded_rectangle([(x-95)*S,(y+76)*S,(x+95)*S,(y+280)*S],60*S,fill=DT,outline=BR,width=5*S)
d.rectangle([(x-110)*S,(y+180)*S,(x+110)*S,(y+285)*S],fill=CR);d.line([(x-95)*S,(y+180)*S,(x+95)*S,(y+180)*S],fill=BR,width=5*S)
circle(x,y-10,96,BR);circle(x,y+6,84,CR)
d.chord([(x-84)*S,(y-84)*S,(x+84)*S,(y+58)*S],195,345,fill=BR)
for e in (-32,32):circle(x+e,y+8,6,BR)
d.arc([(x-21)*S,(y+24)*S,(x+21)*S,(y+54)*S],20,160,fill=BR,width=5*S)
text(600,75,'ちがいを生む理由は、ひとつではない',48)
text(600,835,'どれがどのくらい関わるかは、まだはっきりしていません',36)
im.resize((1200,900),Image.LANCZOS).save(sys.argv[1]);print(sys.argv[1],Image.open(sys.argv[1]).size)
```

---

## 全画像に共通の検品チェックリスト

- [ ] サイズ: カバーは **1280×670**、イラスト1〜3は **1200×900**。まず今のサイズを確かめる(この環境では `/usr/bin/python3` で実行する):
  ```bash
  for f in covers/kafunsho.png illustrations/kafunsho-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;print(sys.argv[1],Image.open(sys.argv[1]).size)" $f; done
  ```
- [ ] サイズがちがう場合は、下のコマンドで合わせる(縦横の比を保ち、はみ出す分だけ中央から切り落とす。引き伸ばさない)。切り落としが元の1割を超えるときは止まるので、再生成する。元の画像は別に残しておく。
  引数は「元の画像・保存先・幅・高さ」。イラストは最後を `1200 900` にする:

```bash
/usr/bin/python3 - covers/kafunsho.png covers/kafunsho.png 1280 670 <<'EOF'
import sys
from PIL import Image
src,dst,TW,TH=sys.argv[1],sys.argv[2],int(sys.argv[3]),int(sys.argv[4])
im=Image.open(src).convert('RGB');w,h=im.size;r=TW/TH
nw,nh=(round(h*r),h) if w/h>r else (w,round(w/r))
if nw<w*0.9 or nh<h*0.9:sys.exit('切り落としが1割を超える(%dx%d)。再生成する'%(w,h))
x,y=(w-nw)//2,(h-nh)//2
im.crop((x,y,x+nw,y+nh)).resize((TW,TH),Image.LANCZOS).save(dst)
print('%dx%d -> 切り落とし後 %dx%d -> %s'%(w,h,nw,nh,Image.open(dst).size))
EOF
```
- [ ] 色: パレット外の色が目立たないか。下のどれかが1%を超えたら目視で確かめ、直すか再生成する。**「黄」は特に注意し、1%以下でも花粉の色を目で見る**(肌色・ベージュ・灰色はこの判定にかかりにくい):
  ```bash
  for f in covers/kafunsho.png illustrations/kafunsho-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g),'黒',f(lambda r,g,b:r<45 and g<45 and b<45))" $f; done
  ```
- [ ] 文字の色がダークブラウンか(ほぼ黒なら `#483628` に寄せる)
- [ ] 英語の指示文・色コード・指定していない文字や数字・題を囲むかぎかっこが描き込まれていないか
- [ ] 薬・注射・マスク・ティッシュの箱・商品名・病院・医師・十字の印が無いか
- [ ] 実在の人に見える顔・写真風の絵が無いか。花粉症の人が、からかわれている・苦しそう・みじめに見えないか
- [ ] 文字や絵が、端で切れていないか

**📎マーカーとの照合**(2026-12-24 に確認。3つとも、上の保存先と一致。画像はまだ無い):
- `illustrations/kafunsho-01.png` … `articles/kafunsho.md` 24行目
- `illustrations/kafunsho-02.png` … 同 44行目
- `illustrations/kafunsho-03.png` … 同 74行目
