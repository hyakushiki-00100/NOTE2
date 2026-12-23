# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-23)の `articles/torihada.md` の行番号。整形後は `articles/torihada.paste-guide.md`(`note-formatter` が作成予定)を正とする。
**行番号のずれ(イラスト3の追加、2026-12-23)**: 記事内イラストを3枚にするオーナー指示(CLAUDE.md「カバー画像・解説イラスト」)により、本文の71行目(全角スペースの行)の直後に、イラスト3の📎(72行目)と全角スペースの行(73行目)の**2行を足した**。
そのため、**この文書で「本文72行目」以降を指している行番号は、いまの本文では2行後ろ(+2)**になる(例: イラスト2の📎は、文書中の「88行目」が、いまの本文では90行目)。71行目までの行番号は変わらない。
イラスト3の節(「4. 解説イラスト3」)だけは、**追加後の行番号**で書いている(節の中でも明記)。
**本文での登場順**: イラスト1(`-01`、皮ふの断面の比較、56行目)→ **イラスト3**(`-03`、寒さ・こわさ→交感神経→鳥肌の流れ図、追加後の72行目)→ イラスト2(`-02`、ネコ・スズメ・人の腕の比較、追加後の90行目)。
**ファイル名の番号と本文の順番は一致していない**(`-03` は `-01` と `-02` のあいだに入る)。`-03` を後から足したためで、ファイル名は変えない。貼り付けのときは📎マーカーの位置にしたがう。

**案件**: note ブランド「せんせいのふしぎノート」記事「寒いと、なぜ鳥肌が立つの?」(`articles/torihada.md`)用イラスト一式
**確定タイトル**: 「寒いと、なぜ鳥肌が立つの? 毛がふさふさだったころの「名残」とされるけれど、マウスでは毛を生やす仕組みにもつながっていた」(60字、空白を除くと59字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・温泉・ポインセチア・冬の野菜・霜柱 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下・コマの指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・角度・余白・本数・個数など)はすべて英単語で書き**、
  アラビア数字は色コードの中にしか出てこないようにしている。**この記事の画像には、カバー・イラスト1・イラスト2・イラスト3とも数字を1つも描かない**
  (確定タイトルにも数字は無い)。ラテン文字も1つも許可していない(本文28行目の「goose flesh」「goose bumps」も描かない)。
- **カバーのタイトル(60字)の改行と文字の大きさを、コードで検討した**(IPAゴシックで 1280×670 に仮に組んで測定。仮組みは scratchpad のみで、リポジトリには置いていない)。
  条件: 左の文字エリア=画像幅の約60%(右のパネルは約36%)、左余白5%・パネルとの間24px、上下余白8%、行間は文字の高さの0.3倍。
  - **採用: 6行**「寒いと、/なぜ鳥肌が立つの?/毛がふさふさだったころの/「名残」とされるけれど、/マウスでは毛を生やす/仕組みにもつながっていた」。
    いちばん長い行は3・4・6行目の12字。**文字の大きさは約58px**(横幅で決まる。6行の高さは約450pxで、上下の余白を取っても約110px余る)。
    note のスマートフォン表示(幅375px前後)に縮むと約17px 相当。過去のカバー(霜柱: 11字×5行、冬の野菜: 13字×5行〈採用は6行版〉)と同じくらいの大きさで、小さくなりすぎない。
  - 不採用: 5行(1行目「寒いと、なぜ鳥肌が立つの?」が13字になり約56px)、7行(「寒いと、なぜ/鳥肌が立つの?」と分けても12字の行が残り約58pxで変わらない)、
    8行(いちばん長い行を10字まで減らせるが、今度は高さで決まって約55pxに下がる)。**6行より行数をふやしても文字は大きくならない**ので、6行にした。
  - 改行位置は意味の切れ目(「寒いと、」「なぜ〜?」「毛が〜ころの」「「名残」と〜けれど、」「マウスでは〜」「仕組みにも〜」)に合わせ、語の途中・かぎかっこの途中で切らない。
  - 右のパネルは画像幅の約36%(霜柱の40%より少し細い)にして、その分を文字に回した。
- **この記事は「立毛筋(毛の根もとと皮ふの浅いところをななめに結ぶ小さな筋肉)が縮むと毛が立ち、毛の根もとのまわりの皮ふが盛り上がる」が主役で、仕組みの正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で作図し直す**方針を確認ポイントに明記している(イラスト1は長方形・線・紡錘形・円弧の組み合わせなので、座標計算と IPAゴシックで正確に描けるため)。
  1. **筋肉の付き方の向き(イラスト1)。**立毛筋は、**下の端が皮ふの中の毛の根もと(毛包)の横**、**上の端が皮ふの浅いところ**(表面の線のすぐ下)につく
     (本文48行目「ななめの毛の根もとから、皮ふの浅いほうへのびています」、※200行目「毛包からななめにのびて」)。
     筋肉は**毛がねている側(右)**にあり、根もとから右上へ、ななめにのびる。こうすると、縮んだときに根もとが右へ引かれて、毛が起き上がる。
     生成AIは「毛の、皮ふより上の部分に筋肉をつなぐ」「筋肉を皮ふの表面の線に沿って水平に置く」「毛の反対側(左)に置く」「となりの毛と毛を結ぶ」絵にしがちなので、
     それぞれ禁止し、**上の端の位置は2コマで同じ**(皮ふにとめられている)と書いた。
  2. **毛が立つ向き(イラスト1)。**左のコマの毛は**右へななめにねている**(皮ふの表面から40度ほど)。右のコマの毛は**まっすぐ上**。
     毛と根もとは**皮ふの表面で折れ曲がらない1本のまっすぐな線**で、毛が起き上がると根もとも一緒に向きを変える(左のコマでは根もとが左下へ、右のコマでは真下へ)。
     「皮ふから上の毛だけが立ち、根もとはななめのまま」の絵は、筋肉が根もとを引いて毛を起こすという本文52行目の説明と合わないので不採用にする。
  3. **縮むと「太く短く」(イラスト1)。**左=ゆるんで細長い、右=縮んで**短く、太く**(左の2倍ほどの太さ)。下記チェックリストの測定コマンドで、筋肉の長さと太さの比を測る。
  4. **ぶつぶつの位置(イラスト1・2・カバー)。**盛り上がるのは**毛が出ているところのまわりだけ**で、毛はその**盛り上がりのてっぺんから**立つ
     (本文6行目「毛の根もとの皮ふは、小さな山のように盛り上がっています」、54行目、164行目「ぶつぶつの真ん中から、毛が1本ずつ立っていますか?」)。
     毛と毛のあいだが盛り上がる・毛の無いぶつぶつがある・へこみになる絵にしない。イラスト1の左のコマ(ふつうのとき)の皮ふは、どこも平ら。
  5. **本文に無いものを描き足さない(イラスト1)。**皮ふの断面図の定番として、生成AIは**汗腺(くるくる巻いた管)・皮脂腺(根もとの横のふくろ)・血管・脂肪のつぶ・表皮/真皮の層・細胞**を描き足しがち。
     本文はどれも扱っていないので、共通スタイルで全部禁止した。マウスの研究(本文108〜122行目)の**幹細胞・神経がリボンのように巻きつく様子・新しい毛が生えてくる様子も描かない**
     (本文の範囲を超えるうえ、人の体で確かめられていないため)。
  6. **鳥と人を同じ仕組みのように見せない(イラスト2)。**本文82行目「羽毛を立てる筋肉や神経が、人の鳥肌とまったく同じかどうかは、今回の調べでは確認できませんでした」のとおり、
     **スズメには皮ふの断面・筋肉・ぶつぶつを描かない**、**スズメのラベルは「羽毛」**(「毛」「鳥肌」と書かない)、**3つのコマのあいだに矢印・「=」・線を描かない**(順番や同じ仕組みを示す記号にしない)。
     題も「ネコの毛・スズメの羽毛・人のうぶ毛」にして、立てているものがちがうことを文字で示した。筋肉・神経はイラスト2には1つも描かない(ネコと人にも描かない。コマごとの描き方をそろえるため)。
  7. **怖い・痛そうな表現にしない(全画像)。**ネコは「こわいとき」の絵だが、**背中を鋭く丸めてシャーッと威嚇する顔・牙・爪・耳を伏せた怒り顔にしない**(毛がふくらんで体が大きく見えるだけ。目は丸く見開いた「びっくり」)。
     皮ふは赤くしない・発疹のように見せない。注射針・傷・血を描かない。本文10行目の「こわい話」からおばけ・暗い部屋を連想させない。
  8. **ふるえの線を描かない(全画像)。**本文126〜136行目で「寒いときのふるえは、鳥肌とは別の仕組み」と説明しているため、腕・ネコ・スズメのまわりに**ぶるぶるの線・振動の線を描かない**
     (描くと、鳥肌とふるえを同じものと読める)。
  9. **顔のある人物を描かない(全画像)。**人の体は**腕の一部だけ**で、コマ・パネルの左右のふちで切れていて、手・指・ひじ・肩は出さない(指は生成AIが本数を間違えやすいため、手も出さない)。
  10. **本文の確からしさを超えない(イラスト3)。**流れ図の入口は**「寒いとき」「こわいとき」の2つだけ**にする。本文66〜68行目は「寒いときも、こわいときも、このスイッチが入ります」と言い切っているが、
     感動の鳥肌は本文142行目(追加後は144行目)で「交感神経の働きと関係があると考えられています。けれど、くわしい仕組みは、まだはっきり分かっていません」としているので、
     **感動・音楽・音符・3枚目のカードを描かない**(寒さ・こわさと同じ確かさの矢印に見えるため)。点線の矢印や「?」で入れる案も考えたが、
     小学生には「点線=まだ分からない」の区別が伝わりにくく、題の「同じスイッチ」と並ぶと同じ確かさに読まれやすいので、入れないことにした。
     **マウスの研究の幹細胞・リボンのように巻きつく神経・新しく生える毛も描かない**(イラスト1と同じ。本文の範囲を超えるうえ、人では確かめられていないため)。
     **スイッチが入ったときのほかの変化(本文64行目「心臓がどきどき」)も描かない**(この図は鳥肌までの道すじに絞るため。心臓の絵は、こわい・痛いの印象にもなりやすい)。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **イラスト1にテントのポールとロープのたとえ図は添えない**(マーカーでは「添えてもよい」の任意)。たとえのロープは**皮ふの上に出たポール(毛)**を引く形だが、
    立毛筋は**皮ふの中の根もと**を引くため、引く向きが左右逆に見える。小さな図を並べると「筋肉が毛の、皮ふより上の部分を引く」と誤読されやすいので、断面図だけにした。
  - **イラスト1は、1コマに毛を1本だけ**描く(筋肉の付き方と盛り上がりの位置を、はっきり見せるため)。
  - **イラスト1の「毛の根もと」は、クリームの細いふくろ(ダークブラウンのふち)の中を毛の線が通る形**にした。根もとを筋肉と同じオレンジ系(陰影色)で塗ると、
    生成AIが筋肉と根もとを一続きに描きやすく、測定コマンドでも筋肉と区別できなくなるため(テラコッタ `#e08454` と陰影色 `#bf673c` は明るさの差が小さい)。
  - **交感神経は左右のコマの両方に描き、「縮め!」の合図の矢印は右のコマだけ**にした(マーカーどおり)。左右で同じ神経があり、ちがうのは合図が届いているかどうか、と見えるようにするため。
    矢印のラベルは「「縮め!」の合図」(本文60行目「「縮め!」と合図を出している」)。合図は**神経から筋肉へ**向く矢印で、稲妻・火花にしない。
  - **イラスト1のラベル**は、本文の言葉で「ななめにねた毛」(48行目)、「毛の根もと」(44・48行目)、「立毛筋(りつもうきん)/ゆるんでいる」(46行目、マーカー「ゆるんだ小さな筋肉」)、「皮ふ」、
    「まっすぐ立った毛」(52行目)、「皮ふが盛り上がる」(54行目)、「立毛筋が縮む」(52行目)、「交感神経」(62行目)。「交感神経」のふりがなは、文字数をふやして崩れやすくなるため付けない(本文62行目にある)。
  - **イラスト1の題は「立毛筋が縮むと、毛が立つ」**(本文52行目)。
  - **イラスト2の空気の層は、スズメの羽毛の内側に並べた小さな淡ティールの丸**で表す(マーカーの「点線や小さな丸」のうち、小さな丸を採用)。ネコと人の腕には丸を描かない。
  - **イラスト2の人の腕の「空気の層はほとんどできない」は、コマの中に「空気の層は/ほとんどできない」と文字で書く**(本文94行目「毛が立っても、空気の毛布はほとんどできません」)。
    マーカーの「毛を立てる仕組みは残っているが、毛がうすい」はコマの下に2行(「毛を立てる仕組みは/残っているが、毛がうすい」)で書く。
  - **イラスト2のコマの下の説明**は、マーカーの文言を2行に分けた(「こわいとき:/体を大きく見せる」「寒いとき:/空気をためて温かく」)。コロンは本文のマーカーと同じ半角(全角で描かれても可)。
  - **イラスト2にラベル「逆立った毛」「羽毛」「空気の層」「うぶ毛」を足した**(本文34・80・6行目の言葉)。スズメは「羽毛」とはっきり書いて、ネコ・人の「毛」と区別する。
  - **イラスト2のスズメは小枝に止まらせる**(本文36行目「冬の公園」。宙に浮いた丸い玉に見えないように。木・雪は描かない)。
  - **カバーのパネル**は、本文冒頭(4〜8行目)の「腕がぶつぶつ、うぶ毛がぴんと立つ」を、腕の一部の横からの絵で示す。寒さの目印に小さな雪の結晶を5つほど添える
    (本文は「冬の朝」で雪とは書いていないが、冬・寒さを示す記号として使う。冬の野菜の記事のカバーと同じ扱い)。マウス・祖先・ネコ・断面図はカバーに描かない。
- **イラスト3(`-03`、後から追加)の決め方(理由つき。`writer`/`note-qa` の確認対象)**:
  - **何を図にするか**: 冒頭の問い(本文12行目「寒さと、こわさと、感動。まるでちがう場面なのに、どうして同じぶつぶつができるのでしょう」)への答えが、
    本文66〜68行目「寒いときも、こわいときも、このスイッチが入ります。すると交感神経から立毛筋へ、合図が届くのです」「寒さも、こわさも、同じスイッチにつながっている。だから、ちがう場面でも同じぶつぶつができる」。
    イラスト1は「神経→筋肉→毛が立つ」の皮ふの中の仕組み、イラスト2は動物と人の比較で、**「ちがう場面(入口)が、1つのスイッチに集まる」ところを示す図がまだ無い**ため、これを3枚目にした。
  - **候補にして見送った案**: 「ふるえと鳥肌は別の仕組み」の比較(本文124〜136行目)。本文の言葉だけで区別がはっきり書けていること、
    ふるえを絵にするとふるえの線が要り、全画像共通の「ふるえの線を描かない」(上の8)と食い違って、鳥肌とふるえが同じものに見える危険があることから、見送った。
  - **入口は2つ、スイッチは1つ、出口は1つ**: 左に「寒いとき」「こわいとき」のカード、まん中に交感神経のスイッチ、右に鳥肌が立った腕の一部。感動は入れない(上の10)。
  - **交感神経は「スイッチ」の絵で表す**(本文64行目「体の「がんばるスイッチ」のような神経」。たとえは書き手によるもの〈※206行目、追加後は208行目〉)。
    たとえの絵だけだと電気の部品に見えるので、**スイッチの上に「交感神経」、下に「(がんばるスイッチ)」と両方書く**。スイッチの板はディープティール(イラスト1で交感神経に使った色)。
    スイッチは、つまみが上に倒れた「入っている」状態の1つだけ。「ON」「OFF」などの英字は書かない。
  - **「こわいとき」のカードの目印は、びっくりを表すとげとげの形(テラコッタ)だけ**。本文10行目の「こわい話」から、おばけ・暗い部屋・こわがる人の顔を描かない(上の7・9)。
    「!」は文字として描かれると許可外の記号になるので、とげとげの中には何も描かない。
  - **「寒いとき」のカードは淡ティール(冷たい空気)に雪の結晶3つ**(カバーと同じ雪の描き方。本文には雪の記述は無いが、寒さの記号として使う)。
  - **出口の矢印は「立毛筋へ/合図が届く」**(本文66行目)。ディープティールの太い矢印(イラスト1の「縮め!」の合図と同じ色)。腕の外側の絵には筋肉が見えないので、
    矢印は腕のパネルのふちで止め、筋肉は描かない(仕組みの中身はイラスト1が受け持つ)。
  - **右の腕は、カバー・イラスト2と同じ描き方**(淡ティールのパネル、クリームの腕、ぶつぶつのてっぺんから毛が1本ずつ)。見出しは「鳥肌が立つ」。
  - **題は「寒さも、こわさも、同じスイッチ」**(本文68行目の前半)。
  - **入口の2本の矢印はダークブラウン**、出口の1本はディープティール(合図)。入口の矢印には文字をつけない。
  - 📎マーカーの文言(本文72行目)は、イラスト担当がこの節の決め方に合わせて書いた。本文のほかの文は変えていない。
