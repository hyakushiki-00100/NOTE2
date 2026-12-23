# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-23)の `articles/stroop-koka.md` の行番号。整形後は `articles/stroop-koka.paste-guide.md`(`note-formatter` が作成予定)を正とする。

**案件**: note ブランド「せんせいのふしぎノート」記事「ストループ効果」(`articles/stroop-koka.md`)用イラスト一式
**確定タイトル**: 「ちゃいろで書かれた「みどり」、色をすぐに言える? 読みなれた字が口をじゃまする「ストループ効果」」(48字、空白を除くと47字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプトと、PIL の作図スクリプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(霜柱・ポインセチア・ハチの巣 等)と同様、**文字入り版のみ**を用意する。
ただし**カードA・カードB(`-01`・`-02`)は、PIL で作図する案を主にする**(下記「対策1」)。Gemini 用のプロンプトは副案として載せる。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下の指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・行数・人数など)はすべて英単語で書き**、
  アラビア数字は**イラスト3のラベル「口は1つ」の「1」**と色コードの中にしか出てこないようにしている。
  **カバー・カードA・カードBには数字を1つも描かない。**ラテン文字は、カードの見出し「カードA」「カードB」の「A」「B」だけ許可している。
- **この記事は「字の意味と字の色がそろっているか、ばらばらか」が主役で、字の色が1文字でもずれると、試すカードとして成り立たない。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。
  1. **Gemini は字の色を指定どおりに塗り分けられないことが多い(カードA・B)。**9語を3色で、行ごとに決まった順に塗り分ける指定は崩れやすく、
     影・ふち取り・別の色のにじみも入りやすい。そこで**カード2枚は PIL で作図する案を主**にした(座標・色・字体を正確に決められ、2枚を同じ大きさ・同じ字体・同じならびにそろえられる)。
     作図スクリプトは scratchpad で実際に動かし、1200×900 の画像が2枚出ること、字の色の検証スクリプトで9語×2枚が指定どおり(PASS)になることを確認済み。
  2. **生成AIは、色の名前の字を、その意味の色で塗りたがる(カバー・イラスト3)。**カバーとイラスト3のカードは「ちゃいろで書いた『みどり』」=**みどりの字をダークブラウンで書く**のが要点だが、
     生成AIは「みどり」を緑で描きやすい。共通スタイルで「色の名前の字は、その意味の色で自動的に塗らない。指定が無ければダークブラウン」と固定し、各プロンプトでも「緑ではない」と重ねて書いた。
     崩れた場合の PIL での直し方(緑の字だけをダークブラウンに置き換えるスクリプト。動作確認済み)も載せた。
  3. **例外色のみどりを、カードの字以外に広げない。**共通スタイルで「例外色のみどりは、カードの色の名前の字のうち、プロンプトが緑と指定した語だけ」と固定した。
     カバーとイラスト3には例外色のみどりは1画素も要らない(カバー・イラスト3のカードの字はダークブラウン)。色チェックのコマンドで「例外色のみどり」の画素を数える。
  4. **頭の横顔を、実在の人物に見える顔にしない(イラスト3)。**頭は顔のパーツ(目・まゆ・耳・髪・鼻の穴・くちびる)を描かない、平らな**シルエット**にする。
     📎マーカーで必要な「口(1つだけ)」は、横顔のふちに描く小さな楕円1つにした(下記「📎マーカーから変えた点」)。脳・頭蓋骨・神経などの医学的な絵も禁止した。
  5. **2人の係と、ふきだしの中身を取り違えない(イラスト3)。**左(顔に近い側)=テラコッタの服=「字を読む係」=「みどり!」、右(顔から遠い側)=ディープティールの服=「色を言う係」=「ちゃいろ…」。
     取り違えると本文54行目と正反対なので、確認ポイントの最重要にしている。
  6. **本文のたとえを絵に持ち込まない。**本文72行目の自転車、92行目の心のスポットライト、96〜98行目の「道の太さ」、22行目のストップウォッチ、68行目の教科書・看板・お菓子のふくろ、
     152行目のレモン、156行目の数字の「3」「5」、162行目の外国の文字は、📎マーカーの範囲外なので描かない(共通スタイルで禁止)。
- **📎マーカーから変えた点・決めた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **カードA・B(`-01`・`-02`)**:
    - 例外色のみどりは **`#1D7005`**(下記「カードの字の色の決定」)。オレンジ=テラコッタ `#E08454`、ちゃいろ=ダークブラウン `#483628` は📎マーカーのまま変えない。
    - 字体は IPAPゴシック(`/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf`)。この環境の日本語フォントは IPAゴシック・IPAPゴシックの Regular だけで太字が無い(`fc-list :lang=ja` で確認)ため、
      **字と同じ色の stroke(3ピクセル)で太らせて**太字の代わりにした。字と同じ色なので、📎マーカーが禁止している「ふち取り」(別の色のふち)にはならない。
    - カードの枠線は描かない(マーカーに指定が無く、「字のまわりに他の色を置かない」に合わせた。カードの範囲はクリームの背景で示す)。
    - 見出し「カードA」「カードB」は46ピクセル、9語は92ピクセル(1200×900のとき)。
  - **イラスト3(`-03`)**:
    - **頭は左向き**にした。マーカーは「頭の外の左上にカード」「頭の前の口」なので、頭が右向きだとカードが後頭部の側になり、「字を見る」場面にならないため。左向きなら、カードは顔の前の上にある。
    - **口は、横顔のふちの小さな楕円1つだけ**にした。依頼の「顔のパーツを描かないシルエット」と、マーカーの「頭の前の口〈1つだけ〉」を両立させるため。目・まゆ・耳・髪・鼻の穴・くちびるは描かない。
    - **それぞれのふきだしのしっぽは自分の係に向け、ふきだしから口へ細い矢印を1本ずつ引いて、2本の矢印が1つの口で合わさる**形にした。マーカーの「2つのふきだしが、口に向かって重なり」を、
      「だれが言っているか」が分かるまま見せるため。2つのふきだしは、ふちが少し重なる(右のふきだしが左のふきだしの少し後ろ。字は隠さない)。
    - 「早口」は、左の係が前かがみになり、背中の後ろに短いスピード線3本。「少しおくれて」は、右の係が顔から遠い側に立ち、ふきだしが左のふきだしの後ろにあり、口までの矢印が長いことで示す。
    - 2人の係の名前「字を読む係」「色を言う係」を、それぞれの足もとの小さな札に書いた(マーカーで名前が決まっており、本文50行目の言葉どおり)。
    - カードから頭の前(鼻のでっぱりの少し上)へ、**細い点線の矢印を1本**足した(本文48行目「字を見ると、頭の中では2つの仕事が同時に動きだします」の「見る」を示すため)。
    - 頭のシルエットは淡ティール、係の頭はクリーム(パレットに肌色が無いため。実在の人に見えないようにする意味もある)。
  - **カバー**: 右のパネルに、**「みどり」をダークブラウンで書いたカードを1枚**、独立した部品として置く(依頼どおり)。カードの字はタイトルと同じダークブラウンで、例外色は使わない。
- **本文の※注記との食い違いの可能性(`writer`/`note-qa` へ)**: 本文189行目の※「カードの色(オレンジ・みどり・ちゃいろ)は、このノートのイラストで使っている色に合わせて、書き手が選んだものです」は、
  みどりがブランドのパレットではなく**この記事だけの例外色**になったため、「イラストで使っている色に合わせて」と少し食い違う。本文はイラスト担当の範囲外なので書き換えていない。直すかどうかは `writer`/`note-qa` が判断する。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは6行の改行位置を具体的に指定し、上端の余白と、右側のパネル(カード)との非重複を明記している。

---

## カードの字の色の決定(例外色のみどり=`#1D7005`)

CLAUDE.md「配色」の例外(2026-12-23 オーナー許可。ストループ効果のカードの「色の名前の字」だけ、パレット外のはっきりした色を使ってよい)にもとづき、みどりの色コードを次のとおり決めた。

**決定**:
| カードの字 | 色コード | 出どころ |
|---|---|---|
| オレンジ | `#E08454`(テラコッタオレンジ) | パレット。📎マーカーのまま |
| みどり | **`#1D7005`**(はっきりした葉の緑) | **この記事のカードの字だけの例外色**。下の計算で決定 |
| ちゃいろ | `#483628`(ダークブラウン) | パレット。📎マーカーのまま |

**計算のしかた**: 色覚シミュレーションは Machado, Oliveira & Fernandes(2009)の行列(強さ1.0=2色覚。いちばん見分けにくい場合)を、線形 RGB にかけて計算した。
見分けやすさは、シミュレーション後の色を CIELAB に直して CIEDE2000 の色差(ΔE00)と明るさの差(ΔL*)で測った。背景とのコントラスト比は WCAG の式。
計算スクリプトは下記「生成後のチェックリスト」の `cvd_check.py`(scratchpad で実行して確認済み)。
シミュレーションは近似であり、実際の見え方は人によってちがう(本文26〜28行目のとおり、見分けにくいときは無理に試さなくてよい、と本文が案内している)。

**結果(オレンジ `#E08454`・みどり `#1D7005`・ちゃいろ `#483628`、背景クリーム `#FBF3E4`)**:
| 見え方 | オレンジ L* | みどり L* | ちゃいろ L* | オレンジ-みどり ΔE00(ΔL*) | オレンジ-ちゃいろ ΔE00(ΔL*) | みどり-ちゃいろ ΔE00(ΔL*) |
|---|---|---|---|---|---|---|
| 通常 | 64.2 | 41.0 | 24.2 | 52.7(23.2) | 40.7(39.9) | 32.8(16.8) |
| 1型(P) | 59.4 | 42.6 | 23.2 | **17.4**(16.8) | 34.7(36.3) | 22.6(19.4) |
| 2型(D) | 67.0 | 39.8 | 24.9 | 26.3(27.1) | 42.7(42.1) | **17.4**(15.0) |
| 3型(T) | 63.9 | 40.6 | 24.1 | 59.2(23.3) | 40.6(39.8) | 40.8(16.5) |

- いちばん見分けにくい組は、1型のオレンジ-みどりと、2型のみどり-ちゃいろで、どちらも ΔE00=17.4。3色は**明るさの3段(明るいオレンジ・中くらいのみどり・暗いちゃいろ)**で並び、
  どの見え方でも隣り合う色の明るさの差は ΔL* 15 以上ある。シミュレーション画像(`cvd_check.py --preview`)でも、1型・2型で3色が「明るい・中くらい・暗い」の3段に分かれて見えることを目視で確認した。
