# Gemini用 画像生成プロンプト集

**注記**: この文書中の「本文◯行目」「◯行目の📎」は、作成時点(整形前、2026-12-23)の `articles/densen-no-tori.md` の行番号。整形後は `articles/densen-no-tori.paste-guide.md`(`note-formatter` が作成予定)を正とする。
2026-12-23 にイラスト3(`-03`)の📎(64行目)を本文に1行足したため、それより後ろの行番号はこの文書全体で2行ずつ繰り下げて書き直してある(書き直しはコードで行い、繰り下げ後の行の中身を本文と突き合わせて確認済み)。
**本文での登場順はファイル名の番号順と異なる**: イラスト1〈`-01`、44行目〉→ イラスト3〈`-03`、64行目〉→ イラスト2〈`-02`、98行目〉。
イラスト3は記事内イラストを3枚にするため(2026-12-23 オーナー指示: 霜柱より後の記事は記事内イラスト3枚を基本)に後から足したもので、既存の2枚のファイル名を変えないよう番号は `-03` にした。貼り付け時は番号順ではなく📎の位置で並べること。

**案件**: note ブランド「せんせいのふしぎノート」記事「電線にとまった鳥は、なぜ感電しないの?」(`articles/densen-no-tori.md`)用イラスト一式
**確定タイトル**: 「電線にとまった鳥は、なぜ感電しないの? カギは足ではなく「電気の高さ」、人がさわると危ないわけ」(47字、空白を除くと46字。コードで計数し、本文2行目と一致することも確認。「?」と直後のスペースは半角)
**用途**: Gemini(画像生成)にそのまま貼り付けて使うプロンプト。画像生成そのものはこの文書の作成者ではなく、
オーナーが Gemini に貼り付けて行う。
**方針**: 過去記事(ハチの巣・温泉・ポインセチア・冬の野菜・霜柱 等)と同様、**文字入り版のみ**を用意する。

**このプロンプト集で入れている対策(前回までの失敗パターン)**:
- 共通スタイル指定は、各プロンプトのコードブロック内に**全文埋め込み済み**。コードブロックをそのまま1回コピーすれば足りる(プレースホルダーは使っていない)。
- プロンプト本文には英大文字の見出し・番号付きの見出しを書いていない(以前、見出し語「STAGE 1/2/3」が画像に描き込まれたため)。
  左右・上下・コマの指定も見出し語ではなく、ふつうの英文の中で書いている。色コードも小文字で書き、「色コードは画像に書かない」と明記している。
- 各プロンプトの最後に「画像に描いてよい文字は次の日本語だけ」と列挙し、それ以外の文字・英語・数字・色コードを禁止している。
- プロンプト本文の数字が画像に紛れ込まないよう、**ラベル以外の数(比率・大きさ・余白・本数・羽数・コマの数など)はすべて英単語で書き**、
  アラビア数字は**イラスト2の見出し「1本の電線に両足」の「1」**(本文52行目・📎マーカーの「1本の電線」)、**イラスト3の題「1本の電線の上は、ほとんど平ら」の「1」**(本文46行目の見出しと同じ文言)と色コードの中にしか出てこないようにしている(コードで確認済み)。
  **カバーとイラスト1には数字を1つも描かない。**イラスト3も題の「1」以外の数字は描かない(「2本の足」は「足と足」と書く)。ラテン文字は1つも許可していない(「V」「USGS」も不可)。
- **この記事は「鳥が感電しないのは足のせいではなく、1本の電線の上では電気の高さ(電位)がほぼ同じで、体に流れる電気がほんのわずかだから」
  「電気の高さがちがう2か所(別の電線・電柱)に同時にふれると、体が通り道になる」が主役で、科学的な正確さが最重要。**
  生成AIが崩しやすい次の点を具体的に書き、確認ポイントの**最重要**にしている。崩れていて再生成でも直らない場合は
  **PIL で直す・作図し直す**方針を各確認ポイントに明記している(電線・電柱・がいし・矢印・すべり台・床・水たまりは線・長方形・多角形・楕円の組み合わせなので、座標計算と IPAゴシックで正確に描けるため)。
  1. **電線が1本なのに2本に見える絵にしない(カバー・イラスト2の左のコマ)。**生成AIは電線を「平行な2本」「影の線つき」「ケーブルの束」で描きがち。
     共通スタイルで「電線は1本の太い線。2重・平行な2本・下に影の線・束にしない」と固定し、イラスト2の左のコマの「電気が電線の中を進む」矢印は、**線の横に別の矢印の列を並べず、線の上に小さな矢じりを置く**形にした
     (線の下に矢印を並べると、それが2本目の電線に見えるため)。下記チェックリストの測定コマンドで、各コマの横に長い線の本数をピクセルで数える。
  2. **足が2本の線にまたがる絵にしない(カバー・イラスト2)。**本文52行目「鳥は、その1本の電線に、2本の足でとまっています」のとおり、両足は**同じ1本の線**の上。
     イラスト2のまん中・右のコマの大きな鳥も、**足は1本の線の上だけ**で、もう1か所にふれるのは**翼の先だけ**(本文20行目「広げた翼の先で電柱にふれた」、92行目「翼の先がふれたとき」)。
  3. **がいしの位置(カバー・イラスト2の右のコマ)。**がいしは**電柱のてっぺんと電線のあいだ**に1つ(本文106行目「電柱と電線のあいだには、「がいし」という電気を通しにくい部品がはさまっています」)。
     **電線が電柱に直接ふれない**、がいしが電線の上や電柱の横にずれない、を明記した。生成AIが描き足しがちな腕金(横木)・変圧器・街灯・ケーブル類は描かせない(位置関係が崩れやすいため。下記「📎マーカーから変えた点」)。
  4. **電柱と翼の接触をあいまいにしない(イラスト2の右のコマ)。**翼の先が**電柱そのもの(がいしの少し下)にすき間なくふれる**。がいしにふれる・電柱の手前で止まる・電柱の後ろに隠れる、は不採用。
     矢印は**線(足の下)→足→体→翼の先→電柱の中を少し下へ**の1本の道筋で、**がいしの中を通る矢印は描かない**(がいしは「通せんぼ係」。本文108行目)。
  5. **水のたとえで水が高い所へ流れる絵にしない(イラスト1)。**水・矢印は**すべり台の上(高い)から下(低い)へだけ**。上向き・左向きの矢印、上る水、宙に飛ぶしぶきは描かない。
     右の「平らな床」のコマには矢印を1本も描かない(本文32行目「どちらかへ流れつづけることはありません」)。
  6. **電位・電圧・電流の対応を取り違えない(イラスト1)。**下の帯の「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」(本文36〜40行目・📎マーカー)が入れ替わっていないかを最重要にしている。
  7. **「安全」側を「電気が1つも流れない」絵にしない(イラスト2の左のコマ)。**本文70〜84行目「じつは、ほんのわずかは流れます」「「鳥には電気が1つも流れない」と言うと、少し言いすぎです」のとおり、
     鳥の体の中に**とても細く小さい矢印**を1本描き、「ほんのわずか」と添える。一方で、電線の上の矢じり(電気の大部分)よりはっきり細く小さくする(本文82行目「電気の大部分は、鳥の体には入らずに、通りやすい電線の中をそのまま進んでいきます」)。
  8. **「危ない」側を怖い絵にしない(イラスト2)。**鳥は落ち着いた顔で翼を広げているだけ。苦しむ表情・×の目・涙・汗・焦げ・煙・火花・稲妻マーク・羽が散る・落ちる鳥は描かない。危なさは**矢印の道筋と下の文**だけで示す。
  9. **人がまねをしたくなる絵にしない(全画像)。**本文116〜142行目で、人は1本の電線でもぜったいにさわってはいけない、たこ・釣りざお・切れた電線に注意、と書いている。
     人・子ども・手・はしご・たこ(糸を含む)・釣りざお・風船・ドローン・木を、電線の近くはもちろん画像のどこにも描かない。「安全」「大丈夫」の文字も入れない(左のコマを「人もさわってよい」と読ませないため)。
  10. **数字・単位を描かせない。**生成AIは「電線」「感電」の絵に「6600V」「高圧」「危険」の看板・稲妻マークを描き足しがちなので、看板・メーター・数字・単位を禁止している。
     本文124行目の「6,600ボルト」は📎マーカーの範囲外なので描かない。
  11. **山の上の池から水が流れ出る絵にしない(イラスト3の左のコマ)。**本文62行目「池の中は平らなので、水はどちらにも流れていきませんよね」のとおり、池の水面は**完全に水平**で、
     池は山のてっぺんの浅いくぼみに収まり、水面はくぼみのふちより低い。生成AIは「山の上の池」に滝・川・小川・あふれる水を描き足しがちなので、それらと矢印を禁止している。
     山の斜面に水を1滴も描かない。
  12. **「電気の高さ」を、電線の地面からの高さ(物の高さ)と取り違えさせない(イラスト3の右のコマ)。**本文の「電気の高さ」は電位のたとえで、電線がどれだけ空の高いところにあるかではない。
     右のコマに山・地面・電柱を描くと「電線が高いところにあるから」と読めてしまうので、右のコマは**クリームの空に電線1本と小鳥1羽だけ**にした。
  13. **イラスト3の右のコマで「鳥の体に電気が1つも流れない」と言い切らない。**本文54行目「電気がほとんど流れません」・70行目「じつは、ほんのわずかは流れます」・84行目「少し言いすぎ」のとおり。
     右のコマには矢印を描かず(流れる量の話はイラスト2の左のコマの役目)、文字も「流れない」を使わず、本文52行目の「足と足のあいだの電気の高さの差は、とても小さい」にした。
     左のコマの「水はどちらにも流れない」は池(水)の話で、本文62行目のとおり。
- **📎マーカーから変えた点(理由つき。`writer`/`note-qa` の確認対象)**:
  - **イラスト2は3コマにした。**マーカーは「2つの場面のくらべ。左は1本の電線に両足でとまる小鳥。右は大きな鳥が翼を広げ、翼の先が別の電線や電柱にふれている様子」。
    右の場面を1羽で描くと、翼の先が「別の電線」と「電柱」の両方にふれる(出口が2つある)絵になり、電気の通り道が分かりにくくなるため、
    **左=1本の電線に両足/まん中=翼の先が別の電線に/右=翼の先が電柱に**の3コマに分けた。まん中と右の下に、まとめの文「体が電気の通り道になり、危ない」を1つだけ置き、「危ない2つの場面」をひとまとまりに見せる。
  - **イラスト2の電柱は腕金(横木)なしで、電柱のてっぺんにがいしを1つのせ、その上に電線をのせる**形に単純化した。本文106行目「電柱と電線のあいだには、「がいし」…がはさまっています」を、そのまま位置関係として見せるため。
    実際の電柱には腕金や複数のがいしがあるが、描き込むと電線と電柱の接し方が崩れやすく、本文もそこまでは説明していない。
  - **イラスト2の矢印の向き**: 電線の電気の向きは本文で扱っていないので、矢印は「どこを通るか(通り道)」を示すための描き方とした。
    左のコマは右向きにそろえ、まん中のコマは**下の線→足→体→翼の先→上の線**、右のコマは**線→足→体→翼の先→電柱**(依頼の「足→体→翼の先→電柱」、本文20行目「電気は、鳥の体を通って流れてしまいます」、94行目)。
    右のコマの矢印は電柱の中を少し下りたところで止め、地面までは引かない(本文94行目は「電柱は地面に深くうめられていて、電線とは電気の高さがちがう」で、電気が地面のどこまで流れるかは書いていないため)。地面と、電柱が地面にうまっている様子は描く。
  - **イラスト2の文字**: 題は「感電しないとき、危ないとき」。左のコマの下は「体に流れる電気は/害がないほど少ない」(本文80行目「その量はとても少なく、鳥は何も感じないほど」、84行目「害がないほど少ない」)、
    左のコマの中に「ほんのわずか」(細い矢印)と「電気の大部分は/電線の中を進む」(本文82行目)。がいしのラベルは「がいし」だけにした(「電気を通しにくい」まで入れると電柱の左の余白に収まらないため。説明は本文106行目にある)。
    鳥の種類の名前(ワシ・タカ・オジロワシ・スズメ・カラス)は書かない(本文102・104行目の大きな鳥の話は📎より後で、特定の種に見せる必要がないため)。
  - **イラスト1の文字**: 題は「高さの差があると、流れる」(本文26行目の見出し「電気は「高さの差」があると流れる」)。マーカーの〈電圧がある=電流が流れる〉〈電圧がない=電流が流れない〉は、
    各コマの下に「高さの差がある/電圧がある=電流が流れる」「高さの差がない/電圧がない=電流が流れない」の2行で書く(水の話と電気の話の両方が見えるように)。
    下の帯には、たとえであることが分かるよう「電気でいうと」を先頭に足した(本文221行目「電気と水は同じものではないので、たとえは仕組みをイメージするための目安です」)。
  - **イラスト1に「高さの差」の細い両矢印と点線を足し、「高い」「低い」「水が流れる」「水はとどまる」のラベルを足した**(本文30行目「水は、高いところから低いところへ流れます」、32行目、40行目「電圧は、すべり台のてっぺんと下の高さの差のようなもの」)。
    両矢印はダークブラウンの細い線で、流れの矢印(ディープティール)とは色で区別する。
  - **イラスト1のすべり台は、はしご・階段・手すりなしの、くさび形の1つのかたまり**にした(全画像共通の「はしごを描かない」と食い違わないように。上に乗る人も描かない)。右のコマの「こぼした」水は、コップ・バケツを描かず水たまりだけで示す。
  - 本文74行目の「水の通り道のせまさ(抵抗)」、96行目の「高い池と低い谷をつなぐ水路」のたとえは描かない(マーカーの範囲外)。
    本文60〜62行目の「山の上の平らな池」は、イラスト1・2では描かず、後から足したイラスト3(64行目の📎)で描く。
  - **イラスト3の選定理由**: 既存のイラスト1(すべり台と平らな床=高さの差があるか無いか)・イラスト2(感電しないとき・危ないとき)と重ならず、読者がつまずきやすい
    「電線の電気の高さはとても高いのに、なぜ平気なの?」に答える図にした(本文60行目「電線の電気の高さが、どんなに高くても同じです」)。イラスト1の平らな床は「低いところ」にあるので、
    「高いところにあっても、平らなら流れない」はイラスト1だけでは見えない。ほかの候補は次の理由で採らなかった: がいしの役目の図はイラスト2の右のコマと重なる。
    カラスの巣と停電の図は、仕組みの理解を助ける度合いが小さく、巣・針金ハンガーを描くと全画像共通の禁止事項(巣・針金ハンガーを描かない)と食い違う。安全の節は、人を描かずに伝える形を作ると、人がいない電線の絵になって「安全の話」と読み取りにくい。
  - **イラスト3の文字**: 題は本文46行目の見出し「1本の電線の上は、ほとんど平ら」と同じ文言。左右のコマの見出しは「山の上の平らな池」(本文60行目)・「電線にとまった鳥」(本文48行目)。
    左のコマの中に「池の中は平ら」、下に「とても高いところにあっても」/「水はどちらにも流れない」(本文62行目)。
    右のコマの中に「電線」と「足と足のあいだの」/「電気の高さの差は、とても小さい」(本文52行目)、下に「電気の高さがどんなに高くても」/「電線の上は、どこもほぼ同じ」(本文50行目「1本の電線の上では、どこでも電気の高さがほぼ同じ」、60行目)。
    「電線の上は、どこもほぼ同じ」の「1本の」は、題で「1本の電線の上は」と言っているので、数字を増やさないために省いた。
  - **イラスト3には矢印を1本も描かない**(左は流れないので矢印が無いのが正しい。右は流れる量の話をしないため。上の対策13)。左右のコマのあいだに、たとえの対応を示す矢印も置かない(流れの矢印と見まちがえるため)。