- **皮ふ・毛・筋肉・神経・空気・動物の色の扱い(決定事項)**: ブランドの4色パレットだけを使い、**肌色(ピンク・ベージュ・ピーチ等)は新しく使わない**。
  - **皮ふ(腕の外側・断面の中)= クリーム `#fbf3e4`+ダークブラウンの線**(既出「指のしわ」の記事の指と同じ扱い。特定の肌の色を連想させないため)。
  - **人の毛(うぶ毛)= ダークブラウンの細い線**。**毛の根もと(イラスト1だけ)= クリームの細いふくろ+ダークブラウンのふち**(中を毛の線が通り、下の端は少しふくらんだ丸)。
  - **立毛筋(イラスト1だけ)= テラコッタオレンジ `#e08454` の紡錘形(まん中が太く両端が細い)+ダークブラウンの線**。すじ・繊維の模様は描かない。**イラスト1でテラコッタを使うのは立毛筋だけ**。
  - **交感神経と「縮め!」の合図の矢印(イラスト1)= ディープティール `#3a6960`**。
  - **交感神経のスイッチの板と、「立毛筋へ/合図が届く」の矢印(イラスト3)= ディープティール**。スイッチのつまみはクリーム(ダークブラウンのふち)、つまみの溝はダークブラウン。
  - **「こわいとき」のとげとげの形(イラスト3だけ)= テラコッタオレンジ+ダークブラウンの線**。「寒いとき」のカード = 淡ティール、「こわいとき」のカード = クリーム(どちらもダークブラウンのふち)。
    入口の2本の矢印(イラスト3)= ダークブラウン。
  - **空気 = 淡ティール `#92b5ab`**(イラスト1の皮ふより上、イラスト2のコマの中、カバーのパネルの中、イラスト2のスズメの羽毛の中の小さな丸、イラスト3の腕のパネルの中と「寒いとき」のカード)。
    皮ふ(クリーム)と空気(淡ティール)を色で分けるため、断面図のコマの上の部分を淡ティールで塗る。
  - **ネコ(イラスト2だけ)= テラコッタオレンジの毛+クリームの口もと・胸**。しま・ぶち模様なし。
  - **スズメ(イラスト2だけ)= 頭の上・背中・つばさが陰影色 `#bf673c`(つばさにダークブラウンの短いしま)、ほお・おなかがクリーム、ほおの小さな点とのどの小さな模様がダークブラウン**。
  - **雪の結晶(カバーとイラスト3の「寒いとき」のカード)= クリーム+細いダークブラウンの線**。
  - **黄色(マスタードイエロー `#E0B84C`)はポインセチアの記事だけの例外なので、この記事では使わない。**
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは6行の改行位置を具体的に指定し、上端の余白と、右側のパネル(腕の一部)との非重複を明記している。

**安全・内容面の制約(全画像共通)**:
- **顔のある人物は描かない**(子ども・大人・顔・頭・手・指・ひじ・肩も含む)。人の体は腕の一部だけで、コマ・パネルのふちで左右とも切る。
  毛・筋肉・神経・皮ふに顔を描かない(擬人化しない)。顔があってよいのはネコとスズメだけ。
- **ネコ・スズメはかわいらしく、怖くしない。**ネコは威嚇・牙・爪・怒り顔・耳を伏せた顔にしない。スズメは寒さでふるえる・弱った様子にしない。
- **怖い・痛そうな表現にしない。**注射針・傷・血・赤い皮ふ・発疹・できもの・おばけ・暗い場面・ふるえの線は描かない。
- **本文にない数値・固有名詞・専門語を描き込まない。**数字は1つも描かない。
  「2020年」「2022年」「2023年」「2024年」「617人」、人名・機関名・地名(ハーバード大学・国立台湾大学・スミソニアン協会・NIH・北海道大学・京都大学・生理学研究所・早稲田大学・ダラム大学・イギリス・アメリカ)、
  「毛包」「幹細胞」「アドレナリン」「骨格筋」「運動神経」「ふるえ」「マウス」(カバーのタイトル内は除く)「名残」(カバーのタイトル内は除く)「感動」「からあげ」「ガチョウ」「goose」「テント」「ロープ」「ダウンジャケット」「空気の毛布」「手のひら」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景=クリーム、皮ふ=クリーム+ダークブラウンの線、毛=ダークブラウン、空気=淡ティール、立毛筋=テラコッタ、
  交感神経・合図の矢印=ディープティール、ネコ=テラコッタ+クリーム、スズメ=陰影色+クリーム+ダークブラウン、雪=クリーム、線・文字=ダークブラウン。
  ピンク・ピーチ・ベージュなどの肌色、赤・白・灰色・黒・水色・空色・青・緑・黄色・紫・グラデーション・光のぼかし・毛並みや肌の質感など、新しい色は使わない。
