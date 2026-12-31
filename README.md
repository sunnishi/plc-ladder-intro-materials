# 『ラダー図で学ぶ PLCプログラミング入門』読者用教材

**[ブラウザで実習を始める](https://sunnishi.github.io/plc-ladder-intro-materials/)**　／　[第2版の訂正と補足](https://sunnishi.github.io/plc-ladder-intro-materials/corrections.html)　／　[記入用紙を印刷する（PDF・9ページ）](https://sunnishi.github.io/plc-ladder-intro-materials/worksheets.pdf)

起動ボタンと停止ボタンを同時に押して、停止ボタンだけを離すと、運転出力Y0は1に戻りますか？　まずは実習1で、同じ入力を二つの回路に与えてみてください。PLCや開発ソフトの準備は要りません。

## 初めての方へ

1. 「次の操作」で場面を進め、結果が出る前に0か1かを予想します。
2. 予想と違ったら「一つ戻る」で前の回の値を確認します。太い線をたどり、どの接点が結果を変えたのかを探します。
3. 「自分で試す」で入力を一つ変えてみましょう。実習は全部で14題、96場面です。

| 確かめたいこと | 実習 |
| --- | --- |
| 自己保持と再起動 | [1　停止ボタンだけ離すとどうなる？](https://sunnishi.github.io/plc-ladder-intro-materials/#1) |
| 検査の判定と計数の違い | [9　OKとNGをいつ数えるか](https://sunnishi.github.io/plc-ladder-intro-materials/#9) |
| 検査の返事と部品の移動が重なったとき | [11　部品が消えた回にOKが来る](https://sunnishi.github.io/plc-ladder-intro-materials/#11) |
| 仕分け台の確認ボタン | [14　部品を取る前に確認を押したら](https://sunnishi.github.io/plc-ladder-intro-materials/#14) |

## お手元の本で、どのページを開く？

実習画面の上に、紙のページ番号を4通り載せています。電子版では、同じ行の図番号で探してください。

| 本の見分け方 | 実習1で開くページ |
|---|---|
| 巻頭に「基礎編　工場の機械と電気」があり、第1章が30ページから始まる292ページ版 | 76・81 |
| 巻頭に「基礎編　工場の機械と電気」があり、第1章が53ページから始まる300ページ版 | 98・103 |
| 基礎編がなく、各章の前に扉ページがある252ページ版 | 54・59 |
| 図5-11が49ページにある223ページ版 | 49・54 |

記入用紙の9枚目にも、工程の期限や仕分け台の設計を確認できるページを載せました。

## 第2版のうち、訂正と補足の対象になる本

紙の53ページが図5-12、163ページが図16-2の本をお持ちの方は、[訂正と補足（PDF・5ページ）](https://sunnishi.github.io/plc-ladder-intro-materials/corrections.pdf)をご覧ください。第5・6章でボタンを離した直後の図を訂正し、第16章で検査結果を受け取る条件を補足しています。

## オフラインで使うには

[教材一式（ZIP）](https://github.com/sunnishi/plc-ladder-intro-materials/releases/download/v2.0.4/plc-ladder-intro-materials-v2.0.4.zip)を展開し、ファイルを同じフォルダーに置いたまま `index.html` をブラウザで開きます。実習にはJavaScriptを使用します。[以前の自己保持の実習（v1.0.0）](https://github.com/sunnishi/plc-ladder-intro-materials/releases/tag/v1.0.0)も引き続き利用できます。

実習では1回を10 msとした学習用モデルを使います。実機には接続しません。実設備の安全回路の設計や安全性の判断には使用できません。

[書籍の紹介ページ](https://www.amazon.co.jp/dp/B0HRRJFGCT)　著者　西城戸 亮
