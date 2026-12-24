# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(2026-12-24)の `articles/cocktail-party.md` の行番号。
**本文での登場順**: イラスト1(`-01`、教室、10行目)→ イラスト2(`-02`、ヘッドホンの実験、60行目)→ イラスト3(`-03`、10人の図、66行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「カクテルパーティー効果」(`articles/cocktail-party.md`)用のカバー1枚と解説イラスト3枚
**確定タイトル**: 「ざわざわした教室でも、友だちの声が聞き取れるのはなぜ? 脳が声を選ぶ「カクテルパーティー効果」」(47字、空白を除くと46字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: オーナーが Gemini に1つずつ貼り付けて画像を作る。各コードブロックを丸ごと1回コピーすれば足りる(共通の画風は全部に埋め込み済み)。
**方針**: 文字入り版のみ。イラスト3は数の正確さが必要なので、Gemini で数が合わないときの PIL スクリプトを付けた。

## この記事で特に守ること

1. **耳に届く時点で、声を弱く描かない(カバー・イラスト1)。**本文24行目「耳に届く音の大きさは、変わっていません」。耳へ向かう声は、ふき出しの大きさ・線の太さ・矢印をすべてそろえ、色だけで区別する。
2. **脳の中では、友だちの声を大きくして目立たせる。まわりの声は消さない(イラスト1)。**本文26行目は「聞きたい声の処理が強まり、ほかの声は、それにくらべて目立たなくなります」、
   34行目は「ほかの声をどこまで弱めているのかは、まだ研究が続いています」。そのため、まわりの声は下の場面と同じ大きさのまま残し、「弱まる」「消える」とは書かない。
3. **「どの声も同じ大きさ」とは書かない(イラスト1)。**本文が言っているのは「気を向けても、耳に届く音の大きさは変わらない」こと。図の言葉は「耳には、どの声も届いている」(本文8行目に対応)にした。
4. **名前がまざるのは、無視する側(イラスト2)。**くり返す側に名前が入ると、本文56〜58行目と反対になる。実在の人名は書かず「自分の名前」とだけ書く。「右耳」「左耳」も書かない(正面向きの人では左右を取り違えやすく、本文にも指定が無いため)。
5. **人のしるしは10個、色つきは3個(イラスト3)。**「片方の耳の話をくり返す実験では」の条件を、図のいちばん上の帯に入れる(本文68行目。この条件が無いと「教室で呼ばれても3割」と読まれる)。
   気づかなかった7人は、小さくしたり、うすくしたり、悲しそうにしたりしない。
6. **お酒・グラス・パーティーの絵を描かせない。**「カクテルパーティー」の字につられやすいので、全プロンプトで禁止し、英語の cocktail という語も入れていない。
7. **耳や聞こえに障がいがあるように見せない。**補聴器・耳をふさぐ手・耳に当てる手・困り顔・大きすぎる耳を禁止した(本文95〜99行目への配慮)。

**ストループ効果など、似た記事と見た目を分ける工夫**:
- ストループ効果のカバー(淡ティールのパネル+カード1枚)に対して、今回は**パネルも枠も置かず**、子ども2人とふき出し4つを背景に直接描く。
- ストループ効果のイラスト3・自分の声の記事で使った「淡ティールの大きな横顔」は使わない。脳の中は、頭の上の雲の形のふき出しで表す。
- バンドワゴン効果の「立っている人の列」に対して、イラスト3は頭と肩だけのしるしを5個×2段にする。

**📎マーカーから足した点(`writer`/`note-qa` の確認対象)**:
- イラスト1: 声の数は、友だち1つ+まわり3つにした(「あちこちのおしゃべり」を表すための数で、意味のある数ではない)。「脳の中のイメージ」と書き、本当に脳の中にふき出しがあるわけではないと分かるようにした。
- イラスト2: 参加者の口からもふき出しを出し、くり返す側と同じテラコッタにした。名前に気づいた様子(「!」・驚き顔)は描かない(気づくかどうかは、次のイラスト3の話のため)。
- イラスト3: 見出しは「10人いたら、自分の名前に気づくのは約3人」。本文64行目「10人いたら、気づくのは3人ほどという割合です」に合わせた。1959年の実験の人数は12人なので(本文62行目)、「10人で実験した」と読める書き方は避けた。

**色の使い分け**(ブランドの4色と陰影・淡色だけ。黄色・緑の例外色はこの記事では使わない):
- 背景・顔=クリーム `#FBF3E4` / 線・文字・髪=ダークブラウン `#483628`
- 友だちの声・くり返す話・気づいた人=テラコッタ `#E08454` / 机=陰影 `#BF673C`
- 聞く子の服・ヘッドホン=ディープティール `#3A6960` / まわりの声・無視する話・条件の帯=淡ティール `#92B5AB`

**画像に入れないもの**: 年(1953・1959・2021・2026)、「12人」「4人」「29%」「3割」、人名・研究機関名、「選択的注意」、音量つまみ(本文20〜28行目のたとえ)、声の高さと方向の説明(36〜48行目)、3人で試す方法(76〜91行目)。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` を流用。作り直さない |
| 記事カバー(`covers/cocktail-party.png`、1280×670) | 未生成 |
| 解説イラスト1(`illustrations/cocktail-party-01.png`、1200×900。教室と、脳の中のイメージ) | 未生成 |
| 解説イラスト2(`illustrations/cocktail-party-02.png`、1200×900。ヘッドホンの左右にちがう話) | 未生成 |
| 解説イラスト3(`illustrations/cocktail-party-03.png`、1200×900。10人のうち約3人) | 未生成 |

生成後、下の「検品チェックリスト」で確かめ、Opus QA(`note-qa`)にかけること。

---

## 1. 記事カバー(`covers/cocktail-party.png`、1280×670)

**タイトルの改行(5行)**:
```
ざわざわした教室でも、
友だちの声が
聞き取れるのはなぜ?
脳が声を選ぶ
「カクテルパーティー効果」
```
いちばん長い5行目(13字)が文字の大きさを決める。IPAPゴシックで仮に組むと、62pxで5行目の右端が x=755(画像の幅の59%)になり、右の絵(x=820〜)に接しない。
5行目のかぎかっこ「」は題の一部なので描く。タイトル全体を囲むかぎかっこは描かない。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background and no frame and no panel.

On the right side of the image, occupying roughly the right third of the width, draw a small, simple classroom scene directly on the cream background. In the lower half of this area, two children sit side by side behind one simple wooden desk, seen from the waist up and turned a little toward each other. The child on the left is the friend who is talking: this child wears terracotta orange (#e08454) clothes and has a smiling, open mouth. The child on the right is the listener: this child wears deep teal (#3a6960) clothes, has a closed, smiling mouth, and looks at the friend with interest. The two children have different simple hairstyles. The desk is flat shadow tone (#bf673c) with a dark brown outline and has nothing on it.

Above the children, draw exactly four speech bubbles, all exactly the same size and all with the same outline thickness. Exactly one of them is terracotta orange: it is just above the friend, and its tail points down to the friend. The other three are light teal (#92b5ab): they are lined up in one row near the top of this area, and their tails point up and outward, away from the two children, because these voices come from other classmates who are outside the picture. The three light teal bubbles are just as large and just as clear as the terracotta one; only the color is different. The listener has no speech bubble. The space above the listener's head and below the row of bubbles stays empty.

On the left side of the image, occupying roughly the left sixty percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
ざわざわした教室でも、
友だちの声が
聞き取れるのはなぜ?
脳が声を選ぶ
「カクテルパーティー効果」
The full title is ざわざわした教室でも、友だちの声が聞き取れるのはなぜ? 脳が声を選ぶ「カクテルパーティー効果」 and every character must match it exactly, with no characters added, removed or changed. The fifth line begins with the Japanese corner bracket 「 and ends with the corner bracket 」; this one pair of brackets is part of the title and must be drawn, and there are no other brackets anywhere. In the fifth line, the word is カクテルパーティー: パ has a small circle mark, a long sound bar ー comes right after パ, ィ is a small ィ, and a second long sound bar ー comes right after ティ. Both long sound bars must be drawn. This word is the name of a way of hearing; the picture has nothing to do with drinks or a party. The question mark at the end of the third line may be drawn either narrow or full width. All five lines use the same font size, about one twelfth of the image height, chosen so that the longest line, the fifth line, fits within the left area on one line without touching the picture. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least five percent of the image width at the left edge. The title does not overlap the children, the desk or the bubbles, and nothing on the right side touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Straight lines must be truly straight, and all sizes, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Voices are drawn in fixed ways. A speech bubble, only where this prompt asks for one, is a flat-colored rounded bubble with a dark brown outline and one small tail, and the only thing inside it is one short, smooth, dark brown wavy line that stands for the sound of a voice. Never put letters, words, fake writing, scribbles, dots, music notes, exclamation marks or question marks inside a speech bubble. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon figures that do not resemble any real person: a cream face with a dark brown outline, two small dark brown dot eyes, a simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes. Everyone looks calm and friendly. Nobody looks sad, lonely, confused, annoyed, scolded or in pain, nobody covers their ears, and nobody cups a hand behind an ear. Do not draw hearing aids, earplugs, bandages, medical equipment, or ears that are crossed out, highlighted or unusually large. Do not draw a realistic brain, a skull, nerves, or a cutaway view of a head or an ear. Do not draw drinks, glasses, cups, bottles, food, a bar, balloons, party hats or party decorations. Do not draw volume knobs, radios, microphones, loudspeakers, phones, books with writing, posters, signs, clocks, flags, logos, brand names, check marks, crosses, prohibition signs, or anything else that this prompt does not ask for. In this image, there are exactly two children and exactly four speech bubbles, one terracotta orange and three light teal, and there are no thought bubbles, no headphones and no arrows.

The only text allowed in the image is the Japanese title above, written once in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**検品チェックリスト(カバー)**:
- [ ] タイトルが確定タイトルと一字一句同じで、指定の5行か。拡大して1字ずつ見る
- [ ] **「カクテルパーティー」の長音記号「ー」が2つともあるか**(「パ」の後と「ティ」の後)。「パ」が「バ」「ハ」に、小さい「ィ」が大きい「イ」になっていないか
- [ ] 「教室」「聞」「取」「脳」「選」「効果」の字の形、「ざ」「わ」「だ」「で」「ぜ」「ぶ」の濁点が正しいか(「聞」が「間」「開」になりやすい)
- [ ] かぎかっこは5行目の1組だけか。ほかの文字・数字・英字が無いか
- [ ] ふき出しは4つで、テラコッタ1つ・淡ティール3つか。**4つとも同じ大きさ・同じ線の太さか**
- [ ] テラコッタのふき出しのしっぽが、話している友だち(テラコッタの服)を向いているか。淡ティールのしっぽが、聞いている子を向いていないか
- [ ] ふき出しの中は波の線1本だけか(文字のような模様が無いか)
- [ ] グラス・飲み物・パーティーの飾りが無いか。耳をふさぐ・耳に手を当てる・困り顔が無いか
- [ ] 文字が絵や端に接していないか

**直らないときの代替**: 絵が合格でタイトルだけ崩れた場合は、1280×670に合わせたあと、左側を塗り直して文字を描く(絵が x=790 より右にあることを先に確かめる)。
下を `title.py` としてリポジトリの外に保存し、`/usr/bin/python3 title.py 元の画像 保存先` で実行する。

```python
import sys
from PIL import Image, ImageDraw, ImageFont
im=Image.open(sys.argv[1]).convert('RGB');assert im.size==(1280,670)
d=ImageDraw.Draw(im);f=ImageFont.truetype('/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf',62)
d.rectangle([0,0,790,670],fill='#fbf3e4')   # 左側を背景色で塗り直す(絵が x=790 より右にあることを先に確かめる)
L=['ざわざわした教室でも、','友だちの声が','聞き取れるのはなぜ?','脳が声を選ぶ','「カクテルパーティー効果」']
assert ''.join(L)=='ざわざわした教室でも、友だちの声が聞き取れるのはなぜ? 脳が声を選ぶ「カクテルパーティー効果」'.replace(' ','')
for y,l in zip((159,247,335,423,511),L):
    d.text((64,y),l,font=f,fill='#483628',anchor='lm',stroke_width=1,stroke_fill='#483628')
im.save(sys.argv[2]);print(sys.argv[2],im.size)
```

---

## 2. 解説イラスト1: 教室と、脳の中のイメージ(`illustrations/cocktail-party-01.png`、1200×900)

本文該当箇所: 10行目の📎(「ふしぎだと思いませんか?」の直後)。
本文との対応: 友だちの声もまわりの声も耳に入る(8行目)/ 耳に届く音の大きさは変わらない(24行目)/ 聞きたい声の処理が強まり、ほかの声はそれにくらべて目立たない(26行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children about a lively classroom at break time. In the lower part, the voices of a friend and of other classmates all reach a child's ears in the same way. In the upper part, a large thought bubble shows that inside the child's mind only the friend's voice stands out.

In the lower part of the image, in the center, draw one child, the listener, sitting behind a simple desk, seen from the front from the waist up, with short hair so that both ordinary ears are visible. The listener wears deep teal (#3a6960) clothes and has a calm, closed, smiling mouth. The listener's head is at about three fifths of the image height from the top.

Around the listener, at about the same height, draw exactly four other children, a little smaller than the listener, all chatting cheerfully with open mouths: two on the left side and two on the right side. The child on the left side nearest to the listener is the friend, who wears terracotta orange (#e08454) clothes and faces the listener. The other three children wear light teal (#92b5ab) clothes and chat among themselves. Simple desks may be drawn in flat shadow tone (#bf673c) with nothing on them.

Each of these four talking children has exactly one speech bubble above the head with its tail pointing to that child, so there are exactly four speech bubbles in the lower part. The friend's bubble is terracotta orange. The other three bubbles are light teal. All four bubbles are exactly the same size, have the same outline thickness, and contain wavy lines of the same height and the same thickness. From each of the four bubbles, one thin dark brown arrow goes toward the listener and ends right next to the listener's nearer ear: two arrows arrive at the ear on the left and two arrows arrive at the ear on the right. All four arrows have exactly the same thickness and the same solid line, and all four really reach the ear. Never make the other voices smaller, thinner, paler, dashed, blocked or stopped on the way to the ears.

In the upper part of the image, centered above the listener's head, draw one large cloud-shaped thought bubble with a cream fill and a dark brown outline, about three quarters of the image width wide and about one third of the image height tall, connected to the top of the listener's head by two or three small round thought dots. Near the top inside the cloud, write 脳の中のイメージ in small bold text. In the middle of the cloud, draw one very large terracotta orange speech bubble with a thick outline and a bold wavy line, at least twice as wide as the friend's bubble in the lower part. Around it, near the left and right ends of the cloud, draw exactly three light teal speech bubbles, the same size as the light teal bubbles in the lower part, with ordinary outlines. They are still there and still visible, but the big terracotta bubble clearly stands out from them. The bubbles in the cloud do not overlap each other. There are no arrows in the cloud. Just below the big terracotta bubble, inside the cloud, write 友だちの声が目立つ in bold.

Next to the friend in the lower part, write 友だちの声 in small bold text close to the friend's bubble. Close to the light teal bubbles on the right side of the lower part, write まわりの声 in small bold text. At the very bottom of the image, centered, write 耳には、どの声も届いている in large bold text.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that no text, person or shape touches or is cut off by the edges. Text does not overlap people, bubbles or arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Straight lines must be truly straight, and all sizes, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Voices are drawn in fixed ways. A speech bubble, only where this prompt asks for one, is a flat-colored rounded bubble with a dark brown outline and one small tail, and the only thing inside it is one short, smooth, dark brown wavy line that stands for the sound of a voice. Never put letters, words, fake writing, scribbles, dots, music notes, exclamation marks or question marks inside a speech bubble. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon figures that do not resemble any real person: a cream face with a dark brown outline, two small dark brown dot eyes, a simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes. Everyone looks calm and friendly. Nobody looks sad, lonely, confused, annoyed, scolded or in pain, nobody covers their ears, and nobody cups a hand behind an ear. Do not draw hearing aids, earplugs, bandages, medical equipment, or ears that are crossed out, highlighted or unusually large. Do not draw a realistic brain, a skull, nerves, or a cutaway view of a head or an ear. Do not draw drinks, glasses, cups, bottles, food, a bar, balloons, party hats or party decorations. Do not draw volume knobs, radios, microphones, loudspeakers, phones, books with writing, posters, signs, clocks, flags, logos, brand names, check marks, crosses, prohibition signs, or anything else that this prompt does not ask for. In this image, there are exactly five children, exactly four speech bubbles in the lower part, and exactly four speech bubbles inside the thought cloud, one large terracotta one and three smaller light teal ones. There is no teacher, there are no headphones, and there is no writing on any wall or board.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these five Japanese phrases, each written exactly once and without any quotation marks or brackets: 脳の中のイメージ / 友だちの声が目立つ / 友だちの声 / まわりの声 / 耳には、どの声も届いている. The slashes only separate the phrases here; do not draw them. Do not draw any numbers, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**検品チェックリスト(イラスト1)**:
- [ ] **下の場面のふき出し4つが、同じ大きさ・同じ線の太さか**(幅を画像で測り、いちばん大きいものと小さいものの差が1割以内)。まわりの声だけ小さい・うすい・点線は不採用
- [ ] **矢印が4本とも同じ太さで、聞く子の耳まで届いているか。**途中で止まる・はね返される絵は不採用
- [ ] **雲の中で、テラコッタのふき出しがはっきり大きいか**(下の場面の2倍以上の幅が目安)。まわりの声3つも、消えずに残っているか
- [ ] 友だちの声=テラコッタ、まわりの声=淡ティールの対応が、下の場面と雲の中で同じか。「友だちの声」「まわりの声」の字が正しいふき出しの近くにあるか
- [ ] 雲が、聞く子の頭につながっているか(友だちの頭からではないか)。雲の中に、本物の脳の絵が無いか
- [ ] 文字は5つだけか(脳の中のイメージ/友だちの声が目立つ/友だちの声/まわりの声/耳には、どの声も届いている)。かぎかっこ・斜線・数字が無いか。「届」「脳」「声」の字の形
- [ ] ふき出しの中に、文字のような模様が無いか
- [ ] 子どもは5人か。みんな楽しそうで、耳をふさぐ子・困った顔の子・ひとりぼっちに見える子がいないか。補聴器が無いか

**直らないときの代替**: まず再生成する。ふき出しの大きさだけがそろわない場合は、合っているふき出しを切り出し、同じ倍率のまま貼り直す。
文字だけの崩れは、その部分を背景色で塗り、IPAPゴシック(`#483628`)で書き直す。雲の中が崩れた場合は、雲の内側を `#FBF3E4` で塗り、テラコッタの角丸(幅260・高さ130)と、淡ティールの角丸(下の場面と同じ大きさ)3つを描き直す。

---

## 3. 解説イラスト2: 左右の耳に、ちがう話(`illustrations/cocktail-party-02.png`、1200×900)

本文該当箇所: 60行目の📎(「そちらに参加者の名前がまぜてあるのです。」の直後)。
本文との対応: 左右の耳に別々の話を流し、片方の話だけを声に出してくり返す(56行目)/ もう片方は無視してよく、そちらに参加者の名前がまぜてある(58行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that explains a listening experiment. One person wears headphones, and a different story plays into each ear. The person repeats one story out loud and ignores the other story, and the person's own name is mixed into the ignored story.

At the very top of the image, centered, write 左右の耳に、ちがう話が流れる in large bold text.

In the center of the image, draw exactly one person, the participant, seen straight from the front from the chest up, with a round head about one quarter of the image height tall. The participant wears light teal (#92b5ab) clothes and simple, ordinary music headphones: one band over the top of the head and one round ear cup on each side, in deep teal (#3a6960) with dark brown outlines, with no cable, no microphone and no logo. The participant has a calm, focused face with the mouth open, talking.

From the left edge area of the image, one long horizontal wavy ribbon in flat terracotta orange (#e08454) with a dark brown outline runs to the right and ends exactly at the ear cup on the left side of the picture. From the right edge area of the image, one long horizontal wavy ribbon in flat light teal (#92b5ab) with a dark brown outline runs to the left and ends exactly at the ear cup on the right side of the picture. Each ribbon stands for one story being played into that ear, and each has one simple arrowhead of its own color at the end that touches the ear cup. The two ribbons are at the same height, have the same length and exactly the same thickness, and have waves of the same height, because both stories are played equally loud. They never cross, never join and never go through the head. There is no writing on the ribbons except the one name card described below.

Above the terracotta ribbon, write くり返すほうの話 in bold. Above the light teal ribbon, write 無視するほうの話 in bold.

In the middle of the light teal ribbon only, place exactly one small cream rounded-rectangle card with a dark brown outline, sitting on the ribbon as if it were one part of that story, and write 自分の名前 on it in bold. This card is a label that stands for the participant's own name: never write any actual person's name anywhere. There is no card on the terracotta ribbon.

Below the terracotta ribbon, to the lower left of the participant's face, draw exactly one speech bubble in flat terracotta orange with its tail pointing to the participant's mouth and one dark brown wavy line inside. It has the same color as the terracotta ribbon, because the participant is repeating that story. Directly below this bubble, write 声に出してくり返す in bold. There is no speech bubble and no thought bubble on the right side, and the participant shows no surprise and no sign of having noticed the name.

At the very bottom of the image, centered, write 無視するほうに、自分の名前がまぜてある in bold.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that no text, person or shape touches or is cut off by the edges. Text does not overlap the ribbons, the person or the bubble.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Straight lines must be truly straight, and all sizes, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Voices are drawn in fixed ways. A speech bubble, only where this prompt asks for one, is a flat-colored rounded bubble with a dark brown outline and one small tail, and the only thing inside it is one short, smooth, dark brown wavy line that stands for the sound of a voice. Never put letters, words, fake writing, scribbles, dots, music notes, exclamation marks or question marks inside a speech bubble. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon figures that do not resemble any real person: a cream face with a dark brown outline, two small dark brown dot eyes, a simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes. Everyone looks calm and friendly. Nobody looks sad, lonely, confused, annoyed, scolded or in pain, nobody covers their ears, and nobody cups a hand behind an ear. Do not draw hearing aids, earplugs, bandages, medical equipment, or ears that are crossed out, highlighted or unusually large. Do not draw a realistic brain, a skull, nerves, or a cutaway view of a head or an ear. Do not draw drinks, glasses, cups, bottles, food, a bar, balloons, party hats or party decorations. Do not draw volume knobs, radios, microphones, loudspeakers, phones, books with writing, posters, signs, clocks, flags, logos, brand names, check marks, crosses, prohibition signs, or anything else that this prompt does not ask for. In this image, there is exactly one person, exactly two ribbons, exactly one speech bubble and exactly one name card. There are no other people, no experimenter, no computer, no table and no laboratory equipment.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these six Japanese phrases, each written exactly once and without any quotation marks or brackets: 左右の耳に、ちがう話が流れる / くり返すほうの話 / 無視するほうの話 / 自分の名前 / 声に出してくり返す / 無視するほうに、自分の名前がまぜてある. The slashes only separate the phrases here; do not draw them. Do not draw any numbers, other text, letters, English words, the letters L or R, personal names, symbols used as text or color codes anywhere in the image.
```

**検品チェックリスト(イラスト2)**:
- [ ] **「自分の名前」のカードが、淡ティールの「無視するほうの話」の側にあるか。**テラコッタの側にあったら不採用
- [ ] **口から出るふき出しが、「くり返すほうの話」と同じテラコッタか。**しっぽが口を向いているか
- [ ] 2本の帯が、同じ太さ・同じ長さで、それぞれ別の耳あてに届いているか。頭の中を通る・つながる・片方が細い絵は不採用
- [ ] 実在しそうな人名・「〇〇さん」・英字の名前・「L」「R」が書かれていないか
- [ ] 文字は6つだけか(左右の耳に、ちがう話が流れる/くり返すほうの話/無視するほうの話/自分の名前/声に出してくり返す/無視するほうに、自分の名前がまぜてある)。「無視」「流」「返」の字の形
- [ ] 参加者は1人で、ふつうのヘッドホンをしているか。補聴器・医療の検査・コードにつながれた絵に見えないか
- [ ] 「!」や驚いた顔など、名前に気づいた様子が無いか

**直らないときの代替**: 絵が合格で文字やカードだけ崩れた場合は、その部分を塗り直して PIL で書く(カードはクリームの角丸、幅200・高さ64、線の太さ5、文字の大きさ32が目安)。
カードがテラコッタの側に出た場合は、カードを消して帯を描き足すより、再生成するほうが確実。

---

## 4. 解説イラスト3: 10人いたら、気づくのは約3人(`illustrations/cocktail-party-03.png`、1200×900)

本文該当箇所: 66行目の📎(「10人いたら、気づくのは3人ほどという割合です。」の直後)。
本文との対応: 12人のうち4人、たしかめの実験では29%で、どちらも約3割(62〜64行目)/ 片方の耳の話をくり返しながら、という条件での数字(68行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a very simple, friendly picture-book count chart for children made of ten identical person symbols, three of them colored and seven of them not colored. It is not a technical chart: there are no axes, no grids, no bars, no pie and no percentages.

At the top of the image, centered, draw one wide rounded rectangle banner in flat light teal (#92b5ab) with a dark brown outline, about three quarters of the image width wide, and write 片方の耳の話をくり返す実験では on it in large bold text on one line. This condition is important, so it must be easy to read. Below the banner, centered, write 10人いたら、自分の名前に気づくのは約3人 in bold on one line.

In the middle of the image, draw exactly ten person symbols in exactly two rows with exactly five symbols in each row: five in the upper row and five in the lower row, evenly spaced, with the two rows exactly lined up and with a clear empty gap between all neighbouring symbols. Every symbol is the same simple shape: a round head joined to rounded shoulders in one single outline, cut off straight at the chest, with no face, no hair, no arms, no legs and no clothes details. All ten symbols have exactly the same shape, the same size, the same upright position and the same outline thickness.

Exactly three symbols are colored: the first, second and third symbols from the left in the upper row are completely filled with flat terracotta orange (#e08454). The other seven symbols, which are the fourth and fifth symbols in the upper row and all five symbols in the lower row, are filled with the same cream as the background, so only their dark brown outline shows. No symbol is partly colored, and no other color is used for the symbols. The seven cream symbols are not faded, not smaller, not bent, not crossed out and not separated from the others: they are simply people who did not notice, and there is nothing wrong with them.

Below the two rows, draw a simple key on one line, centered, made of two small squares with words. The first square is terracotta orange with a dark brown outline, followed by 気づいた人 約3人. The second square is cream with a dark brown outline, followed by 気づかなかった人 約7人. The key uses plain squares, not person symbols, so that there are still only ten person symbols in the whole image.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that no text, person or shape touches or is cut off by the edges. Text does not overlap the symbols.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Straight lines must be truly straight, and all sizes, counts and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. The background is one plain flat cream. Do not introduce any other colors such as yellow, mustard, green, beige, tan, skin color, white, gray, black, light blue, blue, red, pink or purple, and do not use gradients, glows, sparkles, soft shading, paper textures, blur or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters, numbers or symbols other than the text that is explicitly allowed at the end of this prompt. All text is flat dark brown (#483628), never black, with no shadow and no outline in another color. Voices are drawn in fixed ways. A speech bubble, only where this prompt asks for one, is a flat-colored rounded bubble with a dark brown outline and one small tail, and the only thing inside it is one short, smooth, dark brown wavy line that stands for the sound of a voice. Never put letters, words, fake writing, scribbles, dots, music notes, exclamation marks or question marks inside a speech bubble. People, only where this prompt asks for them, are simple, round, imaginary picture-book cartoon figures that do not resemble any real person: a cream face with a dark brown outline, two small dark brown dot eyes, a simple mouth, plain dark brown hair, no nose detail, no blush and plain one-color clothes. Everyone looks calm and friendly. Nobody looks sad, lonely, confused, annoyed, scolded or in pain, nobody covers their ears, and nobody cups a hand behind an ear. Do not draw hearing aids, earplugs, bandages, medical equipment, or ears that are crossed out, highlighted or unusually large. Do not draw a realistic brain, a skull, nerves, or a cutaway view of a head or an ear. Do not draw drinks, glasses, cups, bottles, food, a bar, balloons, party hats or party decorations. Do not draw volume knobs, radios, microphones, loudspeakers, phones, books with writing, posters, signs, clocks, flags, logos, brand names, check marks, crosses, prohibition signs, or anything else that this prompt does not ask for. In this image, the ten person symbols have no faces at all, and there are no cartoon children, no speech bubbles, no sound waves, no headphones, no arrows and no ears.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these four Japanese phrases, each written exactly once and without any quotation marks or brackets: 片方の耳の話をくり返す実験では / 10人いたら、自分の名前に気づくのは約3人 / 気づいた人 約3人 / 気づかなかった人 約7人. The slashes only separate the phrases here; do not draw them. The only numbers allowed in the image are the 10, 3 and 7 inside these phrases. Do not number the person symbols, and do not draw any other numbers, percent signs, other text, letters, English words, symbols used as text or color codes anywhere in the image.
```

**検品チェックリスト(イラスト3)**:
- [ ] **人のしるしがちょうど10個か**(5個×2段)。指で1つずつ数え、下の `count03.py` でも確かめる
- [ ] **色つきがちょうど3個か。**半分だけ色がついたしるしが無いか
- [ ] **「片方の耳の話をくり返す実験では」が図の中にあり、すぐ読めるか**
- [ ] 数字は「10」「3」「3」「7」だけか。「気づいた人 約3人」がテラコッタの四角、「気づかなかった人 約7人」がクリームの四角の横にあるか。「約」が抜けていないか
- [ ] 10個とも同じ形・同じ大きさか。気づかなかった7人が、うすい・小さい・うつむく・×印になっていないか
- [ ] しるしに顔が無いか。凡例に人の形が使われていないか(11個以上に見えるため)
- [ ] 「気づ」が「気ず」になっていないか。「験」「返」の字の形。かぎかっこ・斜線・「%」が無いか

**個数を数えるコマンド**(`count03.py` としてリポジトリの外に保存し、`/usr/bin/python3 count03.py illustrations/cocktail-party-03.png` で実行)。
仮の図で確認済み: 正しい図は「合格の目安」(1152×864 の JPEG を経て拡大した図でも同じ)、色つき4個の図・12個の図は「要確認」になる。しるしどうしが接していると正しく数えられないので、最後は目視で決める。

```python
import sys
import numpy as np
from PIL import Image
im=np.asarray(Image.open(sys.argv[1]).convert('RGB'),float);H,W,_=im.shape
dist=lambda c:np.sqrt(((im-np.array(c,float))**2).sum(2))
ink=dist((0xfb,0xf3,0xe4))>60          # 背景のクリーム以外
te=dist((0xe0,0x84,0x54))<45           # テラコッタ
def bands(m,gap):
    out=[]
    for i in np.where(m)[0]:
        if out and i-out[-1][1]<=gap:out[-1][1]=i
        else:out.append([i,i])
    return out
rows=[r for r in bands(ink.sum(1)>W*0.004,int(H*0.008)) if r[1]-r[0]>H*0.13]  # 背の高い段=人の段
total=col=0
for k,(a,b) in enumerate(rows):
    cs=[c for c in bands(ink[a:b+1].any(0),int(W*0.006)) if c[1]-c[0]>W*0.05]
    fl=[te[a:b+1,x:y+1].mean()>0.3 for x,y in cs]
    total+=len(cs);col+=sum(fl)
    print('%d段目 y=%d-%d: %d個 [%s] 幅%s'%(k+1,a,b,len(cs),' '.join('色' if v else '白' for v in fl),[int(y-x) for x,y in cs]))
print('人のしるし %d個 / 色つき %d個 → %s'%(total,col,'合格の目安' if (total,col)==(10,3) else '要確認(目視で数える)'))
```

### 代替案: PIL で描く(Gemini で数が合わないとき)

2回生成しても、10個・3個にならない場合は、こちらに切り替える。下を `fix03.py` としてリポジトリの外に保存し、`/usr/bin/python3 fix03.py illustrations/cocktail-party-03.png` で実行する。1200×900 で出力される。実行して、上の `count03.py` で「合格の目安」になることを確認済み。

座標(1200×900、単位はピクセル):

| 部品 | 位置と大きさ |
|---|---|
| 条件の帯 | x=150〜1050、y=65〜145。淡ティール。文字は中心(600, 105)、大きさ46 |
| 見出し | 中心(600, 212)、大きさ44 |
| 人のしるし(各、幅140・高さ190) | 中心 x=220・410・600・790・980。上の端 y=280(上の段)・520(下の段) |
| 色つきの3個 | 上の段の x=220・410・600。ほかの7個はクリーム |
| 凡例の四角(44×44) | 左上が(170, 783)=テラコッタ、(590, 783)=クリーム。文字は四角の右、中心 y=805、大きさ38 |

```python
import sys
from PIL import Image, ImageDraw, ImageFont
F='/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CR,TE,LT,BR='#fbf3e4','#e08454','#92b5ab','#483628'
S=3  # 三倍で描いて縮小する(線のギザギザを防ぐ)
im=Image.new('RGB',(1200*S,900*S),CR);d=ImageDraw.Draw(im)
def text(x,y,t,size,anchor='mm'):
    f=ImageFont.truetype(F,size*S)
    d.text((x*S,y*S),t,font=f,fill=BR,anchor=anchor,stroke_width=S,stroke_fill=BR)
    b=d.textbbox((x*S,y*S),t,font=f,anchor=anchor,stroke_width=S)
    assert b[0]>=50*S and b[2]<=1150*S,('文字が左右の余白に入った',t)
def person(cx,top,fill):
    """頭と肩をつないだ、顔のない人のしるし。幅140・高さ190。cx=中心、top=頭の上の端"""
    def shape(g,col):  # g=内側へ縮める量
        d.rounded_rectangle([(cx-70+g)*S,(top+92+g)*S,(cx+70-g)*S,(top+250-g)*S],(58-g)*S,fill=col)
        d.ellipse([(cx-46+g)*S,(top+g)*S,(cx+46-g)*S,(top+92-g)*S],fill=col)
        d.rectangle([(cx-20+g)*S,(top+80)*S,(cx+20-g)*S,(top+110)*S],fill=col)
    shape(0,BR);shape(5,fill)
    d.rectangle([(cx-72)*S,(top+190)*S,(cx+72)*S,(top+252)*S],fill=CR)   # 肩から下を切る
    d.rectangle([(cx-70)*S,(top+185)*S,(cx+70)*S,(top+190)*S],fill=BR)   # 下の線

# 条件の帯
d.rounded_rectangle([150*S,65*S,1050*S,145*S],24*S,fill=LT,outline=BR,width=4*S)
text(600,105,'片方の耳の話をくり返す実験では',46)
text(600,212,'10人いたら、自分の名前に気づくのは約3人',44)
# 人のしるし: 横5個×2段=10個。上の段の左から3個だけがテラコッタ
XS,TOPS=[220,410,600,790,980],[280,520]
people=[(x,t) for t in TOPS for x in XS]
assert len(people)==10
for i,(x,t) in enumerate(people):person(x,t,TE if i<3 else CR)
# 凡例
for x,col,t in ((170,TE,'気づいた人 約3人'),(590,CR,'気づかなかった人 約7人')):
    d.rounded_rectangle([x*S,783*S,(x+44)*S,827*S],6*S,fill=col,outline=BR,width=4*S)
    text(x+62,805,t,38,'lm')
im.resize((1200,900),Image.LANCZOS).save(sys.argv[1]);print(sys.argv[1],Image.open(sys.argv[1]).size)
```

---

## 全画像に共通の検品チェックリスト

- [ ] サイズ: カバーは **1280×670**、イラスト1〜3は **1200×900**。まず今のサイズを確かめる:
  ```bash
  for f in covers/cocktail-party.png illustrations/cocktail-party-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;print(sys.argv[1],Image.open(sys.argv[1]).size)" $f; done
  ```
- [ ] サイズがちがう場合は、下のコマンドで合わせる(縦横の比を保ち、はみ出す分だけ中央から切り落とす。引き伸ばさない)。切り落としが元の1割を超えるときは止まるので、再生成する。元の画像は別に残しておく。
  引数は「元の画像・保存先・幅・高さ」。イラストは最後を `1200 900` にする:

```bash
/usr/bin/python3 - covers/cocktail-party.png covers/cocktail-party.png 1280 670 <<'EOF'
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
- [ ] 色: パレット外の色が目立たないか。下のどれかが1%を超えたら目視で確かめ、直すか再生成する(肌色・ベージュ・灰色はこの判定にかかりにくいので、目でも見る):
  ```bash
  for f in covers/cocktail-party.png illustrations/cocktail-party-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g),'黒',f(lambda r,g,b:r<45 and g<45 and b<45))" $f; done
  ```
- [ ] 文字の色がダークブラウンか(ほぼ黒なら `#483628` に寄せる)
- [ ] 英語の指示文・色コード・指定していない文字や数字が描き込まれていないか
- [ ] お酒・グラス・パーティーの飾りが無いか
- [ ] 実在の人に見える顔・写真風の絵が無いか。補聴器・耳をふさぐ手・悲しそうな人が無いか

**📎マーカーとの照合**(2026-12-24 に確認。3つとも一致):
- `illustrations/cocktail-party-01.png` … `articles/cocktail-party.md` 10行目
- `illustrations/cocktail-party-02.png` … 同 60行目
- `illustrations/cocktail-party-03.png` … 同 66行目
