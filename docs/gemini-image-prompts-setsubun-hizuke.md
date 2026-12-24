# 節分の日付の記事 画像生成プロンプト・作図スクリプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-24)の `articles/setsubun-hizuke.md` の行番号。整形後は `articles/setsubun-hizuke.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(24行目)→ イラスト2(44行目)→ イラスト3(68行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「節分の日付」(`articles/setsubun-hizuke.md`)用イラスト一式。
**確定タイトル**: 「節分は、なぜ2月3日じゃない年があるの? 「立春」の時刻が2分ちがうだけで、日付が動くことも」(46字。コードで計数し、本文2行目と一致。「?」・数字・直後のスペースは半角。**「立春」のかぎかっこは題の一部**)
**用途**: カバーは Gemini に貼り付けるプロンプトが主(生成はオーナー)、PIL が代替。**解説イラスト3枚は PIL の作図が主**で、Gemini 用のプロンプトは用意しない。日付・時刻・位置の1か所のまちがいで、本文と反対の説明になるため。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` をそのまま使う。作り直さない |
| 記事カバー(`covers/setsubun-hizuke.png`、1280×670) | 未生成(下のプロンプトでオーナーが生成) |
| 解説イラスト1(`illustrations/setsubun-hizuke-01.png`、1200×900、カレンダー) | PIL で作図・配置済み(2026-12-24)。`check_figs.py` 合格、目視確認済み |
| 解説イラスト2(`illustrations/setsubun-hizuke-02.png`、1200×900、時計のたとえ) | 同上 |
| 解説イラスト3(`illustrations/setsubun-hizuke-03.png`、1200×900、時刻の階段) | 同上 |

---

## 判断の記録(`writer`/`note-qa` の確認対象)

**イラスト2の回る向きは、時計回りにした。**
- 本文30行目のたとえは「大きな時計」で、北から見た図とは書いていない。針が反対に回ると、時計のたとえがこわれ、「手前」「先」も読みにくくなる。
- 北から見ると地球は反時計回りだが、南から見れば時計回り。時計回りの図そのものは誤りではない。
- 本文30・32・42行目の「目もりの少し手前」と合う。時計回りに進む地球が、真上の目もりの左(手前)にいる。
- 図には、見ている側の説明を書いていない(本文に無い事実を、図で足さないため)。気になる場合は、本文の時計のたとえの※(168行目)に「図は時計に合わせた向きで、北から見ると地球は反対に回る」と足すとよい。判断は `writer`/`note-qa`。

**📎マーカーから変えた・足した点**:
- **イラスト1**: 矢印に「1つ前の日」、下に「立春が1日早い年は、節分も1日早い」(本文22行目の内容)を足した。「節分は立春の前の日」は図の題にした。
- **イラスト2**: 題「365日たっても、まだ少し手前」、「地球」「太陽」「1年でひと回り」(本文30・42行目の言葉)を足した。目もりは「立春」の1つだけで、時計の数字は書かない。すき間は約36度で、本当(約0.24度)の約150倍。
- **イラスト3**: 2024年に「うるう年」の札(本文58行目)、「高いほど、おそい時刻。板の上のふちが、立春の時刻」「0時の線より下は、まだ2月3日」の読み方を足した。
- **イラスト3の2021年と2025年**: 縮尺どおりだと、2021年は線の約0.5ピクセル下、2025年は約23ピクセル下。位置は動かさず、次の3つで線の下と分かるようにした。
  1. 板の**上のふち**を時刻にして、板の厚みを下へつけた(2021年の板は、まるごと線の下に入る)。
  2. 線から下をディープティールでぬり、「2月3日」と書いた。
  3. 線の下の2枚だけ、板をクリーム色にした。引き出し線は、上の矢印とまざるので使わなかった。
- **カバー**: 鬼・お面は描かない。豆の入ったますとカレンダーで節分と分かり、既存の作品の鬼に似る心配もなくせるため。日付が1日早まることを、豆が左へ1マス動く絵で示した。カレンダーの数字は、書きまちがいをさけるため描かない。

**安全・内容面の制約(全画像共通)**:
- 人・顔・鬼は描かない。小さい子が豆を食べる絵、豆が床に散らばった絵は描かない(本文112〜114行目の注意に反するため)。
- 画像に書く時刻は、本文48〜52行目の5つだけ。曜日と、イラスト1の西暦は書かない。
- 色は CLAUDE.md の4色と陰影・淡色だけ。例外の色は使わない。

---

## 1. 記事カバー(`covers/setsubun-hizuke.png`, 1280×670)

左にタイトル、右にパネル(上にカレンダー、下に豆の入ったます)。

**改行(6行)**:
- 大きく: 節分は、/なぜ2月3日じゃない/年があるの?
- 小さめに(約4分の3): 「立春」の時刻が/2分ちがうだけで、/日付が動くことも

IPAPゴシックの仮組みでは、大76px・小56pxで、いちばん長い2行目の右端が x=719。右のパネル(x=816〜)に重ならない。

### 主案: Gemini

下のコードブロックを丸ごとコピーして貼る。画風・色・禁止事項も全部入っている。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream (#fbf3e4) background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the panel there are only two things, one above the other, with a clear space between them: a wall calendar at the top and a small wooden box full of roasted soybeans at the bottom.

The calendar is a single cream page seen straight from the front, with a plain deep teal (#3a6960) band along its top edge and two small cream binding rings. Under the band there is a simple grid of large empty squares, four squares wide and three squares high, drawn with straight dark brown lines. All the squares are completely blank, with no numbers and no letters. In the middle row, the second square from the left is filled with flat terracotta orange (#e08454), and one single cream soybean sits in that square. One short curved dark brown arrow starts in the square directly to the right of it, goes up and over the line between the two squares, and points down to the soybean, as if the bean had hopped exactly one square to the left. This is the only arrow in the image.

The box is a traditional Japanese square wooden measuring box called a masu, seen from the front and very slightly from above: a sturdy open box with straight sides, a flat terracotta orange front, a darker terracotta (#bf673c) inside edge, and simple interlocking finger joints at its left and right corners. It is generously filled with a small heap of round, plump, cream-colored soybeans with dark brown outlines. A few of the beans in the heap have one tiny dark brown line on them. All of the beans stay in the box, except for the one bean on the calendar. The front of the box is completely blank, with no character, crest or mark on it.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
節分は、
なぜ2月3日じゃない
年があるの?
「立春」の時刻が
2分ちがうだけで、
日付が動くことも
The first three lines are large and all the same size. The last three lines are smaller, about three quarters of the size of the first three lines, and all the same size, with a slightly wider space between the third line and the fourth line. Read as one sentence, the full title is:
節分は、なぜ2月3日じゃない年があるの? 「立春」の時刻が2分ちがうだけで、日付が動くことも
Every character in the six lines must match it exactly, with no characters added, removed or changed, and the title is drawn only once. The Japanese corner brackets around the word 立春 in the fourth line are part of the title and must be drawn, one opening bracket before 立 and one closing bracket after 春; there are no other brackets anywhere in the image. The second line contains the date 2月3日, February third, with the digit two first and the digit three second. The fifth line begins with the digit two followed by 分. The character 節 has the bamboo radical on top. The word 立春 is written with 立 and 春, the character for spring, never 立秋 and never 立夏. The word 時刻 ends with 刻, not 間. The question mark at the end of the third line may be drawn either narrow or full width. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least four percent of the image width at the left edge. The title and the panel must not touch or overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as white, beige, tan, yellow, gold, red, pink, purple, blue, light blue, green, gray or black, and do not use gradients, glows, sparkles, soft shading, wood-photo textures, drop shadows or transparency. The color codes are instructions for you only; never write color codes into the image. The mood is calm, cheerful and gentle.

Do not draw any demons, ogres, horns, masks, clubs, people, children, hands, animals or characters, and never give the beans, the box or the calendar a face, eyes, a mouth, arms or legs. Do not draw beans being thrown, beans scattered on the floor, food being eaten, holly branches, sardines, sushi rolls, flowers, the Sun, clocks, houses, doors or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written once in those six lines, and the only digits in the image are the three digits inside the title. Do not draw any other text, letters, English words, numbers, weekday names, month names, color codes, labels, logos or brand names anywhere in the image, and leave the calendar and the box completely free of writing.
```