- **電線・電柱・がいし・鳥・水・電気の流れの色の扱い(決定事項)**: ブランドの4色パレットだけで描く(例外色のマスタードイエローはポインセチアの記事だけなので使わない)。電気によく使われる黄色・金色の稲妻は使わない。
  - **電気の流れ・水の流れ = ディープティール `#3a6960` の矢印+細いクリームのふち**(イラスト1とイラスト2で同じ色にし、「この色の矢印=流れ」と対応させる。下の帯の「電流=電気の流れ」と結びつく)。
    電線の上では小さな矢じり、鳥の体の上ではクリームのふちで見分けられるようにした(ディープティールと鳥の陰影色は明るさの差が小さい〈コントラスト比 1.55〉ため)。
  - **電線 = ダークブラウンの太い1本の線**。
  - **電柱 = 淡ティール `#92b5ab`+ダークブラウンの線**(コンクリートの灰色の代わり。灰色は使わない)。
  - **がいし = クリームの、丸い円盤を3段に重ねた小さな形+ダークブラウンの線**(白い焼き物の代わり。白は使わない)。
  - **小鳥(カバー・イラスト2の左・イラスト3の右)= テラコッタオレンジ `#e08454` の体+クリームのおなか+陰影色のくちばし**。
  - **大きな鳥(イラスト2のまん中・右)= 陰影色 `#bf673c` の体と翼+クリームの頭+ダークブラウンのくちばし**。
  - **水(イラスト1・イラスト3の池)= 淡ティール+ダークブラウンの線**。**すべり台・山(イラスト3)= テラコッタオレンジ**。**床・地面 = 陰影色**(上の縁はダークブラウンの線)。
    イラスト3の山は、地面(陰影色)にとけこまないようテラコッタにした。木・草・雪は描かない(緑・白を持ちこまないため)。
  - **空・空気・コマの中・カバーのパネルの中 = クリーム**(パネルを淡ティールにすると、淡ティールの電柱が背景にとけこむため)。
  - **「高さの差」の両矢印・点線・引き出し線・枠・文字 = ダークブラウン**。
- 矢印・引き出し線は「どこから出て、どこで終わるか」を具体的に書いている。
- カバーのタイトルは5行の改行位置を具体的に指定し、上端の余白と、右側のパネル(電線にとまる小鳥)との非重複を明記している。6行の代案も用意した。

**安全・内容面の制約(全画像共通)**:
- **人物は描かない**(子ども・大人・手・顔も含む)。**はしご・たこ・たこの糸・釣りざお・風船・ドローン・木・建物・車**も描かない(人が電線に近づく・まねをしたくなる場面を連想させないため。本文116〜142行目)。
- **怖い表現にしない。**鳥は落ち着いた様子で、苦しむ・焦げる・火花・煙・稲妻マーク・×の目・涙・汗・羽が散る・落ちる・倒れる、は描かない。注意の看板・どくろ・「危険」の文字も描かない。
  本文の感電事故・停電・切れて垂れ下がった電線・カラスの巣・針金ハンガーは描かない。
- **本文にない数値・固有名詞を描き込まない。**描いてよい数字は、イラスト2の見出し「1本の電線に両足」の「1」と、イラスト3の題「1本の電線の上は、ほとんど平ら」の「1」だけ。
  「6,600ボルト」「6600V」「100V」「200V」「V」「ボルト」「2020年」「3月」、メーター・目盛り、
  機関名・地名・人名(ハーバード大学・イリノイ大学・ワシントン州立大学・パナソニック・USGS・アメリカ地質調査所・魚類野生生物局・環境省・北海道・東京電力・九州電力・群馬県・京都駅・イギリス)、
  鳥の種類(オジロワシ・ワシ・タカ・スズメ・カラス)、「抵抗」「送電線」「配電線」「感電事故」「停電」「危険」「安全」「大丈夫」「通せんぼ」は**画像には入れない**。
- **配色はブランドの4色パレット(CLAUDE.md「配色」)を守る**: 背景・空・パネルの中=クリーム、電線=ダークブラウン、電柱=淡ティール、がいし=クリーム、流れの矢印=ディープティール+クリームのふち、
  水=淡ティール、すべり台・山=テラコッタ、床・地面=陰影色、小鳥=テラコッタ+クリームのおなか、大きな鳥=陰影色+クリームの頭、線・文字=ダークブラウン。
  **黄色(マスタードイエロー `#E0B84C`)はポインセチアの記事だけの例外なので、この記事では使わない。**
  黄色・金色・白・水色・空色・青・灰色・黒・緑・赤・ピンク・紫・グラデーション・光るぼかし・火花の光など新しい色は使わない。
- 腕金(横木)・変圧器・街灯・ケーブルの束・電線のたるみの飾り・巣・雲・太陽・月・雨・雪・温度計・メーター・定規・ロゴ・地図・旗など、指定していないものは描かない。
  電柱とがいしはカバーとイラスト2の右のコマだけ、すべり台はイラスト1だけ、水はイラスト1とイラスト3の左のコマ(池)だけ、山はイラスト3の左のコマだけ。

---

## 進捗状況

| 成果物 | 状態 |
|---|---|
| プロフィールアイコン | ✅ 既存の `profile/icon.png`(500×500)をそのまま流用。作り直さない |
| 記事カバー(`covers/densen-no-tori.png`、1280×670) | ✅ 生成済み(2026-12-23)。JPEG を PNG に変換(生成画像が1280×670)。PIL 編集(`scratchpad/densen/fix.py`): 電柱の先が「がいし」より上へ突き出て電線が電柱にふれて見えたため、突き出た部分を背景色で消し、電線が「がいし」の上にだけのる形にした。タイトルは5行版で確定タイトルと一字一句一致(「?」は全角に見える)。Opus QA 1回目の指摘で、電線の上の1pxの消し残しを消した |
| 解説イラスト1(`illustrations/densen-no-tori-01.png`、水のたとえ。左=すべり台を水が流れ下りる〈高さの差がある=電圧がある=電流が流れる〉、右=平らな床で水がとどまる〈高さの差がない〉。下に「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」) | ✅ 生成済み(2026-12-23)。画像編集なし。1152×864を1200×900に拡大。左=すべり台を水が流れる(高さの差)、右=平らな床の水たまり、下に「電気でいうと 電位=電気の高さ 電圧=高さの差 電流=電気の流れ」 |
| 解説イラスト2(`illustrations/densen-no-tori-02.png`、3コマのくらべ。左=1本の電線に両足でとまる小鳥〈体に流れる電気はほんのわずか〉、まん中=大きな鳥の翼の先が別の電線に、右=大きな鳥の翼の先が電柱に〈体が電気の通り道になり、危ない〉。右のコマに、電柱と電線のあいだのがいし) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL 編集(`scratchpad/densen/fix.py`): 右のコマは、翼の先が電柱にふれておらず、電線が「がいし」を通らず電柱を直接貫いていたため、描き直した(ワシは真ん中のコマのきれいな左半分を左右反転して作成。電柱→がいし→電線の順にし、翼の先が電柱にふれ、流れの矢印が電線→足→体→翼→電柱の中へ進む。文字は生成画像のものを流用)。ほぼ黒の文字はダークブラウンに寄せた(black 1.87% → 0%台)。その後 Opus QA 1回目の指摘で追加の PIL 編集(`scratchpad/densen/fix.py`・`post.py`): 右のコマの電線を枠まで延ばし、枠の出っぱりを消し、翼と電柱の境目を整えた(このとき 3コマの矢印の色もパレットのディープティールにそろえた) |
| 解説イラスト3(`illustrations/densen-no-tori-03.png`、山の上の平らな池のたとえ。左=高い山の上の平らな池〈とても高いところにあっても、水はどちらにも流れない〉、右=1本の電線にとまった小鳥〈電気の高さがどんなに高くても、電線の上はどこもほぼ同じ。足と足のあいだの差はとても小さい〉。矢印なし。2026-12-23 追加、本文では64行目でイラスト1と2のあいだ) | ✅ 生成済み(2026-12-23)。1152×864を1200×900に拡大。PIL で題のかぎかっこを消した。左=山の上の平らな池、右=電線にとまった鳥。矢印なし。Opus QA 1回目の指摘で、引き出し線を電線まで延ばした |

生成後、下記「生成後のチェックリスト」に沿ってサイズ・内容をコードと目視で検証し、Opus QA(`note-qa`)にかけること。

---

## 共通スタイル指定

以下の各プロンプトには**あらかじめ本文中に埋め込み済み**なので、コピペ時に別途貼り付ける必要はありません
(参考として内容だけここに残しています)。

```
Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, gold, white, light blue, sky blue, blue, gray, black, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. The sky and the air are always plain cream. A power line, only where this prompt asks for one, is always one thick, straight, dark brown line, drawn as one single line: never doubled, never as two parallel lines, never with a shadow line beside it and never as a bundle of cables. A utility pole, only where this prompt asks for one, is a straight vertical post of flat light teal (#92b5ab) with a dark brown outline, with no crossarms, no transformers, no lamps, no steps and no cables on it. An insulator, only where this prompt asks for one, is a small cream stack of three rounded discs with a dark brown outline that stands on the flat top of a pole and holds the power line on its top, so that the power line never touches the pole itself. Water, only where this prompt asks for it, is flat light teal with a dark brown outline. Ground and floors are flat shadow tone (#bf673c) with a dark brown top edge. Every flow, whether of water or of electricity, is shown only by deep teal (#3a6960) arrows with a thin cream border, and only where this prompt asks for them. Small birds, only where this prompt asks for them, are simple and round like sparrows, with a flat terracotta orange body, a cream belly, a small shadow-tone beak, small dark brown feet and small dark brown dot eyes. Large birds, only where this prompt asks for them, look like a hawk or an eagle, with flat shadow-tone wings and body, a cream head, a small dark brown beak, dark brown feet and small dark brown dot eyes. All birds look calm and natural, like real birds drawn simply: they do not smile, talk, wear clothes or make faces. Nothing in the picture shows pain or harm: no sparks, no lightning bolts, no zigzag electricity symbols, no flashes, no glowing lines, no fire, no smoke, no burn marks, no loose or falling feathers, no fallen, hurt or frightened birds, no X-shaped eyes, no tears, no sweat drops, no skulls, no warning signs and no danger marks. Do not draw any people, children, hands, human faces or human bodies anywhere in the image, and do not draw ladders, kites, kite strings, fishing rods, balloons, drones, trees, buildings, houses, cars, roads, street lights, transformers, bird nests, wire hangers, clouds, the Sun, the Moon, rain, snow, thermometers, meters, rulers, measuring scales, logos, maps, flags, or anything else that this prompt does not ask for. The mood is calm, gentle and quiet, suitable for children.
```

色の使い分け(カバーと解説イラスト3枚の計4枚で統一): 背景・空・コマの中・カバーのパネルの中=クリーム(パネルは太いダークブラウンの線で囲む)、電線=ダークブラウンの太い1本の線、
電柱=淡ティール+ダークブラウンの線、がいし=クリームの3段の円盤+ダークブラウンの線、流れ(水・電気)の矢印=ディープティール+細いクリームのふち、
水(すべり台の水・水たまり・山の上の池)=淡ティール+ダークブラウンの線、すべり台・山=テラコッタ、床・地面=陰影色(上の縁はダークブラウンの線)、小鳥=テラコッタ+クリームのおなか、大きな鳥=陰影色+クリームの頭、
「高さの差」の両矢印・点線・引き出し線・枠・下の帯の枠=ダークブラウン、文字=ダークブラウン。