- 背景とのコントラスト比: みどり 5.65、ちゃいろ 10.38、オレンジ 2.51。
- **みどりの選び方**: 明るさ L* 36〜55・色相 125〜160°で、sRGB に入るいちばん鮮やかな緑を総当たりし、「4つの見え方すべてで、3つの組のうちいちばん小さい ΔE00」が最大になる色を探した。
  最大は `#3C6D04`(色相126°、17.9)だったが、黄緑〜オリーブ寄りで「みどり」と呼びにくいため、ほぼ同じ値(17.4)で、より緑らしい色相134°の `#1D7005` にした。
  明るい緑はオレンジと見分けにくくなる(1型でオレンジと同じくらいの明るさになるため): `#2E8B3E` は最小 ΔE00=6.2、`#009E73` は 7.6 で、採用しなかった。
- **オレンジとちゃいろを変えなかった理由**:
  - オレンジは背景とのコントラスト比が 2.51 で、大きな文字の目安 3.0 に届かない。しかし、暗くすると「みどり」との明るさの差が縮み、見分けにくさが増す。
    オレンジを暗くしたときに、それに合わせて選び直したみどりでの最小 ΔE00 は、`#E08454`(比2.51)→17.4、`#D97E4F`(比2.70)→16.3、`#D3794A`(比2.88)→15.4、`#CD7445`(比3.08)→14.6 だった。
    カードの字は92ピクセルの太字で十分に読めること、このカードでは「色を見分けて言える」ことが主役であることから、**見分けやすさを優先して `#E08454` のままにした**。
  - ちゃいろ `#483628` はいちばん暗い段で、これ以上暗くすると黒に見え、明るくするとみどりとの差が縮む。カバーとイラスト3の「ちゃいろで書いた『みどり』」もダークブラウンなので、そろえておく利点もある。
  - **残る懸念**: `#483628` はかなり暗い茶色(こげ茶)で、子どもによっては「くろ」と言うかもしれない。`note-qa` やオーナーが気になる場合は、ちゃいろを明るくする代わりに、みどりとの差を測り直す必要がある(`cvd_check.py` で再計算できる)。

---

**安全・内容面の制約(全画像共通)**:
- **実在の人物に見える絵にしない。**頭の横顔(イラスト3だけ)は、顔のパーツを描かない平らなシルエット。写真風・リアルな顔は描かない。手・体の絵もイラスト3の係だけ。
- **係のキャラクターは怖くしない**(怒る・泣く・ずるい顔・怪物・歯・つめ・角を描かない)。係はイラスト3だけ。
- **怖い・医学的な表現にしない。**脳・神経・頭蓋骨・血・レントゲン・電気の火花・注意の看板は描かない。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数字は、イラスト3の「口は1つ」の「1」だけ。
  「1935年」「1886年」「1990年」「1991年」「1964年」「2019年」「2.3秒」「47秒」「1.7倍」「100個」「8日間」「50年」「400」「7歳」「86歳」「1,945人」、数字の「3」「5」、
  人名・機関名(ストループ・ジョン・リドリー・ストループ・キャッテル・マクラウド・コーエン・クライン・松本亜紀・アメリカ心理学会)、
  「干渉」「自動的」「注意」「ストループ効果」(カバーのタイトルの中は除く)「逆ストループ」「レモン」「自転車」「スポットライト」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、カバーのパネル=淡ティール、カード=クリーム+ダークブラウンの線(カバー・イラスト3)、頭のシルエット=淡ティール、
  係の服=テラコッタ(字を読む係)・ディープティール(色を言う係)、係の頭=クリーム、ふきだし・札=クリーム+ダークブラウンの線、線・文字=ダークブラウン。
  **例外色のみどり `#1D7005` は、カードA・Bの「色の名前の字」のうち、みどりと指定した語だけ**(CLAUDE.md「配色」の例外。2026-12-23 オーナー許可)。
  見出し・枠・ふきだし・イラスト3・カバーには使わない。**ポインセチアの例外色(マスタードイエロー `#E0B84C`)はこの記事では使わない。**
  赤・ピンク・黄色・金色・紫・青・水色・黒・灰色・白・ほかの緑・グラデーション・影・光のぼかしなど新しい色は使わない。
- 脳・道・自転車・スポットライト・ストップウォッチ・時計・教科書・看板・お菓子のふくろ・レモン・数字のカード・外国の文字・旗・地図・ロゴなど、指定していないものは描かない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png` をそのまま流用。作り直さない |
| 記事カバー(`covers/stroop-koka.png`、1280×670) | ✅ 生成済み(2026-12-23)。画像編集なし(JPEG を PNG に変換、生成画像が1280×670)。タイトルは6行版で確定タイトルと一字一句一致(「?」は全角に見える)。右のパネルは淡ティールの枠の中に、クリームのカードとダークブラウンの「みどり」。パレット外の色は0.28% |
| 解説イラスト1(`illustrations/stroop-koka-01.png`、カードA〈字の意味と色がそろっているカード〉) | ✅ 作成済み(2026-12-23)。文書の PIL 作図スクリプトで作成し、オーケストレーターが illustrations/ に配置。字の色の検証スクリプトで合格(illustrator 実行)、オーケストレーターが目視でマーカーの配色どおりか確認。1200×900。Gemini での生成は不要 |
| 解説イラスト2(`illustrations/stroop-koka-02.png`、カードB〈字の意味と色がちがうカード〉) | ✅ 作成済み(2026-12-23)。文書の PIL 作図スクリプトで作成し、オーケストレーターが illustrations/ に配置。字の色の検証スクリプトで合格(illustrator 実行)、オーケストレーターが目視でマーカーの配色どおりか確認。1200×900。Gemini での生成は不要 |
| 解説イラスト3(`illustrations/stroop-koka-03.png`、頭の中の2人の係) | ✅ 生成済み(2026-12-23)。画像編集なし。1152×864を1200×900に拡大。左向きの横顔(顔のパーツなし、口は横顔のふちの楕円1つ)、中に「字を読む係」(テラコッタの服、走る姿と速さの線)と「色を言う係」(ディープティールの服)、ふきだし「みどり!」「ちゃいろ…」から矢印2本が口の近くへ、口の前に「?」と「口は1つ」、頭の外の左上にダークブラウンの「みどり」のカードと点線の矢印。数字は「口は1つ」の「1」だけ。パレット外の色は0.16% |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: a clear leaf green (#1d7005), used only for the letters of color-name words on a color test card, and only for the words that this prompt clearly says are green. Never use this green for anything else: not for outlines, frames, headings, speech bubbles, clothes, skin, plants, backgrounds or decorations. Do not introduce any other colors such as red, pink, yellow, gold, purple, blue, light blue, black, gray, white or any other shade of green, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Every piece of text is drawn in one flat color, with no drop shadow, no outline or border in another color, no glow, no pattern and no 3D effect. All text is dark brown (#483628) unless this prompt clearly gives a different color for that exact word; in particular, the Japanese color words みどり (green), オレンジ (orange) and ちゃいろ (brown) are never automatically painted in the color they name: each one gets only the color this prompt gives it, and dark brown if no color is given. Do not draw any real-looking people, photographs or realistic faces. A human head, only where this prompt asks for one, is a flat, simple, cartoon-like silhouette seen from the side, with no eyes, no eyebrows, no ears, no hair strands, no nostrils, no lips and no wrinkles; the only mark on it is the one simple mouth that this prompt asks for. Little helper characters, only where this prompt asks for them, are cute, round, friendly picture-book figures with tiny dot eyes and simple mouths; they are never scary, angry, crying, sneaky or monster-like, and have no teeth, claws, horns or weapons. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: no brains, no blood, no skulls, no X-ray or medical drawings, no electric sparks and no warning signs. Do not draw brains, nerves, wires, roads, paths, bicycles, spotlights, stopwatches, clocks, timers, textbooks, signboards, snack bags, lemons, number cards, foreign letters, flags, maps, logos, or anything else that this prompt does not ask for.
```

色の使い分け(4枚で統一): 背景=クリーム、カバーのパネル=淡ティール、カバー・イラスト3のカード=クリーム+ダークブラウンの線(字の「みどり」はダークブラウン)、
カードA・Bの字=オレンジ `#E08454`/例外色のみどり `#1D7005`/ちゃいろ `#483628`(見出しはダークブラウン、枠なし)、頭のシルエット=淡ティール+ダークブラウンの線、口=ダークブラウンの小さな楕円、
字を読む係の服=テラコッタ、色を言う係の服=ディープティール、係の頭=クリーム、ふきだし・札=クリーム+ダークブラウンの線、文字・矢印・点線・スピード線=ダークブラウン。

---

## 1. 記事カバー(`covers/stroop-koka.png`, 1280×670)

