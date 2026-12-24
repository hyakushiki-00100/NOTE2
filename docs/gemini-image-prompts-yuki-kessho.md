# 雪の結晶の記事 画像生成プロンプト・作図スクリプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-24)の `articles/yuki-kessho.md` の行番号。整形後は `articles/yuki-kessho.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(30行目)→ イラスト2(52行目)→ イラスト3(69行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「雪の結晶」(`articles/yuki-kessho.md`)用イラスト一式。
**確定タイトル**: 「雪の結晶の枝は、なぜ6本なの? 水をつくる小さなつぶが「手をつなぐ」と、六角形の輪になる」(44字。コードで計数し、本文2行目と一致。「6」「?」・直後のスペースは半角。**「手をつなぐ」のかぎかっこは題の一部**)
**用途**: カバーは Gemini に貼り付けるプロンプトが主(生成はオーナー)、PIL が代替。**解説イラスト3枚は PIL の作図が主**で、Gemini 用のプロンプトは用意しない。枝やつぶの手の数が1つちがうだけで、本文と反対の説明になるため。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` をそのまま使う。作り直さない |
| 記事カバー(`covers/yuki-kessho.png`、1280×670) | 未生成(下のプロンプトでオーナーが生成) |
| 解説イラスト1(`illustrations/yuki-kessho-01.png`、1200×900、つぶの手つなぎ) | PIL で作図・配置済み(2026-12-24)。検査スクリプト合格、目視確認済み |
| 解説イラスト2(`illustrations/yuki-kessho-02.png`、1200×900、枝がのびる流れ) | 同上 |
| 解説イラスト3(`illustrations/yuki-kessho-03.png`、1200×900、温度と形) | 同上 |

---

## 判断の記録(`writer`/`note-qa` の確認対象)

**📎マーカーから変えた・足した点**:
- **イラスト1**
  - 右に、つぶ1こをななめから見た図を足した。真上から見た図では、上下へのびる4本目の手が見えないため。「上の段へ」のつぶと「下の段へ」のつぶを1こずつかいた。どちらも手は4本。
  - まん中の輪のつぶに1〜6の番号をつけ、輪の中に「1つの輪」と書いた(つぶは無い)。番号は数えるためのもので、つぶの種類ではない。
  - 段の中のでこぼこ(本文155行目の※)は、図にはかいていない。「たとえの図」と添えてある。
- **イラスト2**
  - ②の矢印と水蒸気の点は、下に②を大きくした図を作って入れた。4つならべた小さい図では、スマートフォンで読めないため。
  - 点は結晶のまわり全体にある。矢印は「角のほうがとどきやすい」の意味で、角にだけつけた。「だから、角が先に育つ」は本文48行目の内容。
  - もとの六角形(①と同じ大きさ)を、②〜④のまん中にも細い線で残した。
- **イラスト3**
  - 「もっと寒い」の矢印と、「水蒸気の量でも、形が変わる」(本文58・67行目)を足した。
  - 大きさの比は、本物の比ではない。

**画像全体の制約**:
- 人・顔・手の指は描かない。つぶにも顔はつけない。
- 色は CLAUDE.md の4色と陰影・淡色だけ。白・水色・青は使わない。例外の色も使わない。
- 五角形・八角形や、枝が5本・8本の結晶は、どこにも描かない(本文91行目)。

---

## 1. 記事カバー(`covers/yuki-kessho.png`, 1280×670)

左にタイトル、右にパネル(上に枝6本の結晶、下につぶ6この輪)。

**改行(5行)**:
- 大きく: 雪の結晶の枝は、/なぜ6本なの?
- 小さめに(約7割): 水をつくる小さなつぶが/「手をつなぐ」と、/六角形の輪になる

IPAPゴシックの仮組みでは、大84px・小58pxで、いちばん長い1行目の右端が x=681。右のパネル(x=816〜)に重ならない。

### 主案: Gemini

下のコードブロックを丸ごとコピーして貼る。画風・色・禁止事項も全部入っている。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream (#fbf3e4) background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a flat deep teal (#3a6960) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the panel there are only two things, one above the other, with a clear space between them: one large snow crystal at the top, and one smaller ring of six round balls at the bottom.

THE SNOW CRYSTAL, the most important part of the image: it has EXACTLY SIX main branches, not five, not seven, not eight, not twelve. Seen straight from the front, the six branches grow from the six corners of one small regular hexagon in the center. Think of a clock face: one branch points to twelve o'clock, one to two o'clock, one to four o'clock, one to six o'clock, one to eight o'clock and one to ten o'clock. There is no branch at one, three, five, seven, nine or eleven o'clock. One branch points straight up and one points straight down, and no branch points straight left or straight right. The angle between neighboring branches is always exactly sixty degrees, so three straight lines crossing at the center make all six branches. All six branches are identical: the same length, the same thickness and the same pattern. Each branch carries exactly three pairs of short side twigs, and every twig leaves the branch at sixty degrees, pointing outward toward the tip. The crystal is flat cream (#fbf3e4) with a dark brown outline and a thin deep teal line along the middle of each branch. It is the only snow crystal in the whole image, and all of its tips stay inside the panel.

THE RING: exactly six round balls, all the same size, flat terracotta orange (#e08454) with dark brown outlines, placed at the six corners of a regular hexagon, at twelve, two, four, six, eight and ten o'clock. Each ball is joined to its two neighbors by one short, straight, thick terracotta bar with a dark brown outline, so that the six balls and six bars make one closed hexagon, as if six friends were holding hands in a ring. The middle of the ring is empty: there is no ball, no dot and no symbol in it, only the flat deep teal of the panel. The balls are plain, with no faces, no fingers and no letters on them.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
雪の結晶の枝は、
なぜ6本なの?
水をつくる小さなつぶが
「手をつなぐ」と、
六角形の輪になる
The first two lines are large and both the same size. The last three lines are smaller, about seventy percent of the size of the first two lines, and all the same size, with a slightly wider space between the second line and the third line. Read as one sentence, the full title is:
雪の結晶の枝は、なぜ6本なの? 水をつくる小さなつぶが「手をつなぐ」と、六角形の輪になる
Every character in the five lines must match it exactly, with no characters added, removed or changed, and the title is drawn only once. The Japanese corner brackets in the fourth line are part of the title and must be drawn, one opening bracket before 手 and one closing bracket after ぐ; there are no other brackets anywhere in the image. The second line contains the digit six, 6本. The word 結晶 ends with 晶, which is made of three 日. The word 枝 has the tree radical on its left side, never 技. The word 六角形 begins with 六, never 大 and never 八. The word 輪 has the vehicle radical 車 on its left side, never 論. The question mark at the end of the second line may be drawn either narrow or full width. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least four percent of the image width at the left edge. The title and the panel must not touch or overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Use only these colors: cream (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. Do not introduce any other colors such as white, beige, yellow, gold, red, pink, purple, blue, light blue, icy blue, green, gray, silver or black, and do not use gradients, glows, sparkles, soft shading, glass or ice textures, drop shadows or transparency. The color codes are instructions for you only; never write color codes into the image. The mood is calm, cheerful and gentle.

Do not draw any extra snowflakes, small background flakes, falling snow, stars, dots, clouds, snowmen, trees, houses, people, children, hands, animals or characters, and never give the crystal or the balls a face, eyes, a mouth, arms or legs. Do not draw water drops, chemical symbols, plus or minus signs, arrows or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written once in those five lines, and the only digit in the image is the single digit six inside the title. Do not draw any other text, letters, English words, chemical formulas, numbers, clock numbers, color codes, labels, logos or brand names anywhere in the image, and leave the panel completely free of writing. The clock positions are only a guide for directions; never draw a clock.

Before finishing, count the branches of the snow crystal one by one: there must be exactly six. Count the balls in the ring one by one: there must be exactly six.
```