---

## 1. 記事カバー(`covers/densen-no-tori.png`, 1280×670)

本文冒頭のフック(電柱と電柱のあいだの電線に、小鳥がならんでとまっている。電気が通っているのに、平気な顔で羽を休めている。本文4〜6行目)を絵にする。
タイトルは確定済みなので、そのまま画像内に焼き込む。タイトルが5行になるため、**左側にタイトル、右側にクリームのパネルと、電柱1本・がいし1つ・電線1本・その電線にとまる小鳥3羽**の左右レイアウトにする
(既存カバーと同じ)。

**タイトルの改行案**(コードで字数を計数):
- **基本案(5行)**: 「電線にとまった鳥は、」(10字)/「なぜ感電しないの?」(9字)/「カギは足ではなく」(8字)/「「電気の高さ」、」(8字)/「人がさわると危ないわけ」(11字)。いちばん長い行は5行目の11字(霜柱のカバーと同じ)。
  意味の切れ目(問い/答えのカギ/人の話)で行を分け、かぎかっこ「電気の高さ」を1行に収めた。
- **代案(6行)**: 5行目を「人がさわると」(6字)/「危ないわけ」(5字)に分ける。いちばん長い行は1行目の10字。5行で文字が小さくなりすぎる・パネルに接する場合に使う。
  3行目と4行目をつなげる案(「カギは足ではなく「電気の高さ」、」16字)は横に長すぎるので採らない。

**注意**:
- 電線は**1本だけ**。小鳥は3羽とも、**両足が同じ1本の電線の上**。電線は**がいしの上にだけ**のり、電柱に直接ふれない。
- 小鳥は落ち着いて羽を休めている。電柱・がいしにふれない。矢印・ラベル・水・大きな鳥はカバーには描かない(仕組みはイラスト1〜3で示す)。
- 人物・はしご・たこ・釣りざお・木・建物・稲妻マークは描かない。タイトル以外の文字・数字は入れない(カバーには数字が1つも無い)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a plain cream fill and a thick dark brown outline, like a window looking up at a power line on a calm day. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, at about four fifths of the panel's width from its left side, draw exactly one utility pole: a tall, straight, vertical, flat light teal (#92b5ab) post with a dark brown outline, about one twelfth of the panel's width wide, rising from the bottom of the panel, inside the panel's rounded outline, up to a flat top at about two fifths of the panel's height from the top of the panel. On the flat top of the pole stands exactly one insulator: a small cream stack of three rounded discs with a dark brown outline, about as wide as the pole. Exactly one power line rests on top of the insulator: one thick, straight, horizontal dark brown line that runs from the left side of the panel to the right side of the panel, staying inside the panel's outline, at the height of the top of the insulator. The power line touches only the insulator: between the top of the pole and the power line there is only the insulator, and the power line never touches the pole. There is only this one power line in the whole panel: no second line above or below it, no shadow line and no cables.