**検品**:
- [ ] **タイトルが一字一句同じか(最重要)**。まちがいやすい字: 「節」「春」→「秋」「夏」、「刻」→「間」、「付」、「動」、「2月3日」の数字、「2分」、「じゃ」の小さい「ゃ」、「ぜ」「だ」「が」の濁点
- [ ] 「立春」のかぎかっこが、開く・閉じるの1組だけあるか。題の全体がかっこで囲まれていないか
- [ ] タイトルが2回描かれていないか
- [ ] 6行の改行と、大3行・小3行の大きさが指定どおりか。端やパネルに接していないか
- [ ] カレンダーに数字・曜日・文字が無いか。ますに「福」「豆」などの字が無いか
- [ ] 矢印は1本で、右のマスから**左**のマスへ向いているか(右向きなら日付がおそくなる絵なので不採用)
- [ ] 鬼・お面・人・顔が無いか。豆が床に散らばっていないか
- [ ] パレット外の色(豆の黄色・薄茶、木の茶色、白)が目立たないか

**直し方**: 題の文字だけがくずれたときは、下のスクリプトに Gemini の画像をわたして、左の題だけを焼き直す(右の絵は残る)。パネルの左はしが x=816 より左にあるときは `PX` をその位置に変える。矢印の向きのまちがいは再生成する。

### 代替案・題の焼き直し: PIL