**検品**:
- [ ] **結晶の枝がちょうど6本か(最重要)**。上から時計回りに指でさして数える。上と下に1本ずつあり、真横(3時・9時)に枝が無いか。間かくがそろっているか
- [ ] 輪のつぶがちょうど6こで、まん中が空いているか。となりどうしが1本ずつでつながり、閉じた輪になっているか
- [ ] **タイトルが一字一句同じか(最重要)**。まちがいやすい字: 「晶」(日が3つ)、「枝」→「技」、「輪」→「論」「輸」、「六」→「大」「八」、「結」、「6本」の数字、「つぶ」「つなぐ」「なぜ」の濁点
- [ ] 「手をつなぐ」のかぎかっこが、開く・閉じるの1組だけあるか。題の全体がかっこで囲まれていないか
- [ ] タイトルが2回描かれていないか
- [ ] 5行の改行と、大2行・小3行の大きさが指定どおりか。端やパネルに接していないか
- [ ] 結晶は1つだけか。小さな雪のかざりが足されていないか(足されると、その枝の数もまちがえやすい)
- [ ] 顔・指・時計・数字・化学の記号が無いか
- [ ] パレット外の色(白・水色・青・グレー)が目立たないか

**直し方**: 枝・つぶの数がまちがっていて、題が正しいときは `panel`、題だけがくずれたときは `title` で直す(下のスクリプト)。両方なら、引数を出力だけにして全部を PIL でかく。

### 代替案・パネルの描き直し・題の焼き直し: PIL

- パネルの左はしが x=816 からずれた画像では、`PX` をその位置に変える。`title` はパネルの左 `CUT` までをクリーム色でぬってから題をかく。`panel` は `CUT` から右をぬってから絵をかく。
- 画像が1280×670でないと止まる。先にサイズを合わせる(下のチェックリスト)。

