# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-22)の `articles/shimobashira.md` の行番号。整形後は `articles/shimobashira.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**本文での登場順に注意**: 本文では **イラスト2(`-02`、霜と霜柱の比較図)が先**(38行目)、**イラスト1(`-01`、土の断面の3コマ図)が後**(88行目)に出てくる。ファイル名は `writer` の📎マーカーのとおりにしてあり、入れ替えていない。この文書の見出しはファイル名の番号順(イラスト1 → イラスト2)に並べている。

**案件**: note ブランド「せんせいのふしぎノート」記事「霜柱は、なぜ地面から「生えて」くるの?」(`articles/shimobashira.md`)用イラスト一式
**確定タイトル**: 「霜柱は、なぜ地面から「生えて」くるの? 氷の柱は、てっぺんではなく、いちばん下で育っていた」(45字、空白を除くと44字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・温泉・ポインセチア・冬の野菜 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下・コマの指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・本数・コマの数など)はすべて英単語で書き**、
  アラビア数字は**イラスト1のラベル「0℃より温かい」の「0」**と色コードの中にしか出てこないようにしている。
  **カバーとイラスト2には数字を1つも描かない。**ラテン文字は1つも許可していない。
- **この記事は「霜柱の氷は、柱のてっぺんではなく、いちばん下(凍っていない土とのさかいめ)で凍り足され、上の部分と頭の土が押し上げられる」が主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を各確認ポイントに明記している(柱・印・土・矢印・点線・枠は長方形・多角形・線の組み合わせなので、座標計算と IPAゴシックで正確に描けるため)。
  1. **氷が柱のてっぺんで増える絵にしない(イラスト1)。**「伸びる柱」は、ふつう先が伸びる絵(植物の芽・つらら・石筍)に引っぱられやすい。
     本文56〜58行目「印が上へ持ち上がっていった」「もし氷が柱の上のほうでふえていたら、印の高さは変わりません。印が持ち上がったのは、印より下で氷がふえたからです」、
     64行目「いちばん下の、土とのさかいめで育っている」、76〜78行目「やってきた水は、氷の下側にくっついて凍ります」「氷が下に足されると、前にできた氷は上へ押し上げられます」のとおり、
     **印から上の部分(印〜頭の土)は3コマとも同じ高さ・同じ形のまま持ち上がり、のびるのは印より下の部分だけ**、と長さの比で固定した。
     柱の下の端(土とのさかいめ)は3コマとも同じ高さ。下記チェックリストの測定コマンドで、印の位置をピクセルで確かめる。
  2. **印が下がる・動かない絵にしない(イラスト1)。**印は左のコマでいちばん低く、右のコマでいちばん高い。さらに、左のコマの印の高さに**点線を3コマ通して**引き、
     「はじめの印の高さ」と添えて、印が点線より上へ持ち上がったことが一目で分かるようにした。
  3. **水の矢印の向きを逆にしない(イラスト1・2)。**霜柱の水の矢印は**土の中から始まり、柱のいちばん下(土とのさかいめ)で止まる**。
     下向きの矢印・空気から来る矢印・柱の中を上っててっぺんまで行く矢印(「てっぺんで凍る」と読める)は描かせない。
     イラスト2の霜の矢印は逆に**空気から、草の葉や地面の表面へ(下向き)**。左右で向きが逆になるのが正しい。
  4. **霜と霜柱を取り違えない(イラスト2)。**左=霜は「表面にくっついた小さな氷の結晶」で、矢印は空気から。右=霜柱は「土の上に立つ氷の柱+頭の土」で、矢印は土の中から。
     左のコマには柱を、右のコマには草・水蒸気の輪を描かない、と明記した。見出しと「材料:」の文の左右の取り違えも確認ポイントにしている。
  5. **霜柱をつらら(地面の上から垂れる氷柱)のように描かない(全画像)。**共通スタイルで「柱は土の上に立ち、下の端は平らで土に接し、上の端は平らで土をのせる。
     何かから垂れ下がらない。先のとがった・細くなる・しずくの垂れる端にしない」と固定し、つらら・雪を描かないと明記した。
  6. **毛細管現象だけで説明する絵にしない(イラスト1・2)。**本文104〜108行目で毛細管現象(タオル・細いすきま)の説明は出てくるが、112〜124行目で
     「毛細管現象だけでは説明しきれない、と考える研究者もいます」「くわしいしくみは、まだ研究のとちゅうです」「「毛細管現象で水が吸い上げられる」だけでは、話の一部です」としている。
     そこで水は**矢印だけ**で示し、細い管・ストロー・タオル・水がのぼる細いすきま・土の粒のすきまは描かない(共通スタイルで禁止)。土は粒を描かず、陰影色の一色にした。
  7. **数字・名前を描かせない。**生成AIは「霜柱の観察」に定規・目盛り・「10cm」を描き足しがちなので、定規・目盛り・温度計・数字を禁止している。
     描いてよい数字はイラスト1の「0℃」だけ(📎マーカーの「0℃より温かい」と本文72行目「0℃より温かいまま」)。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **イラスト1の印の色**: マーカーは「赤い印」だが、ブランドの4色パレットに赤は無いため**テラコッタオレンジ**にした。ラベルは「印」とし、「赤い」とは書かない(絵と文字が食い違わないように)。
    テラコッタと淡ティール(氷)は明るさの差が小さい(コントラスト比 1.24)ので、印には**太いダークブラウンのふち**をつけ、柱の左右に少しはみ出させて形で見分けられるようにした。
  - **イラスト1は、1コマに柱を1本だけ**描く。本文6行目は「細い氷の柱がびっしり」だが、何本も並べると印をつける柱が分からなくなり、印の高さもくらべにくいため。
  - **イラスト1に点線「はじめの/印の高さ」を足した**(上記の対策2。本文56行目「その印が上へ持ち上がっていった」を、点線との位置で見せるため)。
  - **イラスト1の「0℃より温かい・凍っていない」**は、ラベル「凍っていない土/0℃より温かい」にし、**土の帯のいちばん下(深いほう)**に置いた。
    本文72行目は「少し深いところの土は、0℃より温かいまま」で、柱のすぐ下の土まで0℃より温かいとは書いていないため。
  - **イラスト1の「凍り足されるところ」**は、マーカーどおりの言葉を2行(「凍り足される/ところ」)に分け、引き出し線を**柱の下の端と土のさかいめ**で止める。
  - **イラスト1の下のまとめの文は「印より下で氷がふえて、上の氷と土が押し上げられる」**(本文58行目「印より下で氷がふえた」、78行目「前にできた氷は上へ押し上げられます。頭にのっていた土も、いっしょに持ち上がります」)。
    本文82〜86行目のトランプのたとえは描かない(トランプの絵が入ると、氷の柱がカードの山に見えるため)。
  - **イラスト1・カバーに月・星・太陽を描かない。**「夜のはじめ/夜中/朝」はコマの上の文字だけで示す。「朝」に太陽を描くと、とけていく絵に見えやすいため。
    本文70行目「地面の熱が、空へにげていく」・72行目「下のほうからは、地面の中の熱」は、マーカーの範囲外なので熱の矢印は描かない(上の「冷たい空気」の文字だけ)。
  - **イラスト2の霜の色**: 本文20行目は「白い粉をふいたよう」だが、白はパレットに無いため、霜の結晶も霜柱と同じ**淡ティール+ダークブラウンの線**にした(「どちらも氷」で、ちがうのは材料、が見て分かるように)。ラベルに「白い」とは書かない。
  - **イラスト2の「水にならずに、直接氷の結晶としてくっつく」**は、本文26行目の言い方に合わせて「水にならずに、いきなり氷に」とした。「昇華」「凝華」の語は描かない
    (本文24〜28行目で、気象庁の資料は「昇華」、高校の教科書には「凝華」と区別するものもある、と両方を説明しており、図にどちらか一方だけを書くと本文とずれるため)。
  - **イラスト2の「目に見えない水蒸気」**は、見えないものを描くため**中が空っぽの点線の小さな輪**で表し、ラベルで「目に見えない」と書く。水のしずく・泡に見えないよう、塗りつぶしを禁止している。
  - **イラスト2の「氷の柱が上へ伸びる」**は、柱の右に**ダークブラウンの細い上向き矢印**と「上へのびる」で示す。水の矢印(ディープティール)とは色で区別する。
    柱のどこで氷がふえるか(いちばん下)は、本文ではこの📎より後(56〜64行目)で説明されるため、イラスト2では描き分けず、イラスト1で示す。
  - **イラスト2の材料のラベル**は、マーカーどおり「材料:空気の中の水蒸気」「材料:土の中の水」(コロンは本文のマーカーと同じ半角。全角で描かれても可)。
