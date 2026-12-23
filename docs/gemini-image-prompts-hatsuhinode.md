# 初日の出の記事 画像生成プロンプト・作図スクリプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-23)の `articles/hatsuhinode.md` の行番号。整形後は `articles/hatsuhinode.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「初日の出」(`articles/hatsuhinode.md`)用イラスト一式。元日前に投稿する年末の記事。
**確定タイトル**: 「初日の出は、東にあるほど早いの? お正月は、北海道の東のはしより千葉の犬吠埼が先に朝になるわけ」(47字。本文2行目。「?」と直後のスペースは半角)
**用途**: カバーは Gemini にそのまま貼り付けるプロンプトが主、PIL が代替。**解説イラスト3枚は PIL の作図が主**(Gemini 用のプロンプトは用意しない)。

**解説イラストを Gemini に頼らない理由**:
- 日本の形・2地点の上下左右の関係は、生成AIがくずしやすい。
- この記事は「境目が `/` か `\` か」「光がどこから来るか」が中身そのもので、1か所でも逆なら本文と反対の説明になる。
- コードなら角度を指定して描け、描いたあとに画素を測って確かめられる(`check_figs.py`)。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、カバーのプロンプトのコードブロックに全文埋め込み済み。コードブロックを1回コピーすれば足りる。
- プロンプト本文に英大文字の見出し・番号付きの見出しを書かない(見出し語が画像に描き込まれた例があるため)。
- カバーには数字を1つも描かない。タイトル以外の文字も描かせない。

---

## 作図の根拠(向きの確かめ)

**地球全体の図の向き**(北が上・右が東。地軸は画面の縦。太陽は画面の面内にある向きから見る):
- 1月は太陽の赤緯が約マイナス23度。太陽は画面の右下(水平より約23度下)の向きにある。
- 朝夜の境目は、太陽の向きに直角で中心を通る直線。したがって縦から約23度、上が右へたおれる「/」になる。
- 右下が昼、左上が夜。北極(上)は夜の側、南極(下)は昼の側。
- 地球の手前の面は左から右(西から東)へ動くので、左の夜から右の昼へ境目をこえる。見えている境目は「朝の境目」。
- 夏至は赤緯が約プラス23度で、光は右上から、境目は「\」。春分・秋分は赤緯が約0度で、光は右真横から、境目は縦。

**日本の場所での角度**:
- 地球の図では直線の角度は約23度だが、日本の場所では経線が北へ行くほど中心に寄るので、その土地の南北の線から測ると約28〜30度になる。
- そのため、地球の図は約23度、拡大図と「早い方角」の矢印は約30度で描く(📎マーカーの指定どおり)。

**コードでの確かめ**(太陽の位置の近似式。出力は「生成後のチェックリスト」の `check_figs.py`):

| 日付 | 犬吠埼の日の出 | 納沙布岬の日の出 | 犬吠埼での境目のかたむき(正が `/`) |
|---|---|---|---|
| 2027年1月1日 | 6:46:13 | 6:49:18 | +28.1度 |
| 2027年3月21日 | 5:39:50 | 5:19:35 | -0.6度 |
| 2027年6月22日 | 4:21:01 | 3:36:19 | -30.0度 |

1月1日の2つの時刻は、本文の6時46分・6時49分と合う(差は20秒以内)。夏は納沙布岬が先で、本文92行目と合う。

**緯度・経度(位置の計算にだけ使い、画像には書かない)**: 納沙布岬 北緯43.385度・東経145.817度、犬吠埼 北緯35.708度・東経140.869度。
**出典での確認はできていない(未確認)**。この環境では国土地理院・第一管区海上保安本部・国立天文台のページがどれもプロキシで遮断された(403)。
値は書き手側の知識によるもので、この値から計算した日の出の時刻が本文の時刻と合うことは確かめた。

**地図の扱い**: 正確な日本地図の下絵データが無いので、**日本の形は描かない**。
図1は、緯度と経度から計算した2点の位置関係だけを、北が上の模式図にした(東西は2点の平均緯度の cos をかけて縮める)。
図2の拡大図は、同じ投影で2点を置き、犬吠埼の日の出の時刻にちょうど日の出になる場所を計算して、境目の線にした。

---

## 📎マーカーから変えた点(`writer`/`note-qa` の確認対象)

- **図1**: マーカーの「正確な白地図を下絵に」は、下絵データが無いため、位置だけの模式図に変えた(図の下に「日本の形は省いて、2つの岬の位置だけをかいた図です」と明記)。
  本文8行目は「地図で2つの岬(みさき)をくらべてみましょう」なので、言い方を「図で」に変えるかは `writer` が判断する。
- **図1の足した言葉**: 「納沙布岬のほうが東」「犬吠埼のほうが南」「西にある犬吠埼が、3分先に朝になる」(本文12〜14行目・52〜54行目の言葉)。
- **図1の「1等」の旗**: マーカーの指定どおり。2つの岬の中の1番で、日本一ではない(本文16行目)。題を「2つの岬の、朝の競走」にして範囲を示した。
- **図2の拡大図の言葉**: マーカーの「まだ夜の側」は、札では**「まだ日の出前」**にした(日の出の3分前の空はもう明るく、「夜」は言いすぎになるため)。犬吠埼の札は「いま日の出」。
- **図2の足したもの**: 「回る向き」の矢印(本文26行目「地球は西から東へ回る」)。下の2行は本文40行目・52〜54行目の内容。
- **図3**: 太陽の光の矢印と、早い方角の矢印は、向きが反対に見えて混同しやすいので、上の段(地球と光)と下の段(方位の十字と早い方角)に分けた。
- **カバー**: 岬の形は実物の犬吠埼の写しではない、一般的ながけの絵。灯台は本文に無いので描かない。

---

**安全・内容面の制約(全画像共通)**:
- 人物・顔は描かない。太陽に顔を描かない。**太陽を直接見ている人・目の絵にしない**(本文120行目の注意と反対になる)。解説イラストには太陽そのものを描かず、「太陽の光」の矢印だけにした。
- 画像に書く数字は、図1の「2027年」「6時46分」「6時49分」「3分」「1等」「2つ」だけ(本文と📎マーカーにあるもの)。緯度・経度・「23度」などは書かない。
- 配色は CLAUDE.md の4色パレットだけ: クリーム `#FBF3E4`、テラコッタ `#E08454`(陰影 `#BF673C`)、ディープティール `#3A6960`(淡色 `#92B5AB`)、ダークブラウン `#483628`。例外色は使わない。
- 昼=テラコッタ、夜=ディープティール(3枚で統一)。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/hatsuhinode.png`、1280×670) | ✅ 生成済み(2026-12-23)。画像編集なし(JPEG を PNG に変換、生成画像が1280×670)。タイトルは6行版で確定タイトルと一字一句一致(「?」は全角に見える)。右は日の出と岬(がけ)と海。太陽は水平線にあり、顔のある人物はいない |
| 解説イラスト1(`illustrations/hatsuhinode-01.png`、2つの岬の位置と時刻) | ✅ PIL で作図・配置済み(2026-12-23)。`check_figs.py` 合格 |
| 解説イラスト2(`illustrations/hatsuhinode-02.png`、冬の地球と朝の境目+拡大図) | ✅ 同上 |
| 解説イラスト3(`illustrations/hatsuhinode-03.png`、季節の3つの比較) | ✅ 同上。十字の「東」は、矢印に重ならない位置へずらした |

---

## 1. 記事カバー(`covers/hatsuhinode.png`, 1280×670)

左にタイトル、右にパネル(水平線からのぼる朝日、海、岬のがけ)。

**タイトルの改行案(6行。採用)**:
```
初日の出は、
東にあるほど早いの?
お正月は、北海道の
東のはしより
千葉の犬吠埼が
先に朝になるわけ
```
- いちばん長い行は2行目の10字。IPAPゴシック68ピクセルで右端が x=667 になり、パネル(x=780 から)に重ならないことを PIL の代替案で測った。
- 「北海道の/東のはし」「犬吠埼が/先に朝に」と、意味の切れ目で折った。2行目の「?」のあとの半角スペースは改行に置き換わる。

### 主案: Gemini

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream (#fbf3e4) background.

On the right side of the image, occupying roughly the right thirty-six percent of the width, draw one tall rounded rectangle panel with a thick dark brown (#483628) outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges. Inside the panel is a calm New Year's morning at the sea. The upper part, a little more than half of the panel, is a plain cream sky. The lower part is a flat deep teal (#3a6960) sea with a perfectly straight horizontal horizon line and a few short light teal (#92b5ab) wave strokes. On the horizon, toward the right side of the panel, a round terracotta orange (#e08454) sun is rising: only its upper half is visible above the horizon, with a dark brown outline and five short straight rays in shadow tone (#bf673c). The sun has no face. From the left edge of the panel, one rocky cape juts out into the sea toward the right: a simple cliff headland in flat shadow tone (#bf673c) with a dark brown outline and a few straight dark brown crack lines. The cape does not cover the sun. Do not draw anything else in the panel: no lighthouse, no buildings, no people, no boats, no birds, no clouds, no trees, no mountains, no map and no text.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
初日の出は、
東にあるほど早いの?
お正月は、北海道の
東のはしより
千葉の犬吠埼が
先に朝になるわけ
The full title is 「初日の出は、東にあるほど早いの? お正月は、北海道の東のはしより千葉の犬吠埼が先に朝になるわけ」 and every character must match it exactly, with no characters added, removed or changed. The fifth line contains the Japanese place name 犬吠埼: the first kanji is 犬, the second is 吠 (the mouth radical on the left and 犬 on the right), and the third is 埼 (the earth radical on the left, not the mountain radical). All six lines use the same font size, about one tenth of the image height, chosen so that the longest line, the second line with ten characters, fits within the left area without touching the panel. Leave a clear empty margin above the first line equal to at least eight percent of the image height, a margin of at least four percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline. No photorealism. Use only these colors: cream (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628). Do not introduce any other colors such as white, light blue, sky blue, blue, gray, black, green, red, pink, yellow, gold or purple, and do not use gradients, glows, sparkles, lens flare, soft shading or transparency. The color codes are instructions for you only; never write color codes into the image. The mood is calm, hopeful and quiet. Do not draw any people, faces, eyes, hands or characters.

The only text allowed in the image is the Japanese title above, written in those six lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- **タイトル(最重要)**: 一字一句一致し、6行か。「吠」が「吹」「呔」に、「埼」が「崎」(山へん)に、「葉」「岬」「納」などの別の字に化けていないか。「早い」の「早」、「はしより」の抜けに注意。「?」が全角で描かれる程度は許容。
- 太陽が**水平線から上半分だけ**出ているか。太陽に顔が無いか。人・目・灯台・船・鳥・地図が無いか。
- 配色がパレット内か(空が水色、海が青、太陽が黄色になりやすい)。
- タイトルが上端・左端で切れていないか、パネルに重なっていないか。
- **再生成でも文字が直らない場合は、下の PIL の代替案を使う**(タイトルは確実に正しく出る)。

### 代替案: PIL

出力先は引数で指定する(試作は scratchpad で確認済み。行1〜6の右端は x=429〜667 で、パネルに重ならない)。
ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。

```bash
/usr/bin/python3 - covers/hatsuhinode.png <<'EOF'
# 初日の出のカバー(1280×670)の PIL 代替案。
# 使い方: /usr/bin/python3 make_cover.py <出力ファイル>
import sys, os, math
from PIL import Image, ImageDraw, ImageFont
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
W, H, S = 1280, 670, 3
LINES = ['初日の出は、', '東にあるほど早いの?', 'お正月は、北海道の', '東のはしより', '千葉の犬吠埼が', '先に朝になるわけ']
TITLE = '初日の出は、東にあるほど早いの? お正月は、北海道の東のはしより千葉の犬吠埼が先に朝になるわけ'
assert ''.join(LINES[:2]) + ' ' + ''.join(LINES[2:]) == TITLE
P = lambda pts: [(x * S, y * S) for x, y in pts]
im = Image.new('RGB', (W * S, H * S), CREAM)
d = ImageDraw.Draw(im)
f = ImageFont.truetype(FONT, 68 * S)
box = (780, 50, 1230, 620)
for i, t in enumerate(LINES):
    d.text((60 * S, (80 + i * 92) * S), t, font=f, fill=BROWN, anchor='la', stroke_width=S, stroke_fill=BROWN)
    r = d.textbbox((60 * S, (80 + i * 92) * S), t, font=f, anchor='la', stroke_width=S)
    print('行%d: x=%d-%d y=%d-%d' % (i + 1, r[0] // S, r[2] // S, r[1] // S, r[3] // S))
    assert r[2] / S < box[0] - 16
# パネル(朝日と海と岬)
L = Image.new('RGB', im.size, CREAM)
p = ImageDraw.Draw(L)
HZ, SX = 385, 1085   # 水平線の高さ、太陽の中心の x
def ray(a):
    t = math.radians(a)
    p.line(P([(SX + 112 * math.cos(t), HZ + 112 * math.sin(t)), (SX + 150 * math.cos(t), HZ + 150 * math.sin(t))]), fill=SHADE, width=10 * S)
for a in (-160, -125, -90, -55, -20): ray(a)
p.ellipse([(SX - 90) * S, (HZ - 90) * S, (SX + 90) * S, (HZ + 90) * S], fill=TERRA, outline=BROWN, width=5 * S)
p.rectangle([box[0] * S, HZ * S, box[2] * S, box[3] * S], fill=TEAL)
p.line(P([(box[0], HZ), (box[2], HZ)]), fill=BROWN, width=5 * S)
for x, y, w in ((1040, 418, 92), (1062, 452, 50), (1120, 500, 70), (1000, 540, 70), (1130, 570, 56)):
    p.rounded_rectangle([x * S, y * S, (x + w) * S, (y + 9) * S], radius=4 * S, fill=TEAL_L)
cape = [(775, 330), (840, 318), (895, 345), (950, 350), (992, 392), (1000, 432), (1030, 470), (1022, 492), (940, 500), (880, 540), (775, 548)]
p.polygon(P(cape), fill=SHADE); p.line(P(cape + [cape[0]]), fill=BROWN, width=5 * S, joint='curve')
for a, b in (((900, 372), (915, 440)), ((955, 380), (968, 455)), ((845, 355), (852, 420))):
    p.line(P([a, b]), fill=BROWN, width=4 * S)
m = Image.new('L', im.size, 0)
ImageDraw.Draw(m).rounded_rectangle([v * S for v in box], radius=30 * S, fill=255)
im.paste(L, (0, 0), m)
d.rounded_rectangle([v * S for v in box], radius=30 * S, outline=BROWN, width=7 * S)
os.makedirs(os.path.dirname(sys.argv[1]) or '.', exist_ok=True)
im.resize((W, H), Image.LANCZOS).save(sys.argv[1])
print(sys.argv[1], Image.open(sys.argv[1]).size)
EOF
```

---

## 2. 解説イラスト(3枚を1つのスクリプトで作る)

- 出力: 1200×900 の PNG が3枚。引数は出力先のディレクトリ。
- 試作の出力先: `/tmp/claude-0/-home-user-NOTE2/b1f37004-1994-5508-b7d7-b7a8165086ab/scratchpad/hatsu/out/`。
  採用が決まったら、引数を `illustrations` にして同じスクリプトを実行する。
- `/usr/bin/python3` で実行する(`python3` は PIL の読み込みに失敗することがある)。フォントは IPAPゴシック。

```bash
/usr/bin/python3 - illustrations <<'EOF'
# 初日の出の解説イラスト3枚(1200×900)を PIL で作図する。
# 使い方: /usr/bin/python3 make_figs.py <出力ディレクトリ>
#   → hatsuhinode-01.png(2つの岬の位置) -02.png(冬の地球と朝の境目) -03.png(季節の3つの比較)
import sys, os, math
from PIL import Image, ImageDraw, ImageFont

OUT = sys.argv[1]
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'
CREAM, TERRA, SHADE = '#FBF3E4', '#E08454', '#BF673C'
TEAL, TEAL_L, BROWN = '#3A6960', '#92B5AB', '#483628'
S = 3  # 3倍で描いて縮小する(線のふちをなめらかにする)

# 位置の計算にだけ使う値(画像には書かない)。北緯・東経
NOSAPPU = (43.385, 145.817)
INUBOU = (35.708, 140.869)
DECL, H0 = -23.0, -0.833   # 1月1日ごろの太陽の赤緯、日の出とする太陽の高さ(度)
TILT = 23.0                # 地球全体の図で、境目が縦からかたむく角度

class Canvas:
    def __init__(self, w=1200, h=900, bg=CREAM):
        self.w, self.h = w, h
        self.im = Image.new('RGB', (w * S, h * S), bg)
        self.d = ImageDraw.Draw(self.im)
    def P(self, pts): return [(x * S, y * S) for x, y in pts]
    def line(self, pts, fill=BROWN, width=4):
        self.d.line(self.P(pts), fill=fill, width=int(width * S), joint='curve')
    def dash(self, a, b, fill=BROWN, width=3, on=12, off=9):
        L = math.dist(a, b); ux, uy = (b[0] - a[0]) / L, (b[1] - a[1]) / L; t = 0
        while t < L:
            e = min(L, t + on)
            self.line([(a[0] + ux * t, a[1] + uy * t), (a[0] + ux * e, a[1] + uy * e)], fill, width)
            t += on + off
    def poly(self, pts, fill=None, outline=None, width=3):
        if fill: self.d.polygon(self.P(pts), fill=fill)
        if outline: self.line(list(pts) + [pts[0], pts[1]], outline, width)
    def circle(self, c, r, fill=None, outline=None, width=4):
        x, y = c
        self.d.ellipse([(x - r) * S, (y - r) * S, (x + r) * S, (y + r) * S], fill=fill, outline=outline, width=int(width * S))
    def rrect(self, box, r=18, fill=CREAM, outline=BROWN, width=4):
        self.d.rounded_rectangle([v * S for v in box], radius=r * S, fill=fill, outline=outline, width=int(width * S))
    def text(self, xy, s, size, fill=BROWN, anchor='mm', bold=True):
        f = ImageFont.truetype(FONT, size * S)
        sw = max(1, round(size * S / 45)) if bold else 0
        self.d.text((xy[0] * S, xy[1] * S), s, font=f, fill=fill, anchor=anchor, stroke_width=sw, stroke_fill=fill)
    def arrow(self, a, b, fill=BROWN, width=7, head=22, edge=None):
        L = math.dist(a, b); ux, uy = (b[0] - a[0]) / L, (b[1] - a[1]) / L; nx, ny = -uy, ux
        def shape(w, h, ext):
            bx, by = b[0] + ux * ext - ux * h, b[1] + uy * ext - uy * h
            ax, ay = a[0] - ux * ext, a[1] - uy * ext
            return [(ax + nx * w / 2, ay + ny * w / 2), (bx + nx * w / 2, by + ny * w / 2),
                    (bx + nx * h * .62, by + ny * h * .62), (b[0] + ux * ext, b[1] + uy * ext),
                    (bx - nx * h * .62, by - ny * h * .62), (bx - nx * w / 2, by - ny * w / 2),
                    (ax - nx * w / 2, ay - ny * w / 2)]
        if edge: self.poly(shape(width + 6, head + 8, 3), fill=edge)
        self.poly(shape(width, head, 0), fill=fill)
    def save(self, name):
        os.makedirs(OUT, exist_ok=True)
        p = os.path.join(OUT, name)
        self.im.resize((self.w, self.h), Image.LANCZOS).save(p)
        print(p, Image.open(p).size)

def project(p, origin, scale):
    """緯度経度→画面座標(北が上・右が東)。東西は平均緯度の cos をかける"""
    k = math.cos(math.radians((NOSAPPU[0] + INUBOU[0]) / 2))
    return (origin[0] + (p[1] - INUBOU[1]) * k * scale, origin[1] - (p[0] - INUBOU[0]) * scale)

def hour_angle(lat):
    f, d, h = map(math.radians, (lat, DECL, H0))
    return -math.degrees(math.acos((math.sin(h) - math.sin(f) * math.sin(d)) / (math.cos(f) * math.cos(d))))

def morning_line_lon(lat):
    """犬吠埼が日の出の時刻に、緯度 lat でちょうど日の出になる経度"""
    return INUBOU[1] + hour_angle(lat) - hour_angle(INUBOU[0])

def compass(c, C, r=42, size=28, color=BROWN, east_dy=0):
    x, y = c
    C.arrow((x, y + r), (x, y - r), color, 5, 18)
    C.line([(x - r, y), (x + r, y)], color, 4)
    C.text((x, y - r - 20), '北', size, color); C.text((x, y + r + 20), '南', size, color)
    C.text((x - r - 20, y), '西', size, color); C.text((x + r + 20, y + east_dy), '東', size, color)

# ---------------- 図1: 2つの岬の位置 ----------------
def fig1():
    C = Canvas()
    C.text((600, 58), '2つの岬の、朝の競走', 58)
    C.text((600, 122), '2027年の初日の出の時刻(予定)', 34, bold=False)
    C.rrect((40, 160, 1160, 795), 26)
    compass((150, 300), C)
    O, k = (470, 700), 52
    a, b = project(NOSAPPU, O, k), project(INUBOU, O, k)
    assert a[0] > b[0] and a[1] < b[1]
    corner = (b[0], a[1])
    C.dash(corner, a, TEAL, 5); C.dash(corner, b, TEAL, 5)
    # 東へ・南へ
    mx = (corner[0] + a[0]) / 2
    C.text((mx, a[1] - 88), '納沙布岬のほうが', 30, TEAL); C.text((mx, a[1] - 52), '東', 36, TEAL)
    C.arrow((mx - 60, a[1] - 24), (mx + 60, a[1] - 24), TEAL, 8, 24)
    my = (corner[1] + b[1]) / 2
    C.text((corner[0] - 165, my - 22), '犬吠埼のほうが', 30, TEAL); C.text((corner[0] - 165, my + 22), '南', 36, TEAL)
    C.arrow((corner[0] - 34, my - 60), (corner[0] - 34, my + 60), TEAL, 8, 24)
    # 納沙布岬
    C.circle(a, 14, fill=BROWN)
    C.rrect((a[0] + 45, a[1] - 100, a[0] + 425, a[1] + 100), 20)
    cx = a[0] + 235
    C.text((cx, a[1] - 66), 'のさっぷみさき', 26, bold=False)
    C.text((cx, a[1] - 30), '納沙布岬', 46)
    C.text((cx, a[1] + 14), '北海道の東のはし', 28, bold=False)
    C.text((cx, a[1] + 64), '6時49分', 52)
    C.line([(a[0], a[1]), (a[0] + 45, a[1])], BROWN, 4)
    # 犬吠埼
    C.rrect((b[0] + 75, b[1] - 130, b[0] + 455, b[1] + 70), 20, outline=SHADE, width=8)
    cx = b[0] + 265
    C.text((cx, b[1] - 96), 'いぬぼうさき', 26, bold=False)
    C.text((cx, b[1] - 60), '犬吠埼', 46)
    C.text((cx, b[1] - 16), '千葉県', 28, bold=False)
    C.text((cx, b[1] + 34), '6時46分', 52)
    C.line([(b[0], b[1]), (b[0] + 75, b[1])], BROWN, 4)
    # 1等の旗(岬の点から左へ少し下げて立てる)
    fx, fy = b[0] - 120, b[1] + 62
    C.line([(fx, fy), (fx, fy - 108)], BROWN, 7)
    C.poly([(fx, fy - 108), (fx + 92, fy - 108), (fx + 92, fy - 52), (fx, fy - 52)], fill=TERRA, outline=BROWN, width=4)
    C.text((fx + 46, fy - 80), '1等', 36)
    C.line([(fx - 22, fy), (fx + 22, fy)], BROWN, 7)
    C.circle(b, 14, fill=BROWN)
    C.text((600, 830), '西にある犬吠埼が、3分先に朝になる', 40)
    C.text((600, 874), '日本の形は省いて、2つの岬の位置だけをかいた図です', 26, bold=False)
    C.save('hatsuhinode-01.png')

# ---------------- 地球(共通) ----------------
def globe(C, c, R, sun_deg, width=5):
    """北が上・右が東。sun_deg = 太陽のある向き(画面で右が0、下向きが正)。昼=テラコッタ、夜=ディープティール"""
    x, y = c
    box = [(x - R) * S, (y - R) * S, (x + R) * S, (y + R) * S]
    C.d.pieslice(box, sun_deg - 90, sun_deg + 90, fill=TERRA)
    C.d.pieslice(box, sun_deg + 90, sun_deg + 270, fill=TEAL)
    # 朝の境目: 太陽の向きに直角で、中心を通る直線
    t = math.radians(sun_deg - 90)
    C.line([(x + R * math.cos(t), y + R * math.sin(t)), (x - R * math.cos(t), y - R * math.sin(t))], CREAM, width + 4)
    C.line([(x + R * math.cos(t), y + R * math.sin(t)), (x - R * math.cos(t), y - R * math.sin(t))], BROWN, width)
    C.circle(c, R, outline=BROWN, width=width)

def japan_point(c, R, sun_deg, lat=38.0):
    """境目の線の上の、北半球の点"""
    up = R * math.sin(math.radians(lat))
    return (c[0] + up * math.tan(math.radians(sun_deg)), c[1] - up)

def light(C, c, R, sun_deg, offsets, length, width=8):
    a = math.radians(sun_deg)
    u, n = (math.cos(a), math.sin(a)), (-math.sin(a), math.cos(a))
    for off in offsets:
        r = math.sqrt((R + 14) ** 2 - off ** 2)
        e = (c[0] + u[0] * r + n[0] * off, c[1] + u[1] * r + n[1] * off)
        s = (e[0] + u[0] * length, e[1] + u[1] * length)
        C.arrow(s, e, SHADE, width, width * 3)

# ---------------- 図2: 冬の地球と朝の境目 ----------------
def fig2():
    C = Canvas()
    C.text((600, 54), 'お正月の朝の境目は、ななめ', 54)
    C.text((600, 114), '北が上、右が東。境目の右下が朝、左上が夜', 32, bold=False)
    c, R = (330, 470), 240
    # 地軸(画面の縦)
    C.line([(c[0], c[1] - R - 48), (c[0], c[1] + R + 48)], BROWN, 6)
    globe(C, c, R, TILT)
    C.dash((c[0], c[1] - R), (c[0], c[1] + R), CREAM, 3)
    C.text((c[0] - 16, c[1] - R - 30), '北極は夜', 32, anchor='rm')
    C.text((c[0] + 16, c[1] - R - 30), '地軸', 30, anchor='lm')
    C.text((c[0] - 16, c[1] + R + 30), '南極は昼', 32, anchor='rm')
    C.text((c[0] - 135, c[1] - 50), '夜', 56, CREAM)
    C.text((c[0] + 125, c[1] + 25), '昼', 56)
    # 回る向き(西→東。手前の面では左から右)
    C.arrow((c[0] - 150, c[1] + 110), (c[0] + 90, c[1] + 110), CREAM, 10, 30, edge=BROWN)
    C.rrect((c[0] - 165, c[1] + 130, c[0] - 5, c[1] + 172), 10, width=3)
    C.text((c[0] - 85, c[1] + 151), '回る向き', 28)
    # 太陽の光(右下から)
    light(C, c, R, TILT, (10, 100, 180), 100)
    C.text((640, 735), '太陽の光', 34)
    # 拡大する場所
    j = japan_point(c, R, TILT)
    C.circle(j, 12, fill=CREAM, outline=BROWN, width=5)
    C.line([(j[0] - 3, j[1] + 11), (j[0] - 10, j[1] + 40)], BROWN, 4)
    C.rrect((j[0] - 49, j[1] + 40, j[0] + 29, j[1] + 84), 10, width=3)
    C.text((j[0] - 10, j[1] + 62), '日本', 30)
    box = (720, 160, 1160, 710)
    q = 30
    C.rrect((j[0] - q, j[1] - q, j[0] + q, j[1] + q), 6, fill=None, width=3)
    C.dash((j[0] + q, j[1] - q), (box[0], box[1] + 10), BROWN, 2, 8, 8)
    C.dash((j[0] + q, j[1] + q), (box[0], box[3] - 10), BROWN, 2, 8, 8)
    zoom(C, box)
    C.text((600, 810), '地軸の北極側が、太陽と反対のほうへかたむいています', 32, bold=False)
    C.text((600, 860), '南にある犬吠埼に、先に朝が来ます', 38)
    C.save('hatsuhinode-02.png')

ZO, ZK = (855, 640), 55   # 拡大図の犬吠埼の画面位置と、緯度1度の長さ(ピクセル)

def zoom(C, box):
    x0, y0, x1, y1 = box
    a, b = project(NOSAPPU, ZO, ZK), project(INUBOU, ZO, ZK)
    lats = [INUBOU[0] + (ZO[1] - y) / ZK for y in range(y0 - 20, y1 + 21, 5)]
    line = [project((f, morning_line_lon(f)), ZO, ZK) for f in lats]
    # 切り抜き用の別レイヤー
    L = Canvas(C.w, C.h)
    L.poly([(x0 - 50, y0 - 20)] + line + [(x0 - 50, y1 + 20)], fill=TEAL)
    L.poly(line + [(x1 + 50, y1 + 20), (x1 + 50, y0 - 20)], fill=TERRA)
    L.line(line, CREAM, 9); L.line(line, BROWN, 5)
    m = Image.new('L', C.im.size, 0)
    ImageDraw.Draw(m).rounded_rectangle([v * S for v in box], radius=26 * S, fill=255)
    C.im.paste(L.im, (0, 0), m)
    C.rrect(box, 26, fill=None, width=6)
    C.circle(a, 9, fill=CREAM, outline=BROWN, width=4)
    C.circle(b, 9, fill=CREAM, outline=BROWN, width=4)
    C.text((a[0] - 22, a[1] - 4), '納沙布岬', 36, CREAM, 'rm')
    C.text((a[0] - 22, a[1] + 40), 'まだ日の出前', 32, CREAM, 'rm')
    C.text((b[0] + 28, b[1] - 22), '犬吠埼', 36, BROWN, 'lm')
    C.text((b[0] + 28, b[1] + 22), 'いま日の出', 32, BROWN, 'lm')
    C.text((x0 + 22, y0 + 190), '朝の境目', 30, CREAM, 'lm')
    # 「朝の境目」から線への引き出し線
    ly = y0 + 190
    lx = project((INUBOU[0] + (ZO[1] - ly) / ZK, morning_line_lon(INUBOU[0] + (ZO[1] - ly) / ZK)), ZO, ZK)[0]
    C.line([(x0 + 152, ly), (lx - 6, ly)], CREAM, 3)
    C.rrect((x0 + 18, y0 + 18, x0 + 128, y0 + 62), 10, width=3)
    C.text((x0 + 73, y0 + 40), '拡大図', 28)

# ---------------- 図3: 季節の3つの比較 ----------------
def fig3():
    C = Canvas()
    C.text((600, 52), '朝の境目のかたむきは、季節で変わる', 50)
    C.text((600, 108), '北が上、右が東。右側が昼、左側が夜', 30, bold=False)
    panels = [('冬至のころ', 'お正月はこのすぐあと', TILT, '北極は夜', '南東ほど早い', 30),
              ('春分・秋分のころ', '', 0.0, '', '東ほど早い', 0),
              ('夏至のころ', '', -TILT, '北極は昼', '北東ほど早い', -30)]
    R = 125
    for i, (head, sub, sun, pole, early, arr) in enumerate(panels):
        px = 210 + 390 * i
        C.rrect((px - 188, 140, px + 188, 870), 24, width=3)
        C.text((px, 184), head, 40)
        if sub: C.text((px, 228), sub, 26, bold=False)
        c = (px - 28, 445)
        C.line([(c[0], c[1] - R - 30), (c[0], c[1] + R + 30)], BROWN, 5)
        globe(C, c, R, sun, 4)
        if sun: C.dash((c[0], c[1] - R), (c[0], c[1] + R), CREAM, 2)
        if pole: C.text((c[0], c[1] - R - 44), pole, 30)
        C.text((c[0] - 72, c[1] + 2), '夜', 38, CREAM)
        C.text((c[0] + 66, c[1] + 2), '昼', 38)
        j = japan_point(c, R, sun)
        C.circle(j, 9, fill=CREAM, outline=BROWN, width=4)
        C.rrect((j[0] - 92, j[1] - 21, j[0] - 20, j[1] + 19), 8, width=3)
        C.text((j[0] - 56, j[1] - 1), '日本', 26)
        C.line([(j[0] - 20, j[1]), (j[0] - 9, j[1])], BROWN, 3)
        light(C, c, R, sun, (-55, 0, 55), 60, 7)
        ty = {0: 605, 1: 565, 2: 295}[i]
        C.text((px + 110, ty), '太陽の光', 28)
        # 早い方角
        C.line([(px - 160, 630), (px + 160, 630)], TEAL_L, 3)
        C.text((px, 655), '日本で早い方角', 28, bold=False)
        o = (px, 748)
        compass(o, C, 42, 24, east_dy=-40 if abs(arr) < 1 else (-18 if arr > 0 else 18))  # 矢印が「東」に重ならないようにずらす
        t = math.radians(arr)
        C.arrow(o, (o[0] + 90 * math.cos(t), o[1] + 90 * math.sin(t)), TERRA, 14, 34, edge=BROWN)
        C.circle(o, 7, fill=BROWN)
        C.text((px, 845), early, 40)
    C.save('hatsuhinode-03.png')

fig1(); fig2(); fig3()
EOF
```

### 図1: 2つの岬の、朝の競走(`hatsuhinode-01.png`)

本文該当箇所: 18行目の📎(冒頭、「もっと早い場所は、あとで紹介しますね。」の直後)。

- 北が上・右が東の方位の十字。納沙布岬は犬吠埼の右上。
- 犬吠埼に「6時46分」と「1等」の旗、納沙布岬に「6時49分」。
- 確認: 日本の形(海岸線)を描いていないこと。「1等」が犬吠埼の側にあること。ふりがな「のさっぷみさき」「いぬぼうさき」が本文10行目と同じこと。

### 図2: お正月の朝の境目は、ななめ(`hatsuhinode-02.png`)

本文該当箇所: 56行目の📎(「お正月の境目は、ななめになる」節の末尾)。

- 左: 地球。境目は `/`(縦から約23度)、光は右下から、北極は夜、南極は昼、日本は境目の線の上。
- 右: 日本のあたりの拡大図。境目(縦から約30度)が犬吠埼を通り、納沙布岬は線の左上(日の出前の側)に離れて入る。
- 確認: `\` になっていないこと。「回る向き」の矢印が右向き(夜から昼へ)であること。

### 図3: 朝の境目のかたむきは、季節で変わる(`hatsuhinode-03.png`)

本文該当箇所: 100行目の📎(「季節が変わると、早い方角も変わる」節の末尾)。

| 季節 | 光の向き | 境目 | 北極 | 早い方角 |
|---|---|---|---|---|
| 冬至のころ | 右下から | `/` | 夜 | 南東ほど早い |
| 春分・秋分のころ | 右真横から | 縦 | (境目の上) | 東ほど早い |
| 夏至のころ | 右上から | `\` | 昼 | 北東ほど早い |

- 確認: 3つの並び順が左から冬至・春分秋分・夏至であること。早い方角の矢印が右下・右・右上であること。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラストは **1200×900px**。
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/hatsuhinode.png').size)"
  /usr/bin/python3 -c "from PIL import Image;[print(n,Image.open('illustrations/hatsuhinode-%s.png'%n).size) for n in ('01','02','03')]"
  ```
  Gemini のカバーが1280×670でない場合は、比を切り落としで合わせてから拡大・縮小する(引き伸ばさない。手順は `docs/gemini-image-prompts-shimobashira.md` のチェックリスト)。切り落としが1割を超える場合は再生成する。
- [ ] 色チェック: パレット外の緑・青・赤・ピンク・黄が1%を超えないか。
  ```bash
  for f in covers/hatsuhinode.png illustrations/hatsuhinode-0[123].png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
  試作の3枚と PIL のカバーは、すべて0.00%。
- [ ] **向きの確認(最重要)**: 下の `check_figs.py` が「総合: PASS」か。引数は3枚があるディレクトリ。
  天文の計算(時刻と境目の向き)と、画像の画素(地球の昼の向き、北極・南極の昼夜、拡大図の岬と線の位置、すきま、角度)の両方を確かめる。
  境目を逆向き(`TILT = -23.0`)にした図では FAIL になることも確認した。文字の内容は読めないので、目視で確かめる。

```bash
/usr/bin/python3 - illustrations <<'EOF'
# 図の向きと本文の一致を確かめる。
# 使い方: /usr/bin/python3 check_figs.py <3枚の図があるディレクトリ>
import sys, os, math, datetime as dt
from PIL import Image
NOSAPPU, INUBOU = (43.385, 145.817), (35.708, 140.869)   # 北緯・東経(make_figs.py と同じ値)
JST = dt.timezone(dt.timedelta(hours=9))
NG = []
def judge(name, ok, info):
    print('%s %s: %s' % ('OK' if ok else 'NG', name, info))
    if not ok: NG.append(name)

# ---- 1. 天文の計算(図を使わない。太陽の位置の近似式)----
def sun(t):
    n = (t - dt.datetime(2000, 1, 1, 12, tzinfo=dt.timezone.utc)).total_seconds() / 86400
    L, g = 280.460 + 0.9856474 * n, math.radians(357.528 + 0.9856003 * n)
    lam = math.radians(L + 1.915 * math.sin(g) + 0.020 * math.sin(2 * g)); e = math.radians(23.439 - 4e-7 * n)
    ra = math.degrees(math.atan2(math.cos(e) * math.sin(lam), math.cos(lam)))
    return math.asin(math.sin(e) * math.sin(lam)), ra, 280.46061837 + 360.98564736629 * n
def alt_az(t, p):
    d, ra, gmst = sun(t); f, H = math.radians(p[0]), math.radians(gmst + p[1] - ra)
    alt = math.asin(math.sin(f) * math.sin(d) + math.cos(f) * math.cos(d) * math.cos(H))
    az = math.degrees(math.atan2(-math.sin(H) * math.cos(d), math.cos(f) * math.sin(d) - math.sin(f) * math.cos(d) * math.cos(H))) % 360
    return math.degrees(alt), az, math.degrees(d)
def sunrise(date, p):
    lo = dt.datetime(*date, 0, 0, tzinfo=JST); hi = lo + dt.timedelta(hours=11)
    for _ in range(30):
        mid = lo + (hi - lo) / 2
        lo, hi = (mid, hi) if alt_az(mid, p)[0] < -0.833 else (lo, mid)
    return lo
for label, date, want in (('2027年1月1日', (2027, 1, 1), 'inu'), ('2027年3月21日', (2027, 3, 21), 'nosappu'), ('2027年6月22日', (2027, 6, 22), 'nosappu')):
    a, b = sunrise(date, INUBOU), sunrise(date, NOSAPPU)
    first = 'inu' if a < b else 'nosappu'
    tilt = alt_az(a, INUBOU)[1] - 90   # 境目の線が縦からかたむく角度(正なら「/」、負なら「\」)
    judge(label, first == want, '犬吠埼 %s / 納沙布岬 %s / 太陽の赤緯 %.1f度 / 犬吠埼での境目のかたむき %+.1f度'
          % (a.strftime('%H:%M:%S'), b.strftime('%H:%M:%S'), alt_az(a, INUBOU)[2], tilt))
    if date == (2027, 1, 1):
        mins = lambda t: t.hour * 60 + t.minute + t.second / 60
        judge('本文の時刻との差が1分以内', abs(mins(a) - (6 * 60 + 46)) <= 1 and abs(mins(b) - (6 * 60 + 49)) <= 1, '6:46 と 6:49 に対して')
        judge('1月の境目は「/」', 20 <= tilt <= 35, '%+.1f度' % tilt)

# ---- 2. 画像の画素から向きを測る ----
D = sys.argv[1]
def load(n):
    im = Image.open(os.path.join(D, 'hatsuhinode-%s.png' % n)).convert('RGB')
    judge('図%s のサイズ' % n, im.size == (1200, 900), str(im.size))
    return im.load()
def near(c, ref): return sum((a - b) ** 2 for a, b in zip(c, ref)) < 30 ** 2
night = lambda c: near(c, (0x3a, 0x69, 0x60)); day = lambda c: near(c, (0xe0, 0x84, 0x54))
def globe(px, name, cx, cy, R, want):
    # 地球の下半分で、半径 0.93R の円に沿って画素を読み、昼から夜へ変わる角度を探す(上半分は札があるので使わない)
    q = []
    for i in range(20 * 4, 160 * 4 + 1):
        t = math.radians(i / 4)
        c = px[round(cx + 0.93 * R * math.cos(t)), round(cy + 0.93 * R * math.sin(t))]
        if night(c) or day(c): q.append((i / 4, day(c)))
    last_day = max(t for t, d in q if d); first_night = min(t for t, d in q if not d)
    judge(name + ' 昼と夜が1回だけ切りかわる', last_day < first_night, '昼は%.1f度まで、夜は%.1f度から' % (last_day, first_night))
    ang = (last_day + first_night) / 2 - 90   # 昼の向き(右=0、下が正)
    judge(name + ' 昼の向き', abs(ang - want) <= 3, '測定 %+.1f度 / 指定 %+d度(右下が正)。境目は「%s」' % (ang, want, '/' if ang > 5 else '\\' if ang < -5 else '|'))
    y = cy - int(0.93 * R)
    if want > 0: judge(name + ' 北極は夜・南極は昼', night(px[cx + 14, y]) and day(px[cx - 14, 2 * cy - y]), '')
    elif want < 0: judge(name + ' 北極は昼・南極は夜', day(px[cx + 14, y]) and night(px[cx - 14, 2 * cy - y]), '')
    else: judge(name + ' 境目は北極を通る縦の線', night(px[cx - 14, y]) and day(px[cx + 14, y]), '')

px = load('01')
k = math.cos(math.radians((NOSAPPU[0] + INUBOU[0]) / 2))
def pos(p, o, sc): return (round(o[0] + (p[1] - INUBOU[1]) * k * sc), round(o[1] - (p[0] - INUBOU[0]) * sc))
a, b = pos(NOSAPPU, (470, 700), 52), pos(INUBOU, (470, 700), 52)
judge('図1 納沙布岬は犬吠埼の右上', a[0] > b[0] and a[1] < b[1] and near(px[a], (0x48, 0x36, 0x28)) and near(px[b], (0x48, 0x36, 0x28)), '納沙布岬%s 犬吠埼%s' % (a, b))

px = load('02')
globe(px, '図2の地球', 330, 470, 240, 23)
a, b = pos(NOSAPPU, (855, 640), 55), pos(INUBOU, (855, 640), 55)
def ring(c, r=15):
    q = [px[round(c[0] + r * math.cos(math.radians(t))), round(c[1] + r * math.sin(math.radians(t)))] for t in range(0, 360, 5)]
    return sum(map(night, q)), sum(map(day, q))
n, d = ring(a); judge('図2の拡大図 納沙布岬は夜の側', d == 0 and n >= 60, '点のまわりの 夜%d 昼%d' % (n, d))
n, d = ring(b); judge('図2の拡大図 犬吠埼は境目の線の上', n >= 20 and d >= 20, '点のまわりの 夜%d 昼%d' % (n, d))
def edge(y): return next(x for x in range(740, 1155) if day(px[x, y]))
gap = edge(a[1]) - a[0] - 9
judge('図2の拡大図 納沙布岬の点と境目のすきま', gap >= 12, '%dピクセル(点は線の左)' % gap)
t = math.degrees(math.atan2(edge(300) - edge(560), 260))
judge('図2の拡大図 境目は「/」で縦から約30度', 26 <= t <= 34, '測定 %+.1f度' % t)

px = load('03')
for i, (name, want) in enumerate((('冬至', 23), ('春分・秋分', 0), ('夏至', -23))):
    globe(px, '図3 ' + name, 182 + 390 * i, 445, 125, want)

print('総合:', 'FAIL ' + str(NG) if NG else 'PASS')
EOF
```

  試作の出力:
```
OK 2027年1月1日: 犬吠埼 06:46:13 / 納沙布岬 06:49:18 / 太陽の赤緯 -23.0度 / 犬吠埼での境目のかたむき +28.1度
OK 本文の時刻との差が1分以内: 6:46 と 6:49 に対して
OK 1月の境目は「/」: +28.1度
OK 2027年3月21日: 犬吠埼 05:39:50 / 納沙布岬 05:19:35 / 太陽の赤緯 0.0度 / 犬吠埼での境目のかたむき -0.6度
OK 2027年6月22日: 犬吠埼 04:21:01 / 納沙布岬 03:36:19 / 太陽の赤緯 23.4度 / 犬吠埼での境目のかたむき -30.0度
OK 図01 のサイズ: (1200, 900)
OK 図1 納沙布岬は犬吠埼の右上: 納沙布岬(668, 301) 犬吠埼(470, 700)
OK 図02 のサイズ: (1200, 900)
OK 図2の地球 昼と夜が1回だけ切りかわる: 昼は111.8度まで、夜は114.5度から
OK 図2の地球 昼の向き: 測定 +23.1度 / 指定 +23度(右下が正)。境目は「/」
OK 図2の地球 北極は夜・南極は昼: 
OK 図2の拡大図 納沙布岬は夜の側: 点のまわりの 夜72 昼0
OK 図2の拡大図 犬吠埼は境目の線の上: 点のまわりの 夜27 昼29
OK 図2の拡大図 納沙布岬の点と境目のすきま: 28ピクセル(点は線の左)
OK 図2の拡大図 境目は「/」で縦から約30度: 測定 +29.6度
OK 図03 のサイズ: (1200, 900)
OK 図3 冬至 昼と夜が1回だけ切りかわる: 昼は111.0度まで、夜は115.2度から
OK 図3 冬至 昼の向き: 測定 +23.1度 / 指定 +23度(右下が正)。境目は「/」
OK 図3 冬至 北極は夜・南極は昼: 
OK 図3 春分・秋分 昼と夜が1回だけ切りかわる: 昼は87.8度まで、夜は92.2度から
OK 図3 春分・秋分 昼の向き: 測定 +0.0度 / 指定 +0度(右下が正)。境目は「|」
OK 図3 春分・秋分 境目は北極を通る縦の線: 
OK 図3 夏至 昼と夜が1回だけ切りかわる: 昼は65.0度まで、夜は69.2度から
OK 図3 夏至 昼の向き: 測定 -22.9度 / 指定 -23度(右下が正)。境目は「\」
OK 図3 夏至 北極は昼・南極は夜: 
総合: PASS
```
- [ ] 目視: 文字が重なったり切れたりしていないか。幅390ピクセルに縮めて、時刻・「日本」・早い方角が読めるか(ふりがなと図1の下の注記は小さくなる)。
- [ ] 数字が、本文と📎マーカーにあるものだけか。緯度・経度・角度の数字が画像に無いか。
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか。
- [ ] 人物・顔・太陽を直接見る絵・日本地図の形が無いか。

保存先: `covers/hatsuhinode.png` / `illustrations/hatsuhinode-01.png` / `-02.png` / `-03.png`。
本文の📎マーカーのファイル名と一致している(マーカーを画像の記法に差し替えるのは `note-formatter` の担当)。