```bash
# 全部を PIL でかく: 引数は出力だけ
# 題だけ焼き直す: 出力のあとに、Gemini の画像(1280×670、出力とは別のファイル)を足す
/usr/bin/python3 - covers/setsubun-hizuke.png <<'PY'
# 節分のカバー(1280×670)のタイトルを正しい文字で焼く。
# 使い方: /usr/bin/python3 make_cover.py <出力> [Geminiの画像]
#   Gemini の画像(1280×670)をわたすと、左の題だけを焼き直す(右の絵は残る)。わたさないと、全部を PIL でかく。
import sys
from PIL import Image, ImageDraw, ImageFont
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
W, H, S = 1280, 670, 3
BIG, SMALL = ['節分は、', 'なぜ2月3日じゃない', '年があるの?'], ['「立春」の時刻が', '2分ちがうだけで、', '日付が動くことも']
TITLE = '節分は、なぜ2月3日じゃない年があるの? 「立春」の時刻が2分ちがうだけで、日付が動くことも'
assert ''.join(BIG) + ' ' + ''.join(SMALL) == TITLE and len(TITLE) == 46
PX = 816                       # 右のパネルの左はし。題はこれより左
im = Image.new('RGB', (W * S, H * S), CREAM)
d = ImageDraw.Draw(im)
def P(pts): return [(x * S, y * S) for x, y in pts]
def rr(b, r, fill, w=5): d.rounded_rectangle([v * S for v in b], radius=r * S, fill=fill, outline=BROWN, width=w * S)
def el(c, rx, ry, fill, w=4): d.ellipse([(c[0] - rx) * S, (c[1] - ry) * S, (c[0] + rx) * S, (c[1] + ry) * S], fill=fill, outline=BROWN, width=w * S)
def bean(x, y, r=17): el((x, y), r * 1.15, r, CREAM); d.line(P([(x - 5, y - 4), (x + 5, y - 4)]), fill=BROWN, width=3 * S)
if len(sys.argv) > 2:
    g = Image.open(sys.argv[2]).convert('RGB'); assert g.size == (W, H), g.size
    im.paste(g.resize(im.size, Image.LANCZOS)); d.rectangle([0, 0, (PX - 16) * S, H * S], fill=CREAM)
else:
    rr((PX, 46, 1232, 624), 34, TEAL_L, 7)
    # カレンダー(数字なし)。豆が右のマスから左のマスへ1つ動く
    rr((868, 100, 1180, 352), 14, CREAM)
    d.rounded_rectangle([868 * S, 100 * S, 1180 * S, 152 * S], radius=14 * S, fill=TEAL, outline=BROWN, width=5 * S)
    for x in (930, 1118): rr((x - 7, 80, x + 7, 124), 7, CREAM, 4)
    d.rectangle([946 * S, 219 * S, 1024 * S, 285 * S], fill=TERRA)
    for i in range(1, 4): d.line(P([(868 + 78 * i, 152), (868 + 78 * i, 350)]), fill=BROWN, width=4 * S)
    for i in range(1, 3): d.line(P([(870, 152 + 67 * i), (1178, 152 + 67 * i)]), fill=BROWN, width=4 * S)
    d.arc([985 * S, 184 * S, 1063 * S, 300 * S], 180, 360, fill=BROWN, width=6 * S)
    d.polygon(P([(985, 256), (971, 234), (999, 234)]), fill=BROWN)
    bean(985, 268, 11)
    # 豆の入ったます
    d.polygon(P([(900, 470), (1148, 470), (1172, 436), (876, 436)]), fill=SHADE)
    for x, y in ((930, 440), (972, 430), (1016, 434), (1060, 428), (1104, 438), (950, 416), (994, 406), (1040, 404), (1084, 414), (1018, 388)): bean(x, y)
    rr((876, 452, 1172, 582), 8, TERRA, 6)
    for y in (490, 514, 538): d.line(P([(876, y), (900, y)]), fill=BROWN, width=4 * S); d.line(P([(1148, y), (1172, y)]), fill=BROWN, width=4 * S)
    d.line(P([(900, 455), (900, 580)]), fill=BROWN, width=4 * S); d.line(P([(1148, 455), (1148, 580)]), fill=BROWN, width=4 * S)
y = 74
for lines, size, step in ((BIG, 76, 98), (SMALL, 56, 78)):
    f = ImageFont.truetype(FONT, size * S)
    for t in lines:
        x = 60
        d.text((x * S, y * S), t, font=f, fill=BROWN, anchor='la', stroke_width=S, stroke_fill=BROWN)
        b = d.textbbox((x * S, y * S), t, font=f, anchor='la', stroke_width=S)
        print('%s: x=%d-%d y=%d-%d' % (t, b[0] // S, b[2] // S, b[1] // S, b[3] // S)); assert b[2] / S < PX - 16 and b[3] / S < H - 40
        y += step
    y += 10
im.resize((W, H), Image.LANCZOS).save(sys.argv[1])
print(sys.argv[1], Image.open(sys.argv[1]).size)
PY
```

---