- **氷・霜・土・水・印・草の色の扱い(決定事項)**: ブランドの4色パレットに白・水色・緑・赤は無いため、新しい色を足さず、次のように置き換える。
  - **氷(霜柱の柱・霜の結晶)= 淡ティール `#92b5ab`+ダークブラウンの線**(霜柱の柱には、細い氷の集まりに見えるよう、クリームの細い縦線を2本)。白・水色・透明にしない。
  - **土(凍っていない土・柱の頭にのった土)= テラコッタの陰影色 `#bf673c`**。土の中に置く文字は、読みやすさのためクリームの小さな角丸の札の上にダークブラウンで書く。
  - **水が来る向き(霜柱の土の中の水・霜の水蒸気)= ディープティール `#3a6960` の矢印+細いクリームのふち**(ディープティールと陰影色は明るさの差が小さい〈コントラスト比 1.55〉ため、クリームのふちで土の上でも見えるようにした)。
  - **印(イラスト1)= テラコッタオレンジ `#e08454`+太いダークブラウンのふち**。
  - **空気 = クリーム**(背景と同じ)。**水蒸気 = 中が空の、点線の小さな輪(ダークブラウン)**(イラスト2の左だけ)。
  - **草(イラスト2の左だけ)= ディープティール**。緑・黄緑を使わない。
  - **カバーのパネルの中 = クリーム**(既存カバーの淡ティールのパネルにすると、淡ティールの氷の柱が背景にとけこむため)。パネルは太いダークブラウンの線で囲んで区別する。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネル(霜柱の断面)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・手・足・顔・目も含む)。本文4行目の「ザクザクと音がする」も、**足あと・靴・長ぐつ・踏まれた霜柱では描かない**。
  氷・土・草・印に顔を描かない(擬人化しない。科学の図として描く)。動物・虫も描かない。
- **怖い表現にしない。**本文154〜182行目の畑の被害(持ち上がった株・ちぎれた根)・道路のひび割れ(凍上災)・本文200行目の「すべる・転ぶ」は描かない。ひび割れ・注意の看板も描かない。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数字は、イラスト1の「0℃より温かい」の「0」だけ。
  「10cm」「1mm」「数mm」「数cm」「2015年」「1953年」「2014年」、定規・目盛り・温度計、
  人名・機関名・地名(中谷宇吉郎・堀口薫・千葉大学・北海道大学・低温科学研究所・気象庁・香港天文台・日本地球惑星科学連合・日本作物学会・国土交通省・紋別市・オホーツク海・関東・高尾山・東京)、
  「昇華」「凝華」「毛細管現象」「うすい水の膜」「アイスレンズ」「凍上」「凍上災」「関東ローム」「赤土」「電熱線」「舗装」「砂利」「シモバシラ(草の名前)」「アカクローバー」「高校生」「トランプ」「白い」「赤い」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景・空気=クリーム、氷(柱・霜の結晶)=淡ティール+ダークブラウンの線、土=陰影色、水が来る向きの矢印=ディープティール+クリームのふち、
  印=テラコッタ+太いダークブラウンのふち、草=ディープティール、水蒸気=点線の輪、線・文字=ダークブラウン。
  **黄色(マスタードイエロー `#E0B84C`)はポインセチアの記事だけの例外なので、この記事では使わない。**
  白・水色・空色・青・灰色・黒・緑・黄緑・赤・ピンク・黄色・紫・グラデーション・光のぼかし・霜の質感(ざらざらの白い粉)など新しい色は使わない。
- 雪・つらら・雨・雲・太陽・月・星・温度計・時計・カレンダー・定規・虫めがね・トランプ・道具・建物・柵・道路・作物・花・木・看板・地図・旗・ロゴなど、指定していないものは描かない。
  草はイラスト2の左のコマだけ、水蒸気の輪はイラスト2の左のコマの空気だけ、印はイラスト1だけ。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png`(500×500)をそのまま流用。作り直さない |
| 記事カバー(`covers/shimobashira.png`、1280×670) | ✅ 生成済み(2026-12-23)。画像編集なし(JPEG を PNG に変換、生成画像が1280×670)。タイトルは5行版で確定タイトルと一字一句一致(「?」は全角に見える)。右のパネルは霜柱の柱が並び、頭に土、下に土の帯。数字なし |
| 解説イラスト1(`illustrations/shimobashira-01.png`、土の断面を「夜のはじめ → 夜中 → 朝」の3コマで描き、柱のとちゅうの印が上がっていく様子と、下から水が集まる矢印を入れる図。本文では後に出る) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大し、その後 Opus QA 1回目の推奨で PIL 編集(下記)。上部に「霜柱は、いちばん下で育つ」、下部に「印より下で氷がふえて、上の氷と土が押し上げられる」。印の位置をコードで測定(1200×900): 柱の下の端は3コマとも y=623、「下の端→印」47/100/155px(左→右に長くなる)、「印→上の端」97/107/121px(差24px、目安27px以内)。→ Opus QA 1回目の推奨で PIL 編集(2026-12-23、`scratchpad/shimo/il1fix.py`): 夜中のコマで10px、朝のコマで23px、印より上の柱の行を抜いて頭の土と柱の上を下げ、「印→上の端」を 97/97/98px にそろえた(印・柱の下の端・ラベル・引き出し線は動かしていない)。チェックリストの測定コマンドはコマ2で印と下のラベルの札をまとめてしまったため、コマ2は印の列だけを切り出して測った。水の矢印は土の中から上へ向かい柱の下の端で止まる。「凍り足される/ところ」の引き出し線は柱の下の端を指す。「凍っていない土/0℃より温かい」は土の中。「はじめの印の高さ」の点線あり |
| 解説イラスト2(`illustrations/shimobashira-02.png`、霜と霜柱の比較図。左=霜〈空気の中の水蒸気から〉、右=霜柱〈土の中の水から〉。本文では先に出る) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集: ラベルの文字がほぼ黒(約1万画素)だったため、明るさ110未満の画素をダークブラウン `#483628` に寄せた(なじませの部分は明るさに応じて混ぜた)。左=霜(水蒸気の点線の丸から下向きの矢印、草と地面に氷の結晶、「水にならずに、いきなり氷に」)、右=霜柱(土の中から上向きの矢印が柱の下へ、「上へのびる」、頭にのった土)。草にしずくは無い。つららの形は無い |

PIL 編集に使ったスクリプト(`scratchpad/shimo/il1fix.py`。入力は生成画像を 1200×900 に拡大した `il1.png`):

```python
from PIL import Image
import numpy as np
a=np.asarray(Image.open('il1.png').convert('RGB')).copy()
def squeeze(x0,x1,ytop,ycut,d):
    bg=np.median(a[ytop-15:ytop-5,x0:x1].reshape(-1,3),0).astype('uint8')
    blk=a[ytop:ycut-d,x0:x1].copy()
    a[ytop+d:ycut,x0:x1]=blk
    a[ytop:ytop+d,x0:x1]=bg
squeeze(538,668,330,440,10)   # 夜中のコマ: 印より上の柱を10px詰めて頭の土を下げる
squeeze(926,1050,262,430,23)  # 朝のコマ: 23px
Image.fromarray(a).save('illustrations/shimobashira-01.png')
```