On the power line, to the left of the pole, draw exactly three small round birds sitting in a row, evenly spaced with clear gaps between them, each about one sixth of the panel's width wide. The bird nearest to the pole is at least one fifth of the panel's width away from it, so no bird touches the pole, the insulator or another bird. Each bird sits upright on top of the line with its wings folded against its body, and both of its small dark brown feet grip the same single power line, side by side under its body. Two birds have a flat terracotta orange (#e08454) body and the middle bird has a flat shadow-tone (#bf673c) body; all three have a cream belly, a small shadow-tone beak and small dark brown dot eyes. The birds face in slightly different directions and look calm and relaxed, resting their wings. Above and below the power line is plain cream sky. Do not draw anything else in the panel: no other power lines, no crossarms, no other poles, no arrows, no labels, no sparks, no lightning bolts, no clouds, no Sun, no trees, no buildings, no people, no ladders and no kites.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly five lines broken like this:
電線にとまった鳥は、
なぜ感電しないの?
カギは足ではなく
「電気の高さ」、
人がさわると危ないわけ
The full title is 「電線にとまった鳥は、なぜ感電しないの? カギは足ではなく「電気の高さ」、人がさわると危ないわけ」 and every character must match it exactly, with no characters added, removed or changed. The fourth line contains one pair of Japanese corner brackets 「」 around 電気の高さ, followed by a Japanese comma, and both brackets must be drawn. The kanji 電 has the rain radical on top and must not become 雷; the kanji 鳥 must not lose its strokes and become 烏 or 島; draw 線, 感 and 危 carefully and correctly. In the first line, the fifth character is a small っ. In the third line, the second character is ギ with the two voicing marks, not キ. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest line, the fifth line with eleven characters, fits within the left area without touching the panel; all five lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the pole, the insulator, the power line and the birds must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, gold, white, light blue, sky blue, blue, gray, black, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. The sky and the air are always plain cream. A power line, only where this prompt asks for one, is always one thick, straight, dark brown line, drawn as one single line: never doubled, never as two parallel lines, never with a shadow line beside it and never as a bundle of cables. A utility pole, only where this prompt asks for one, is a straight vertical post of flat light teal (#92b5ab) with a dark brown outline, with no crossarms, no transformers, no lamps, no steps and no cables on it. An insulator, only where this prompt asks for one, is a small cream stack of three rounded discs with a dark brown outline that stands on the flat top of a pole and holds the power line on its top, so that the power line never touches the pole itself. Water, only where this prompt asks for it, is flat light teal with a dark brown outline. Ground and floors are flat shadow tone (#bf673c) with a dark brown top edge. Every flow, whether of water or of electricity, is shown only by deep teal (#3a6960) arrows with a thin cream border, and only where this prompt asks for them. Small birds, only where this prompt asks for them, are simple and round like sparrows, with a flat terracotta orange body, a cream belly, a small shadow-tone beak, small dark brown feet and small dark brown dot eyes. Large birds, only where this prompt asks for them, look like a hawk or an eagle, with flat shadow-tone wings and body, a cream head, a small dark brown beak, dark brown feet and small dark brown dot eyes. All birds look calm and natural, like real birds drawn simply: they do not smile, talk, wear clothes or make faces. Nothing in the picture shows pain or harm: no sparks, no lightning bolts, no zigzag electricity symbols, no flashes, no glowing lines, no fire, no smoke, no burn marks, no loose or falling feathers, no fallen, hurt or frightened birds, no X-shaped eyes, no tears, no sweat drops, no skulls, no warning signs and no danger marks. Do not draw any people, children, hands, human faces or human bodies anywhere in the image, and do not draw ladders, kites, kite strings, fishing rods, balloons, drones, trees, buildings, houses, cars, roads, street lights, transformers, bird nests, wire hangers, clouds, the Sun, the Moon, rain, snow, thermometers, meters, rulers, measuring scales, logos, maps, flags, or anything else that this prompt does not ask for. The mood is calm, gentle and quiet, suitable for children. In this image, the only power line is the one line in the panel, the only pole and the only insulator are the ones in the panel, the only birds are the three small birds on that line, and there are no large birds, no arrows, no water and no labels.

The only text allowed in the image is the Japanese title above, written in those five lines. Do not draw any other text, letters, English words, numbers, voltages, units, color codes, labels, logos or brand names anywhere in the image.
```

**代案(5行目が長く、文字が小さくなりすぎる・パネルに接する場合)**: タイトルを6行にした版。上のコードブロックと、タイトルの改行と「いちばん長い行」の指定・行数の言い方だけがちがう。
いちばん長い行は1行目「電線にとまった鳥は、」(10字)。

```
A wide horizontal illustration for a canvas of twelve hundred and eighty by six hundred and seventy pixels (aspect ratio about one point nine to one), with a plain cream background.

On the right side of the image, occupying roughly the right forty percent of the width, draw one tall rounded rectangle panel with a plain cream fill and a thick dark brown outline, like a window looking up at a power line on a calm day. The panel stays completely inside the image, with a clear margin from the top, bottom and right edges.

Inside the panel, at about four fifths of the panel's width from its left side, draw exactly one utility pole: a tall, straight, vertical, flat light teal (#92b5ab) post with a dark brown outline, about one twelfth of the panel's width wide, rising from the bottom of the panel, inside the panel's rounded outline, up to a flat top at about two fifths of the panel's height from the top of the panel. On the flat top of the pole stands exactly one insulator: a small cream stack of three rounded discs with a dark brown outline, about as wide as the pole. Exactly one power line rests on top of the insulator: one thick, straight, horizontal dark brown line that runs from the left side of the panel to the right side of the panel, staying inside the panel's outline, at the height of the top of the insulator. The power line touches only the insulator: between the top of the pole and the power line there is only the insulator, and the power line never touches the pole. There is only this one power line in the whole panel: no second line above or below it, no shadow line and no cables.

On the power line, to the left of the pole, draw exactly three small round birds sitting in a row, evenly spaced with clear gaps between them, each about one sixth of the panel's width wide. The bird nearest to the pole is at least one fifth of the panel's width away from it, so no bird touches the pole, the insulator or another bird. Each bird sits upright on top of the line with its wings folded against its body, and both of its small dark brown feet grip the same single power line, side by side under its body. Two birds have a flat terracotta orange (#e08454) body and the middle bird has a flat shadow-tone (#bf673c) body; all three have a cream belly, a small shadow-tone beak and small dark brown dot eyes. The birds face in slightly different directions and look calm and relaxed, resting their wings. Above and below the power line is plain cream sky. Do not draw anything else in the panel: no other power lines, no crossarms, no other poles, no arrows, no labels, no sparks, no lightning bolts, no clouds, no Sun, no trees, no buildings, no people, no ladders and no kites.

On the left side of the image, occupying roughly the left fifty-eight percent of the width, place the title in bold, clearly legible Japanese text in dark brown (#483628), left-aligned, in exactly six lines broken like this:
電線にとまった鳥は、
なぜ感電しないの?
カギは足ではなく
「電気の高さ」、
人がさわると
危ないわけ
The full title is 「電線にとまった鳥は、なぜ感電しないの? カギは足ではなく「電気の高さ」、人がさわると危ないわけ」 and every character must match it exactly, with no characters added, removed or changed. The fourth line contains one pair of Japanese corner brackets 「」 around 電気の高さ, followed by a Japanese comma, and both brackets must be drawn. The kanji 電 has the rain radical on top and must not become 雷; the kanji 鳥 must not lose its strokes and become 烏 or 島; draw 線, 感 and 危 carefully and correctly. In the first line, the fifth character is a small っ. In the third line, the second character is ギ with the two voicing marks, not キ. The question mark at the end of the second line may be drawn either narrow or full width. Choose a font size so that the longest line, the first line with ten characters including the comma, fits within the left area without touching the panel, and so that all six lines fit between the top and bottom margins; all six lines use the same font size. Leave a clear empty margin above the first line equal to at least eight percent of the image height, so that no part of any character touches or is cut off by the top edge. Also leave a margin of at least five percent of the image width at the left edge and at least eight percent of the image height below the last line. The title and the panel must not overlap, and the pole, the insulator, the power line and the birds must stay completely inside the panel.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, gold, white, light blue, sky blue, blue, gray, black, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. The sky and the air are always plain cream. A power line, only where this prompt asks for one, is always one thick, straight, dark brown line, drawn as one single line: never doubled, never as two parallel lines, never with a shadow line beside it and never as a bundle of cables. A utility pole, only where this prompt asks for one, is a straight vertical post of flat light teal (#92b5ab) with a dark brown outline, with no crossarms, no transformers, no lamps, no steps and no cables on it. An insulator, only where this prompt asks for one, is a small cream stack of three rounded discs with a dark brown outline that stands on the flat top of a pole and holds the power line on its top, so that the power line never touches the pole itself. Water, only where this prompt asks for it, is flat light teal with a dark brown outline. Ground and floors are flat shadow tone (#bf673c) with a dark brown top edge. Every flow, whether of water or of electricity, is shown only by deep teal (#3a6960) arrows with a thin cream border, and only where this prompt asks for them. Small birds, only where this prompt asks for them, are simple and round like sparrows, with a flat terracotta orange body, a cream belly, a small shadow-tone beak, small dark brown feet and small dark brown dot eyes. Large birds, only where this prompt asks for them, look like a hawk or an eagle, with flat shadow-tone wings and body, a cream head, a small dark brown beak, dark brown feet and small dark brown dot eyes. All birds look calm and natural, like real birds drawn simply: they do not smile, talk, wear clothes or make faces. Nothing in the picture shows pain or harm: no sparks, no lightning bolts, no zigzag electricity symbols, no flashes, no glowing lines, no fire, no smoke, no burn marks, no loose or falling feathers, no fallen, hurt or frightened birds, no X-shaped eyes, no tears, no sweat drops, no skulls, no warning signs and no danger marks. Do not draw any people, children, hands, human faces or human bodies anywhere in the image, and do not draw ladders, kites, kite strings, fishing rods, balloons, drones, trees, buildings, houses, cars, roads, street lights, transformers, bird nests, wire hangers, clouds, the Sun, the Moon, rain, snow, thermometers, meters, rulers, measuring scales, logos, maps, flags, or anything else that this prompt does not ask for. The mood is calm, gentle and quiet, suitable for children. In this image, the only power line is the one line in the panel, the only pole and the only insulator are the ones in the panel, the only birds are the three small birds on that line, and there are no large birds, no arrows, no water and no labels.

The only text allowed in the image is the Japanese title above, written in those six lines. Do not draw any other text, letters, English words, numbers, voltages, units, color codes, labels, logos or brand names anywhere in the image.
```

**生成後の確認ポイント**:
- タイトルが指定どおり5行(電線にとまった鳥は、/なぜ感電しないの?/カギは足ではなく/「電気の高さ」、/人がさわると危ないわけ)〈代案なら6行〉で、文字が窮屈になっていないか。
- **タイトルの文言(最重要)**: 確定タイトルと一字一句一致しているか。特に「電」が「雷」に、「鳥」が「烏」(横棒が1本足りない)・「島」に、「線」が「綿」「緑」に、「感」が「惑」「憾」に、「危」が「厄」「色」に化けていないか、
  「とまった」の小さい「っ」が大きい「つ」に、「カギ」の「ギ」が「キ」に、「なぜ」「ではなく」の濁点の欠落、「さわる」が「さわろ」等に、かぎかっこ「」の欠落・片方だけ、「、」の欠落に注意。
  「?」が全角で描かれる程度の差は許容。「?」の後ろのスペースは改行に置き換わるので、行頭に空白が無くてよい。数字・「V」が1つも無いか。
- タイトル1行目の文字上端が画像の上端で切れていないか(拡大して確認)。タイトルと右のパネルが重なっていないか。電柱・電線・小鳥がパネルからはみ出していないか。
- **電線の本数(最重要)**: パネルの中の電線が**1本だけ**か。平行な2本・影の線・束・2段の電線になっていないか(拡大して確認)。
- **足の位置(最重要)**: 小鳥3羽とも、**両足が同じ1本の電線の上**にあるか。宙に浮いている・電線にぶら下がっている・電柱やがいしにとまっている小鳥がいないか。
- **がいしの位置(最重要)**: がいしが**電柱のてっぺんと電線のあいだ**に1つあり、電線が電柱に直接ふれていないか。電線が電柱の横を通り抜けている・がいしが電線の上にのっている・電柱に腕金(横木)が描き足されている、は不採用か PIL で修正。
- 小鳥が落ち着いて見えるか(苦しむ表情・×の目・火花・稲妻が無いか)。人物・はしご・たこ・釣りざお・木・建物・雲・太陽・矢印・ラベルが描かれていないか。タイトル以外の英字・数字・色コードが紛れ込んでいないか。
- 配色: 電柱が淡ティール(灰色になっていないか)、がいしがクリーム(白になっていないか)、小鳥がテラコッタ・陰影色、パネルの中がクリームか。下記チェックリストの色チェックのコマンドでも確かめる。
- 配色がパレットから外れていて再生成でも直らない場合は、まず色ずれを PIL で置き換える
  (灰色の画素を淡ティールに、白の画素をクリームに寄せる。線が消えないよう、ダークブラウンに近い画素は変えない)。
  **電線の本数・がいしの位置が再生成でも直らない場合は、パネルの中の電柱・がいし・電線を PIL で描き直す**(電柱=長方形、がいし=楕円3つの重なり、電線=太い直線で、座標計算で正確に描ける。余分な電線はクリームで塗りつぶす)。
  小鳥の足が崩れている場合は再生成を優先する(小鳥は PIL では描きにくいため)。
  **タイトルの文字が再生成でも直らない場合は、タイトルを PIL で焼き込む**(Gemini にはタイトル無し・左側を空けた版を生成させ、
  左側に IPAゴシックで5行〈または6行〉を描く。この環境には IPAGothic がインストール済み〈`fc-list` で確認〉。「電」「線」「鳥」「感」「危」のグリフがあることも確認済み)。

---

## 2. 解説イラスト1: 高さの差があると、流れる(水のたとえ)(`illustrations/densen-no-tori-01.png`)

本文該当箇所: 44行目の📎(「電気は「高さの差」があると流れる」節の末尾、「差がなければ、電気は流れようとしません。ここが、鳥のなぞをとくカギになります。」の直後)。マーカーの文言:
「水のたとえ。左は高さの差のあるすべり台を水が流れ下りる様子〈電圧がある=電流が流れる〉、右は平らな床の上で水がとどまる様子〈電圧がない=電流が流れない〉。下に「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」の対応を小さく書く」

本文との対応:
- すべり台の上から水を流すと、水は下へ流れていく。水は、高いところから低いところへ流れる(本文30行目)。
- 平らな床に水をこぼしたら、少し広がるだけで、どちらかへ流れつづけることはない。高さの差がないから(本文32〜34行目)。
- 電気の流れのことを「電流」という。電流は「電気の高さ」に差があるところを流れる。電気の高さのことを「電位」という(本文36〜38行目)。
- 2か所の電気の高さの差を「電圧」という。電圧は、すべり台のてっぺんと下の高さの差のようなもの。差がなければ、電気は流れようとしない(本文40〜42行目)。
- すべり台・平らな床のたとえは書き手によるもの。電気と水は同じものではないので、たとえは仕組みをイメージするための目安(本文221行目)。→ 下の帯の先頭に「電気でいうと」を置く。
- 本文60〜62行目の山の上の池、74行目の水の通り道(抵抗)、96行目の水路は描かない(冒頭「📎マーカーから変えた点」)。山の上の池はイラスト3で描く。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **水が流れる向き(最重要)**: 水と3本の矢印は、すべり台の**上(高い)から下(低い)へだけ**向かう。上向き・左向きの矢印、坂を上る水、宙に飛ぶしぶきは描かない。
- **右のコマは流れない(最重要)**: 平らな床は完全に水平で、坂・段・穴が無い。水たまりは平らに広がるだけで、**矢印は1本も無い**。コップ・バケツも描かない。
- **電位・電圧・電流の対応(最重要)**: 下の帯は「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」。入れ替わり(「電圧=電気の高さ」等)は不採用。
- **左右のキャプションの取り違え(最重要)**: 左のコマの下が「高さの差がある/電圧がある=電流が流れる」、右のコマの下が「高さの差がない/電圧がない=電流が流れない」。
- 「高さの差」の両矢印は**ダークブラウンの細い線**で、上の端がすべり台のてっぺんの高さ(点線)、下の端が床。流れの矢印(ディープティール)と色で区別する。
- すべり台に、はしご・階段・手すり・人を描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that uses water to explain electricity: water put at the top of a slide flows down because there is a difference in height, but water spilled on a flat floor only spreads a little and does not keep flowing in any direction, because there is no difference in height. It is not a technical chart: there are no axes, no grids, no rulers, no scales, no tick marks and no numbers anywhere.

At the very top of the image, centered, write 「高さの差があると、流れる」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about nine twentieths of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「すべり台」 in large bold text. Just above the right frame, centered on it, write 「平らな床」 in large bold text.

In both frames, the bottom one fifth of the frame is the floor: one flat shadow-tone (#bf673c) band with a straight, perfectly horizontal top edge drawn as a dark brown line, from the left side of the frame to the right side, staying inside the frame's rounded outline. The top edge of the floor is at exactly the same height in both frames.

The left frame shows a slide seen exactly from the side, standing on the floor. It is one solid, flat terracotta orange (#e08454) shape with a dark brown outline, like a wedge: a tall block whose left side is at about one eighth of the frame's width from the left side of the frame, about one sixth of the frame's width wide, with a flat top at a height of about one half of the frame's height above the floor; and, from the right end of that flat top, one smooth, straight slope that goes down to the right and meets the floor at about two thirds of the frame's width from the left side of the frame. The whole shape below the slope is filled with terracotta orange. The slide has no stairs, no ladder, no steps, no railings and no handles, and nobody is on it.

On the flat top of the block lies a thin layer of light teal water with a dark brown outline. From there, one light teal stream of water with a dark brown outline runs down along the whole slope, lying on the slope's surface, and at the lower end of the slope the water spreads into one small flat light teal puddle lying on the floor just to the right of the end of the slope. On the stream, draw exactly three deep teal (#3a6960) arrows with a thin cream border, evenly spaced along the slope, each one lying along the slope and pointing down the slope toward the lower right. All the water moves only from the high place to the low place: no arrow points up the slope, upward or to the left, no water flows up, and no water splashes into the air.

Draw one thin dashed dark brown horizontal line that starts at the right end of the flat top of the block and runs to the right through the empty air above the slope, at exactly the height of the flat top, ending near the right side of the frame. Near the right side of the frame, directly below the end of this dashed line, draw one thin, straight, vertical dark brown line with an arrowhead at each end: its upper arrowhead touches the end of the dashed line, and its lower arrowhead touches the top edge of the floor. It does not touch the puddle. This thin double-headed arrow only shows the difference in height; it is not a flow, and it is dark brown, not deep teal.

Labels in the left frame: just above the flat top of the block, write 「高い」 in bold. Just above the puddle, write 「低い」 in bold. To the left of the double-headed arrow, at about half of its height, in the empty air to the right of the slope, write 「高さの差」 in bold. In the empty air above the dashed line, to the right of 高い, write 「水が流れる」, with one thin straight dark brown leader line that goes down and ends on the upper deep teal arrow. Below the left frame, centered on it, write 「高さの差がある」 in bold on one line, and on the next line write 「電圧がある=電流が流れる」.

The right frame shows a flat floor. The floor is exactly level, with no slope, no step and no hole. In the middle of the frame, lying on the floor, draw one flat light teal puddle of water with a dark brown outline: a wide, thin, slightly wavy oval, about two fifths of the frame's width wide, lying flat on the top edge of the floor. There is nothing else in this frame: no slide, no block, no cup, no bucket, no drops and no arrows, because the water does not keep flowing in any direction. Above the puddle, write 「水はとどまる」 in bold, with one thin straight dark brown leader line that ends on the puddle. Below the right frame, centered on it, write 「高さの差がない」 in bold on one line, and on the next line write 「電圧がない=電流が流れない」.

Near the bottom of the image, centered across the whole image, draw one wide cream rounded-rectangle box with a dark brown outline, about nine tenths of the image width wide. Inside it, in one row from left to right, write 「電気でいうと」 in bold, then 「電位=電気の高さ」, then 「電圧=高さの差」, then 「電流=電気の流れ」, with clear spaces between the four items.

Keep a clear empty margin above the title, below the box and at the left and right edges, about one twentieth of the image height, so that no text, frame, box or arrow touches or is cut off by the edges. Labels must not overlap the slide, the water, the puddles, the dashed line or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, gold, white, light blue, sky blue, blue, gray, black, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. The sky and the air are always plain cream. A power line, only where this prompt asks for one, is always one thick, straight, dark brown line, drawn as one single line: never doubled, never as two parallel lines, never with a shadow line beside it and never as a bundle of cables. A utility pole, only where this prompt asks for one, is a straight vertical post of flat light teal (#92b5ab) with a dark brown outline, with no crossarms, no transformers, no lamps, no steps and no cables on it. An insulator, only where this prompt asks for one, is a small cream stack of three rounded discs with a dark brown outline that stands on the flat top of a pole and holds the power line on its top, so that the power line never touches the pole itself. Water, only where this prompt asks for it, is flat light teal with a dark brown outline. Ground and floors are flat shadow tone (#bf673c) with a dark brown top edge. Every flow, whether of water or of electricity, is shown only by deep teal (#3a6960) arrows with a thin cream border, and only where this prompt asks for them. Small birds, only where this prompt asks for them, are simple and round like sparrows, with a flat terracotta orange body, a cream belly, a small shadow-tone beak, small dark brown feet and small dark brown dot eyes. Large birds, only where this prompt asks for them, look like a hawk or an eagle, with flat shadow-tone wings and body, a cream head, a small dark brown beak, dark brown feet and small dark brown dot eyes. All birds look calm and natural, like real birds drawn simply: they do not smile, talk, wear clothes or make faces. Nothing in the picture shows pain or harm: no sparks, no lightning bolts, no zigzag electricity symbols, no flashes, no glowing lines, no fire, no smoke, no burn marks, no loose or falling feathers, no fallen, hurt or frightened birds, no X-shaped eyes, no tears, no sweat drops, no skulls, no warning signs and no danger marks. Do not draw any people, children, hands, human faces or human bodies anywhere in the image, and do not draw ladders, kites, kite strings, fishing rods, balloons, drones, trees, buildings, houses, cars, roads, street lights, transformers, bird nests, wire hangers, clouds, the Sun, the Moon, rain, snow, thermometers, meters, rulers, measuring scales, logos, maps, flags, or anything else that this prompt does not ask for. The mood is calm, gentle and quiet, suitable for children. In this image, there are no power lines, no poles, no insulators and no birds; the only water is the water on the slide with its puddle in the left frame and the one puddle in the right frame; the only deep teal arrows are the three arrows on the slope; and there are no playground things other than the one slide.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「高さの差があると、流れる」「すべり台」「平らな床」「高い」「低い」「高さの差」「水が流れる」「高さの差がある」「電圧がある=電流が流れる」「水はとどまる」「高さの差がない」「電圧がない=電流が流れない」「電気でいうと」「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」. The equals sign in these labels may be drawn either narrow or full width. Do not draw any numbers, voltages, units, other text, letters, English words, the words 抵抗 or 池, chemical names, symbols used as text or color codes anywhere in the image. The arrows, the dashed line, the box and the leader lines are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **水が流れる向き(最重要)**: 水の流れと3本のディープティールの矢印が、すべり台の**上(高い)から下(低い)へ**向かっているか。上向き・左向きの矢印、坂を上る水、宙に飛ぶしぶきが1つでもあれば不採用
  (本文30行目「水は、高いところから低いところへ流れます」と正反対)。水たまりがすべり台の**下の端**(床の上)にあるか。
- **右のコマは流れない(最重要)**: 平らな床が水平で、水たまりが平らに広がっているだけか。**矢印が1本も無い**か(あれば本文32行目「どちらかへ流れつづけることはありません」と食い違う)。坂・段・コップ・バケツが描き足されていないか。
- **電位・電圧・電流の対応(最重要)**: 下の帯が「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」の組み合わせか(本文36〜40行目)。言葉の入れ替わり・「電位」が「電圧」に化けている、は不採用。
- **左右のキャプション(最重要)**: 左のコマの下が「高さの差がある/電圧がある=電流が流れる」、右のコマの下が「高さの差がない/電圧がない=電流が流れない」か。左右が逆なら不採用。
- 「高さの差」の両矢印の上の端がすべり台のてっぺんの高さ(点線)、下の端が床にあるか。両矢印がダークブラウンの細い線か(ディープティールで流れの矢印に見えていないか)。
- ラベルの対応: 「高い」→すべり台のてっぺん、「低い」→すべり台の下の水たまり、「水が流れる」→坂の矢印、「水はとどまる」→右の水たまり、「高さの差」→両矢印。
- すべり台に、はしご・階段・手すり・人・顔が描かれていないか。公園の遊具(ブランコ等)・木・人物が描き足されていないか。
- 文字(高さの差があると、流れる/すべり台/平らな床/高い/低い/高さの差/水が流れる/高さの差がある/電圧がある=電流が流れる/水はとどまる/高さの差がない/電圧がない=電流が流れない/電気でいうと/電位=電気の高さ/電圧=高さの差/電流=電気の流れ)が崩れていないか
  (「電」が「雷」に、「圧」が「庄」に、「位」が「立」「泣」に、「流」が「琉」に、「差」が「着」「羊」に、「床」が「庄」「麻」に、「低」が「底」に化けていないか、「すべり台」「どまる」「でいうと」の濁点、「=」の欠落に注意)、端で切れていないか。
  数字・英字・色コード・「V」・「抵抗」の文字が紛れ込んでいないか。
- 配色: 水が淡ティール(水色・青になっていないか。水は青く描かれやすい)、すべり台がテラコッタ、床が陰影色、流れの矢印がディープティールか。
- **水の向き・右のコマの矢印・対応の取り違え・キャプションの左右のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (枠=角丸の四角、床=長方形、すべり台=多角形〈長方形+三角形〉、水の流れ=坂に沿った細い多角形、水たまり=楕円、矢印=線と三角形、点線=短い線の並び、両矢印=線と三角形2つで、座標計算で正確に描ける。
  文字は IPAゴシックで描く。IPAGothic に「電」「圧」「位」「流」「差」「床」「台」「低」のグリフがあることは確認済み)。
  矢印だけの誤りは、余計な矢印を水の色・背景色で塗りつぶし、線と三角形で描き直す。文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 3. 解説イラスト2: 感電しないとき、危ないとき(3コマのくらべ)(`illustrations/densen-no-tori-02.png`)

本文該当箇所: 98行目の📎(「2か所にふれると、通り道ができてしまう」節の、「このとき鳥の体は、高い池と低い谷をつなぐ水路のようになります。体の中を、電気がいきおいよく流れてしまうのです。」の直後)。マーカーの文言:
「2つの場面のくらべ。左は1本の電線に両足でとまる小鳥〈体の中に電気はほとんど流れない。電気は電線の中をそのまま進む〉。右は大きな鳥が翼を広げ、翼の先が別の電線や電柱にふれている様子〈体が電気の通り道になり危ない〉。電柱と電線のあいだの「がいし」も描く」

本文との対応:
- 1本の電線の上では、どこでも電気の高さがほぼ同じ。鳥は、その1本の電線に2本の足でとまっている。足と足のあいだの電気の高さの差はとても小さい(本文50〜52行目)。
- 差がほとんどないので、鳥の体には電気がほとんど流れない(本文54行目)。
- じつは、ほんのわずかは流れる。けれどもその量はとても少なく、鳥は何も感じないほど。電気の大部分は、鳥の体には入らずに、通りやすい電線の中をそのまま進む(本文70・80・82行目)。
  「1つも流れない」は言いすぎで、「ほんのわずかで、害がないほど少ない」が正確(本文84行目)。→ **左のコマの鳥の体に、とても細い矢印を1本描く。**
- 鳥が感電するのは、電気の高さがちがう2か所に同時にふれたとき。電気の高さがちがう別の電線に翼の先がふれたとき(本文90〜92行目)。→ **まん中のコマ。**
- 電線をささえる電柱に体の一部がふれたときも危険。電柱は地面に深くうめられていて、電線とは電気の高さがちがう(本文94行目)。1本の電線にとまった鳥が、広げた翼の先で電柱にふれると、電気は鳥の体を通って流れる(本文20行目)。→ **右のコマ。**
- 電柱と電線のあいだには「がいし」という電気を通しにくい部品がはさまっている。電気が電柱のほうへぬけていかないように通せんぼしている(本文106〜108行目)。→ **右のコマのがいし。矢印はがいしを通らない。**
- とくに危ないのは翼の大きな鳥(本文100〜102行目)。→ まん中・右のコマは大きな鳥。種類の名前は書かない。
- 本文110行目の電線の間を広げる・カバーをかける工夫、116〜142行目の人の話、146〜156行目のカラスの巣は描かない。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **左のコマの電線は1本(最重要)**: 左のコマを横切る電線は**1本だけ**。電気の大部分を示す矢じりは**線の上に**置き、線の横に別の矢印の列を並べない(2本目の電線に見えるため)。
- **足の位置(最重要)**: 左の小鳥は**両足とも同じ1本の電線の上**。まん中の大きな鳥は**両足とも下の線の上**で、上の線にふれるのは**右側の翼の先だけ**。右の大きな鳥は**両足とも電線の上**で、電柱にふれるのは**左側の翼の先だけ**。
- **左のコマの「ほんのわずか」(最重要)**: 小鳥の体の中に、左の足から右の足へ向かう**とても細く小さい矢印**が1本ある。矢印が無い(=ゼロに見える)のも、線の上の矢じりと同じくらい太い(=たくさん流れるように見える)のも不採用。
- **がいしの位置(最重要)**: 右のコマで、がいしが**電柱のてっぺんと電線のあいだ**にあり、電線が電柱に直接ふれていない。
- **電柱と翼の接触(最重要)**: 右のコマで、翼の先が**電柱そのもの(がいしの少し下)にすき間なくふれる**。がいしにふれる・電柱の手前で止まる、は不採用。
- **矢印の道筋(最重要)**: まん中=下の線(足の下)→足→体→右側の翼→翼の先(上の線にふれるところ)。右=線(足の下)→足→体→左側の翼→翼の先→電柱の中を少し下へ。矢印は1本の道としてつながり、**がいしの中を通らない**。
- **怖い絵にしない(最重要)**: 鳥は落ち着いた様子。火花・稲妻・煙・焦げ・×の目・苦しむ表情・羽が散る、は描かない。危なさは矢印と下の文だけで示す。
- 「安全」「大丈夫」「危険」の文字・看板を入れない。人・はしご・たこ・釣りざおを描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children comparing three birds on power lines: a small bird with both feet on one single power line, where only a very tiny amount of electricity goes through its body; and two large birds whose wing tip touches a second place, another power line or a utility pole, so that their body becomes a path for electricity. It is not a technical chart: there are no axes, no grids, no scales and no tick marks, and the only number in the image is the one in the heading of the left frame listed at the end of this prompt.

At the very top of the image, centered, write 「感電しないとき、危ないとき」 in bold dark brown.

Below the title, draw three frames of exactly the same size side by side in one row, a left frame, a middle frame and a right frame, with small equal gaps between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about three tenths of the image width wide and about eleven twentieths of the image height tall, with a cream fill and a dark brown outline. Just above the frames, write 「1本の電線に両足」 in bold centered above the left frame, 「翼の先が別の電線に」 in bold centered above the middle frame, and 「翼の先が電柱に」 in bold centered above the right frame.

The left frame: exactly one power line crosses this frame, one thick, straight, horizontal dark brown line from the left side of the frame to the right side, at half of the frame's height. There is no pole, no insulator and no other line in this frame. In the middle of the frame, exactly one small round bird sits on top of this power line, facing the viewer, about one quarter of the frame's width wide, upright, with its wings folded against its body. Its two small dark brown feet stand side by side on the same power line, a short distance apart, both gripping that one line. The bird touches nothing else.

On the power line itself, draw three small deep teal arrowheads with a thin cream border to the left of the bird and three more to the right of the bird, evenly spaced, all pointing right. They sit directly on the line, centered on it, like marks on the line; they are not a separate row and they do not form a second line. They show that most of the electricity goes straight on through the power line. Inside the bird, draw one very thin, small deep teal arrow with a thin cream border, shaped like a low arch: it starts at the bird's foot on the left side of the image, rises a little into the lower part of the body, and comes back down to end at the bird's foot on the right side of the image, pointing right. This tiny arrow must be clearly visible, but it is much thinner and much smaller than the arrowheads on the line, because only a very tiny amount of electricity goes through the bird's body.

Labels in the left frame, each with one thin straight dark brown leader line: above the line near the left side of the frame, write 「電線」, with a leader line that ends on the power line. Above the bird, to its upper right, write 「ほんのわずか」 in bold, with a leader line that ends on the tiny arrow inside the bird. Below the line, centered in the frame, write 「電気の大部分は」 on one line and 「電線の中を進む」 on the next line, with a leader line that goes up and ends on one of the arrowheads on the line to the right of the bird. Below the left frame, centered on it, write 「体に流れる電気は」 on one line and 「害がないほど少ない」 on the next line, in bold.

The middle frame: exactly two power lines cross this frame, parallel to each other: an upper line at about one quarter of the frame's height from the top, and a lower line at about three fifths of the frame's height from the top. Each is one thick, straight, horizontal dark brown line from the left side of the frame to the right side. There is no pole and no insulator in this frame. In the middle of the frame, exactly one large bird stands on top of the lower line, facing the viewer, with both of its feet side by side on the lower line. It spreads its wings wide, up and out, as if it is about to fly, so that its wingspan is about three quarters of the frame's width. The tip of its wing on the right side of the image reaches up and clearly touches the upper line from below, with no gap. The wing on the left side of the image touches nothing. No foot is on the upper line, and the head and body do not touch the upper line: the bird touches the upper line only with that one wing tip.

In the middle frame, draw one path of thick deep teal arrows with a thin cream border, connected into one continuous route: it starts on the lower line just under the bird's feet, goes up through the legs into the body, continues out along the wing on the right side of the image, and its last arrowhead ends exactly at the wing tip, where the wing tip touches the upper line. There are no other arrows in this frame. Above the upper line, near the left side of the frame, write 「別の電線」, with one thin straight dark brown leader line that ends on the upper line.

The right frame: the bottom one sixth of the frame is ground, one flat shadow-tone (#bf673c) band with a straight horizontal top edge drawn as a dark brown line, staying inside the frame's rounded outline. Exactly one utility pole stands in this frame: a straight vertical light teal (#92b5ab) post with a dark brown outline, about one ninth of the frame's width wide, with its center at about one third of the frame's width from the left side of the frame. Its lower end goes down into the ground band, and its flat top is at about one third of the frame's height from the top of the frame. On the flat top of the pole stands exactly one insulator: a small cream stack of three rounded discs with a dark brown outline, about as wide as the pole. Exactly one power line rests on top of the insulator and crosses the frame: one thick, straight, horizontal dark brown line from the left side of the frame to the right side, at the height of the top of the insulator. The power line touches only the insulator: between the line and the top of the pole there is only the insulator, and the line never touches the pole.

To the right of the insulator, one large bird of the same kind as in the middle frame stands on top of the power line, facing the viewer, with both of its feet side by side on the line. It spreads its wings wide. Its wing on the left side of the image reaches down and to the left, and the tip of that wing clearly touches the right side of the pole, a little below the insulator, with no gap. The wing tip touches the pole itself, not the insulator. The wing on the right side of the image touches nothing.

In the right frame, draw one path of thick deep teal arrows with a thin cream border, connected into one continuous route: it starts on the power line just under the bird's feet, goes up through the legs into the body, continues out along the wing on the left side of the image to the wing tip, goes into the pole where the wing tip touches it, and then one last arrow runs a short way down inside the pole and ends partway down the pole, pointing down, well above the ground. No arrow passes through or touches the insulator, and there are no other arrows in this frame.

Labels in the right frame, each with one thin straight dark brown leader line: to the left of the pole, a little below the power line, write 「がいし」, with a leader line that ends on the insulator. To the left of the pole, lower down and above the ground, write 「電柱」, with a leader line that ends on the pole.

Below the middle frame and the right frame, centered under the two of them together, write 「体が電気の通り道になり、危ない」 in bold.

Keep a clear empty margin above the title, below the bottom texts and at the left and right edges, about one twentieth of the image height, so that no text, frame, bird, wing or arrow touches or is cut off by the edges. The birds and their wings stay completely inside their frames. Labels must not overlap the birds, the lines, the pole, the insulator or the arrows, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, gold, white, light blue, sky blue, blue, gray, black, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. The sky and the air are always plain cream. A power line, only where this prompt asks for one, is always one thick, straight, dark brown line, drawn as one single line: never doubled, never as two parallel lines, never with a shadow line beside it and never as a bundle of cables. A utility pole, only where this prompt asks for one, is a straight vertical post of flat light teal (#92b5ab) with a dark brown outline, with no crossarms, no transformers, no lamps, no steps and no cables on it. An insulator, only where this prompt asks for one, is a small cream stack of three rounded discs with a dark brown outline that stands on the flat top of a pole and holds the power line on its top, so that the power line never touches the pole itself. Water, only where this prompt asks for it, is flat light teal with a dark brown outline. Ground and floors are flat shadow tone (#bf673c) with a dark brown top edge. Every flow, whether of water or of electricity, is shown only by deep teal (#3a6960) arrows with a thin cream border, and only where this prompt asks for them. Small birds, only where this prompt asks for them, are simple and round like sparrows, with a flat terracotta orange body, a cream belly, a small shadow-tone beak, small dark brown feet and small dark brown dot eyes. Large birds, only where this prompt asks for them, look like a hawk or an eagle, with flat shadow-tone wings and body, a cream head, a small dark brown beak, dark brown feet and small dark brown dot eyes. All birds look calm and natural, like real birds drawn simply: they do not smile, talk, wear clothes or make faces. Nothing in the picture shows pain or harm: no sparks, no lightning bolts, no zigzag electricity symbols, no flashes, no glowing lines, no fire, no smoke, no burn marks, no loose or falling feathers, no fallen, hurt or frightened birds, no X-shaped eyes, no tears, no sweat drops, no skulls, no warning signs and no danger marks. Do not draw any people, children, hands, human faces or human bodies anywhere in the image, and do not draw ladders, kites, kite strings, fishing rods, balloons, drones, trees, buildings, houses, cars, roads, street lights, transformers, bird nests, wire hangers, clouds, the Sun, the Moon, rain, snow, thermometers, meters, rulers, measuring scales, logos, maps, flags, or anything else that this prompt does not ask for. The mood is calm, gentle and quiet, suitable for children. In this image, there is no water and no slide; the left frame has exactly one power line, the middle frame has exactly two power lines, and the right frame has exactly one power line; the only pole, the only insulator and the only ground are in the right frame; there is exactly one bird in each frame, a small bird in the left frame and a large bird in the middle and right frames; and the large birds look calm, simply spreading their wings.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「感電しないとき、危ないとき」「1本の電線に両足」「翼の先が別の電線に」「翼の先が電柱に」「電線」「ほんのわずか」「電気の大部分は」「電線の中を進む」「体に流れる電気は」「害がないほど少ない」「別の電線」「がいし」「電柱」「体が電気の通り道になり、危ない」. The only number allowed is the single numeral one at the start of 1本の電線に両足; it must clearly be the numeral one, not the letter I or l and not a kanji. Do not draw any other numbers, voltages, units, the letter V, other text, letters, English words, bird names, the words 安全, 大丈夫, 危険 or 抵抗, symbols used as text or color codes anywhere in the image. The arrows, the arrowheads, the label leader lines and the frames are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **電線の本数(最重要)**: 左のコマの電線が**1本だけ**、まん中が**2本**、右が**1本**か。左のコマの矢じりが線の上にあり、線の下(または上)に別の矢印の列・影の線が並んで**2本目の電線に見えていないか**。
  下記チェックリストの測定コマンドで、各コマの横に長い線の本数を数える。
- **足の位置(最重要)**: 左の小鳥の両足が**同じ1本の電線の上**か。まん中の大きな鳥の両足が**下の線の上だけ**で、片足が上の線にのっている・2本の線にまたがっている、になっていないか。
  右の大きな鳥の両足が電線の上にあり、電柱・がいしの上にとまっていないか。
- **翼の接触(最重要)**: まん中のコマで、右側の翼の先が**上の線にすき間なくふれている**か(体・頭が上の線にふれていないか)。
  右のコマで、左側の翼の先が**電柱そのもの(がいしの少し下)にすき間なくふれている**か。がいしにふれているだけ・電柱の手前で止まっている・電柱の後ろに隠れて接触が見えない、は不採用
  (本文20行目「広げた翼の先で電柱にふれた」と食い違う)。下記チェックリストの拡大コマンドで確認する。
- **がいしの位置(最重要)**: 右のコマで、がいしが**電柱のてっぺんと電線のあいだ**にあり、電線が電柱に直接ふれていないか。がいしが電線の上にのっている・電柱の横についている・2つ以上ある・腕金(横木)が描き足されている、は不採用か PIL で修正。
- **矢印の道筋(最重要)**: まん中=下の線→足→体→右側の翼→翼の先(上の線)、右=線→足→体→左側の翼→翼の先→電柱の中を少し下へ、が1本の道としてつながっているか。
  がいしの中を通る矢印・電線から直接電柱へ下りる矢印・道筋と関係のない矢印が無いか。右のコマの矢印が電柱の中で止まり、地面まで行っていないか。
- **左のコマの「ほんのわずか」(最重要)**: 小鳥の体の中に、左の足から右の足へ向かう**細く小さい矢印**が1本あるか。矢印が無い(=「1つも流れない」に見え、本文84行目と食い違う)、
  線の上の矢じりと同じくらい太い・大きい(=たくさん流れるように見え、本文54・82行目と食い違う)、は不採用。電線の上の矢じりが右向きにそろっているか。
- **怖い表現が無いか(最重要)**: 鳥が落ち着いた様子か。火花・稲妻マーク・光る線・煙・焦げ・×の目・涙・汗・苦しむ表情・羽が散る・落ちる鳥が無いか。注意の看板・「危険」の文字が無いか。
- ラベルの対応: 「電線」→左のコマの線、「ほんのわずか」→小鳥の体の中の細い矢印、「電気の大部分は/電線の中を進む」→線の上の矢じり、「別の電線」→まん中のコマの上の線、
  「がいし」→がいし、「電柱」→電柱。見出し「1本の電線に両足」「翼の先が別の電線に」「翼の先が電柱に」が正しいコマの上にあるか。
  「体に流れる電気は/害がないほど少ない」が左のコマの下、「体が電気の通り道になり、危ない」がまん中と右のコマの下にあるか(左のコマの下に「危ない」が来ていないか)。
- 文字(感電しないとき、危ないとき/1本の電線に両足/翼の先が別の電線に/翼の先が電柱に/電線/ほんのわずか/電気の大部分は/電線の中を進む/体に流れる電気は/害がないほど少ない/別の電線/がいし/電柱/体が電気の通り道になり、危ない)が崩れていないか
  (「電」が「雷」に、「線」が「綿」「緑」に、「翼」が「異」「冀」に、「柱」が「住」「注」に、「両」が「雨」に、「部」「害」「道」の字形、「1」が「I」「l」「一」に化けていないか、
  「がいし」が「かいし」に、「ほんのわずか」「ほど」の濁点に注意)、端で切れていないか。「1」以外の数字・英字・「V」・色コード・鳥の名前・「安全」「大丈夫」の文字が紛れ込んでいないか。
- 配色: 電線がダークブラウン、電柱が淡ティール(灰色になっていないか)、がいしがクリーム(白になっていないか)、流れの矢印がディープティール(黄色・金色・テラコッタになっていないか)、小鳥がテラコッタ、大きな鳥が陰影色か。
- 人物・はしご・たこ・釣りざお・木・建物・巣・変圧器・街灯が描かれていないか。
- **電線の本数・がいしの位置・矢印の道筋のどれかが再生成でも直らない場合は、該当部分を PIL で直す**
  (余分な電線・影の線・余計な矢印はクリーム〈地面の中は陰影色〉で塗りつぶす、電線=太い直線、がいし=楕円3つの重なり、矢印=線と三角形で描き直す。文字は IPAゴシックで描く。
  IPAGothic に「電」「線」「翼」「柱」「両」「足」「害」「部」「進」のグリフがあることは確認済み)。
  **足の位置・翼と電柱の接触が崩れている場合は再生成を優先する。**再生成でも直らない場合は、図全体を PIL で作図し直す
  (鳥=体の楕円+頭の円+翼の多角形+足の短い線、の単純な形にし、翼の先の座標を電柱の右の辺・上の線の上に置けば、接触を正確に描ける)。

---

## 4. 解説イラスト3: 1本の電線の上は、ほとんど平ら(山の上の平らな池のたとえ)(`illustrations/densen-no-tori-03.png`)

本文該当箇所: 64行目の📎(「1本の電線の上は、ほとんど平ら」節の末尾、「池はとても高いところにあります。けれども池の中は平らなので、水はどちらにも流れていきませんよね。」の直後。
本文ではイラスト1〈44行目〉とイラスト2〈98行目〉のあいだに来る)。マーカーの文言:
「山の上の平らな池のたとえ。左は高い山の上にある平らな池〈とても高いところにあっても、池の中は平らなので水はどちらにも流れない〉、右は1本の電線にとまった小鳥〈電気の高さがどんなに高くても、1本の電線の上はほぼ同じ。足と足のあいだの電気の高さの差はとても小さい〉」

本文との対応:
- 電線は電気をとても通しやすい。そのため、1本の電線の上では、どこでも電気の高さがほぼ同じ(本文50行目)。→ **右のコマの下の文。**
- 鳥は、その1本の電線に2本の足でとまっている。2本の足はすぐとなりにあるので、足と足のあいだの電気の高さの差はとても小さくなる(本文52行目)。→ **右のコマの「足と足のあいだの/電気の高さの差は、とても小さい」。**
- 電線の電気の高さが、どんなに高くても同じ。山の上にある、平らな池を思いうかべてください(本文60行目)。→ **題・左右のコマの対比。**
- 池はとても高いところにある。けれども池の中は平らなので、水はどちらにも流れていかない(本文62行目)。→ **左のコマ。**
- 山の上の池のたとえは書き手によるもの。電気と水は同じものではないので、たとえは仕組みをイメージするための目安(本文221行目)。
- 鳥の体に流れる電気の量(本文54行目「ほとんど流れません」、70行目「ほんのわずかは流れます」)はイラスト2の左のコマの役目なので、ここでは描かない。
  本文96行目の「高い池と低い谷をつなぐ水路」もイラスト2の範囲の話なので描かない(谷・水路は描かない)。

**重要(科学的な正確さ・仕組みを歪めない)**:
- **池の水が流れ出ない(最重要)**: 池の水面は**完全に水平**で、池は山のてっぺんの浅いくぼみに収まり、水面は両側のふちより低い。滝・川・小川・あふれる水・斜面をつたう水・しずくは1つも描かない
  (本文62行目「水はどちらにも流れていきません」と正反対になるため)。
- **矢印を1本も描かない(最重要)**: 左のコマ(流れない)にも、右のコマ(流れる量の話をしない)にも、左右のコマのあいだにも、矢印・矢じりを描かない。
- **右のコマは電線1本と小鳥1羽だけ(最重要)**: 電線は1本の太い線で、小鳥の両足は**同じ1本の線の上**。右のコマに山・地面・電柱・がいし・2本目の線を描かない
  (「電気の高さ」を「電線が空の高いところにあること」と取り違えさせないため。冒頭の対策12)。
- **右のコマに「流れない」と書かない**: 鳥の体に電気が1つも流れないと読ませないため(本文84行目「少し言いすぎ」)。右のコマの文字は、本文50・52・60行目の言い方だけにする。
- 山に、木・草・雪・岩・道・家・旗・人・はしごを描かない。山の上に人や動物を描かない。

```
A landscape illustration with a four to three aspect ratio and a plain cream background. It is a simple, friendly picture-book diagram for children that compares two things side by side: a flat pond on top of a very high mountain, where the water does not flow in any direction even though the pond is very high, because the inside of the pond is flat; and one small bird sitting on one power line, where the height of the electricity is almost the same everywhere along that line, however high it is. It is not a technical chart: there are no axes, no grids, no rulers, no scales, no tick marks and no arrows or arrowheads of any kind, and the only number in the image is the one in the title listed at the end of this prompt.

At the very top of the image, centered, write 「1本の電線の上は、ほとんど平ら」 in bold dark brown.

Below the title, draw two frames of exactly the same size side by side, a left frame and a right frame, with a clear gap between them and with their tops and bottoms exactly lined up. Each frame is a rounded rectangle about nine twentieths of the image width wide and about nine twentieths of the image height tall, with a cream fill and a dark brown outline. Just above the left frame, centered on it, write 「山の上の平らな池」 in large bold text. Just above the right frame, centered on it, write 「電線にとまった鳥」 in large bold text. Nothing is drawn in the gap between the two frames: no arrow, no equals sign and no line.

The left frame: the bottom one sixth of the frame is ground, one flat shadow-tone (#bf673c) band with a straight horizontal top edge drawn as a dark brown line, staying inside the frame's rounded outline. On the ground stands exactly one large, tall mountain: one single flat terracotta orange (#e08454) shape with a dark brown outline, centered in the frame. Its base rests on the top edge of the ground and is about four fifths of the frame's width wide. Its two sides rise as smooth, straight slopes up to a wide, flat, perfectly horizontal top at about one quarter of the frame's height from the top of the frame; this flat top is about two fifths of the frame's width wide. In the middle of the flat top there is one shallow, wide dip, and exactly one flat light teal pond with a dark brown outline fills this dip. The pond is about three tenths of the frame's width wide. The top surface of the pond is one perfectly straight, perfectly horizontal line, a little lower than the flat top of the mountain on both sides, so that the pond is held inside the dip on both sides. The water stays only in the pond: there is no waterfall, no river, no stream, no overflowing water, no drops and no water at all on the slopes or on the ground. There is nothing else on the mountain: no trees, no grass, no snow, no rocks, no paths, no houses, no flags, no animals and no people.

Label in the left frame: in the empty cream air above the mountain, to the upper right of the pond, write 「池の中は平ら」 in bold, with one thin straight dark brown leader line that goes down and ends on the flat top surface of the pond. Below the left frame, centered on it, write 「とても高いところにあっても」 in bold on one line, and on the next line write 「水はどちらにも流れない」 in bold.

The right frame: exactly one power line crosses this frame, one thick, straight, horizontal dark brown line from the left side of the frame to the right side, at half of the frame's height. There is no ground, no mountain, no pole, no insulator and no other line in this frame; everything else in the frame is plain cream sky. In the middle of the frame, exactly one small round bird sits on top of this power line, facing the viewer, about one quarter of the frame's width wide, upright, with its wings folded against its body, looking calm. Its two small dark brown feet stand side by side on the same power line, a short distance apart, both gripping that one line. The bird touches nothing else. There are no arrows and no arrowheads anywhere in this frame, neither on the line nor on the bird.

Labels in the right frame, each with one thin straight dark brown leader line: above the line near the left side of the frame, write 「電線」, with a leader line that ends on the power line. Below the line, centered in the frame, write 「足と足のあいだの」 on one line and 「電気の高さの差は、とても小さい」 on the next line, with one leader line that goes straight up and ends on the power line exactly at the middle point between the bird's two feet. Below the right frame, centered on it, write 「電気の高さがどんなに高くても」 in bold on one line, and on the next line write 「電線の上は、どこもほぼ同じ」 in bold.

Keep a clear empty margin above the title, below the bottom texts and at the left and right edges, about one twentieth of the image height, so that no text, frame, mountain or bird touches or is cut off by the edges. The mountain, the pond and the bird stay completely inside their frames. Labels must not overlap the mountain, the pond, the bird or the power line, except for the thin leader lines.

Flat, warm, friendly children's educational illustration in the style of a Japanese picture book for elementary school children. Simple flat shapes with soft rounded corners and clean vector-like lines with a dark brown outline (#483628). No photorealism. Circles must be truly round, straight lines must be truly straight, and all sizes, lengths and positions must keep exactly the proportions given in this prompt. Use only these colors: cream background (#fbf3e4), terracotta orange (#e08454) with its shadow tone (#bf673c), deep teal (#3a6960) with its light tone (#92b5ab), and dark brown (#483628) for outlines and text. Do not introduce any other colors such as yellow, gold, white, light blue, sky blue, blue, gray, black, green, red, pink or purple, and do not use gradients, glows, sparkles, soft shading or transparency that create new colors. The color codes are instructions for you only; never write color codes into the image, and never write any letters or numbers other than the text that is explicitly allowed at the end of this prompt. The colors have fixed meanings in this picture. The sky and the air are always plain cream. A power line, only where this prompt asks for one, is always one thick, straight, dark brown line, drawn as one single line: never doubled, never as two parallel lines, never with a shadow line beside it and never as a bundle of cables. A utility pole, only where this prompt asks for one, is a straight vertical post of flat light teal (#92b5ab) with a dark brown outline, with no crossarms, no transformers, no lamps, no steps and no cables on it. An insulator, only where this prompt asks for one, is a small cream stack of three rounded discs with a dark brown outline that stands on the flat top of a pole and holds the power line on its top, so that the power line never touches the pole itself. Water, only where this prompt asks for it, is flat light teal with a dark brown outline. Ground and floors are flat shadow tone (#bf673c) with a dark brown top edge. Every flow, whether of water or of electricity, is shown only by deep teal (#3a6960) arrows with a thin cream border, and only where this prompt asks for them. Small birds, only where this prompt asks for them, are simple and round like sparrows, with a flat terracotta orange body, a cream belly, a small shadow-tone beak, small dark brown feet and small dark brown dot eyes. Large birds, only where this prompt asks for them, look like a hawk or an eagle, with flat shadow-tone wings and body, a cream head, a small dark brown beak, dark brown feet and small dark brown dot eyes. All birds look calm and natural, like real birds drawn simply: they do not smile, talk, wear clothes or make faces. Nothing in the picture shows pain or harm: no sparks, no lightning bolts, no zigzag electricity symbols, no flashes, no glowing lines, no fire, no smoke, no burn marks, no loose or falling feathers, no fallen, hurt or frightened birds, no X-shaped eyes, no tears, no sweat drops, no skulls, no warning signs and no danger marks. Do not draw any people, children, hands, human faces or human bodies anywhere in the image, and do not draw ladders, kites, kite strings, fishing rods, balloons, drones, trees, buildings, houses, cars, roads, street lights, transformers, bird nests, wire hangers, clouds, the Sun, the Moon, rain, snow, thermometers, meters, rulers, measuring scales, logos, maps, flags, or anything else that this prompt does not ask for. The mood is calm, gentle and quiet, suitable for children. In this image, there are no arrows or arrowheads of any kind, no poles, no insulators, no slide, no valley, no channel and no large birds; the only mountain, the only ground and the only water are in the left frame, and the only water is the one flat pond on top of the mountain; the only power line is the one line in the right frame, and the only bird is the one small bird sitting on it.

All Japanese text must be crisp, correctly formed characters in dark brown, large enough for children to read. The only text allowed in the image is these Japanese words and sentences, each written exactly once: 「1本の電線の上は、ほとんど平ら」「山の上の平らな池」「電線にとまった鳥」「池の中は平ら」「とても高いところにあっても」「水はどちらにも流れない」「電線」「足と足のあいだの」「電気の高さの差は、とても小さい」「電気の高さがどんなに高くても」「電線の上は、どこもほぼ同じ」. The only number allowed is the single numeral one at the start of the title 1本の電線の上は、ほとんど平ら; it must clearly be the numeral one, not the letter I or l and not a kanji. Do not draw any other numbers, voltages, units, the letter V, other text, letters, English words, bird names, mountain names, the words 安全, 大丈夫, 危険, 抵抗, 谷 or 水路, symbols used as text or color codes anywhere in the image. The leader lines and the frames are drawn shapes, not text.
```

**生成後の確認ポイント**:
- **池の水が流れ出ていないか(最重要)**: 池の水面が水平で、池が山のてっぺんのくぼみに収まっているか。滝・川・小川・あふれる水・斜面の水・しずくが1つでもあれば不採用
  (本文62行目「水はどちらにも流れていきません」と正反対)。池が斜めに傾いている・山の斜面の途中にある・山のてっぺんからはみ出している、も不採用。
- **矢印が1本も無いか(最重要)**: 左右のコマにも、コマのあいだにも、矢印・矢じり・「=」の記号が無いか。ディープティールの形が描かれていたら拡大して確かめる。
- **右のコマの電線の本数と足の位置(最重要)**: 右のコマの電線が**1本だけ**か(平行な2本・影の線・束になっていないか)。小鳥の**両足が同じ1本の電線の上**にあるか(宙に浮いている・ぶら下がっている、は不採用)。
  下記チェックリストの測定コマンドで、右のコマの横に長い線の本数を数える。
- **右のコマに余計なものが無いか(最重要)**: 山・地面・電柱・がいし・2羽目の鳥・大きな鳥が描かれていないか(「電気の高さ」を物の高さと取り違えさせないため)。
  右のコマに「流れない」の文字が入っていないか(本文84行目と食い違う)。
- ラベルの対応: 「池の中は平ら」→池の水面、「電線」→右のコマの線、「足と足のあいだの/電気の高さの差は、とても小さい」→2本の足のあいだの電線。
  「とても高いところにあっても/水はどちらにも流れない」が左のコマの下、「電気の高さがどんなに高くても/電線の上は、どこもほぼ同じ」が右のコマの下にあるか(左右が逆なら不採用)。
  見出し「山の上の平らな池」が左、「電線にとまった鳥」が右のコマの上にあるか。
- 文字(1本の電線の上は、ほとんど平ら/山の上の平らな池/電線にとまった鳥/池の中は平ら/とても高いところにあっても/水はどちらにも流れない/電線/足と足のあいだの/電気の高さの差は、とても小さい/電気の高さがどんなに高くても/電線の上は、どこもほぼ同じ)が崩れていないか
  (「電」が「雷」に、「線」が「綿」「緑」に、「池」が「地」「他」に、「平」が「半」「干」に、「鳥」が「烏」「島」に、「差」が「着」「羊」に、「足」が「是」に化けていないか、
  「とまった」の小さい「っ」、「ほとんど」「どちら」「どんなに」「どこも」「ほぼ」の濁点・半濁点、「1」が「I」「l」「一」に化けていないかに注意)、端で切れていないか。
  題の「1」以外の数字・英字・「V」・色コード・鳥や山の名前・「谷」「水路」の文字が紛れ込んでいないか。
- 配色: 山がテラコッタ(緑・茶色・灰色になっていないか。山は緑に描かれやすい)、池が淡ティール(水色・青になっていないか)、山のてっぺんに白い雪が無いか、地面が陰影色、小鳥がテラコッタ、電線がダークブラウンか。
- 人物・はしご・たこ・釣りざお・木・草・家・雲・太陽・電柱・巣が描かれていないか。鳥が落ち着いた様子か(笑顔・服・×の目・火花・稲妻が無いか)。
- **池の水の流れ出し・矢印・右のコマの余計なもの・電線の本数のどれかが再生成でも直らない場合は、図全体を PIL で作図し直す**
  (枠=角丸の四角、地面=長方形、山=多角形〈台形〉、池=山のてっぺんのくぼみに合わせた多角形で上の辺を水平に、電線=太い直線、小鳥=体の楕円+おなかの楕円+目の点+足の短い線で、座標計算で正確に描ける。
  文字は IPAゴシックで描く。IPAGothic に「電」「線」「池」「平」「山」「差」「鳥」「足」「高」のグリフがあることは `fc-list ':charset=…'` で確認済み〈2026-12-23〉)。
  余計な矢印・滝・川だけの誤りは、その部分を背景の色(空はクリーム、山はテラコッタ、地面は陰影色)で塗りつぶす。文字だけの崩れは、その部分をクリームで塗りつぶして IPAゴシックで書き直す。

---

## 生成後のチェックリスト

- [ ] サイズ: カバーは **1280×670px**、解説イラスト1・2・3は **1200×900px**(4:3)に合わせる。生成画像のサイズを先に確かめる:
  ```bash
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('covers/densen-no-tori.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/densen-no-tori-01.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/densen-no-tori-02.png').size)"
  /usr/bin/python3 -c "from PIL import Image;print(Image.open('illustrations/densen-no-tori-03.png').size)"
  ```
  (この環境では `python3` が `/usr/local/bin/python3` を指し、PIL の読み込みで `ImportError: cannot import name '_imaging'` になる。2026-12-22 にも同じエラーを確認済み。`/usr/bin/python3` で実行する)
- [ ] **拡大か縮小かを取り違えない**: 生成画像が目標より**小さければ拡大**、**大きければ縮小**する。過去の Gemini の解説イラストは **1152×864** で出力されており、
  これを1200×900にするのは**拡大**(倍率およそ1.04)。カバーは過去に1280×670ちょうどで出力された例がある(その場合はサイズ変更なし)。
  下のコマンドは、比がずれていれば中央を基準に上下か左右を少しだけ切り落として比を合わせ、拡大・縮小のどちらをしたかを表示する
  (霜柱の記事のプロンプト集で、1152×864 → 1200×900 で「拡大」、1344×768 → 切り落として1344×704 → 1280×670 で「縮小」、1280×670 → 「サイズ変更なし」と出ることを、合成した画像で確認済みのコマンドと同じもの)。
  引き伸ばす(縦横を別々の倍率にする)と、すべり台の坂・電柱・鳥・山の形がゆがむので使わない。
  **切り落としが大きくなる場合(切り落とす幅か高さが元の1割を超える場合。正方形で出力された等)はリサイズせずに再生成する**(タイトル・ラベル・コマが切れるため)。
  コマンドの引数は「元の画像・保存先・幅・高さ」。上書きする前に元の画像を残しておく。
  コマンドは下のブロック(ヒアドキュメントの中身は行頭に空白を入れずにコピーすること。字下げがあると Python がエラーになる)。イラストは引数を `illustrations/densen-no-tori-01.png illustrations/densen-no-tori-01.png 1200 900` 等に変える(イラスト3は `illustrations/densen-no-tori-03.png illustrations/densen-no-tori-03.png 1200 900`)。

```bash
/usr/bin/python3 - covers/densen-no-tori.png covers/densen-no-tori.png 1280 670 <<'EOF'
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
  (この記事では、電気の矢印・稲妻が黄色、水・池が水色・青、がいし・山のてっぺんの雪が白、山が緑、電柱が灰色で描かれやすい。灰色はこの判定では拾えないので目視で確かめる。黄色の例外色はこの記事には無いので、黄色も検出対象)
  ```bash
  for f in covers/densen-no-tori.png illustrations/densen-no-tori-01.png illustrations/densen-no-tori-02.png illustrations/densen-no-tori-03.png; do /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');im.thumbnail((400,400));b=im.tobytes();px=[tuple(b[i:i+3]) for i in range(0,len(b),3)];n=len(px);f=lambda k:'%.2f%%'%(100*sum(1 for r,g,b in px if k(r,g,b))/n);print(sys.argv[1],'緑',f(lambda r,g,b:g>r+25 and g>b+15),'青',f(lambda r,g,b:b>g+8 and b>r+30),'白',f(lambda r,g,b:r>238 and g>238 and b>238),'赤',f(lambda r,g,b:r>120 and g<0.4*r and b<0.5*r),'ピンク',f(lambda r,g,b:r>180 and b>0.55*r and b>g+15),'黄',f(lambda r,g,b:r>180 and g>150 and b<0.6*g))" $f; done
  ```
- [ ] **イラスト2の電線の本数の測定(最重要)**: 画像を横に3等分し(1つが1コマにあたる)、それぞれで「横に長い線」(ダークブラウン〈線の上のディープティールの矢じりも含める〉が、3等分した幅の4分の1以上つながっている行のまとまり)を数える。
  コマの枠の上の辺と下の辺も「横に長い線」として数えられるので、**合格の目安は 左のコマ=3本(枠の上・電線・枠の下)、まん中のコマ=4本(枠の上・上の電線・下の電線・枠の下)、右のコマ=4本(枠の上・電線・地面の上の線・枠の下)**。
  左のコマが4本以上なら、電線が2本に見えている(平行な線・影の線・線の下の矢印の列)ので、その y 座標のあたりを拡大して確かめる。
  2本の線がくっついて描かれると1本として数えられるので、「y=◯-◯」の幅(線の太さ)が、ほかのコマの電線よりはっきり太い(2倍ほど)場合も拡大して確かめる。
  コマが画像の3等分からずれて描かれた場合は、枠の辺が数えられないことがある。その場合は電線の本数だけを見る。
  合成した図で動作確認済み(元の大きさ1152×864の図、1200×900へ拡大した図、JPEGで画質を落とした図で、どれも左3本・まん中4本・右4本。
  左のコマに平行な2本目の線を足した図では、左が4本〈`y=423-429` と `y=447-452`〉になり見分けられることも確認済み)。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)

```bash
/usr/bin/python3 - illustrations/densen-no-tori-02.png <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size
P={'クリーム':(0xfb,0xf3,0xe4),'ティール':(0x3a,0x69,0x60),'線':(0x48,0x36,0x28),'淡ティール':(0x92,0xb5,0xab),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c)}
def nm(c):return min(P,key=lambda k:sum((a-b)**2 for a,b in zip(c,P[k])))
px=im.load()
dark=[[nm(px[x,y]) in ('線','ティール') for x in range(W)] for y in range(H)]
names=['左のコマ','まん中のコマ','右のコマ']
for i in range(3):
    a,b=W*i//3,W*(i+1)//3;need=(b-a)//4
    hit=[]
    for y in range(H*12//100,H*95//100):
        best=cur=miss=0
        for x in range(a,b):
            if dark[y][x]:cur+=1+miss;miss=0;best=max(best,cur)
            elif cur and miss<4:miss+=1
            else:cur=miss=0
        if best>=need:hit.append((y,best))
    groups=[]
    for y,l in hit:
        if groups and y-groups[-1][-1][0]<=3:groups[-1].append((y,l))
        else:groups.append([(y,l)])
    print('%s(x=%d-%d): 横に長い線 %d本'%(names[i],a,b,len(groups)),' / '.join('y=%d-%d(長さ最大%dpx)'%(g[0][0],g[-1][0],max(l for _,l in g)) for g in groups))
EOF
```
- [ ] **イラスト2の接触の拡大確認(最重要)**: 3コマをそれぞれ切り出して2倍に拡大した画像を作り、足と電線、翼の先と上の線・電柱、がいしと電柱・電線の接し方を目で確かめる。
  出力先は `/tmp/densen-02-frame1.png`(左)・`-frame2.png`(まん中)・`-frame3.png`(右)。合成した図で、3枚が作られることを確認済み。
  ```bash
  /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size;[im.crop((W*i//3,0,W*(i+1)//3,H)).resize((W*2//3,H*2),Image.LANCZOS).save(sys.argv[2]+'-frame%d.png'%(i+1)) for i in range(3)];print('ok')" illustrations/densen-no-tori-02.png /tmp/densen-02
  ```
- [ ] **イラスト3の右のコマの電線の本数の測定(最重要)**: 画像を左右に2等分し、右半分(右のコマにあたる)で「横に長い線」(ダークブラウンかディープティールが、半分の幅の4分の1以上つながっている行のまとまり)を数える。
  **合格の目安は3本(枠の上・電線・枠の下)**。4本以上なら、電線が2本に見えている(平行な線・影の線)か、右のコマに地面・山の線が描き足されているので、その y 座標のあたりを拡大して確かめる。
  2本の線がくっついて描かれると1本として数えられるので、電線の「y=◯-◯」の幅が枠の線よりはっきり太い(枠の線の3倍以上)場合も拡大して確かめる。
  コマが画像の2等分からずれて描かれた場合は、枠の辺が数えられないことがある。その場合は電線の本数だけを見る。左のコマ(山・池)は、山の上の辺・池の水面・地面の線の数え方が絵によって変わるので測らず、目で確かめる。
  合成した図で動作確認済み(2026-12-23。1200×900の図、1152×864に縮めた図、JPEGで画質を落とした図で、どれも3本〈1200×900の図では、枠の上 `y=150-154`・電線 `y=348-357`・枠の下 `y=551-555`〉。
  右のコマに平行な2本目の線を足した図では4本〈電線 `y=348-357` と `y=374-379`〉になり見分けられることも確認済み)。
  (ヒアドキュメントの中身は行頭に空白を入れずにコピーすること)

```bash
/usr/bin/python3 - illustrations/densen-no-tori-03.png <<'EOF'
import sys
from PIL import Image
im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size
P={'クリーム':(0xfb,0xf3,0xe4),'ティール':(0x3a,0x69,0x60),'線':(0x48,0x36,0x28),'淡ティール':(0x92,0xb5,0xab),'テラコッタ':(0xe0,0x84,0x54),'陰影':(0xbf,0x67,0x3c)}
def nm(c):return min(P,key=lambda k:sum((a-b)**2 for a,b in zip(c,P[k])))
px=im.load()
a,b=W//2,W;need=(b-a)//4
hit=[]
for y in range(H*12//100,H*95//100):
    best=cur=miss=0
    for x in range(a,b):
        if nm(px[x,y]) in ('線','ティール'):cur+=1+miss;miss=0;best=max(best,cur)
        elif cur and miss<4:miss+=1
        else:cur=miss=0
    if best>=need:hit.append((y,best))
groups=[]
for y,l in hit:
    if groups and y-groups[-1][-1][0]<=3:groups[-1].append((y,l))
    else:groups.append([(y,l)])
print('右のコマ(x=%d-%d): 横に長い線 %d本'%(a,b,len(groups)),' / '.join('y=%d-%d(長さ最大%dpx)'%(g[0][0],g[-1][0],max(l for _,l in g)) for g in groups))
EOF
```
- [ ] **イラスト3の拡大確認(最重要)**: 左右のコマを切り出して2倍に拡大した画像を作り、池の水面が水平で山のくぼみに収まっているか(滝・川・しずくが無いか)、小鳥の両足が1本の電線の上にあるか、矢印が無いかを目で確かめる。
  出力先は `/tmp/densen-03-left.png`(左)・`/tmp/densen-03-right.png`(右)。合成した図で、2枚が作られることを確認済み。
  ```bash
  /usr/bin/python3 -c "import sys;from PIL import Image;im=Image.open(sys.argv[1]).convert('RGB');W,H=im.size;[im.crop((W*i//2,0,W*(i+1)//2,H)).resize((W,H*2),Image.LANCZOS).save(sys.argv[2]+s+'.png') for i,s in enumerate(('-left','-right'))];print('ok')" illustrations/densen-no-tori-03.png /tmp/densen-03
  ```
- [ ] 日本語テキスト(タイトル・ラベル・キャプションとも)が崩れていないか拡大して確認(「電」が「雷」に、「鳥」が「烏」「島」に、「線」「感」「危」「翼」「柱」「圧」「位」「差」「床」「池」「平」「足」の字形、
  「カギ」「ギ」「がいし」「ほんのわずか」「すべり台」「ほとんど」「どちら」「どんなに」「ほぼ」の濁点・半濁点、小さい「っ」、かぎかっこの欠落、「=」の欠落、「1」の形)
- [ ] カバーのタイトルが確定タイトルと一字一句一致しているか確認(「電線にとまった鳥は、なぜ感電しないの? カギは足ではなく「電気の高さ」、人がさわると危ないわけ」・47字〈空白除き46字〉。かぎかっこ1組。数字なし)
- [ ] カバーのタイトルが指定の5行(代案なら6行)で、上端・左端・右のパネルに接していないか、電柱・電線・小鳥がパネルからはみ出していないか確認
- [ ] プロンプトの指示文(英語の文・見出し語・色コード・「power line」「insulator」等の英単語)が画像に描き込まれていないか確認(以前「STAGE 1/2/3」の描き込みがあったため)
- [ ] **カバー・イラスト2: 電線の本数が指定どおりか(カバー1本、イラスト2は左1本・まん中2本・右1本)。小鳥・大きな鳥の両足が同じ1本の線の上か(最重要)**
- [ ] **カバー・イラスト2の右のコマ: がいしが電柱のてっぺんと電線のあいだにあり、電線が電柱に直接ふれていないか(最重要)**
- [ ] **イラスト2: 翼の先が上の線(まん中)・電柱そのもの(右)にすき間なくふれているか。矢印の道筋が足→体→翼の先→(電柱)で、がいしを通っていないか。左の小鳥の体に細い矢印が1本あるか(最重要)**
- [ ] **イラスト3: 山の上の池の水面が水平で、滝・川・あふれる水が無いか。矢印が1本も無いか。右のコマが電線1本と小鳥1羽だけ(山・地面・電柱なし)で、両足が同じ1本の線の上か。右のコマに「流れない」の文字が無いか(最重要)**
- [ ] **イラスト1: 水と矢印が上から下へだけ流れ、右のコマに矢印が無いか。下の帯の「電位=電気の高さ」「電圧=高さの差」「電流=電気の流れ」の対応と、左右のキャプションが正しいか(最重要)**
- [ ] 崩れが再生成でも直らない場合は、PIL で直す・作図し直す(イラスト1は図全体、イラスト2は電線・がいし・矢印の部分〈足と翼の接触は再生成を優先し、だめなら図全体〉、イラスト3は図全体〈滝・余計な矢印だけなら背景の色で塗りつぶし〉、カバーはパネルの中の電柱・電線・がいしか、タイトルの焼き込みか色の置き換え。文字だけの崩れは IPAゴシックで書き直し)
- [ ] **全画像共通: 人物・手・顔・はしご・たこ・たこの糸・釣りざお・風船・ドローン・木・建物が描かれていないか(人がまねをしたくなる絵にしない。最重要)**
- [ ] 全画像共通: 火花・稲妻マーク・煙・焦げ・×の目・苦しむ鳥・落ちる鳥・羽が散る・注意の看板・どくろなど、怖い表現が無いか。鳥に笑顔・服などのキャラクター化が無いか
- [ ] 全画像共通: 配色がブランドパレット6色(クリーム・テラコッタ・テラコッタ陰影・ディープティール・淡ティール・ダークブラウン)の範囲内か。
  黄色・金色(電気の矢印・稲妻)、水色・青(水)、白(がいし)、灰色(電柱)、緑が使われていないか(この記事では黄色の例外色を使わない)
- [ ] 全画像共通: 腕金(横木)・変圧器・街灯・ケーブルの束・巣・針金ハンガー・雲・太陽・(イラスト3の山の)木・草・雪・家など、指定していないものが無いか
- [ ] 本文にない具体的な数値・固有名詞(6,600ボルト・6600V・100V・200V・V・2020年・メーターの目盛り・ハーバード大学・イリノイ大学・USGS・魚類野生生物局・環境省・東京電力・九州電力・京都駅・
  オジロワシ・ワシ・タカ・スズメ・カラス・抵抗・送電線・配電線・危険・安全・大丈夫等)が画像内に紛れ込んでいないか確認(イラスト2の見出し「1本の電線に両足」の「1」と、イラスト3の題「1本の電線の上は、ほとんど平ら」の「1」は除く)
- [ ] プロフィールアイコンは既存の `profile/icon.png` をそのまま使い、作り直していないか確認

保存先の目安: `covers/densen-no-tori.png` /
`illustrations/densen-no-tori-01.png`(水のたとえ。左=すべり台を水が流れ下りる、右=平らな床で水がとどまる。下に電位・電圧・電流の対応)/
`illustrations/densen-no-tori-02.png`(3コマのくらべ。左=1本の電線に両足の小鳥〈体に流れる電気はほんのわずか〉、まん中=翼の先が別の電線に、右=翼の先が電柱に〈がいしも描く〉)/
`illustrations/densen-no-tori-03.png`(山の上の平らな池のたとえ。左=高い山の上の平らな池〈水はどちらにも流れない〉、右=1本の電線にとまった小鳥〈電気の高さはどこもほぼ同じ。足と足のあいだの差はとても小さい〉。矢印なし)

生成後、本文中の📎マーカーに対応するファイルパスが一致していることを確認してください(マーカー自体を
実画像への記法に差し替えるのは `note-formatter` の担当です):
- `illustrations/densen-no-tori-01.png` … `articles/densen-no-tori.md` 44行目の📎(「電気は「高さの差」があると流れる」節の末尾、「差がなければ、電気は流れようとしません。ここが、鳥のなぞをとくカギになります。」の直後)
- `illustrations/densen-no-tori-03.png` … `articles/densen-no-tori.md` 64行目の📎(「1本の電線の上は、ほとんど平ら」節の末尾、「池はとても高いところにあります。けれども池の中は平らなので、水はどちらにも流れていきませんよね。」の直後。イラスト1と2のあいだ)
- `illustrations/densen-no-tori-02.png` … `articles/densen-no-tori.md` 98行目の📎(「2か所にふれると、通り道ができてしまう」節の、「このとき鳥の体は、高い池と低い谷をつなぐ水路のようになります。体の中を、電気がいきおいよく流れてしまうのです。」の直後)