## 2. 解説イラスト(3枚を1つのスクリプトで作る)

- 出力: 1200×900 の PNG が3枚。引数は出力先のディレクトリ。
- 文字のはみ出し・文字どうしの重なり・30ピクセルより小さい字があると、スクリプトが止まる。

```bash
/usr/bin/python3 - illustrations <<'PY'
# 節分の日付の解説イラスト3枚(1200×900)を PIL で作図する。
# 使い方: /usr/bin/python3 make_figs.py <出力ディレクトリ>
#   → setsubun-hizuke-01.png(カレンダー) -02.png(時計のたとえ) -03.png(立春の時刻の階段)
import sys, os, math
from PIL import Image, ImageDraw, ImageFont

OUT = sys.argv[1]
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
W, H, S = 1200, 900, 3   # 3倍で描いて縮小する(線のふちをなめらかにする)
MIN_SIZE = 30            # これより小さい字は使わない(幅390ピクセルに縮めて約10ピクセル)

class Canvas:
    def __init__(self):
        self.im = Image.new('RGB', (W * S, H * S), CREAM)
        self.d = ImageDraw.Draw(self.im)
        self.boxes = []
    def P(self, pts): return [(x * S, y * S) for x, y in pts]
    def line(self, pts, fill=BROWN, width=4):
        self.d.line(self.P(pts), fill=fill, width=round(width * S), joint='curve')
    def poly(self, pts, fill=None, outline=BROWN, width=4):
        if fill: self.d.polygon(self.P(pts), fill=fill)
        if outline: self.line(list(pts) + [pts[0], pts[1]], outline, width)
    def circle(self, c, r, fill=None, outline=BROWN, width=4):
        x, y = c
        self.d.ellipse([(x - r) * S, (y - r) * S, (x + r) * S, (y + r) * S], fill=fill, outline=outline, width=round(width * S))
    def rect(self, box, fill=None, outline=BROWN, width=4):
        self.d.rectangle([round(box[0] * S), round(box[1] * S), round(box[2] * S) - 1, round(box[3] * S) - 1],
                         fill=fill, outline=outline, width=round(width * S))
    def rrect(self, box, r=18, fill=CREAM, outline=BROWN, width=4):
        self.d.rounded_rectangle([v * S for v in box], radius=r * S, fill=fill, outline=outline, width=round(width * S))
    def arc(self, c, r, a0, a1, fill, width):
        """a0→a1 は「真上が0度、時計回りが正」の角度"""
        q = r + width / 2
        self.d.arc([(c[0] - q) * S, (c[1] - q) * S, (c[0] + q) * S, (c[1] + q) * S], a0 - 90, a1 - 90, fill=fill, width=round(width * S))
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
    def head(self, tip, ang, size, fill, edge=BROWN, width=3):
        """矢印の頭。ang は進む向き(右が0度、下が正)"""
        t = math.radians(ang); u, n = (math.cos(t), math.sin(t)), (-math.sin(t), math.cos(t))
        b = (tip[0] - u[0] * size, tip[1] - u[1] * size)
        self.poly([tip, (b[0] + n[0] * size * .6, b[1] + n[1] * size * .6), (b[0] - n[0] * size * .6, b[1] - n[1] * size * .6)], fill, edge, width)
    def varrow(self, x, y0, y1, fill, w=14, hd=34):
        """縦の矢印。先は y1"""
        s = 1 if y1 > y0 else -1
        yb = y1 - s * hd
        self.poly([(x - w / 2, y0), (x - w / 2, yb), (x - hd * .6, yb), (x, y1), (x + hd * .6, yb), (x + w / 2, yb), (x + w / 2, y0)], fill, BROWN, 3)
    def save(self, name):
        os.makedirs(OUT, exist_ok=True)
        p = os.path.join(OUT, name)
        self.im.resize((W, H), Image.LANCZOS).save(p)
        print(p, Image.open(p).size)

def polar(c, r, a):
    """真上が0度、時計回りが正"""
    t = math.radians(a)
    return (c[0] + r * math.sin(t), c[1] - r * math.cos(t))

# ---------------- 図1: カレンダー ----------------
X0, CW, CH = 212, 180, 172       # 「1」のマスの左はし、マスの幅と高さ
def calendar(C, top, risshun):
    setsubun = risshun - 1
    C.text((60, top + 26), '立春が2月%d日の年' % risshun, 44, anchor='lm')
    y = top + 122                # マスの上はし
    # 切り取った紙。右はしは、ぎざぎざの切り口
    right = X0 + 5 * CW
    zig = [(right + (22 if i % 2 else 6), y + CH * i / 8) for i in range(9)]
    C.poly([(60, y)] + zig + [(60, y + CH)], CREAM, BROWN, 5)
    C.rect((60, y, X0, y + CH), TEAL, BROWN, 5)
    C.text((136, y + CH / 2), '2月', 58, CREAM)
    for n in range(1, 6):
        x = X0 + (n - 1) * CW
        fill = TERRA if n == setsubun else TEAL_L if n == risshun else None
        if fill: C.rect((x, y, x + CW, y + CH), fill, BROWN, 5)
        elif n < 5: C.line([(x + CW, y), (x + CW, y + CH)], BROWN, 4)
        mark = {setsubun: '節分', risshun: '立春'}.get(n)
        C.text((x + CW / 2, y + (58 if mark else CH / 2)), str(n), 76, bold=bool(mark))
        if mark: C.text((x + CW / 2, y + 128), mark, 52)
    # 立春から1つ前の日へもどる矢印(マスの上を左へ)
    a, b = X0 + (risshun - .5) * CW, X0 + (setsubun - .5) * CW
    ya = y - 58
    C.line([(a, y - 6), (a, ya), (b, ya), (b, y - 30)], BROWN, 8)
    C.head((b, y - 5), 90, 30, BROWN, None)
    C.text(((a + b) / 2, ya - 26), '1つ前の日', 34)

def fig1():
    C = Canvas()
    C.text((600, 54), '節分は立春の前の日', 60)
    calendar(C, 112, 4)
    C.line([(60, 440), (1140, 440)], TEAL_L, 4)
    calendar(C, 462, 3)
    C.text((600, 838), '立春が1日早い年は、節分も1日早い', 44)
    C.save('setsubun-hizuke-01.png')

# ---------------- 図2: 大きな時計のたとえ ----------------
CC, RIM, ORB = (600, 508), 306, 238   # 中心、文字盤のふち、地球の通り道の半径
EARTH = -36                            # 地球の位置(真上の目もりが0度。負=目もりの手前)
def fig2():
    C = Canvas()
    C.text((600, 50), '365日たっても、まだ少し手前', 56)
    C.circle(CC, RIM + 14, TEAL_L, BROWN, 5)
    C.circle(CC, RIM - 12, CREAM, BROWN, 4)
    e = polar(CC, ORB, EARTH)
    # 1年で進んだ道(目もりから時計回りに、地球まで)
    C.arc(CC, ORB, 0, 360 + EARTH, TEAL_L, 10)
    # すき間
    C.arc(CC, ORB, EARTH, 0, BROWN, 30); C.arc(CC, ORB, EARTH, -.4, TERRA, 22)
    # 立春の目もり
    C.line([polar(CC, ORB - 34, 0), polar(CC, RIM + 34, 0)], BROWN, 16)
    C.text((CC[0], 134), '立春', 54)
    # 針・太陽・地球
    C.line([CC, e], BROWN, 14)
    pts = [polar(CC, 98 if i % 2 else 74, i * 15) for i in range(24)]
    C.poly(pts, TERRA, BROWN, 4); C.circle(CC, 66, TERRA, BROWN, 4)
    C.text(CC, '太陽', 44)
    C.circle(e, 46, TEAL, BROWN, 5)
    for dx, dy, rx, ry in ((-14, -14, 15, 10), (16, 2, 11, 15), (-10, 20, 12, 7)):   # 模様(実際の陸地の形ではない)
        C.d.ellipse([(e[0] + dx - rx) * S, (e[1] + dy - ry) * S, (e[0] + dx + rx) * S, (e[1] + dy + ry) * S], fill=TEAL_L)
    # 地球の進む向き(時計回り)
    r = 166
    C.arc(CC, r, 226, 291, SHADE, 12)
    tip = polar(CC, r, 300)
    C.head(tip, 300 - 5, 36, SHADE, None)
    C.text((CC[0] - 2, CC[1] + 138), '地球の進む向き', 34)
    C.text((CC[0], CC[1] + 194), '1年でひと回り', 34, bold=False)
    # 札
    C.text((186, 238), '地球', 42)
    C.text((186, 290), '365日たったとき', 42)
    C.line([(350, 290), (e[0] - 48, e[1])], BROWN, 4)
    m = polar(CC, ORB, EARTH / 2 + 2)
    C.text((340, 142), 'あと約6時間', 48)
    C.line([(478, 158), (m[0], m[1])], BROWN, 4); C.circle(m, 6, BROWN, None)
    C.text((600, 862), 'すき間は、見やすいように大げさにかいています', 34, bold=False)
    C.save('setsubun-hizuke-02.png')

# ---------------- 図3: 立春の時刻の階段 ----------------
# (年, 日, 時, 分)
DATA = [(2021, 3, 23, 59), (2022, 4, 5, 51), (2023, 4, 11, 43), (2024, 4, 17, 27), (2025, 3, 23, 10)]
Y0, PPM = 684, 0.46        # 2月4日 0時の高さ(ピクセル)、1分あたりのピクセル
SX, SW, TH = 170, 198, 20  # 1段目の左はし、段の幅、板の厚み
def minutes(d, h, m): return (d - 4) * 1440 + h * 60 + m    # 2月4日 0時からの分
def ypos(d, h, m): return Y0 - minutes(d, h, m) * PPM
def fig3():
    C = Canvas()
    C.text((600, 44), '立春の時刻の階段', 54)
    C.text((40, 110), '高いほど、おそい時刻。', 32, anchor='lm', bold=False)
    C.text((40, 152), '板の上のふちが、立春の時刻', 32, anchor='lm', bold=False)
    # 2月3日の側(真夜中0時の線から下)
    C.d.rectangle([0, Y0 * S, W * S, H * S], fill=TEAL)
    C.d.rectangle([0, (Y0 - 6) * S, W * S, Y0 * S - 1], fill=SHADE)      # 線の下のふち = 0時
    C.text((94, Y0 - 78), '2月4日', 36); C.text((94, Y0 - 30), '真夜中0時', 30)
    C.text((94, Y0 + 40), '2月3日', 36, CREAM)
    ys = [ypos(*r[1:]) for r in DATA]
    for i, ((yr, d, h, m), y) in enumerate(zip(DATA, ys)):
        x = SX + i * SW; cx = x + SW / 2
        C.rect((x + 3, y, x + SW - 3, y + TH), TERRA if d == 4 else CREAM, BROWN, 3)   # 上のふち = 時刻
        col = BROWN if d == 4 else CREAM
        yt = max(y, Y0) if d == 3 else y
        if d == 3: yt = Y0 + 24
        C.text((cx, yt + 44), '%d年' % yr, 34, col)
        C.text((cx, yt + 82), '2月%d日' % d, 32, col, bold=False)
        C.text((cx, yt + 122), '%d時%d分' % (h, m), 38, col)
    C.text((SX + 2.5 * SW, Y0 + 106), '0時の線より下は、まだ2月3日', 34, CREAM)
    x = SX + 3.5 * SW
    C.rrect((x - 82, ys[3] - 58, x + 82, ys[3] - 10), 12, width=3); C.text((x, ys[3] - 34), 'うるう年', 32)
    # 上がる矢印
    for i in range(3):
        x = SX + (i + 1) * SW - 24
        C.varrow(x, ys[i] - 8, ys[i + 1] + 2, TERRA)
        t = ys[i] - 92
        C.text((x - 24, t), '約6時間', 32, anchor='rm'); C.text((x - 24, t + 40), 'おそくなる', 32, anchor='rm')
    # もどる矢印
    x = SX + 4 * SW + 26
    C.varrow(x, ys[3] + 2, ys[4] - 4, TEAL_L, 18, 42)
    for k, s in enumerate(('うるう年の', '次の年は、', 'もどる')):
        C.text((x + 24, 340 + k * 46), s, 32, anchor='lm')
    C.save('setsubun-hizuke-03.png')

fig1(); fig2(); fig3()
PY
```

