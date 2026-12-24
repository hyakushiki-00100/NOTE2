# 盲点の記事 画像生成プロンプト・作図スクリプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-24)の `articles/mouten.md` の行番号。整形後は `articles/mouten.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順**: イラスト1(16行目)→ イラスト2(50行目)→ イラスト3(72行目)。番号順と本文の順番は一致している。

**案件**: note ブランド「せんせいのふしぎノート」記事「盲点」(`articles/mouten.md`)用イラスト一式。
**確定タイトル**: 「だれの目にも「見えない場所」があるのに、なぜ気づかないの? カードでさがす、自分の「盲点」」(45字。コードで計数し、本文2行目と一致。「?」と直後のスペースは半角。**内側の2組のかぎかっこは題の一部**)
**用途**: カバーは Gemini に貼り付けるプロンプト(生成はオーナー)。**解説イラスト3枚は PIL の作図**で、Gemini 用のプロンプトは用意しない。試すカードは十字と丸の間の長さが本文のきょりの計算の前提になっていて、断面図は左右を1つまちがえると本文と反対の説明になるため。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | 既存の `profile/icon.png` をそのまま使う。作り直さない |
| 記事カバー(`covers/mouten.png`、1280×670) | 未生成(下のプロンプトでオーナーが生成) |
| 解説イラスト1(`illustrations/mouten-01.png`、**1280×670**、試すカード) | PIL で作図・配置済み(2026-12-24)。`check_figs.py` 合格、目視確認済み。人が実際に試す確認はまだ |
| 解説イラスト2(`illustrations/mouten-02.png`、1200×900、右目の断面) | PIL で作図・配置済み(2026-12-24)。`check_figs.py` 合格、目視確認済み |
| 解説イラスト3(`illustrations/mouten-03.png`、1200×900、2行2列) | 同上 |

---

## 判断の記録(`writer`/`note-qa` の確認対象)

**イラスト1だけ 1280×670 にした理由**
- ほかの解説イラストは 1200×900(4:3)だが、これは見る図ではなく、**画面の上で実際に試す道具**。十字と丸の間の長さが、試せるきょりを決める。
- 本文14行目は、スマートフォンを横向きにするよう案内している。横向きの画面は高さが低い。4:3 では、幅いっぱいに表示すると高さが画面に入りきらないことがある。横長なら、幅をいっぱいに使っても高さが約半分ですみ、十字と丸を一度に画面に入れやすい。
- 十字と丸の間を1000ピクセルとり、丸の外がわに80ピクセルの余白を残せる。
- 本文16行目の📎と、きょりの計算の※(141〜145行目)が、この大きさと位置を前提にしている。**切り抜き・余白の追加・縮小した貼りかえをしない。**

**色**: 十字はダークブラウン、丸はディープティール。クリームとの明るさの差は 10.4:1 と 5.7:1。テラコッタは差が小さいので使わない。イラスト2・3でも同じ色にして、「あのカードの十字と丸」と分かるようにした。

**📎マーカーから足した・決めた点**
- **イラスト2の「レンズ」**: 本文に出てこない言葉。光が交わる所にある物の名前が無いと、読者が迷うため書いた。気になる場合は `C.text((424, 330), 'レンズ', …)` と、その引き出し線を消せばよい。
- **イラスト2の「約15度」「前(見ている方)」「視神経(脳へ)」**: 本文56・42・46行目の内容。
- **イラスト2の薄いティールの線**: 光を感じるタイルの手前を通り、出口へ集まる神経の線(本文44・46行目)。文字は付けていない。
- **イラスト2の大きさの比**: 向き(15度)は計算どおり。十字・丸・神経の太さ・タイルの大きさは、見やすさのための大きさ。出口のはばは約8度で、本文の盲点のはば(5〜6度)より少し広い。光がレンズで折れ曲がる様子は省き、交わる点を通る直線にした。
- **イラスト2の左右**: 右目を真上から見て、前を図の上にしたので、耳がわが右、鼻がわが左。左目の図として使い回さない(左右が反対になる)。
- **イラスト3**: 右の列に「丸があった所」の印、下に「まわりと同じ色に見える」「しまがつながって見える」を足した。印はカードの外に置き、カードの中には何もかかない(穴や輪があるように見えるのをさけるため)。カードのふちの線は、説明用の絵だけのもの。十字と丸の中心の位置は試すカードと同じ比で、大きさは約1.3倍。

**安全・内容面の制約(全画像共通)**
- リアルな眼球・血管・充血した目・眼帯・涙・目の病気に見える絵はかかない。
- 目を強く押さえる絵、歩きながら試す絵はかかない(本文14・18行目の注意に反するため)。
- 色は CLAUDE.md の4色と陰影・淡色だけ。例外の色は使わない。

---

## 1. 記事カバー(`covers/mouten.png`, 1280×670)

左にタイトル、右にパネル(片目を手でおおい、十字と丸のカードを持つ子ども)。

**改行(6行)**
- 大きく: だれの目にも/「見えない場所」が/あるのに、/なぜ気づかないの?
- 小さめに(約4分の3): カードでさがす、/自分の「盲点」

IPAPゴシックの仮組みでは、大76px・小56pxで、いちばん長い4行目の右端が x=689。右のパネル(x=816〜)に重ならない。