```bash
# 全部を PIL でかく
/usr/bin/python3 - covers/yuki-kessho.png <<'PY'
# 雪の結晶のカバー(1280×670)を PIL でかく・直す。
# 使い方: /usr/bin/python3 make_cover.py <出力>                        全部を PIL でかく
#         /usr/bin/python3 make_cover.py <出力> title <Geminiの画像>    左の題だけを焼き直す(右の絵は残る)
#         /usr/bin/python3 make_cover.py <出力> panel <Geminiの画像>    右のパネルだけを描き直す(左の題は残る)
import sys, math
from PIL import Image, ImageDraw, ImageFont
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
W, H, S = 1280, 670, 3
BIG, SMALL = ['雪の結晶の枝は、', 'なぜ6本なの?'], ['水をつくる小さなつぶが', '「手をつなぐ」と、', '六角形の輪になる']
TITLE = '雪の結晶の枝は、なぜ6本なの? 水をつくる小さなつぶが「手をつなぐ」と、六角形の輪になる'
assert ''.join(BIG) + ' ' + ''.join(SMALL) == TITLE and len(TITLE) == 44
PX = 816                       # 右のパネルの左はし。Gemini のパネルがずれているときは、その位置に変える
CUT = PX - 20                  # 題と絵のさかい目
mode = sys.argv[2] if len(sys.argv) > 2 else 'all'
assert mode in ('all', 'title', 'panel')
im = Image.new('RGB', (W * S, H * S), CREAM)
d = ImageDraw.Draw(im)
if mode != 'all':
    g = Image.open(sys.argv[3]).convert('RGB'); assert g.size == (W, H), g.size
    im.paste(g.resize(im.size, Image.LANCZOS))
    d.rectangle([0, 0, CUT * S, H * S] if mode == 'title' else [CUT * S, 0, W * S, H * S], fill=CREAM)
def P(pts): return [(x * S, y * S) for x, y in pts]
def polar(c, r, a): t = math.radians(a); return (c[0] + r * math.sin(t), c[1] - r * math.cos(t))
def line(pts, fill, w):
    d.line(P(pts), fill=fill, width=round(w * S), joint='curve')
    for x, y in pts: d.ellipse([(x - w / 2) * S, (y - w / 2) * S, (x + w / 2) * S, (y + w / 2) * S], fill=fill)
def bar(c, a, r1, w):
    t = math.radians(a); u, n = (math.sin(t), -math.cos(t)), (math.cos(t), math.sin(t)); k = w / 2 * math.tan(math.pi / 6)
    return [(c[0] + u[0] * r + n[0] * s, c[1] + u[1] * r + n[1] * s) for r, s in ((0, -w / 2), (r1 - k, -w / 2), (r1, 0), (r1 - k, w / 2), (0, w / 2))]
def panel():
    d.rounded_rectangle([PX * S, 46 * S, 1232 * S, 624 * S], radius=34 * S, fill=TEAL, outline=BROWN, width=7 * S)
    cx = (PX + 1232) / 2
    # 雪の結晶: 枝は6本、60度ずつ(時計の12・2・4・6・8・10時の向き)
    c, R, core = (cx, 216), 148, 44
    ps = [[polar(c, core, 60 * k) for k in range(6)]]
    for a in range(0, 360, 60):
        ps.append(bar(c, a, R, 20))
        for p, l, w in ((64, 32, 13), (90, 44, 13), (116, 24, 12)): ps += [bar(polar(c, p, a), a + s, l, w) for s in (-60, 60)]
    for p in ps: line(p + [p[0]], BROWN, 12)
    for p in ps: d.polygon(P(p), fill=CREAM)
    line([polar(c, core, 60 * k) for k in range(7)], TEAL, 4)
    for a in range(0, 360, 60): line([polar(c, core, a), polar(c, R - 14, a)], TEAL, 4)
    # 6このつぶが手をつないだ輪。まん中には何も無い
    q = [polar((cx, 500), 70, 60 * k) for k in range(6)]
    for i in range(6): line([q[i], q[i - 1]], BROWN, 22)
    for i in range(6): line([q[i], q[i - 1]], TERRA, 12)
    for x, y in q: d.ellipse([(x - 25) * S, (y - 25) * S, (x + 25) * S, (y + 25) * S], fill=TERRA, outline=BROWN, width=5 * S)
def title():
    y = 104
    for lines, size, step in ((BIG, 84, 112), (SMALL, 58, 82)):
        f = ImageFont.truetype(FONT, size * S)
        for t in lines:
            q = (60 * S, y * S)
            d.text(q, t, font=f, fill=BROWN, anchor='la', stroke_width=S, stroke_fill=BROWN)
            b = d.textbbox(q, t, font=f, anchor='la', stroke_width=S)
            print('%s: x=%d-%d y=%d-%d' % (t, b[0] // S, b[2] // S, b[1] // S, b[3] // S)); assert b[2] / S < CUT - 10 and b[3] / S < H - 40
            y += step
        y += 14
if mode != 'title': panel()
if mode != 'panel': title()
im.resize((W, H), Image.LANCZOS).save(sys.argv[1])
print(sys.argv[1], Image.open(sys.argv[1]).size)
PY
# 題だけ:     1行目を /usr/bin/python3 - covers/yuki-kessho.png title gemini.png <<'PY' に変える
# パネルだけ: 1行目を /usr/bin/python3 - covers/yuki-kessho.png panel gemini.png <<'PY' に変える
# (gemini.png は、Gemini の画像を1280×670に合わせたもの)
```

---

## 2. 解説イラスト(3枚を1つのスクリプトで作る)

- 出力: 1200×900 の PNG が3枚。引数は出力先のディレクトリ。
- 文字が画像の外へ出る・文字どうしが重なる・32ピクセルより小さい字があると、スクリプトが止まる。

