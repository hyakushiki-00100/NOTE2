# 流星群の記事 画像生成プロンプト・作図スクリプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-24)の `articles/ryuseigun.md` の行番号。整形後は `articles/ryuseigun.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(24行目)→ イラスト2(46行目)→ イラスト3(76行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「流星群」(`articles/ryuseigun.md`)用イラスト一式。
**確定タイトル**: 「流星群は、なぜ毎年同じころに見えるの? 地球が年に1回横切る、宇宙の「つぶの帯」」(40字。コードで計数し、本文2行目と一致。「?」・数字・直後のスペースは半角。**「つぶの帯」のかぎかっこは題の一部**)
**用途**: カバーは Gemini に貼り付けるプロンプト(生成はオーナー)。**解説イラスト3枚は PIL の作図が主**で、Gemini 用のプロンプトは用意しない。尾の向き・交わる場所の数・1点から広がる向きの1か所のまちがいで、本文と反対の説明になるため。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` をそのまま使う。作り直さない |
| 記事カバー(`covers/ryuseigun.png`、1280×670) | 未生成(下のプロンプトでオーナーが生成) |
| 解説イラスト1(`illustrations/ryuseigun-01.png`、1200×900、空気に飛びこむつぶ) | PIL で作図・配置済み(2026-12-24)。`check_figs.py` 合格、目視確認済み |
| 解説イラスト2(`illustrations/ryuseigun-02.png`、1200×900、つぶの帯を横切る地球) | 同上 |
| 解説イラスト3(`illustrations/ryuseigun-03.png`、1200×900、放射点) | 同上 |

---

## 判断の記録(`writer`/`note-qa` の確認対象)

**イラスト2: 帯と地球の通り道が交わる場所を、1か所にした方法**
- 平らな図に、太陽を回る細長い輪(帯)と、地球の通り道の輪をかくと、線は必ず2か所(偶数回)で重なる。そのままだと「年に2回」に見え、本文42行目の「1年に1回」と合わない。
- 帯をとちゅうで切る案は、使わなかった。「つぶも太陽のまわりを回っていて、帯は川のように流れています」(本文48行目)に合わず、もう1か所をかくすことにもなるため。
- そこで、**立体のまま計算して、ななめ上から見た図**にした。帯の輪は、地球の通り道の面に対してかたむいている。通り道の面をつらぬくのは2か所で、太陽からのきょりは1.00(地球のいる所)と1.32(通り道の外)。だから、通り道の線と本当に交わるのは1か所だけ。
- 絵の上で重なるもう1か所(左下)は、帯が通り道の**下**を通る所。通り道の内がわを面としてぬって帯をかくし、かくれた帯を点線で示し、「ここは、通り道の下をくぐる」と添えた。この言葉は📎に無い、足した言葉。
- 本物でも、流星群のもとの天体の通り道は、ふつう地球の通り道の面に対してかたむいている。図のかたむきと形は見やすさで決めた値で、特定の流星群のものではない(ペルセウス座流星群などの値ではない)。2か所とも地球の通り道の近くを通り、年に2回の流星群になる天体もあるが、本文であつかわないので、図にも書かない(この項目は作図担当の知識によるもので、出典では確かめていない)。
- 本文に、帯がかたむいていることの説明は無い。気になる場合は、本文に1文足すか、図の言葉をけずるかを `writer`/`note-qa` が判断する。

**イラスト2: そのほか**
- 地球の進む向きは、北から見た反時計回り。奥の側にいる地球は、画面の左へ進む。
- すい星は、帯の上の、太陽からいちばん遠い所に置いた。尾は太陽と反対の向き。本物のすい星は、太陽から遠いと尾がほとんど見えないので、尾は小さくした(すい星と分かるように残した)。
- 時計に見えないように、通り道をななめから見た横長の形にし、目もりを付けず、太陽を左に寄せた。

**イラスト1**
- 炎に見えないように、光はクリームと淡いティールだけにし、ふちをなめらかにした(オレンジは、つぶ・家の屋根・矢印だけ)。
- 📎に無い言葉は、題「流れ星の正体は、小さなつぶ」(本文14行目)、「進む向き」「地球の空気」(本文16行目)。
- 空気は、地面に近いほどこみ合う短い線でかいた。空気の上のはしに、はっきりした境目は引いていない。
- 縮尺どおりだと、地上100キロに対して家は見えない大きさなので、「つぶや家は、見やすいように大きくかいています」とした。

**イラスト3**
- 流れ星の長さは、放射点から先(光る側)までのきょりの45%。全部を同じ割合にしたので、はなれるほど長い。先が太く明るく、尾は放射点の側で細い。
- 足した言葉: 題「道と流れ星は、見え方が同じ」(本文74行目)、「1点に集まって見える道」「1点から広がって見える流れ星」「遠くの1点」(本文72〜74行目)。
- 夜空の点は乱数で散らしたもので、実在の星座ではない。道のまん中の点線は、三角の山に見えないように足した(線路の枕木には見えない縦の点線)。
- 11本を1枚にかいたが、一度に全部が流れるという意味ではない。気になる場合は、キャプションで「何本も重ねてかいた図」と補うとよい。

**カバー**: 夜空の流れ星だけにした。つぶの帯・地球・すい星まで入れると、小さい表示で何の絵か分からなくなり、尾の向きのまちがいも起きやすいため。帯はイラスト2で見せる。

**全画像共通**: ☆の形・炎・黒・紺・黄色は使わない。色は CLAUDE.md の4色と陰影・淡色だけ。人・顔・実在の星座・線路はかかない。

---

## 1. 記事カバー(`covers/ryuseigun.png`, 1280×670)

左にタイトル、右にパネル(夜空の流れ星3本と、丘の上の家)。

**改行(5行)**:
- 大きく: 流星群は、/なぜ毎年同じころに/見えるの?
- 小さめに(約4分の3): 地球が年に1回横切る、/宇宙の「つぶの帯」

IPAPゴシックの仮組みでは、大78px・小60pxで、いちばん長い2行目の右端が x=704。右のパネル(x=816〜)に重ならない。

### 主案: Gemini

下のコードブロックを丸ごとコピーして貼る。画風・色・禁止事項も全部入っている。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream (#fbf3e4) background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the panel is a quiet night scene seen from the ground: a flat deep teal (#3a6960) night sky filling the upper four fifths, and one low, gently curved light teal (#92b5ab) hill along the bottom with a dark brown outline. On the hill stands one small simple house with a cream wall, a terracotta orange (#e08454) roof and a darker terracotta (#bf673c) door, and one small round light teal tree beside it. The night sky is always deep teal, never black, navy or blue.

In the sky there are exactly three meteors, one large one in the upper middle, one medium one lower on the left, and one small one on the right, with wide empty sky between them. All three travel in exactly the same direction, diagonally down from the upper right toward the lower left, and their three trails are parallel to each other. Each meteor is one smooth, straight, slender streak of light shaped like a very long thin drop: its front end, at the lower left, is a small plain round dot of cream light, and its trail stretches out behind it toward the upper right, getting steadily thinner until it ends in a fine point. The trail is always behind the direction of travel, so the thin end is always at the upper right and the round bright end is always at the lower left. The streaks are cream with a narrow light teal edge. The front end is a simple round dot, never a five-pointed star, never a sparkle and never a ball of fire. The trails have clean smooth edges, with no flames, no flickering tongues, no smoke, no zigzags, no curls and no rainbow stripes. None of the meteors touches the hill, the house, the tree, another meteor or the outline of the panel.

The rest of the sky has only about ten tiny plain round cream dots, scattered unevenly and far apart. They are simple dots, never pointed star shapes, they are not joined by lines, and they do not form any constellation. There is no Moon.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
流星群は、
なぜ毎年同じころに
見えるの?
地球が年に1回横切る、
宇宙の「つぶの帯」
The first three lines are large and all the same size. The last two lines are smaller, about three quarters of the size of the first three lines, and both the same size, with a slightly wider space between the third line and the fourth line. Read as one sentence, the full title is:
流星群は、なぜ毎年同じころに見えるの? 地球が年に1回横切る、宇宙の「つぶの帯」
Every character in the five lines must match it exactly, with no characters added, removed or changed, and the title is drawn only once. The Japanese corner brackets around つぶの帯 in the fifth line are part of the title and must be drawn, one opening bracket before つ and one closing bracket after 帯; there are no other brackets anywhere in the image. The first word is 流星群, three characters, and its last character is 群 with 君 on the left and 羊 on the right, never 郡. The second line contains 毎年, with 毎, never 海 and never 母. The fourth line contains the single digit one followed by 回, and the word 横切る, where 横 has the tree radical on the left. The word 宇宙 is written with two different characters, 宇 first and 宙 second. The word つぶ has two hiragana characters, つ and ぶ, and ぶ has two small voicing marks. The last character of the title is 帯, meaning belt, never 滞 and never 常. The question mark at the end of the third line may be drawn either narrow or full width. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least four percent of the image width at the left edge. The title and the panel must not touch or overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as white, beige, yellow, gold, red, pink, purple, blue, navy, light blue, bright green, gray or black, and do not use gradients, glows, halos, sparkles, lens flares, soft shading, drop shadows or transparency. The color codes are instructions for you only; never write color codes into the image. The mood is calm, wondering and gentle.

Do not draw any people, children, faces, hands, animals or characters, and never give the meteors, the house, the tree or the hill a face, eyes, a mouth, arms or legs. Do not draw planets, the Sun, the Moon, comets, rockets, satellites, telescopes, craters, explosions, falling rocks hitting the ground, light in the windows, arrows, star-shaped symbols or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written once in those five lines, and the only digit in the image is the single digit inside the title. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image, and leave the panel completely free of writing.
```