### 図1: 節分は立春の前の日(`setsubun-hizuke-01.png`、24行目の📎)
- 上は3日が節分・4日が立春、下は2日が節分・3日が立春。同じ日が上下で同じ列にならぶので、1マス左へずれたことが分かる。
- 節分=テラコッタ、立春=淡ティール。

### 図2: 365日たっても、まだ少し手前(`setsubun-hizuke-02.png`、44行目の📎)
- 時計回り。地球は真上の「立春」の目もりの左(手前)。すき間の帯に「あと約6時間」。
- 地球の模様は、実際の陸地の形ではない。太陽に顔は無い。

### 図3: 立春の時刻の階段(`setsubun-hizuke-03.png`、68行目の📎)
- 高さは1分=0.46ピクセルで、時刻に比例する。

| 年 | 時刻 | 2月4日0時からの分 | 板の上のふち(計算値) |
|---|---|---|---|
| 2021 | 2月3日 23時59分 | -1 | y=684.46 |
| 2022 | 2月4日 5時51分 | +351 | y=522.54 |
| 2023 | 2月4日 11時43分 | +703 | y=360.62 |
| 2024 | 2月4日 17時27分 | +1047 | y=202.38 |
| 2025 | 2月3日 23時10分 | -50 | y=707.00 |

真夜中0時の線は、下のふちが y=684。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670**、解説イラストは **1200×900**。
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/setsubun-hizuke.png').size)"
  ```
  カバーが1280×670でない場合は、比を切り落としで合わせてから拡大・縮小する(引き伸ばさない)。切り落としが1割を超える場合は再生成する。
- [ ] 下の検査スクリプトが「総合: PASS」か。時刻は記事本文の48〜52行目から読みとり、画像の画素から測った板の高さとくらべる。
  日付のマス、地球の位置(手前か)、時刻、線の上下をわざとまちがえた図では NG になることも確認した。
  画素で分かる細かさは1分前後なので、2021年の「1分前」は、板が線の下にあることと、スクリプトの値(`DATA`)で確かめる。
- [ ] 目視: 文字の内容は検査スクリプトでは読めない。年・日付・時刻・矢印の言葉を本文とくらべる。
- [ ] 幅390ピクセルに縮めて、時刻と「節分」「立春」「あと約6時間」が読めるか(2026-12-24 に確認済み)。

```bash
/usr/bin/python3 - illustrations articles/setsubun-hizuke.md <<'PY'
# 図の数値と位置が、記事の本文と合っているかを確かめる。
# 使い方: /usr/bin/python3 check_figs.py <3枚の図があるディレクトリ> <記事の .md>
import sys, os, re, math
from PIL import Image
D, ART = sys.argv[1:3]
PAL = {'cream': (0xFB, 0xF3, 0xE4), 'terra': (0xE0, 0x84, 0x54), 'shade': (0xBF, 0x67, 0x3C),
       'teal': (0x3A, 0x69, 0x60), 'teal_l': (0x92, 0xB5, 0xAB), 'brown': (0x48, 0x36, 0x28)}