生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, sky blue, blue, gray, black, green, yellow-green, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Soil is always flat shadow tone (#bf673c), including the soil lifted on top of ice columns. All ice, both the ice columns of needle ice and tiny frost crystals, is always flat light teal (#92b5ab) with a dark brown outline, never white, light blue or transparent; each ice column has two thin straight vertical cream lines inside. Arrows that show where the water for the ice comes from, only where this prompt asks for them, are always deep teal (#3a6960) arrows with a thin cream border. Water is shown only by these arrows: there are no water drops, puddles or dew drops anywhere. Invisible water vapor in the air, only where this prompt asks for it, is drawn as tiny hollow rings with a thin dotted dark brown outline and nothing inside; they are not drops, not bubbles and not snowflakes. A mark on an ice column, only where this prompt asks for it, is always a flat terracotta orange (#e08454) band with a thick dark brown outline. Grass, only where this prompt asks for it, is flat deep teal, never green. Every ice column of needle ice stands on the soil and rises straight up from it: its bottom is flat and rests directly on the top edge of the soil, and its top is flat and carries a small layer of soil. An ice column never hangs down from anything, never has a pointed, tapering or dripping end, and never looks like an icicle. Never draw tubes, straws, pipes, glass tubes, towels, cups of water, or narrow channels or gaps with water climbing inside them, and never draw the soil as visible grains with gaps between them: the soil is one flat color. Never give the ice, the soil, the grass, a mark or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, feet, faces or human bodies, and do not draw footprints, shoes, boots, animals or insects anywhere in the image. The mood is calm, gentle and quiet, suitable for children, and nothing should look scary or dangerous: no cracks, no broken roads, no damaged or uprooted plants and no warning signs. Do not draw icicles, snow, snowflakes, snow piles, rain, clouds, the Sun, the Moon, stars, thermometers, clocks, calendars, rulers, measuring scales, magnifying glasses, playing cards, tools, buildings, fences, roads, crops, flowers, trees, signs, maps, flags, logos, or anything else that this prompt does not ask for.
```

色の使い分け(3枚で統一): 背景・空気=クリーム、カバーのパネルの中=クリーム(太いダークブラウンの線で囲む)、土=陰影色(土の中の文字はクリームの角丸の札)、
氷(霜柱の柱・霜の結晶)=淡ティール+ダークブラウンの線(柱の中にクリームの細い縦線2本)、柱の頭の土=陰影色+ダークブラウンの線、
水が来る向きの矢印=ディープティール+細いクリームのふち、印=テラコッタ+太いダークブラウンのふち、水蒸気=中が空の点線の輪(ダークブラウン)、草=ディープティール、
コマの間の矢印・「上へのびる」の矢印・点線・引き出し線・枠=ダークブラウン、文字=ダークブラウン。

---

## 1. 記事カバー(`covers/shimobashira.png`, 1280×670)

本文冒頭のフック(冬の寒い朝、土の上に細い氷の柱がびっしり並び、柱の頭に土がちょこんとのっている。まるで地面から生えてきたよう。本文4〜12行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側にクリームのパネルと、土の断面の上に立つ霜柱の列(頭に土をのせる)**の左右レイアウトにする
(既存カバーと同じ)。

**注意**:
- 霜柱は**土の上に立ち、上へ伸びる柱**で、頭に土の層をのせる。つらら・垂れ下がる氷・とがった先にしない。氷は淡ティール(白・水色にしない)。
- 印・矢印・ラベル・水蒸気の輪・草はカバーには描かない(仕組みはイラスト1・2で示す)。月・星・雪も描かない。
- 人物・足あと・靴・手・顔・動物は描かない。タイトル以外の文字・数字は入れない(カバーには数字が1つも無い)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a plain cream fill and a thick dark brown outline, like a window showing a cut through the ground on a cold winter morning. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, the lower two fifths are soil: one flat shadow-tone (#bf673c) band with a straight horizontal top edge drawn as a dark brown line, filling the panel from side to side and down to the panel's bottom, staying inside the panel's rounded outline. This is the ground cut open so that we can see into it. Standing on the top edge of the soil, in the middle of the panel, draw one row of about seven ice columns side by side, close together with only very thin cream gaps between them, together about two thirds of the panel's width wide. Each column is a tall, narrow, flat light teal (#92b5ab) rectangle with a dark brown outline and two thin straight vertical cream lines inside, with a flat bottom standing directly on the top edge of the soil, about one third of the panel's height tall; neighbouring columns differ only slightly in height. On the flat tops of the columns rests one thin, slightly bumpy layer of soil pieces in the shadow tone with a dark brown outline, like a lid that the columns have lifted up; it covers the tops of all the columns and does not hang down their sides. The columns rise upward from the soil; nothing hangs down, and no column has a pointed, tapering or dripping end. Above the columns is plain cream air. Do not draw anything else in the panel: no grass, no plants, no frost crystals, no snow, no icicles, no Moon, no stars, no footprints, no shoes, no arrows, no marks and no labels.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
霜柱は、なぜ地面から
「生えて」くるの?
氷の柱は、
てっぺんではなく、
いちばん下で育っていた
The full title is 「霜柱は、なぜ地面から「生えて」くるの? 氷の柱は、てっぺんではなく、いちばん下で育っていた」 and every character must match it exactly, with no characters added, removed or changed. The second line contains one pair of Japanese corner brackets 「」 around 生えて, and both brackets must be drawn. The kanji 霜 has many strokes; draw it carefully and correctly, with the rain radical on top, and draw 柱 and 育 correctly. In the fourth line, the third character is ぺ with the small circle mark, not べ, and the second character is a small っ. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest line, the fifth line with eleven characters, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the soil, the ice columns and the soil on top of them must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, sky blue, blue, gray, black, green, yellow-green, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Soil is always flat shadow tone (#bf673c), including the soil lifted on top of ice columns. All ice, both the ice columns of needle ice and tiny frost crystals, is always flat light teal (#92b5ab) with a dark brown outline, never white, light blue or transparent; each ice column has two thin straight vertical cream lines inside. Arrows that show where the water for the ice comes from, only where this prompt asks for them, are always deep teal (#3a6960) arrows with a thin cream border. Water is shown only by these arrows: there are no water drops, puddles or dew drops anywhere. Invisible water vapor in the air, only where this prompt asks for it, is drawn as tiny hollow rings with a thin dotted dark brown outline and nothing inside; they are not drops, not bubbles and not snowflakes. A mark on an ice column, only where this prompt asks for it, is always a flat terracotta orange (#e08454) band with a thick dark brown outline. Grass, only where this prompt asks for it, is flat deep teal, never green. Every ice column of needle ice stands on the soil and rises straight up from it: its bottom is flat and rests directly on the top edge of the soil, and its top is flat and carries a small layer of soil. An ice column never hangs down from anything, never has a pointed, tapering or dripping end, and never looks like an icicle. Never draw tubes, straws, pipes, glass tubes, towels, cups of water, or narrow channels or gaps with water climbing inside them, and never draw the soil as visible grains with gaps between them: the soil is one flat color. Never give the ice, the soil, the grass, a mark or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, feet, faces or human bodies, and do not draw footprints, shoes, boots, animals or insects anywhere in the image. The mood is calm, gentle and quiet, suitable for children, and nothing should look scary or dangerous: no cracks, no broken roads, no damaged or uprooted plants and no warning signs. Do not draw icicles, snow, snowflakes, snow piles, rain, clouds, the Sun, the Moon, stars, thermometers, clocks, calendars, rulers, measuring scales, magnifying glasses, playing cards, tools, buildings, fences, roads, crops, flowers, trees, signs, maps, flags, logos, or anything else that this prompt does not ask for. In this image, the only ice is the row of ice columns in the panel, and there is no grass, no frost crystals, no water vapor rings, no arrows, no mark and no labels.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(霜柱は、なぜ地面から/「生えて」くるの?/氷の柱は、/てっぺんではなく、/いちばん下で育っていた)で、文字が窮屈になっていないか。
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。特に「霜」(雨かんむり+相)が「箱」「霧」「雪」「想」に、「柱」が「住」「注」「桂」に、「育」が「肓」「有」に化けていないか、
  「生えて」のかぎかっこ「」の欠落・片方だけ、「てっぺん」の「ぺ」が「べ」「へ」に・小さい「っ」が大きい「つ」に、「なぜ」「ではなく」「いちばん」の濁点の欠落に注意。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。数字が1つも無いか。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。土・柱・頭の土がパネルからはみ出していないか。
- **霜柱の形(最重要)**: 柱が**土の上に立って上へ伸び**、下の端が平らで土に接し、**頭に土の層**がのっているか。上から垂れ下がるつらら・先のとがった氷・しずくの垂れる氷になっていたら不採用。
  頭の土が柱の横に垂れていないか、柱が土にうまって見えなくなっていないか。
- **配色(最重要)**: 柱が淡ティール(白・水色・透明になっていないか)、土が陰影色、パネルの中がクリームか。下記チェックリストの色チェックのコマンドでも確かめる。
- 足あと・靴・人物・手・顔・草・雪・つらら・月・星・矢印・印・ラベルが描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- 配色がパレットから外れていて再生成でも直らない場合は、まず色ずれを PIL で置き換える
  (白・水色系の画素を淡ティールかクリームに寄せる。線が消えないよう、ダークブラウンに近い画素は変えない)。
  **柱の形(つらら・垂れ下がり)が再生成でも直らない場合は、パネルの中を PIL で作図し直す**(土=長方形、柱=細長い長方形+クリームの縦線2本、頭の土=多角形の並びで、座標計算で正確に描ける)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉。「霜」「柱」「育」のグリフがあることも確認済み)。

---

## 2. 解説イラスト1: 霜柱は、いちばん下で育つ(土の断面の3コマ)(`illustrations/shimobashira-01.png`)

**本文では後に出る図**(本文ではイラスト2のあとに出てくる)。

本文該当箇所: 88行目の📎(「氷は、下で「凍り足されて」いる」節の、トランプのたとえ「霜柱の頭の土も、同じように持ち上げられているのです。」の直後)。マーカーの文言:
「土の断面図を「夜のはじめ → 夜中 → 朝」の3コマで並べる。上=冷たい空気、地面の表面に氷の柱、柱の頭に土。柱のいちばん下〈凍っていない土とのさかいめ〉が「凍り足されるところ」で、その下の土から水が矢印で集まってくる。いちばん下の土は「0℃より温かい・凍っていない」。柱のとちゅうにつけた赤い印が、コマが進むにつれて上へ持ち上がっていく」

本文との対応:
- 伸びているとちゅうの霜柱に印をつけると、その印が上へ持ち上がっていった(本文56行目)。もし氷が柱の上のほうでふえていたら、印の高さは変わらない。印が持ち上がったのは、印より下で氷がふえたから(本文58行目)。
- 霜柱には根のような部分がなく、凍っていない土の表面から伸びていた(本文62行目)。霜柱は、いちばん下の、土とのさかいめで育っている(本文64行目)。
- よく晴れた寒い夜、地面は表面から冷えていく(本文70行目)。少し深いところの土は、0℃より温かいまま(本文72行目)。
- 表面に近いところで土の中の水が凍りはじめ、最初の氷ができる(本文74行目)。その氷のすぐ下に、まわりの凍っていない土から水が引き寄せられ、氷の下側にくっついて凍る(本文76行目)。
- 氷が下に足されると、前にできた氷は上へ押し上げられ、頭にのっていた土もいっしょに持ち上がる。冷えこみが続くあいだ、これがずっと続く〈整形前の本文の言い方。今の本文は「冷えこみが続き、下から水がとどくあいだ、これがくり返されます」〉(本文78〜80行目)。
- 水を引き寄せるしくみは研究のとちゅう(本文100〜126行目)。→ 水は矢印だけで示し、細い管・すきまを描かない。
- 本文82〜86行目のトランプのたとえ、90〜94行目の電熱線の実験、98行目の「凍るとかさがふえる」は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **氷がふえる場所(最重要)**: 印から上の部分(印の上の端〜頭の土の下)は**3コマとも同じ高さ**(コマの高さの十分の一ほど)。のびるのは**印より下の部分だけ**
  (左のコマでコマの高さの二十分の一ほど → まん中のコマで六分の一ほど → 右のコマで十分の三ほど)。柱のてっぺん・頭の土の上に氷を足さない。
- **柱の下の端(最重要)**: 3コマとも**同じ高さ**(土の帯の上の線)で、土に接している。土の帯は動かない。
- **印の動き(最重要)**: 印は左のコマ → まん中 → 右のコマの順に**高くなる**。左のコマの印の高さに、3コマを通る点線を1本引く(まん中・右のコマでは、点線は柱の印より下を横切る)。
- **水の矢印の向き(最重要)**: 各コマの土の中に、ディープティールの矢印3本(左下から・真下から・右下から)。どれも**上向きで、柱の下の端(土とのさかいめ)で止まる**。
  柱の中に入る矢印・柱の横を上る矢印・下向きの矢印・空気の中の矢印は描かない。
- **つららにしない(最重要)**: 柱は土の上に立ち、頭に土をのせる。垂れ下がる形・とがった先にしない。
- 「凍っていない土/0℃より温かい」は土の帯の**いちばん下**(深いほう)に置く。
- 3コマの順番は左から「夜のはじめ」「夜中」「朝」。柱は左ほど短く、右ほど長い。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, in three frames from left to right, how one column of needle ice grows during one cold night, seen as a cut straight down through the ground. It is not a technical chart: there are no axes, no grids, no rulers, no scales, no tick marks and no step numbers, and the only number in the image is the zero in the label listed at the end of this prompt.

At the very top of the image, centered, write 「霜柱は、いちばん下で育つ」 in bold dark brown.

Below the title, draw three frames of exactly the same size side by side in one row, a left frame, a middle frame and a right frame, with small equal gaps between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about three tenths of the image width wide and about three fifths of the image height tall, with a cream fill and a dark brown outline. Just above the frames, write 「夜のはじめ」 in bold centered above the left frame, 「夜中」 in bold centered above the middle frame, and 「朝」 in bold centered above the right frame. In the gap between the left frame and the middle frame, and in the gap between the middle frame and the right frame, draw one thick dark brown arrow pointing right, placed in the upper part of the gap, at about one quarter of the frame's height below the top of the frames.

In every frame, the bottom part, about seven twentieths of the frame's height, is soil: one flat shadow-tone (#bf673c) band with a straight horizontal top edge drawn as a dark brown line, from the left side of the frame to the right side, staying inside the frame's rounded outline. The top edge of the soil is at exactly the same height in all three frames. The soil does not move. Above the soil is plain cream air.

In every frame, exactly one ice column stands in the middle of the frame on the top edge of the soil, at the same horizontal position in all three frames. The column is a flat light teal (#92b5ab) rectangle with a dark brown outline and two thin straight vertical cream lines inside, about one sixth of the frame's width wide, the same width in all three frames, with a flat bottom resting directly on the top edge of the soil. On its flat top rests one small lump of soil in the shadow tone with a dark brown outline, a little wider than the column, with a slightly bumpy top; this lump has the same size and shape in all three frames. Across each column there is exactly one mark: a flat terracotta orange (#e08454) band with a thick dark brown outline that goes straight across the column and sticks out a little on both sides, about one quarter as tall as the column is wide.

The heights in the three frames follow one strict rule. The part of the column above the mark, from the top of the mark up to the lump of soil, is exactly the same height in all three frames, about one tenth of the frame's height: this upper part, the mark and the lump of soil move up together as one piece, without changing. Only the part of the column below the mark, from the top edge of the soil up to the bottom of the mark, gets longer: in the left frame it is short, about one twentieth of the frame's height; in the middle frame it is about one sixth of the frame's height; in the right frame it is about three tenths of the frame's height. So the column is short in the left frame, taller in the middle frame and tallest in the right frame; the mark is low in the left frame, higher in the middle frame and highest in the right frame; and the lump of soil on top rises by exactly the same amount as the mark. The bottom of the column always stays on the soil at the same height. Nothing is added to the top of the column: there is no extra ice, no growing tip and no arrow at the top of any column.

Draw one thin dashed dark brown horizontal line that runs straight across all three frames and the two gaps between them, at exactly the height of the middle of the mark in the left frame. In the middle frame and the right frame, this dashed line crosses the column below its mark, so it is easy to see that the mark has moved up above the dashed line. The arrows between the frames are well above the dashed line.

In every frame, inside the soil, draw exactly three deep teal (#3a6960) arrows with a thin cream border: one starts deep in the soil at the lower left of the column, one starts deep in the soil straight below the column, and one starts deep in the soil at the lower right of the column. All three point upward and toward the column, and each arrowhead ends exactly touching the bottom of the column, where the column stands on the soil, so that the three arrows gather at the bottom of the column. The arrows stop at the bottom of the column: no arrow enters the column, no arrow runs up the side of the column, no arrow reaches the mark or the top of the column, no arrow points down or away from the column, and there are no arrows in the air. The three arrows look the same in all three frames.

Labels in the left frame, each with one thin straight dark brown leader line where one is mentioned: in the upper part of the air, write 「冷たい空気」 in bold, with no leader line. To the left of the column, a little above the dashed line, write 「印」 in bold, with a leader line that ends on the mark. To the right of the column, write 「頭にのった土」, with a leader line that ends on the lump of soil on top of the column.

Labels in the middle frame: to the left of the column, at the height of the part of the column above the mark, write 「氷の柱」, with a leader line that ends on the column. To the right of the column, a little above the dashed line, write 「凍り足される」 on one line and 「ところ」 on the next line, in bold, with a leader line that goes down to the left and ends exactly at the bottom right corner of the column, where the column meets the soil. In the soil, at the lower left of the column, write 「水が集まる」 on a small cream rounded-rectangle label box with a dark brown outline, with a leader line that ends on the left arrow. At the very bottom of the soil, centered in the frame and below the starting points of the arrows, write 「凍っていない土」 on one line and 「0℃より温かい」 on the next line, on one small cream rounded-rectangle label box with a dark brown outline. The label boxes do not cover the arrowheads or the column.

Labels in the right frame: to the left of the column, at about the height of the mark, write 「印が」 on one line and 「持ち上がる」 on the next line, in bold, with a leader line that ends on the mark. To the right of the column, just above the dashed line, write 「はじめの」 on one line and 「印の高さ」 on the next line, in small text, with a short leader line that ends on the dashed line.

Below the three frames, centered across the whole image, write 「印より下で氷がふえて、上の氷と土が押し上げられる」 in bold.

Keep a clear empty margin above the title, below the bottom sentence and at the left and right edges, about one twentieth of the image height, so that no text, frame, column or arrow touches or is cut off by the edges. Labels must not overlap the columns, the marks, the lumps of soil or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, sky blue, blue, gray, black, green, yellow-green, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Soil is always flat shadow tone (#bf673c), including the soil lifted on top of ice columns. All ice, both the ice columns of needle ice and tiny frost crystals, is always flat light teal (#92b5ab) with a dark brown outline, never white, light blue or transparent; each ice column has two thin straight vertical cream lines inside. Arrows that show where the water for the ice comes from, only where this prompt asks for them, are always deep teal (#3a6960) arrows with a thin cream border. Water is shown only by these arrows: there are no water drops, puddles or dew drops anywhere. Invisible water vapor in the air, only where this prompt asks for it, is drawn as tiny hollow rings with a thin dotted dark brown outline and nothing inside; they are not drops, not bubbles and not snowflakes. A mark on an ice column, only where this prompt asks for it, is always a flat terracotta orange (#e08454) band with a thick dark brown outline. Grass, only where this prompt asks for it, is flat deep teal, never green. Every ice column of needle ice stands on the soil and rises straight up from it: its bottom is flat and rests directly on the top edge of the soil, and its top is flat and carries a small layer of soil. An ice column never hangs down from anything, never has a pointed, tapering or dripping end, and never looks like an icicle. Never draw tubes, straws, pipes, glass tubes, towels, cups of water, or narrow channels or gaps with water climbing inside them, and never draw the soil as visible grains with gaps between them: the soil is one flat color. Never give the ice, the soil, the grass, a mark or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, feet, faces or human bodies, and do not draw footprints, shoes, boots, animals or insects anywhere in the image. The mood is calm, gentle and quiet, suitable for children, and nothing should look scary or dangerous: no cracks, no broken roads, no damaged or uprooted plants and no warning signs. Do not draw icicles, snow, snowflakes, snow piles, rain, clouds, the Sun, the Moon, stars, thermometers, clocks, calendars, rulers, measuring scales, magnifying glasses, playing cards, tools, buildings, fences, roads, crops, flowers, trees, signs, maps, flags, logos, or anything else that this prompt does not ask for. In this image, there is no grass, there are no frost crystals and no water vapor rings, the only ice is the one ice column in each frame, the only terracotta orange is the one mark on each column, and the deep teal arrows are only in the soil.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「霜柱は、いちばん下で育つ」「夜のはじめ」「夜中」「朝」「冷たい空気」「印」「頭にのった土」「氷の柱」「凍り足される」「ところ」「水が集まる」「凍っていない土」「0℃より温かい」「印が」「持ち上がる」「はじめの」「印の高さ」「印より下で氷がふえて、上の氷と土が押し上げられる」. The only number allowed is the single zero in 0℃より温かい, and ℃ is the one degree Celsius sign. Do not draw any other numbers, temperatures, lengths, times, step numbers, circled numbers, units, other text, letters, English words, chemical names, symbols used as text or color codes anywhere in the image. The arrows, the dashed line, the label boxes and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **氷がふえる場所(最重要)**: 印から上の部分(印〜頭の土)の高さが**3コマでほぼ同じ**で、のびているのが**印より下の部分**か。
  下記チェックリストの測定コマンドで、各コマの「下の端→印」と「印→上の端」をピクセルで測る。「印→上の端」がコマごとに長くなり、「下の端→印」が変わらない図は、
  **氷がてっぺんでふえている絵**なので不採用(本文58行目「印が持ち上がったのは、印より下で氷がふえたから」と正反対)。柱の先がとがっている・頭の土の上に氷がのっている、も不採用。
- **印の動き(最重要)**: 印が左のコマ → まん中 → 右のコマの順に**上がっている**か。印が下がる・3コマで同じ高さ、は不採用。まん中と右のコマの印が**点線より上**にあるか。
  点線が左のコマの印の高さを通り、3コマをまっすぐ横切っているか。
- **柱の下の端(最重要)**: 柱の下の端(土とのさかいめ)が3コマとも同じ高さで、土の上の線に接しているか。柱が土の中から生えている(土の線より下まで柱が続く)・宙に浮いている、になっていないか。
  土の上の線の高さが3コマでそろっているか。
- **水の矢印の向き(最重要)**: 各コマの土の中のディープティールの矢印が**上向きで、柱の下の端で止まっている**か。下向き・柱から外へ出る・柱の中や横を上って印やてっぺんまで行く・空気の中にある矢印が1本でもあれば不採用
  (てっぺんへ行く矢印は「てっぺんで凍る」と読めるため)。矢印が細い管・すきまの中を通る絵(毛細管の図)になっていないか。
- **つららにしない(最重要)**: 柱が土の上に立ち、頭に土をのせているか。上から垂れ下がる・先がとがる・しずくが垂れる形になっていないか。
- **ラベルの対応(最重要)**: 「凍り足される/ところ」の線が**柱の下の端と土のさかいめ**を指しているか(柱のてっぺん・印を指していたら不採用)。
  「印」「印が/持ち上がる」→印、「頭にのった土」→頭の土、「氷の柱」→柱、「水が集まる」→矢印、「はじめの/印の高さ」→点線。
  「凍っていない土/0℃より温かい」が土の帯の**いちばん下**にあるか(柱のすぐ下を指していないか)。
- コマの順番が左から「夜のはじめ」「夜中」「朝」で、柱が左ほど短く右ほど長いか。コマの間の矢印が右向きか。
- 文字(霜柱/育つ/夜のはじめ/夜中/朝/冷たい空気/印/頭にのった土/氷の柱/凍り足される/ところ/水が集まる/凍っていない土/0℃より温かい/持ち上がる/はじめの/印の高さ/まとめの文)が崩れていないか
  (「霜」が「箱」「霧」に、「凍」が「陳」「東」に、「印」が「卯」「叩」に、「育」「頭」「集」「押」の字形、「ば」「ど」「が」の濁点、「っ」の小ささ、「℃」が「°C」「C」「度」になっていないか、「0」が「O」「○」になっていないかに注意)、端で切れていないか。
  「0」以外の数字・英字・色コード・「赤い」「毛細管」「トランプ」の文字が紛れ込んでいないか。
- 配色: 柱が淡ティール(白・水色になっていないか)、印がテラコッタ(赤になっていないか)、土が陰影色、矢印がディープティールか。
- 月・星・太陽・雪・つらら・温度計・定規・トランプ・人物・足あと・顔(柱や印に目や口)が描かれていないか。
- **氷がふえる場所・印の動き・柱の下の端・矢印の向き・つららのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (枠=角丸の四角、土=長方形、柱=長方形+クリームの縦線、印=長方形、頭の土=多角形、点線=短い線の並び、矢印=線と三角形で、座標計算で正確に描ける。
  1200×900 のときの目安: 枠は幅340・高さ540で x=40/430/820、y=150〜690。土の上の線は y=501(3コマ共通)。柱は幅57で枠の中央。
  印より下の長さは 27/90/162 ピクセル、印の厚さは16ピクセル、印より上は54ピクセル(3コマ共通)、頭の土は高さ27ピクセル。点線は y=466〈左のコマの印の中央〉。
  文字は IPAゴシックで描く。IPAGothic に「霜」「柱」「育」「凍」「足」「印」「朝」「頭」「集」「押」「℃」のグリフがあることは確認済み)。
  文字だけの崩れは、その部分をクリーム(土の中は札のクリーム)で塗りつぶして IPAゴシックで書き直す。

---

## 3. 解説イラスト2: 霜と霜柱は、別のもの(`illustrations/shimobashira-02.png`)

**本文では先に出る図**(本文ではイラスト1より前に出てくる)。

本文該当箇所: 38行目の📎(「霜と霜柱は、別のもの」節の末尾、「霜は空気から、霜柱は土から。名前はにていても、生まれる場所がちがいます。」の直後)。マーカーの文言:
「霜と霜柱のちがいの比較図。左=霜〈空気中の目に見えない水蒸気が、冷えた草の葉や地面に、水にならずに直接氷の結晶としてくっつく。矢印は空気から物の表面へ〉。右=霜柱〈土の中の水が地面の近くで凍り、下から水が送られて氷の柱が上へ伸びる。柱の頭に土がのっている。矢印は土の中から上へ〉。左右に「材料:空気の中の水蒸気」「材料:土の中の水」と書く」

本文との対応:
- 寒い朝、車の窓や草の葉が、白い粉をふいたようになっている。あれが霜(本文20行目)。
- 霜の材料は空気の中の水蒸気。水蒸気は水が気体になったもので、目には見えない(本文22行目)。霜は、水蒸気が「昇華」して地面や物にくっついた氷の結晶(本文24行目)。
  昇華は、気体が液体の水にならずに、いきなり氷になること(本文26行目)。高校の教科書には「凝華」と書くものもある(本文28行目)。
- 霜柱は「土の中の水分がこおってできたもの」。材料は、空気ではなく、土の中の水(本文32〜34行目)。
- 霜は空気から、霜柱は土から。生まれる場所がちがう(本文36行目)。
- 霜柱の柱の頭には土がちょこんとのっている(本文6行目)。
- 本文26行目の階段のたとえ、20行目の車の窓は描かない(車を描くと図が混み合い、草の葉と地面だけでマーカーの内容を示せるため)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **左右の取り違え(最重要)**: 左=霜(小さな氷の結晶が草の葉・地面の**表面**にくっつく)、右=霜柱(土の上に立つ氷の柱+頭の土)。見出し「霜(しも)」「霜柱(しもばしら)」と、
  下の「材料:空気の中の水蒸気」「材料:土の中の水」の左右が、絵と合っていること。左に柱を、右に草・水蒸気の輪を描かない。
- **矢印の向き(最重要)**: 左=**空気の中(水蒸気の輪のあたり)から下へ、草の葉・地面の表面の結晶で止まる**。土の中から出る矢印は無い。
  右=**土の中から上へ、柱の下の端(土とのさかいめ)で止まる**。空気の中の矢印・柱の中を上る矢印・下向きの矢印は無い。
- **霜を液体の水に描かない(最重要)**: 草の葉にしずく・露を描かない(「水にならずに」と食い違う)。水蒸気の輪は中が空の点線で、塗りつぶさない。
- **霜の結晶は小さく、表面だけ**: 草の葉のふちと地面の上の線に沿って並ぶ小さなとげとげの結晶。柱のように立ち上がらせない。土の中に氷を描かない。
- **霜柱をつららにしない(最重要)**: 柱は土の上に立ち、頭に土をのせる。垂れ下がる形・とがった先にしない。
- 霜柱の柱の「上へのびる」は、柱の右のダークブラウンの細い矢印で示す(水の矢印と色で区別)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children comparing frost and needle ice, two kinds of ice with similar Japanese names that are made from different water: frost comes from the air, and needle ice comes from the soil. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「霜と霜柱は、別のもの」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about three fifths of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「霜(しも)」 in large bold text. Just above the right frame, centered on it, write 「霜柱(しもばしら)」 in large bold text.

The left frame shows frost. The bottom quarter of the left frame is soil: one flat shadow-tone (#bf673c) band with a straight horizontal top edge drawn as a dark brown line, staying inside the frame's rounded outline. On the top edge of the soil stand two small tufts of grass, one near the left side of the frame and one near the right side, each made of four narrow, pointed, flat deep teal (#3a6960) blades about one quarter of the frame's height tall. Along the upper edges of every grass blade and all along the top edge of the soil between the tufts, draw many tiny light teal (#92b5ab) ice crystals with a dark brown outline, each a tiny spiky crystal like a little needle or a little feather, sitting on the outside of the surface like a thin coat. The crystals are very small, much smaller than a grass blade is wide; they stay on the surfaces and do not stand up as columns. There is no ice inside the soil and there are no ice columns in this frame. There are no water drops or dew drops on the grass. The upper part of the left frame is air. In the air, spread out in the upper half of the frame, draw about ten tiny hollow rings with a thin dotted dark brown outline and nothing inside: this is the invisible water vapor. Draw exactly three deep teal arrows with a thin cream border that start in the air among the rings and point downward: one ends touching the crystals on the tips of the left tuft, one ends touching the crystals on the top edge of the soil in the middle of the frame, and one ends touching the crystals on the tips of the right tuft. These arrows go from the air to the surfaces; no arrow starts in the soil and no arrow points up.

Labels in the left frame, each with one thin straight dark brown leader line where one is mentioned: in the upper part of the frame, write 「目に見えない水蒸気」, with a leader line that ends on one of the hollow rings. In the middle of the frame, between the rings and the grass and between the arrows, without touching them, write 「水にならずに、いきなり氷に」 in bold, with no leader line. Just above the right tuft, to its left, write 「氷の結晶」, with a short leader line that ends on the crystals on a blade of the right tuft. Below the left frame, centered on it, write 「材料:空気の中の水蒸気」 in bold.

The right frame shows needle ice. The bottom two fifths of the right frame are soil: one flat shadow-tone band with a straight horizontal top edge drawn as a dark brown line, staying inside the frame's rounded outline. There is no grass in this frame and there are no vapor rings in this frame. Standing on the top edge of the soil, in the middle of the frame, draw one row of exactly five ice columns side by side, close together with only very thin cream gaps between them, together about two fifths of the frame's width wide. Each column is a tall, narrow, flat light teal rectangle with a dark brown outline and two thin straight vertical cream lines inside, with a flat bottom resting directly on the top edge of the soil, about one third of the frame's height tall; all five columns are about the same height. On the flat tops of the columns rests one thin, slightly bumpy layer of soil pieces in the shadow tone with a dark brown outline, covering the tops of all five columns and not hanging down their sides. Above it is plain cream air.

In the soil of the right frame, draw exactly three deep teal arrows with a thin cream border that start deep in the soil and point upward: one ends touching the bottom of the leftmost column, one ends touching the bottom of the middle column, and one ends touching the bottom of the rightmost column, each exactly where the column stands on the soil. The arrows stop at the bottom of the columns: no arrow enters a column, runs up a column, or reaches the top of a column or the soil on top; no arrow points down; and there are no deep teal arrows in the air of this frame. To the right of the row of columns, not touching them, draw one thin dark brown arrow pointing straight up, starting at the height of the top edge of the soil and ending at the height of the soil layer on top of the columns, and write 「上へのびる」 to the right of this arrow.

Labels in the right frame, each with one thin straight dark brown leader line: above the columns, at the upper left, write 「頭にのった土」, with a leader line that ends on the soil layer on top of the columns. To the left of the columns, at about half their height, write 「氷の柱」, with a leader line that ends on the leftmost column. In the soil, at the lower left, write 「土の中の水」 on a small cream rounded-rectangle label box with a dark brown outline, with a leader line that ends on the left arrow; the label box does not cover any arrowhead. Below the right frame, centered on it, write 「材料:土の中の水」 in bold.

Keep a clear empty margin above the title, below the bottom texts and at the left and right edges, about one twentieth of the image height, so that no text, frame, column or arrow touches or is cut off by the edges. Labels must not overlap the grass, the crystals, the rings, the columns, the soil layer on top or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as white, light blue, sky blue, blue, gray, black, green, yellow-green, red, pink, yellow or purple, and do not use gradients, glows, sparkles, frost textures, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Soil is always flat shadow tone (#bf673c), including the soil lifted on top of ice columns. All ice, both the ice columns of needle ice and tiny frost crystals, is always flat light teal (#92b5ab) with a dark brown outline, never white, light blue or transparent; each ice column has two thin straight vertical cream lines inside. Arrows that show where the water for the ice comes from, only where this prompt asks for them, are always deep teal (#3a6960) arrows with a thin cream border. Water is shown only by these arrows: there are no water drops, puddles or dew drops anywhere. Invisible water vapor in the air, only where this prompt asks for it, is drawn as tiny hollow rings with a thin dotted dark brown outline and nothing inside; they are not drops, not bubbles and not snowflakes. A mark on an ice column, only where this prompt asks for it, is always a flat terracotta orange (#e08454) band with a thick dark brown outline. Grass, only where this prompt asks for it, is flat deep teal, never green. Every ice column of needle ice stands on the soil and rises straight up from it: its bottom is flat and rests directly on the top edge of the soil, and its top is flat and carries a small layer of soil. An ice column never hangs down from anything, never has a pointed, tapering or dripping end, and never looks like an icicle. Never draw tubes, straws, pipes, glass tubes, towels, cups of water, or narrow channels or gaps with water climbing inside them, and never draw the soil as visible grains with gaps between them: the soil is one flat color. Never give the ice, the soil, the grass, a mark or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, feet, faces or human bodies, and do not draw footprints, shoes, boots, animals or insects anywhere in the image. The mood is calm, gentle and quiet, suitable for children, and nothing should look scary or dangerous: no cracks, no broken roads, no damaged or uprooted plants and no warning signs. Do not draw icicles, snow, snowflakes, snow piles, rain, clouds, the Sun, the Moon, stars, thermometers, clocks, calendars, rulers, measuring scales, magnifying glasses, playing cards, tools, buildings, fences, roads, crops, flowers, trees, signs, maps, flags, logos, or anything else that this prompt does not ask for. In this image, the grass and the frost crystals are only in the left frame, the hollow vapor rings are only in the air of the left frame, the ice columns are only in the right frame, the deep teal arrows are only in the air of the left frame and in the soil of the right frame, and there is no terracotta orange mark anywhere.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「霜と霜柱は、別のもの」「霜(しも)」「霜柱(しもばしら)」「目に見えない水蒸気」「水にならずに、いきなり氷に」「氷の結晶」「材料:空気の中の水蒸気」「頭にのった土」「氷の柱」「上へのびる」「土の中の水」「材料:土の中の水」. The parentheses are full-width Japanese parentheses, and the colon after 材料 may be drawn either narrow or full width. Do not draw any numbers, temperatures, lengths, units, other text, letters, English words, the words 昇華 or 凝華, the word 白い, chemical names, symbols used as text or color codes anywhere in the image. The arrows, the rings, the label box and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **霜と霜柱の取り違え(最重要)**: 左のコマ=「霜(しも)」で、小さな氷の結晶が草の葉・地面の**表面**にくっついている。右のコマ=「霜柱(しもばしら)」で、土の上に**氷の柱**が立ち、頭に土がのっている。
  左に柱がある・右に草や水蒸気の輪がある・見出しが左右逆、は不採用。下の「材料:空気の中の水蒸気」が左、「材料:土の中の水」が右か(左右が逆なら本文36行目と正反対)。
- **矢印の向き(最重要)**: 左のコマの矢印が**空気から下へ**向かい、草の葉・地面の結晶で止まっているか(土の中から出る矢印が無いか)。
  右のコマの矢印が**土の中から上へ**向かい、柱の**下の端**で止まっているか(空気の中の矢印・柱の中を上っててっぺんまで行く矢印・下向きの矢印が無いか)。
- **霜を液体の水に描いていないか(最重要)**: 草の葉にしずく・露・水たまりが無いか(本文26行目「液体の水にならずに」と食い違う)。水蒸気の輪が、水色に塗ったしずく・泡になっていないか。
- **霜柱の形(最重要)**: 右の柱が土の上に立ち、頭に土の層がのっているか。つらら・垂れ下がる氷・先のとがった氷になっていないか。
  左の霜の結晶が、右と同じくらいの大きな柱になっていないか(霜は表面の小さな結晶)。
- ラベルの対応: 「目に見えない水蒸気」→点線の輪、「氷の結晶」→草の葉の結晶、「頭にのった土」→柱の上の土の層、「氷の柱」→柱、「土の中の水」→土の中の矢印、「上へのびる」→柱の右の細い上向き矢印。
  「水にならずに、いきなり氷に」が左のコマにあるか(右のコマに書かれていないか)。
- 文字(霜と霜柱は、別のもの/霜(しも)/霜柱(しもばしら)/目に見えない水蒸気/水にならずに、いきなり氷に/氷の結晶/材料:空気の中の水蒸気/頭にのった土/氷の柱/上へのびる/土の中の水/材料:土の中の水)が崩れていないか
  (「霜」が「箱」「霧」「雪」に、「蒸」「結晶」「材料」の字形、「氷」が「水」「永」に化けていないか、ふりがな「(しも)」「(しもばしら)」の欠落・誤り、全角かっこ、「ず」「ば」「び」の濁点に注意)、端で切れていないか。
  数字・英字・色コード・「昇華」「凝華」「白い」の文字が紛れ込んでいないか。
- 配色: 氷(結晶・柱)が淡ティール(白・水色になっていないか。霜は白く描かれやすい)、草がディープティール(緑になっていないか)、土が陰影色、矢印がディープティールか。
- 車・窓・雪・つらら・月・星・太陽・人物・足あと・靴・顔(柱や草に目や口)が描かれていないか。
- **左右の取り違え・矢印の向き・しずく・つららのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (枠=角丸の四角、土=長方形、草=細長い三角形、霜の結晶=短い線を組み合わせた小さなとげ、水蒸気=点線の小さな円、柱=長方形+クリームの縦線、頭の土=多角形の並び、
  矢印=線と三角形で、座標計算で正確に描ける。文字は IPAゴシックで描く。IPAGothic に「霜」「柱」「蒸」「晶」「材」「頭」のグリフがあることは確認済み)。
  矢印だけの誤りは、余計な矢印を背景色・土の色で塗りつぶし、線と三角形で描き直す。文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラスト1・2は **1200×900px**(4:3)に合わせる。生成画像のサイズを先に確かめる:
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/shimobashira.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/shimobashira-01.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/shimobashira-02.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になる。2026-12-22 にも同じエラーを確認済み。`/usr/bin/python3` で実行する)
- [ ] **拡大か縮小かを取り違えない**: 生成画像が目標より**小さければ拡大**、**大きければ縮小**する。過去の Gemini の解説イラストは **1152×864** で出力されており、
  これを1200×900にするのは**拡大**(倍率およそ1.04)。カバーは過去に1280×670ちょうどで出力された例がある(その場合はサイズ変更なし)。
  下のコマンドは、比がずれていれば中央を基準に上下か左右を少しだけ切り落として比を合わせ、拡大・縮小のどちらをしたかを表示する
  (1152×864 → 1200×900 で「拡大」、1344×768 → 切り落として1344×704 → 1280×670 で「縮小」、1280×670 → 「サイズ変更なし」と出ることを、合成した画像で確認済み)。
  引き伸ばす(縦横を別々の倍率にする)と、柱の長さの比・印の高さがゆがむので使わない。
  **切り落としが大きくなる場合(切り落とす幅か高さが元の1割を超える場合。正方形で出力された等)はリサイズせずに再生成する**(タイトル・ラベル・コマが切れるため)。
  コマンドの引数は「元の画像・保存先・幅・高さ」。上書きする前に元の画像を残しておく。
  コマンドは下のブロック(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。字下げがあると Python がエラーになる)。イラストは引数を `illustrations/shimobashira-01.png illustrations/shimobashira-01.png 1200 900` 等に変える。

```bash
/usr/bin/python3 - covers/shimobashira.png covers/shimobashira.png 1280 670 <<'EOF'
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
- [ ] **色チェック(3枚とも)**: パレット外の緑・青(水色・空色)・白・赤・ピンク・黄色の画素の割合を測る。どれかが **1% を超えたら**、その色の部分を目視で確認し、パレットの色に置き換えるか再生成する
  (この記事では氷・霜が白・水色で描かれやすい。黄色の例外色はこの記事には無いので、黄色も検出対象。パレットの6色はどの判定にもかからず、白・水色・緑の見本色は検出されることを、見本の画像で確認済み)
  ```bash
  for f in covers/shimobashira.png illustrations/shimobashira-01.png illustrations/shimobashira-02.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] **イラスト1の印の位置の測定(最重要)**: テラコッタの印を3コマ分見つけ、それぞれ「柱の下の端(土とのさかいめ)」「印」「柱の上の端(頭の土の下)」の y 座標を出す。
  合格の目安(1200×900のとき): (1)「印のまとまり」が3つ。(2)「柱の下の端」の y が3コマで18ピクセル以内にそろう。(3)「下の端→印」が左 → まん中 → 右の順に、それぞれ27ピクセル以上ずつ長くなる。
  (4)「印→上の端」の最大と最小の差が27ピクセル以内(=印より上の部分は変わらない)。
  **「印→上の端」がコマごとに長くなり、「下の端→印」が変わらない場合は、氷がてっぺんでふえている絵なので不採用。**
  合成した図で動作確認済み(元の大きさの図に加え、1152×864を経て1200×900へ拡大した図、JPEGで画質を落とした図でも同じ結果。線のにじみを土と取りちがえないよう、同じ色が4画素続いたところを境目としている)。正しい図の出力の例: `コマ1: … 下の端→印 35px / 印→上の端 62px`、`コマ2: … 107px / 62px`、`コマ3: … 179px / 62px`。
  誤った図(印が動かず、上で氷がふえる図)では `35px / 62px`、`35px / 134px`、`35px / 206px` となり、見分けられることも確認済み。
  頭の土の色がテラコッタ寄りに描かれていると「印のまとまり」が3つにならないことがある。その場合は目視で印と土の y 座標を読み取る。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)

```bash
/usr/bin/python3 - illustrations/shimobashira-01.png <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size
P={'クリーム':(0xfb,0xf3,0xe4),'ティール':(0x3a,0x69,0x60),'線':(0x48,0x36,0x28),'淡ティール':(0x92,0xb5,0xab),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c)}
def nm(c):return min(P,key=lambda k:sum((a-b)**2 for a,b in zip(c,P[k])))
px=im.load()
cls=[[nm(px[x,y]) for x in range(W)] for y in range(H)]
cnt=[sum(1 for y in range(H) if cls[y][x]=='テラコッタ') for x in range(W)]
cols=[x for x in range(W) if cnt[x]>=6]
groups=[]
for x in cols:
    if groups and x-groups[-1][-1]<=20:groups[-1].append(x)
    else:groups.append([x])