**検品**:
- [ ] **タイトルが一字一句同じか(最重要)**。まちがいやすい字: 「群」→「郡」、「毎」→「海」、「横」、「宇宙」の順、「帯」→「滞」「常」、「1回」、「ぜ」「じ」「ぶ」「が」の濁点
- [ ] 「つぶの帯」のかぎかっこが、開く・閉じるの1組だけあるか
- [ ] タイトルが2回描かれていないか。5行の改行と、大3行・小2行の大きさが指定どおりか。端やパネルに接していないか
- [ ] **流れ星の尾が、進む向きの後ろ(右上)にあるか**。丸く明るい先が左下、細い尾が右上。1本でも逆なら不採用
- [ ] 3本の流れ星が同じ向きか
- [ ] ☆の形・きらきらの形・炎・けむり・虹色の尾が無いか。空の点が☆になっていないか
- [ ] 夜空がディープティールか(黒・紺・青なら不採用)。黄色(窓の明かり・星・月)が無いか
- [ ] 月・惑星・すい星・星座の線・人・顔・題のほかの文字が無いか

**直し方**: 題の文字だけがくずれたときは、下のスクリプトで左の題だけを焼き直す(右の絵は残る)。パネルの左はしが x=816 より左にあるときは `PX` をその位置に変える。流れ星の向きや形のまちがいは再生成する。

サイズが1280×670でないときは、先に切り落としで合わせる(引き伸ばさない。切り落としが1割を超えるときは止まるので、再生成する):

```bash
/usr/bin/python3 - <Geminiの元画像> covers/ryuseigun.png <<'PY'
import sys
from PIL import Image
src, dst, TW, TH = sys.argv[1], sys.argv[2], 1280, 670
im = Image.open(src).convert('RGB'); w, h = im.size; r = TW / TH
nw, nh = (round(h * r), h) if w / h > r else (w, round(w / r))
if nw < w * .9 or nh < h * .9: sys.exit('切り落としが1割を超える(%dx%d)。再生成する' % (w, h))
x, y = (w - nw) // 2, (h - nh) // 2
im.crop((x, y, x + nw, y + nh)).resize((TW, TH), Image.LANCZOS).save(dst)
print(dst, Image.open(dst).size)
PY
```

### 題だけの焼き直し: PIL

見本の画像(パネルだけの仮のもの)で、題だけが入れかわり、右のパネルが残ることを確かめた(2026-12-24)。本物の Gemini の画像ではまだ試していない。

```bash
/usr/bin/python3 - covers/ryuseigun.png covers/ryuseigun-title.png <<'PY'
# 流星群のカバー(1280×670)で、Gemini の画像の左の題だけを、正しい文字で焼き直す。右の絵は残る。
# 使い方: /usr/bin/python3 make_cover.py <Geminiの画像(1280×670)> <出力(入力とは別のファイル)>
import sys, os
from PIL import Image, ImageDraw, ImageFont
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, BROWN = '#FBF3E4', '#483628'
W, H, S = 1280, 670, 3
BIG, SMALL = ['流星群は、', 'なぜ毎年同じころに', '見えるの?'], ['地球が年に1回横切る、', '宇宙の「つぶの帯」']
TITLE = '流星群は、なぜ毎年同じころに見えるの? 地球が年に1回横切る、宇宙の「つぶの帯」'
assert ''.join(BIG) + ' ' + ''.join(SMALL) == TITLE and len(TITLE) == 40
PX = 816                       # 右のパネルの左はし。題はこれより左
src, out = sys.argv[1:3]
assert os.path.abspath(src) != os.path.abspath(out), '出力は別のファイルにする'
g = Image.open(src).convert('RGB'); assert g.size == (W, H), g.size
im = g.resize((W * S, H * S), Image.LANCZOS); d = ImageDraw.Draw(im)
d.rectangle([0, 0, (PX - 16) * S, H * S], fill=CREAM)
y = 78
for lines, size, step in ((BIG, 78, 110), (SMALL, 60, 92)):
    f = ImageFont.truetype(FONT, size * S)
    for t in lines:
        d.text((60 * S, y * S), t, font=f, fill=BROWN, anchor='la', stroke_width=S, stroke_fill=BROWN)
        b = d.textbbox((60 * S, y * S), t, font=f, anchor='la', stroke_width=S)
        print('%s: x=%d-%d y=%d-%d' % (t, b[0] // S, b[2] // S, b[1] // S, b[3] // S)); assert b[2] / S < PX - 16 and b[3] / S < H - 40
        y += step
    y += 16
im.resize((W, H), Image.LANCZOS).save(out)
print(out, Image.open(out).size)
PY
```