```bash
/usr/bin/python3 - illustrations <<'PY'
# 雪の結晶の解説イラスト3枚(1200×900)を PIL で作図する。
# 使い方: /usr/bin/python3 make_figs.py <出力ディレクトリ>
#   → yuki-kessho-01.png(つぶの手つなぎ) -02.png(枝がのびる流れ) -03.png(温度と形)
import sys, os, math
from PIL import Image, ImageDraw, ImageFont

OUT = sys.argv[1]
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
W, H, S = 1200, 900, 3   # 3倍で描いて縮小する(線のふちをなめらかにする)
MIN_SIZE = 32            # これより小さい字は使わない(幅390ピクセルに縮めて約10ピクセル)
ARMS = [60 * k for k in range(6)]   # 結晶の枝の向き。真上が0度、時計回り

def polar(c, r, a):
    """真上が0度、時計回りが正"""
    t = math.radians(a)
    return (c[0] + r * math.sin(t), c[1] - r * math.cos(t))
def hexagon(c, r, rot=0): return [polar(c, r, rot + 60 * k) for k in range(6)]
def bar(c, a, r0, r1, w):
    """中心 c から a の向きへ、r0 から r1 までの棒。先は120度にとがる"""
    t = math.radians(a); u, n = (math.sin(t), -math.cos(t)), (math.cos(t), math.sin(t)); k = w / 2 * math.tan(math.pi / 6)
    return [(c[0] + u[0] * r + n[0] * s, c[1] + u[1] * r + n[1] * s) for r, s in ((r0, -w / 2), (r1 - k, -w / 2), (r1, 0), (r1 - k, w / 2), (r0, w / 2))]

class Canvas:
    def __init__(self):
        self.im = Image.new('RGB', (W * S, H * S), CREAM)
        self.d = ImageDraw.Draw(self.im)
        self.boxes = []
    def P(self, pts): return [(x * S, y * S) for x, y in pts]
    def line(self, pts, fill=BROWN, width=4):
        """はしと曲がり角の丸い線"""
        self.d.line(self.P(pts), fill=fill, width=round(width * S), joint='curve')
        for x, y in pts: self.d.ellipse([(x - width / 2) * S, (y - width / 2) * S, (x + width / 2) * S, (y + width / 2) * S], fill=fill)
    def poly(self, pts, fill, outline=BROWN, width=4):
        self.d.polygon(self.P(pts), fill=fill); self.line(list(pts) + [pts[0]], outline, width)
    def union(self, pieces, fill, outline, width):
        """重なった図形を1つにまとめて、外がわだけにふちをつける"""
        for p in pieces: self.d.polygon(self.P(p), fill=outline); self.line(list(p) + [p[0]], outline, width * 2)
        for p in pieces: self.d.polygon(self.P(p), fill=fill)
    def circle(self, c, r, fill=None, outline=BROWN, width=4):
        x, y = c
        self.d.ellipse([(x - r) * S, (y - r) * S, (x + r) * S, (y + r) * S], fill=fill, outline=outline, width=round(width * S))
    def rrect(self, box, r=30, fill=TEAL_L, outline=BROWN, width=5):
        self.d.rounded_rectangle([v * S for v in box], radius=r * S, fill=fill, outline=outline, width=round(width * S))
    def text(self, xy, s, size, fill=BROWN, anchor='mm', bold=True):
        assert size >= MIN_SIZE, (s, size)
        f = ImageFont.truetype(FONT, size * S)
        sw = max(1, round(size * S / 45)) if bold else 0
        q = (xy[0] * S, xy[1] * S)
        self.d.text(q, s, font=f, fill=fill, anchor=anchor, stroke_width=sw, stroke_fill=fill)
        b = [v / S for v in self.d.textbbox(q, s, font=f, anchor=anchor, stroke_width=sw)]
        assert b[0] >= 24 and b[1] >= 12 and b[2] <= W - 24 and b[3] <= H - 12, ('はみ出し', s, b)
        for t, o in self.boxes:   # 文字どうしの重なり
            assert b[2] <= o[0] or o[2] <= b[0] or b[3] <= o[1] or o[3] <= b[1], ('文字の重なり', s, t)
        self.boxes.append((s, b))
        return b
    def arrow(self, a, b, fill, w=12, hd=26, edge=3):
        """a から b への矢印。先は b"""
        l = math.dist(a, b); u = ((b[0] - a[0]) / l, (b[1] - a[1]) / l); n = (-u[1], u[0])
        q = lambda t, s: (a[0] + u[0] * t + n[0] * s, a[1] + u[1] * t + n[1] * s)
        self.poly([q(0, w / 2), q(l - hd, w / 2), q(l - hd, hd * .6), b, q(l - hd, -hd * .6), q(l - hd, -w / 2), q(0, -w / 2)], fill, BROWN, edge)
    def star(self, c, R, core, w, twigs=(), lw=5):
        """六角形の板(中心から角まで core)の角から、6本の枝を R までのばす。twigs=(枝の上の位置, 長さ, 太さ) の小枝は、枝から60度"""
        ps = [hexagon(c, core)]
        if R > core:
            for a in ARMS:
                ps.append(bar(c, a, 0, R, w))
                for p, l, tw in twigs: ps += [bar(polar(c, p, a), a + s, 0, l, tw) for s in (-60, 60)]
        self.union(ps, CREAM, TEAL, lw)
        if R > core:   # もとの六角形と、枝のすじ
            self.line(hexagon(c, core) + [polar(c, core, 0)], TEAL, 3)
            for a in ARMS: self.line([polar(c, core, a), polar(c, R - w * .55, a)], TEAL, 3)
    def plate(self, c, r, th):
        """うすい六角形の板。表は正六角形で、右下に厚みをつける"""
        f = hexagon(c, r); g = [(x + th * .8, y + th) for x, y in f]
        self.union([[f[k], f[(k + 1) % 6], g[(k + 1) % 6], g[k]] for k in range(6)] + [g], TEAL, TEAL, 5)
        self.poly(f, CREAM, TEAL, 5)
        self.line(hexagon(c, r * .62) + [polar(c, r * .62, 0)], TEAL, 3)
    def prism(self, c, r, L, tilt=0, lw=5, sq=.42):
        """六角形の柱(たてに L)。上の切り口は、ななめ上から見た六角形"""
        t = math.radians(tilt)
        R = lambda x, y: (c[0] + x * math.cos(t) - y * math.sin(t), c[1] + x * math.sin(t) + y * math.cos(t))
        top = [R(r * math.cos(math.radians(60 * k)), -L / 2 - r * sq * math.sin(math.radians(60 * k))) for k in range(6)]
        bot = [R(r * math.cos(math.radians(60 * k)), L / 2 - r * sq * math.sin(math.radians(60 * k))) for k in range(6)]
        for i, j in ((3, 4), (4, 5), (5, 0)):   # 手前の3つの面
            self.poly([top[i], top[j], bot[j], bot[i]], CREAM, TEAL, lw)
        self.poly(top, CREAM, TEAL, lw)
    def badge(self, c, n):
        self.circle(c, 25, TERRA, BROWN, 4); self.text(c, str(n), 34)
    def save(self, name):
        os.makedirs(OUT, exist_ok=True)
        p = os.path.join(OUT, name)
        self.im.resize((W, H), Image.LANCZOS).save(p)
        print(p, Image.open(p).size)

# ---------------- 図1: つぶの手つなぎ(たとえの図) ----------------
A, BR = 110, 30                 # となりのつぶとの間、つぶの半径
PANEL = (44, 142, 744, 814)     # 真上から見た図のわく
MID = (394, 478)                # まん中の輪の中心
def arm(C, a, b, fill=TERRA):
    """a から b へのびる手(先が丸い)"""
    C.line([a, b], BROWN, 25); C.line([a, b], fill, 16)
def fig1():
    C = Canvas()
    C.text((600, 50), '6こが手をつなぐと、六角形の輪', 58)
    C.text((394, 112), '真上から見たところ(たとえの図)', 36)
    base = C.im.copy()
    C.rrect(PANEL)
    # 輪の中心は60度ずつの向きにならぶ。輪の6つの角が、つぶの場所
    rings = [(MID[0] + 1.5 * A * i, MID[1] + math.sqrt(3) * A * (j + i / 2)) for i in range(-4, 5) for j in range(-5, 6)]
    dots = {}
    for c in rings:
        for p in hexagon(c, A, 30): dots[(round(p[0]), round(p[1]))] = p
    keep = [p for p in dots.values() if -80 < p[0] < 900 and 0 < p[1] < 1000]
    C.d.polygon(C.P(hexagon(MID, A, 30)), fill=CREAM)
    for p in keep:
        for q in keep:
            if p < q and abs(math.dist(p, q) - A) < 2:
                m = lambda t: (p[0] + (q[0] - p[0]) * t, p[1] + (q[1] - p[1]) * t)
                arm(C, p, q)
                n = ((q[1] - p[1]) / A * 9, (p[0] - q[0]) / A * 9); o = m(.5)   # 手と手のつなぎ目
                C.line([(o[0] - n[0], o[1] - n[1]), (o[0] + n[0], o[1] + n[1])], BROWN, 4)
    for p in keep: C.circle(p, BR, TERRA, BROWN, 5)
    for n, p in enumerate(hexagon(MID, A, -30)): C.text(p, str(n + 1), 38)
    C.text((MID[0], MID[1] - 22), '1つ', 38); C.text((MID[0], MID[1] + 24), 'の輪', 38)
    # わくの外へ出たところを消して、わくの線をかき直す
    mask = Image.new('L', C.im.size, 0)
    ImageDraw.Draw(mask).rounded_rectangle([v * S for v in PANEL], radius=30 * S, fill=255)
    base.paste(C.im, (0, 0), mask); C.im.paste(base); C.rrect(PANEL, fill=None)
    C.text((394, 852), 'となりの輪と、つぶを分け合って広がる', 36)
    # 右: 1つのつぶの手は4本
    x = 972
    C.text((x, 166), '1つのつぶの手は4本', 38); C.text((x, 214), 'ななめから見たところ', 32, bold=False)
    for y, up in ((398, 1), (622, -1)):
        C.d.ellipse([(x - 170) * S, (y - 54) * S, (x + 170) * S, (y + 54) * S], fill=TEAL_L)
        if up < 0: arm(C, (x, y), (x, y + 118), CREAM)
        for a in (8, 128, 236):    # 同じ段の3本(ななめ上から見るので、たてにつぶす)
            t = math.radians(a); arm(C, (x, y), (x + 128 * math.cos(t), y - 48 * math.sin(t)))
        if up > 0: arm(C, (x, y), (x, y - 118), CREAM)
        C.circle((x, y), 38, TERRA, BROWN, 5)
    C.text((x + 34, 300), '上の段へ', 34, anchor='lm'); C.text((x + 34, 726), '下の段へ', 34, anchor='lm')
    C.text((x, 498), '3本は同じ段へ', 36)
    C.text((x, 800), '残りの1本は', 38); C.text((x, 850), '上か下の段へ', 38)
    C.save('yuki-kessho-01.png')

# ---------------- 図2: 枝がのびる流れ ----------------
CX, CY, CORE = (140, 380, 668, 1012), 278, 62     # 4つの中心の x、中心の y、もとの六角形の大きさ
MX = (250, 506, 826)                              # 段階をつなぐ矢印のまん中(どの結晶にも近づけない)
STAGE = [(62, 26, ()), (82, 26, ()), (118, 26, ()), (146, 22, ((80, 46, 14), (106, 28, 13)))]   # 枝の先まで、太さ、小枝
def fig2():
    C = Canvas()
    C.text((600, 50), '六角形の角から、枝が6本のびる', 58)
    C.rrect((32, 98, 1168, 506))
    for i, (cx, (R, w, tw), s) in enumerate(zip(CX, STAGE, ('六角形の板', '角が出っぱる', '6本の枝になる', '小さな枝も出る'))):
        C.star((cx, CY), R, CORE, w, tw)
        C.badge((cx - (62, 78, 92, 110)[i], 134), i + 1)
        C.text((cx, 468), s, 35)
        if i: C.arrow((MX[i - 1] - 27, CY), (MX[i - 1] + 27, CY), TERRA, 12, 28)
    # ②を大きく
    C.rrect((32, 530, 560, 880))
    c, z = (296, 705), 1.15
    C.star(c, 82 * z, CORE * z, 26 * z)
    for a in ARMS: C.arrow(polar(c, 143, a), polar(c, 104, a), TERRA, 10, 24)
    # 水蒸気の点。角の先の6つのほかにも、まわり全体にある
    for x, y in [polar(c, 156, a) for a in ARMS] + [(182, 560), (410, 562), (88, 646), (500, 640), (112, 716), (64, 706), (476, 712), (530, 722),
                 (92, 778), (506, 796), (186, 850), (408, 852), (236, 590), (358, 588), (234, 824), (356, 826), (520, 570), (72, 846), (524, 858)]:
        C.circle((x, y), 7, TERRA, BROWN, 3)
    C.badge((74, 572), 2)
    C.badge((744, 582), 2); C.text((780, 584), 'を大きく見ると', 36, anchor='lm', bold=False)
    C.text((862, 654), '角は水蒸気が', 56); C.text((862, 722), 'とどきやすい', 56)
    C.text((862, 794), 'だから、角が先に育つ', 38)
    C.circle((690, 850), 9, TERRA, BROWN, 3); C.text((712, 850), '…水蒸気(目に見えない)', 32, anchor='lm', bold=False)
    C.save('yuki-kessho-02.png')

# ---------------- 図3: 温度と形 ----------------
def fig3():
    C = Canvas()
    C.text((600, 48), '温度で変わる、雪の結晶の形', 58)
    C.rrect((32, 94, 1168, 780))
    ts, xs = (2, 5, 15, 30), (178, 459, 741, 1022)
    for x, t in zip(xs, ts):
        C.text((x, 142), 'マイナス%d℃' % t, 40); C.text((x, 188), 'くらい', 34)
    r1, r2, l1, l2 = 328, 598, 444, 740
    C.plate((xs[0] - 4, r1), 74, 6); C.text((xs[0], l1), 'うすい板', 38)
    C.star((xs[0], r2), 100, 34, 22, ((62, 32, 16),)); C.text((xs[0], l2), '星', 38)
    C.prism((xs[1], r1), 46, 120); C.text((xs[1], l1), '柱', 38)
    for dx, dy, tl in ((-52, 6, -9), (0, -6, 4), (54, 8, 13)): C.prism((xs[1] + dx, r2 + dy), 11, 170, tl, 4)
    C.text((xs[1], l2), '細い針', 38)
    C.plate((xs[2] - 4, r1), 74, 6); C.text((xs[2], l1), '板', 38)
    C.star((xs[2], r2), 112, 22, 13, ((34, 22, 9), (54, 36, 9), (74, 26, 9)), 4); C.text((xs[2], l2), '枝の多い星', 38)
    C.plate((xs[3] - 52, 310), 56, 6); C.prism((xs[3] + 60, 350), 32, 100, 8)
    C.prism((xs[3] - 56, 520), 32, 100, -8); C.plate((xs[3] + 48, 560), 56, 6)
    C.text((xs[3], 694), '板と柱が', 38); C.text((xs[3], l2), 'まざる', 38)
    C.arrow((44, 816), (966, 816), TERRA, 14, 34); C.text((1072, 816), 'もっと寒い', 38)
    C.text((600, 862), 'およその目安。水蒸気の量でも、形が変わる', 36)
    C.save('yuki-kessho-03.png')

fig1(); fig2(); fig3()
PY
```