groups=[g for g in groups if len(g)>=15]
print('印のまとまり:',len(groups),'(3つが正常)')
def run(x,y,dy,ok):
    return all(0<=y+i*dy<H and cls[y+i*dy][x] in ok for i in range(4))
for n,g in enumerate(groups,1):
    xs=g[len(g)//4:len(g)*3//4]
    rows=[y for y in range(H) if sum(1 for x in xs if cls[y][x]=='テラコッタ')>=len(xs)//2]
    mt,mb=min(rows),max(rows)
    base=[];cap=[]
    for x in xs[::max(1,len(xs)//8)]:
        y=mb+1
        while y<H and not run(x,y,1,('陰影','ティール')):y+=1
        base.append(y)
        y=mt-1
        while y>0 and not run(x,y,-1,('陰影',)):y-=1
        cap.append(y)
    base=sorted(base)[len(base)//2];cap=sorted(cap)[len(cap)//2]
    print('コマ%d: 印 y=%d-%d / 柱の下の端(土とのさかいめ) y=%d / 柱の上の端(頭の土の下) y=%d / 下の端→印 %dpx / 印→上の端 %dpx'%(n,mt,mb,base,cap,base-mb,mt-cap))
EOF
```
- [ ] 日本語テキスト(タイトル・ラベル・まとめの文とも)が崩れていないか拡大して確認(「霜」「柱」「育」「凍」「印」「蒸」「結晶」「頭」の字形、「てっぺん」の「ぺ」の半濁点、濁点、小さい「っ」、
  かぎかっこ・全角かっこの欠落、「0℃」の形)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「霜柱は、なぜ地面から「生えて」くるの? 氷の柱は、てっぺんではなく、いちばん下で育っていた」・45字〈空白除き44字〉。かぎかっこ1組。数字なし)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、土・柱・頭の土がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「needle ice」「frost」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **全画像共通: 霜柱の柱が土の上に立ち、頭に土をのせているか。つらら・垂れ下がる氷・とがった先になっていないか(最重要)**
- [ ] **イラスト1: 印より上の部分が3コマで同じ高さで、のびているのは印より下の部分だけか。印が左 → 右の順に上がり、まん中・右のコマで点線より上か。柱の下の端が3コマでそろっているか(最重要。上の測定コマンドで確認)**
- [ ] **イラスト1: 水の矢印が土の中から上向きで、柱の下の端で止まっているか。「凍り足される/ところ」の線が柱の下の端を指しているか(最重要)**
- [ ] **イラスト2: 左=霜(表面の小さな結晶・空気からの下向きの矢印・材料:空気の中の水蒸気)、右=霜柱(土の上の柱・土の中からの上向きの矢印・材料:土の中の水)で、取り違えが無いか。草にしずくが無いか(最重要)**
- [ ] 全画像共通: 細い管・ストロー・タオル・水がのぼるすきま(毛細管現象だけで説明する絵)が無いか
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1・2は図全体、カバーはパネルの中かタイトルの焼き込みか色の置き換え。文字だけの崩れは IPAゴシックで書き直し)
- [ ] 全画像共通: 人物・手・足・顔(柱・土・草・印の顔を含む)・足あと・靴・動物・虫が描かれていないか
- [ ] 全画像共通: 氷が淡ティール、土が陰影色、印がテラコッタ、草・水の矢印がディープティールで、配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内か。
  白・水色(氷・霜)、緑(草)、赤(印)、黄色が使われていないか(この記事では黄色の例外色を使わない)
- [ ] 全画像共通: 雪・つらら・月・星・太陽・温度計・定規・トランプ・車・道路のひび割れ・持ち上がった作物など、指定していないもの・怖い表現が無いか
- [ ] 本文にない具体的な数値・固有名詞(10cm・1mm・数mm・数cm・2015年・1953年・2014年・定規の目盛り・中谷宇吉郎・堀口薫・千葉大学・北海道大学・気象庁・香港天文台・紋別市・オホーツク海・関東・高尾山・
  昇華・凝華・毛細管現象・アイスレンズ・凍上・関東ローム・赤土・電熱線・シモバシラ・アカクローバー等)が画像内に紛れ込んでいないか確認(イラスト1の「0℃より温かい」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/shimobashira.png` /
`illustrations/shimobashira-01.png`(土の断面を「夜のはじめ → 夜中 → 朝」の3コマで描き、柱のとちゅうの印が上がっていく様子と、下から水が集まる矢印を入れる図。本文では後に出る)/
`illustrations/shimobashira-02.png`(霜と霜柱の比較図。左=霜〈空気の中の水蒸気から〉、右=霜柱〈土の中の水から〉。本文では先に出る)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です)。**本文での登場順は -02 が先、-01 が後**:
- `illustrations/shimobashira-02.png` … `articles/shimobashira.md` 38行目の📎(「霜と霜柱は、別のもの」節の末尾、「霜は空気から、霜柱は土から。名前はにていても、生まれる場所がちがいます。」の直後)
- `illustrations/shimobashira-01.png` … `articles/shimobashira.md` 88行目の📎(「氷は、下で「凍り足されて」いる」節の、「霜柱の頭の土も、同じように持ち上げられているのです。」の直後)