できた画像を確かめてから、`covers/ryuseigun.png` に置きかえる。

---

## 2. 解説イラスト(3枚を1つのスクリプトで作る)

- 出力: 1200×900 の PNG が3枚。引数は出力先のディレクトリ。
- 文字のはみ出し・文字どうしの重なり・32ピクセルより小さい字があると、スクリプトが止まる。
- 検査スクリプトが作図の計算も読むので、下の中身を `make_figs.py` という名前で保存して使う。

```python
# 流星群の解説イラスト3枚(1200×900)を PIL で作図する。
# 使い方: /usr/bin/python3 make_figs.py <出力ディレクトリ>
#   → ryuseigun-01.png(空気に飛びこむつぶ) -02.png(つぶの帯を横切る地球) -03.png(放射点)
import sys, os, math, random
from PIL import Image, ImageDraw, ImageFont

OUT = sys.argv[1]
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
W, H, S = 1200, 900, 3   # 3倍で描いて縮小する(線のふちをなめらかにする)
MIN_SIZE = 32            # これより小さい字は使わない(幅390ピクセルに縮めて約10ピクセル)
sin, cos, rad = math.sin, math.cos, math.radians

class Canvas:
    def __init__(self):
        self.im = Image.new('RGB', (W * S, H * S), CREAM)
        self.d = ImageDraw.Draw(self.im)
        self.boxes = []
    def P(self, pts): return [(x * S, y * S) for x, y in pts]
    def dot(self, c, r, fill):
        self.d.ellipse([(c[0] - r) * S, (c[1] - r) * S, (c[0] + r) * S, (c[1] + r) * S], fill=fill)
    def line(self, pts, fill=BROWN, width=4):
        """両はしと角が丸い線"""
        self.d.line(self.P(pts), fill=fill, width=round(width * S), joint='curve')
        for p in (pts[0], pts[-1]): self.dot(p, width / 2, fill)
    def poly(self, pts, fill=None, outline=BROWN, width=4):
        if fill: self.d.polygon(self.P(pts), fill=fill)
        if outline: self.line(list(pts) + [pts[0], pts[1]], outline, width)
    def circle(self, c, r, fill, outline=BROWN, width=4):
        self.dot(c, r, outline); self.dot(c, r - width, fill)
    def rrect(self, box, r=18, fill=CREAM, outline=BROWN, width=4):
        self.d.rounded_rectangle([v * S for v in box], radius=r * S, fill=fill, outline=outline, width=round(width * S))
    def text(self, xy, s, size, fill=BROWN, anchor='mm', bold=True):
        assert size >= MIN_SIZE, (s, size)
        f = ImageFont.truetype(FONT, size * S)
        sw = max(1, round(size * S / 45)) if bold else 0
        q = (xy[0] * S, xy[1] * S)
        self.d.text(q, s, font=f, fill=fill, anchor=anchor, stroke_width=sw, stroke_fill=fill)
        b = [v / S for v in self.d.textbbox(q, s, font=f, anchor=anchor, stroke_width=sw)]
        assert b[0] >= 20 and b[1] >= 12 and b[2] <= W - 20 and b[3] <= H - 12, ('はみ出し', s, b)
        for t, o in self.boxes:   # 文字どうしの重なり
            assert b[2] <= o[0] or o[2] <= b[0] or b[3] <= o[1] or o[3] <= b[1], ('文字の重なり', s, t)
        self.boxes.append((s, b))
        return b
    def tag(self, c, lines, size=38):
        """クリームの札。中心 c"""
        f = ImageFont.truetype(FONT, size * S)
        w = max(self.d.textlength(t, font=f) / S for t in lines) / 2 + 24
        h = len(lines) * size * 1.3 / 2 + 11
        self.rrect((c[0] - w, c[1] - h, c[0] + w, c[1] + h), 20, CREAM, BROWN, 4)
        for i, t in enumerate(lines): self.text((c[0], c[1] + (i - (len(lines) - 1) / 2) * size * 1.3), t, size)
    def lead(self, a, b):
        """引き出し線。b の側に点"""
        self.line([a, b], CREAM, 12); self.dot(b, 12, CREAM); self.line([a, b], BROWN, 5); self.dot(b, 8, BROWN)
    def arrow(self, pts, fill, w=14, hd=36, both=False):
        """pts をたどる矢印。先は最後の点(both なら両はし)。茶色のふちつき"""
        tris = []
        for (x0, y0), (x1, y1) in [(pts[-2], pts[-1])] + ([(pts[1], pts[0])] if both else []):
            n = math.hypot(x1 - x0, y1 - y0); u = ((x1 - x0) / n, (y1 - y0) / n)
            tris.append([(x1 + u[0] * hd, y1 + u[1] * hd), (x1 - u[1] * hd * .62, y1 + u[0] * hd * .62), (x1 + u[1] * hd * .62, y1 - u[0] * hd * .62)])
        self.line(pts, BROWN, w + 7)
        for t in tris: self.poly(t, fill, BROWN, 7)
        self.line(pts, fill, w)
        for t in tris: self.d.polygon(self.P(t), fill=fill)
    def taper(self, tail, head, r, fill, grow=0, r0=.8, power=.75):
        """tail で細く、head で太く丸い、なめらかな筋"""
        n = max(2, int(math.dist(tail, head)))
        for i in range(n + 1):
            t = i / n
            self.dot((tail[0] + (head[0] - tail[0]) * t, tail[1] + (head[1] - tail[1]) * t), r0 + (r - r0) * t ** power + grow, fill)
    def panel(self, box, fill, r=34): return Panel(self, box, fill, r)
    def save(self, name):
        os.makedirs(OUT, exist_ok=True)
        p = os.path.join(OUT, name)
        self.im.resize((W, H), Image.LANCZOS).save(p)
        print(p, Image.open(p).size)

class Panel:
    """中身を別に描いて、角の丸い枠で切りぬく。with で使う"""
    def __init__(self, C, box, fill, r): self.C, self.b, self.f, self.r = C, box, fill, r
    def __enter__(self):
        C = self.C; self.keep = C.im
        C.im = Image.new('RGB', C.im.size, self.f); C.d = ImageDraw.Draw(C.im)
    def __exit__(self, *a):
        C = self.C; m = Image.new('L', C.im.size, 0); b = [v * S for v in self.b]
        ImageDraw.Draw(m).rounded_rectangle(b, radius=self.r * S, fill=255)
        self.keep.paste(C.im, (0, 0), m); C.im = self.keep; C.d = ImageDraw.Draw(C.im)
        C.d.rounded_rectangle(b, radius=self.r * S, outline=BROWN, width=6 * S)

def house(C, x, y, k=1.0):
    C.poly([(x - 34 * k, y), (x - 34 * k, y - 44 * k), (x + 34 * k, y - 44 * k), (x + 34 * k, y)], CREAM, BROWN, 4)
    C.poly([(x - 48 * k, y - 42 * k), (x, y - 86 * k), (x + 48 * k, y - 42 * k)], TERRA, BROWN, 4)
    C.poly([(x - 9 * k, y), (x - 9 * k, y - 26 * k), (x + 9 * k, y - 26 * k), (x + 9 * k, y)], SHADE, BROWN, 3)
def tree(C, x, y, k=1.0, leaf=TEAL, w=4):
    C.line([(x, y), (x, y - 40 * k)], BROWN, 12 * k)
    C.circle((x, y - 66 * k), 38 * k, leaf, BROWN, w * min(1, k + .2))
def earth(C, c, r):
    C.circle(c, r, TEAL, BROWN, 5)
    for dx, dy, rx, ry in ((-.32, -.3, .32, .22), (.36, .05, .24, .33), (-.2, .44, .27, .15)):   # 模様(実際の陸地の形ではない)
        C.d.ellipse([(c[0] + (dx - rx) * r) * S, (c[1] + (dy - ry) * r) * S, (c[0] + (dx + rx) * r) * S, (c[1] + (dy + ry) * r) * S], fill=TEAL_L)

# ---------------- 図1: 空気に飛びこむつぶ ----------------
HEAD, U1 = (505, 440), (cos(rad(34)), -sin(rad(34)))   # つぶの位置、尾ののびる向き(右上)
GC, GR = (600, 2520), 1790                              # 地面の円(上のはし y=730)
def fig1():
    C = Canvas()
    C.text((600, 52), '流れ星の正体は、小さなつぶ', 58)
    with C.panel((30, 100, 1170, 822), TEAL):
        # 空気: 地面に近いほど、こみ合う短い線
        for k, (up, dash, gap) in enumerate(((36, 30, 22), (78, 30, 30), (128, 28, 42), (188, 26, 58), (262, 24, 82), (352, 20, 116))):
            r = GR + up; a = -24 + k * .55
            while a < 24:
                a1 = a + math.degrees(dash / r)
                C.line([(GC[0] + r * sin(rad(a + (a1 - a) * i / 4)), GC[1] - r * cos(rad(a + (a1 - a) * i / 4))) for i in range(5)], TEAL_L, 5)
                a = a1 + math.degrees(gap / r)
        C.d.rounded_rectangle([v * S for v in (788, 612, 1012, 664)], radius=20 * S, fill=TEAL)
        C.text((900, 638), '地球の空気', 40, CREAM)
        # 尾と光(つぶの前とまわりも光る)
        tail = (HEAD[0] + U1[0] * 505, HEAD[1] + U1[1] * 505)
        front = (HEAD[0] - U1[0] * 14, HEAD[1] - U1[1] * 14)
        C.taper(tail, front, 92, BROWN, 5); C.taper(tail, front, 92, TEAL_L)
        t2 = (HEAD[0] + U1[0] * 390, HEAD[1] + U1[1] * 390)
        C.taper(t2, front, 70, CREAM)
        # つぶ
        rock = [(HEAD[0] + r * cos(rad(a)), HEAD[1] + r * sin(rad(a))) for a in range(0, 360, 6)
                for r in (42 + 3.5 * sin(rad(3 * a + 20)) + 2.5 * cos(rad(5 * a)),)]
        C.poly(rock, SHADE, BROWN, 5)
        for dx, dy, r in ((-14, -12, 9), (14, -4, 7), (-2, 17, 8)): C.circle((HEAD[0] + dx, HEAD[1] + dy), r, TERRA, BROWN, 2.5)
        # 地面
        C.dot(GC, GR + 6, BROWN); C.dot(GC, GR, TEAL_L)
        for x, k in ((95, 1.0), (985, 1.15), (1085, .95)): tree(C, x, 2520 - math.sqrt(GR ** 2 - (x - 600) ** 2) + 26, k, TEAL_L)
        house(C, 860, 760)
        # 高さの矢印
        x = 235; yb = 2520 - math.sqrt(GR ** 2 - (x - 600) ** 2)
        for i in range(4): C.line([(x + 34 + i * 38, HEAD[1]), (x + 52 + i * 38, HEAD[1])], CREAM, 6)
        C.arrow([(x, yb - 40), (x, HEAD[1] + 38)], CREAM, 12, 36, True)
    C.tag((500, 640), ['地上から100キロくらい'], 40)
    C.lead((345, 262), (HEAD[0] - 52, HEAD[1] - 46)); C.tag((330, 226), ['熱くなった気体が光る'], 42)
    C.lead((650, 524), (HEAD[0] + 26, HEAD[1] + 22)); C.tag((845, 548), ['1ミリ〜数センチのつぶ'], 42)
    # 進む向き(尾にそって、つぶの側へ)
    a = (1062, 262); C.arrow([a, (a[0] - U1[0] * 130, a[1] - U1[1] * 130)], TERRA, 14, 38)
    C.text((1042, 392), '進む向き', 38, CREAM)
    C.text((600, 858), 'つぶや家は、見やすいように大きくかいています', 36, bold=False)
    C.save('ryuseigun-01.png')

# ---------------- 図2: つぶの帯を横切る地球 ----------------
# 地球の通り道(半径1)を水平な円、つぶの帯を太陽を焦点とするだ円として、立体のまま計算し、ななめ上(北がわ)から見る
SUN, AU = (345, 584), 218            # 太陽の位置、地球の通り道の半径(ピクセル)
PHI, INC, THP, ECC, EL = 97, 154, -78, .68, 32   # 地球の位置、帯のかたむき、太陽に近い点の向き、だ円の細長さ、見下ろす角度
def screen(p): return (SUN[0] + AU * p[0], SUN[1] - AU * (p[1] * sin(rad(EL)) + p[2] * cos(rad(EL))))
def band(t):
    """帯の上の点(立体)。t=0 が地球のいる所。0〜180度は通り道の面より上、180〜360度は下"""
    r = (1 + ECC * cos(rad(THP))) / (1 + ECC * cos(rad(t - THP)))
    n = (cos(rad(PHI)), sin(rad(PHI)), 0)
    m = (-sin(rad(PHI)) * cos(rad(INC)), cos(rad(PHI)) * cos(rad(INC)), sin(rad(INC)))
    return tuple(r * (cos(rad(t)) * a + sin(rad(t)) * b) for a, b in zip(n, m))
def orbit(a, k=1.0): return screen((k * cos(rad(a)), k * sin(rad(a)), 0))
BW = 40   # 帯の幅
ARROW = (122, 158)
def fig2():
    C = Canvas()
    C.text((600, 52), '地球は、つぶの帯を横切る', 58)
    with C.panel((30, 100, 1170, 822), TEAL):
        # つぶの帯
        pts = [screen(band(i / 4)) for i in range(1441)]
        for w, col in ((BW + 9, BROWN), (BW, CREAM)):
            for p in pts: C.dot(p, w / 2, col)
        rnd = random.Random(7); s = 0; last = []
        for p, q in zip(pts, pts[1:]):
            L = math.dist(p, q); s += L; nx, ny = -(q[1] - p[1]) / L, (q[0] - p[0]) / L
            while s > 7:
                s -= 7
                for _ in range(12):
                    o = rnd.uniform(-BW / 2 + 7, BW / 2 - 7); r = rnd.choice((2.8, 3.6, 4.6)); g = (p[0] + nx * o, p[1] + ny * o)
                    if all(math.dist(g, l[0]) > r + l[1] + 2.5 for l in last[-14:]):
                        C.dot(g, r, rnd.choice((SHADE, SHADE, TERRA, BROWN))); last.append((g, r)); break
        # 地球の通り道の面。帯の、面より下の部分は、この面でかくれる(面より上の部分は、面と重ならない)
        disk = [orbit(a) for a in range(0, 360, 2)]
        C.poly(disk, TEAL_L, BROWN, 15); C.poly(disk, None, CREAM, 7)
        under = [screen(band(t / 2)) for t in range(376, 720)]
        under = [p for p in under if ((p[0] - SUN[0]) / AU) ** 2 + ((p[1] - SUN[1]) / AU / sin(rad(EL))) ** 2 < .92]
        s = 0
        for p, q in zip(under, under[1:]):
            s += math.dist(p, q)
            if s % 28 < 14: C.line([p, q], TEAL, 6)
        rays = [(SUN[0] + k * sin(rad(i * 15)), SUN[1] - k * cos(rad(i * 15))) for i in range(24) for k in ((64 if i % 2 else 50),)]
        C.poly(rays, TERRA, BROWN, 4); C.circle(SUN, 44, TERRA, BROWN, 4)
        # すい星: 帯の上の、太陽からいちばん遠い所。尾は太陽と反対の向き
        c = screen(band(THP + 180)); L = math.dist(c, SUN); u = ((c[0] - SUN[0]) / L, (c[1] - SUN[1]) / L)
        for col, g in ((BROWN, 4), (TEAL_L, 0)):
            C.taper((c[0] + u[0] * 100, c[1] + u[1] * 100), c, 19, col, g, 3)
        C.circle(c, 22, CREAM, BROWN, 5)
        e = screen(band(0)); C.dot(e, 45, CREAM); earth(C, e, 41)
        C.arrow([orbit(a, 1.24) for a in range(*ARROW, 2)], TERRA, 14, 34)   # 北から見て反時計回り
    C.text(SUN, '太陽', 34)
    print('すい星 (%.0f, %.0f) 地球 (%.0f, %.0f) 帯の上はし %.0f 下はし %.0f 右はし %.0f' % (*c, *e, min(p[1] for p in pts), max(p[1] for p in pts), max(p[0] for p in pts)))
    C.lead((290, 262), (e[0] - 4, e[1] - 38)); C.tag((258, 196), ['毎年ほぼ同じころに', '横切る'], 42)
    C.lead((1096, 180), (c[0] + 8, c[1] - 20)); C.tag((890, 152), ['すい星は遠くにいてもよい'], 38)
    C.lead((736, 362), (700, 276)); C.tag((764, 414), ['すい星が残した', 'つぶの帯'], 38)
    C.text((420, 501), '地球', 34)
    C.text((160, 420), '地球の進む向き', 34, CREAM)
    C.lead((588, 560), orbit(4)); C.text((596, 556), '地球の通り道', 36, CREAM, 'lm')
    C.lead((128, 766), (214, 664)); C.text((60, 790), 'ここは、通り道の下をくぐる', 34, CREAM, 'lm')
    C.text((600, 858), '大きさやきょりは、本当の割合とちがいます', 36, bold=False)
    C.save('ryuseigun-02.png')

# ---------------- 図3: 放射点 ----------------
VY = 415
V, RP = (312, VY), (888, VY)     # 道が集まって見える点、放射点
K = .45                          # 流れ星の長さ = 放射点から先までのきょり × K
# (向き: 右が0度・下が正、放射点から先までのきょり)
METEORS = [(-14, 240), (24, 122), (47, 258), (83, 172), (112, 270), (149, 140), (168, 244), (217, 256), (243, 134), (283, 212), (322, 178)]
def fig3():
    C = Canvas()
    C.text((600, 52), '道と流れ星は、見え方が同じ', 58)
    C.text((312, 136), '1点に集まって見える道', 37); C.text((888, 136), '1点から広がって見える流れ星', 37)
    T, B = 172, 768
    with C.panel((40, T, 584, B), CREAM):
        for x, y in ((150, 262), (462, 238)):                                                                 # 雲
            for g, col in ((4, BROWN), (0, TEAL_L)):
                for dx, dy, r in ((-34, 6, 20), (0, -6, 30), (36, 6, 20)): C.dot((x + dx, y + dy), r + g, col)
                C.d.rounded_rectangle([(x - 54 - g) * S, (y - g) * S, (x + 56 + g) * S, (y + 26 + g) * S], radius=(13 + g) * S, fill=col)
        for x, y, r in ((130, VY + 40, 90), (235, VY + 30, 60), (470, VY + 50, 100), (560, VY + 20, 70)): C.circle((x, y), r, TEAL_L, BROWN, 4)
        C.d.rectangle([0, VY * S, 600 * S, H * S], fill=TEAL_L); C.line([(0, VY), (600, VY)], BROWN, 4)
        bl, br = (78, B), (546, B)
        C.d.polygon(C.P([V, bl, br]), fill=CREAM)
        for (x, y), s in ((bl, 1), (br, -1)): C.d.polygon(C.P([V, (x, y), (x + 20 * s, y)]), fill=BROWN)   # 道の両はし
        for a, b in ((.06, .10), (.15, .22), (.31, .43), (.58, .78)):                                        # まん中の点線
            y0, y1 = VY + (B - VY) * a, VY + (B - VY) * b
            C.d.polygon(C.P([(312 - 11 * a, y0), (312 + 11 * a, y0), (312 + 11 * b, y1), (312 - 11 * b, y1)]), fill=SHADE)
        for t in (.1, .2, .4, .8):                                                                            # 道にそった木
            for s in (-1, 1):
                x, y = 312 + s * 300 * t, VY + (B - VY) * t
                if 40 < x < 584: tree(C, x, y, 1.9 * t, TEAL)
        C.circle(V, 12, TERRA, BROWN, 4)
    with C.panel((616, T, 1160, B), TEAL):
        rnd = random.Random(12); st = []
        ends = [((RP[0] + d * k * cos(rad(a)), RP[1] + d * k * sin(rad(a)))) for a, d in METEORS for k in (.5, .75, 1)]
        while len(st) < 20:
            p = (rnd.uniform(640, 1136), rnd.uniform(196, 690))
            if min(math.dist(p, q) for q in ends + st + [(RP[0], RP[1] - 20)]) > 48: st.append(p); C.dot(p, 3, TEAL_L)
        for a, d in METEORS:
            v = (cos(rad(a)), sin(rad(a))); h = (RP[0] + d * v[0], RP[1] + d * v[1]); t = (RP[0] + d * (1 - K) * v[0], RP[1] + d * (1 - K) * v[1])
            r = 2.6 + d * .019
            C.taper(t, h, r + 3.5, TEAL_L, 0, 1.5); C.taper((t[0] + (h[0] - t[0]) * .25, t[1] + (h[1] - t[1]) * .25), h, r, CREAM)
        C.dot((880, 2020), 1306, BROWN); C.dot((880, 2020), 1300, TEAL_L)
        tree(C, 676, 758, .8, TEAL_L); house(C, 1060, 752, .75)
        C.circle(RP, 12, TERRA, BROWN, 4)
    C.text((V[0], VY - 62), '遠くの1点', 40)
    C.text((RP[0], VY - 42), '放射点', 40, CREAM)
    C.text((600, 832), 'どちらも、本当は平行', 56)
    C.save('ryuseigun-03.png')

fig1(); fig2(); fig3()
```