**子どもの手の向き**: 本文の手順1(左目をおおう)に合わせ、絵の**右がわ**の目(子ども自身の左目)をおおう。
**カードの大きさ**: 横はばは画像の約4分の1で、十字と丸の間もせまい。試すカード(イラスト1)と見まちがえない大きさにした。

### Gemini 用プロンプト

下のコードブロックを丸ごとコピーして貼る。画風・色・禁止事項も全部入っている。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain flat cream (#fbf3e4) background.

On the right side of the image, occupying roughly the right third of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Everything in the picture except the title is inside this panel.

Inside the panel, draw one cheerful elementary school child, seen from the front, from the chest up, sitting still and facing us. The child is a very simple picture-book character, not a portrait and not like any real person: a round head with flat cream (#fbf3e4) skin and a dark brown outline, short simple dark brown (#483628) hair, a small closed smiling mouth, and a plain terracotta orange (#e08454) sweater with no pattern. There is no nose or only a tiny dot for the nose.

The child gently covers one eye with one hand. The covered eye is the one on the right side of the picture. The hand comes up from the right side of the picture and rests softly over that eye like a cupped palm, with four fingers held together and a thumb, drawn very simply; it hides that eye completely and does not press, squeeze or rub it. The other eye, on the left side of the picture, is open and is just one small, solid, dark brown oval dot, calm and friendly, with a tiny simple eyebrow. The eye has no white part, no iris, no pupil, no eyelashes, no highlight and no lines around it.

With the other hand, which comes from the left side of the picture, the child holds up one small card in front of the chest, below the chin, and shows it to us. The card is a plain cream horizontal rectangle, nearly twice as wide as it is tall, with slightly rounded corners and a dark brown outline. It is clearly a small hand-held card: its width is about one quarter of the width of the whole image, and it stays completely inside the panel. The simple fingers hold only the left edge of the card and do not hide anything on it. On the card there are exactly two shapes, at the same height and about the same size: a thick dark brown plus-shaped cross near the left end, and a solid deep teal (#3a6960) circle near the right end. Both shapes are completely visible and there is plain cream between them. The card does not cover the child's face. The child has exactly two hands: one over the eye and one on the card.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
だれの目にも
「見えない場所」が
あるのに、
なぜ気づかないの?
カードでさがす、
自分の「盲点」
The first four lines are large and all the same size. The last two lines are smaller, about three quarters of the size of the first four lines, and both the same size, with a slightly wider space between the fourth line and the fifth line. Read as one sentence, the full title is:
だれの目にも「見えない場所」があるのに、なぜ気づかないの? カードでさがす、自分の「盲点」
Every character in the six lines must match it exactly, with no characters added, removed or changed, and the title is drawn only once. The Japanese corner brackets are part of the title and must be drawn. There are exactly two pairs: one pair around 見えない場所 in the second line, and one pair around 盲点 in the sixth line. There are no other brackets anywhere in the image, and the whole title is not put in brackets. The word 盲点 is written with 盲, which has 亡 on top and 目 below, followed by 点; it is never 盲目, 亡点 or 肓点. The word 気づかない uses づ, the character つ with two small dots, never ず. The word カード has a long sound bar ー between カ and ド. The question mark at the end of the fourth line may be drawn either narrow or full width. Leave a clear empty margin of at least eight percent of the image height above the first line and below the last line, and at least four percent of the image width at the left edge. The title and the panel must not touch or overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628) of even thickness. No photorealism. Use only these colors: cream (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for all outlines and all text. Text is dark brown, never black. The child's skin is the same flat cream as the background. Do not introduce any other colors such as white, beige, tan, peach, skin color, yellow, red, pink, purple, blue, light blue, green, gray or black, no blush on the cheeks, and do not use gradients, glows, sparkles, soft shading, textures, drop shadows or transparency. The color codes are instructions for you only; never write color codes into the image. The mood is calm, cheerful and curious.

Do not draw realistic eyes, eyeballs, a large single eye, staring or scary eyes, red eyes, blood vessels, tears, eye patches, bandages, glasses, injuries, doctors, eye charts, medical equipment, brains, black holes, dark spots or anything that looks like an illness. The child is not crying, not in pain, not tired and not surprised. Do not draw a second person, a teacher, an animal, a phone, a computer, arrows, question marks outside the title, speech bubbles or anything else that this prompt does not ask for.

The only text allowed in the image is the Japanese title above, written once in those six lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image, and leave the card free of writing: it has only the cross shape and the circle shape on it.
```

**検品**
- [ ] **タイトルが一字一句同じか(最重要)**。まちがいやすい字: 「盲」→「肓」「亡」「育」、「場所」、「気づ」→「気ず」、「だ」「が」「ぜ」「ド」「で」の濁点、「カード」の「ー」
- [ ] かぎかっこが2組(「見えない場所」と「盲点」)だけあるか。題の全体がかっこで囲まれていないか
- [ ] タイトルが2回描かれていないか。6行の改行と、大4行・小2行の大きさが指定どおりか。端やパネルに接していないか
- [ ] 手でおおっているのが、絵の**右がわ**の目か(左がわなら、本文の手順と反対なので再生成)
- [ ] 手が2つだけか。指の数や形がおかしくないか。目を強く押さえているように見えないか
- [ ] 開いている目が、小さい点の目か。リアルな目・眼帯・涙・充血・けがに見える所が無いか
- [ ] 特定の実在の人に見えないか
- [ ] カードは、左が十字・右が丸の1つずつか。文字が無いか。パネルより小さいか
- [ ] パレット外の色(ほおのピンク、はだの色、白目)が無いか
- [ ] サイズが1280×670か。ちがう場合は、比を切り落としで合わせてから拡大・縮小する(引き伸ばさない)。切り落としが1割を超える場合は再生成する
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/mouten.png').size)"
  ```

**直し方**: 題の文字だけがくずれたときは、下のスクリプトで左の題だけを焼き直す。絵のまちがい(目の左右、手、カード)は再生成する。

### 題だけの焼き直し: PIL

- 引数は、Gemini の画像(1280×670)、出力(別のファイル)、右の絵の左はしの x(省くと816)。
- x から16ピクセル左までをクリームでぬり、題をかく。それより右は、もとの画素のまま残る。
- パネルの左はしが816より左にあるときは、その位置を3つ目の引数でわたす。715より小さいと、題が入りきらずに止まる。
- 仮のパネルをかいた画像で動作を確認済み。Gemini の実物ではまだ試していない。

```bash
/usr/bin/python3 - covers/mouten-gemini.png covers/mouten.png 816 <<'PY'
# Gemini のカバー(1280×670)の、左の題だけを正しい文字で焼き直す。右の絵は残る。
# 使い方: /usr/bin/python3 make_cover.py <Geminiの画像> <出力(別のファイル)> [右の絵の左はし。はじめは 816]
import sys, os
from PIL import Image, ImageDraw, ImageFont
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, BROWN = '#FBF3E4', '#483628'
W, H, S = 1280, 670, 3
BIG = ['だれの目にも', '「見えない場所」が', 'あるのに、', 'なぜ気づかないの?']
SMALL = ['カードでさがす、', '自分の「盲点」']
TITLE = 'だれの目にも「見えない場所」があるのに、なぜ気づかないの? カードでさがす、自分の「盲点」'
assert ''.join(BIG) + ' ' + ''.join(SMALL) == TITLE and len(TITLE) == 45
src, out = sys.argv[1:3]
PX = int(sys.argv[3]) if len(sys.argv) > 3 else 816
assert os.path.abspath(src) != os.path.abspath(out), '出力は別のファイルにする'
g = Image.open(src).convert('RGB'); assert g.size == (W, H), g.size
im = g.resize((W * S, H * S), Image.LANCZOS)
d = ImageDraw.Draw(im)
d.rectangle([0, 0, (PX - 16) * S, H * S], fill=CREAM)      # 前の題を消す
y = 70
for lines, size, step in ((BIG, 76, 94), (SMALL, 56, 76)):
    f = ImageFont.truetype(FONT, size * S)
    for t in lines:
        x = 60
        d.text((x * S, y * S), t, font=f, fill=BROWN, anchor='la', stroke_width=S, stroke_fill=BROWN)
        b = [v / S for v in d.textbbox((x * S, y * S), t, font=f, anchor='la', stroke_width=S)]
        print('%s: x=%d-%d y=%d-%d' % (t, b[0], b[2], b[1], b[3]))
        assert b[0] >= 40 and b[2] < PX - 24 and b[3] < H - 50, ('はみ出し', t, b)
        y += step
    y += 12
fin = im.resize((W, H), Image.LANCZOS)
fin.paste(g.crop((PX - 16, 0, W, H)), (PX - 16, 0))        # 右の絵は、もとの画素のまま
fin.save(out); print(out, Image.open(out).size)
PY
```

---

## 2. 解説イラスト(3枚を1つのスクリプトで作る)

- 出力: `mouten-01.png`(1280×670)、`-02.png`・`-03.png`(1200×900)。引数は出力先のディレクトリ。
- 文字のはみ出し・文字どうしの重なり・34ピクセルより小さい字があると、スクリプトが止まる。

```bash
/usr/bin/python3 - illustrations <<'PY'
# 盲点の解説イラスト3枚を PIL で作図する。
# 使い方: /usr/bin/python3 make_figs.py <出力ディレクトリ>
#   → mouten-01.png(試すカード、1280×670) -02.png(右目の断面、1200×900) -03.png(2行2列、1200×900)
import sys, os, math
from PIL import Image, ImageDraw, ImageFont

OUT = sys.argv[1]
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
S = 4                    # 4倍で描いて縮小する(線のふちをなめらかにする)
MIN_SIZE = 34            # これより小さい字は使わない(幅390ピクセルに縮めて約11ピクセル)

class Canvas:
    def __init__(self, w, h):
        self.w, self.h = w, h
        self.im = Image.new('RGB', (w * S, h * S), CREAM)
        self.d = ImageDraw.Draw(self.im)
        self.boxes = []
    def P(self, pts): return [(x * S, y * S) for x, y in pts]
    def line(self, pts, fill=BROWN, width=4):
        self.d.line(self.P(pts), fill=fill, width=round(width * S), joint='curve')
    def poly(self, pts, fill): self.d.polygon(self.P(pts), fill=fill)
    def rect(self, x0, y0, x1, y1, fill):      # 右と下のはしは含まない(中心がずれない)
        self.d.rectangle([round(x0 * S), round(y0 * S), round(x1 * S) - 1, round(y1 * S) - 1], fill=fill)
    def circle(self, c, r, fill, ry=None):
        ry = ry or r
        self.d.ellipse([(c[0] - r) * S, (c[1] - ry) * S, (c[0] + r) * S - 1, (c[1] + ry) * S - 1], fill=fill)
    def cross(self, c, size, bar, fill=BROWN):
        h, b = size / 2, bar / 2
        self.rect(c[0] - h, c[1] - b, c[0] + h, c[1] + b, fill)
        self.rect(c[0] - b, c[1] - h, c[0] + b, c[1] + h, fill)
    def head(self, tip, ang, size, fill):
        """矢印の頭。ang は進む向き(右が0度、下が90度)"""
        t = math.radians(ang); u, n = (math.cos(t), math.sin(t)), (-math.sin(t), math.cos(t))
        b = (tip[0] - u[0] * size, tip[1] - u[1] * size)
        self.poly([tip, (b[0] + n[0] * size * .5, b[1] + n[1] * size * .5), (b[0] - n[0] * size * .5, b[1] - n[1] * size * .5)], fill)
    def text(self, xy, s, size, fill=BROWN, anchor='mm', bold=True):
        assert size >= MIN_SIZE, (s, size)
        f = ImageFont.truetype(FONT, size * S)
        sw = max(1, round(size * S / 45)) if bold else 0
        q = (xy[0] * S, xy[1] * S)
        self.d.text(q, s, font=f, fill=fill, anchor=anchor, stroke_width=sw, stroke_fill=fill)
        b = [v / S for v in self.d.textbbox(q, s, font=f, anchor=anchor, stroke_width=sw)]
        assert b[0] >= 20 and b[1] >= 12 and b[2] <= self.w - 20 and b[3] <= self.h - 12, ('はみ出し', s, b)
        for t, o in self.boxes:
            assert b[2] <= o[0] or o[2] <= b[0] or b[3] <= o[1] or o[3] <= b[1], ('文字の重なり', s, t)
        self.boxes.append((s, b))
    def save(self, name):
        os.makedirs(OUT, exist_ok=True)
        p = os.path.join(OUT, name)
        self.im.resize((self.w, self.h), Image.BOX).save(p)
        print(p, Image.open(p).size)

# ---------------- 図1: 試すカード(本文の📎の数値どおり) ----------------
def fig1():
    C = Canvas(1280, 670)
    C.cross((140, 335), 120, 32)
    C.circle((1140, 335), 60, TEAL)
    C.save('mouten-01.png')

# ---------------- 図2: 右目を真上から見た断面 ----------------
ANG = 15                     # 丸の向き = 出口の向き(光の交わる点から見て、まん前・まん後ろから何度か)
EC, R = (640, 578), 212      # 目の玉の中心、タイルの内側の面の半径
TILE, WALL = 26, 12          # タイルの厚み、外がわのかべの厚み
N = (EC[0], EC[1] - R / 2)   # 光の交わる点 = レンズの中心
OBJ_Y = 128                  # 十字と丸の高さ(図の上ほど前)
HALF = 3.8                   # 出口の半分の幅(N から見た角度)
def ray(a, r=R):
    """N から、まん後ろ(下)より a 度だけ左(鼻がわ)へ進み、目の中心から半径 r の円に当たる点"""
    ux, uy = -math.sin(math.radians(a)), math.cos(math.radians(a))
    dx, dy = N[0] - EC[0], N[1] - EC[1]
    b = ux * dx + uy * dy
    t = -b + math.sqrt(b * b - (dx * dx + dy * dy - r * r))
    return (N[0] + ux * t, N[1] + uy * t)
def on(a, r):
    """目の中心から見て、下から a 度だけ左の、半径 r の点"""
    t = math.radians(a); return (EC[0] - r * math.sin(t), EC[1] + r * math.cos(t))
def cen(p): return math.degrees(math.atan2(EC[0] - p[0], p[1] - EC[1]))
def arcpts(a0, a1, r, n=90): return [on(a0 + (a1 - a0) * i / n, r) for i in range(n + 1)]

def fig2():
    C = Canvas(1200, 900)
    cross = (EC[0], OBJ_Y)
    maru = (N[0] + (N[1] - OBJ_Y) * math.tan(math.radians(ANG)), OBJ_Y)
    g0, g1 = cen(ray(ANG - HALF)), cen(ray(ANG + HALF))      # 出口の両はし(目の中心から見た角度)
    end, fov = ray(ANG), ray(0)
    TOP = 156                # かべは、下から左右へ 156 度まで。残りの上があいていて、光が入る
    # 外がわのかべ(出口だけあいている)
    ro = R + TILE + WALL
    C.poly(arcpts(-TOP, g0, ro) + arcpts(g0, -TOP, R + TILE - 1), BROWN)
    C.poly(arcpts(g1, TOP, ro) + arcpts(TOP, g1, R + TILE - 1), BROWN)
    # 目の前の、光が通るまく
    C.line(arcpts(TOP, 360 - TOP, ro - 5), TEAL_L, 10)
    # 光を感じるタイル
    RET = 112
    for a0, a1, n in ((-RET, g0, 21), (g1, RET, 13)):
        C.poly(arcpts(a0, a1, R) + arcpts(a1, a0, R + TILE), TERRA)
        C.line(arcpts(a0, a1, R + 1.5), BROWN, 3)
        for i in range(n + 1):
            a = a0 + (a1 - a0) * i / n
            C.line([on(a, R), on(a, R + TILE)], BROWN, 3)
    # 視神経(出口から外へ、うしろの鼻がわへ)
    mid = (g0 + g1) / 2
    p0, p1 = on(g0, R + 2), on(g1, R + 2)
    q0, q1 = on(g0, ro), on(g1, ro)
    v = (-62, 66)
    e0, e1 = (q0[0] + v[0] + 7, q0[1] + v[1] + 4), (q1[0] + v[0] - 7, q1[1] + v[1] - 4)
    C.poly([p0, q0, e0, e1, q1, p1], TEAL_L)
    for k in (.33, .67):
        mix = lambda a, b: (a[0] + (b[0] - a[0]) * k, a[1] + (b[1] - a[1]) * k)
        C.line([mix(p0, p1), mix(q0, q1), mix(e0, e1)], TEAL, 2.5)
    C.line([p0, q0, e0], BROWN, 5); C.line([p1, q1, e1], BROWN, 5)
    # 神経の線(タイルの手前を通って、出口へ集まる)
    for far, g, s in ((-RET, g0, 1), (RET, g1, -1)):
        bend = [on(g + s * (-12 + 14.5 * i / 20), R - 11 + 19 * (i / 20) ** 2) for i in range(21)]
        C.line(arcpts(far, g - s * 12, R - 11) + bend, TEAL_L, 5)
    # レンズ
    C.circle(N, 66, BROWN, 27); C.circle(N, 62, TEAL_L, 23)
    # 光の線
    C.line([cross, (fov[0], fov[1] - 20)], BROWN, 7); C.head((fov[0], fov[1] - 1), 90, 30, BROWN)
    u = (-math.sin(math.radians(ANG)), math.cos(math.radians(ANG)))
    C.line([maru, (end[0] - u[0] * 20, end[1] - u[1] * 20)], TEAL, 7); C.head(end, 90 + ANG, 30, TEAL)
    C.cross(cross, 60, 16); C.circle(maru, 30, TEAL)
    # 15度
    r = 190
    C.line([(N[0] + r * math.sin(math.radians(ANG * i / 20)), N[1] - r * math.cos(math.radians(ANG * i / 20))) for i in range(21)], SHADE, 6)
    C.text((770, 256), '約15度', 38, anchor='lm')
    C.line([(762, 260), (N[0] + r * math.sin(math.radians(10)) + 14, N[1] - r * math.cos(math.radians(10)) - 6)], BROWN, 3)
    # 文字
    def dot(a, b):             # 引き出し線。先に小さい丸
        C.line([a, b], BROWN, 3); C.circle(b, 8, BROWN); C.circle(b, 5, CREAM)
    C.text((600, 44), '右目を、真上から見た図', 50)
    C.text((596, OBJ_Y), '十字', 42, anchor='rm'); C.text((maru[0] + 46, OBJ_Y), '丸', 42, anchor='lm')
    C.text((170, 214), '前(見ている方)', 40); C.line([(170, 180), (170, 140)], BROWN, 8); C.head((170, 112), -90, 34, BROWN)
    C.text((180, 440), '鼻がわ', 46); C.line([(100, 440), (74, 440)], BROWN, 8); C.head((44, 440), 180, 34, BROWN)
    C.text((1020, 440), '耳がわ', 46); C.line([(1100, 440), (1126, 440)], BROWN, 8); C.head((1156, 440), 0, 34, BROWN)
    C.text((424, 330), 'レンズ', 38); C.line([(486, 344), (N[0] - 46, N[1] - 10)], BROWN, 3)
    C.text((920, 580), '網膜', 42, anchor='lm')
    C.text((920, 628), '光を感じる', 36, anchor='lm', bold=False); C.text((920, 670), '細胞がならぶ', 36, anchor='lm', bold=False)
    dot((912, 584), on(-81, R + TILE / 2))
    C.text((800, 820), '網膜のまん中', 42, anchor='lm'); C.text((800, 866), '十字の光がとどく', 36, anchor='lm', bold=False)
    dot((792, 824), on(0, R + TILE / 2 + 1))
    C.text((40, 650), '視神経の出口', 42, anchor='lm')
    C.text((40, 698), '丸の光がとどく', 36, anchor='lm', bold=False)
    C.text((40, 742), '光を感じる細胞がない', 36, anchor='lm')
    dot((388, 748), on(mid, R + TILE))
    C.text((318, 846), '視神経(脳へ)', 40)
    C.save('mouten-02.png')

# ---------------- 図3: 2行2列 ----------------
PW, PH = 480, 251                      # カードの小さい絵(1280×670 と同じ比)
XL, XR, Y1, Y2 = 80, 640, 168, 572     # 左の列・右の列・上の行・下の行
BANDS = 9                              # しまの数
def card(C, x, y, stripe, maru):
    C.rect(x, y, x + PW, y + PH, CREAM)
    if stripe:
        for i in range(0, BANDS, 2): C.rect(x, y + PH * i / BANDS, x + PW, y + PH * (i + 1) / BANDS, TEAL_L)
    k = PW / 1280
    C.cross((x + 140 * k, y + PH / 2), 60, 16)
    if maru: C.circle((x + 1140 * k, y + PH / 2), 30, TEAL)
    w = 5                              # わく(カードのふち)
    for b in ((x - w, y - w, x + PW + w, y), (x - w, y + PH, x + PW + w, y + PH + w), (x - w, y - w, x, y + PH + w), (x + PW, y - w, x + PW + w, y + PH + w)): C.rect(*b, BROWN)
def fig3():
    C = Canvas(1200, 900)
    C.text((XL + PW / 2, 56), 'カードの絵', 48); C.text((XR + PW / 2, 56), '丸が消えたとき', 48)
    mx = XR + PW * 1140 / 1280
    for y, st, cap in ((Y1, False, 'まわりと同じ色に見える'), (Y2, True, 'しまがつながって見える')):
        card(C, XL, y, st, True); card(C, XR, y, st, False)
        C.head((mx, y - 12), 90, 24, SHADE)
        C.text((mx, y - 56), '丸があった所', 34, bold=False)
        C.text((XR + PW / 2, y + PH + 38), cap, 40)
        my = y + PH / 2                # 左から右への矢印
        C.line([(XL + PW + 18, my), (XR - 42, my)], SHADE, 12); C.head((XR - 14, my), 0, 34, SHADE)
    C.save('mouten-03.png')

fig1(); fig2(); fig3()
PY
```

### 図1: 試すカード(`mouten-01.png`、16行目の📎)
- 十字の中心 (140, 335)、丸の中心 (1140, 335)、どちらも大きさ120ピクセル。中心どうしの間は1000ピクセル。ほかは無地。

### 図2: 右目を、真上から見た図(`mouten-02.png`、50行目の📎)
- 十字の光はまっすぐ後ろの「網膜のまん中」へ、右の丸の光は、レンズの所で十字の光と交わって、左の「視神経の出口」へとどく。
- 丸の向きも出口の向きも、光の交わる点から見て15度(スクリプトの `ANG`)。

### 図3: 丸が消えたときの見え方(`mouten-03.png`、72行目の📎)
- 左がカードの絵、右が丸の消えたとき。上は無地、下は横じま。右の列の丸のあった所には、まわりと同じ色・しまだけがある。

---

## 生成後のチェックリスト

- [ ] 下の検査スクリプトが「総合: PASS」か。位置・角度は、画像の画素から測る。
  丸の位置を3ピクセルずらした図、角度を20度にした図、出口をずらした図、左右を反対にした図、黒い穴をかいた図では、FAIL になることも確認した。
- [ ] 目視: 文字の内容は検査スクリプトでは読めない。「鼻がわ」が左、「耳がわ」が右か、本文とくらべる。
- [ ] 幅390ピクセルに縮めて読めるか(2026-12-24 に確認済み)。
- [ ] **投稿の前に、スマートフォン(横向き)とパソコンの note の画面で、丸が本当に消えるか試す**(作図した環境では、人の目で試せていない)。
- [ ] 貼り付けたあと、イラスト1の左右が切れていないか、縮んで表示されていないか。

```bash
/usr/bin/python3 - illustrations <<'PY'
# 図の座標・角度・光の行き先を、できあがった画像の画素から測って確かめる(作図スクリプトの値は使わない)。
# 使い方: /usr/bin/python3 check_figs.py <3枚の図があるディレクトリ>
import sys, os, math
from PIL import Image
D = sys.argv[1]
PAL = {'cream': (0xFB, 0xF3, 0xE4), 'terra': (0xE0, 0x84, 0x54), 'shade': (0xBF, 0x67, 0x3C),
       'teal': (0x3A, 0x69, 0x60), 'teal_l': (0x92, 0xB5, 0xAB), 'brown': (0x48, 0x36, 0x28)}
NG = []
def judge(name, ok, info=''):
    print('%s %s: %s' % ('OK' if ok else 'NG', name, info))
    if not ok: NG.append(name)
def name(c, tol=12):
    for k, p in PAL.items():
        if max(abs(a - b) for a, b in zip(c, p)) <= tol: return k
def load(n, size):
    im = Image.open(os.path.join(D, 'mouten-%s.png' % n)).convert('RGB')
    judge('図%s サイズ' % n, im.size == size, str(im.size))
    if im.size != size: print('総合: FAIL'); sys.exit(1)
    b = im.tobytes(); cnt = {}
    for i in range(0, len(b), 3): k = name(b[i:i + 3]); cnt[k] = cnt.get(k, 0) + 1
    judge('図%s パレットの色の割合' % n, cnt.get(None, 0) / (size[0] * size[1]) < .06, '%.2f%%(残りは線のふちの中間色)' % (100 - 100 * cnt.get(None, 0) / (size[0] * size[1])))
    return im.load(), cnt
def lum(c):
    v = [x / 255 / 12.92 if x / 255 <= .03928 else ((x / 255 + .055) / 1.055) ** 2.4 for x in c]
    return .2126 * v[0] + .7152 * v[1] + .0722 * v[2]
def contrast(a, b): p, q = sorted((lum(a), lum(b)), reverse=True); return (p + .05) / (q + .05)

# ---- 図1: 試すカード ----
px, cnt = load('01', (1280, 670))
def box(px, xs, ys):
    """クリームでない画素の範囲。中心は、はしの画素の外がわどうしの真ん中"""
    q = [(x, y) for x in xs for y in ys if max(abs(a - b) for a, b in zip(px[x, y], PAL['cream'])) > 90]
    x0, x1, y0, y1 = min(p[0] for p in q), max(p[0] for p in q) + 1, min(p[1] for p in q), max(p[1] for p in q) + 1
    return (x0 + x1) / 2, (y0 + y1) / 2, x1 - x0, y1 - y0, len(q)
cr, ma = box(px, range(0, 640), range(670)), box(px, range(640, 1280), range(670))
judge('図1 十字の中心は (140, 335)', cr[:2] == (140, 335), '(%.1f, %.1f)、大きさ %d×%d' % cr[:4])
judge('図1 丸の中心は (1140, 335)', ma[:2] == (1140, 335), '(%.1f, %.1f)' % ma[:2])
judge('図1 丸の直径は120', ma[2:4] == (120, 120) and abs(ma[4] / (math.pi * 60 ** 2) - 1) < .02, '%d×%d、面積は円の%.1f%%' % (ma[2], ma[3], 100 * ma[4] / (math.pi * 3600)))
judge('図1 中心どうしの間は1000', ma[0] - cr[0] == 1000 and ma[1] == cr[1], '%.1f' % (ma[0] - cr[0]))
stray = sum(1 for x in range(1280) for y in range(670) if px[x, y] != PAL['cream'] and not (78 <= x < 202 or 1078 <= x < 1202) or px[x, y] != PAL['cream'] and not 273 <= y < 397)
judge('図1 十字と丸のほかは無地', stray == 0, 'クリーム #FBF3E4 でない画素は %d' % stray)
judge('図1 背景との明るさの差', min(contrast(PAL['cream'], px[140, 335]), contrast(PAL['cream'], px[1140, 335])) > 4.5,
      '十字 %.1f:1、丸 %.1f:1' % (contrast(PAL['cream'], px[140, 335]), contrast(PAL['cream'], px[1140, 335])))
lo, hi = 1.06 / math.tan(math.radians(15 + 2.75)), .94 / math.tan(math.radians(15 - 2.75))
print('   参考: 盲点を15度・横はば5.5度とすると、丸がまるごと入るきょりは、間の長さの%.1f〜%.1f倍(真ん中は%.1f倍)' % (lo, hi, 1 / math.tan(math.radians(15))))

# ---- 図2: 角度と光の行き先 ----
px, _ = load('02', (1200, 900))
def fit(ys, x0, x1):
    """各行の、ティールの画素の中心に直線をあてる → x = a + b*y"""
    p = []
    for y in ys:
        q = [x for x in range(x0, x1) if name(px[x, y]) == 'teal']
        if q and max(q) - min(q) < 14: p.append((y, sum(q) / len(q)))
    if len(p) < 50: print('NG 図2 光の線が見つからない'); print('総合: FAIL'); sys.exit(1)
    n = len(p); my = sum(a for a, _ in p) / n; mx = sum(b for _, b in p) / n
    b = sum((y - my) * (x - mx) for y, x in p) / sum((y - my) ** 2 for y, _ in p)
    return mx - b * my, b, n
cx = [x for x in range(500, 700) if name(px[x, 112]) == 'brown' and x > 600]; cx = (min(cx) + max(cx)) / 2    # 十字のたて棒 = まん前
up, dn = fit(range(180, 320), 440, 840), fit(range(510, 730), 460, 820)
a_up, a_dn = math.degrees(math.atan(-up[1])), math.degrees(math.atan(-dn[1]))
judge('図2 丸の光は、まん前から右(耳がわ)へ約15度', abs(a_up - 15) < .5, '%.2f度' % a_up)
judge('図2 目に入ったあとは、左(鼻がわ)へ約15度', abs(a_dn - 15) < .5, '%.2f度' % a_dn)
judge('図2 前とあとが1本の直線', abs(up[0] + up[1] * 450 - dn[0] - dn[1] * 450) < 1, 'y=450 でのずれ %.2fピクセル' % abs(up[0] + up[1] * 450 - dn[0] - dn[1] * 450))
b1 = [x for x in range(600, 680) for y in (560, 600, 680) if name(px[x, y]) == 'brown']
judge('図2 十字の光はまっすぐ後ろへ', max(b1) - min(b1) < 9 and abs(sum(b1) / len(b1) - cx) < 1, '十字は x=%.1f、目の中の線は x=%.1f' % (cx, sum(b1) / len(b1)))
ny = (cx - up[0]) / up[1]                     # 2本の交わる点の高さ
ls = [(x, y) for x in range(565, 716) for y in range(430, 515) if name(px[x, y]) == 'teal_l']
lx, ly = (min(p[0] for p in ls) + max(p[0] for p in ls)) / 2, (min(p[1] for p in ls) + max(p[1] for p in ls)) / 2
judge('図2 光はレンズの所で交わる', math.dist((cx, ny), (lx, ly)) < 6, '交わる点 (%.1f, %.1f)、レンズの中心 (%.1f, %.1f)' % (cx, ny, lx, ly))
# タイルの切れめ = 出口。交わる点から見た角度で、まん後ろを0度、左(鼻がわ)を正とする
tr = [(x, y) for x in range(380, 900) for y in range(560, 850) if name(px[x, y]) == 'terra']
deg = sorted(math.degrees(math.atan2(cx - x, y - ny)) for x, y in tr if y > ny + 60)
gaps = [(a, b) for a, b in zip(deg, deg[1:]) if b - a > 2]
judge('図2 タイルの切れめは1か所だけ', len(gaps) == 1, '%s' % [(round(a, 1), round(b, 1)) for a, b in gaps])
g = gaps[0] if gaps else (0, 0); mid = sum(g) / 2
judge('図2 出口の中心は、鼻がわへ約15度', abs(mid - 15) < .7, '%.1f度(はば %.1f度)' % (mid, g[1] - g[0]))
judge('図2 丸の光は出口に当たる', g[0] + 1 < a_dn < g[1] - 1, '光 %.1f度、出口 %.1f〜%.1f度' % (a_dn, *g))
judge('図2 十字の光はタイルのある所(まん中)に当たる', any(abs(d) < 2.5 for d in deg) and not g[0] < 0 < g[1], '0度')

# ---- 図3: 2行2列 ----
px, _ = load('03', (1200, 900))
XL, XR, W3, Y1, Y2, H3 = 80, 640, 480, 168, 572, 251
mc = round(1140 / 1280 * W3)                  # カードの中の丸の位置
R3 = 45                                       # 丸(半径30)より広く見る
for lab, y0 in (('上(無地)', Y1), ('下(しま)', Y2)):
    cy = y0 + H3 // 2
    judge('図3 %s 左に丸がある' % lab, all(name(px[XL + mc + dx, cy + dy]) == 'teal' for dx, dy in ((0, 0), (25, 0), (-25, 0), (0, 25), (0, -25))), 'ティールの丸')
    bad = sum(1 for y in range(y0, y0 + H3) for x in range(XR + 110, XR + W3) if max(abs(a - b) for a, b in zip(px[x, y], px[XR + 200, y])) > 2)
    judge('図3 %s 右は、どの行も横にずっと同じ色' % lab, bad == 0, 'ちがう画素は %d(穴も、しまの切れめも無い)' % bad)
    col = {name(px[XR + mc, y]) for y in range(cy - R3, cy + R3)} - {None}
    judge('図3 %s 丸のあった所の色' % lab, col == ({'cream'} if y0 == Y1 else {'cream', 'teal_l'}), str(sorted(col)))
    same = sum(1 for y in range(y0, y0 + H3) for x in range(0, 380) if max(abs(a - b) for a, b in zip(px[XL + x, y], px[XR + x, y])) > 2)
    judge('図3 %s 丸のほかは、左と右が同じ' % lab, same == 0, 'ちがう画素は %d' % same)
print('総合:', 'FAIL ' + str(NG) if NG else 'PASS')
sys.exit(bool(NG))
PY
```

出力(2026-12-24、`illustrations/` の3枚):
```
OK 図01 サイズ: (1280, 670)
OK 図01 パレットの色の割合: 99.97%(残りは線のふちの中間色)
OK 図1 十字の中心は (140, 335): (140.0, 335.0)、大きさ 120×120
OK 図1 丸の中心は (1140, 335): (1140.0, 335.0)
OK 図1 丸の直径は120: 120×120、面積は円の99.9%
OK 図1 中心どうしの間は1000: 1000.0
OK 図1 十字と丸のほかは無地: クリーム #FBF3E4 でない画素は 0
OK 図1 背景との明るさの差: 十字 10.4:1、丸 5.7:1
   参考: 盲点を15度・横はば5.5度とすると、丸がまるごと入るきょりは、間の長さの3.3〜4.3倍(真ん中は3.7倍)
OK 図02 サイズ: (1200, 900)
OK 図02 パレットの色の割合: 97.33%(残りは線のふちの中間色)
OK 図2 丸の光は、まん前から右(耳がわ)へ約15度: 14.89度
OK 図2 目に入ったあとは、左(鼻がわ)へ約15度: 14.99度
OK 図2 前とあとが1本の直線: y=450 でのずれ 0.48ピクセル
OK 図2 十字の光はまっすぐ後ろへ: 十字は x=639.5、目の中の線は x=639.5
OK 図2 光はレンズの所で交わる: 交わる点 (639.5, 474.0)、レンズの中心 (639.5, 472.0)
OK 図2 タイルの切れめは1か所だけ: [(11.1, 19.6)]
OK 図2 出口の中心は、鼻がわへ約15度: 15.4度(はば 8.5度)
OK 図2 丸の光は出口に当たる: 光 15.0度、出口 11.1〜19.6度
OK 図2 十字の光はタイルのある所(まん中)に当たる: 0度
OK 図03 サイズ: (1200, 900)
OK 図03 パレットの色の割合: 98.58%(残りは線のふちの中間色)
OK 図3 上(無地) 左に丸がある: ティールの丸
OK 図3 上(無地) 右は、どの行も横にずっと同じ色: ちがう画素は 0(穴も、しまの切れめも無い)
OK 図3 上(無地) 丸のあった所の色: ['cream']
OK 図3 上(無地) 丸のほかは、左と右が同じ: ちがう画素は 0
OK 図3 下(しま) 左に丸がある: ティールの丸
OK 図3 下(しま) 右は、どの行も横にずっと同じ色: ちがう画素は 0(穴も、しまの切れめも無い)
OK 図3 下(しま) 丸のあった所の色: ['cream', 'teal_l']
OK 図3 下(しま) 丸のほかは、左と右が同じ: ちがう画素は 0
総合: PASS
```

保存先: `covers/mouten.png` / `illustrations/mouten-01.png` / `-02.png` / `-03.png`。
解説イラストのファイル名は、本文の📎マーカーと一致している(画像の記法への差し替えは `note-formatter` の担当)。