### 図1: 6こが手をつなぐと、六角形の輪(`yuki-kessho-01.png`、30行目の📎)
- 左: 真上から見た、つぶ28このあみ。完全に見える輪は7つ。どのつぶも、同じ段の手は3本。棒のまん中の短い線が、手と手のつなぎ目。
- 右: つぶ1この手は4本。オレンジの3本が同じ段、クリーム色の1本が上か下の段。

### 図2: 六角形の角から、枝が6本のびる(`yuki-kessho-02.png`、52行目の📎)
- 枝の向きは、4つの段階も、下の大きな図も、真上から60度ずつでそろえた。小さな枝も、枝から60度。

### 図3: 温度で変わる、雪の結晶の形(`yuki-kessho-03.png`、69行目の📎)
- 4つの温度の間に線は無い。下に「およその目安」。
- マイナス2℃とマイナス15℃の星は、どちらも枝が6本。マイナス15℃のほうが、小さな枝が多い。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670**、解説イラストは **1200×900**。
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/yuki-kessho.png').size)"
  ```
  カバーが1280×670でない場合は、比を切り落としで合わせてから拡大・縮小する(引き伸ばさない)。切り落としが1割を超える場合は再生成する。
- [ ] 解説イラストを直したら、下の検査スクリプトが「総合: PASS」か(20秒ほどかかる)。画像の画素から、枝とつぶの手を数えている。
  枝が5本・7本の図、枝の向きが6度ずれた図、手が1本足りない図、輪のまん中につぶがある図、段階の順番をまちがえた図では、FAIL になることも確認した。
- [ ] 目視: 文字の内容は検査スクリプトでは読めない。温度と形の名前を、本文62〜65行目とくらべる。
- [ ] 幅390ピクセルに縮めて、字が読めるか(2026-12-24 に確認済み)。

```bash
/usr/bin/python3 - illustrations articles/yuki-kessho.md <<'PY'
# 図の枝の数・向き・つぶの手の数を、画像の画素から確かめる。
# 使い方: /usr/bin/python3 check_figs.py <3枚の図があるディレクトリ> <記事の .md>
import sys, os, re, math
import numpy as np
from PIL import Image, ImageFilter
D, ART = sys.argv[1:3]
PAL = {'cream': (0xFB, 0xF3, 0xE4), 'terra': (0xE0, 0x84, 0x54), 'shade': (0xBF, 0x67, 0x3C),
       'teal': (0x3A, 0x69, 0x60), 'teal_l': (0x92, 0xB5, 0xAB), 'brown': (0x48, 0x36, 0x28)}