### 図1: 流れ星の正体は、小さなつぶ(`ryuseigun-01.png`、24行目の📎)
- つぶは右上から左下へ進む。尾は右上。つぶの前とまわりも光っている。高さの矢印の上のはしは、つぶの高さ。

### 図2: 地球は、つぶの帯を横切る(`ryuseigun-02.png`、46行目の📎)
- 太陽を中心に、地球の通り道(横長の輪)。つぶの帯は、奥の地球の所で通り道と交わり、下をくぐって手前へ出て、右上の遠くまでのびる。

### 図3: 道と流れ星は、見え方が同じ(`ryuseigun-03.png`、76行目の📎)
- 左の「遠くの1点」と右の「放射点」は、同じ高さ・同じ丸で示した。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670**、解説イラストは **1200×900**。
  ```bash
  for f in covers/ryuseigun.png illustrations/ryuseigun-0{1,2,3}.png; do /usr/bin/python3 -c "import sys;from PIL import Image;print(sys.argv[1],Image.open(sys.argv[1]).size)" $f; done
  ```
- [ ] 下の検査スクリプトが「総合: PASS」か。放射点をずらす、流れ星の先と尾を逆にする、長さを全部同じにする、地球の矢印を逆にする、すい星の尾の向きを変える、図1の向きを変える、のそれぞれで FAIL になることも確かめた。帯のかたむきを変えた図も FAIL になるが、すい星が決まった場所から動くために止まるもので、「重なりの計算」の項目が単独で NG になるかは確かめていない。
- [ ] 目視: 画像の中の文字の内容は、検査スクリプトでは読めない(作図スクリプトの言葉と📎の言葉をくらべるだけ)。字の欠け・重なりは目で見る。
- [ ] 幅390ピクセルに縮めて、図の中の言葉が読めるか(2026-12-24 に確認済み。いちばん小さい字は34ピクセルで、縮めると約11ピクセル)。