- マウス・ネズミ・実験室・顕微鏡・試験管・虫めがね・温度計・時計・カレンダー・ふとん・ベッド・服・そで・ダウンジャケット・テント・ロープ・音符・スピーカー・ヘッドホン・からあげ・ガチョウ・
  太陽・月・雲・木・建物・地図・旗・ロゴなど、指定していないものは描かない。小枝はイラスト2のスズメの足もとだけ、雪はカバーのパネルとイラスト3の「寒いとき」のカードだけ。
  スイッチはイラスト3のまん中の1つだけ(電球・電線・コード・電池・コンセント・電気の火花は描かない)。心臓・ハートの形・感動の場面・音符・こわがる人の顔もイラスト3に描かない。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png`(500×500)をそのまま流用。作り直さない |
| 記事カバー(`covers/torihada.png`、1280×670) | ✅ 生成済み(2026-12-23)。JPEG を PNG に変換(生成画像が1280×670)。PIL 編集(`scratchpad/tori/peach.py`): 皮ふ・腕が肌色(約 #F8D8B8)で描かれていたため、肌色の画素を、明るさの差を残したままクリーム `#FBF3E4` 寄りに置き換えた(指示書の「皮ふ=クリーム、肌色を新しく使わない」に合わせるため)。タイトルは6行版で確定タイトルと一字一句一致(「?」は全角に見える)。右のパネルは雪の結晶と、毛が立ち根もとが盛り上がった腕の帯 |
| 解説イラスト1(`illustrations/torihada-01.png`、皮ふの断面を左右に並べた比較。左=ふつうのとき〈毛がななめにねて、立毛筋はゆるんでいる〉、右=鳥肌のとき〈交感神経の合図で立毛筋が縮み、毛が立ち、根もとのまわりの皮ふが盛り上がる〉) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集(`scratchpad/tori/peach.py`): 皮ふ・腕が肌色(約 #F8D8B8)で描かれていたため、肌色の画素を、明るさの差を残したままクリーム `#FBF3E4` 寄りに置き換えた(指示書の「皮ふ=クリーム、肌色を新しく使わない」に合わせるため)。左「ふつうのとき」(ななめにねた毛、立毛筋〈りつもうきん〉ゆるんでいる、毛の根もと、皮ふ、交感神経の線)、右「鳥肌のとき」(まっすぐ立った毛、皮ふが盛り上がる、立毛筋が縮む、交感神経から「縮め!」の合図の矢印)。**2026-12-23 PIL で2つのコマの中を描き直した**(下の「イラスト1の PIL 編集(毛の角度の修正)」にスクリプト): 生成画像では皮ふより上の毛の角度が左 約67度・右 約75度(水平から、どちらも右に傾く)で左右の差が約8度しかなく、「ななめにねた毛」と「まっすぐ立った毛」の違いが見えなかった(確認ポイント「毛の向き」の不合格)。部分修正では毛が皮ふの表面で折れるため、2つのコマの枠の中(空気・皮ふ・表面の線・盛り上がり・毛・毛の根もと・立毛筋・交感神経・合図の矢印・引き出し線・枠の線)を、上の「PIL で作図し直す」の座標の目安をこの画像の位置(枠 x=53〜578 / 621〜1147、y=239〜845、皮ふの表面 y=487)に合わせて描き直した。左=毛は右上へ40度(皮ふより上150px)、根もとは同じ直線のまま左下へ210px、立毛筋は細長く(最大の太さ18px)少したわむ。右=毛は盛り上がり(幅130px・高さ28px)のてっぺんからまっすぐ上、根もとは真下へ、立毛筋は短く太い(最大36px)まっすぐな紡錘形。立毛筋の上の端は2コマとも、毛の出る点から右へ106px・表面から22px下(表面の線にふれない)。下の端は根もとの右側、上から140px。神経は左右とも枠の下から筋肉のまん中の下まで、矢印は右だけ。色はパレットの6色だけ(生成画像にあった立毛筋のすじ模様と、表面の二重線〈うすい肌色寄りの帯〉は無くなった)。ラベルの字は生成画像の字をそのまま切り出して貼り直し(文言は変えていない)、「ななめにねた毛」だけ右下へ(+36, +42)px移した(40度にねた毛と重ならないように)。題・見出し・枠の外は生成画像のまま。測定(修正後): 皮ふより上の毛の角度〈各行で明るさ90未満の画素の中心をとり直線を当てはめる。左 x240〜400・右 x800〜940、y300〜480〉は、窓の全画素を使うと左 40.0度・右 84.5度。右が85度に届かないのは、窓の中に引き出し線2本(「まっすぐ立った毛」「皮ふが盛り上がる」)と盛り上がりの線が入るためで、毛だけ(太さ20px以下のかたまりを毛先からたどり、表面より上の行だけ)を使うと左 40.1度・右 90.0度。皮ふの中の毛は左 40.0度・右 90.0度で、上の毛との向きの差 左0.1度・右0.0度、表面での位置のずれ 左0.4px・右0.0px(表面で折れていない)。立毛筋の測定コマンド(下のチェックリスト): 左 長さ151px・太さ10.6px・傾き18度、右 長さ112px・太さ24.3px・傾き49度、長さの比0.74・太さの比2.29・傾きの差+30度で「合格の目安」(修正前は 0.92 / 1.45 で「要確認」)。色チェック: 緑0.00%・青0.00%・白0.06%・赤0.00%・ピンク0.00%・黄0.00%(修正前は白1.78%)。サイズ 1200×900 |
| 解説イラスト2(`illustrations/torihada-02.png`、毛を逆立てたネコ・ふくらんだスズメ・鳥肌が立った人の腕の比較) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集(`scratchpad/tori/peach.py`): 皮ふ・腕が肌色(約 #F8D8B8)で描かれていたため、肌色の画素を、明るさの差を残したままクリーム `#FBF3E4` 寄りに置き換えた(指示書の「皮ふ=クリーム、肌色を新しく使わない」に合わせるため)(ネコの腹・スズメの胸の肌色寄りの部分も含む)。題は「「ネコの毛・スズメの羽毛・人のうぶ毛」」(生成時はかぎかっこつき)。ネコ「逆立った毛」「こわいとき:体を大きく見せる」、スズメ「羽毛」「空気の層」「寒いとき:空気をためて温かく」、人の腕「うぶ毛」「空気の層は/ほとんどできない」「毛を立てる仕組みは/残っているが、毛がうすい」。その後 Opus QA 1回目の指摘で PIL 編集(`scratchpad/tori/il2fix.py`): 腕のぶつぶつの下の桃色のぼかしとスズメの胸のベージュのまだらを消し、枠の色をパレットの淡ティール `#92B5AB` に寄せ、題のかぎかっこを消し、「うぶ毛」の引き出し線の切れ目をつないだ(2回目の指摘で、スズメの右側のまだらも消し、引き出し線は点つきの1本の線に引き直した) |
| 解説イラスト3(`illustrations/torihada-03.png`、「寒いとき」「こわいとき」→ 交感神経のスイッチ → 鳥肌が立った腕の流れ図。本文ではイラスト1と2のあいだ) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集(`scratchpad/tori/peach.py`): 皮ふ・腕が肌色(約 #F8D8B8)で描かれていたため、肌色の画素を、明るさの差を残したままクリーム `#FBF3E4` 寄りに置き換えた(指示書の「皮ふ=クリーム、肌色を新しく使わない」に合わせるため)。「寒いとき」(雪の結晶)「こわいとき」(とげとげ)から矢印が「交感神経」「(がんばるスイッチ)」へ、「立毛筋へ/合図が届く」の矢印で「鳥肌が立つ」腕へ。感動は描かれていない |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

### イラスト1の PIL 編集(毛の角度の修正、2026-12-23)

- 元画像は、コミット `1c78b64` の `illustrations/torihada-01.png`(肌色をクリームに補正したあとの生成画像)。取り出し方: `git show 1c78b64:illustrations/torihada-01.png > 元画像.png`
- 実行: `scratchpad/venv/bin/python fix01.py 元画像.png illustrations/torihada-01.png`(numpy・scipy が要る。`/usr/bin/python3` にも両方ある)。同じ元画像から実行すると、画素単位で同じ画像になることを確認済み。
- やっていること: 2つのコマの枠の中を4倍の大きさで描いて縮小し(線のギザギザを消すため)、枠の形に切り抜いて元画像に重ねる。そのあと、元画像のラベルの字を、背景の明るさとダークブラウンの差からアルファ(不透明度)を出して切り出し、同じ位置(「ななめにねた毛」だけ移動)に貼り直す。引き出し線は描き直す。
- 前後の比較画像は scratchpad(`tori/compare_before_after.png`)にだけ置き、リポジトリには入れていない。

```python
# torihada-01: パネルの中(皮ふ・毛・毛の根もと・立毛筋・神経・矢印・引き出し線)を PIL で描き直す。
# 文字ラベルは元画像の字をそのまま切り出して(アルファ抽出)貼り直す。題・見出し・枠の外は元画像のまま。
# 使い方: python fix01.py 元画像 出力画像(元画像 = コミット 1c78b64 の illustrations/torihada-01.png。numpy・scipy が要る)
import sys, math
import numpy as np
from PIL import Image, ImageDraw, ImageFilter
from scipy import ndimage

SRC, DST = sys.argv[1], sys.argv[2]
orig = Image.open(SRC).convert('RGB')
W, H = orig.size
assert (W, H) == (1200, 900)
K = 4  # 4倍で描いて縮小(アンチエイリアス)
CREAM = (0xFB, 0xF3, 0xE4); TERRA = (0xE0, 0x84, 0x54); TEAL = (0x3A, 0x69, 0x60)
LTEAL = (0x92, 0xB5, 0xAB); BROWN = (0x48, 0x36, 0x28)

FRAMES = {'L': (53, 239, 578, 845), 'R': (621, 239, 1147, 845)}
RAD, FW = 20, 5.5          # 枠の角の半径・線の太さ
SURF, SW = 487, 5          # 皮ふの表面(線の中心)・線の太さ
HAIR_UP, ROOT, POCK = 150, 210, 44   # 皮ふより上の毛の長さ・根もとの長さ・ふくろの幅
HB = 13                    # 毛の根の太さ
EX = {'L': 300, 'R': 869}  # 毛が出る点の x
ANG_L = 40                 # 左の毛の角度(皮ふの表面から)
BUMP_HW, BUMP_H = 65, 28   # 盛り上がりの半幅・高さ(右のみ)
MUS_UP = 106, 22           # 立毛筋の上の端: 毛の出る点から右へ, 表面から下へ
MUS_S = 140                # 立毛筋の下の端: 根もとの上から
MUS_W = {'L': 18, 'R': 36} # 立毛筋の最大の太さ(ふち込み)

def s(v): return v * K
def P(pts): return [(s(x), s(y)) for x, y in pts]

big = Image.new('RGB', (W * K, H * K), CREAM)
d = ImageDraw.Draw(big)

def surf_y(side, x):
    if side == 'R':
        dx = x - EX['R']
        if abs(dx) < BUMP_HW:
            return SURF - BUMP_H * (1 + math.cos(math.pi * dx / BUMP_HW)) / 2
    return SURF

def line(pts, w, col):
    d.line(P(pts), fill=col, width=int(round(s(w))), joint='curve')
    for x, y in (pts[0], pts[-1]):
        r = s(w) / 2; d.ellipse((s(x) - r, s(y) - r, s(x) + r, s(y) + r), fill=col)

def bez(p0, c, p1, n=60):
    return [((1-t)**2*p0[0]+2*(1-t)*t*c[0]+t*t*p1[0], (1-t)**2*p0[1]+2*(1-t)*t*c[1]+t*t*p1[1]) for t in (i/n for i in range(n+1))]

def ribbon(path, widths):
    """中心線に沿って太さの変わる帯の多角形"""
    L, R = [], []
    for i, (x, y) in enumerate(path):
        a = path[max(i-1, 0)]; b = path[min(i+1, len(path)-1)]
        tx, ty = b[0]-a[0], b[1]-a[1]; n = math.hypot(tx, ty); tx, ty = tx/n, ty/n
        nx, ny = -ty, tx; w = widths[i] / 2
        L.append((x+nx*w, y+ny*w)); R.append((x-nx*w, y-ny*w))
    return L + R[::-1]

def capsule(mask_draw, a, b, r, fill=255):
    mask_draw.line(P([a, b]), fill=fill, width=int(s(2*r)))
    for x, y in (a, b):
        mask_draw.ellipse((s(x-r), s(y-r), s(x+r), s(y+r)), fill=fill)

info = {}
for side, (x0, y0, x1, y1) in FRAMES.items():
    ex = EX[side]
    # 空気と皮ふ
    d.rounded_rectangle(P([(x0, y0), (x1, y1)]), radius=s(RAD), fill=LTEAL)
    xs = [x0 + i * 0.5 for i in range(int((x1 - x0) * 2) + 1)]
    curve = [(x, surf_y(side, x)) for x in xs]
    skin = Image.new('L', big.size, 0); sd = ImageDraw.Draw(skin)
    sd.polygon(P(curve + [(x1, y1 + 5), (x0, y1 + 5)]), fill=255)
    fm = Image.new('L', big.size, 0); ImageDraw.Draw(fm).rounded_rectangle(P([(x0, y0), (x1, y1)]), radius=s(RAD), fill=255)
    skin = Image.fromarray(np.minimum(np.asarray(skin), np.asarray(fm)))
    big.paste(CREAM, (0, 0), skin)
    # 毛の向き
    if side == 'L':
        a = math.radians(ANG_L); up = (math.cos(a), -math.sin(a))
    else:
        up = (0.0, -1.0)
    dn = (-up[0], -up[1])
    top = (ex, surf_y(side, ex))               # 毛が出る点(右は盛り上がりのてっぺん)
    base = (ex, SURF) if side == 'R' else top   # 根もとの長さの基準
    tip = (top[0] + up[0] * HAIR_UP, top[1] + up[1] * HAIR_UP)
    bot = (base[0] + dn[0] * ROOT, base[1] + dn[1] * ROOT)
    bulb_c = (base[0] + dn[0] * (ROOT - 14), base[1] + dn[1] * (ROOT - 14))
    m0 = (base[0] + dn[0] * MUS_S, base[1] + dn[1] * MUS_S)   # 立毛筋の下の端(根もとの中心線上。ふくろで隠れる)
    m1 = (ex + MUS_UP[0], SURF + MUS_UP[1])                   # 立毛筋の上の端(2コマ共通)
    if side == 'L':
        mc = ((m0[0] + m1[0]) / 2, (m0[1] + m1[1]) / 2 + 12)  # ゆるんで、たわむ
    else:
        mc = ((m0[0] + m1[0]) / 2, (m0[1] + m1[1]) / 2)       # 縮んで、まっすぐ
    mpath = bez(m0, mc, m1, 80)
    mid = mpath[40]
    info[side] = dict(top=top, tip=tip, bot=bot, bulb=bulb_c, m0=m0, m1=m1, mid=mid, up=up)
    info[side]['curve'] = curve
    info[side]['mpath'] = mpath

# ---- 引き出し線(先に描き、上に描く図形で先端を隠す) ----
LW = 3
def hair_x_at_y(side, y):
    i = info[side]; t = (i['top'][1] - y) / -i['up'][1]
    return i['top'][0] + i['up'][0] * t
L, R = info['L'], info['R']
leaders = [
    [(433, 438), (hair_x_at_y('L', 438), 438)],                    # ななめにねた毛 → 皮ふより上の毛
    [(172, 776), (L['bulb'][0] + 2, L['bulb'][1] + 6)],            # 毛の根もと → 根もとの下の端
    [(418, 622), L['mpath'][66]],                                   # 立毛筋(ゆるんでいる) → 筋肉
    [(816, 372), (R['top'][0], 382)],                               # まっすぐ立った毛 → 毛
    [(960, 438), (R['top'][0] + 38, surf_y('R', R['top'][0] + 38))],# 皮ふが盛り上がる → 盛り上がり
    [(989, 612), R['mpath'][52]],                                   # 立毛筋が縮む → 筋肉
]
for pts in leaders: line(pts, LW, BROWN)

# ---- 立毛筋 ----
mus_masks = {}
for side in 'LR':
    i = info[side]; n = len(i['mpath'])
    wmax = MUS_W[side]
    widths = [max(5, wmax * math.sin(math.pi * k / (n - 1)) ** 0.85) for k in range(n)]
    widths[-1] = 4
    poly = ribbon(i['mpath'], widths)
    mm = Image.new('L', big.size, 0); ImageDraw.Draw(mm).polygon(P(poly), fill=255)
    mus_masks[side] = mm
    big.paste(BROWN, (0, 0), mm)
    inner = mm.filter(ImageFilter.MinFilter(13))  # ふち 約3px
    big.paste(TERRA, (0, 0), inner)

# ---- 毛の根もと(ふくろ) ----
for side in 'LR':
    i = info[side]; up = i['up']; dn = (-up[0], -up[1])
    start = (i['top'][0] - dn[0] * 12, i['top'][1] - dn[1] * 12)
    endc = (i['bot'][0] - dn[0] * (POCK / 2), i['bot'][1] - dn[1] * (POCK / 2))
    outer = Image.new('L', big.size, 0); od = ImageDraw.Draw(outer)
    capsule(od, start, endc, POCK / 2)
    od.ellipse((s(endc[0] - POCK/2 - 4), s(endc[1] - POCK/2 - 4), s(endc[0] + POCK/2 + 4), s(endc[1] + POCK/2 + 4)), fill=255)
    inner = Image.new('L', big.size, 0); idr = ImageDraw.Draw(inner)
    capsule(idr, (start[0] - dn[0] * 10, start[1] - dn[1] * 10), endc, POCK / 2 - 4)
    idr.ellipse((s(endc[0] - POCK/2), s(endc[1] - POCK/2), s(endc[0] + POCK/2), s(endc[1] + POCK/2)), fill=255)
    # 皮ふの中だけ(表面の線の上の端より下)
    clip = Image.new('L', big.size, 0); cd = ImageDraw.Draw(clip)
    c = list(i['curve'])
    x0, y0, x1, y1 = FRAMES[side]
    cd.polygon(P(c + [(x1, y1), (x0, y1)]), fill=255)
    cl = np.asarray(clip)
    big.paste(BROWN, (0, 0), Image.fromarray(np.minimum(np.asarray(outer), cl)))
    big.paste(CREAM, (0, 0), Image.fromarray(np.minimum(np.asarray(inner), cl)))
    # 表面の線(ふくろの口の部分だけ描かない)
    lay = Image.new('L', big.size, 0); ld = ImageDraw.Draw(lay)
    ld.line(P(i['curve']), fill=255, width=int(round(s(SW))), joint='curve')
    lay = np.minimum(np.asarray(lay), 255 - np.asarray(inner))
    big.paste(BROWN, (0, 0), Image.fromarray(lay.astype(np.uint8)))

# ---- 毛(根の玉から先まで1本のまっすぐな線) ----
for side in 'LR':
    i = info[side]; up = i['up']
    b = i['bulb']; t = i['tip']
    n = 100; path = [(b[0] + (t[0] - b[0]) * k / n, b[1] + (t[1] - b[1]) * k / n) for k in range(n + 1)]
    tot = math.hypot(t[0] - b[0], t[1] - b[1])
    widths = []
    for k in range(n + 1):
        dist_from_tip = tot * (1 - k / n)
        widths.append(HB if dist_from_tip > HAIR_UP else 2.5 + (HB - 2.5) * (dist_from_tip / HAIR_UP) ** 0.9)
    d.polygon(P(ribbon(path, widths)), fill=BROWN)
    r = 2.5 / 2; d.ellipse((s(t[0] - r), s(t[1] - r), s(t[0] + r), s(t[1] + r)), fill=BROWN)
    # 根の玉(毛の下の端が少しふくらんだ形。下の端に小さなくぼみ=逆U字)
    dn = (-up[0], -up[1]); ang = math.degrees(math.atan2(dn[1], dn[0]))
    eb = Image.new('L', (s(60), s(60)), 0)
    ImageDraw.Draw(eb).ellipse((s(30 - 17), s(30 - 12), s(30 + 17), s(30 + 12)), fill=255)   # 軸方向に長い楕円
    ImageDraw.Draw(eb).ellipse((s(30 + 17 - 7), s(30 - 7), s(30 + 17 + 7), s(30 + 7)), fill=0)  # 下の端のくぼみ
    eb = eb.rotate(-ang, resample=Image.BICUBIC)
    big.paste(BROWN, (int(round(s(b[0] - 30))), int(round(s(b[1] - 30)))), eb)

# ---- 交感神経と合図の矢印 ----
lm = L['mid']; line(bez((285, 842), (268, 720), (lm[0], lm[1] + 40), 60), 5, TEAL)   # 左: 矢印なし
rm = R['mid']; ax = rm[0] + 5; tip_y0 = 668
line(bez((912, 842), (914, 740), (ax, tip_y0), 60), 5, TEAL)
mm = np.asarray(mus_masks['R'])
yy = tip_y0
while mm[s(int(yy)), s(int(ax))] == 0: yy -= 0.25
head_tip = yy + 1
line([(ax, tip_y0), (ax, head_tip + 20)], 8, TEAL)
d.polygon(P([(ax, head_tip), (ax - 14, head_tip + 26), (ax + 14, head_tip + 26)]), fill=TEAL)
line([(981, 735), (ax + 5, 640)], LW, BROWN)                               # 「縮め!」の合図 → 矢印
nx = [p for p in bez((912, 842), (914, 740), (ax, tip_y0), 400) if abs(p[1] - 795) < 1][0][0]
line([(829, 795), (nx - 2, 795)], LW, BROWN)                               # 交感神経 → 神経

# ---- 枠の線 ----
for side, (x0, y0, x1, y1) in FRAMES.items():
    d.rounded_rectangle(P([(x0, y0), (x1, y1)]), radius=s(RAD), outline=BROWN, width=int(s(FW)))

small = big.resize((W, H), Image.LANCZOS)
fmask = Image.new('L', (W * K, H * K), 0); fd = ImageDraw.Draw(fmask)
for (x0, y0, x1, y1) in FRAMES.values():
    fd.rounded_rectangle(P([(x0, y0), (x1, y1)]), radius=s(RAD), fill=255)
fmask = fmask.resize((W, H), Image.LANCZOS)
out = Image.composite(small, orig, fmask)

# ---- ラベル: 元画像の字をアルファで切り出して貼る ----
o = np.asarray(orig).astype(float); Lum = o @ [0.299, 0.587, 0.114]
INK = np.array(BROWN, float); inkL = INK @ [0.299, 0.587, 0.114]
LABELS = {  # 名前: (元の字の外接矩形, 貼る位置の左上)
    'ななめにねた毛': ((400, 360, 523, 431), (436, 402)),
    '毛の根もと': ((96, 779, 246, 810), None),
    '立毛筋(りつもうきん)ゆるんでいる': ((415, 625, 554, 718), None),
    '皮ふ': ((462, 784, 524, 815), None),
    'まっすぐ立った毛': ((692, 330, 813, 400), None),
    '皮ふが盛り上がる': ((963, 364, 1114, 435), None),
    '立毛筋が縮む': ((992, 605, 1119, 676), None),
    '「縮め!」の合図': ((984, 724, 1089, 795), None),
    '交感神経': ((698, 783, 826, 814), None),
}
o_out = np.asarray(out).astype(float).copy()
for name, ((x0, y0, x1, y1), dest) in LABELS.items():
    p = 3; x0 -= p; y0 -= p; x1 += p; y1 += p
    sub = Lum[y0:y1, x0:x1]
    bgL = np.median(np.concatenate([sub[0], sub[-1], sub[:, 0], sub[:, -1]]))
    a = np.clip((bgL - sub) / (bgL - inkL), 0, 1)
    core = sub < (bgL + inkL) / 2
    lab, n = ndimage.label(core)
    keep = np.zeros_like(core)
    for k, sl in enumerate(ndimage.find_objects(lab)):
        h = sl[0].stop - sl[0].start; w = sl[1].stop - sl[1].start
        if max(h, w) <= 40: keep |= (lab == k + 1)
    a = a * ndimage.binary_dilation(keep, iterations=2)
    dx, dy = (x0, y0) if dest is None else (dest[0] - p, dest[1] - p)
    hh, ww = a.shape
    reg = o_out[dy:dy + hh, dx:dx + ww]
    o_out[dy:dy + hh, dx:dx + ww] = reg * (1 - a[..., None]) + INK * a[..., None]
    print('label', name, 'bgL=%.0f' % bgL, 'at', (dx + p, dy + p, dx + ww - p, dy + hh - p))
Image.fromarray(np.clip(o_out + 0.5, 0, 255).astype(np.uint8)).save(DST)
for side in 'LR':
    i = info[side]
    print(side, 'tip', tuple(round(v) for v in i['tip']), 'top', tuple(round(v) for v in i['top']),
          'bot', tuple(round(v) for v in i['bot']), 'mus', tuple(round(v) for v in i['m0']), '->', i['m1'])
print('arrow tip y', round(head_tip, 1), 'x', round(ax, 1))
```

毛の角度の測定(上の進捗表の「測定(修正後)」の数値はこれで出した。A がオーケストレーターの測り方、B が毛だけを使う測り方):

```python
# 皮ふより上の毛の角度(水平から)。各行で暗い画素(明るさ90未満)の中心をとり、直線を当てはめる。
# A: 指定の窓の暗い画素をすべて使う(オーケストレーターの測り方)
# B: 各行で暗い画素の「かたまり(連続区間)」のうち、太さ20px以下で、上の行の中心に最も近いものだけを使う。
#    行は上(毛先側)から下へたどり、皮ふの表面の線より上(左 y<482、右 y<456)に限る(引き出し線・表面の線・ふくろの壁の混入を除く)
import sys, math
import numpy as np
from PIL import Image
a = np.asarray(Image.open(sys.argv[1]).convert('RGB')).astype(float)
L = a.mean(axis=2)
def fit(ys, xs):
    ys = np.array(ys, float); xs = np.array(xs, float)
    k, b = np.polyfit(ys, xs, 1)          # x = k*y + b
    ang = math.degrees(math.atan2(1, abs(k)))
    return ang, ('右' if k < 0 else '左') + 'に傾く', len(ys)
for name, (x0, x1), (y0, y1), yB in (('左', (240, 400), (300, 480), 482), ('右', (800, 940), (300, 480), 456)):
    ysA, xsA, ysB, xsB = [], [], [], []
    prev = None
    for y in range(y0, y1 + 1):
        xs = np.where(L[y, x0:x1] < 90)[0] + x0
        if len(xs) == 0: continue
        ysA.append(y); xsA.append(xs.mean())
        if y >= yB: continue
        runs = np.split(xs, np.where(np.diff(xs) > 1)[0] + 1)
        runs = [r for r in runs if len(r) <= 20]
        if not runs: continue
        c = [r.mean() for r in runs]
        pick = min(c, key=lambda v: abs(v - prev)) if prev is not None else min(c, key=lambda v: abs(v - np.median(xs)))
        if prev is not None and abs(pick - prev) > 8: continue
        prev = pick; ysB.append(y); xsB.append(pick)
    print(name, 'A(窓の全画素): %.1f度 %s (行数%d)' % fit(ysA, xsA), '/ B(毛のかたまりだけ): %.1f度 %s (行数%d)' % fit(ysB, xsB))
```

毛が皮ふの表面で折れていないかの測定(窓は修正後の図の位置に合わせてある。修正前の図には使えない):

```python
# 毛が皮ふの表面で折れていないかの確認。皮ふより上の毛と、皮ふの中の毛(ふくろの中の線)を、それぞれ直線に当てはめ、
# 角度と、表面(y=487)での x のずれをくらべる。各行で太さ8〜20pxの暗いかたまりのうち、上の行に最も近いものをたどる。
import sys, math
import numpy as np
from PIL import Image
L = np.asarray(Image.open(sys.argv[1]).convert('RGB')).astype(float).mean(axis=2)
def trace(x0, x1, y0, y1, start, minw):
    prev = start; ys = []; xs = []
    for y in range(y0, y1 + 1):
        px = np.where(L[y, x0:x1] < 90)[0] + x0
        if len(px) == 0: continue
        runs = [r for r in np.split(px, np.where(np.diff(px) > 1)[0] + 1) if minw <= len(r) <= 20]
        if not runs: continue
        c = min((r.mean() for r in runs), key=lambda v: abs(v - prev))
        if abs(c - prev) > 8: continue
        prev = c; ys.append(y); xs.append(c)
    k, b = np.polyfit(ys, xs, 1); return k, b, len(ys)
for name, up, dn in (('左', (240, 420, 400, 480, 401, 3), (120, 330, 500, 595, 285, 8)),
                     ('右', (840, 900, 330, 455, 869, 3), (820, 920, 500, 665, 869, 8))):
    k1, b1, n1 = trace(*up); k2, b2, n2 = trace(*dn)
    a1 = math.degrees(math.atan2(1, abs(k1))); a2 = math.degrees(math.atan2(1, abs(k2)))
    print('%s: 上の毛 %.1f度(%d行) / 皮ふの中の毛 %.1f度(%d行) / 向きの差 %.1f度 / 表面 y=487 での x のずれ %.1fpx'
          % (name, a1, n1, a2, n2, abs(math.degrees(math.atan(k1) - math.atan(k2))), abs((k1 * 487 + b1) - (k2 * 487 + b2))))
```

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, angles and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, peach, beige, tan or any other skin tone, red, white, gray, black, light blue, sky blue, blue, green, yellow, mustard or purple, and do not use gradients, glows, sparkles, soft shading, skin textures, fur textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Human skin, both the outside of a forearm and the inside of a cut through the skin, is always flat cream with a dark brown outline, never pink, peach, beige or any skin tone, so that it does not suggest any particular skin color. Human hairs are always thin dark brown lines. Air, wherever it is drawn as a colored area or as small pockets of air, is always flat light teal. A muscle, only where this prompt asks for one, is always a plain flat terracotta orange spindle shape with a dark brown outline, with no stripes, no fibers and no texture. A nerve, only where this prompt asks for one, is always a thin flat deep teal line. Whenever a cat appears, draw it as one cute, simple, round picture-book cat that does not look like any particular real breed: one flat terracotta orange coat with no stripes, spots or patches, a cream muzzle and a cream chest, two upright pointed ears, two simple round dark brown dot eyes, a tiny dark brown nose, a small closed mouth with no teeth and no tongue, exactly four legs with soft round paws and no claws, and one tail; it wears no collar. Whenever a sparrow appears, draw it as one cute, simple, round picture-book Eurasian tree sparrow, the common sparrow of Japan: a shadow-tone (#bf673c) cap on the top of its head, a shadow-tone back and wings with a few short dark brown stripes, cream cheeks with one small dark brown spot on the cheek, a small dark brown patch under the beak, a cream belly, a short dark brown beak, two simple round dark brown dot eyes, a calm, content expression, two thin dark brown legs and a short tail. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline. Do not draw any person's face, head, body, hand, wrist, fingers, elbow, shoulder or legs anywhere: the only human body part allowed is a piece of a forearm where this prompt asks for one, and it is always cut off by the sides of its frame or panel at both ends. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or sick: no needles, no wounds, no blood, no red or irritated skin, no rash, no pimples, no hissing, no bared teeth, no fangs, no claws, no angry faces, no flattened ears, no ghosts, no monsters and no dark scenes. Never draw shaking lines, trembling lines, motion lines or shivering marks around an arm, a cat or a bird. Never give a hair, a muscle, a nerve, the skin or anything other than the cat and the sparrow a face, eyes or a mouth: this is a science picture, not a character picture. Never draw sweat glands, oil glands, blood vessels, blood, fat, skin layers, cells, stem cells, seeds, nerves wrapped like ribbons around anything, new hairs sprouting, or any other part inside the skin that this prompt does not ask for. Do not draw mice, rats, laboratories, microscopes, test tubes, magnifying glasses, thermometers, clocks, calendars, futons, beds, clothes, sleeves, down jackets, tents, poles, ropes, music notes, speakers, headphones, fried chicken, geese, the Sun, the Moon, clouds, trees, buildings, maps, flags, logos, or anything else that this prompt does not ask for; a single twig is allowed only where this prompt asks for it.
```

色の使い分け(カバーとイラスト1〜3の4枚で統一): 背景=クリーム、皮ふ(腕の外側・断面の中)=クリーム+ダークブラウンの線、人の毛=ダークブラウンの細い線、
毛の根もと=クリームの細いふくろ+ダークブラウンのふち、立毛筋=テラコッタの紡錘形+ダークブラウンの線、交感神経・合図の矢印=ディープティール、
空気(断面図の皮ふより上・イラスト2のコマの中・カバーのパネルの中・スズメの羽毛の中の小さな丸)=淡ティール、ネコ=テラコッタ+クリームの口もと・胸、
スズメ=陰影色の頭の上・背中・つばさ+クリームのほお・おなか+ダークブラウンの点・しま・くちばし・足、小枝=ダークブラウン、雪=クリーム、
交感神経のスイッチの板(イラスト3)=ディープティール、スイッチのつまみ=クリーム、「こわいとき」のとげとげの形(イラスト3)=テラコッタ、
入口の矢印(イラスト3)=ダークブラウン、引き出し線・枠=ダークブラウン、文字=ダークブラウン。

---

## 1. 記事カバー(`covers/torihada.png`, 1280×670)

本文冒頭のフック(冬の朝、ふとんから出たとたん腕がぶつぶつになる。うぶ毛がぴんと立ち、毛の根もとの皮ふが小さな山のように盛り上がる。本文4〜8行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが6行になるため、**左側にタイトル、右側に淡ティールのパネルと、横から見た腕の一部(ぶつぶつのてっぺんからうぶ毛が立つ)・小さな雪の結晶**の左右レイアウトにする
(既存カバーと同じ)。改行と文字の大きさの検討は冒頭の「対策」を参照(6行・約58px)。

**注意**:
- 腕は**パネルの左右のふちで切れた一部分だけ**。手・指・ひじ・肩・顔・人物の全身は描かない。そで・服も描かない。
- ぶつぶつは**毛の出ているところだけ**で、毛はぶつぶつのてっぺんから1本ずつ立つ。赤み・発疹のような表現、ふるえの線は描かない。
- 肌はクリーム(肌色・ピンク・ベージュにしない)。パネルは淡ティール。
- マウス・ネコ・スズメ・断面図・筋肉・矢印・ラベルはカバーには描かない(仕組みはイラスト1・2で示す)。タイトル以外の文字・数字は入れない(カバーには数字が1つも無い)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right thirty-six percent of the width, draw one tall rounded rectangle panel with a flat light teal (#92b5ab) fill and a thick dark brown outline, like a window onto a cold winter morning. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, a little below its middle, draw a close-up of a piece of a human forearm seen from the side: one wide horizontal band of flat cream skin with a dark brown outline, about one fifth of the panel's height thick, that crosses the whole panel from its left side to its right side and is cut off by the panel's outline at both ends, so that no hand, wrist, fingers, elbow, shoulder or any other part of the person is shown. Along the top edge of the arm, draw about seven small, smooth, rounded bumps, evenly spaced, each a low gentle dome in the same cream as the arm and outlined by the same dark brown line. From the very top of each bump, exactly one short, thin, dark brown hair stands straight up, about as tall as two bumps are wide. Each hair comes out of the center of its own bump: there are no hairs between the bumps and no bumps without a hair. The bottom edge of the arm is one smooth straight line with no bumps and no hairs. The bumps are soft and calm, not red, not sore and not like a rash. In the light teal air above the arm, draw about five small cream snowflakes, gently floating, spread out, not touching the hairs, the arm, each other or the panel's outline. Do not draw anything else in the panel: no sleeve, no clothes, no hand, no shaking lines, no cat, no sparrow, no mouse, no cut through the skin, no muscle, no arrows and no labels.

On the left side of the image, occupying roughly the left sixty percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
寒いと、
なぜ鳥肌が立つの?
毛がふさふさだったころの
「名残」とされるけれど、
マウスでは毛を生やす
仕組みにもつながっていた
The full title is 「寒いと、なぜ鳥肌が立つの? 毛がふさふさだったころの「名残」とされるけれど、マウスでは毛を生やす仕組みにもつながっていた」 and every character must match it exactly, with no characters added, removed or changed. The fourth line begins with one pair of Japanese corner brackets 「」 around 名残, and both brackets must be drawn. Draw the kanji 寒, 鳥, 肌, 残, 組 and 生 carefully and correctly: 鳥肌 is the kanji 鳥 followed by the kanji 肌. In the third line, ふさふさ repeats the same two kana twice, and だった contains a small っ; in the sixth line, つながっていた also contains a small っ. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest lines, the third, fourth and sixth lines with twelve characters each, fit within the left area without touching the panel, and so that all six lines fit between the top and bottom margins; all six lines use the same font size, and the text should be as large as these limits allow. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the arm, the hairs and the snowflakes must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, angles and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, peach, beige, tan or any other skin tone, red, white, gray, black, light blue, sky blue, blue, green, yellow, mustard or purple, and do not use gradients, glows, sparkles, soft shading, skin textures, fur textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Human skin, both the outside of a forearm and the inside of a cut through the skin, is always flat cream with a dark brown outline, never pink, peach, beige or any skin tone, so that it does not suggest any particular skin color. Human hairs are always thin dark brown lines. Air, wherever it is drawn as a colored area or as small pockets of air, is always flat light teal. A muscle, only where this prompt asks for one, is always a plain flat terracotta orange spindle shape with a dark brown outline, with no stripes, no fibers and no texture. A nerve, only where this prompt asks for one, is always a thin flat deep teal line. Whenever a cat appears, draw it as one cute, simple, round picture-book cat that does not look like any particular real breed: one flat terracotta orange coat with no stripes, spots or patches, a cream muzzle and a cream chest, two upright pointed ears, two simple round dark brown dot eyes, a tiny dark brown nose, a small closed mouth with no teeth and no tongue, exactly four legs with soft round paws and no claws, and one tail; it wears no collar. Whenever a sparrow appears, draw it as one cute, simple, round picture-book Eurasian tree sparrow, the common sparrow of Japan: a shadow-tone (#bf673c) cap on the top of its head, a shadow-tone back and wings with a few short dark brown stripes, cream cheeks with one small dark brown spot on the cheek, a small dark brown patch under the beak, a cream belly, a short dark brown beak, two simple round dark brown dot eyes, a calm, content expression, two thin dark brown legs and a short tail. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline. Do not draw any person's face, head, body, hand, wrist, fingers, elbow, shoulder or legs anywhere: the only human body part allowed is a piece of a forearm where this prompt asks for one, and it is always cut off by the sides of its frame or panel at both ends. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or sick: no needles, no wounds, no blood, no red or irritated skin, no rash, no pimples, no hissing, no bared teeth, no fangs, no claws, no angry faces, no flattened ears, no ghosts, no monsters and no dark scenes. Never draw shaking lines, trembling lines, motion lines or shivering marks around an arm, a cat or a bird. Never give a hair, a muscle, a nerve, the skin or anything other than the cat and the sparrow a face, eyes or a mouth: this is a science picture, not a character picture. Never draw sweat glands, oil glands, blood vessels, blood, fat, skin layers, cells, stem cells, seeds, nerves wrapped like ribbons around anything, new hairs sprouting, or any other part inside the skin that this prompt does not ask for. Do not draw mice, rats, laboratories, microscopes, test tubes, magnifying glasses, thermometers, clocks, calendars, futons, beds, clothes, sleeves, down jackets, tents, poles, ropes, music notes, speakers, headphones, fried chicken, geese, the Sun, the Moon, clouds, trees, buildings, maps, flags, logos, or anything else that this prompt does not ask for; a single twig is allowed only where this prompt asks for it. In this image, the only things in the panel are the piece of forearm with its bumps and hairs and the snowflakes; there is no cat, no sparrow, no twig, no muscle, no nerve, no cut through the skin, no small air pockets, no arrows and no labels anywhere.

The only text allowed in the image is the Japanese title above, written in those six lines. Do not draw any other text, letters, English words, numbers, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり6行(寒いと、/なぜ鳥肌が立つの?/毛がふさふさだったころの/「名残」とされるけれど、/マウスでは毛を生やす/仕組みにもつながっていた)で、文字が窮屈・小さすぎになっていないか
  (目安: 1文字の高さが画像の高さの8%前後〈約50〜58px〉。6行の文字のかたまりが上下の余白を残して収まっているか)。
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。特に「鳥肌」の「肌」が「肋」「飢」「肝」に、「残」が「浅」「銭」「戔」に、「組」が「祖」「粗」「狙」に、「寒」が「塞」「実」に、
  「生」が「主」に化けていないか、「名残」のかぎかっこ「」の欠落・片方だけ、「ふさふさ」の4字、「だった」「つながっていた」の小さい「っ」が大きい「つ」に、「なぜ」「だった」「ど」「が」「で」の濁点の欠落、
  「マウス」が「マワス」「マウ ス」に、「仕組み」が「仕込み」になっていないかに注意。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。数字が1つも無いか。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。腕・毛・雪がパネルからはみ出していないか。
- **ぶつぶつと毛の位置(最重要)**: 毛が**ぶつぶつのてっぺんから1本ずつ、まっすぐ上へ**立っているか。毛と毛のあいだにぶつぶつがある・毛の無いぶつぶつがある・毛がねている、になっていないか
  (本文164行目「ぶつぶつの真ん中から、毛が1本ずつ立っていますか?」)。ぶつぶつが赤い・発疹やできもののように見える、になっていないか。
- **人物(最重要)**: 腕がパネルの左右のふちで切れていて、手・指・ひじ・肩・顔・人の全身が描かれていないか。そで・服が描かれていないか。腕のまわりにふるえの線が無いか。
- **配色(最重要)**: 腕がクリーム(ピンク・ベージュ・ピーチなどの肌色になっていないか)、パネルが淡ティール(空色・青になっていないか)、雪がクリーム(白・水色になっていないか)か。
  下記チェックリストの色チェックのコマンドでも確かめる。
- マウス・ネコ・スズメ・断面図・矢印・ラベルが描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- 配色がパレットから外れていて再生成でも直らない場合は、まず色ずれを PIL で置き換える
  (ピンク・ベージュ系の画素をクリームに、白・水色系の画素をクリームか淡ティールに寄せる。線が消えないよう、ダークブラウンに近い画素は変えない)。
  **腕・ぶつぶつ・毛の形が再生成でも直らない場合は、パネルの中を PIL で作図し直す**(腕=横長の長方形、ぶつぶつ=半円、毛=短い縦線、雪=線の組み合わせで、座標計算で正確に描ける)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで6行を描く。目安は文字の大きさ58px・行の送り75px・左端 x=64・上下中央そろえ。この大きさで右端が x=760 前後に収まり、パネル〈x=793〜〉に接しないことを仮組みで確認済み。
  この環境には IPAGothic がインストール済み〈`fc-list` で確認〉。「寒」「鳥」「肌」「残」「組」「生」のグリフがあることも確認済み)。

---

## 2. 解説イラスト1: 立毛筋が縮むと、毛が立つ(皮ふの断面の比較)(`illustrations/torihada-01.png`)

本文該当箇所: 56行目の📎(「毛の根もとに、小さな筋肉がある」節の末尾、「このとき、毛の根もとのまわりの皮ふが、ぽこっと盛り上がります。これが、鳥肌のぶつぶつの正体です。」の直後)。マーカーの文言:
「皮ふの断面図を左右に並べた比較。左=「ふつうのとき」〈毛がななめにねている。毛の根もとから皮ふの浅いほうへ、ゆるんだ小さな筋肉=立毛筋がななめにのびている。皮ふの表面は平ら〉。右=「鳥肌のとき」〈立毛筋が縮んで太く短くなり、毛がまっすぐ立っている。毛の根もとのまわりの皮ふが小さく盛り上がっている〉。右の図には、交感神経から立毛筋へ「縮め!」の合図が届く矢印をそえる。テントのポールとロープの小さなたとえ図を添えてもよい」

本文との対応:
- 人の腕には、うぶ毛がたくさん生えている。その1本1本の根もとに、とても小さな筋肉がついている。「立毛筋(りつもうきん)」(本文44〜46行目)。
- ふだんの毛は、皮ふに対してななめにねている。立毛筋は、そのななめの毛の根もとから、皮ふの浅いほうへのびている(本文48行目。※200行目「毛包からななめにのびて、縮むと毛をまっすぐ立てる」)。
- 立毛筋が縮むと、毛がまっすぐ立つ(本文52行目)。このとき、毛の根もとのまわりの皮ふが、ぽこっと盛り上がる。これが鳥肌のぶつぶつの正体(本文54行目。※202行目)。
- 立毛筋に「縮め!」と合図を出しているのは交感神経(本文60〜62行目)。寒いときも、こわいときも、交感神経から立毛筋へ合図が届く(本文66行目)。
- 本文50〜52行目のテントのたとえは描かない(冒頭「📎マーカーから変えた点」)。本文64行目の心臓、108〜122行目のマウスの研究(幹細胞)は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **筋肉の付き方(最重要)**: 立毛筋の**下の端は毛の根もと(皮ふの中)の右側**、根もとの上から三分の二ほど下がったところ。**上の端は皮ふの浅いところ**(表面の線のすぐ下で、線にはふれない)、
  毛が出ている点から右へ、コマの幅の五分の一ほど。上の端の位置は**2コマで同じ**。筋肉は全体が皮ふの中にあり、皮ふより上の毛にはつかない。毛の左側にはない。
- **毛の向き(最重要)**: 左=右へななめにねる(皮ふの表面から40度ほど)。右=まっすぐ上。毛と根もとは皮ふの表面で折れない1本のまっすぐな線(左では根もとが左下へ、右では真下へ)。毛と根もとの長さは2コマで同じ。
- **縮み方(最重要)**: 左=ゆるんで細長く、ゆるやかに曲がる。右=短く、太く(左の2倍ほど)、まっすぐ。
- **盛り上がり(最重要)**: 右のコマだけ、**毛が出ているところのまわりだけ**が小さな丘のように盛り上がり、毛はそのてっぺんから立つ。左のコマの皮ふの表面はどこも平ら。
- **合図の矢印(最重要)**: 右のコマだけ、交感神経の先から**筋肉へ向かう**ディープティールの短い矢印。稲妻・火花・ジグザグにしない。左のコマの神経には矢印をつけない。
- **描き足し禁止(最重要)**: 汗腺・皮脂腺・血管・脂肪・皮ふの層・細胞・幹細胞・ほかの毛を描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows a greatly magnified cut straight down through human skin with one hair in it, at a normal time and at a goosebump time, side by side, so that children can compare them. It is not a technical or medical chart: there are no axes, no grids, no scales, no tick marks, no step numbers and no numbers anywhere.

At the very top of the image, centered, write 「立毛筋が縮むと、毛が立つ」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about two thirds of the image height tall, with a dark brown outline. Just above the left frame, centered on it, write 「ふつうのとき」 in bold. Just above the right frame, centered on it, write 「鳥肌のとき」 in bold. There is no arrow and no line between the two frames.

In both frames, the upper two fifths of the frame is air, filled with flat light teal (#92b5ab), and the lower three fifths is the skin, cut open so that we can see inside it, filled with flat cream (#fbf3e4). The skin surface between them is one dark brown line from the left side of the frame to the right side, at exactly the same height in both frames. Inside the skin there is nothing except the parts described below: no layers, no cells, no glands, no blood vessels and no fat.

In both frames there is exactly one hair, and it comes out of the skin at the same point in both frames, at the middle of the frame's width on the skin surface. The hair above the skin is one straight thick dark brown line, about three fifths as long as the air part of the frame is tall. Below the skin surface, the hair continues straight on in exactly the same direction into the skin as its root: draw the root as one slim pocket filled with cream and outlined in dark brown, about three times as wide as the hair, with the hair line running down its middle and a slightly wider, rounded bottom end; the root is about three fifths as long as the skin part of the frame is tall. The hair above the skin and the root below the skin always form one single straight line through the point where the hair comes out, like a straight stick pushed through the skin: the hair never bends at the skin surface. The hair and the root have the same lengths in both frames.

In both frames there is exactly one small muscle, drawn as a plain flat terracotta orange (#e08454) spindle shape, thicker in the middle and tapered at both ends, with a dark brown outline and no stripes. The whole muscle lies inside the skin, below the skin surface line. Its upper end is fixed in the shallow part of the skin, a short distance below the skin surface line without touching it, to the right of the point where the hair comes out by about one fifth of the frame's width; this upper end is at exactly the same place in both frames. Its lower end is attached to the right side of the root, about two thirds of the way down the root from the skin surface. So the muscle always lies on the right side of the root, the same side toward which the hair leans in the left frame, and runs diagonally from the root up to the shallow skin on the right. The muscle never touches the hair above the skin, never lies in the air, never runs along the skin surface line, never connects to another hair and is never on the left side of the root.

In both frames, one thin deep teal (#3a6960) line, the nerve, comes up from the bottom edge of the frame through the skin and ends a short distance below the middle of the muscle, without touching the root.

The left frame shows the normal time. The hair leans to the right, lying at a low slant of about forty degrees from the skin surface, with its tip pointing up and to the right. The root goes down and to the left from the skin surface at the same slant, continuing the same straight line. The muscle is relaxed: long and thin, about as thick as the root pocket is wide, and gently curved like a loose rubber band, running from the right side of the root, low down, up to its upper end on the right at a low slant. The skin surface is completely flat and straight across the whole frame: there is no bump anywhere. The nerve has a plain rounded tip and there is no arrow in this frame.

The right frame shows the goosebump time. The hair stands straight up, perfectly vertical, with the same length as in the left frame. The root goes straight down from the point where the hair comes out, with the same length as in the left frame. The muscle has contracted: it is clearly shorter than in the left frame and about twice as thick, a plump, straight spindle running steeply up and to the right from the right side of the root, about two thirds of the way down the root, to the same upper end in the shallow skin as in the left frame. Around the point where the hair comes out, and only there, the skin surface rises into one small, smooth, rounded bump like a tiny low hill, about one sixth of the frame's width wide and low; the bump is cream skin with the dark brown surface line going over it, and the hair stands straight up from the very top of the bump. The rest of the skin surface stays flat. From the tip of the nerve, draw one short, bold deep teal arrow pointing up to the middle of the muscle, with its arrowhead touching the muscle: this is the signal from the nerve to the muscle. It is a simple straight arrow, not lightning, not sparks and not a zigzag, and it points from the nerve to the muscle, never from the muscle to the nerve.

Labels in the left frame, each in dark brown with one thin straight dark brown leader line where one is mentioned: in the air, to the right of the hair and below its tip, write 「ななめにねた毛」, with a leader line that ends on the hair above the skin. In the skin, at the lower left, below the bottom end of the root, write 「毛の根もと」, with a leader line that ends on the root. In the skin, at the right, below the upper end of the muscle, write 「立毛筋(りつもうきん)」 on one line and 「ゆるんでいる」 on the next line, with a leader line that ends on the muscle. In the skin, near the bottom right corner of the frame, write 「皮ふ」, with no leader line.

Labels in the right frame, each in dark brown with one thin straight dark brown leader line: in the air, to the left of the hair, write 「まっすぐ立った毛」, with a leader line that ends on the hair. In the air, to the right of the hair, just above the skin surface, write 「皮ふが盛り上がる」, with a leader line that ends on the bump. In the skin, to the right of the upper end of the muscle, write 「立毛筋が縮む」, with a leader line that ends on the muscle. In the skin, at the right, at about the height of the arrow, write 「「縮め!」の合図」, with a leader line that ends on the arrow; this label is a pair of Japanese corner brackets around 縮め! followed by の合図, and both brackets must be drawn. In the skin, at the lower left, below the bottom end of the root, write 「交感神経」, with a leader line that goes to the right below the root and ends on the nerve.

Keep a clear empty margin above the title, below the frames and at the left and right edges, about one twentieth of the image height, so that no text, frame, hair or label touches or is cut off by the edges. Labels must not overlap the hairs, the roots, the muscles, the nerves, the arrow or the bump, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, angles and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, peach, beige, tan or any other skin tone, red, white, gray, black, light blue, sky blue, blue, green, yellow, mustard or purple, and do not use gradients, glows, sparkles, soft shading, skin textures, fur textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Human skin, both the outside of a forearm and the inside of a cut through the skin, is always flat cream with a dark brown outline, never pink, peach, beige or any skin tone, so that it does not suggest any particular skin color. Human hairs are always thin dark brown lines. Air, wherever it is drawn as a colored area or as small pockets of air, is always flat light teal. A muscle, only where this prompt asks for one, is always a plain flat terracotta orange spindle shape with a dark brown outline, with no stripes, no fibers and no texture. A nerve, only where this prompt asks for one, is always a thin flat deep teal line. Whenever a cat appears, draw it as one cute, simple, round picture-book cat that does not look like any particular real breed: one flat terracotta orange coat with no stripes, spots or patches, a cream muzzle and a cream chest, two upright pointed ears, two simple round dark brown dot eyes, a tiny dark brown nose, a small closed mouth with no teeth and no tongue, exactly four legs with soft round paws and no claws, and one tail; it wears no collar. Whenever a sparrow appears, draw it as one cute, simple, round picture-book Eurasian tree sparrow, the common sparrow of Japan: a shadow-tone (#bf673c) cap on the top of its head, a shadow-tone back and wings with a few short dark brown stripes, cream cheeks with one small dark brown spot on the cheek, a small dark brown patch under the beak, a cream belly, a short dark brown beak, two simple round dark brown dot eyes, a calm, content expression, two thin dark brown legs and a short tail. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline. Do not draw any person's face, head, body, hand, wrist, fingers, elbow, shoulder or legs anywhere: the only human body part allowed is a piece of a forearm where this prompt asks for one, and it is always cut off by the sides of its frame or panel at both ends. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or sick: no needles, no wounds, no blood, no red or irritated skin, no rash, no pimples, no hissing, no bared teeth, no fangs, no claws, no angry faces, no flattened ears, no ghosts, no monsters and no dark scenes. Never draw shaking lines, trembling lines, motion lines or shivering marks around an arm, a cat or a bird. Never give a hair, a muscle, a nerve, the skin or anything other than the cat and the sparrow a face, eyes or a mouth: this is a science picture, not a character picture. Never draw sweat glands, oil glands, blood vessels, blood, fat, skin layers, cells, stem cells, seeds, nerves wrapped like ribbons around anything, new hairs sprouting, or any other part inside the skin that this prompt does not ask for. Do not draw mice, rats, laboratories, microscopes, test tubes, magnifying glasses, thermometers, clocks, calendars, futons, beds, clothes, sleeves, down jackets, tents, poles, ropes, music notes, speakers, headphones, fried chicken, geese, the Sun, the Moon, clouds, trees, buildings, maps, flags, logos, or anything else that this prompt does not ask for; a single twig is allowed only where this prompt asks for it. In this image, there is no cat, no sparrow, no twig, no forearm seen from the outside, no snowflakes and no small air pockets; there is exactly one hair in each frame; the only terracotta orange is the one muscle in each frame; and the only deep teal is the one nerve line in each frame and the one arrow in the right frame. There is no tent, no pole and no rope.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「立毛筋が縮むと、毛が立つ」「ふつうのとき」「鳥肌のとき」「ななめにねた毛」「毛の根もと」「立毛筋(りつもうきん)」「ゆるんでいる」「皮ふ」「まっすぐ立った毛」「皮ふが盛り上がる」「立毛筋が縮む」「「縮め!」の合図」「交感神経」. The parentheses are full-width Japanese parentheses, and the exclamation mark may be drawn either narrow or full width. Do not draw any numbers, units, other text, letters, English words, medical terms, the words 毛包, 幹細胞 or アドレナリン, symbols used as text or color codes anywhere in the image. The arrow, the leader lines and the frames are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **筋肉の付き方(最重要)**: 両方のコマで、テラコッタの筋肉が**皮ふの中**にあり、**下の端が毛の根もと(皮ふの中のふくろ)の右側**、**上の端が皮ふの浅いところ(表面の線のすぐ下)で、毛が出ている点より右**か。
  筋肉が皮ふより上の毛につながっている・空気の中にある・表面の線に沿って水平に寝ている・根もとの左側にある・根もとの一番下(丸いところ)や表面の線そのものにつながっている、は不採用
  (本文48行目「ななめの毛の根もとから、皮ふの浅いほうへのびています」と合わない)。筋肉の上の端が2コマでおおよそ同じ位置か。
- **毛の向き(最重要)**: 左の毛が**右へななめにねて**いて、右の毛が**まっすぐ上**に立っているか。左右が逆(左が立ち、右がねる)・右の毛もななめ、は不採用。
  毛と根もとが**皮ふの表面で折れずに1本のまっすぐな線**になっているか(右のコマで、皮ふより上の毛だけが立ち、根もとはななめのまま、になっていたら不採用)。
- **縮み方(最重要)**: 右の筋肉が左より**短く、太い**か。下記チェックリストの測定コマンドで「長さの比(右÷左)」0.85以下、「太さの比(右÷左)」1.4以上を目安にする。
  右のほうが長い・細い、は「縮む」と正反対なので不採用。
- **盛り上がり(最重要)**: 右のコマで、**毛が出ているところのまわりだけ**が小さく盛り上がり、毛がそのてっぺんから立っているか。盛り上がりが毛の横・筋肉の上の端の上にずれている・へこみになっている・
  表面全体が波打っている、は不採用。左のコマの表面がどこも平らか(左にも盛り上がりがあったら不採用)。
- **合図の矢印(最重要)**: 右のコマだけに、交感神経(ディープティールの線)の先から**筋肉へ向かう**矢印があり、矢じりが筋肉にふれているか。矢印の向きが逆(筋肉→神経)・稲妻・火花・ジグザグになっていないか。
  左のコマに矢印が無いか。神経が根もとや毛につながっていないか。
- **描き足し(最重要)**: 汗腺(くるくる巻いた管)・皮脂腺(根もとの横のふくろ)・血管・脂肪のつぶ・皮ふの層の線・細胞・ほかの毛・新しく生えかけた毛が描かれていないか。
  小さな描き足しは PIL でクリームに塗りつぶして消す。大きい・数が多い場合は再生成する。
- **怖い・痛そうな表現(最重要)**: 皮ふが赤い・傷・血・針・発疹のような表現になっていないか。毛・筋肉・神経に顔が描かれていないか。
- ラベルの対応: 「ななめにねた毛」→左の皮ふより上の毛、「毛の根もと」→左の根もと、「立毛筋(りつもうきん)/ゆるんでいる」→左の筋肉、「皮ふ」→左の皮ふ、
  「まっすぐ立った毛」→右の毛、「皮ふが盛り上がる」→右の盛り上がり、「立毛筋が縮む」→右の筋肉、「「縮め!」の合図」→右の矢印、「交感神経」→右の神経。見出し「ふつうのとき」が左、「鳥肌のとき」が右か。
- 文字(立毛筋が縮むと、毛が立つ/ふつうのとき/鳥肌のとき/ななめにねた毛/毛の根もと/立毛筋(りつもうきん)/ゆるんでいる/皮ふ/まっすぐ立った毛/皮ふが盛り上がる/立毛筋が縮む/「縮め!」の合図/交感神経)が崩れていないか
  (「筋」が「節」「箭」に、「縮」が「宿」「縦」に、「肌」が「肋」「飢」に、「盛」が「感」「成」に、「感」「神」「経」「合図」の字形、ふりがな「(りつもうきん)」の欠落・誤り・全角かっこ、
  「「縮め!」」のかぎかっこの欠落、「ぐ」「ぶ」の濁点、「っ」の小ささに注意)、端で切れていないか。数字・英字・色コード・「毛包」「幹細胞」の文字が紛れ込んでいないか。
- 配色: 皮ふがクリーム(ピンク・ベージュになっていないか)、空気が淡ティール、筋肉がテラコッタ(赤になっていないか)、神経と矢印がディープティール、毛がダークブラウンか。
- テント・ロープ・ネコ・スズメ・腕の外側の絵・マウス・人物・手が描かれていないか。
- **筋肉の付き方・毛の向き・縮み方・盛り上がり・合図の矢印のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (枠=角丸の四角、空気=淡ティールの長方形、皮ふ=クリームの長方形、表面=線、毛=太い線、根もと=太いダークブラウンの線の上に細いクリームの線を重ねたふくろ+円、
  筋肉=紡錘形の多角形、盛り上がり=弦〈円の一部〉、神経=線、矢印=線と三角形で、座標計算で正確に描ける。
  1200×900 のときの目安: 枠は x=40〜580 / 620〜1160、y=150〜740。皮ふの表面は y=386(2コマ共通)。毛が出る点は x=310 / 890。
  左: 毛は右上へ40度で長さ160、根もとは左下へ40度で長さ210(ふくろの幅22)、筋肉は根もとの上から140の点 → (x=415, y=408)、最大の太さ12。
  右: 盛り上がりは幅90・高さ26(てっぺん y=360)、毛は y=360 → 200 の縦線、根もとは y=386 → 596、筋肉は (890, 526) → (995, 408)、最大の太さ28。
  神経は枠の下の端から、筋肉のまん中の40px下まで。この座標で仮に作図した図を下の測定コマンドにかけると「長さの比 0.70・太さの比 2.40」で、合格の目安に入ることを確認済み。
  文字は IPAゴシックで描く。IPAGothic に「筋」「縮」「肌」「盛」「交」「感」「神」「経」「根」「合」「図」のグリフがあることは確認済み)。
  文字だけの崩れは、その部分を周りの色(空気の部分は淡ティール、皮ふの部分はクリーム)で塗りつぶして IPAゴシックで書き直す。

---

## 3. 解説イラスト2: ネコの毛・スズメの羽毛・人のうぶ毛(`illustrations/torihada-02.png`)

本文該当箇所: 88行目の📎(「毛が立つと、空気の毛布ができる」節の末尾、「毛が逆立つと、体が大きく見えます。相手をおどかして、身を守るのに役立つと考えられています。」の直後)。マーカーの文言:
「3つを横に並べた比較。左=毛を逆立てて大きく見えるネコ〈「こわいとき:体を大きく見せる」〉。中央=冬にまんまるにふくらんだスズメ〈羽毛のあいだに空気の層を点線や小さな丸で表し「寒いとき:空気をためて温かく」〉。右=鳥肌が立った人の腕〈うぶ毛が立っているが、毛がうすく短いので、空気の層はほとんどできない〉。人の腕の下に「毛を立てる仕組みは残っているが、毛がうすい」と書く」

本文との対応:
- ネコがこわがったり、おこったりしたとき、背中やしっぽの毛がぶわっと逆立つ(本文34行目)。ネコの毛が立つのは、人の鳥肌と同じなかまの反応(本文38行目)。
- 毛が逆立つと、体が大きく見える。相手をおどかして身を守るのに役立つと考えられている(本文86行目)。
- 冬の公園で、スズメがまんまるにふくらんでいる(本文36行目)。鳥がふくらむのも、羽毛を立てる、よくにた動き(本文38行目)。
- 毛が立つと、毛と毛のあいだに空気がたくさんたまり、体の熱をにがしにくくする(本文76行目)。冬のスズメも羽毛を立てて、体のまわりに空気をためている(本文80行目)。
- ただし鳥が立てているのは毛ではなく羽毛。羽毛を立てる筋肉や神経が人の鳥肌とまったく同じかどうかは確認できなかった(本文82行目)。→ **スズメに筋肉・皮ふのぶつぶつを描かない。「羽毛」と書く。**
- 人の腕の毛は、ネコの毛よりずっとうすくて短い。毛が立っても、空気の毛布はほとんどできない(本文94行目)。毛を立てる仕組みだけは体に残り続けている(本文98行目)。
- 本文78行目のダウンジャケットのたとえは描かない(服を描くと人物に見えやすく、図が混み合うため)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **鳥と人を同じ仕組みに見せない(最重要)**: スズメには皮ふの断面・筋肉・神経・ぶつぶつを描かない。スズメのラベルは「羽毛」。3つのコマのあいだに矢印・「=」・線を描かない。
  画像のどこにも「鳥肌」「同じ」の文字を入れない。
- **ネコは怖くしない(最重要)**: 毛がふくらんで体が大きく見えるだけ。目は丸く見開いた「びっくり」、口は閉じる。威嚇・牙・爪・怒り顔・耳を伏せた顔・背中の鋭いアーチにしない。
- **空気の層(最重要)**: 淡ティールの小さな丸は**スズメの羽毛の内側だけ**。ネコ・人の腕のまわりには描かない(人の腕は「空気の層は/ほとんどできない」)。
- **人の腕(最重要)**: コマの左右のふちで切れた腕の一部。手・指・ひじ・顔を描かない。うぶ毛は短く細く、本数も少なく、ぶつぶつのてっぺんからまっすぐ立つ。
- 説明の左右対応: 左「こわいとき:/体を大きく見せる」、中央「寒いとき:/空気をためて温かく」、右「毛を立てる仕組みは/残っているが、毛がうすい」。
- ふるえの線を描かない(ふるえは鳥肌と別の仕組み。本文126行目)。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that compares three separate pictures side by side: a cat with its fur standing up, a sparrow puffed up with its feathers, and a piece of a human forearm with goosebumps. The three pictures are only placed next to each other for comparison: they are not steps, and nothing connects them. It is not a technical chart: there are no axes, no grids, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「ネコの毛・スズメの羽毛・人のうぶ毛」 in bold dark brown. The small dots in it are Japanese middle dots.

Below the title, draw three frames of exactly the same size in one row, a left frame, a middle frame and a right frame, with small equal gaps between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about three tenths of the image width wide and about one half of the image height tall, with a flat light teal (#92b5ab) fill and a dark brown outline. Just above the left frame, centered on it, write 「ネコ」 in bold. Just above the middle frame, centered on it, write 「スズメ」 in bold. Just above the right frame, centered on it, write 「人の腕」 in bold. There are no arrows, no equals signs and no lines between the frames.

The left frame shows one cat seen from the side, facing right, standing on all four legs on one short straight dark brown ground line near the bottom of the frame, filling about two thirds of the frame. All of its fur is standing up: the outline of its back, sides and neck is made of many short, soft, rounded tufts that stick straight out, so the whole cat looks puffed up, round and clearly bigger than a normal cat, like a fluffy ball. Its tail stands up and is puffed up thick and fluffy, like a soft round brush. Its back is gently rounded, not a sharp arch. Its ears stand upright, its round dot eyes are wide open in surprise, and its small mouth is closed: it looks startled, not angry, and it is cute, not scary. In the upper part of the frame, above the cat's back, write 「逆立った毛」, with one thin straight dark brown leader line that ends on the puffed-up fur of the cat's back.

The middle frame shows one sparrow sitting on one simple, thin, straight dark brown twig that crosses the lower part of the frame horizontally; the sparrow's two thin legs hold the twig. The sparrow faces left. It is puffed up into an almost perfectly round ball, about half of the frame's width wide, with its feathers fluffed out so that its outline is soft and gently scalloped; its head is sunk into the round body, so we see a round ball with a small head, a short beak, a short tail and two thin legs. Inside the sparrow's round body, close to its outline, draw a ring of about twelve tiny flat light teal circles with thin dark brown outlines, evenly spaced around the body, but not on its face or its beak: these are the pockets of air held among the fluffed feathers. The circles stay inside the sparrow's outline. The sparrow has no bumps, no bare skin and nothing drawn under its feathers. In the upper part of the frame, above the sparrow, write 「羽毛」, with one thin straight dark brown leader line that ends on the fluffy feathers on top of the sparrow's back. To the right of the sparrow, write 「空気の層」, with one thin straight dark brown leader line that ends on one of the tiny light teal circles.

The right frame shows a close-up of a piece of a human forearm seen from the side: one wide horizontal band of flat cream skin with a dark brown outline, about one quarter of the frame's height thick, crossing the frame from its left side to its right side a little above the middle of the frame's height, cut off by the frame's outline at both ends, so that no hand, wrist, fingers, elbow or any other part of the person is shown. Along the top edge of the arm, draw about six small, smooth, rounded bumps, evenly spaced, each a low gentle dome in the same cream as the arm. From the very top of each bump, exactly one short, thin, dark brown hair stands straight up, about as tall as a bump is wide. These hairs are few, short and thin, much thinner and shorter than the cat's fur. The bumps are soft and calm, not red and not like a rash. There are no tiny air circles and no fluffy layer around the arm. In the upper part of the frame, above the hairs, write 「うぶ毛」, with one thin straight dark brown leader line that ends on one hair. In the lower part of the frame, below the arm, write 「空気の層は」 on one line and 「ほとんどできない」 on the next line, with no leader line.

Below the frames, write one short explanation centered under each frame, in bold, each on two lines. Under the left frame: 「こわいとき:」 on the first line and 「体を大きく見せる」 on the second line. Under the middle frame: 「寒いとき:」 on the first line and 「空気をためて温かく」 on the second line. Under the right frame: 「毛を立てる仕組みは」 on the first line and 「残っているが、毛がうすい」 on the second line. The three explanations are lined up at the same height.

Keep a clear empty margin above the title, below the explanations and at the left and right edges, about one twentieth of the image height, so that no text, frame, animal or arm touches or is cut off by the edges. Labels must not overlap the cat, the sparrow, the twig, the arm or the hairs, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, angles and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, peach, beige, tan or any other skin tone, red, white, gray, black, light blue, sky blue, blue, green, yellow, mustard or purple, and do not use gradients, glows, sparkles, soft shading, skin textures, fur textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Human skin, both the outside of a forearm and the inside of a cut through the skin, is always flat cream with a dark brown outline, never pink, peach, beige or any skin tone, so that it does not suggest any particular skin color. Human hairs are always thin dark brown lines. Air, wherever it is drawn as a colored area or as small pockets of air, is always flat light teal. A muscle, only where this prompt asks for one, is always a plain flat terracotta orange spindle shape with a dark brown outline, with no stripes, no fibers and no texture. A nerve, only where this prompt asks for one, is always a thin flat deep teal line. Whenever a cat appears, draw it as one cute, simple, round picture-book cat that does not look like any particular real breed: one flat terracotta orange coat with no stripes, spots or patches, a cream muzzle and a cream chest, two upright pointed ears, two simple round dark brown dot eyes, a tiny dark brown nose, a small closed mouth with no teeth and no tongue, exactly four legs with soft round paws and no claws, and one tail; it wears no collar. Whenever a sparrow appears, draw it as one cute, simple, round picture-book Eurasian tree sparrow, the common sparrow of Japan: a shadow-tone (#bf673c) cap on the top of its head, a shadow-tone back and wings with a few short dark brown stripes, cream cheeks with one small dark brown spot on the cheek, a small dark brown patch under the beak, a cream belly, a short dark brown beak, two simple round dark brown dot eyes, a calm, content expression, two thin dark brown legs and a short tail. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline. Do not draw any person's face, head, body, hand, wrist, fingers, elbow, shoulder or legs anywhere: the only human body part allowed is a piece of a forearm where this prompt asks for one, and it is always cut off by the sides of its frame or panel at both ends. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or sick: no needles, no wounds, no blood, no red or irritated skin, no rash, no pimples, no hissing, no bared teeth, no fangs, no claws, no angry faces, no flattened ears, no ghosts, no monsters and no dark scenes. Never draw shaking lines, trembling lines, motion lines or shivering marks around an arm, a cat or a bird. Never give a hair, a muscle, a nerve, the skin or anything other than the cat and the sparrow a face, eyes or a mouth: this is a science picture, not a character picture. Never draw sweat glands, oil glands, blood vessels, blood, fat, skin layers, cells, stem cells, seeds, nerves wrapped like ribbons around anything, new hairs sprouting, or any other part inside the skin that this prompt does not ask for. Do not draw mice, rats, laboratories, microscopes, test tubes, magnifying glasses, thermometers, clocks, calendars, futons, beds, clothes, sleeves, down jackets, tents, poles, ropes, music notes, speakers, headphones, fried chicken, geese, the Sun, the Moon, clouds, trees, buildings, maps, flags, logos, or anything else that this prompt does not ask for; a single twig is allowed only where this prompt asks for it. In this image, there are no cuts through the skin, no muscles, no nerves, no roots of hairs, no arrows, no equals signs and no snowflakes; the tiny light teal air circles are only inside the sparrow's feathers; the only twig is the one the sparrow sits on; and there is exactly one cat, exactly one sparrow and exactly one piece of forearm.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「ネコの毛・スズメの羽毛・人のうぶ毛」「ネコ」「スズメ」「人の腕」「逆立った毛」「羽毛」「空気の層」「うぶ毛」「空気の層は」「ほとんどできない」「こわいとき:」「体を大きく見せる」「寒いとき:」「空気をためて温かく」「毛を立てる仕組みは」「残っているが、毛がうすい」. The colons may be drawn either narrow or full width. Do not draw any numbers, units, other text, letters, English words, the words 鳥肌, 同じ or 名残, symbols used as text or color codes anywhere in the image. The leader lines, the ground line, the twig and the frames are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **鳥と人を同じ仕組みに見せていないか(最重要)**: スズメに皮ふの断面・筋肉・神経・ぶつぶつ・むき出しの皮ふが描かれていないか。スズメのラベルが「羽毛」か(「毛」「鳥肌」になっていないか)。
  3つのコマのあいだに矢印・「=」・線が無いか。画像のどこにも「鳥肌」「同じ」の文字が無いか(本文82行目「確認できませんでした」と食い違うため、あれば不採用)。
- **ネコの表情(最重要)**: 毛がふくらんで体が大きく見えるか。牙・開いた口・爪・怒った目・伏せた耳・鋭く丸めた背中・シャーッという吹き出しになっていないか(あれば再生成)。
  しま・ぶち模様・首輪が無いか。足が4本か。
- **空気の層(最重要)**: 淡ティールの小さな丸が**スズメの羽毛の内側だけ**にあるか。丸がスズメの外へ散らばって泡・雪・水玉に見える、ネコや腕のまわりにもある、になっていないか。
  「空気の層」の線が丸を指しているか。
- **人の腕(最重要)**: 腕がコマの左右のふちで切れていて、手・指・ひじ・顔・人物が描かれていないか。毛が**ぶつぶつのてっぺんから1本ずつまっすぐ上へ**立っているか。
  毛がネコの毛のように長く・多くなっていないか(本文94行目「ずっとうすくて、短い」)。腕のまわりにふるえの線・空気の丸が無いか。肌がクリーム(ピンク・ベージュになっていないか)。
- **説明の左右対応(最重要)**: 左のコマ(ネコ)の下に「こわいとき:/体を大きく見せる」、中央(スズメ)の下に「寒いとき:/空気をためて温かく」、右(人の腕)の下に「毛を立てる仕組みは/残っているが、毛がうすい」か。
  見出し「ネコ」「スズメ」「人の腕」がそれぞれの絵の上にあるか。取り違えは不採用。
- ラベルの対応: 「逆立った毛」→ネコの背中の毛、「羽毛」→スズメの背中の羽毛、「空気の層」→淡ティールの丸、「うぶ毛」→腕の毛、「空気の層は/ほとんどできない」→右のコマの腕の下。
- スズメがまんまるで、小枝に止まっているか。スズメが寒さでふるえている・弱っている・目を閉じてぐったりしている、になっていないか。木・雪が描かれていないか。
- 文字(ネコの毛・スズメの羽毛・人のうぶ毛/ネコ/スズメ/人の腕/逆立った毛/羽毛/空気の層/うぶ毛/空気の層は/ほとんどできない/こわいとき:/体を大きく見せる/寒いとき:/空気をためて温かく/毛を立てる仕組みは/残っているが、毛がうすい)が崩れていないか
  (「羽」が「习」「翌」に、「腕」が「腹」「脇」に、「層」が「僧」「屑」に、「逆」が「遊」「送」に、「温」が「湿」に、「残」が「浅」に、「仕組」の字形、中黒「・」の欠落、「ぶ」「ど」「で」「が」の濁点、
  「っ」の小ささに注意)、端で切れていないか。数字・英字・色コード・「鳥肌」「同じ」の文字が紛れ込んでいないか。
- 配色: ネコがテラコッタ(赤・黄色・茶色のしまになっていないか)、スズメが陰影色+クリーム+ダークブラウン(灰色・黒・白になっていないか)、腕がクリーム、コマの中・空気の丸が淡ティールか。
- 筋肉・神経・断面図・ダウンジャケット・服・人物・マウス・ガチョウが描かれていないか。
- **ネコ・スズメの形や表情が崩れた場合は、再生成を優先する**(動物は PIL では描きにくいため)。
  **余計な矢印・「=」・線、腕のまわりの空気の丸、ふるえの線は、PIL で周りの色(コマの中は淡ティール、コマの外はクリーム)に塗りつぶして消す。**
  **右のコマの腕が崩れた場合(手・指が出ている、毛がぶつぶつの外から生えている等)は、コマの中を PIL で作図し直す**(コマの中=淡ティール、腕=横長の長方形、ぶつぶつ=半円、毛=短い縦線)。
  文字だけの崩れは、その部分を周りの色で塗りつぶして IPAゴシックで書き直す(IPAGothic に「羽」「腕」「層」「逆」「温」「残」「仕」「組」のグリフがあることは確認済み)。

---

## 4. 解説イラスト3: 寒さも、こわさも、同じスイッチ(流れ図)(`illustrations/torihada-03.png`)

**この節の行番号は、イラスト3の📎を足した後の `articles/torihada.md` の行番号**(冒頭の注記を参照。71行目までは追加前と同じ)。

本文該当箇所: 72行目の📎(「合図を出すのは「交感神経」」節の末尾、「立毛筋は、ふつうは自分の意思では動かせません。「鳥肌を立てよう」と思わなくても、勝手に立ってしまうのは、そのためです。」の直後)。
本文での順番は、イラスト1(56行目)とイラスト2(90行目)のあいだ。マーカーの文言:
「左から右への流れ図。左に2枚のカードを上下に並べる。上=「寒いとき」〈雪の結晶〉、下=「こわいとき」〈びっくりを表すとげとげの形。おばけ・人の顔は描かない〉。2枚のカードから出た矢印が、まん中の1つのスイッチ=「交感神経(がんばるスイッチ)」に集まる。スイッチから「立毛筋へ合図が届く」矢印が右へのび、右に、うぶ毛が立ってぶつぶつになった腕の一部〈「鳥肌が立つ」〉。題は「寒さも、こわさも、同じスイッチ」。感動の鳥肌は、くわしい仕組みがまだはっきり分かっていないため、この図には入れない」

本文との対応:
- 冒頭の問い: 寒さと、こわさと、感動。まるでちがう場面なのに、どうして同じぶつぶつができるのか(本文12行目)。
- 立毛筋に「縮め!」と合図を出しているのは交感神経(本文60〜62行目)。交感神経は、体の「がんばるスイッチ」のような神経(本文64行目。たとえは書き手によるもの、※208行目)。
- 寒いときも、こわいときも、このスイッチが入る。すると交感神経から立毛筋へ、合図が届く(本文66行目)。寒さやこわさで立毛筋が縮んで鳥肌が立つことは、辞典の語義に基づく(※206行目)。
- 寒さも、こわさも、同じスイッチにつながっている。だから、ちがう場面でも同じぶつぶつができる(本文68行目)。→ **題「寒さも、こわさも、同じスイッチ」**。
- 立毛筋が縮むと毛がまっすぐ立ち、毛の根もとのまわりの皮ふが盛り上がる(本文52〜54行目)。→ 右の腕の、ぶつぶつのてっぺんから立つ毛。
- **描かないもの**: 感動の鳥肌(本文144行目「くわしい仕組みは、まだはっきり分かっていません」)、心臓のどきどき(本文64行目。この図は鳥肌までの道すじに絞る)、
  皮ふの中の立毛筋(イラスト1が受け持つ)、マウスの研究の幹細胞(本文110〜124行目)、ふるえ(本文126〜138行目。別の仕組み)。

**重要(科学的な正確さ・本文の確からしさを超えない)**:
- **入口は「寒いとき」「こわいとき」の2つだけ(最重要)**: 3枚目のカード・感動・音楽・音符・ハート・点線の矢印・「?」を描かない。
- **スイッチは1つ(最重要)**: 2枚のカードの矢印が、**同じ1つのスイッチ**に集まる。カードごとに別のスイッチ・別の道すじにしない(本文68行目「同じスイッチ」と食い違うため)。
- **矢印の向き(最重要)**: 入口の2本は**カード → スイッチ**、出口の1本は**スイッチ → 腕のパネル**。逆向き・カードどうしをつなぐ・腕からスイッチへ戻る矢印にしない。出口の矢印は1本で、途中で分かれない。
- **交感神経の名前とたとえを両方書く(最重要)**: スイッチの上に「交感神経」、下に「(がんばるスイッチ)」。たとえだけの絵だと、体の中に電気のスイッチがあるように読まれるため。
  電球・電線・コード・電池・電気の火花・「ON」「OFF」の英字を描かない。
- **こわくしない(最重要)**: 「こわいとき」のカードは、テラコッタのとげとげの形だけ。おばけ・暗い部屋・こわがる人の顔・目・口・爆発・炎・稲妻を描かない。
- **右の腕(最重要)**: パネルの左右のふちで切れた腕の一部。手・指・ひじ・顔を描かない。毛は**ぶつぶつのてっぺんから1本ずつまっすぐ上へ**。ふるえの線を描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that shows, from left to right, how two different situations, feeling cold and feeling scared, both turn on the same single switch in the body, and how that switch makes goosebumps appear on the arm. It is not a technical or medical chart: there are no axes, no grids, no scales, no tick marks, no step numbers and no numbers anywhere.

At the very top of the image, centered, write 「寒さも、こわさも、同じスイッチ」 in bold dark brown.

Below the title, the picture has three parts in one row: a left column with two cards, one switch in the middle, and one panel with a piece of forearm on the right.

The left column occupies roughly the left quarter of the image width. In it, draw two rounded rectangle cards of exactly the same size, one above the other, with a clear gap between them and with their left and right edges exactly lined up, each with a thick dark brown outline. The upper card is filled with flat light teal (#92b5ab), like cold air. At the top of the upper card, inside it, write 「寒いとき」 in bold. Below this text, inside the upper card, draw three small cream snowflakes, spread out and not touching each other, the text or the card's outline. The lower card is filled with flat cream. At the top of the lower card, inside it, write 「こわいとき」 in bold. Below this text, inside the lower card, draw one simple spiky shape like a small star-shaped burst with about ten short, even points, filled with flat terracotta orange (#e08454) with a dark brown outline, like the mark that picture books draw next to someone who is startled. It is one closed flat shape with nothing written or drawn inside it; it is not an explosion, not fire, not lightning and not a group of lines. The lower card has no ghost, no monster, no dark room, no person, no face, no eyes and no mouth.

In the middle of the image, slightly left of the center, draw one large, simple wall switch seen from the front: a tall rounded rectangle plate about three twentieths of the image width wide and about one third of the image height tall, filled with flat deep teal (#3a6960) with a thick dark brown outline. In the middle of the plate there is one tall vertical dark brown slot, and in the slot there is one cream lever with a dark brown outline that is pushed up to the top of the slot, which shows that the switch is turned on. The switch has no face, no letters, no light, no light bulb, no wires, no cord, no plug, no battery and no sparks. Just above the switch plate, centered on it, write 「交感神経」 in bold. Just below the switch plate, centered on it, write 「(がんばるスイッチ)」.

From the right edge of the upper card, draw one straight thick dark brown arrow going down and to the right, ending with its arrowhead touching the upper part of the left side of the switch plate. From the right edge of the lower card, draw one straight thick dark brown arrow going up and to the right, ending with its arrowhead touching the lower part of the left side of the switch plate. The two arrows start from the two different cards and meet at the one switch. These two arrows have no labels, and there is no arrow or line between the two cards.

On the right side of the image, occupying roughly the right three tenths of the image width, draw one tall rounded rectangle panel with a flat light teal fill and a thick dark brown outline, about as tall as the switch plate or a little taller. Just above the panel, centered on it, write 「鳥肌が立つ」 in bold. Inside the panel, a little below its middle, draw a close-up of a piece of a human forearm seen from the side: one wide horizontal band of flat cream skin with a dark brown outline, about one fifth of the panel's height thick, crossing the panel from its left side to its right side, cut off by the panel's outline at both ends, so that no hand, wrist, fingers, elbow or any other part of the person is shown. Along the top edge of the arm, draw about six small, smooth, rounded bumps, evenly spaced, each a low gentle dome in the same cream as the arm and outlined by the same dark brown line. From the very top of each bump, exactly one short, thin, dark brown hair stands straight up, about as tall as two bumps are wide. Each hair comes out of the center of its own bump: there are no hairs between the bumps and no bumps without a hair. The bottom edge of the arm is one smooth straight line with no bumps and no hairs. The bumps are soft and calm, not red, not sore and not like a rash.

From the right edge of the switch plate, draw one straight, bold, horizontal deep teal arrow pointing to the right, ending with its arrowhead touching the left side of the right panel at about the height of the hairs on the arm: this is the signal from the switch. It is one simple straight arrow that does not split, not lightning, not sparks and not a zigzag. Just above this arrow, centered on it, write 「立毛筋へ」 on one line and 「合図が届く」 on the next line, small enough that this text does not touch the switch plate or the panel.

Keep a clear empty margin above the title, below the lower card and the text under the switch, and at the left and right edges, about one twentieth of the image height, so that no text, card, switch, panel or arrow touches or is cut off by the edges. Text must not overlap the snowflakes, the spiky shape, the switch, the arm, the hairs or the arrows.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths, angles and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as pink, peach, beige, tan or any other skin tone, red, white, gray, black, light blue, sky blue, blue, green, yellow, mustard or purple, and do not use gradients, glows, sparkles, soft shading, skin textures, fur textures or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. Human skin, both the outside of a forearm and the inside of a cut through the skin, is always flat cream with a dark brown outline, never pink, peach, beige or any skin tone, so that it does not suggest any particular skin color. Human hairs are always thin dark brown lines. Air, wherever it is drawn as a colored area or as small pockets of air, is always flat light teal. A muscle, only where this prompt asks for one, is always a plain flat terracotta orange spindle shape with a dark brown outline, with no stripes, no fibers and no texture. A nerve, only where this prompt asks for one, is always a thin flat deep teal line. Whenever a cat appears, draw it as one cute, simple, round picture-book cat that does not look like any particular real breed: one flat terracotta orange coat with no stripes, spots or patches, a cream muzzle and a cream chest, two upright pointed ears, two simple round dark brown dot eyes, a tiny dark brown nose, a small closed mouth with no teeth and no tongue, exactly four legs with soft round paws and no claws, and one tail; it wears no collar. Whenever a sparrow appears, draw it as one cute, simple, round picture-book Eurasian tree sparrow, the common sparrow of Japan: a shadow-tone (#bf673c) cap on the top of its head, a shadow-tone back and wings with a few short dark brown stripes, cream cheeks with one small dark brown spot on the cheek, a small dark brown patch under the beak, a cream belly, a short dark brown beak, two simple round dark brown dot eyes, a calm, content expression, two thin dark brown legs and a short tail. Snowflakes, only where this prompt asks for them, are small simple six-armed cream snowflakes with a thin dark brown outline. Do not draw any person's face, head, body, hand, wrist, fingers, elbow, shoulder or legs anywhere: the only human body part allowed is a piece of a forearm where this prompt asks for one, and it is always cut off by the sides of its frame or panel at both ends. The mood is calm, gentle and cheerful, suitable for children, and nothing should look scary, painful or sick: no needles, no wounds, no blood, no red or irritated skin, no rash, no pimples, no hissing, no bared teeth, no fangs, no claws, no angry faces, no flattened ears, no ghosts, no monsters and no dark scenes. Never draw shaking lines, trembling lines, motion lines or shivering marks around an arm, a cat or a bird. Never give a hair, a muscle, a nerve, the skin or anything other than the cat and the sparrow a face, eyes or a mouth: this is a science picture, not a character picture. Never draw sweat glands, oil glands, blood vessels, blood, fat, skin layers, cells, stem cells, seeds, nerves wrapped like ribbons around anything, new hairs sprouting, or any other part inside the skin that this prompt does not ask for. Do not draw mice, rats, laboratories, microscopes, test tubes, magnifying glasses, thermometers, clocks, calendars, futons, beds, clothes, sleeves, down jackets, tents, poles, ropes, music notes, speakers, headphones, fried chicken, geese, the Sun, the Moon, clouds, trees, buildings, maps, flags, logos, or anything else that this prompt does not ask for; a single twig is allowed only where this prompt asks for it. In this image, there is no cat, no sparrow, no twig, no cut through the skin, no muscle, no thin nerve line, no roots of hairs, no small air pockets, no heart, no music notes, no person and no face anywhere; the only snowflakes are the three in the upper card; the only switch is the one in the middle; the only terracotta orange is the spiky shape in the lower card; the only deep teal is the switch plate and the one arrow from the switch to the panel; and there is exactly one piece of forearm.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「寒さも、こわさも、同じスイッチ」「寒いとき」「こわいとき」「交感神経」「(がんばるスイッチ)」「立毛筋へ」「合図が届く」「鳥肌が立つ」. The parentheses are full-width Japanese parentheses. Do not draw any numbers, units, other text, letters, English words, words on or near the switch, exclamation marks, question marks, the words 感動, 心臓, 幹細胞, ふるえ or マウス, symbols used as text or color codes anywhere in the image. The arrows, the switch, the spiky shape, the snowflakes, the panel and the cards are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **入口の数(最重要)**: 左のカードが「寒いとき」「こわいとき」の**2枚だけ**か。3枚目のカード・感動の場面・音符・ハート・点線の矢印・「?」が描き足されていないか(本文144行目「まだはっきり分かっていません」を超えるため、あれば不採用)。
- **スイッチは1つ・矢印の向き(最重要)**: 2本の矢印が**2枚のカードから、同じ1つのスイッチへ**向かっているか。カードごとに別のスイッチ・別の道すじになっていないか。
  出口の矢印が**スイッチから腕のパネルへ1本**で、分かれていないか。逆向き(スイッチ→カード、腕→スイッチ)・カードどうしをつなぐ矢印になっていないか。
- **ラベルの対応(最重要)**: 「交感神経」がスイッチの上、「(がんばるスイッチ)」がスイッチの下、「立毛筋へ/合図が届く」がディープティールの矢印の上、「鳥肌が立つ」が腕のパネルの上か。
  「寒いとき」が淡ティールのカード(雪の結晶)、「こわいとき」がクリームのカード(とげとげの形)か。取り違えは不採用。
- **こわくないか(最重要)**: 「こわいとき」のカードに、おばけ・暗い場面・人の顔・目・口・爆発・炎・稲妻が描かれていないか。とげとげの中に「!」などの文字・記号が無いか(小さな「!」は PIL でテラコッタに塗りつぶして消す)。
- **右の腕(最重要)**: 腕がパネルの左右のふちで切れていて、手・指・ひじ・顔・人物が描かれていないか。毛が**ぶつぶつのてっぺんから1本ずつまっすぐ上へ**立っているか。
  毛と毛のあいだのぶつぶつ・毛の無いぶつぶつ・赤み・発疹のような表現・ふるえの線が無いか。肌がクリーム(ピンク・ベージュになっていないか)。
- **スイッチ(最重要)**: スイッチが1つで、つまみが上に倒れているか。電球・電線・コード・電池・火花・「ON」「OFF」などの英字・スイッチの顔が無いか。
- 描き足し: 皮ふの断面・筋肉・神経の線・毛の根もと・幹細胞・心臓・ネコ・スズメ・小枝・マウス・人物が描かれていないか(この図は外から見た腕だけで、皮ふの中は描かない)。
- 文字(寒さも、こわさも、同じスイッチ/寒いとき/こわいとき/交感神経/(がんばるスイッチ)/立毛筋へ/合図が届く/鳥肌が立つ)が崩れていないか
  (「寒」が「塞」「実」に、「感」が「惑」「憾」に、「経」が「径」「軽」に、「筋」が「節」「箭」に、「届」が「屈」「居」に、「図」が「回」「区」に、「肌」が「肋」「飢」に化けていないか、
  「スイッチ」の小さい「ッ」、「ば」「が」の濁点、全角かっこ「(」「)」の欠落、「同じ」の「じ」の濁点に注意)、端で切れていないか。数字・英字・色コード・「感動」「心臓」の文字が紛れ込んでいないか。
- 配色: スイッチの板と出口の矢印がディープティール、腕のパネルと「寒いとき」のカードが淡ティール(空色・青になっていないか)、とげとげがテラコッタ(赤・黄色になっていないか)、
  雪がクリーム(白・水色になっていないか)、腕がクリーム、入口の矢印・文字がダークブラウンか。
- **入口の数・スイッチの数・矢印の向き・腕の形のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (カード=角丸の四角、雪=線の組み合わせ、とげとげ=星形の多角形、矢印=線と三角形、スイッチ=角丸の四角の重ね、パネル=角丸の四角、腕=横長の長方形、ぶつぶつ=半円、毛=短い縦線で、座標計算で正確に描ける)。
  1200×900 のときの目安(仮組みで、文字・図形が重ならず、四辺の余白が45px以上、「立毛筋へ/合図が届く」とスイッチの板・パネルのすき間がそれぞれ20pxあることを確認済み。仮組みは scratchpad のみ):
  題=中心 (600, 80)・文字の大きさ56。カード=上 x=50〜330 / y=190〜450(淡ティール)、下 x=50〜330 / y=520〜780(クリーム)、カードの文字=大きさ44・カードの上の端から52下が中心。
  雪=上のカードの (120, 330)・(190, 385)・(260, 330)、半径30。とげとげ=下のカードの (190, 665)、とがった先の半径70・へこみの半径42・先は10。
  入口の矢印=(340, 320) → (452, 430) と (340, 650) → (452, 520)、太さ8。スイッチの板=x=460〜640 / y=320〜620、溝=x=510〜590 / y=375〜565、つまみ=x=520〜580 / y=385〜470。
  「交感神経」=中心 (550, 255)・大きさ48、「(がんばるスイッチ)」=中心 (550, 665)・大きさ30。出口の矢印=(655, 470) → (805, 470)、太さ14。「立毛筋へ」=中心 (730, 392)、「合図が届く」=中心 (730, 430)、大きさ28。
  パネル=x=820〜1155 / y=310〜700、「鳥肌が立つ」=中心 (990, 255)・大きさ44、腕=y=520〜610。ぶつぶつと毛は、カバー・イラスト2の見え方に合わせて、半円の幅40・高さ20前後、毛の長さ50前後を目安に、6〜7個を等間隔に置く。
  文字は IPAゴシックで描く(IPAGothic に「寒」「同」「交」「感」「神」「経」「筋」「合」「図」「届」「鳥」「肌」「立」のグリフがあることは確認済み)。
  文字だけの崩れは、その部分を周りの色(カードの中は淡ティールかクリーム、それ以外はクリーム)で塗りつぶして IPAゴシックで書き直す。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラスト1・2・3は **1200×900px**(4:3)に合わせる。生成画像のサイズを先に確かめる:
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/torihada.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/torihada-01.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/torihada-02.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/torihada-03.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になる。2026-12-23 にも同じエラーを確認済み。`/usr/bin/python3` で実行する)
- [ ] **拡大か縮小かを取り違えない**: 生成画像が目標より**小さければ拡大**、**大きければ縮小**する。過去の Gemini の解説イラストは **1152×864** で出力されており、
  これを1200×900にするのは**拡大**(倍率およそ1.04)。カバーは過去に1280×670ちょうどで出力された例がある(その場合はサイズ変更なし)。
  下のコマンドは、比がずれていれば中央を基準に上下か左右を少しだけ切り落として比を合わせ、拡大・縮小のどちらをしたかを表示する
  (霜柱の記事で、1152×864 → 1200×900 で「拡大」、1344×768 → 切り落として1344×704 → 1280×670 で「縮小」、1280×670 → 「サイズ変更なし」と出ることを、合成した画像で確認済みのもの)。
  引き伸ばす(縦横を別々の倍率にする)と、毛の角度・筋肉の長さの比・スズメの丸がゆがむので使わない。
  **切り落としが大きくなる場合(切り落とす幅か高さが元の1割を超える場合。正方形で出力された等)はリサイズせずに再生成する**(タイトル・ラベル・コマが切れるため)。
  コマンドの引数は「元の画像・保存先・幅・高さ」。上書きする前に元の画像を残しておく。
  コマンドは下のブロック(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。字下げがあると Python がエラーになる)。イラストは引数を `illustrations/torihada-01.png illustrations/torihada-01.png 1200 900` 等に変える。

```bash
/usr/bin/python3 - covers/torihada.png covers/torihada.png 1280 670 <<'EOF'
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
- [ ] **色チェック(4枚とも)**: パレット外の緑・青(水色・空色)・白・赤・ピンク・黄色の画素の割合を測る。どれかが **1% を超えたら**、その色の部分を目視で確認し、パレットの色に置き換えるか再生成する
  (この記事では、腕・皮ふがピンク・ベージュの肌色に、ネコが黄色っぽい茶色に、スズメが灰色・黒・白に描かれやすい。黄色の例外色はこの記事には無いので、黄色も検出対象。
  このコマンドは霜柱・冬の野菜の記事で使ったものと同じで、パレットの6色はどの判定にもかからないことを確認済み。ベージュ・灰色はこの判定にかからないので、目視でも確かめる)
  ```bash
  for f in covers/torihada.png illustrations/torihada-01.png illustrations/torihada-02.png illustrations/torihada-03.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] **イラスト1の立毛筋の測定(最重要)**: 画像の左半分・右半分それぞれで、テラコッタ(立毛筋)の画素を集め、いちばん長い向きの長さ・太さ(面積÷長さ)・水平からの傾きを出す。
  合格の目安: 「長さの比(右÷左)」が **0.85以下**(縮んで短い)、「太さの比(右÷左)」が **1.4以上**(縮んで太い)。右の傾きが左より大きい(右の筋肉のほうが急な角度)ことも目安にする。
  上記の PIL 作図の目安の座標で作った図で動作確認済み: 正しい図は `長さの比 0.70 / 太さの比 2.40`、1152×864 の JPEG(画質70)を経て1200×900に拡大した図でも `0.76 / 2.34` で「合格の目安」。
  右の筋肉を長く細くした誤った図は `1.18 / 0.86`(拡大後 `1.22 / 0.78`)で「要確認」と出て、見分けられることも確認済み。
  テラコッタが立毛筋以外(文字・ふち・根もと)にも塗られていると数値が狂う。その場合や「立毛筋が見つからない」と出た場合は、目視で長さと太さをくらべる。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)

```bash
/usr/bin/python3 - illustrations/torihada-01.png <<'EOF'
import sys,math
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size
P={'クリーム':(0xfb,0xf3,0xe4),'ティール':(0x3a,0x69,0x60),'線':(0x48,0x36,0x28),'淡ティール':(0x92,0xb5,0xab),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c)}
def nm(c):return min(P,key=lambda k:sum((a-b)**2 for a,b in zip(c,P[k])))
px=im.load();res=[]
for name,(xa,xb) in (('左のコマ(ふつうのとき)',(0,W//2)),('右のコマ(鳥肌のとき)',(W//2,W))):
    pts=[(x,y) for y in range(H) for x in range(xa,xb) if nm(px[x,y])=='テラコッタ' and sum((a-b)**2 for a,b in zip(px[x,y],P['テラコッタ']))<1600]
    n=len(pts)
    if n<50:print(name,': テラコッタの画素がほとんどない(%d)。立毛筋が見つからない'%n);continue
    mx=sum(p[0] for p in pts)/n;my=sum(p[1] for p in pts)/n
    sxx=sum((p[0]-mx)**2 for p in pts)/n;syy=sum((p[1]-my)**2 for p in pts)/n;sxy=sum((p[0]-mx)*(p[1]-my) for p in pts)/n
    th=0.5*math.atan2(2*sxy,sxx-syy);ux,uy=math.cos(th),math.sin(th)
    pr=sorted((p[0]-mx)*ux+(p[1]-my)*uy for p in pts)
    L=pr[int(n*0.99)]-pr[int(n*0.01)];T=n/L
    ang=abs(math.degrees(math.atan2(-uy,ux)));ang=180-ang if ang>90 else ang
    res.append((L,T,ang))
    print('%s: 立毛筋の長さ %dpx / 太さ(面積÷長さ) %.1fpx / 水平からの傾き %d度 / 中心 (%d,%d)'%(name,L,T,ang,mx,my))
if len(res)==2:
    (L1,T1,A1),(L2,T2,A2)=res
    print('長さの比(右÷左) %.2f / 太さの比(右÷左) %.2f / 傾きの差(右−左) %+d度'%(L2/L1,T2/T1,A2-A1))
    print('判定:', '合格の目安' if L2/L1<=0.85 and T2/T1>=1.4 else '要確認(縮んで太く短くなっていない)')
EOF
```
- [ ] 日本語テキスト(タイトル・ラベル・説明とも)が崩れていないか拡大して確認(「鳥肌」の「肌」、「残」「組」「寒」「筋」「縮」「盛」「羽」「腕」「層」「逆」「感」「経」「届」「図」の字形、濁点、小さい「っ」「ッ」、
  かぎかっこ・全角かっこ・中黒の欠落)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「寒いと、なぜ鳥肌が立つの? 毛がふさふさだったころの「名残」とされるけれど、マウスでは毛を生やす仕組みにもつながっていた」・60字〈空白除き59字〉。かぎかっこ1組。数字なし)
- [ ] カバーのタイトルが指定の6行で、上端・左端・右のパネルに接していないか、文字が小さくなりすぎていないか(1文字の高さ50px前後以上が目安)、腕・毛・雪がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「goose」「hair」「muscle」「cat」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **イラスト1: 立毛筋の下の端が皮ふの中の根もとの右側、上の端が皮ふの浅いところ(毛の出る点より右)か。毛が左でななめ・右でまっすぐか。毛と根もとが折れずに1本の線か(最重要)**
- [ ] **イラスト1: 右の筋肉が左より短く太いか(上の測定コマンドで確認)。盛り上がりが右のコマの毛のまわりだけで、毛がそのてっぺんから立っているか。左の皮ふが平らか(最重要)**
- [ ] **イラスト1: 合図の矢印が右のコマだけで、交感神経から筋肉へ向いているか。汗腺・皮脂腺・血管・脂肪・層・細胞・幹細胞が描き足されていないか(最重要)**
- [ ] **イラスト2: スズメに断面・筋肉・ぶつぶつが無く、ラベルが「羽毛」か。コマのあいだに矢印・「=」が無いか。「鳥肌」「同じ」の文字が無いか(最重要)**
- [ ] **イラスト2: ネコが怖くないか(牙・爪・怒り顔・威嚇なし)。空気の丸がスズメの羽毛の中だけか。説明の文が正しいコマの下にあるか(最重要)**
- [ ] **イラスト3: 入口のカードが「寒いとき」「こわいとき」の2枚だけで、感動・音符・ハート・3枚目のカード・点線の矢印・「?」が無いか(最重要)**
- [ ] **イラスト3: 2本の矢印が2枚のカードから同じ1つのスイッチへ集まり、スイッチから腕のパネルへ1本のディープティールの矢印が出ているか(向きが逆・道すじが2本に分かれる、は不採用)。
  スイッチの上に「交感神経」、下に「(がんばるスイッチ)」があるか(最重要)**
- [ ] **イラスト3: 「こわいとき」のカードがとげとげの形だけで、おばけ・人の顔・暗い場面・爆発・炎が無いか。電球・電線・「ON」「OFF」が無いか(最重要)**
- [ ] **全画像共通: 人の体は腕の一部だけで、手・指・ひじ・顔・人物が無いか。毛がぶつぶつのてっぺんから1本ずつ立っているか(最重要)**
- [ ] 全画像共通: ふるえの線・赤い皮ふ・発疹・傷・針・血・おばけなど、怖い・痛そうな表現が無いか
- [ ] 崩れが再生成でも直らない場合は、PIL で作図し直す(イラスト1は図全体、イラスト2は右のコマの腕・余計な記号の消去・文字、イラスト3は図全体〈目安の座標はイラスト3の確認ポイント〉、カバーはパネルの中かタイトルの焼き込みか色の置き換え。ネコ・スズメは再生成を優先)
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内か。
  皮ふがピンク・ベージュの肌色、筋肉が赤、空気・パネルが空色・青、雪が白、スズメが灰色・黒、イラスト3のとげとげが赤・黄色、黄色が使われていないか(この記事では黄色の例外色を使わない)
- [ ] 本文にない具体的な数値・固有名詞・専門語(2020年・2022年・617人・ハーバード大学・国立台湾大学・スミソニアン協会・早稲田大学・イギリス・毛包・幹細胞・アドレナリン・骨格筋・運動神経・ふるえ・
  からあげ・ガチョウ・goose・テント・ロープ・ダウンジャケット・感動・心臓・ON・OFF等)が画像内に紛れ込んでいないか確認(カバーのタイトル内の「マウス」「名残」は除く。
  「鳥肌」「同じ」はイラスト2では禁止だが、イラスト3の題・見出しでは使う)
- [ ] マウス・実験室・顕微鏡・テント・ダウンジャケット・からあげ・ガチョウ・おばけ・音符・電球・電線・心臓など、指定していないものが描かれていないか確認(スイッチはイラスト3のまん中の1つだけ)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/torihada.png` /
`illustrations/torihada-01.png`(皮ふの断面を左右に並べた比較。左=ふつうのとき、右=鳥肌のとき〈交感神経の合図で立毛筋が縮み、毛が立ち、根もとのまわりの皮ふが盛り上がる〉)/
`illustrations/torihada-02.png`(毛を逆立てたネコ・ふくらんだスズメ・鳥肌が立った人の腕の比較)/
`illustrations/torihada-03.png`(「寒いとき」「こわいとき」→ 交感神経のスイッチ → 鳥肌が立った腕の流れ図)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です)。行番号はイラスト3の📎を足した後のもの。本文での順番は `-01` → `-03` → `-02`:
- `illustrations/torihada-01.png` … `articles/torihada.md` 56行目の📎(「毛の根もとに、小さな筋肉がある」節の末尾、「このとき、毛の根もとのまわりの皮ふが、ぽこっと盛り上がります。これが、鳥肌のぶつぶつの正体です。」の直後)
- `illustrations/torihada-03.png` … `articles/torihada.md` 72行目の📎(「合図を出すのは「交感神経」」節の末尾、「立毛筋は、ふつうは自分の意思では動かせません。「鳥肌を立てよう」と思わなくても、勝手に立ってしまうのは、そのためです。」の直後)
- `illustrations/torihada-02.png` … `articles/torihada.md` 90行目の📎(追加前は88行目。「毛が立つと、空気の毛布ができる」節の末尾、「毛が逆立つと、体が大きく見えます。相手をおどかして、身を守るのに役立つと考えられています。」の直後)