NG = []
def judge(name, ok, info=''):
    print('%s %s: %s' % ('OK' if ok else 'NG', name, info))
    if not ok: NG.append(name)
def near(c, k, tol=40): return max(abs(a - b) for a, b in zip(c, PAL[k])) <= tol
def load(n):
    im = Image.open(os.path.join(D, 'yuki-kessho-%s.png' % n)).convert('RGB')
    judge('図%s サイズ' % n, im.size == (1200, 900), str(im.size))
    b = im.tobytes(); hit = sum(any(max(abs(b[i + j] - p[j]) for j in range(3)) <= 12 for p in PAL.values()) for i in range(0, len(b), 3))
    judge('図%s パレットの色の割合' % n, hit / 1080000 > .92, '%.1f%%(残りは線のふちの中間色)' % (hit / 10800))
    return im
def mask(f):
    """f が真の画素の図。線のふちの中間色でできる、5画素までの細いすき間は、うめる"""
    m = Image.new('L', (1200, 900)); m.putdata([255 if f((i % 1200, i // 1200)) else 0 for i in range(1080000)])
    m = m.filter(ImageFilter.MaxFilter(5)).filter(ImageFilter.MinFilter(5)); q = m.load()
    return m, lambda p: q[p] > 0
def runs(f, c, r, sx=1, sy=1):
    """中心 c、半径 r の円の上で、f が真になる場所の数と、それぞれのまん中の角度(真上が0度、時計回り)"""
    v = [f((round(c[0] + sx * r * math.sin(math.radians(a / 2))), round(c[1] - sy * r * math.cos(math.radians(a / 2))))) for a in range(720)]
    if all(v) or not any(v): return []
    z = v.index(False); out = []; st = None
    for k in range(z, z + 721):
        on = v[k % 720]
        if on and st is None: st = k
        if not on and st is not None:
            if k - st > 3: out.append(((st + k - 1) / 4) % 360)
            st = None
    return sorted((a + 5) % 360 - 5 for a in out)
def dev(a, w): return abs((a - w + 180) % 360 - 180)

# ---- 図1: つぶを見つけて、手の数・向き・輪を数える ----
im = load('01'); px = im.load()
box = (49, 147, 739, 809)      # わくの内がわ
m, hand = mask(lambda p: near(px[p], 'terra') or near(px[p], 'brown'))
e = m.filter(ImageFilter.MinFilter(31)).load()   # 手や字は消えて、つぶの中心だけが残る
seen, dots = set(), []
for y in range(box[1], box[3]):
    for x in range(box[0], box[2]):
        if e[x, y] and (x, y) not in seen:
            st, g = [(x, y)], []; seen.add((x, y))
            while st:
                q = st.pop(); g.append(q)
                for n in ((q[0] + 1, q[1]), (q[0] - 1, q[1]), (q[0], q[1] + 1), (q[0], q[1] - 1)):
                    if e[n] and n not in seen: seen.add(n); st.append(n)
            dots.append((sum(q[0] for q in g) / len(g), sum(q[1] for q in g) / len(g), len(g)))
judge('図1 つぶの数', len(dots) == 28, '%d こ' % len(dots))
def fix(d):
    """つぶのふちの点(手の無いところ)に円をあてはめて、中心と半径を正す"""
    pts = []
    for a in range(0, 360, 5):
        t = math.radians(a); k = 20
        while k < 42 and hand((round(d[0] + k * math.sin(t)), round(d[1] - k * math.cos(t)))): k += .25
        pts.append((k, d[0] + k * math.sin(t), d[1] - k * math.cos(t)))
    pts = [p[1:] for p in pts if p[0] < 35]
    m = np.array([[2 * x, 2 * y, 1] for x, y in pts]); x, y, q = np.linalg.lstsq(m, np.array([x * x + y * y for x, y in pts]), rcond=None)[0]
    return x, y, math.sqrt(q + x * x + y * y)
dots = [fix(d) for d in dots]
hs = [runs(hand, d, 41) for d in dots]
R = [d[2] for d in dots]; judge('図1 つぶは同じ大きさ', max(R) - min(R) < 1, '半径 %.1f〜%.1f' % (min(R), max(R)))
judge('図1 どのつぶも、同じ段の手は3本', all(len(h) == 3 for h in hs), '手の数 %s' % sorted({len(h) for h in hs}))
judge('図1 手は120度ずつ', all(len(h) == 3 and dev(h[1] - h[0], 120) < 3 and dev(h[2] - h[1], 120) < 3 for h in hs))
pair = [math.dist(a[:2], b[:2]) for i, a in enumerate(dots) for b in dots[:i]]; L = min(pair)
judge('図1 つぶの間は、どこも同じ', all(p < L + 2.5 or p > 1.6 * L for p in pair), 'となりとの間 %.1f〜%.1f' % (L, max(p for p in pair if p < 1.2 * L)))
# 輪: 手でつながった先をたどり、6こでもとへもどるか
def nxt(i, a):
    t = (dots[i][0] + L * math.sin(math.radians(a)), dots[i][1] - L * math.cos(math.radians(a)))
    return next((j for j, d in enumerate(dots) if math.dist(d[:2], t) < 6), None)
rings = set()
for i in range(len(dots)):
    for a in hs[i]:
        p, q, ang = [i], i, a
        for _ in range(12):
            q = nxt(q, ang)
            if q is None or q == i: break
            p.append(q)
            back = (ang + 180) % 360; o = sorted(hs[q], key=lambda h: (h - back) % 360 if dev(h, back) > 5 else 999); ang = o[0]
        if q == i: rings.add(frozenset(p))
judge('図1 手をたどると、どの輪も6こ', len(rings) == 7 and all(len(r) == 6 for r in rings), 'わくの中の輪 %d こ、つぶの数 %s' % (len(rings), sorted({len(r) for r in rings})))
cs = [[sum(dots[k][n] for k in r) / 6 for n in (0, 1)] for r in rings]
judge('図1 輪のまん中につぶが無い', all(min(math.dist(c, d[:2]) for d in dots) > .95 * L for c in cs))
share = sum(1 for i in range(len(dots)) if sum(i in r for r in rings) >= 2)
judge('図1 となりの輪とつぶを分け合う', share == 12, '2つ以上の輪に入るつぶ %d こ' % share)
for nm, y, w in (('上', 398, 0), ('下', 622, 180)):
    _, f = mask(lambda p: near(px[p], 'terra') or near(px[p], 'brown') or (near(px[p], 'cream') and abs(p[0] - 972) < 9))
    h = runs(f, (972, y), 60, 1, .85)
    judge('図1 右の%sのつぶの手は4本' % nm, len(h) == 4 and any(dev(a, w) < 3 for a in h), '向き %s' % [round(a) for a in h])

# ---- 結晶の枝 ----
def icemask(): return mask(lambda p: not near(px[p], 'teal_l', 25))[1]
def star(nm, c, rs, R):
    """rs の円のどれで切っても、枝が6本、60度ずつ。R より外には何も無い。60度回すと重なる"""
    got = [runs(ice, c, r) for r in rs]
    judge(nm + ' 枝は6本、60度ずつ', all(len(g) == 6 and all(dev(a, 60 * k) < 1.5 for k, a in enumerate(g)) for g in got), '半径%s → %s' % (rs, [[round(a, 1) for a in g] for g in got]))
    k = Image.new('L', (2 * R + 1, 2 * R + 1)); k.putdata([255 if ice((c[0] - R + x, c[1] - R + y)) else 0 for y in range(2 * R + 1) for x in range(2 * R + 1)])
    o = k.load(); q = k.rotate(60, Image.BICUBIC).load()
    pts = [(x, y) for x in range(2 * R + 1) for y in range(2 * R + 1) if math.dist((x, y), (R, R)) < R - 1]
    bad = sum((o[p] > 127) != (q[p] > 127) for p in pts) / sum(o[p] > 127 for p in pts)
    judge(nm + ' 60度回すと重なる', bad < .035, 'ずれ %.1f%%' % (100 * bad))
def hexa(nm, c, r):
    """角は6つ。真上から60度ずつで、角までのきょりは、辺のまん中までの約1.15倍"""
    def edge(a):
        t = math.radians(a); k = r * .7
        while ice((round(c[0] + k * math.sin(t)), round(c[1] - k * math.cos(t)))): k += .25
        return k
    v = [edge(60 * i) for i in range(6)]; s = [edge(60 * i + 30) for i in range(6)]
    judge(nm + ' 正六角形', max(v) - min(v) < 2.5 and max(s) - min(s) < 2.5 and 1.1 < sum(v) / sum(s) < 1.18, '角まで %.1f〜%.1f、辺まで %.1f〜%.1f' % (min(v), max(v), min(s), max(s)))
im = load('02'); px = im.load(); ice = icemask()
hexa('図2 ①', (140, 278), 62)
star('図2 ②', (380, 278), (74, 80), 90)
star('図2 ③', (668, 278), (74, 90, 110), 126)
star('図2 ④', (1012, 278), (72, 141), 152)
star('図2 ②の拡大', (296, 705), (86, 92), 101)
tip = [max(r for r in range(40, 160) if ice((x, 278 - r)) and all(ice((x, 278 - q)) for q in range(40, r))) for x in (140, 380, 668, 1012)]
judge('図2 枝はだんだん長くなる', tip == sorted(tip) and len(set(tip)) == 4, '中心から先まで %s' % tip)
z = lambda p: near(px[p], 'terra', 25)
h = runs(z, (296, 705), 125)
judge('図2 水蒸気の矢印は6つの角へ', len(h) == 6 and all(dev(a, 60 * k) < 2.5 for k, a in enumerate(h)), str([round(a) for a in h]))
w = [sum(z((296 + s, 705 - r)) for s in range(-20, 21)) for r in (113, 136)]
judge('図2 矢印の先は結晶のほう', w[1] < 12 and sum(z((296 + s, 705 - 122)) for s in range(-20, 21)) > w[1] + 3, '柄の太さ %d' % w[1])

im = load('03'); px = im.load(); ice = icemask()
star('図3 マイナス2℃の星', (178, 598), (45, 94), 106)
star('図3 マイナス15℃の星', (741, 598), (104, 108), 118)
row = [near(px[x, 330], 'teal') for x in range(400, 520)]   # 柱を横に切ると、手前の面が3つ(たての線が4本)
n = sum(1 for i in range(1, 120) if row[i] and not row[i - 1])
judge('図3 柱は手前に3つの面(六角柱)', n == 4, 'たての線 %d 本' % n)
t = open(ART, encoding='utf-8').read()
rows = re.findall(r'^- マイナス(\d+)℃くらい: (.+)$', t, re.M)
judge('本文の目安', rows == [('2', 'うすい板や星'), ('5', '柱や細い針'), ('15', 'ふたたび、板や星'), ('30', '板と柱がまざる')], '%s(図の字は目でくらべる)' % rows)
print('総合:', 'FAIL ' + str(NG) if NG else 'PASS')
PY
```

出力(2026-12-24、`illustrations/` の3枚):
```
OK 図01 サイズ: (1200, 900)
OK 図01 パレットの色の割合: 95.7%(残りは線のふちの中間色)
OK 図1 つぶの数: 28 こ
OK 図1 つぶは同じ大きさ: 半径 30.3〜30.6
OK 図1 どのつぶも、同じ段の手は3本: 手の数 [3]
OK 図1 手は120度ずつ: 
OK 図1 つぶの間は、どこも同じ: となりとの間 109.4〜110.9
OK 図1 手をたどると、どの輪も6こ: わくの中の輪 7 こ、つぶの数 [6]
OK 図1 輪のまん中につぶが無い: 
OK 図1 となりの輪とつぶを分け合う: 2つ以上の輪に入るつぶ 12 こ
OK 図1 右の上のつぶの手は4本: 向き [0, 86, 237, 300]
OK 図1 右の下のつぶの手は4本: 向き [86, 180, 237, 300]
OK 図02 サイズ: (1200, 900)
OK 図02 パレットの色の割合: 96.0%(残りは線のふちの中間色)
OK 図2 ① 正六角形: 角まで 67.2〜67.7、辺まで 58.4〜59.6
OK 図2 ② 枝は6本、60度ずつ: 半径(74, 80) → [[0.0, 59.8, 119.5, 180.0, 240.8, 300.2], [0.0, 59.2, 119.5, 180.8, 240.5, 300.0]]
OK 図2 ② 60度回すと重なる: ずれ 2.2%
OK 図2 ③ 枝は6本、60度ずつ: 半径(74, 90, 110) → [[0.0, 59.2, 120.2, 180.0, 240.5, 300.2], [0.0, 59.2, 119.8, 180.0, 240.2, 299.8], [0.0, 59.5, 119.8, 180.0, 240.5, 300.0]]
OK 図2 ③ 60度回すと重なる: ずれ 2.4%
OK 図2 ④ 枝は6本、60度ずつ: 半径(72, 141) → [[0.0, 59.5, 119.8, 180.0, 240.5, 300.2], [0.0, 59.8, 119.8, 180.2, 240.2, 300.0]]
OK 図2 ④ 60度回すと重なる: ずれ 2.3%
OK 図2 ②の拡大 枝は6本、60度ずつ: 半径(86, 92) → [[-0.2, 59.5, 120.0, 180.2, 240.5, 300.2], [-0.2, 59.5, 119.5, 180.2, 241.0, 300.0]]
OK 図2 ②の拡大 60度回すと重なる: ずれ 1.6%
OK 図2 枝はだんだん長くなる: 中心から先まで [67, 87, 123, 151]
OK 図2 水蒸気の矢印は6つの角へ: [0, 60, 120, 180, 240, 300]
OK 図2 矢印の先は結晶のほう: 柄の太さ 6
OK 図03 サイズ: (1200, 900)
OK 図03 パレットの色の割合: 95.2%(残りは線のふちの中間色)
OK 図3 マイナス2℃の星 枝は6本、60度ずつ: 半径(45, 94) → [[0.0, 59.0, 119.8, 180.0, 240.8, 300.2], [0.0, 59.8, 120.0, 180.0, 240.2, 300.2]]
OK 図3 マイナス2℃の星 60度回すと重なる: ずれ 3.0%
OK 図3 マイナス15℃の星 枝は6本、60度ずつ: 半径(104, 108) → [[-0.2, 59.5, 120.0, 180.2, 240.2, 300.2], [-0.2, 59.5, 120.0, 180.2, 240.2, 300.0]]
OK 図3 マイナス15℃の星 60度回すと重なる: ずれ 3.2%
OK 図3 柱は手前に3つの面(六角柱): たての線 4 本
OK 本文の目安: [('2', 'うすい板や星'), ('5', '柱や細い針'), ('15', 'ふたたび、板や星'), ('30', '板と柱がまざる')](図の字は目でくらべる)
総合: PASS
```

保存先: `covers/yuki-kessho.png` / `illustrations/yuki-kessho-01.png` / `-02.png` / `-03.png`。
解説イラストのファイル名は、本文の📎マーカーと一致している(画像の記法への差し替えは `note-formatter` の担当)。