```bash
/usr/bin/python3 check_figs.py illustrations articles/ryuseigun.md make_figs.py
```

`check_figs.py` の中身:

```python
# 図の向き・位置・言葉が、記事の本文と合っているかを、できあがった画像の画素から確かめる。
# 使い方: /usr/bin/python3 check_figs.py <3枚の図があるディレクトリ> <記事の .md> [make_figs.py]
#   make_figs.py もわたすと、図2の帯の計算(交わる場所の数)と、図の言葉も確かめる
import sys, os, re, math
from collections import deque
from PIL import Image
D, ART = sys.argv[1:3]
PAL = {'cream': (0xFB, 0xF3, 0xE4), 'terra': (0xE0, 0x84, 0x54), 'shade': (0xBF, 0x67, 0x3C),
       'teal': (0x3A, 0x69, 0x60), 'teal_l': (0x92, 0xB5, 0xAB), 'brown': (0x48, 0x36, 0x28)}
NG = []
def judge(name, ok, info=''):
    print('%s %s: %s' % ('OK' if ok else 'NG', name, info))
    if not ok: NG.append(name)
def name(c, tol=14):
    for k, p in PAL.items():
        if max(abs(a - b) for a, b in zip(c, p)) <= tol: return k
def load(n):
    im = Image.open(os.path.join(D, 'ryuseigun-%s.png' % n)).convert('RGB')
    judge('図%s サイズ' % n, im.size == (1200, 900), str(im.size))
    b = im.tobytes(); hit = sum(1 for i in range(0, len(b), 3) if name(b[i:i + 3]))
    judge('図%s パレットの色の割合' % n, hit / (len(b) // 3) > .92, '%.1f%%(残りは線のふちの中間色)' % (100 * hit / (len(b) // 3)))
    return im.load()
def blobs(px, box, cols, least=60):
    """cols の色がつながった かたまりを、box の中から集める"""
    x0, y0, x1, y1 = box; seen = set(); out = []
    ok = lambda x, y: name(px[x, y], 26) in cols
    for y in range(y0, y1):
        for x in range(x0, x1):
            if (x, y) in seen or not ok(x, y): continue
            q = deque([(x, y)]); seen.add((x, y)); pts = []
            while q:
                a, b = q.popleft(); pts.append((a, b))
                for n in ((a + 1, b), (a - 1, b), (a, b + 1), (a, b - 1), (a + 1, b + 1), (a - 1, b - 1), (a + 1, b - 1), (a - 1, b + 1)):
                    if x0 <= n[0] < x1 and y0 <= n[1] < y1 and n not in seen and ok(*n): seen.add(n); q.append(n)
            if len(pts) >= least: out.append(pts)
    return out
def big(b):
    if not b: print('総合: FAIL 決まった場所に、その色の部品が無い'); sys.exit(1)
    return max(b, key=len)
def center(p): return (sum(a for a, _ in p) / len(p), sum(b for _, b in p) / len(p))
def axis(p):
    """かたまりの中心と、いちばん長くのびる向き(単位ベクトル)"""
    cx, cy = center(p); a = sum((x - cx) ** 2 for x, _ in p); b = sum((y - cy) ** 2 for _, y in p); c = sum((x - cx) * (y - cy) for x, y in p)
    t = .5 * math.atan2(2 * c, a - b)
    return (cx, cy), (math.cos(t), math.sin(t))
def ends(p):
    """細いはし、太いはし、中心、向き"""
    m, u = axis(p); s = [(x - m[0]) * u[0] + (y - m[1]) * u[1] for x, y in p]; lo, hi = min(s), max(s); k = (hi - lo) * .3
    n0, n1 = sum(v < lo + k for v in s), sum(v > hi - k for v in s)
    A, B = (m[0] + lo * u[0], m[1] + lo * u[1]), (m[0] + hi * u[0], m[1] + hi * u[1])
    return (A, B, m, u) if n0 < n1 else (B, A, m, u)
def deg(a, b): return math.degrees(math.atan2(b[1] - a[1], b[0] - a[0]))
def diff(a, b): return abs((a - b + 180) % 360 - 180)

# ---- 図1: 尾は、進む向きの後ろ(右上)か ----
px = load('01')
rock = big(blobs(px, (380, 300, 640, 560), ('shade',), 500)); rc = center(rock)
glow = big(blobs(px, (360, 110, 960, 560), ('teal_l', 'cream'), 5000))
thin, thick, m, u = ends(glow)
arrow = big(blobs(px, (880, 200, 1120, 380), ('terra',), 300)); at, ah, _, _ = ends(arrow)   # 太いはし = 矢印の頭
judge('図1 つぶは光の太いほう(前)にある', math.dist(rc, thick) < math.dist(rc, thin) / 4, 'つぶ(%.0f, %.0f)、太いはしまで%.0f、細いはしまで%.0f' % (*rc, math.dist(rc, thick), math.dist(rc, thin)))
judge('図1 尾はつぶの右上へのびる', thin[0] > rc[0] + 200 and thin[1] < rc[1] - 150, '尾の先(%.0f, %.0f)' % thin)
judge('図1 進む向きの矢印は左下', ah[0] < at[0] and ah[1] > at[1], '%.0f度(右が0度、下が正)' % deg(at, ah))
judge('図1 尾の向きは、進む向きの正反対', diff(deg(at, ah), deg(rc, thin) + 180) < 4, 'ずれ%.1f度' % diff(deg(at, ah), deg(rc, thin) + 180))
front = [name(px[int(rc[0] + 56 * math.cos(math.radians(a))), int(rc[1] + 56 * math.sin(math.radians(a)))]) for a in (180, 146, 120)]
judge('図1 つぶの前も光っている', all(f in ('cream', 'teal_l') for f in front), str(front))
top = [y for y in range(400, 800) if name(px[235, y]) == 'cream'][0]
judge('図1 高さの矢印の上のはしは、つぶの高さ', abs(top - rc[1]) < 12, '矢印 y=%d、つぶ y=%.0f' % (top, rc[1]))

# ---- 図2 ----
px = load('02')
sun = center(big(blobs(px, (240, 480, 460, 690), ('terra',), 500)))
comet = big(blobs(px, (1000, 270, 1160, 420), ('teal_l',), 300)); ct, _, _, _ = ends(comet)   # 尾の細いはし
CO = (1043, 342)
judge('図2 すい星の尾は太陽と反対', diff(deg(CO, ct), deg(sun, CO)) < 6, '太陽からすい星の向き%.1f度、尾の向き%.1f度' % (deg(sun, CO), deg(CO, ct)))
judge('図2 すい星は地球より遠い', math.dist(CO, sun) > 3 * 218, '太陽から%.0f(地球の通り道の半径は218)' % math.dist(CO, sun))
arrow = big(blobs(px, (50, 440, 230, 570), ('terra',), 300))
w = {}
for x, y in arrow: k = round(math.degrees(math.atan2((sun[1] - y) / math.sin(math.radians(32)), x - sun[0])) / 3); w[k] = w.get(k, 0) + 1
top = max(w, key=w.get)
judge('図2 地球は北から見て反時計回り', max(w) - top < top - min(w), '矢印は%d度〜%d度、いちばん太い(頭)のは%d度' % (min(w) * 3, max(w) * 3, top * 3))
judge('図2 矢印は1本', len([b for b in blobs(px, (36, 106, 1164, 816), ('terra',), 900) if math.dist(center(b), sun) > 60]) == 1)

# ---- 図3 左: 道の両はしは1点に集まるか ----
px = load('03')
dots = [b for b in blobs(px, (290, 380, 910, 450), ('terra',), 150)]
V, RP = sorted(map(center, dots))[:2]
def edge(y, s):
    x = 312
    while name(px[x, y]) != 'brown': x += s
    return x
L, R = [(y, edge(y, -1)) for y in range(640, 740, 3)], [(y, edge(y, 1)) for y in range(640, 740, 3)]
def fit(q):
    my, mx = sum(a for a, _ in q) / len(q), sum(b for _, b in q) / len(q)
    k = sum((a - my) * (b - mx) for a, b in q) / sum((a - my) ** 2 for a, _ in q); return k, mx - k * my
(k1, c1), (k2, c2) = fit(L), fit(R); y = (c2 - c1) / (k1 - k2)
judge('図3 道の両はしの延長は、遠くの1点で交わる', math.dist((k1 * y + c1, y), V) < 4, '交点(%.1f, %.1f)、点の中心(%.1f, %.1f)' % (k1 * y + c1, y, *V))

# ---- 図3 右: 流れ星 ----
mt = [b for b in blobs(px, (626, 182, 1150, 700), ('cream', 'teal_l'), 150) if not (abs(center(b)[0] - RP[0]) < 70 and -62 < center(b)[1] - RP[1] < -20) and center(b)[1] < 690]
rows = []
for b in mt:
    thin, thick, m, u = ends(b)
    off = abs((RP[0] - m[0]) * u[1] - (RP[1] - m[1]) * u[0])          # 延長線と放射点のずれ
    rows.append((math.dist(thick, RP), math.dist(thin, RP), math.dist(thin, thick), off, deg(RP, thick)))
rows.sort()
for r in rows: print('   先まで%3.0f 尾まで%3.0f 長さ%3.0f 延長線のずれ%.1f 向き%4.0f度' % r)
judge('図3 流れ星の数', len(rows) == 11, '%d本' % len(rows))
judge('図3 延長線はすべて放射点を通る', all(r[3] < 2.5 for r in rows), 'いちばん大きいずれ %.1fピクセル' % max(r[3] for r in rows))
judge('図3 太いはし(先)が放射点から遠い', all(r[0] > r[1] for r in rows))
judge('図3 放射点から線を出さない', min(r[1] for r in rows) > 40, 'いちばん近い尾のはしでも%.0fピクセルはなれている' % min(r[1] for r in rows))
judge('図3 はなれるほど長い', all(b[2] > a[2] - 1.5 for a, b in zip(rows, rows[1:])) and rows[-1][2] > 1.7 * rows[0][2], '%.0f → %.0fピクセル' % (rows[0][2], rows[-1][2]))
a = sorted(r[4] % 360 for r in rows); g = [(q - p) % 360 for p, q in zip(a, a[1:] + a[:1])]
judge('図3 四方へ広がる', max(g) < 60, 'となりとの角度は%.0f〜%.0f度' % (min(g), max(g)))

# ---- 作図の計算と言葉 ----
if len(sys.argv) > 3:
    src = open(sys.argv[3], encoding='utf-8').read(); ns = {}
    a, b = src.index('SUN, AU ='), src.index('BW = 40')
    exec('import math\nsin, cos, rad = math.sin, math.cos, math.radians\n' + src[a:b], ns)
    P = [ns['band'](t / 4) for t in range(1440)]
    ups = [i for i in range(1440) if (P[i][2] >= -1e-9) != (P[i - 1][2] >= -1e-9)]
    rr = [math.hypot(P[i][0], P[i][1]) for i in ups]
    judge('図2 計算: 帯が通り道の面をつらぬく2か所', len(rr) == 2 and abs(rr[0] - 1) < .01 and rr[1] > 1.2, '太陽からのきょり %s(1 = 地球の通り道)。通り道と交わるのは1か所' % ', '.join('%.2f' % v for v in rr))
    (sx, sy), au = ns['SUN'], ns['AU']; se = math.sin(math.radians(ns['EL']))
    over = [i / 4 for i in range(60, 721) for q in (ns['screen'](P[i]),) if ((q[0] - sx) / au) ** 2 + ((q[1] - sy) / au / se) ** 2 < 1]
    judge('図2 計算: 面より上の帯は、絵の上でも通り道と重ならない(地球のそば以外)', not over, str(over[:3]))
    d = [math.dist(p, (0, 0, 0)) for p in P]
    f = ns['band'](ns['THP'] + 180); q = ns['screen'](f)
    judge('図2 計算: すい星は帯のいちばん遠い所', abs(math.dist(f, (0, 0, 0)) - max(d)) < .001 and math.dist(q, CO) < 1.5, '地球のきょりの%.1f倍' % max(d))
    memo = ' '.join(l for l in open(ART, encoding='utf-8') if l.startswith('📎'))
    for t in ('1ミリ〜数センチのつぶ', '熱くなった気体が光る', '地上から100キロくらい', '毎年ほぼ同じころに横切る', 'すい星は遠くにいてもよい', '放射点', 'どちらも、本当は平行'):
        judge('言葉「%s」が📎と図の両方にある' % t, t in memo and t in src.replace("', '", ''))
print('総合:', 'FAIL ' + str(NG) if NG else 'PASS')
```