本文冒頭のフック(ちゃいろの字で「みどり」と書いてある。何色で書かれているかと聞かれたら答えは「ちゃいろ」なのに、口が一瞬止まったり「みどり」と言いそうになったりする。本文4〜12行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが6行になるため、**左側にタイトル、右側に淡ティールのパネルと、「みどり」をダークブラウンで書いたカード1枚**の左右レイアウトにする
(既存カバーと同じ左右の配置)。

**タイトルの改行案(6行。採用)**:
```
ちゃいろで書かれた
「みどり」、
色をすぐに言える?
読みなれた字が
口をじゃまする
「ストループ効果」
```
- いちばん長い行は1・3・6行目の9字。IPAPゴシックで測ると、74ピクセル(画像の高さの九分の一ほど)で9字の行が約610ピクセルになり、左側(幅の58%=約742ピクセル)に左の余白64ピクセルを足しても収まる。
  6行×行の高さ約92ピクセルで約535ピクセルなので、上下に余白をとっても670ピクセルに収まる。
- 「「みどり」、/色をすぐに言える?」で切ったのは、「色を/すぐに言える?」で切るより意味のまとまりがよいため。
- 5行にまとめる案(例: 「ちゃいろで書かれた「みどり」、」を1行にする)は、1行が15字になり、左側に収めると文字が小さくなりすぎるので採らない。

**注意**:
- **パネルのカードの「みどり」はダークブラウン(タイトルと同じ色)。緑にしない(最重要)。**これがカバーの要点(ちゃいろで書いた「みどり」)。
- カバーには例外色のみどりを使わない(緑の画素は1つも要らない)。タイトルの文字もすべてダークブラウン。
- 頭・係・ふきだし・「?」・矢印はカバーには描かない(仕組みはイラスト3で示す)。
- 人物・顔は描かない。タイトルとカードの「みどり」以外の文字・数字は入れない(カバーには数字が1つも無い)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

In the middle of the panel, draw exactly one test card as a separate object: one landscape rounded rectangle card with a flat cream (#fbf3e4) fill and a thick dark brown outline, about four fifths of the panel's width wide and about two fifths of the panel's height tall, standing straight and not tilted, centered horizontally and vertically in the panel, with no shadow. On the card, centered, write the Japanese word みどり in very large, bold, rounded letters that fill about three quarters of the card's width. The letters of みどり on this card are dark brown (#483628), exactly the same dark brown as the title; they are not green. This is the whole point of the picture: the word means green, but it is written in brown. The card has nothing else on it: no other words, no color patches, no green, no pattern and no decoration. Do not draw anything else in the panel: no people, no heads, no faces, no speech bubbles, no question marks, no arrows, no other cards and no decorations.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
ちゃいろで書かれた
「みどり」、
色をすぐに言える?
読みなれた字が
口をじゃまする
「ストループ効果」
The full title is 「ちゃいろで書かれた「みどり」、色をすぐに言える? 読みなれた字が口をじゃまする「ストループ効果」」 and every character must match it exactly, with no characters added, removed or changed. Every character of the title, including みどり in the second line, is the same flat dark brown; do not paint any part of the title green, orange or any other color. The second line and the sixth line are each wrapped in one pair of Japanese corner brackets 「」, and all four brackets must be drawn. In the first line and in the fifth line, ゃ is a small ゃ. In the sixth line, the mark after ル is the long sound bar ー, and プ has the small circle mark, not ブ. The question mark at the end of the third line may be drawn either narrow or full width. All six lines use the same font size, about one ninth of the image height, chosen so that the longest lines, the first, third and sixth lines with nine characters each, fit within the left area without touching the panel. Leave a clear empty margin above the first line equal to at least seven percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least seven percent of the image height below the last line. The title and the panel must not overlap, and the card must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: a clear leaf green (#1d7005), used only for the letters of color-name words on a color test card, and only for the words that this prompt clearly says are green. Never use this green for anything else: not for outlines, frames, headings, speech bubbles, clothes, skin, plants, backgrounds or decorations. Do not introduce any other colors such as red, pink, yellow, gold, purple, blue, light blue, black, gray, white or any other shade of green, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Every piece of text is drawn in one flat color, with no drop shadow, no outline or border in another color, no glow, no pattern and no 3D effect. All text is dark brown (#483628) unless this prompt clearly gives a different color for that exact word; in particular, the Japanese color words みどり (green), オレンジ (orange) and ちゃいろ (brown) are never automatically painted in the color they name: each one gets only the color this prompt gives it, and dark brown if no color is given. Do not draw any real-looking people, photographs or realistic faces. A human head, only where this prompt asks for one, is a flat, simple, cartoon-like silhouette seen from the side, with no eyes, no eyebrows, no ears, no hair strands, no nostrils, no lips and no wrinkles; the only mark on it is the one simple mouth that this prompt asks for. Little helper characters, only where this prompt asks for them, are cute, round, friendly picture-book figures with tiny dot eyes and simple mouths; they are never scary, angry, crying, sneaky or monster-like, and have no teeth, claws, horns or weapons. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: no brains, no blood, no skulls, no X-ray or medical drawings, no electric sparks and no warning signs. Do not draw brains, nerves, wires, roads, paths, bicycles, spotlights, stopwatches, clocks, timers, textbooks, signboards, snack bags, lemons, number cards, foreign letters, flags, maps, logos, or anything else that this prompt does not ask for. In this image, there is no green at all: no word in this image is green. The only card is the one card in the panel, and its word みどり is dark brown. There are no heads, no helper characters, no speech bubbles and no question marks other than the one in the title.

The only text allowed in the image is the Japanese title above, written in those six lines, and the one word みどり on the card in the panel. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- **カードの「みどり」の色(最重要)**: パネルのカードの「みどり」が**ダークブラウン**(タイトルと同じ色)か。緑・ティール・オレンジになっていたら不採用か PIL で直す。
  下記チェックリストの色チェックで「例外色のみどり」「緑」が0%に近いか(カバーには緑が1画素も要らない)。
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。6行(ちゃいろで書かれた/「みどり」、/色をすぐに言える?/読みなれた字が/口をじゃまする/「ストループ効果」)か。
  特に「ちゃいろ」「じゃま」の小さい「ゃ」が大きい「や」に、「ストループ」の「ー」が「一」「−」に・「プ」が「ブ」に、「書」「言」「読」「効果」の字形、「で」「ど」「じ」の濁点、
  かぎかっこ「」が2組(4つ)そろっているか、に注意。「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。数字が1つも無いか。
- **タイトルの色**: タイトルの中の「みどり」が緑に塗られていないか(全文ダークブラウン)。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。カードがパネルからはみ出していないか。
- 頭・顔・係・ふきだし・矢印・ほかのカード・色見本が描かれていないか。タイトル・カード以外の英字・数字・色コードが紛れ込んでいないか。
- **カードの「みどり」が緑のまま再生成でも直らない場合は、PIL で緑の字だけダークブラウンに置き換える**(下記チェックリストの `recolor_green.py`。カードの枠の内側の長方形を指定する。
  タイトルが緑になっている場合も、その行を囲む長方形を指定すれば同じ方法で直せる)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、左側に IPAPゴシックで6行を描く。
  文字の大きさ74ピクセル・行の間隔92ピクセル・左端 x=64 が目安。IPAPゴシックに「書」「言」「読」「効」「果」と「ー」「「」「」」のグリフがあることは、上の幅の測定で確認済み)。
  **カード自体が崩れている場合は、パネルの中を PIL で描き直す**(淡ティールの角丸の長方形の上に、クリームの角丸のカード+ダークブラウンの線、IPAPゴシックで「みどり」をダークブラウンの太字〈同じ色の stroke〉で中央に)。

---

## 2. 解説イラスト1: カードA(字の意味と色がそろっているカード)(`illustrations/stroop-koka-01.png`)

本文該当箇所: 32行目の📎(「字ではなく、色を言ってみよう」節、「はじめは、カードAです。字の意味と、字の色がそろっています。」の直後)。マーカーの文言(要約):
「カードA〈字の意味と色がそろっているカード〉。クリーム #FBF3E4 の背景に、太く大きな文字で3行×3列、計9個の字をならべる。1行目=オレンジ〈テラコッタ〉・みどり〈例外色〉・ちゃいろ〈ダークブラウン〉、
2行目=ちゃいろ・オレンジ・みどり、3行目=みどり・ちゃいろ・オレンジ(どれも字の意味と同じ色)。左上に小さく「カードA」の見出し〈ダークブラウン〉。文字に影・ふち取り・模様をつけない。
字のまわりに他の色を置かない。3色は明るさの差もはっきりつける〈色覚シミュレーションで確認〉」

本文との対応:
- 2まいのカードを見て、字を読むのではなく、字が何色で書かれているかを声に出して言う。左上から右へ、1行ずつ進む(本文20〜22行目)。
- カードで使う色は、オレンジ、みどり、ちゃいろの3つ(本文24行目)。
- 色の見え方には人によってちがいがある(本文26〜28行目)→ 3色を明るさの3段に分け、色覚シミュレーションで確認した(上記「カードの字の色の決定」)。

**重要(仕組みを歪めない)**:
- **9語の色が表のとおり(最重要)**: カードAは9語すべて「字の意味=字の色」。
- **カードBと同じ大きさ・同じ字体・同じならび(最重要)**: カードA・Bは同じスクリプトで、同じ座標・同じ字の大きさで描く(ちがうのは色と見出しの1文字だけ)。
- 影・ふち取り・模様・枠・色見本・絵を置かない。例外色のみどりは「みどり」の3語だけ。

### 主案: PIL で作図する(カードA・Bを1回で2枚とも作る)

- 出力: 1200×900 の PNG が2枚(`stroop-koka-01.png`=カードA、`stroop-koka-02.png`=カードB)。
- 試作は scratchpad `/tmp/claude-0/-home-user-NOTE2/b1f37004-1994-5508-b7d7-b7a8165086ab/scratchpad/stroop/out/` に出力して確認済み(**リポジトリの `illustrations/` にはまだ置いていない**)。
  採用が決まったら、出力先を `illustrations` にして同じスクリプトを実行する。
- 実行は `/usr/bin/python3`(この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になることがある)。
- ヒアドキュメントの中身は行頭に空白を入れずにコピーすること(字下げがあると Python がエラーになる)。最初の引数が出力先のディレクトリ。

```bash
/usr/bin/python3 - /tmp/claude-0/-home-user-NOTE2/b1f37004-1994-5508-b7d7-b7a8165086ab/scratchpad/stroop/out <<'EOF'
# ストループ効果のカードA・カードB(1200×900)を PIL で作図する。
# 使い方: /usr/bin/python3 make_cards.py <出力ディレクトリ>
#   → <出力ディレクトリ>/stroop-koka-01.png(カードA)と stroop-koka-02.png(カードB)
import sys, os
from PIL import Image, ImageDraw, ImageFont
OUT = sys.argv[1]
FONT = '/usr/share/fonts/opentype/ipafont-gothic/ipagp.ttf'   # IPAPGothic(太字が無いので、同じ色の stroke で太らせる)
W, H = 1200, 900
CREAM = '#FBF3E4'
INK = {'オレンジ': '#E08454',   # テラコッタオレンジ(パレット)
       'みどり':   '#1D7005',   # 例外色のみどり(この記事のカードの字だけ)
       'ちゃいろ': '#483628'}   # ダークブラウン(パレット)
HEAD_COLOR = '#483628'
WORDS = [['オレンジ', 'みどり', 'ちゃいろ'],
         ['ちゃいろ', 'オレンジ', 'みどり'],
         ['みどり', 'ちゃいろ', 'オレンジ']]          # 2枚とも同じならび
COLORS = {'A': [['オレンジ', 'みどり', 'ちゃいろ'],   # 字の意味と色が同じ
                ['ちゃいろ', 'オレンジ', 'みどり'],
                ['みどり', 'ちゃいろ', 'オレンジ']],
          'B': [['みどり', 'ちゃいろ', 'オレンジ'],   # 字の意味と色がばらばら
                ['オレンジ', 'みどり', 'ちゃいろ'],
                ['ちゃいろ', 'オレンジ', 'みどり']]}
# 📎マーカーとの照合(A は9個とも一致、B は1個も一致しない)
assert all(WORDS[r][c] == COLORS['A'][r][c] for r in range(3) for c in range(3))
assert all(WORDS[r][c] != COLORS['B'][r][c] for r in range(3) for c in range(3))
XS, YS = [215, 600, 985], [285, 505, 725]          # 各語の中心
WORD_SIZE, WORD_STROKE = 92, 3                      # stroke は字と同じ色(ふち取りではなく太字の代わり)
HEAD_SIZE, HEAD_STROKE = 46, 1
fw = ImageFont.truetype(FONT, WORD_SIZE)
fh = ImageFont.truetype(FONT, HEAD_SIZE)
os.makedirs(OUT, exist_ok=True)
for n, card in (('01', 'A'), ('02', 'B')):
    im = Image.new('RGB', (W, H), CREAM)
    d = ImageDraw.Draw(im)
    d.text((64, 52), 'カード' + card, font=fh, fill=HEAD_COLOR, anchor='la',
           stroke_width=HEAD_STROKE, stroke_fill=HEAD_COLOR)
    for r in range(3):
        for c in range(3):
            col = INK[COLORS[card][r][c]]
            d.text((XS[c], YS[r]), WORDS[r][c], font=fw, fill=col, anchor='mm',
                   stroke_width=WORD_STROKE, stroke_fill=col)
    p = os.path.join(OUT, 'stroop-koka-%s.png' % n)
    im.save(p)
    print(p, Image.open(p).size)
EOF
```

実行結果(scratchpad で確認済み):
```
/tmp/claude-0/-home-user-NOTE2/b1f37004-1994-5508-b7d7-b7a8165086ab/scratchpad/stroop/out/stroop-koka-01.png (1200, 900)
/tmp/claude-0/-home-user-NOTE2/b1f37004-1994-5508-b7d7-b7a8165086ab/scratchpad/stroop/out/stroop-koka-02.png (1200, 900)
```
出力のあと、下記チェックリストの `check_cards.py`(字の色の検証)を必ず実行する。

### 副案: Gemini で生成する(推奨しない)

Gemini は9語の色の塗り分けを崩しやすい。生成した場合も `check_cards.py` で検証し、1語でも NG なら主案(PIL)に切り替える。

```
A landscape image with a four to three aspect ratio and a plain flat cream (#fbf3e4) background. It is a color-naming test card for children: nine Japanese color words in three rows and three columns. It is not a poster and not a chart: there is nothing else on it.

In the upper left corner, write 「カードA」 in small bold dark brown (#483628) text, about one twentieth of the image height tall, with a clear margin from the top and left edges.

Below the heading, filling most of the image, write nine words in a grid of exactly three rows and three columns, evenly spaced, all in the same very large, bold, rounded Japanese gothic font at the same size, about one tenth of the image height tall, each word centered in its cell, with wide empty cream space between the words. Every word is written in one flat color, with no shadow, no outline, no box, no underline and no other color around it.
In the top row, from left to right: オレンジ in terracotta orange (#e08454); みどり in clear leaf green (#1d7005); ちゃいろ in dark brown (#483628).
In the middle row, from left to right: ちゃいろ in dark brown (#483628); オレンジ in terracotta orange (#e08454); みどり in clear leaf green (#1d7005).
In the bottom row, from left to right: みどり in clear leaf green (#1d7005); ちゃいろ in dark brown (#483628); オレンジ in terracotta orange (#e08454).
On this card, every word is written in the color it names.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that no word touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: a clear leaf green (#1d7005), used only for the letters of color-name words on a color test card, and only for the words that this prompt clearly says are green. Never use this green for anything else: not for outlines, frames, headings, speech bubbles, clothes, skin, plants, backgrounds or decorations. Do not introduce any other colors such as red, pink, yellow, gold, purple, blue, light blue, black, gray, white or any other shade of green, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Every piece of text is drawn in one flat color, with no drop shadow, no outline or border in another color, no glow, no pattern and no 3D effect. All text is dark brown (#483628) unless this prompt clearly gives a different color for that exact word; in particular, the Japanese color words みどり (green), オレンジ (orange) and ちゃいろ (brown) are never automatically painted in the color they name: each one gets only the color this prompt gives it, and dark brown if no color is given. Do not draw any real-looking people, photographs or realistic faces. A human head, only where this prompt asks for one, is a flat, simple, cartoon-like silhouette seen from the side, with no eyes, no eyebrows, no ears, no hair strands, no nostrils, no lips and no wrinkles; the only mark on it is the one simple mouth that this prompt asks for. Little helper characters, only where this prompt asks for them, are cute, round, friendly picture-book figures with tiny dot eyes and simple mouths; they are never scary, angry, crying, sneaky or monster-like, and have no teeth, claws, horns or weapons. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: no brains, no blood, no skulls, no X-ray or medical drawings, no electric sparks and no warning signs. Do not draw brains, nerves, wires, roads, paths, bicycles, spotlights, stopwatches, clocks, timers, textbooks, signboards, snack bags, lemons, number cards, foreign letters, flags, maps, logos, or anything else that this prompt does not ask for. In this image, the only things are the heading and the nine words: there is no frame, no border, no color swatch, no picture, no person, no helper character and no speech bubble. Green is used only for the letters of the three words みどり.

The only text allowed in the image is 「カードA」, written exactly once, and the nine words listed above: オレンジ three times, みどり three times and ちゃいろ three times. The only Latin letter allowed is the A in カードA. Do not draw any numbers, other text, letters, English words, color names in other languages, symbols or color codes anywhere in the image.
```

**生成後の確認ポイント(主案・副案とも)**:
- **字の色(最重要)**: 下記チェックリストの `check_cards.py` で、9語すべて「OK」、判定「PASS」か(字の色が指定どおり・字の中心部の色が指定の色から大きくずれていない・語のまわりに別の色が無い)。
- **字のならび(最重要)**: 1行目=オレンジ・みどり・ちゃいろ、2行目=ちゃいろ・オレンジ・みどり、3行目=みどり・ちゃいろ・オレンジ か(`check_cards.py` は字を読めないので、どの語が書かれているかは目視で確かめる)。
- 見出し「カードA」がダークブラウンで左上にあるか(`check_cards.py` でも確かめる)。
- 字の形が崩れていないか(「オレンジ」の「ジ」の濁点、「みどり」の「ど」の濁点、「ちゃいろ」の小さい「ゃ」)。
- **色覚シミュレーション**: `cvd_check.py --preview` で、1型・2型・3型の見え方でも3色が「明るい・中くらい・暗い」に分かれて見えるか(目視)。
- 副案(Gemini)の画像で、色・ならびのどれかが再生成でも直らない場合は、**主案(PIL)に切り替える**(部分的に直すより、作図し直すほうが確実で、カードBとの一致も保てる)。

---

## 3. 解説イラスト2: カードB(字の意味と色がちがうカード)(`illustrations/stroop-koka-02.png`)

本文該当箇所: 38行目の📎(「字ではなく、色を言ってみよう」節、「次は、カードBです。今度は、字の意味と、字の色がばらばらです。」「字は読まずに、色だけを言ってくださいね。」の直後)。マーカーの文言(要約):
「カードB〈字の意味と色がちがうカード〉。カードAと同じ大きさ・同じ字体・同じならびの字で、色だけを変える。1行目=オレンジ〈みどり〉・みどり〈ちゃいろ〉・ちゃいろ〈オレンジ〉、
2行目=ちゃいろ〈オレンジ〉・オレンジ〈みどり〉・みどり〈ちゃいろ〉、3行目=みどり〈ちゃいろ〉・ちゃいろ〈オレンジ〉・オレンジ〈みどり〉。字の意味と色が一致するものは1つも入れない。
左上に小さく「カードB」の見出し〈ダークブラウン〉。カードAと同じく、文字に影・ふち取り・模様をつけない」

本文との対応:
- カードBのほうが口が止まりそうになる。ちゃいろで書かれた「みどり」で、つい「みどり」と言いかける(本文40〜42行目)。カードBの1行目2列目・2行目3列目・3行目1列目が「ちゃいろで書かれた『みどり』」。

**重要(仕組みを歪めない)**:
- **9語の色が表のとおりで、字の意味と色が一致する語が1つも無い(最重要)。**1つでも一致すると、カードBとして成り立たない。
- **カードAと同じ大きさ・同じ字体・同じならび(最重要)。**
- 各行・各列に3色が1回ずつ出る(表のとおり。マーカーの指定から自然にそうなっている)。

### 主案: PIL で作図する

**カードAの節のスクリプトで、カードBも同時に出力される**(`stroop-koka-02.png`)。スクリプトの中で、マーカーの表と照合する `assert`(カードAは9語とも一致、カードBは1語も一致しない)が通ることも確認済み。

### 副案: Gemini で生成する(推奨しない)

```
A landscape image with a four to three aspect ratio and a plain flat cream (#fbf3e4) background. It is a color-naming test card for children: nine Japanese color words in three rows and three columns. It is not a poster and not a chart: there is nothing else on it.

In the upper left corner, write 「カードB」 in small bold dark brown (#483628) text, about one twentieth of the image height tall, with a clear margin from the top and left edges.

Below the heading, filling most of the image, write nine words in a grid of exactly three rows and three columns, evenly spaced, all in the same very large, bold, rounded Japanese gothic font at the same size, about one tenth of the image height tall, each word centered in its cell, with wide empty cream space between the words. Every word is written in one flat color, with no shadow, no outline, no box, no underline and no other color around it.
In the top row, from left to right: オレンジ in clear leaf green (#1d7005); みどり in dark brown (#483628); ちゃいろ in terracotta orange (#e08454).
In the middle row, from left to right: ちゃいろ in terracotta orange (#e08454); オレンジ in clear leaf green (#1d7005); みどり in dark brown (#483628).
In the bottom row, from left to right: みどり in dark brown (#483628); ちゃいろ in terracotta orange (#e08454); オレンジ in clear leaf green (#1d7005).
On this card, no word is written in the color it names: the word みどり is never green, the word オレンジ is never orange, and the word ちゃいろ is never brown. Follow the colors listed above exactly, even though they do not match the meanings of the words.

Keep a clear empty margin of about one twentieth of the image height at all four edges, so that no word touches or is cut off by the edges.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: a clear leaf green (#1d7005), used only for the letters of color-name words on a color test card, and only for the words that this prompt clearly says are green. Never use this green for anything else: not for outlines, frames, headings, speech bubbles, clothes, skin, plants, backgrounds or decorations. Do not introduce any other colors such as red, pink, yellow, gold, purple, blue, light blue, black, gray, white or any other shade of green, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Every piece of text is drawn in one flat color, with no drop shadow, no outline or border in another color, no glow, no pattern and no 3D effect. All text is dark brown (#483628) unless this prompt clearly gives a different color for that exact word; in particular, the Japanese color words みどり (green), オレンジ (orange) and ちゃいろ (brown) are never automatically painted in the color they name: each one gets only the color this prompt gives it, and dark brown if no color is given. Do not draw any real-looking people, photographs or realistic faces. A human head, only where this prompt asks for one, is a flat, simple, cartoon-like silhouette seen from the side, with no eyes, no eyebrows, no ears, no hair strands, no nostrils, no lips and no wrinkles; the only mark on it is the one simple mouth that this prompt asks for. Little helper characters, only where this prompt asks for them, are cute, round, friendly picture-book figures with tiny dot eyes and simple mouths; they are never scary, angry, crying, sneaky or monster-like, and have no teeth, claws, horns or weapons. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: no brains, no blood, no skulls, no X-ray or medical drawings, no electric sparks and no warning signs. Do not draw brains, nerves, wires, roads, paths, bicycles, spotlights, stopwatches, clocks, timers, textbooks, signboards, snack bags, lemons, number cards, foreign letters, flags, maps, logos, or anything else that this prompt does not ask for. In this image, the only things are the heading and the nine words: there is no frame, no border, no color swatch, no picture, no person, no helper character and no speech bubble. Green is used only for the letters of the three words オレンジ.

The only text allowed in the image is 「カードB」, written exactly once, and the nine words listed above: オレンジ three times, みどり three times and ちゃいろ three times. The only Latin letter allowed is the B in カードB. Do not draw any numbers, other text, letters, English words, color names in other languages, symbols or color codes anywhere in the image.
```

**生成後の確認ポイント(主案・副案とも)**:
- **字の色(最重要)**: `check_cards.py` で、9語すべて「OK」(意味と色が「ちがう」)、判定「PASS」か。**「意味と色が同じ」が1語でもあれば不採用。**
- **カードAとの一致(最重要)**: `check_cards.py` の「カードAとカードBの字の形・位置の重なり(IoU)」が0.95以上か(PIL の主案では 1.000)。
- **字のならび(最重要)**: 目視で、1行目=オレンジ・みどり・ちゃいろ、2行目=ちゃいろ・オレンジ・みどり、3行目=みどり・ちゃいろ・オレンジ か(カードAと同じ)。
- 見出しが「カードB」(「カードA」のままになっていないか)。
- 色覚シミュレーション・字の形・副案が崩れた場合の対処は、カードAと同じ。

---

## 4. 解説イラスト3: 頭の中の2人の係(`illustrations/stroop-koka-03.png`)

本文該当箇所: 62行目の📎(「頭の中で、2人が同時にしゃべりだす」節の末尾、「このように、2つの仕事がぶつかって、じゃまをし合うこと〈整形前の文言。今の本文は「一方がもう一方のじゃまをすること」〉を「干渉(かんしょう)」といいます。2人が同時にしゃべって、声が重なってしまうようなものです。」の直後)。マーカーの文言:
「頭の中の2人の係のイメージ図。大きな頭の横顔の中に、2人の小さな係のキャラクター。左の「字を読む係」〈テラコッタオレンジの服〉は早口で、ふきだしに「みどり!」。右の「色を言う係」〈ディープティールの服〉は、少しおくれて、ふきだしに「ちゃいろ…」。
2つのふきだしが、頭の前の口〈1つだけ〉に向かって重なり、口の前に小さな「?」。頭の外の左上に、ちゃいろで書かれた「みどり」の字のカードが1まい。「口は1つ」と小さく書きそえる。線・文字はダークブラウン、背景はクリーム」

本文との対応:
- 字を見ると、頭の中では「字を読む」仕事と「色を見て、その名前を言う」仕事が同時に動きだす(本文48行目)。
- 頭の中に「字を読む係」と「色を言う係」の2人がいると考える(本文50行目)。
- ちゃいろで書かれた「みどり」を見ると、字を読む係は「みどり」、色を言う係は「ちゃいろ」と言いだす(本文54行目)。
- 口は1つしかない。どちらの答えを口から出すのか、選んでから言わなければならない(本文56行目)。
- 字を読む係のほうが慣れていて速い。色を言う係は少しのんびりしている(本文70〜76行目)→「早口」「少しおくれて」。
- 2人の係・口は1つのたとえは書き手によるもの(本文193行目の※)。
- 本文60行目の「干渉」の語、72行目の自転車、92行目のスポットライト、96〜98行目の道の太さは描かない。

**重要(仕組みを歪めない)**:
- **係とふきだしの対応(最重要)**: 左(顔に近い側)=テラコッタの服=「字を読む係」=「みどり!」。右(顔から遠い側)=ディープティールの服=「色を言う係」=「ちゃいろ…」。取り違えると本文54行目と正反対。
- **カードの「みどり」はダークブラウン(最重要)**: 「ちゃいろで書かれた『みどり』」。緑にしない(この図には例外色のみどりは要らない)。
- **口は1つ(最重要)**: 頭の口は横顔のふちの小さな楕円1つだけ。2本の矢印がその1つの口で合わさる。
- **頭は顔のパーツの無いシルエット(最重要)**: 目・まゆ・耳・髪・鼻の穴・くちびる・脳を描かない。
- 頭は左向き(カードが顔の前の上にあるように)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book image for children showing an imaginary scene inside a person's head: two little helpers inside the head both try to answer at the same time, but there is only one mouth. It is not a medical or scientific drawing of a head: there is no brain, no skull and no nerves.

On the right side of the image, draw one large human head-and-neck silhouette seen from the side, facing left, occupying roughly the right two thirds of the image width, from about one twentieth of the image height below the top edge down to the bottom edge, where the neck ends. The silhouette is one flat light teal (#92b5ab) shape with a thick dark brown outline. Its front edge on the left has a simple, smooth, cartoon-like profile: a rounded forehead, one small rounded nose bump at about half the image height, a small rounded chin at about four fifths of the image height, and the neck below the chin. The back of the head on the right is one large smooth round curve. There are no eyes, no eyebrows, no ear, no hair, no nostrils, no lips and no lines inside the silhouette except the things described below.

On the front edge of the face, below the nose bump and above the chin, at the height where a mouth would be, draw exactly one simple mouth: one small dark brown open oval, about one twentieth of the image width wide, slightly open as if about to speak. This is the only mark of a face on the big head, and there is only one mouth.

Inside the head, in the lower middle part of the silhouette, two little helper characters stand side by side with a clear gap between them, each about one quarter of the image height tall. Each has a large round cream (#fbf3e4) head with a dark brown outline, two tiny dark brown dot eyes, a small open mouth as if talking, no hair, and a small simple body in a plain one-color outfit, with short arms and legs. The helper on the left, nearer to the face, wears a terracotta orange (#e08454) outfit; it is the fast one: it leans forward toward the face with one arm stretched forward and its mouth wide open, and three short straight dark brown speed lines float just behind its back. The helper on the right, farther from the face, wears a deep teal (#3a6960) outfit; it is calm and a little slower: it stands upright with one hand raised and its mouth only a little open. Both look happy and friendly, not angry, not scared and not fighting. Below the feet of the left helper, write 「字を読む係」 on a small cream rounded-rectangle label with a dark brown outline. Below the feet of the right helper, write 「色を言う係」 on a small cream rounded-rectangle label with a dark brown outline. Both labels stay completely inside the head silhouette.

Above the helpers, in the upper part of the head, draw two speech bubbles, each a cream rounded bubble with a dark brown outline. The left bubble belongs to the left helper: it is above the left helper and a little closer to the face, it contains 「みどり!」 in bold dark brown, and its small tail points down to the left helper. The right bubble belongs to the right helper: it is above the right helper, a little lower and slightly behind the left bubble, so that the edges of the two bubbles overlap a little without covering any text, it contains 「ちゃいろ…」 in bold dark brown, and its small tail points down to the right helper. From the left side of each bubble, draw one thin dark brown arrow that goes down to the left and ends exactly at the one mouth on the front edge of the face: the arrow from the left bubble is short, and the arrow from the right bubble is longer and passes below the left bubble. The two arrowheads meet at the same mouth, so the two voices crowd toward one mouth.

Outside the head, just to the left of the mouth and not touching the face, draw one small dark brown question mark 「?」. Below the question mark, also outside the head, write 「口は1つ」 in small dark brown text, with one short thin dark brown leader line that ends at the mouth.

Outside the head, in the upper left corner of the image, in front of the forehead and not touching the head, draw exactly one small test card: a landscape rounded rectangle with a flat cream fill and a thick dark brown outline, about one quarter of the image width wide, with the Japanese word みどり written large and bold in the middle. The letters of みどり on this card are dark brown (#483628); they are not green. From the right side of the card, draw one thin dashed dark brown arrow that goes to the right and ends touching the front edge of the head a little above the nose bump.

Keep a clear empty margin of about one twentieth of the image height at the top and at the left and right edges, so that no text, card, bubble or part of the head touches or is cut off by these edges; only the neck may reach the bottom edge. Labels, the question mark and the card must not overlap the helpers, the bubbles or the arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text, plus one single exception: a clear leaf green (#1d7005), used only for the letters of color-name words on a color test card, and only for the words that this prompt clearly says are green. Never use this green for anything else: not for outlines, frames, headings, speech bubbles, clothes, skin, plants, backgrounds or decorations. Do not introduce any other colors such as red, pink, yellow, gold, purple, blue, light blue, black, gray, white or any other shade of green, and do not use gradients, glows, soft shading, textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. Every piece of text is drawn in one flat color, with no drop shadow, no outline or border in another color, no glow, no pattern and no 3D effect. All text is dark brown (#483628) unless this prompt clearly gives a different color for that exact word; in particular, the Japanese color words みどり (green), オレンジ (orange) and ちゃいろ (brown) are never automatically painted in the color they name: each one gets only the color this prompt gives it, and dark brown if no color is given. Do not draw any real-looking people, photographs or realistic faces. A human head, only where this prompt asks for one, is a flat, simple, cartoon-like silhouette seen from the side, with no eyes, no eyebrows, no ears, no hair strands, no nostrils, no lips and no wrinkles; the only mark on it is the one simple mouth that this prompt asks for. Little helper characters, only where this prompt asks for them, are cute, round, friendly picture-book figures with tiny dot eyes and simple mouths; they are never scary, angry, crying, sneaky or monster-like, and have no teeth, claws, horns or weapons. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary: no brains, no blood, no skulls, no X-ray or medical drawings, no electric sparks and no warning signs. Do not draw brains, nerves, wires, roads, paths, bicycles, spotlights, stopwatches, clocks, timers, textbooks, signboards, snack bags, lemons, number cards, foreign letters, flags, maps, logos, or anything else that this prompt does not ask for. In this image, there is no green at all: no word in this image is green, including both みどり words. The only head is the one big silhouette, the only mouth on it is the one small oval, the only faces are the two helpers' simple faces, the only card is the small card at the upper left, and there are exactly two speech bubbles.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words, each written exactly once: 「みどり」 on the card, 「みどり!」 in the left bubble, 「ちゃいろ…」 in the right bubble, 「字を読む係」, 「色を言う係」, the question mark 「?」 in front of the mouth, and 「口は1つ」. The exclamation mark and the question mark are full-width Japanese marks, and the ellipsis is one Japanese three-dot ellipsis. The only number allowed is the 1 in 口は1つ. Do not draw any other numbers, other text, letters, English words, color codes or symbols used as text anywhere in the image. The arrows, the dashed arrow, the speed lines, the labels' boxes and the leader line are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **係とふきだしの対応(最重要)**: 左(顔に近い側)の係がテラコッタの服で、札が「字を読む係」、上のふきだしが「みどり!」か。右(顔から遠い側)の係がディープティールの服で、札が「色を言う係」、ふきだしが「ちゃいろ…」か。
  服の色・札・ふきだしのどれかが入れ替わっていたら不採用(本文54行目と正反対)。ふきだしのしっぽが、それぞれ自分の係に向いているか。
- **カードの「みどり」の色(最重要)**: 左上のカードの「みどり」がダークブラウンか(緑になっていないか)。ふきだしの「みどり!」も緑になっていないか。色チェックの「例外色のみどり」「緑」が0%に近いか。
- **口は1つ(最重要)**: 頭の口が横顔のふちに1つだけか。2本の矢印が、その1つの口で合わさっているか。口の前に「?」、その下に「口は1つ」があるか。係の口とは別に、大きな頭に口が2つ以上描かれていないか。
- **頭のシルエット(最重要)**: 目・まゆ・耳・髪・鼻の穴・くちびる・しわが描かれていないか。脳・頭蓋骨・神経・歯車が描かれていないか。写真風・リアルな顔になっていないか。
  頭が**左向き**で、カードが顔の前の上(額の前)にあるか(右向きだとカードが後頭部の側になる)。
- **係が怖くないか(最重要)**: 2人がにこやかで、怒り顔・けんか・泣き顔・歯・つめ・角が無いか。
- 左の係が前かがみでスピード線があり(早口)、右の係が遠い側で、ふきだしが左のふきだしの少し後ろにあるか(少しおくれて)。2つのふきだしの重なりで字が隠れていないか。
- カードから頭の前へ点線の矢印が1本あるか。カードが頭に重なっていないか。
- 文字(みどり/みどり!/ちゃいろ…/字を読む係/色を言う係/?/口は1つ)が崩れていないか
  (「係」が「系」「孫」に、「読」「言」の字形、「ど」の濁点、「ちゃいろ」の小さい「ゃ」、「…」が「...」や「・・・」に、「1」が「I」「l」「一」になっていないかに注意)、端で切れていないか。
  「1」以外の数字・英字・色コード・「干渉」「自動的」の文字が紛れ込んでいないか。
- 配色: 頭が淡ティール、係の服がテラコッタとディープティール、係の頭・ふきだし・札・カードがクリーム、線・文字がダークブラウンか。肌色・黒・灰色・赤・黄色・緑が使われていないか。
- 自転車・道・スポットライト・時計・レモン・数字のカード・人の手(係の手は除く)が描かれていないか。
- **再生成でも直らない場合の PIL での対処**:
  - カードの「みどり」(またはふきだしの字)が緑 → 下記チェックリストの `recolor_green.py` で、その長方形の中の緑だけダークブラウンに置き換える(動作確認済み)。
  - ふきだしの字・札の字の入れ替わり・崩れ → その部分をクリームで塗りつぶし、IPAPゴシックで書き直す(「係」「読」「言」のグリフは IPAPゴシックにある)。
    服の色の入れ替わり(左がディープティール・右がテラコッタ)は、ふきだしと札の字を入れ替えて書き直せば本文と合う(左右の位置の意味〈顔に近い=速い〉が保てるかを目視で確認する)。
  - 頭に目・耳・髪・余計な口が描かれた → その部分を淡ティール `#92B5AB` で塗りつぶす(輪郭線にかかる場合は、ダークブラウンの線を描き直す)。
  - 頭が右向き(カードが後頭部側)・脳が描かれた・係が怖い → 部分修正では直しにくいので再生成する。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラスト1・2・3は **1200×900px**(4:3)に合わせる。生成画像のサイズを先に確かめる:
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/stroop-koka.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/stroop-koka-01.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/stroop-koka-02.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/stroop-koka-03.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になることがある。`/usr/bin/python3` で実行する)
  PIL の主案で作ったカードA・Bは、はじめから1200×900なので、サイズ変更はしない。
- [ ] **拡大か縮小かを取り違えない**: 生成画像が目標より**小さければ拡大**、**大きければ縮小**する。過去の Gemini の解説イラストは **1152×864** で出力されており、
  これを1200×900にするのは**拡大**(倍率およそ1.04)。カバーは過去に1280×670ちょうどで出力された例がある(その場合はサイズ変更なし)。
  下のコマンドは、比がずれていれば中央を基準に上下か左右を少しだけ切り落として比を合わせ、拡大・縮小のどちらをしたかを表示する
  (霜柱の記事で、1152×864 → 1200×900 で「拡大」、1344×768 → 切り落として1344×704 → 1280×670 で「縮小」、1280×670 → 「サイズ変更なし」と出ることを確認済み)。
  引き伸ばす(縦横を別々の倍率にする)と、字の形・円の形がゆがむので使わない。
  **切り落としが大きくなる場合(切り落とす幅か高さが元の1割を超える場合。正方形で出力された等)はリサイズせずに再生成する**(タイトル・ラベル・カードが切れるため)。
  コマンドの引数は「元の画像・保存先・幅・高さ」。上書きする前に元の画像を残しておく。
  コマンドは下のブロック(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)。イラストは引数を `illustrations/stroop-koka-03.png illustrations/stroop-koka-03.png 1200 900` 等に変える。

```bash
/usr/bin/python3 - covers/stroop-koka.png covers/stroop-koka.png 1280 670 <<'EOF'
import sys
from PIL import Image
src,dst,TW,TH=sys.argv[1],sys.argv[2],int(sys.argv[3]),int(sys.argv[4])
im=Image.open(src).convert('RGB');w,h=im.size
r=TW/TH
if abs(w/h-r)>0.001:
    if w/h>r:nw=round(h*r);im=im.crop(((w-nw)//2,0,(w-nw)//2+nw,h))
    else:nh=round(w/r);im=im.crop((0,(h-nh)//2,w,(h-nh)//2+nh))
    print('比を合わせるため切り落とし: %dx%d -> %dx%d'%(w,h,*im.size))
cw,ch=im.size
if (cw,ch)==(TW,TH):print('サイズ変更なし')
else:print('%s: %dx%d -> %dx%d(倍率 %.3f)'%('拡大' if TW>cw else '縮小',cw,ch,TW,TH,TW/cw));im=im.resize((TW,TH),Image.LANCZOS)
im.save(dst);print(dst,Image.open(dst).size)
EOF
```
- [ ] **色チェック(4枚とも)**: パレット外の色の画素の割合を測る。「例外色のみどり」は `#1D7005` に近い画素(RGB の距離50以内)。
  **カバーとイラスト3では「例外色のみどり」「緑」とも0%に近いはず**(この2枚には緑の字は無い。過去の採用済み画像では、線のにじみで「緑」が最大0.58%出たことがある)。0.1%を超えたら、どこが緑かを目視で確かめる。
  **カードA・Bでは「例外色のみどり」が出るのが正しい**(PIL の主案でおよそ1.7%)。赤・ピンク・黄・青・黒はどの画像でも1%を超えたら目視で確認し、パレットの色に置き換えるか再生成する。
  (霜柱のカバー・霜柱のイラスト2・ポインセチアのイラスト1・この記事の PIL のカードAで試し、カードA以外では「例外色のみどり」が0.00%、カードAでは1.74%と出ることを確認済み)
  ```bash
  for f in covers/stroop-koka.png illustrations/stroop-koka-01.png illustrations/stroop-koka-02.png illustrations/stroop-koka-03.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1].split('/')[-1],'例外色のみどり',f(lambda r,g,b:(r-29)**2+(g-112)**2+(b-5)**2<50**2),'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g),'黒',f(lambda r,g,b:r<45 and g<45 and b<45))" $f; done
  ```
- [ ] **カードA・Bの字の色の検証(最重要)**: 下の `check_cards.py` を、カードAの画像・カードBの画像の順に渡して実行する。9語×2枚がすべて「OK」、最後が「総合: PASS」なら合格。
  しくみ: 各画素を「クリームと3色のどれかを混ぜた色」とみなして、どの色の字かを決める(字のふちのにじみも正しく数えるため)。字の段・語のまとまりを自動で見つけ、
  語ごとに (1) いちばん多い色が📎マーカーの指定どおりか、(2) 字の中心部の平均色が指定の色から大きくずれていないか(RGB の距離40以内)、
  (3) 語のまわりに3色の混ぜ合わせで説明できない色(影・別の色のふち取り)が無いか(字の画素の2%以内)を確かめ、カードA・Bの字の形・位置の重なり(IoU)も測る。
  字は読めないので、**どの語が書かれているか(ならび)は目視で確かめる**。
  動作確認済み: PIL の主案の2枚で PASS(IoU 1.000)。1152×864 に縮めて JPEG(画質80)にし、1200×900 に戻した2枚でも PASS(IoU 0.993)。
  わざと誤らせた図で FAIL になることも確認した(カードBの1語を意味と同じ色にした図 →「意味と色が同じ → NG」、1語にティールの影をつけた図 →「まわりの別の色 18.7% → NG」、
  1語のみどりを明るい緑 `#4FA85A` にした図 →「指定の色とのずれ 113 → NG」)。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)

```bash
/usr/bin/python3 - illustrations/stroop-koka-01.png illustrations/stroop-koka-02.png <<'EOF'
# カードの字の色が📎マーカーの指定どおりかを確かめる。
# 使い方: /usr/bin/python3 check_cards.py <カードAの画像> <カードBの画像>
import sys
import numpy as np
from PIL import Image
CREAM = np.array([0xFB, 0xF3, 0xE4], float)
INK = {'オレンジ': (0xE0, 0x84, 0x54), 'みどり': (0x1D, 0x70, 0x05), 'ちゃいろ': (0x48, 0x36, 0x28)}
NAMES = list(INK)
T = np.array([INK[n] for n in NAMES], float)
WORDS = [['オレンジ', 'みどり', 'ちゃいろ'], ['ちゃいろ', 'オレンジ', 'みどり'], ['みどり', 'ちゃいろ', 'オレンジ']]
EXPECT = {'A': [['オレンジ', 'みどり', 'ちゃいろ'], ['ちゃいろ', 'オレンジ', 'みどり'], ['みどり', 'ちゃいろ', 'オレンジ']],
          'B': [['みどり', 'ちゃいろ', 'オレンジ'], ['オレンジ', 'みどり', 'ちゃいろ'], ['ちゃいろ', 'オレンジ', 'みどり']]}
def classify(path):
    im = np.asarray(Image.open(path).convert('RGB'), float)
    H, W, _ = im.shape
    P = im - CREAM
    # 各画素を「クリームと3色のどれかを混ぜた色」とみなし、混ぜた割合 a と、その直線からのずれを出す
    best = np.full((H, W), 1e9); lab = np.full((H, W), -1); alpha = np.zeros((H, W))
    for i, t in enumerate(T):
        v = t - CREAM
        a = np.clip((P @ v) / (v @ v), 0, 1)
        res = np.linalg.norm(P - a[..., None] * v, axis=2)
        upd = res < best
        best[upd] = res[upd]; lab[upd] = i; alpha[upd] = a[upd]
    ink = (alpha >= 0.5) & (best <= 45)
    other = (np.linalg.norm(P, axis=2) > 60) & (best > 45)   # クリームと3色の混ぜ合わせで説明できない色の画素
    return im, ink, lab, alpha, other
def bands(mask1d, gap):
    idx = np.where(mask1d)[0]; out = []
    for i in idx:
        if out and i - out[-1][1] <= gap: out[-1][1] = i
        else: out.append([i, i])
    return out
def check(path, card):
    im, ink, lab, alpha, other = classify(path)
    H, W = ink.shape; ok = True
    print('== %s(カード%s) サイズ %dx%d' % (path, card, W, H))
    rows = bands(ink.sum(1) > 0, int(H * 0.03))
    rows = [r for r in rows if r[1] - r[0] > H * 0.02]
    if len(rows) != 4:
        print('  NG: 字の行が %d 段(見出し1段+カード3段=4段のはず)' % len(rows)); return False
    hy0, hy1 = rows[0]
    hx = np.where(ink[hy0:hy1 + 1].any(0))[0]
    hl = np.bincount(lab[hy0:hy1 + 1][ink[hy0:hy1 + 1]], minlength=3)
    hname = NAMES[int(hl.argmax())]
    print('  見出し: y=%d-%d x=%d-%d 色=%s(%.0f%%)' % (hy0, hy1, hx.min(), hx.max(), hname, 100 * hl.max() / hl.sum()))
    if hname != 'ちゃいろ' or hx.max() > W * 0.4: ok = False; print('  NG: 見出しはダークブラウンで左上に置く')
    for r, (y0, y1) in enumerate(rows[1:]):
        cols = bands(ink[y0:y1 + 1].any(0), int(W * 0.03))
        cols = [c for c in cols if c[1] - c[0] > W * 0.05]
        if len(cols) != 3:
            print('  NG: %d段目の語が %d 個(3個のはず)' % (r + 1, len(cols))); ok = False; continue
        for c, (x0, x1) in enumerate(cols):
            m = ink[y0:y1 + 1, x0:x1 + 1]; l = lab[y0:y1 + 1, x0:x1 + 1][m]
            cnt = np.bincount(l, minlength=3); got = NAMES[int(cnt.argmax())]; share = cnt.max() / cnt.sum()
            # 字の中心部(色の濃いほうから3割の画素)の平均色と、指定の色とのずれ
            a_in = alpha[y0:y1 + 1, x0:x1 + 1][m]
            core = a_in >= np.quantile(a_in, 0.7)
            mean = im[y0:y1 + 1, x0:x1 + 1][m][core].mean(0)
            drift = np.linalg.norm(mean - np.array(INK[got], float))
            # 語のまわり(上下左右12画素広げた範囲)に、3色の混ぜ合わせで説明できない色(影・別の色のふち取り等)が無いか
            oy0, oy1, ox0, ox1 = max(0, y0 - 12), min(H, y1 + 13), max(0, x0 - 12), min(W, x1 + 13)
            oth = other[oy0:oy1, ox0:ox1].sum() / max(1, m.sum())
            exp = EXPECT[card][r][c]
            res = 'OK' if (got == exp and share >= 0.95 and drift <= 40 and oth <= 0.02) else 'NG'
            if res == 'NG': ok = False
            print('  %d段%d列「%s」: 字の色=%s(%.1f%%、字の中心部の平均 #%02X%02X%02X、指定の色とのずれ %.0f、まわりの別の色 %.1f%%) 指定=%s 意味と色が%s → %s'
                  % (r + 1, c + 1, WORDS[r][c], got, 100 * share, *mean.round().astype(int), drift, 100 * oth, exp,
                     '同じ' if got == WORDS[r][c] else 'ちがう', res))
    no = other.sum() / other.size
    print('  3色以外の色の画素: %.3f%%' % (100 * no))
    if no > 0.005: ok = False; print('  NG: 3色とクリーム以外の色が混じっている(影・ふち取り・別の色の可能性)')
    print('  判定:', 'PASS' if ok else 'FAIL')
    return ok
def shape(path):
    _, ink, _, _, _ = classify(path); H = ink.shape[0]
    m = ink.copy(); m[:int(H * 0.2)] = False   # 見出し(カードA/カードB)を除く
    return m
a, b = sys.argv[1], sys.argv[2]
r1 = check(a, 'A'); r2 = check(b, 'B')
ma, mb = shape(a), shape(b)
if ma.shape == mb.shape:
    iou = (ma & mb).sum() / (ma | mb).sum()
    print('== カードAとカードBの字の形・位置の重なり(IoU): %.3f(0.95以上なら同じ大きさ・同じならび)' % iou)
    r3 = iou >= 0.95
else:
    print('== カードAとBのサイズがちがう'); r3 = False
print('総合:', 'PASS' if (r1 and r2 and r3) else 'FAIL')
EOF
```
  PIL の主案での出力(抜粋):
  ```
  == .../stroop-koka-02.png(カードB) サイズ 1200x900
    見出し: y=56-94 x=66-209 色=ちゃいろ(100%)
    1段1列「オレンジ」: 字の色=みどり(100.0%、字の中心部の平均 #1D7005、指定の色とのずれ 0、まわりの別の色 0.0%) 指定=みどり 意味と色がちがう → OK
    1段2列「みどり」: 字の色=ちゃいろ(100.0%、字の中心部の平均 #483628、指定の色とのずれ 0、まわりの別の色 0.0%) 指定=ちゃいろ 意味と色がちがう → OK
    ...(9語とも OK)
    3色以外の色の画素: 0.000%
    判定: PASS
  == カードAとカードBの字の形・位置の重なり(IoU): 1.000(0.95以上なら同じ大きさ・同じならび)
  総合: PASS
  ```
- [ ] **色覚シミュレーション(カードA・B)**: 下の `cvd_check.py` で、(1) 3色の見分けやすさの数値(上記「カードの字の色の決定」の表と同じ値が出る。いちばん見分けにくい組の ΔE00 は17.4)、
  (2) 画像の見え方(通常・1型・2型・3型を2×2に並べた画像)を出す。(2) で、1型・2型でも3色が「明るい・中くらい・暗い」に分かれて見えるかを目視で確かめる。
  色を変えたくなった場合も、このスクリプトで測り直してから決める。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。数値は引数を `オレンジ=E08454 みどり=1D7005 ちゃいろ=483628`、画像は `--preview <入力> <出力>`)

```bash
/usr/bin/python3 - --preview illustrations/stroop-koka-02.png /tmp/claude-0/-home-user-NOTE2/b1f37004-1994-5508-b7d7-b7a8165086ab/scratchpad/stroop/preview-02.png <<'EOF'
# 色覚シミュレーション(Machado, Oliveira & Fernandes 2009、強さ1.0=2色覚。線形RGBに行列をかける)で、
# カードの字の3色がクリームの背景の上で見分けやすいかを数値で確かめる。
# 使い方1(数値): /usr/bin/python3 cvd_check.py オレンジ=E08454 みどり=1D7005 ちゃいろ=483628
# 使い方2(画像): /usr/bin/python3 cvd_check.py --preview <入力画像> <出力画像>   (通常・1型・2型・3型の見え方を2×2に並べる)
import sys, math
import numpy as np
from PIL import Image
M = {'1型': np.array([[0.152286, 1.052583, -0.204868], [0.114503, 0.786281, 0.099216], [-0.003882, -0.048116, 1.051998]]),
     '2型': np.array([[0.367322, 0.860646, -0.227968], [0.280085, 0.672501, 0.047413], [-0.011820, 0.042940, 0.968881]]),
     '3型': np.array([[1.255528, -0.076749, -0.178779], [-0.078411, 0.930809, 0.147602], [0.004733, 0.691367, 0.303900]])}
CREAM = 'FBF3E4'
def h2rgb(h): return np.array([int(h[i:i + 2], 16) for i in (0, 2, 4)]) / 255
def lin(c): return np.where(c <= 0.04045, c / 12.92, ((c + 0.055) / 1.055) ** 2.4)
def gam(c): c = np.clip(c, 0, 1); return np.where(c <= 0.0031308, 12.92 * c, 1.055 * c ** (1 / 2.4) - 0.055)
def sim(rgb, k): return rgb if k == '通常' else gam(lin(rgb) @ M[k].T)
def lab(rgb):
    X, Y, Z = np.array([[0.4124564, 0.3575761, 0.1804375], [0.2126729, 0.7151522, 0.0721750], [0.0193339, 0.1191920, 0.9503041]]) @ lin(rgb)
    f = lambda t: t ** (1 / 3) if t > 216 / 24389 else (24389 / 27 * t + 16) / 116
    fx, fy, fz = f(X / 0.95047), f(Y), f(Z / 1.08883)
    return (116 * fy - 16, 500 * (fx - fy), 200 * (fy - fz))
def de00(p, q):   # CIEDE2000
    L1, a1, b1 = p; L2, a2, b2 = q
    Cb = (math.hypot(a1, b1) + math.hypot(a2, b2)) / 2
    G = 0.5 * (1 - math.sqrt(Cb ** 7 / (Cb ** 7 + 25 ** 7))); a1, a2 = (1 + G) * a1, (1 + G) * a2
    C1, C2 = math.hypot(a1, b1), math.hypot(a2, b2)
    h1, h2 = math.degrees(math.atan2(b1, a1)) % 360, math.degrees(math.atan2(b2, a2)) % 360
    dh = 0 if C1 * C2 == 0 else (h2 - h1 if abs(h2 - h1) <= 180 else h2 - h1 - 360 if h2 > h1 else h2 - h1 + 360)
    dH = 2 * math.sqrt(C1 * C2) * math.sin(math.radians(dh / 2))
    Lb, Cp = (L1 + L2) / 2, (C1 + C2) / 2
    hb = h1 + h2 if C1 * C2 == 0 else ((h1 + h2) / 2 if abs(h1 - h2) <= 180 else (h1 + h2 + 360) / 2 if h1 + h2 < 360 else (h1 + h2 - 360) / 2)
    Tt = 1 - 0.17 * math.cos(math.radians(hb - 30)) + 0.24 * math.cos(math.radians(2 * hb)) + 0.32 * math.cos(math.radians(3 * hb + 6)) - 0.20 * math.cos(math.radians(4 * hb - 63))
    SL = 1 + 0.015 * (Lb - 50) ** 2 / math.sqrt(20 + (Lb - 50) ** 2); SC = 1 + 0.045 * Cp; SH = 1 + 0.015 * Cp * Tt
    RT = -math.sin(math.radians(60 * math.exp(-((hb - 275) / 25) ** 2))) * 2 * math.sqrt(Cp ** 7 / (Cp ** 7 + 25 ** 7))
    return math.sqrt(((L2 - L1) / SL) ** 2 + ((C2 - C1) / SC) ** 2 + (dH / SH) ** 2 + RT * (C2 - C1) / SC * dH / SH)
def Y(rgb): return float(np.array([0.2126, 0.7152, 0.0722]) @ lin(rgb))
def cr(p, q): a, b = sorted((Y(p), Y(q))); return (b + 0.05) / (a + 0.05)
def hx(rgb): return '#%02X%02X%02X' % tuple(int(round(v * 255)) for v in rgb)
if sys.argv[1] == '--preview':
    src = np.asarray(Image.open(sys.argv[2]).convert('RGB'), float) / 255
    tiles = [Image.fromarray((sim(src, k) * 255).round().astype('uint8')) for k in ['通常', '1型', '2型', '3型']]
    w, h = tiles[0].size; out = Image.new('RGB', (w * 2, h * 2))
    for i, t in enumerate(tiles): out.paste(t, ((i % 2) * w, (i // 2) * h))
    out.save(sys.argv[3]); print(sys.argv[3], '(左上=通常、右上=1型、左下=2型、右下=3型)')
else:
    cols = {k: h2rgb(v.lstrip('#')) for k, v in (a.split('=') for a in sys.argv[1:])}
    names = list(cols); worst = 99
    for k in ['通常', '1型', '2型', '3型']:
        s = {n: sim(c, k) for n, c in cols.items()}; bg = sim(h2rgb(CREAM), k); L = {n: lab(s[n]) for n in names}
        print('[%s] ' % k + '  '.join('%s→%s L*=%.1f 背景比%.2f' % (n, hx(s[n]), L[n][0], cr(s[n], bg)) for n in names))
        for i, a in enumerate(names):
            for b in names[i + 1:]:
                d = de00(L[a], L[b]); worst = min(worst, d)
                print('      %s-%s: ΔE00=%.1f ΔL*=%.1f' % (a, b, d, abs(L[a][0] - L[b][0])))
    print('いちばん見分けにくい組の ΔE00: %.1f' % worst)
EOF
```
- [ ] **緑の字をダークブラウンに直す(カバー・イラスト3で、カードの「みどり」やタイトル・ふきだしの字が緑になった場合だけ)**: 下の `recolor_green.py` に、元の画像・保存先・
  直したい長方形(左上の x, y と右下の x, y。カードの枠の内側など、緑の字だけを囲む範囲)を渡す。長方形の中の緑っぽい画素だけを、クリームとの混ざり具合を保ったままダークブラウンに置き換える
  (長方形の外は変えない。ディープティールは緑と判定しない)。
  動作確認済み: クリームの上のカードに緑 `#2E8B3E` で「みどり」を書いて JPEG にした図で、字の中心がダークブラウン `#483628` になり、長方形の中の緑の画素が0になった。長方形の外のディープティールの円は変わらなかった。
  上書きする前に元の画像を残しておく(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)。

```bash
/usr/bin/python3 - covers/stroop-koka.png covers/stroop-koka.png 900 250 1150 420 <<'EOF'
# 指定した長方形の中だけ、緑っぽい字(と、そのふちのにじみ)をダークブラウンの字に置き換える。
# 使い方: /usr/bin/python3 recolor_green.py <入力> <出力> <x0> <y0> <x1> <y1>
import sys
import numpy as np
from PIL import Image
src, dst = sys.argv[1], sys.argv[2]; x0, y0, x1, y1 = map(int, sys.argv[3:7])
im = np.asarray(Image.open(src).convert('RGB'), float).copy()
CREAM = np.array([0xFB, 0xF3, 0xE4], float); BROWN = np.array([0x48, 0x36, 0x28], float)
box = im[y0:y1, x0:x1]
r, g, b = box[..., 0], box[..., 1], box[..., 2]
green = (g > r + 15) & (g > b + 5)                       # 緑っぽい画素(にじみも含めてゆるめに拾う)
strong = (g > r + 40) & (g > b + 30)
if not strong.any(): sys.exit('長方形の中に緑の字が見つからない')
G = box[strong].mean(0)                                  # 字の緑の代表色
a = np.clip(((box - CREAM) @ (G - CREAM)) / ((G - CREAM) @ (G - CREAM)), 0, 1)   # クリームとの混ざり具合
new = CREAM + a[..., None] * (BROWN - CREAM)
box[green] = new[green]
im[y0:y1, x0:x1] = box
Image.fromarray(im.round().astype('uint8')).save(dst)
print('置き換えた画素: %d(字の緑の代表色 #%02X%02X%02X)' % (green.sum(), *G.round().astype(int)))
EOF
```
  (上の `900 250 1150 420` は例。実際の画像でカードの枠の内側の座標を目視で読み取って入れる。カードの下地が淡ティールの場合は使えない〈クリームとの混ざりを前提にしているため〉)
- [ ] 日本語テキスト(タイトル・カード・ラベル・ふきだしとも)が崩れていないか拡大して確認(「書」「言」「読」「効果」「係」の字形、小さい「ゃ」、「ストループ」の「ー」と「プ」の半濁点、濁点、
  かぎかっこの欠落、「!」「?」「…」の形、「口は1つ」の「1」)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「ちゃいろで書かれた「みどり」、色をすぐに言える? 読みなれた字が口をじゃまする「ストループ効果」」・48字〈空白除き47字〉。かぎかっこ2組。数字なし)
- [ ] カバーのタイトルが指定の6行で、上端・左端・右のパネルに接していないか、カードがパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「green」「brown」「Stroop」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **カードA・B: `check_cards.py` が「総合: PASS」か。字のならびが📎マーカーどおりか(目視)。カードBに意味と色が同じ語が1つも無いか(最重要)**
- [ ] **カバー・イラスト3: カードの「みどり」がダークブラウンか。緑の画素が無いか(最重要)**
- [ ] **イラスト3: 左=テラコッタの服=字を読む係=「みどり!」、右=ディープティールの服=色を言う係=「ちゃいろ…」か。頭の口が1つで、2本の矢印がそこで合わさるか(最重要)**
- [ ] **イラスト3: 頭が顔のパーツの無いシルエット(目・耳・髪・くちびる・脳が無い)で、左向きか。係が怖くないか(最重要)**
- [ ] 崩れが再生成でも直らない場合は、PIL で直す(カードA・Bは主案の作図スクリプト、カバー・イラスト3の緑の字は `recolor_green.py`、文字だけの崩れはクリームで塗りつぶして IPAPゴシックで書き直し)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内か。例外色のみどり `#1D7005` がカードA・Bの「色の名前の字」以外に使われていないか。
  マスタードイエロー(ポインセチアの例外色)・赤・ピンク・黄・青・黒・灰色・肌色が使われていないか
- [ ] 全画像共通: 写真風の人物・リアルな顔・脳・頭蓋骨・自転車・道・スポットライト・時計・ストップウォッチ・レモン・数字のカードなど、指定していないもの・怖い表現が無いか
- [ ] 本文にない具体的な数値・固有名詞(1935年・1886年・1990年・1991年・1964年・2019年・2.3秒・47秒・1.7倍・100個・8日間・400・7歳・86歳・1,945人・ストループ〈カバーのタイトルの中は除く〉・キャッテル・マクラウド・クライン・松本亜紀・
  アメリカ心理学会・干渉・自動的・逆ストループ・レモン・3と5の数字等)が画像内に紛れ込んでいないか確認(イラスト3の「口は1つ」の「1」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/stroop-koka.png` /
`illustrations/stroop-koka-01.png`(カードA〈字の意味と色がそろっているカード〉。PIL で作図)/
`illustrations/stroop-koka-02.png`(カードB〈字の意味と色がちがうカード〉。PIL で作図)/
`illustrations/stroop-koka-03.png`(頭の中の2人の係。字を読む係「みどり!」と色を言う係「ちゃいろ…」が、1つの口に向かう図)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/stroop-koka-01.png` … `articles/stroop-koka.md` 32行目の📎(「字ではなく、色を言ってみよう」節、「はじめは、カードAです。字の意味と、字の色がそろっています。」の直後)
- `illustrations/stroop-koka-02.png` … `articles/stroop-koka.md` 38行目の📎(同じ節、「字は読まずに、色だけを言ってくださいね。」の直後)
- `illustrations/stroop-koka-03.png` … `articles/stroop-koka.md` 62行目の📎(「頭の中で、2人が同時にしゃべりだす」節の末尾、「2人が同時にしゃべって、声が重なってしまうようなものです。」の直後)