NG = []
def judge(name, ok, info=''):
    print('%s %s: %s' % ('OK' if ok else 'NG', name, info))
    if not ok: NG.append(name)
def name(c, tol=12):
    for k, p in PAL.items():
        if max(abs(a - b) for a, b in zip(c, p)) <= tol: return k
def load(n):
    im = Image.open(os.path.join(D, 'setsubun-hizuke-%s.png' % n)).convert('RGB')
    judge('図%s サイズ' % n, im.size == (1200, 900), str(im.size))
    b = im.tobytes(); hit = sum(1 for i in range(0, len(b), 3) if name(b[i:i + 3]))
    judge('図%s パレットの色の割合' % n, hit / (len(b) // 3) > .94, '%.1f%%(残りは線のふちの中間色)' % (100 * hit / (len(b) // 3)))
    return im.load()

# ---- 図1: 節分と立春のマスの位置 ----
px = load('01')
for label, y, want in (('上(立春が2月4日の年)', 246, ['cream', 'cream', 'terra', 'teal_l', 'cream']),
                       ('下(立春が2月3日の年)', 596, ['cream', 'terra', 'teal_l', 'cream', 'cream'])):
    got = [name(px[212 + 180 * i + 25, y + 5]) for i in range(5)]
    judge('図1 %s 1日〜5日のマスの色' % label, got == want, '%s(terra=節分、teal_l=立春)' % got)

# ---- 図2: 地球は目もりの手前か。向きと合っているか ----
px = load('02')
CX, CY = 600, 508
def ang(x, y): return math.degrees(math.atan2(x - CX, CY - y))   # 真上が0度、時計回りが正
q = [(x, y) for x in range(300, 900) for y in range(190, 830) if name(px[x, y]) == 'teal']
ex, ey = sum(p[0] for p in q) / len(q), sum(p[1] for p in q) / len(q)
earth = ang(ex, ey)
t = [x for x in range(560, 640) if name(px[x, 180]) == 'brown']
tick = ang(sum(t) / len(t), 180)
judge('図2 立春の目もりは真上', abs(tick) < .5, '%.1f度' % tick)
# 進む向き: 矢印(shade色)を角度ごとに分け、いちばん太いところ(頭)がどちらの端にあるか
w = {}
for x in range(400, 600):
    for y in range(400, 660):
        if name(px[x, y]) == 'shade' and 140 < math.dist((x, y), (CX, CY)) < 195: w[round(ang(x, y))] = w.get(round(ang(x, y)), 0) + 1
lo, hi, top = min(w), max(w), max(w, key=w.get)
cw = hi - top < top - lo
judge('図2 進む向きは時計回り', cw, '矢印は%d度〜%d度、いちばん太いのは%d度' % (lo, hi, top))
gap = tick - earth if cw else earth - tick
judge('図2 地球は、進む向きで目もりの手前', 20 < gap < 60, '地球は%.1f度、すき間は%.1f度' % (earth, gap))
g = [ang(x, y) for x in range(330, 880) for y in range(250, 770) if name(px[x, y]) == 'terra' and math.dist((x, y), (CX, CY)) > 200]
judge('図2 すき間の帯は地球と目もりの間だけ', min(g) > earth and max(g) < tick, '%.1f度〜%.1f度' % (min(g), max(g)))
real = 360 * (365.2422 - 365) / 365.2422
print('   参考: 本当のすき間は約%.2f度。図は約%d倍に広げてある' % (real, round(gap / real)))

# ---- 図3: 板の高さから時刻を逆算し、本文の時刻とくらべる ----
px = load('03')
rows = [tuple(map(int, m)) for m in re.findall(r'^- (\d{4})年:2月(\d+)日 (\d+)時(\d+)分', open(ART, encoding='utf-8').read(), re.M)]
judge('本文の時刻が5年分ある', [r[0] for r in rows] == list(range(2021, 2026)), str(rows))
mins = [(d - 4) * 1440 + h * 60 + m for _, d, h, m in rows]
line = [y for y in range(600, 760) if name(px[150, y]) == 'shade']
y0 = line[-1] + 1
judge('図3 真夜中0時の線', y0 == 684 and name(px[150, y0 + 1]) == 'teal' and name(px[150, line[0] - 2]) == 'cream', '線の下のふち y=%d。下はティール(2月3日)' % y0)
def edge(i):
    """板の上のふち。板の中身から上へたどり、茶色のふちの上はしを小数で求める"""
    x = 170 + 198 * i + (40 if i != 4 else 160)
    fill = 'terra' if rows[i][1] == 4 else 'cream'
    ys = [y for y in range(150, 860) if name(px[x, y]) == fill and name(px[x + 6, y]) == fill]
    if fill == 'cream': ys = [y for y in ys if y > y0]
    if not ys: return float('nan')   # 板が、本文と合う側(線の上・下)に無い
    y = ys[0]
    while name(px[x, y]) != 'brown': y -= 1
    while name(px[x, y]) == 'brown': y -= 1
    bg = px[x, y - 1] if name(px[x, y - 1]) != 'brown' else PAL['shade']   # 上の行は、背景と茶色のまざった行
    f = (bg[0] - px[x, y][0]) / (bg[0] - PAL['brown'][0])
    return y + 1 - max(0, min(1, f))
ed = [edge(i) for i in range(5)]
for r, m, e in zip(rows, mins, ed):
    judge('図3 %d年の板の高さ' % r[0], abs((y0 - e) / .46 - m) <= 1.5, '上のふち y=%.2f → 0時から%+.1f分(本文は%+d分)' % (e, (y0 - e) / .46, m))
judge('図3 2021年と2025年は線の下、ほかは線の上', ed[0] > y0 and ed[4] > y0 and max(ed[1:4]) < y0, '')
judge('図3 2025年は2021年より低い', ed[4] > ed[0] + 15, '%.1fピクセル低い' % (ed[4] - ed[0]))
up = [mins[i + 1] - mins[i] for i in range(3)]
judge('「約6時間おそくなる」', all(330 <= u <= 375 for u in up), '差は %s 分' % up)
judge('「もどる」は2024→2025年', mins[4] < mins[3], '%d分もどる' % (mins[3] - mins[4]))
print('総合:', 'FAIL ' + str(NG) if NG else 'PASS')
PY
```

出力(2026-12-24、`illustrations/` の3枚):
```
OK 図01 サイズ: (1200, 900)
OK 図01 パレットの色の割合: 96.9%(残りは線のふちの中間色)
OK 図1 上(立春が2月4日の年) 1日〜5日のマスの色: ['cream', 'cream', 'terra', 'teal_l', 'cream'](terra=節分、teal_l=立春)
OK 図1 下(立春が2月3日の年) 1日〜5日のマスの色: ['cream', 'terra', 'teal_l', 'cream', 'cream'](terra=節分、teal_l=立春)
OK 図02 サイズ: (1200, 900)
OK 図02 パレットの色の割合: 96.9%(残りは線のふちの中間色)
OK 図2 立春の目もりは真上: -0.1度
OK 図2 進む向きは時計回り: 矢印は-134度〜-61度、いちばん太いのは-71度
OK 図2 地球は、進む向きで目もりの手前: 地球は-36.0度、すき間は35.9度
OK 図2 すき間の帯は地球と目もりの間だけ: -25.1度〜-2.1度
   参考: 本当のすき間は約0.24度。図は約150倍に広げてある
OK 図03 サイズ: (1200, 900)
OK 図03 パレットの色の割合: 95.8%(残りは線のふちの中間色)
OK 本文の時刻が5年分ある: [(2021, 3, 23, 59), (2022, 4, 5, 51), (2023, 4, 11, 43), (2024, 4, 17, 27), (2025, 3, 23, 10)]
OK 図3 真夜中0時の線: 線の下のふち y=684。下はティール(2月3日)
OK 図3 2021年の板の高さ: 上のふち y=684.04 → 0時から-0.1分(本文は-1分)
OK 図3 2022年の板の高さ: 上のふち y=522.65 → 0時から+350.8分(本文は+351分)
OK 図3 2023年の板の高さ: 上のふち y=360.65 → 0時から+702.9分(本文は+703分)
OK 図3 2024年の板の高さ: 上のふち y=202.33 → 0時から+1047.1分(本文は+1047分)
OK 図3 2025年の板の高さ: 上のふち y=706.93 → 0時から-49.8分(本文は-50分)
OK 図3 2021年と2025年は線の下、ほかは線の上: 
OK 図3 2025年は2021年より低い: 22.9ピクセル低い
OK 「約6時間おそくなる」: 差は [352, 352, 344] 分
OK 「もどる」は2024→2025年: 1097分もどる
総合: PASS
```

保存先: `covers/setsubun-hizuke.png` / `illustrations/setsubun-hizuke-01.png` / `-02.png` / `-03.png`。
解説イラストのファイル名は、本文の📎マーカーと一致している(画像の記法への差し替えは `note-formatter` の担当)。