出力(2026-12-24、`illustrations/` の3枚):
```
OK 図01 サイズ: (1200, 900)
OK 図01 パレットの色の割合: 96.8%(残りは線のふちの中間色)
OK 図1 つぶは光の太いほう(前)にある: つぶ(503, 438)、太いはしまで105、細いはしまで505
OK 図1 尾はつぶの右上へのびる: 尾の先(925, 160)
OK 図1 進む向きの矢印は左下: 146度(右が0度、下が正)
OK 図1 尾の向きは、進む向きの正反対: ずれ0.5度
OK 図1 つぶの前も光っている: ['cream', 'cream', 'cream']
OK 図1 高さの矢印の上のはしは、つぶの高さ: 矢印 y=443、つぶ y=438
OK 図02 サイズ: (1200, 900)
OK 図02 パレットの色の割合: 95.7%(残りは線のふちの中間色)
OK 図2 すい星の尾は太陽と反対: 太陽からすい星の向き-19.0度、尾の向き-20.1度
OK 図2 すい星は地球より遠い: 太陽から741(地球の通り道の半径は218)
OK 図2 地球は北から見て反時計回り: 矢印は120度〜168度、いちばん太い(頭)のは159度
OK 図2 矢印は1本: 
OK 図03 サイズ: (1200, 900)
OK 図03 パレットの色の割合: 97.3%(残りは線のふちの中間色)
OK 図3 道の両はしの延長は、遠くの1点で交わる: 交点(312.2, 412.7)、点の中心(311.7, 414.7)
   先まで130 尾まで 66 長さ 64 延長線のずれ0.1 向き  24度
   先まで143 尾まで 73 長さ 70 延長線のずれ0.1 向き-117度
   先まで149 尾まで 76 長さ 73 延長線のずれ0.4 向き 149度
   先まで181 尾まで 93 長さ 88 延長線のずれ0.2 向き  83度
   先まで187 尾まで 97 長さ 91 延長線のずれ0.1 向き -38度
   先まで222 尾まで116 長さ107 延長線のずれ0.2 向き -77度
   先まで250 尾まで131 長さ119 延長線のずれ0.1 向き -14度
   先まで255 尾まで134 長さ121 延長線のずれ0.0 向き 168度
   先まで267 尾まで140 長さ127 延長線のずれ0.2 向き-143度
   先まで269 尾まで140 長さ128 延長線のずれ0.3 向き  47度
   先まで281 尾まで147 長さ134 延長線のずれ0.1 向き 112度
OK 図3 流れ星の数: 11本
OK 図3 延長線はすべて放射点を通る: いちばん大きいずれ 0.4ピクセル
OK 図3 太いはし(先)が放射点から遠い: 
OK 図3 放射点から線を出さない: いちばん近い尾のはしでも66ピクセルはなれている
OK 図3 はなれるほど長い: 64 → 134ピクセル
OK 図3 四方へ広がる: となりとの角度は19〜49度
OK 図2 計算: 帯が通り道の面をつらぬく2か所: 太陽からのきょり 1.00, 1.32(1 = 地球の通り道)。通り道と交わるのは1か所
OK 図2 計算: 面より上の帯は、絵の上でも通り道と重ならない(地球のそば以外): []
OK 図2 計算: すい星は帯のいちばん遠い所: 地球のきょりの3.6倍
OK 言葉「1ミリ〜数センチのつぶ」が📎と図の両方にある: 
OK 言葉「熱くなった気体が光る」が📎と図の両方にある: 
OK 言葉「地上から100キロくらい」が📎と図の両方にある: 
OK 言葉「毎年ほぼ同じころに横切る」が📎と図の両方にある: 
OK 言葉「すい星は遠くにいてもよい」が📎と図の両方にある: 
OK 言葉「放射点」が📎と図の両方にある: 
OK 言葉「どちらも、本当は平行」が📎と図の両方にある: 
総合: PASS
```

保存先: `covers/ryuseigun.png` / `illustrations/ryuseigun-01.png` / `-02.png` / `-03.png`。
解説イラストのファイル名は、本文の📎マーカーと一致している(画像の記法への差し替えは `note-formatter` の担当)。
