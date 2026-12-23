# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-23)の `articles/kairo.md` の行番号。整形後は `articles/kairo.paste-guide.md`(`note-formatter` が作成予定)を正とする。
本文での登場順は、ファイル名の番号順と同じ(-01 → -02 → -03)。

**案件**: note ブランド「せんせいのふしぎノート」記事「使い捨てカイロは、なぜ温かくなるの?」(`articles/kairo.md`)用イラスト一式
**確定タイトル**: 「使い捨てカイロは、なぜ温かくなるの? くぎと同じ「さび」の反応を、鉄を粉にして速めている」(44字、空白を除くと43字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(霜柱・冬の野菜・ポインセチア 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下・コマの指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コード・化学式を禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**数(比率・大きさ・余白・個数・本数の目安など)はすべて英単語で書き**、アラビア数字は色コードの中にしか出てこないようにしている。
  **4枚とも、数字を1つも描かない。**ラテン文字も1つも許可していない(📎マーカーの「O₂」も文字にしない。下記「📎マーカーから変えた点」)。
  そのため、本文の「1つぶ1つぶ」「カステラ1本」のような数字を含む言い方は、ラベルでは「どのつぶも」「カステラまるごと」に言いかえた。
- 過去の生成で起きた色ずれへの対策: 霜柱のイラスト2で**ラベルの文字がほぼ黒**、冬の野菜のイラスト2で**骨組みの線が灰色**になり、どちらも PIL で直した。
  この記事は**鉄(くぎ・鉄の粉)が灰色・銀色に描かれやすい**ので、共通スタイルで「線と文字はすべてダークブラウン。黒・灰色にしない」「鉄は淡ティール。灰色・銀色・黒・金属の光沢にしない」と明記し、
  下記チェックリストの色チェックに**灰色と黒の判定**を足した。
- 過去の生成で、**矢じりの終わる位置**(雲・耳の記事)や**長さの比**(雲の記事)が指定とずれた。そこで矢印は「どこから出て、どこを通り、どこで終わるか」を具体的に書き、
  本数を「exactly」で固定している。
- **この記事は「カイロの温かさは、くぎがさびるのと同じ反応(鉄+酸素+水→さび)で出る熱。鉄を粉にして酸素にふれる面を広げ、反応を速めている」
  「外袋が空気をさえぎっていて、開けると内袋の小さな穴から酸素が入る」が主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で直す・作図し直す**方針を各確認ポイントに明記している(袋の線・帯・穴のすき間・つぶ・矢印・四角は、座標計算と IPAゴシックで正確に描けるため)。
  1. **外袋が開いていないのに酸素が入る絵にしない(イラスト2)。**断面図の外袋は、上がすっかり開いた「U」の形(上の両はしは、破いたぎざぎざのふち)にし、
     上を横切る線を描かせない。酸素の矢印は**開いた口だけ**を通り、外袋の線を横切らない。外袋そのものには穴もすき間も無い(本文127行目「外側の袋は、空気をさえぎるためのもの」)。
  2. **内袋に穴が無い絵にしない(イラスト2)。**内袋の壁を「クリームの帯+ダークブラウンのふち」で描き、開いた口に面した**上の面にだけ、帯がはっきり切れたすき間を5つ**あける。
     酸素の矢印3本は、それぞれ別の穴を通って内袋の中で止まる。穴以外の場所で内袋の壁を横切る矢印・つぶは描かせない(本文129〜131行目「中の袋には、空気を取りこむための小さな穴」「その穴から酸素が入ってきて」)。
  3. **本文に無い熱源を描き足させない(全画像)。**本文8行目「カイロの中には、火も電池も入っていません」。生成AIは「温かい」を炎・火花・電池・電線・コード・電球・ヒーターで描きがちなので、
     共通スタイルで禁止し、熱は**テラコッタの波形の矢印だけ**で表す(炎の形・湯気の雲・煙にしない)。本文145〜147行目のスチールウールを燃やす実験も描かない。
  4. **材料のラベルを取り違えさせない(イラスト2)。**鉄の粉=淡ティールの小さな丸、活性炭=ダークブラウンのでこぼこのかたまり、保水剤=うすい層が重なったクリームのかたまり、塩=クリームの小さな四角、
     と**色と形の両方**で分け、個数も指定した。ラベルの引き出し線がそれぞれ正しいものを指しているかを確認ポイントの最重要にしている。
  5. **商品名・ロゴ・実在のパッケージに似せたデザインを描かせない(全画像)。**カイロは「印刷が何も無い、クリームの角丸の袋(小さな穴の点だけ)」に固定し、
     商品名・ロゴ・キャラクター・模様・バーコード・使い方の文字を禁止している。
  6. **数字・温度を描かせない(全画像)。**生成AIは「温かい」に温度計・「50℃」などを描き足しがちなので、温度計・温度の数字・時計・カレンダー・はかりを禁止している。
     本文の「44℃」「46℃」「50℃」「3〜4時間」「30分〜1時間」「2〜3分」「中学3年生」「何g」は📎マーカーの範囲外なので描かない。
  7. **熱の矢印の量を逆にしない(イラスト1)。**くぎ=細く短い熱の矢印が2本だけ、カイロ=太く長い熱の矢印が8本、と本数と長さで固定し、下記チェックリストの測定コマンドでテラコッタの画素数を左右でくらべる。
  8. **反応の式を崩させない(イラスト1)。**「鉄+酸素+水→さび」の「酸素」「水」の抜け・順番の入れかわり・「さび→鉄」のような向きの逆を確認ポイントの最重要にしている。
  9. **酸素にふれる面の塗り分けを崩させない(イラスト3)。**かたまり=外側の帯だけディープティールで中は淡ティール、粉=どのつぶもふち全体がディープティール。
     かたまり全体をディープティールで塗る・粉のつぶのふちが一部だけ、になると本文73〜79行目の説明と合わなくなる。下記チェックリストの測定コマンドでディープティールの画素数を左右でくらべる。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **酸素の「O₂」は文字にしない(イラスト2・3)。**本文に化学式は出てこず、この記事は「酸素(さんそ)」という言葉で説明しているため。酸素は**ディープティールの小さな丸いつぶ**で描き、ラベルは「酸素」とする。
    英字・数字を画像に入れない方針(上記)とも合わせた。
  - **イラスト1の右のコマに、袋の中を見せる「拡大の丸」を足した。**マーカーは「袋を開けたカイロの中で鉄の粉が一気にさびる様子」で、袋の外からは中の粉が見えないため。
    丸は虫めがねではなく、袋の上の小さな丸と2本の線でつないだ「ここを大きくすると」の丸にする(柄・レンズを描かない)。
  - **イラスト1の右のコマのことばは「ものすごく速くさびる」**(本文32行目「この「さびる」を、ものすごく速く起こしています」)。マーカーの「一気に」と意味は同じで、本文の言い方に合わせた。
    左のコマは「何か月もかけて、ゆっくりさびる」「熱は少しずつ」(本文30行目「何日も何か月もかけて、少しずつさびていきます。熱も少しずつしか出ない」)。
  - **イラスト1の「鉄+酸素+水→さび」は、下の囲みに文字で書き、その下に「さびるとき、熱が出る」を足した**(本文46行目「鉄が酸化するときには、熱が出ます」)。
    くぎのまわりに酸素のつぶ・水のしずくは描かない(くぎ・粉・熱の矢印の対比をはっきりさせるため。式は文字で示す)。「酸化」の語は、本文44行目で出てくるが、図の文字は小学生向けに「さび」「さびる」でそろえた。
  - **イラスト1にも外袋は描かない**(見出しの「袋を開けたカイロ」の文字で示す)。外袋はイラスト2だけ。
  - **イラスト2の外袋は、断面の「太いダークブラウンの線1本(U字)」で描く。**外袋はうすいフィルムで、断面では線になるため。4色パレットの色をあてると、
    テラコッタ=熱・陰影色=さび・ディープティール=酸素・淡ティール=鉄、とほかの意味と重なるので、色の意味が重ならない線にした。
  - **イラスト2の「開けた口」のラベルを足した**(外袋が開いていることを文字でも示すため。本文129行目「外の袋を開けると」)。
  - **イラスト2の内袋の穴は、開いた口に面した上の面にだけ**あける(断面図で、酸素が口から入って穴を通る道すじを1本の流れで見せるため。本文・資料は「内袋に小さな穴がある」で、穴がどの面にあるかまでは書いていないので、それ以上のことは主張しない)。
  - **イラスト2の材料のラベルに、本文の一覧(58〜61行目)と各節の見出しにある役目を短く添えた**: 「さびて熱を出す」(58行目「さびることで、熱を出す主役」)、
    「酸素を集める」(97行目の見出し「活性炭は、酸素を集める係」)、「さびを速める」(85行目の見出し「塩水は、さびを速める」)。保水剤はマーカーどおり「水をふくんだ保水剤」。
  - **イラスト2の塩は、クリームの小さな四角いつぶで描く。**本文は「水と塩類」(59行目)、「塩がとけていると」(91行目)で、実際には水にとけた形で入っていると考えられるが、
    マーカーの「塩がまざっている」を見せるための単純化。ラベルはマーカーどおり「塩」(本文の一覧の「塩類」は小学生向けに使わない)。
  - **イラスト2の水は、しずくでは描かない。**保水剤のかたまりと「水をふくんだ保水剤」の文字で示す(水の色に淡ティールを使うと鉄、ディープティールを使うと酸素と重なるため)。
  - **イラスト2の熱の矢印は、外袋の左右の外側から外へ向ける**(4本)。開いた口・穴を通る熱の矢印は描かない(酸素の入る道と混ざらないように)。袋の壁を横切る矢印も描かない(「外袋は何かを通す」と読めないように)。
  - **イラスト2では、鉄の粉のつぶにさびの色をつけない。**マーカーは「酸素が入り、活性炭のまわりに集まって鉄の粉にとどき、熱の矢印が外へ出る」までで、さびの色はイラスト1で示しているため。
  - **イラスト3の粉は、丸いつぶではなく、かたまりと同じ四角を縦横5つずつに分けた小さな四角**で描く。「同じ重さの鉄」(本文77行目)であることを形で見せ、カステラを切り分けるたとえ(本文75行目)とも形をそろえるため。
  - **イラスト3のカステラは「カステラまるごと」「切り分けたカステラ」**(マーカーの「カステラ1本」は数字を含むので言いかえた)。
    鉄と同じく、外に出ている面をディープティールの太いふちで示し、「切り口の分だけ、外に出る面がふえる」(本文75行目「切り口の分だけ、外に出る面がふえますよね」)と書く。
  - **イラスト3に、かたまりの表面のうすい膜(本文218行目の※注記)は描かない**(本文の地の文で扱っていないため)。
  - **カバーは「カイロの袋(印刷なし)+熱の矢印」と「さびたくぎ」を右のパネルに描く**(タイトルの「くぎと同じ「さび」」に合わせた)。手・人物は描かない(下記「安全・内容面の制約」)。
- **鉄・さび・熱・酸素・材料・袋の色の扱い(決定事項)**: ブランドの4色パレット(例外色は使わない)だけで、次のように決める。新しい色は足さない。
  - **背景・空気 = クリーム `#fbf3e4`**。カバーのパネルの中もクリーム(太いダークブラウンの線で囲む)。
  - **鉄(くぎ・鉄のかたまり・鉄の粉のつぶ)= 淡ティール `#92b5ab`+ダークブラウンの線**。灰色・銀色・黒にしない。
  - **さび = テラコッタの陰影色 `#bf673c`**(鉄の上の、ふぞろいな形のまだら)。赤にしない。
  - **熱 = テラコッタオレンジ `#e08454` の波形の矢印+細いダークブラウンのふち**(温かい色)。炎・湯気・煙の形にしない。
  - **酸素 = ディープティール `#3a6960` の小さな丸いつぶ+細いクリームのふち**。酸素が動く向きの矢印もディープティール+細いクリームのふち。
  - **酸素にふれる面・外に出る面(イラスト3だけ)= ディープティールの太いふち**(酸素と同じ色にして、「酸素がふれるところ」と結びつけた)。
  - **活性炭 = ダークブラウンでぬった、でこぼこの小さなかたまり**(本物の活性炭は黒っぽいため。黒は使わない)。
  - **保水剤 = うすい波形の層が重なったクリームのかたまり+ダークブラウンの線**(小さなスポンジのような形。本文115行目「水をふくんだ小さなスポンジ」)。
  - **塩 = クリームの小さな四角+ダークブラウンの線**。
  - **カイロの袋(正面の絵)= クリームの角丸の四角+ダークブラウンの線+小さなダークブラウンの点(空気の穴)**。印刷・ロゴ・模様は無し。
  - **内袋(断面)= クリームの帯+両側のダークブラウンのふち**(上の面にだけ、帯が切れたすき間=穴)。**外袋(断面)= 太いダークブラウンの線1本(U字)**。
  - **カステラ(イラスト3だけ)= テラコッタオレンジのスポンジ+うすい陰影色の焼き色+ディープティールの太いふち**(イラスト3には熱の矢印・さびが出てこないので、色の意味は重ならない)。
  - **線・文字・引き出し線・コマの間の矢印 = ダークブラウン `#483628`**(黒・灰色にしない)。
  - **ポインセチアの記事の例外色(マスタードイエロー `#E0B84C`)は、この記事では使わない。**
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネルとの非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・手・指・顔・肌も含む)。カイロを持つ手も描かない(手は生成AIが崩しやすく、図の内容に必要ないため)。
  くぎ・カイロの袋・鉄のつぶ・カステラに顔を描かない(擬人化しない。科学の図として描く)。動物・虫も描かない。
- **怖い表現にしない。**本文155〜175行目の低温やけど(赤くなった肌・ひりひり・包帯・病院)、こたつ・暖房・ふとん・寝ている人・ベルトでおさえる絵、くつ・くつ下、注意の看板は描かない。
- **熱源を描き足さない。**炎・火・火花・ろうそく・マッチ・ライター・コンロ・ヒーター・電池・電線・コード・プラグ・電球・稲妻の記号は描かない(本文8行目「火も電池も入っていません」)。
  本文145〜147行目のスチールウールを燃やす実験も描かない。
- **商品名・ロゴ・実在のパッケージに似せたデザインを描かない。**カイロの袋には、文字・ロゴ・キャラクター・絵・模様・バーコード・使い方の説明を描かない。
- **本文にない数値・固有名詞・化学式を描き込まない。**4枚とも数字は無し。
  「44℃」「46℃」「50℃」「3〜4時間」「30分〜1時間」「2〜3分」「中学3年生」「何g」、温度計の目盛り、
  機関名・人名・地名(東京都・岩手県・山梨大学・広島大学・宮城教育大学・NITE・国民生活センター・日本製鉄・日本カイロ工業会・ニュージーランド・オークランド工科大学)、
  「Fe」「O₂」「O2」「H₂O」「酸化」「酸化鉄」「水酸化鉄」「吸着」「塩類」「バーミキュライト」「スチールウール」「低温やけど」「化学反応」は**画像には入れない**
  (イラスト1の囲みの「どちらも同じ反応」の「反応」は、マーカーの「同じ反応」に合わせて許可している)。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**(上記「色の扱い」)。
  灰色・銀色・黒・白・赤・ピンク・黄色・金色・緑・黄緑・水色・空色・青・紫・グラデーション・金属の光沢・光のぼかしなど、新しい色は使わない。
- 炎・温度計・時計・カレンダー・はかり・虫めがね・磁石・道具・金づち・自転車・さく・植物・土・雨・雪・太陽・雲・外袋の切れはし・はさみ・ロゴ・地図・旗など、指定していないものは描かない。
  外袋はイラスト2だけ、くぎはカバーとイラスト1だけ、カステラはイラスト3だけ。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png`(500×500)をそのまま流用。作り直さない |
| 記事カバー(`covers/kairo.png`、1280×670) | ✅ 生成済み(2026-12-23)。画像編集なし(JPEG を PNG に変換、生成画像が1280×670)。タイトルは5行版で確定タイトルと一字一句一致(「?」は全角に見える)。右のパネルは印刷のない袋(小さな点)と熱の矢印、さびたくぎ。商品名・ロゴ・数字なし |
| 解説イラスト1(`illustrations/kairo-01.png`、くぎが何か月もかけてゆっくりさびる〈熱の矢印は小さく少し〉のと、袋を開けたカイロの中の鉄の粉がものすごく速くさびる〈熱の矢印が大きくたくさん〉のをくらべ、どちらも「鉄+酸素+水→さび」の同じ反応だと示す図) | ✅ 生成済み(2026-12-23)。画像編集なし。1152×864を1200×900に拡大。左=くぎ(さびの点、熱の矢印2本、「何か月もかけて、ゆっくりさびる/熱は少しずつ」)、右=袋を開けたカイロ(熱の矢印が多い、拡大の丸に「中の鉄の粉」「さび」、「ものすごく速くさびる/熱がたくさん出る」)、下に「どちらも同じ反応/鉄+酸素+水→さび/さびるとき、熱が出る」。炎・電池・数字なし |
| 解説イラスト2(`illustrations/kairo-02.png`、カイロの断面図。開けた外袋、上の面に小さな穴のある内袋、中の鉄の粉・活性炭・保水剤・塩、口と穴から酸素が入って活性炭のまわりに集まり、熱が外へ出る) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集(`scratchpad/kairo/saltfix.py`): 「塩/さびを速める」の引き出し線の先が鉄の粉(淡ティールの丸)にあったため、その丸を背景色で消し、同じ位置にクリームの小さな四角(塩)を描いて線をつなぎ直した。外袋の上が開き(「開けた口」)、内袋の上の面に「小さな穴」、酸素の粒が上から入る。鉄の粉=淡ティールの丸、活性炭=ダークブラウンのかたまり(まわりに酸素の粒)、保水剤=クリームのかたまり、塩=クリームの小さな四角。熱の矢印は左右に出る。下に「外袋を開けると、穴から酸素が入って、鉄の粉がさびはじめる」 |
| 解説イラスト3(`illustrations/kairo-03.png`、鉄のかたまりと、同じ重さの鉄を細かい粉にしたものの、酸素にふれる面のくらべ。下にカステラのたとえ) | ✅ 生成済み(2026-12-23)。画像編集なし。1152×864を1200×900に拡大。左=鉄のかたまり(「中には/酸素がとどかない」「酸素にふれる面」、外側だけティールのふち)、右=「同じ重さの鉄を、細かい粉に」(小さな四角が5×5、どのつぶもティールのふち)、下にカステラまるごと→切り分けたカステラ、「切り口の分だけ、外に出る面がふえる」。数字なし |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, red, pink, yellow, gold, green, yellow-green, light blue, sky blue, blue or purple, and do not use gradients, metallic shine, glows, sparkles, soft shading or transparency that create new colors. Every outline, line, arrow outline and letter is dark brown, never black or gray. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Iron, whether it is a nail, a lump of iron or a grain or piece of iron powder, is always flat light teal (#92b5ab) with a dark brown outline, never gray, silver, black or shiny. Rust is always irregular flat shadow-tone (#bf673c) patches on the iron, never red. Heat is shown only by wavy terracotta orange (#e08454) arrows with a thin dark brown outline, like gentle warm waves; they are never flames, fire, sparks, steam clouds or smoke. Oxygen, only where this prompt asks for it, is always tiny round flat deep teal (#3a6960) dots with a thin cream border, and arrows that show oxygen moving are deep teal with a thin cream border; oxygen is never written as a chemical formula. A thick deep teal edge along a surface, only where this prompt asks for it, marks the surface that touches the air. Activated carbon, only where this prompt asks for it, is small flat dark brown chunks with bumpy edges. Water-holding granules, only where this prompt asks for them, are cream rounded chunks made of a few thin stacked wavy layers drawn with dark brown lines, like a tiny sponge. Salt, only where this prompt asks for it, is tiny cream squares with a dark brown outline. A castella sponge cake, only where this prompt asks for it, is a plain rectangular loaf with a flat terracotta orange sponge and a thin shadow-tone top crust. The heat pack is always a plain cream pouch with a dark brown outline and no printing at all: no brand name, no logo, no characters, no pictures, no pattern, no barcode, no instructions and no design of any real product. The outer bag of the heat pack, only where this prompt asks for it, is drawn in a cut view as one thick solid dark brown line with no holes. Never give the iron, the nail, the pouch, the grains, the cake or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, fingers, feet, faces, skin or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and warm, suitable for children, and nothing should look scary or dangerous: no burns, no red skin, no bandages, no wounds and no warning signs. Do not draw fire, flames, candles, matches, lighters, stoves, heaters, kotatsu tables, blankets, beds, batteries, electric wires, cords, plugs, light bulbs, lightning bolts, thermometers, temperature numbers, clocks, calendars, weighing scales, steel wool, magnets, tools, hammers, scissors, bicycles, fences, shoes, socks, clothes, plants, soil, rain, snow, the Sun, clouds, magnifying glasses, chemical formulas, logos, maps, flags or anything else that this prompt does not ask for.
```

色の使い分け(4枚で統一): 背景・空気=クリーム、カバーのパネルの中=クリーム(太いダークブラウンの線で囲む)、鉄(くぎ・かたまり・粉)=淡ティール+ダークブラウンの線、さび=陰影色のまだら、
熱=テラコッタの波形の矢印+細いダークブラウンのふち、酸素=ディープティールの小さな丸いつぶ+細いクリームのふち(動く向きの矢印も同じ)、酸素にふれる面・外に出る面=ディープティールの太いふち、
活性炭=ダークブラウンのでこぼこのかたまり、保水剤=層の重なったクリームのかたまり、塩=クリームの小さな四角、カイロの袋=クリーム+ダークブラウンの線+小さな点の穴(印刷なし)、
内袋(断面)=クリームの帯+ダークブラウンのふち、外袋(断面)=太いダークブラウンの線1本、カステラ=テラコッタのスポンジ+陰影色の焼き色、
コマの間の矢印・引き出し線・枠・囲み=ダークブラウン、文字=ダークブラウン。

---

## 1. 記事カバー(`covers/kairo.png`, 1280×670)

本文冒頭のフック(寒い日にカイロの袋を開けると、手の中がじんわり温かくなる。でも中には火も電池も入っていない。温かさの正体は、くぎや自転車がさびるのと同じ「さび」。本文4〜14行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側にクリームのパネルと、印刷の無いカイロの袋(上へ熱の矢印)と、さびたくぎ**の左右レイアウトにする
(既存カバーと同じ)。

**タイトルの改行案(コードで計数)**: 「使い捨てカイロは、/なぜ温かくなるの?/くぎと同じ「さび」の/反応を、鉄を粉にして/速めている」(9・9・10・10・5字。つなげると確定タイトルから空白1つを除いたものと一致)。
問いかけ(1〜2行目)と答え(3〜5行目)で行を分け、いちばん長い行を10字に抑えた。「反応を、/鉄を粉にして速めている」と分ける案は、5行目が11字になって文字が小さくなるので採らない。

**注意**:
- カイロの袋は**印刷の無いクリームの袋**(小さな点の穴だけ)。商品名・ロゴ・模様・実在のパッケージに似せたデザインにしない。外袋は描かない。
- 熱は**テラコッタの波形の矢印**だけ。炎・湯気・電池・電線にしない。くぎからは熱の矢印を出さない(くぎは「さび」の目印)。
- 人物・手・顔は描かない。タイトル以外の文字・数字は入れない(カバーには数字が1つも無い)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a plain cream fill and a thick dark brown outline. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, in its upper middle, draw one disposable heat pack seen from the front: one plain cream rounded-rectangle pouch with a dark brown outline, standing upright and tilted only slightly, about half of the panel's width wide and about two fifths of the panel's height tall. A thin dark brown seam line runs just inside its edge. On its front, draw about forty tiny dark brown dots in neat rows: these are its tiny air holes. There is nothing else on the pouch: no text, no logo, no picture, no pattern and no face. From the top edge of the pouch, exactly five wavy terracotta orange heat arrows with a thin dark brown outline rise upward and fan out a little, each about one fifth of the panel's height long, all staying inside the panel. They are gentle warm waves, not flames and not steam.

In the lower part of the panel, below the pouch and not touching the pouch or the heat arrows, draw one iron nail lying flat on one short, thin, straight dark brown line. The nail is about three fifths of the panel's width long: a flat round head at its left end, a straight shaft, and a pointed tip at its right end, all flat light teal with a dark brown outline. On the nail there are about five small irregular rust patches in the flat shadow tone, together covering about one quarter of the nail. No heat arrows come from the nail. Do not draw anything else in the panel: no outer bag, no torn wrapper, no hands, no powder, no labels, no oxygen dots, no fire and no thermometer.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
使い捨てカイロは、
なぜ温かくなるの?
くぎと同じ「さび」の
反応を、鉄を粉にして
速めている
The full title is 「使い捨てカイロは、なぜ温かくなるの? くぎと同じ「さび」の反応を、鉄を粉にして速めている」 and every character must match it exactly, with no characters added, removed or changed. The third line contains one pair of Japanese corner brackets 「」 around さび, and both brackets must be drawn. The kanji 捨 has many strokes; draw it carefully and correctly, with the hand radical on the left, and draw 温, 反, 応, 鉄, 粉 and 速 correctly. The voiced marks of ぜ in なぜ, ぎ in くぎ and び in さび must be drawn. The last character of カイロ is the katakana ro. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest lines, the third and the fourth lines with ten characters each, fit within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the pouch, the heat arrows and the nail must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, red, pink, yellow, gold, green, yellow-green, light blue, sky blue, blue or purple, and do not use gradients, metallic shine, glows, sparkles, soft shading or transparency that create new colors. Every outline, line, arrow outline and letter is dark brown, never black or gray. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Iron, whether it is a nail, a lump of iron or a grain or piece of iron powder, is always flat light teal (#92b5ab) with a dark brown outline, never gray, silver, black or shiny. Rust is always irregular flat shadow-tone (#bf673c) patches on the iron, never red. Heat is shown only by wavy terracotta orange (#e08454) arrows with a thin dark brown outline, like gentle warm waves; they are never flames, fire, sparks, steam clouds or smoke. Oxygen, only where this prompt asks for it, is always tiny round flat deep teal (#3a6960) dots with a thin cream border, and arrows that show oxygen moving are deep teal with a thin cream border; oxygen is never written as a chemical formula. A thick deep teal edge along a surface, only where this prompt asks for it, marks the surface that touches the air. Activated carbon, only where this prompt asks for it, is small flat dark brown chunks with bumpy edges. Water-holding granules, only where this prompt asks for them, are cream rounded chunks made of a few thin stacked wavy layers drawn with dark brown lines, like a tiny sponge. Salt, only where this prompt asks for it, is tiny cream squares with a dark brown outline. A castella sponge cake, only where this prompt asks for it, is a plain rectangular loaf with a flat terracotta orange sponge and a thin shadow-tone top crust. The heat pack is always a plain cream pouch with a dark brown outline and no printing at all: no brand name, no logo, no characters, no pictures, no pattern, no barcode, no instructions and no design of any real product. The outer bag of the heat pack, only where this prompt asks for it, is drawn in a cut view as one thick solid dark brown line with no holes. Never give the iron, the nail, the pouch, the grains, the cake or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, fingers, feet, faces, skin or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and warm, suitable for children, and nothing should look scary or dangerous: no burns, no red skin, no bandages, no wounds and no warning signs. Do not draw fire, flames, candles, matches, lighters, stoves, heaters, kotatsu tables, blankets, beds, batteries, electric wires, cords, plugs, light bulbs, lightning bolts, thermometers, temperature numbers, clocks, calendars, weighing scales, steel wool, magnets, tools, hammers, scissors, bicycles, fences, shoes, socks, clothes, plants, soil, rain, snow, the Sun, clouds, magnifying glasses, chemical formulas, logos, maps, flags or anything else that this prompt does not ask for. In this image, the only things in the panel are the one plain pouch with its five heat arrows and the one rusty nail on its short line; there is no outer bag, no oxygen, no activated carbon, no castella and no label.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, temperatures, color codes, labels, logos or brand names anywhere in the image, and nothing written on the pouch.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(使い捨てカイロは、/なぜ温かくなるの?/くぎと同じ「さび」の/反応を、鉄を粉にして/速めている)で、文字が窮屈になっていないか。
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。特に「捨」(てへん)が「拾」「捨」以外の字に、「温」が「湿」に、「応」が「心」「広」に、「鉄」が「鈇」「鋏」に、「粉」が「紛」に、「速」が「連」「束」に化けていないか、
  「カイロ」の「ロ」が漢字の「口」・「イ」が「ィ」に、「なぜ」「くぎ」「さび」の濁点の欠落、「さび」のかぎかっこ「」の欠落・片方だけ、に注意。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。数字が1つも無いか。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。袋・熱の矢印・くぎがパネルからはみ出していないか。
- **カイロの袋(最重要)**: 袋に文字・ロゴ・商品名・キャラクター・模様・バーコードが描かれていないか。実在の商品のパッケージ(色の帯・大きな文字の面)に似ていないか。袋に顔が無いか。
- **熱源(最重要)**: 熱がテラコッタの波形の矢印だけで表されているか。炎・火花・湯気の雲・煙・電池・電線・コード・電球が描かれていないか。くぎから熱の矢印が出ていないか。
- **配色(最重要)**: くぎが淡ティール(灰色・銀色・黒・光沢になっていないか)、さびが陰影色(赤になっていないか)、熱の矢印がテラコッタ、パネルの中がクリームか。下記チェックリストの色チェックのコマンドでも確かめる。
- 手・人物・顔・外袋・温度計・数字・ラベルが描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- 配色がパレットから外れていて再生成でも直らない場合は、まず色ずれを PIL で置き換える
  (灰色・銀色の画素を淡ティールに、赤の画素を陰影色に、黒・灰色の線と文字をダークブラウンに寄せる。線が消えないよう、明るさに応じて混ぜる)。
  **袋に文字・ロゴが描かれて再生成でも直らない場合は、袋の正面をクリームで塗りつぶし、小さなダークブラウンの点の列を PIL で描き直す**(角丸の四角と点の並びなので座標計算で描ける)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉。「捨」「温」「反」「応」「鉄」「粉」「速」のグリフがあることも確認済み)。

---

## 2. 解説イラスト1: くぎもカイロも同じ「さび」。ちがうのは速さ(`illustrations/kairo-01.png`)

本文該当箇所: 34行目の📎(「くぎや自転車がさびるのと、同じこと」節の末尾、「カイロは、この「さびる」を、ものすごく速く起こしています。だから、手で感じられるほどの熱になるのです。」の直後)。マーカーの文言:
「左に、くぎが何か月もかけてゆっくりさびる様子〈熱の矢印は小さく少しだけ〉。右に、袋を開けたカイロの中で鉄の粉が一気にさびる様子〈熱の矢印が大きくたくさん〉。どちらも「鉄+酸素+水→さび」の同じ反応であることを示す」

本文との対応:
- 温かさの正体は「さび」。くぎや自転車がさびるのと同じ反応(本文12行目)。東京都の資料は、カイロの温かさを、鉄をぬれたまま置いたときのさびと同じ化学反応で説明している(本文22〜24行目)。
- くぎがさびても温かくないのは、さびる速さがとてもゆっくりだから。くぎは何日も何か月もかけて少しずつさび、熱も少しずつしか出ない(本文28〜30行目)。
- カイロは「さびる」をものすごく速く起こしているので、手で感じられるほどの熱になる(本文32行目)。
- 鉄は、水があるところで酸素と結びつき、さびに変わる(本文42行目)。鉄が酸化するときには熱が出る(本文46行目)。→ 囲みの「鉄+酸素+水→さび」「さびるとき、熱が出る」。
- 本文18行目の自転車、20行目の鉄のさく、44行目の手をつなぐペアのたとえ、50行目の調査は描かない(マーカーの範囲外)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **熱の矢印の量(最重要)**: 左(くぎ)=**細く短い熱の矢印が2本だけ**。右(カイロ)=**太く長い熱の矢印が8本**。左右が逆・同じくらい、にしない。
- **反応の式(最重要)**: 囲みの文字は「鉄+酸素+水→さび」。「酸素」「水」を抜かない、矢印の向きを逆にしない(「さび→鉄」にしない)、化学式(Fe・O₂・H₂O)にしない。
- **熱源を足さない(最重要)**: 炎・電池・電線・火花・湯気を描かない。熱は波形の矢印だけ。
- **さびの量**: くぎはさびのまだらが少し(くぎの五分の一ほど)。拡大の丸の中の鉄の粉は、どのつぶもほとんどがさびの色(少しだけ淡ティールが残る)。
- 拡大の丸は虫めがねにしない(柄・レンズ・光の反射を描かない)。袋に文字・ロゴを描かない。外袋は描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children comparing an iron nail that rusts slowly over many months with a disposable heat pack whose iron powder rusts very fast, and showing that both are the same rusting reaction. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「ちがうのは、さびる速さ」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a small gap between them and with their tops and bottoms lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about two fifths of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「くぎ」 in large bold text. Just above the right frame, centered on it, write 「袋を開けたカイロ」 in large bold text.

The left frame shows a nail. In the lower part of the frame, draw one thin straight horizontal dark brown line, about four fifths of the frame's width long, centered: this is where the nail lies. On this line lies one iron nail, about three fifths of the frame's width long, centered: a flat round head at its left end, a straight shaft, and a pointed tip at its right end, all flat light teal with a dark brown outline. On the nail there are about four small irregular rust patches in the flat shadow tone, together covering only about one fifth of the nail; the rest of the nail is plain light teal. Just above the middle of the nail, draw exactly two small, thin, short wavy terracotta orange heat arrows with a thin dark brown outline, side by side, pointing straight up, each only about one eighth of the frame's height long, starting just above the nail. These two small arrows are the only heat arrows in the left frame. Below the line, under one rust patch, write 「さび」 with one thin straight dark brown leader line that ends on that rust patch. To the right of the two small heat arrows, write 「熱」 with one short thin dark brown leader line that ends on the right small arrow.

Below the left frame, centered on it, write 「何か月もかけて、ゆっくりさびる」 in bold on one line and 「熱は少しずつ」 on the next line.

The right frame shows a heat pack whose outer bag has already been opened and removed. In the left half of the frame, in its lower part, draw one heat pack seen from the front: one plain cream rounded-rectangle pouch with a dark brown outline, standing upright, about one third of the frame's width wide and about half of the frame's height tall, with a thin dark brown seam line just inside its edge and about thirty tiny dark brown dots in neat rows on its front, which are its tiny air holes. There is nothing else on the pouch: no text, no logo, no picture, no pattern and no face. From the top edge and from the upper part of the left side of the pouch, draw exactly eight thick, long wavy terracotta orange heat arrows with a thin dark brown outline, fanning out upward and up to the left, each about one third of the frame's height long and clearly much thicker and longer than the two small arrows in the left frame. All eight arrows stay inside the frame and do not touch the close-up circle.

In the right half of the right frame, centered vertically, draw one round close-up circle with a cream fill and a thick dark brown outline, about two fifths of the frame's width in diameter, not overlapping the pouch or the heat arrows. On the right part of the pouch's front, draw one small circle with a thin dark brown outline, and connect it to the top and the bottom of the close-up circle with two thin straight dark brown lines, so that the close-up circle shows the inside of the pouch, greatly enlarged. The close-up circle is not a magnifying glass: there is no handle, no lens rim and no shine. Inside the close-up circle, draw about twelve round iron grains packed close together, each about one sixth of the circle's diameter wide. Every grain is mostly covered with flat shadow-tone rust, with only a small part of plain light teal iron still showing. Just above the close-up circle, write 「中の鉄の粉」 with one thin dark brown leader line that ends on one grain. Just below the close-up circle, write 「さび」 with one thin dark brown leader line that ends on the rust of one grain. In the upper part of the frame, between the heat arrows and the close-up circle, write 「熱」 with one short thin dark brown leader line that ends on the nearest heat arrow.

Below the right frame, centered on it, write 「ものすごく速くさびる」 in bold on one line and 「熱がたくさん出る」 on the next line.

At the bottom of the image, below the texts under both frames, draw one wide rounded rectangle box with a cream fill and a dark brown outline, centered, about four fifths of the image width wide. Inside the box, write three centered lines: 「どちらも同じ反応」 in bold on the first line; 「鉄+酸素+水→さび」 in large bold text on the second line; and 「さびるとき、熱が出る」 on the third line. In the second line, the two plus signs and the one right-pointing arrow are written exactly as shown, in this order: iron, plus, oxygen, plus, water, arrow, rust. The arrow points from the left part to さび on the right.

Keep a clear empty margin above the title, below the box and at the left and right edges, about one twentieth of the image height, so that no text, frame, arrow or box touches or is cut off by the edges. Labels must not overlap the nail, the pouch, the grains or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, red, pink, yellow, gold, green, yellow-green, light blue, sky blue, blue or purple, and do not use gradients, metallic shine, glows, sparkles, soft shading or transparency that create new colors. Every outline, line, arrow outline and letter is dark brown, never black or gray. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Iron, whether it is a nail, a lump of iron or a grain or piece of iron powder, is always flat light teal (#92b5ab) with a dark brown outline, never gray, silver, black or shiny. Rust is always irregular flat shadow-tone (#bf673c) patches on the iron, never red. Heat is shown only by wavy terracotta orange (#e08454) arrows with a thin dark brown outline, like gentle warm waves; they are never flames, fire, sparks, steam clouds or smoke. Oxygen, only where this prompt asks for it, is always tiny round flat deep teal (#3a6960) dots with a thin cream border, and arrows that show oxygen moving are deep teal with a thin cream border; oxygen is never written as a chemical formula. A thick deep teal edge along a surface, only where this prompt asks for it, marks the surface that touches the air. Activated carbon, only where this prompt asks for it, is small flat dark brown chunks with bumpy edges. Water-holding granules, only where this prompt asks for them, are cream rounded chunks made of a few thin stacked wavy layers drawn with dark brown lines, like a tiny sponge. Salt, only where this prompt asks for it, is tiny cream squares with a dark brown outline. A castella sponge cake, only where this prompt asks for it, is a plain rectangular loaf with a flat terracotta orange sponge and a thin shadow-tone top crust. The heat pack is always a plain cream pouch with a dark brown outline and no printing at all: no brand name, no logo, no characters, no pictures, no pattern, no barcode, no instructions and no design of any real product. The outer bag of the heat pack, only where this prompt asks for it, is drawn in a cut view as one thick solid dark brown line with no holes. Never give the iron, the nail, the pouch, the grains, the cake or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, fingers, feet, faces, skin or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and warm, suitable for children, and nothing should look scary or dangerous: no burns, no red skin, no bandages, no wounds and no warning signs. Do not draw fire, flames, candles, matches, lighters, stoves, heaters, kotatsu tables, blankets, beds, batteries, electric wires, cords, plugs, light bulbs, lightning bolts, thermometers, temperature numbers, clocks, calendars, weighing scales, steel wool, magnets, tools, hammers, scissors, bicycles, fences, shoes, socks, clothes, plants, soil, rain, snow, the Sun, clouds, magnifying glasses, chemical formulas, logos, maps, flags or anything else that this prompt does not ask for. In this image, there is no outer bag, there are no oxygen dots, no water drops, no activated carbon, no water-holding granules, no salt and no castella, the only heat arrows are the two small ones above the nail and the eight large ones from the pouch, and the only terracotta orange in the image is in these heat arrows.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「ちがうのは、さびる速さ」「くぎ」「袋を開けたカイロ」「何か月もかけて、ゆっくりさびる」「熱は少しずつ」「中の鉄の粉」「ものすごく速くさびる」「熱がたくさん出る」「どちらも同じ反応」「鉄+酸素+水→さび」「さびるとき、熱が出る」, and the labels 「さび」 and 「熱」, each written exactly twice, once in the left frame and once in the right frame. The plus signs and the arrow in 鉄+酸素+水→さび may be drawn either narrow or full width. Do not draw any numbers, temperatures, times, units, step numbers, other text, letters, English words, chemical formulas or chemical symbols, color codes or brand names anywhere in the image, and nothing written on the pouch. The heat arrows, the close-up circle, the connecting lines, the box and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **熱の矢印の量(最重要)**: 左(くぎ)の熱の矢印が**細く短く2本だけ**、右(カイロ)が**太く長く8本ほど**か。左右が逆・同じくらいなら不採用(本文30〜32行目と正反対になる)。
  下記チェックリストの測定コマンドで、テラコッタの画素数を左半分・右半分でくらべる(右÷左が3以上を目安)。
- **反応の式(最重要)**: 囲みの2行目が「鉄+酸素+水→さび」か。「酸素」「水」の抜け、順番の入れかわり、矢印の向きの逆(「さび→鉄」)、化学式(Fe・O₂・H₂O)・「酸化」への置きかえが無いか。
  「+」「→」が全角・半角どちらで描かれても可。1行目「どちらも同じ反応」、3行目「さびるとき、熱が出る」があるか。
- **熱源(最重要)**: 炎・火花・湯気の雲・煙・電池・電線・コード・電球が描かれていないか。熱がテラコッタの波形の矢印だけで表されているか。
- **さびの描き方(最重要)**: くぎのさびのまだらが少し(全体の一部)で、拡大の丸の中のつぶはほとんどがさびの色か。左右で逆(くぎが真っ赤茶・粉がきれいなまま)になっていないか。
  さびが陰影色(赤・ピンクになっていないか)、鉄が淡ティール(灰色・銀色・黒になっていないか)か。
- **袋(最重要)**: 袋に文字・ロゴ・商品名・模様が無いか。外袋・袋の切れはしが描かれていないか。拡大の丸が袋とつながる線で結ばれ、虫めがね(柄・レンズ)になっていないか。
- ラベルの対応: 左の「さび」→くぎのさびのまだら、左の「熱」→小さな矢印、「中の鉄の粉」→拡大の丸のつぶ、右の「さび」→つぶのさびの部分、右の「熱」→大きな矢印。
  見出し「くぎ」「袋を開けたカイロ」と、下の「何か月もかけて、ゆっくりさびる/熱は少しずつ」「ものすごく速くさびる/熱がたくさん出る」の左右が合っているか。
- 文字(ちがうのは、さびる速さ/くぎ/袋を開けたカイロ/何か月もかけて、ゆっくりさびる/熱は少しずつ/中の鉄の粉/ものすごく速くさびる/熱がたくさん出る/どちらも同じ反応/鉄+酸素+水→さび/さびるとき、熱が出る/さび/熱)が崩れていないか
  (「速」が「連」「束」に、「袋」が「装」「衣」に、「鉄」「粉」「酸素」「熱」「反応」の字形、「くぎ」「さび」「ちが」「ず」「ご」の濁点、「っ」の小ささ、「カイロ」の「ロ」に注意)、端で切れていないか。
  数字・英字・色コード・化学式が紛れ込んでいないか。
- 人物・手・顔(くぎ・袋・つぶに目や口)・温度計・自転車・さくが描かれていないか。
- **熱の矢印の量・反応の式・熱源・さびの描き方のどれかが再生成でも直らない場合は、該当部分を PIL で直す**
  (余計な熱の矢印・炎は背景のクリームで塗りつぶし、熱の矢印は波線と三角形で描き直す。式の文字の崩れは囲みの中をクリームで塗りつぶして IPAゴシックで書き直す。
  IPAGothic に「鉄」「酸」「素」「速」「袋」「熱」「応」「+」「→」のグリフがあることは確認済み)。
  くぎ・袋・拡大の丸・つぶが崩れている場合は、図全体を PIL で作図し直せる(枠=角丸の四角、くぎ=円と長方形と三角形、さび=小さな多角形、袋=角丸の四角と点の並び、拡大の丸=円と2本の線、つぶ=円)。

---

## 3. 解説イラスト2: カイロの袋の中(断面図)(`illustrations/kairo-02.png`)

本文該当箇所: 65行目の📎(「カイロの袋の中には、何が入っている?」節の末尾、「熱を出すのは、鉄の粉だけです。ほかの材料は、鉄の粉がうまくさびるように手伝っています。」の直後)。マーカーの文言:
「カイロの断面図。いちばん外に「外袋」、その内側に小さな穴のあいた「内袋」。内袋の中に鉄の粉・活性炭・水をふくんだ保水剤・塩がまざっている。外袋を開けたあと、内袋の穴から酸素〈O₂のつぶ〉が入り、活性炭のまわりに集まって鉄の粉にとどき、熱の矢印が外へ出る様子」

本文との対応:
- 袋の中のおもな材料と役目(東京都の資料): 鉄の粉=さびることで熱を出す主役、水と塩類=鉄の粉がさびる速さを上げる、活性炭=空気の中の酸素を集めてこくする、保水剤=水をふくんでおき、鉄の粉がべたべたになるのを防ぐ(本文56〜61行目)。
  熱を出すのは鉄の粉だけ(本文63行目)。
- 活性炭は空気の中の酸素を吸着し、鉄の粉のまわりの酸素をこくしている(本文105行目)。→ 酸素のつぶを活性炭のまわりに集め、そのいくつかが鉄の粉にふれる。
- 保水剤は、水をふくんだ小さなスポンジを粉の中にまぜておくようなもの(本文115行目)。→ 層の重なったスポンジのようなかたまり。
- 売っているカイロは外側の袋で空気から守られている。外側の袋は空気をさえぎるためのもの(本文125〜127行目)。外の袋を開けると中の袋が空気にふれ、中の袋の小さな穴から酸素が入ってきて、鉄の粉がさびはじめる(本文129〜131行目)。
- 本文133〜137行目の温度・時間の調整、くつ用カイロ、117行目の観葉植物の土、119行目の業界団体は描かない(マーカーの範囲外)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **外袋が開いている(最重要)**: 外袋は上がすっかり開いたU字の太い線。上の両はしは破いたぎざぎざのふちで、少し外へ開く。上を横切る線・ふた・とじ目は無い。外袋の線には穴もすき間も無い。
- **内袋の穴(最重要)**: 内袋の壁(クリームの帯)の**上の面にだけ、帯がはっきり切れたすき間が5つ**。左・右・下の面に穴は無い。
- **酸素の通り道(最重要)**: 酸素の矢印3本は、口の上の空気から**まっすぐ下へ、開いた口を通り、それぞれ別の穴を通って、内袋の中で止まる**。外袋の線・内袋の壁(穴以外)を横切る矢印・つぶは無い。
  外袋の左右・下の外側に酸素のつぶを描かない。
- **酸素は活性炭のまわりに集まる**: 内袋の中の酸素のつぶは、活性炭のかたまり4つのまわりに3〜4つずつくっつき、そのいくつかがとなりの鉄の粉にもふれる。
- **材料の取り違え(最重要)**: 鉄の粉=淡ティールの小さな丸(およそ30)、活性炭=ダークブラウンのでこぼこのかたまり(4つ)、保水剤=層の重なったクリームのかたまり(3つ)、塩=クリームの小さな四角(およそ6つ)。
  ラベルの引き出し線がそれぞれ正しいものを指す。
- **熱(最重要)**: 熱の矢印は外袋の左右の外側から外へ4本だけ。口・穴を通る熱の矢印は無い。炎・電池・電線・コード・ヒーターを描かない。
- 鉄の粉のつぶにさびの色をつけない。数字・温度・化学式・商品名・ロゴを描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children showing a disposable heat pack cut straight through, so that we can see its layers and what is inside, just after its outer bag has been opened. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「カイロの袋の中」 in bold dark brown.

The cut heat pack is in the left part of the image: it spans from about one eighth to about three fifths of the image width, and from about three tenths to about four fifths of the image height. The right part of the image, from about two thirds of the image width to the right edge, is kept for labels.

The outer bag is drawn as one thick solid dark brown line that forms a wide U shape: a straight left wall, a flat bottom and a straight right wall, with rounded bottom corners. This line has no holes and no gaps anywhere. The top of the outer bag is wide open: it has been torn open along its whole top, so the upper ends of the left wall and the right wall each end in a short jagged torn edge that bends a little outward, and there is no line, lid or seal across the top. Nothing closes the top.

Inside the outer bag, with a clear cream space between them on the left, the right and the bottom, draw the inner pouch in the cut view: one rounded rectangle wall drawn as a cream band about twice as thick as the outer bag's line, with a dark brown edge on both sides of the band, going all the way around. The top side of the inner pouch is at about the same height as the torn edges of the outer bag, so it faces the open air above. In the top side only, there are exactly five small holes, evenly spaced: at each hole, the cream band and both of its dark brown edges are clearly cut through, leaving a small cream gap, so that one can see straight through the wall. The left side, the right side and the bottom side of the inner pouch have no holes.

Fill the inside of the inner pouch with a mixture, spread evenly and not sticking out of the pouch: about thirty iron grains, which are small light teal circles with a dark brown outline, all about the same size; exactly four activated carbon chunks, which are small flat dark brown chunks with bumpy edges, a little bigger than an iron grain; exactly three water-holding granules, which are cream rounded chunks made of a few thin stacked wavy layers drawn with dark brown lines, about twice as big as an iron grain; and about six salt grains, which are tiny cream squares with a dark brown outline, smaller than an iron grain. The iron grains have no rust color.

In the air above the opening, between the title and the opening, draw about twelve oxygen dots, spread out. Draw exactly three deep teal oxygen arrows with a thin cream border that start in the air among these dots, go straight down through the open top of the outer bag without touching its torn edges, and each pass through a different hole in the top side of the inner pouch, ending just inside the pouch. Inside the pouch, three or four oxygen dots sit close around each of the four activated carbon chunks, touching it, and a few of these oxygen dots also touch the iron grains next to the carbon chunks. No oxygen arrow and no oxygen dot crosses the outer bag's line, and none crosses the wall of the inner pouch except through the five holes. There are no oxygen dots outside the outer bag on its left, right or bottom side.

Show heat with exactly four wavy terracotta orange heat arrows with a thin dark brown outline: in the lower half of the bag, two arrows start just outside the left wall of the outer bag and point left, away from the bag, and two arrows start just outside the right wall of the outer bag and point right, away from the bag. Each is about one twelfth of the image width long. These four are the only heat arrows. No heat arrow goes through the open top or through the holes, and no arrow crosses the walls.

Labels around the bag, each in dark brown with one thin straight dark brown leader line: to the left of the outer bag, in its upper half, write 「外袋」 with a leader line that ends on the left wall of the outer bag. Above and to the left of the left torn edge, write 「開けた口」 with a leader line that ends on the left torn edge. To the left of the oxygen dots above the opening, write 「酸素」 with a leader line that ends on one oxygen dot. Above and to the right of the right torn edge, write 「内袋」 with a leader line that goes down through the open top and ends on the top side of the inner pouch near its right end, and below it write 「小さな穴」 with a leader line that goes down through the open top and ends in the rightmost hole. Below the two left heat arrows, write 「熱」 with a short leader line that ends on the lower left heat arrow.

Labels in the right part of the image, from top to bottom, evenly spaced and left-aligned, each with one thin straight dark brown leader line that starts at the label and ends on one example of that material inside the inner pouch: first 「鉄の粉」 in bold with 「さびて熱を出す」 on the next line, leader line ending on one light teal iron grain; then 「活性炭」 in bold with 「酸素を集める」 on the next line, leader line ending on one dark brown carbon chunk; then 「水をふくんだ保水剤」 in bold, leader line ending on one layered cream granule; then 「塩」 in bold with 「さびを速める」 on the next line, leader line ending on one tiny cream square. These leader lines are thin, straight and without arrowheads; where they cross the outer bag's line and the wall of the inner pouch, those lines stay unbroken.

At the bottom of the image, centered across the whole width, write 「外袋を開けると、穴から酸素が入って、鉄の粉がさびはじめる」 in bold.

Keep a clear empty margin above the title, below the bottom sentence and at the left and right edges, about one twentieth of the image height, so that no text, bag, arrow or dot touches or is cut off by the edges. Labels must not overlap the bag, the pouch, the grains, the dots or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, red, pink, yellow, gold, green, yellow-green, light blue, sky blue, blue or purple, and do not use gradients, metallic shine, glows, sparkles, soft shading or transparency that create new colors. Every outline, line, arrow outline and letter is dark brown, never black or gray. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Iron, whether it is a nail, a lump of iron or a grain or piece of iron powder, is always flat light teal (#92b5ab) with a dark brown outline, never gray, silver, black or shiny. Rust is always irregular flat shadow-tone (#bf673c) patches on the iron, never red. Heat is shown only by wavy terracotta orange (#e08454) arrows with a thin dark brown outline, like gentle warm waves; they are never flames, fire, sparks, steam clouds or smoke. Oxygen, only where this prompt asks for it, is always tiny round flat deep teal (#3a6960) dots with a thin cream border, and arrows that show oxygen moving are deep teal with a thin cream border; oxygen is never written as a chemical formula. A thick deep teal edge along a surface, only where this prompt asks for it, marks the surface that touches the air. Activated carbon, only where this prompt asks for it, is small flat dark brown chunks with bumpy edges. Water-holding granules, only where this prompt asks for them, are cream rounded chunks made of a few thin stacked wavy layers drawn with dark brown lines, like a tiny sponge. Salt, only where this prompt asks for it, is tiny cream squares with a dark brown outline. A castella sponge cake, only where this prompt asks for it, is a plain rectangular loaf with a flat terracotta orange sponge and a thin shadow-tone top crust. The heat pack is always a plain cream pouch with a dark brown outline and no printing at all: no brand name, no logo, no characters, no pictures, no pattern, no barcode, no instructions and no design of any real product. The outer bag of the heat pack, only where this prompt asks for it, is drawn in a cut view as one thick solid dark brown line with no holes. Never give the iron, the nail, the pouch, the grains, the cake or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, fingers, feet, faces, skin or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and warm, suitable for children, and nothing should look scary or dangerous: no burns, no red skin, no bandages, no wounds and no warning signs. Do not draw fire, flames, candles, matches, lighters, stoves, heaters, kotatsu tables, blankets, beds, batteries, electric wires, cords, plugs, light bulbs, lightning bolts, thermometers, temperature numbers, clocks, calendars, weighing scales, steel wool, magnets, tools, hammers, scissors, bicycles, fences, shoes, socks, clothes, plants, soil, rain, snow, the Sun, clouds, magnifying glasses, chemical formulas, logos, maps, flags or anything else that this prompt does not ask for. In this image, there is no nail, no castella, no rust color and no thick deep teal edge; the only deep teal is in the oxygen dots and the three oxygen arrows; the only terracotta orange is in the four heat arrows; there are no water drops; and nothing is drawn as a separate torn-off strip of the outer bag.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「カイロの袋の中」「外袋」「開けた口」「酸素」「内袋」「小さな穴」「熱」「鉄の粉」「さびて熱を出す」「活性炭」「酸素を集める」「水をふくんだ保水剤」「塩」「さびを速める」「外袋を開けると、穴から酸素が入って、鉄の粉がさびはじめる」. Do not draw any numbers, temperatures, times, units, step numbers, other text, letters, English words, chemical formulas or chemical symbols, color codes or brand names anywhere in the image. The arrows, the dots, the bag lines and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **外袋が開いているか(最重要)**: 外袋の線が**上の開いたU字**で、上の両はしが破いたぎざぎざのふちになっているか。上を横切る線・ふた・とじ目があって袋が閉じて見える図は不採用
  (閉じた外袋の中へ酸素が入る絵は、本文127行目「外側の袋は、空気をさえぎるためのもの」と正反対)。外袋の線に穴・すき間が無いか。
- **内袋の穴(最重要)**: 内袋の壁の上の面に、帯がはっきり切れたすき間(穴)が5つほどあるか。穴が無い・点線のふちだけで切れて見えない、は不採用(本文129行目)。左・右・下の面に穴が無いか。
- **酸素の通り道(最重要)**: ディープティールの矢印3本が、空気 → 開いた口 → 内袋の穴 → 内袋の中、の順に通っているか。外袋の線や内袋の壁(穴以外)を横切る矢印・つぶ、
  外袋の左右・下の外側の酸素のつぶ、外袋と内袋のあいだにたまった酸素のつぶ、が無いか。矢印が上向き(酸素が出ていく向き)になっていないか。
- **材料の取り違え(最重要)**: 「鉄の粉/さびて熱を出す」→淡ティールの小さな丸、「活性炭/酸素を集める」→ダークブラウンのでこぼこのかたまり、
  「水をふくんだ保水剤」→層の重なったクリームのかたまり、「塩/さびを速める」→クリームの小さな四角、を指しているか。引き出し線の行き先が入れかわっていたら不採用。
  「さびて熱を出す」が鉄の粉以外(活性炭・塩)についていないか(本文63行目「熱を出すのは、鉄の粉だけ」)。
- **酸素と活性炭(最重要)**: 内袋の中の酸素のつぶが、活性炭のまわりに集まっているか。酸素のつぶが袋の中に1つも無い・活性炭と離れてばらばら、は再生成か PIL で直す。
- **熱(最重要)**: 熱の矢印がテラコッタの波形で、外袋の左右の外側から外へ向いているか(口・穴を通る熱の矢印が無いか)。炎・電池・電線・コード・ヒーター・電球が描かれていないか。
- ラベルの対応: 「外袋」→外袋の線、「開けた口」→破いたふち、「内袋」→内袋の壁、「小さな穴」→穴のすき間、「酸素」→つぶ、「熱」→熱の矢印。
- 文字(カイロの袋の中/外袋/開けた口/酸素/内袋/小さな穴/熱/鉄の粉/さびて熱を出す/活性炭/酸素を集める/水をふくんだ保水剤/塩/さびを速める/まとめの文)が崩れていないか
  (「袋」が「装」に、「炭」が「灰」「岸」に、「剤」が「済」「斉」に、「穴」が「空」「六」に、「塩」が「土」「温」に、「酸素」「集」「保」「速」の字形、「さび」「ふくんだ」「はじめる」の濁点、「カイロ」の「ロ」に注意)、端で切れていないか。
  数字・英字(O₂ を含む)・色コード・化学式・「バーミキュライト」「塩類」「吸着」の文字が紛れ込んでいないか。
- 配色: 鉄の粉が淡ティール(灰色・黒になっていないか)、活性炭がダークブラウン(黒になっていないか)、酸素がディープティール(青・水色になっていないか)、熱の矢印がテラコッタ、袋がクリーム、鉄の粉にさびの色が無いか。
- 人物・手・顔(つぶ・袋に目や口)・商品名・ロゴ・温度計・数字が描かれていないか。
- **外袋の口・内袋の穴・酸素の通り道・材料の取り違えのどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (外袋=太い線のU字と、ぎざぎざの短い折れ線、内袋=角丸の四角の帯〈上の面に5つのすき間〉、鉄の粉=円、活性炭=でこぼこの多角形、保水剤=角丸の四角と波線、塩=小さな四角、
  酸素=小さな円、矢印=線と三角形、熱の矢印=波線と三角形で、座標計算で正確に描ける。
  1200×900 のときの目安: 外袋は x=170〜690・y=270〜740(線の太さ10、角の丸み40、上の両はしに高さ30ほどのぎざぎざ)、内袋は x=210〜650・y=290〜700(帯の太さ20)、
  穴は上の帯に幅22ほどで5つ(中心 x=283/357/430/503/577、等間隔)、酸素のつぶは y=130〜240 の空気に12ほど、酸素の矢印は y=190 から穴を通って y=330 まで、
  熱の矢印は y=560/640 で x=160→70 と x=700→770、右のラベルは x=800〜1170。
  文字は IPAゴシックで描く。IPAGothic に「袋」「炭」「剤」「穴」「塩」「酸」「素」「集」「保」「速」「熱」のグリフがあることは確認済み)。
  引き出し線の行き先だけの誤りは、その線を背景・袋の中の色で塗りつぶして引き直す。文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 4. 解説イラスト3: 粉にすると、酸素にふれる面が広くなる(`illustrations/kairo-03.png`)

本文該当箇所: 83行目の📎(「なぜ、鉄を「粉」にするの?」節の末尾、「ニュージーランドの大学の化学の先生も、同じ説明をしています。カイロに粉の鉄を使うのは、この広さをふやして、反応を速めるためです。」の直後)。マーカーの文言:
「左に鉄のかたまり〈酸素にふれる外側だけ色をつける〉、右に同じ量の鉄を細かい粉にしたもの〈1つぶ1つぶの表面すべてに色がつく〉。下に、カステラ1本と、切り分けたカステラのたとえを小さく添える」

本文との対応:
- カギは、鉄が空気にふれている面の広さ。さびる反応は、鉄の表面の、酸素にふれているところで起こる(本文71行目)。
- くぎのようなかたまりだと、酸素にふれるのは外側だけ。内側の鉄には酸素がとどかない(本文73行目)。
- 大きなカステラを小さく切り分けると、切り口の分だけ外に出る面がふえる(本文75行目)。
- 細かい粉にすると、同じ重さの鉄でも、酸素にふれる面がぐんと広くなる(本文77行目)。ふれる面が広いほど、たくさんの場所で同時にさびが進み、熱も一度にたくさん出る(本文79行目)。
- 本文81行目の大学の先生、218行目の※注記(かたまりの表面のうすい膜)は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **かたまりの塗り分け(最重要)**: 左のかたまりは、**外側のふちだけ**がディープティールの太い帯で、中は淡ティールのまま。かたまり全体をディープティールでぬらない。かたまりの中に酸素のつぶを描かない。
- **粉の塗り分け(最重要)**: 右の小さな四角は、**どれもふちの全体(4辺とも)**がディープティールの太い帯。一部の辺だけ・外側の列だけ、にしない。
- **同じ重さ**: 右は、左のかたまりと同じ四角を縦横5つずつに分けた25個の小さな四角(1つの辺がかたまりの五分の一)。すきまをあけて並べる。
- **カステラ**: 「カステラまるごと」は1本、「切り分けたカステラ」は同じ1本を5切れに分けたもの。どちらも外に出ている面(切り口を含む)をディープティールの太いふちで示す。
- 数字・化学式・熱の矢印・さびの色・炎は描かない(このイラストは「面の広さ」だけを示す)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children comparing one lump of iron with the same weight of iron broken into small pieces, to show that breaking iron into powder makes much more of its surface touch the air, with a small castella sponge cake example at the bottom. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「粉にすると、酸素にふれる面が広くなる」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a gap between them and with their tops and bottoms lined up. Each frame is a rounded rectangle about two fifths of the image width wide and about two fifths of the image height tall, with a cream fill and a dark brown outline. In the gap between the two frames, draw one thick dark brown arrow pointing right. Just above the left frame, centered on it, write 「鉄のかたまり」 in bold. Just above the right frame, centered on it, write 「同じ重さの鉄を、細かい粉に」 in bold.

In the center of the left frame, draw one square lump of iron, seen as if cut straight through, each side about half of the frame's height long, flat light teal with a dark brown outline. Along all four sides of the square, just inside its outline, draw a thick deep teal edge band, about one twelfth of the square's side thick; everything inside this band is plain light teal. Around the outside of the square, draw about ten oxygen dots close to it, some touching its outer edge; there are no oxygen dots inside the square. In the middle of the square, write 「中には」 on one line and 「酸素がとどかない」 on the next line, in dark brown. Above the square, at its upper left, write 「酸素」 with one thin straight dark brown leader line that ends on one oxygen dot. Below the square, write 「酸素にふれる面」 with one thin straight dark brown leader line that ends on the deep teal edge band of the bottom side.

In the right frame, draw the same amount of iron cut into exactly twenty-five small square pieces, in five rows of five, each piece's side one fifth of the side of the lump in the left frame, arranged in a neat square grid with cream gaps between the pieces about half as wide as a piece, the whole grid centered in the frame. Every piece is flat light teal with a dark brown outline and has a thick deep teal edge band along all four of its sides, just inside its outline, so that every small piece is mostly deep teal with only a small light teal center. Every piece looks the same: the pieces in the middle of the grid have the deep teal band on all four sides too. In the gaps between the pieces and around the grid, draw about fifteen oxygen dots, some touching the pieces. There are no labels inside the right frame.

Below the left frame, centered on it, write 「外側だけが、酸素にふれる」 in bold. Below the right frame, centered on it, write 「どのつぶも、酸素にふれる」 in bold on one line and 「ふれる面が、ぐんと広くなる」 in bold on the next line.

In the lower part of the image, below these texts, draw a small castella example in one row, smaller than the frames. At the left end of the row, write 「カステラで考えると」 in bold. To the right of it, draw one whole castella loaf seen from the side: a long rectangle about one quarter of the image width long and about one sixth as tall as it is long, with a flat terracotta orange sponge and a thin shadow-tone crust along its top, and a thick deep teal edge along all four of its sides. Below the whole loaf, write 「カステラまるごと」. To the right of the whole loaf, draw one thick dark brown arrow pointing right. To the right of the arrow, draw the same loaf cut into exactly five equal slices, standing side by side in a row with small cream gaps between them, each slice with the same terracotta orange sponge, the thin shadow-tone crust on its top, and a thick deep teal edge along all four of its sides, including both cut faces. Below the slices, write 「切り分けたカステラ」. Below the whole castella row, centered across the image, write 「切り口の分だけ、外に出る面がふえる」 in bold.

Keep a clear empty margin above the title, below the bottom sentence and at the left and right edges, about one twentieth of the image height, so that no text, frame, square, piece or cake touches or is cut off by the edges. Labels must not overlap the lump, the pieces, the dots or the cake, except for the thin leader lines and the text written inside the lump.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as gray, silver, black, white, red, pink, yellow, gold, green, yellow-green, light blue, sky blue, blue or purple, and do not use gradients, metallic shine, glows, sparkles, soft shading or transparency that create new colors. Every outline, line, arrow outline and letter is dark brown, never black or gray. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Air is always plain cream. Iron, whether it is a nail, a lump of iron or a grain or piece of iron powder, is always flat light teal (#92b5ab) with a dark brown outline, never gray, silver, black or shiny. Rust is always irregular flat shadow-tone (#bf673c) patches on the iron, never red. Heat is shown only by wavy terracotta orange (#e08454) arrows with a thin dark brown outline, like gentle warm waves; they are never flames, fire, sparks, steam clouds or smoke. Oxygen, only where this prompt asks for it, is always tiny round flat deep teal (#3a6960) dots with a thin cream border, and arrows that show oxygen moving are deep teal with a thin cream border; oxygen is never written as a chemical formula. A thick deep teal edge along a surface, only where this prompt asks for it, marks the surface that touches the air. Activated carbon, only where this prompt asks for it, is small flat dark brown chunks with bumpy edges. Water-holding granules, only where this prompt asks for them, are cream rounded chunks made of a few thin stacked wavy layers drawn with dark brown lines, like a tiny sponge. Salt, only where this prompt asks for it, is tiny cream squares with a dark brown outline. A castella sponge cake, only where this prompt asks for it, is a plain rectangular loaf with a flat terracotta orange sponge and a thin shadow-tone top crust. The heat pack is always a plain cream pouch with a dark brown outline and no printing at all: no brand name, no logo, no characters, no pictures, no pattern, no barcode, no instructions and no design of any real product. The outer bag of the heat pack, only where this prompt asks for it, is drawn in a cut view as one thick solid dark brown line with no holes. Never give the iron, the nail, the pouch, the grains, the cake or anything else a face, eyes, a mouth, arms or legs: this is a science picture, not a character picture. Do not draw any people, children, hands, fingers, feet, faces, skin or human bodies anywhere in the image, and do not draw animals or insects. The mood is calm, gentle and warm, suitable for children, and nothing should look scary or dangerous: no burns, no red skin, no bandages, no wounds and no warning signs. Do not draw fire, flames, candles, matches, lighters, stoves, heaters, kotatsu tables, blankets, beds, batteries, electric wires, cords, plugs, light bulbs, lightning bolts, thermometers, temperature numbers, clocks, calendars, weighing scales, steel wool, magnets, tools, hammers, scissors, bicycles, fences, shoes, socks, clothes, plants, soil, rain, snow, the Sun, clouds, magnifying glasses, chemical formulas, logos, maps, flags or anything else that this prompt does not ask for. In this image, there is no heat pack, no outer bag, no nail, no heat arrows, no rust, no activated carbon, no water-holding granules and no salt; there are no plates, knives or forks with the castella; and the only things drawn are the two frames with the lump and the pieces, the oxygen dots, the two dark brown arrows, the castella loaf and slices, the leader lines and the text.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「粉にすると、酸素にふれる面が広くなる」「鉄のかたまり」「同じ重さの鉄を、細かい粉に」「中には」「酸素がとどかない」「酸素」「酸素にふれる面」「外側だけが、酸素にふれる」「どのつぶも、酸素にふれる」「ふれる面が、ぐんと広くなる」「カステラで考えると」「カステラまるごと」「切り分けたカステラ」「切り口の分だけ、外に出る面がふえる」. Do not draw any numbers, counts, units, step numbers, other text, letters, English words, chemical formulas or chemical symbols, color codes or brand names anywhere in the image. The arrows, the dots, the edge bands and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **かたまりの塗り分け(最重要)**: 左のかたまりが、**外側のふちだけ**ディープティールの太い帯で、中が淡ティールか。かたまり全体がディープティール・中まで色がついている図は不採用
  (本文73行目「内側の鉄には、酸素がとどきません」と食い違う)。かたまりの中に酸素のつぶが無いか。
- **粉の塗り分け(最重要)**: 右の小さな四角が、**どれも4辺ともディープティールの帯**か。外側の列だけ・一部の辺だけに色がついている図は不採用(本文77行目「酸素にふれる面がぐんと広くなる」が伝わらない)。
  下記チェックリストの測定コマンドで、ディープティールの画素数を左右でくらべる(右÷左が2以上を目安)。
- **同じ重さ(最重要)**: 右の四角が縦横5つずつ(25個)ほどで、1つの大きさがかたまりの辺の五分の一ほどか。右の四角がかたまりと同じくらい大きい・数が極端に少ない、になっていないか。
  丸いつぶで描かれた場合は、つぶのふち全体がディープティールで、全体の量がかたまりと同じくらいに見えれば許容。
- **カステラ(最重要)**: 「カステラまるごと」が1本、「切り分けたカステラ」がそれと同じ長さを5切れに分けたものか。切り分けたほうの、**切り口の面にもディープティールのふち**があるか
  (切り口にふちが無いと「切り口の分だけ、外に出る面がふえる」が伝わらない)。皿・ナイフ・フォークが描かれていないか。
- ラベルの対応: 「酸素」→つぶ、「酸素にふれる面」→かたまりのディープティールの帯、「中には/酸素がとどかない」→かたまりの中。
  見出し「鉄のかたまり」「同じ重さの鉄を、細かい粉に」と、下の「外側だけが、酸素にふれる」「どのつぶも、酸素にふれる/ふれる面が、ぐんと広くなる」の左右が合っているか。
- 文字(粉にすると、酸素にふれる面が広くなる/鉄のかたまり/同じ重さの鉄を、細かい粉に/中には/酸素がとどかない/酸素/酸素にふれる面/外側だけが、酸素にふれる/どのつぶも、酸素にふれる/ふれる面が、ぐんと広くなる/カステラで考えると/カステラまるごと/切り分けたカステラ/切り口の分だけ、外に出る面がふえる)が崩れていないか
  (「粉」が「紛」に、「面」が「而」「画」に、「重」が「量」に、「酸素」「鉄」「側」「細」「考」「切」の字形、「ど」「ぐ」「ご」「ず」の濁点、「カステラ」の長さに注意)、端で切れていないか。
  数字(「1」「5」「25」を含む)・英字・色コード・化学式が紛れ込んでいないか。
- 配色: 鉄(かたまり・小さな四角)が淡ティール(灰色・銀色・黒になっていないか)、酸素とふちがディープティール、カステラがテラコッタのスポンジ+陰影色の焼き色か。熱の矢印・さびの色・炎が無いか。
- 人物・手・顔(かたまり・つぶ・カステラに目や口)・皿・包丁・温度計が描かれていないか。
- **かたまり・粉の塗り分けや同じ重さ・カステラの切り口のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (枠=角丸の四角、かたまり=正方形+内側の太い帯、小さな四角=正方形+内側の帯を縦横5つずつ、酸素=小さな円、カステラ=長方形+上の細い帯+太いふち、矢印=線と三角形で、座標計算で正確に描ける。
  1200×900 のときの目安: 枠は幅480・高さ360で x=60/660、y=110〜470。かたまりは1辺180・帯15。小さな四角は1辺36・帯6・すきま18。
  文字は IPAゴシックで描く。IPAGothic に「粉」「酸」「素」「面」「広」「鉄」「重」「細」「側」「考」「切」「分」のグリフがあることは確認済み)。
  文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラスト1〜3は **1200×900px**(4:3)に合わせる。生成画像のサイズを先に確かめる:
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/kairo.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/kairo-01.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/kairo-02.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/kairo-03.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になる。2026-12-23 にも同じエラーを確認済み。`/usr/bin/python3` で実行する)
- [ ] **拡大か縮小かを取り違えない**: 生成画像が目標より**小さければ拡大**、**大きければ縮小**する。過去の Gemini の解説イラストは **1152×864** で出力されており、
  これを1200×900にするのは**拡大**(倍率およそ1.04)。カバーは過去に1280×670ちょうどで出力された例がある(その場合はサイズ変更なし)。
  下のコマンドは、比がずれていれば中央を基準に上下か左右を少しだけ切り落として比を合わせ、拡大・縮小のどちらをしたかを表示する
  (霜柱の記事のプロンプト集と同じコマンド。1152×864 → 1200×900 で「拡大」、1344×768 → 切り落として1344×704 → 1280×670 で「縮小」、1280×670 → 「サイズ変更なし」と出ることを、合成した画像で確認済み)。
  引き伸ばす(縦横を別々の倍率にする)と、正方形のかたまり・小さな四角・拡大の丸がゆがむので使わない。
  **切り落としが大きくなる場合(切り落とす幅か高さが元の1割を超える場合。正方形で出力された等)はリサイズせずに再生成する**(タイトル・ラベル・コマが切れるため)。
  コマンドの引数は「元の画像・保存先・幅・高さ」。上書きする前に元の画像を残しておく。
  コマンドは下のブロック(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。字下げがあると Python がエラーになる)。イラストは引数を `illustrations/kairo-01.png illustrations/kairo-01.png 1200 900` 等に変える。

```bash
/usr/bin/python3 - covers/kairo.png covers/kairo.png 1280 670 <<'EOF'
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
- [ ] **色チェック(4枚とも)**: パレット外の緑・青(水色・空色)・白・赤・ピンク・黄色・**灰色・黒**の画素の割合を測る。
  緑・青・白・赤・ピンク・黄のどれかが **1% を超えたら**、灰が **2% を超えたら**、黒が **0.3% を超えたら**、その色の部分を目視で確認し、パレットの色に置き換えるか再生成する
  (この記事では、鉄が灰色・銀色に、さびが赤に、線や文字が黒・灰色に描かれやすい。黄色の例外色はこの記事には無いので、黄色も検出対象)。
  パレットの6色はどの判定にもかからず、灰色〈128,128,128〉〈160,160,160〉・黒〈30,30,30〉・白・赤・緑の見本色はそれぞれ検出されることを、見本の画像で確認済み。
  採用済みの画像(霜柱・冬の野菜・氷と塩のカバー、霜柱・冬の野菜・ポインセチア・雲・マンホールのイラスト)で試すと、灰は最大1.08%(線のにじみ)、黒は最大0.02%だった。
  ```bash
  for f in covers/kairo.png illustrations/kairo-01.png illustrations/kairo-02.png illustrations/kairo-03.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g),'灰',f(lambda r,g,b:max(r,g,b)-min(r,g,b)<=14 and 95<=max(r,g,b)<=225),'黒',f(lambda r,g,b:max(r,g,b)<45))" $f; done
  ```
- [ ] **イラスト1の熱の矢印の量(最重要)とイラスト3の酸素にふれる面(最重要)の測定**: パレットの色にいちばん近い画素(距離40以内)を、画像の左半分・右半分で数える。
  イラスト1は `heat`(テラコッタ=熱の矢印。くぎ・袋・さび・文字にはテラコッタを使っていない)で、**右÷左が3以上**なら合格。右÷左が1未満なら、熱の矢印の量が左右逆なので不採用。
  イラスト3は `surface`(ディープティール=酸素にふれる面と酸素のつぶ)で、下のカステラの段を除くため、高さの割合の範囲(上から0.10〜0.68)を指定する。**右÷左が2以上**なら合格。
  カステラの段の位置がずれて生成された場合は、0.68 をカステラの段の上の端の割合に変える。
  合成した図で動作確認済み(イラスト1の正しい図で右÷左 27.5、1152×864から1200×900へ拡大してJPEGで画質を落とした図で 35.7、左右を入れかえた図で 0.0。
  イラスト3の正しい図で、範囲を指定すると 3.1、拡大・JPEGの図で 3.2)。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。イラスト3は1行目を `/usr/bin/python3 - illustrations/kairo-03.png surface 0.10 0.68 <<'EOF'` に変える)

```bash
/usr/bin/python3 - illustrations/kairo-01.png heat <<'EOF'
import sys
from PIL import Image
f,mode=sys.argv[1],sys.argv[2]
im=Image.open(f).convert('RGB');W,H=im.size
y0=int(float(sys.argv[3])*H) if len(sys.argv)>3 else 0
y1=int(float(sys.argv[4])*H) if len(sys.argv)>4 else H
P={'クリーム':(0xfb,0xf3,0xe4),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c),'ティール':(0x3a,0x69,0x60),'淡ティール':(0x92,0xb5,0xab),'線':(0x48,0x36,0x28)}
key={'heat':'テラコッタ','surface':'ティール'}[mode]
T=P[key]
def near(c):
    d=sum((a-b)**2 for a,b in zip(c,T))
    return d<=40**2 and all(d<sum((a-b)**2 for a,b in zip(c,P[k]))for k in P if k!=key)
px=im.load();L=R=0
for y in range(y0,y1):
    for x in range(W):
        if near(px[x,y]):
            if x<W//2:L+=1
            else:R+=1
print('%s(%s) 左半分 %d画素 / 右半分 %d画素 / 右÷左 %s'%(f,key,L,R,('%.1f'%(R/L)) if L else '左が0'))
EOF
```
- [ ] 日本語テキスト(タイトル・ラベル・まとめの文とも)が崩れていないか拡大して確認(「捨」「温」「反応」「鉄」「粉」「速」「袋」「炭」「剤」「穴」「塩」「酸素」「面」「重」の字形、濁点、小さい「っ」、
  かぎかっこの欠落、「カイロ」の「ロ」、「+」「→」の形)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「使い捨てカイロは、なぜ温かくなるの? くぎと同じ「さび」の反応を、鉄を粉にして速めている」・44字〈空白除き43字〉。かぎかっこ1組。数字なし)
- [ ] カバーのタイトルが指定の5行で、上端・左端・右のパネルに接していないか、袋・熱の矢印・くぎがパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「heat pack」「iron」「oxygen」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **イラスト1: 熱の矢印が、くぎ=細く短く2本、カイロ=太く長く8本ほどか(上の測定コマンドで右÷左が3以上)。囲みの式が「鉄+酸素+水→さび」か(最重要)**
- [ ] **イラスト2: 外袋の上が開いていて(破いたふち、上を横切る線なし)、外袋の線に穴が無いか。内袋の上の面に穴のすき間があるか。酸素の矢印が、口 → 穴 → 内袋の中、の順に通り、外袋や内袋の壁を横切っていないか(最重要)**
- [ ] **イラスト2: 材料のラベル(鉄の粉/活性炭/水をふくんだ保水剤/塩)の引き出し線が正しいものを指しているか。酸素のつぶが活性炭のまわりに集まっているか(最重要)**
- [ ] **イラスト3: かたまりは外側のふちだけ、粉はどの四角もふち全体がディープティールか(上の測定コマンドで右÷左が2以上)。切り分けたカステラの切り口にもふちがあるか(最重要)**
- [ ] **全画像共通: 炎・火花・湯気・煙・電池・電線・コード・電球・ヒーターなど、本文に無い熱源が描かれていないか(最重要)**
- [ ] **全画像共通: カイロの袋に商品名・ロゴ・キャラクター・模様・バーコード・使い方の文字が無く、実在の商品のパッケージに似ていないか(最重要)**
- [ ] **全画像共通: 数字(温度・時間・個数を含む)・化学式(Fe・O₂・H₂O)・英字が描かれていないか(最重要)**
- [ ] 崩れが再生成でも直らない場合は、PIL で直す・作図し直す(各イラストの確認ポイントの方法。カバーはタイトルの焼き込みか袋の描き直しか色の置き換え。文字だけの崩れは IPAゴシックで書き直し)
- [ ] 全画像共通: 人物・手・指・顔(くぎ・袋・つぶ・カステラの顔を含む)・肌・動物・虫が描かれていないか
- [ ] 全画像共通: 低温やけど(赤い肌・包帯)・こたつ・暖房・ふとん・くつ・くつ下・スチールウール・はかり・温度計など、指定していないもの・怖い表現が無いか
- [ ] 全画像共通: 鉄が淡ティール、さびが陰影色、熱の矢印がテラコッタ、酸素がディープティール、活性炭・線・文字がダークブラウンで、配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内か。
  灰色・銀色(鉄)、赤(さび)、黒(活性炭・線・文字)、黄色が使われていないか(この記事では黄色の例外色を使わない)
- [ ] 本文にない具体的な数値・固有名詞(44℃・46℃・50℃・3〜4時間・30分〜1時間・2〜3分・中学3年生・何g・東京都・岩手県・山梨大学・広島大学・宮城教育大学・NITE・国民生活センター・日本製鉄・日本カイロ工業会・ニュージーランド・
  酸化・酸化鉄・水酸化鉄・吸着・塩類・バーミキュライト・スチールウール・低温やけど・商品名等)が画像内に紛れ込んでいないか確認
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/kairo.png` /
`illustrations/kairo-01.png`(くぎがゆっくりさびるのと、袋を開けたカイロの中の鉄の粉がものすごく速くさびるのをくらべ、どちらも「鉄+酸素+水→さび」の同じ反応だと示す図)/
`illustrations/kairo-02.png`(カイロの断面図。開けた外袋、上の面に小さな穴のある内袋、中の鉄の粉・活性炭・保水剤・塩、口と穴から入る酸素、外へ出る熱)/
`illustrations/kairo-03.png`(鉄のかたまりと細かい粉の、酸素にふれる面のくらべ。下にカステラのたとえ)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/kairo-01.png` … `articles/kairo.md` 34行目の📎(「くぎや自転車がさびるのと、同じこと」節の末尾、「カイロは、この「さびる」を、ものすごく速く起こしています。だから、手で感じられるほどの熱になるのです。」の直後)
- `illustrations/kairo-02.png` … `articles/kairo.md` 65行目の📎(「カイロの袋の中には、何が入っている?」節の末尾、「熱を出すのは、鉄の粉だけです。ほかの材料は、鉄の粉がうまくさびるように手伝っています。」の直後)
- `illustrations/kairo-03.png` … `articles/kairo.md` 83行目の📎(「なぜ、鉄を「粉」にするの?」節の末尾、「ニュージーランドの大学の化学の先生も、同じ説明をしています。カイロに粉の鉄を使うのは、この広さをふやして、反応を速めるためです。」の直後)
