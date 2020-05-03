## データの更新方法

written by @amay077 at 2020.5.3

現在、データの反映は下図の通り半自動化されていますが、一部のデータは愛知県HPから Google スプレッドシートへの転記が必要です。

![image-20200503203838035](UPDATE_DATA_20200503.assets/image-20200503203838035.png)

### データの種類

1. 感染者一覧 → 自動で適用されるため作業不要
2. 遺伝子検査件数 → 愛知県HP の内容を Google スプレッドシート に転記
3. 感染症発生状況 → 愛知県HP の内容を Google スプレッドシート に転記

2 と 3 について、手動の転記作業が必要です。

感染者一覧および Google スプレッドシートに転記された 遺伝子検査件数 と 感染症発生状況 は、GitHub Actions により、毎日9時/13時/18時 に本システムへ取り込む Pull Request が送信されます。

----

### 遺伝子検査件数の転記方法

* 転記元1: [愛知県内の感染者・遺伝子検査件数 - 愛知県](https://www.pref.aichi.jp/site/covid19-aichi/kansensya-kensa.html) の「3．愛知県内の検査件数」の表![image-20200503203910668](UPDATE_DATA_20200503.assets/image-20200503203910668.png)
* 転記元2: [愛知県知事の Twitter](https://twitter.com/ohmura_hideaki) でつぶやかれる検査件数の画像（[例](https://twitter.com/ohmura_hideaki/status/1256162435515334657)）

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓

* 転記先: [Google スプレッドシート - inspections_summary](https://docs.google.com/spreadsheets/d/1ivROd_s3AmvY480XKEZR_COAlx08gOGxZYRYubxghP0/edit#gid=0) の「シート1」シート![image-20200503204042085](UPDATE_DATA_20200503.assets/image-20200503204042085.png)

1. 転記元1:愛知県HPの表に新たに追加された日のデータをスプレッドシートの最終行に転記する ※1
2. 休祝日など愛知県HPが更新されない場合は、転記元2:愛知県知事のTwitterを探すと公開されている場合があるので、それをスプレッドシートの最終行に転記する。この場合、備考列に「出典:県知事Twitterより」を追記する。 ※2
3. 愛知県HPの表の過去日付が週次に合算されたら、それをスプレッドシートに適用する
4. 検査件数、陽性者数の計と、スプレッドシートシートの同列の合計が一致するか確認する（時間があれば。稀に愛知県HPが間違っていることもあるので要注意）
5. 更新したら、Slack ※3 の「#データ_お知らせ」チャンネルで「inspections_summary を○月○日○時現在 のデータで更新しました。」と報告お願いします。

----

### 感染症発生状況の転記方法

* 転記元1: [愛知県内の感染者・遺伝子検査件数 - 愛知県](https://www.pref.aichi.jp/site/covid19-aichi/) の【愛知県の感染症発生状況】の画像表![image-20200503204245398](UPDATE_DATA_20200503.assets/image-20200503204245398.png)
* 転記元2: [愛知県知事の Twitter](https://twitter.com/ohmura_hideaki) でつぶやかれる感染症発生状況の画像（[例](https://twitter.com/ohmura_hideaki/status/1256466093582897153)）

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓

* 転記先: [Google スプレッドシート - main_summary](https://docs.google.com/spreadsheets/d/1DdluQBSQSiACG1CaIg4K3K-HVeGGThyecRHSA84lL6I/edit#gid=1019512361) の「履歴」シート![image-20200503204309320](UPDATE_DATA_20200503.assets/image-20200503204309320.png)

1. 転記元1:愛知県HPの画像表が更新された日のデータ（画像の最上位表のみ）をスプレッドシートの最終行に転記する ※1
2. 画像の最下段にある注記(※1～)を備考列に転記する![image-20200503204342270](UPDATE_DATA_20200503.assets/image-20200503204342270.png)
3. 休祝日など愛知県HPが更新されない場合は、転記元2:愛知県知事のTwitterを探すと公開されている場合があるので、それをスプレッドシートの最終行に転記する。この場合、備考列に「出典:県知事Twitterより」を追記する。 ※2
4. 更新したら、Slack ※3 の「#データ_お知らせ」チャンネルで「main_summary を○月○日○時現在 のデータで更新しました。」と報告お願いします。

----

- ※1 Google スプレッドシートは複数人同時に編集可能ですが、基本的には「早い者勝ち」です。
- ※2 データソースの優先度は転記元1 → 2 の順です。2 を転記した後に 1 が公開された事に気づいたなら、スプレッドシートを書き換えてください。
- ※3 Slack への参加は [貢献の仕方](https://github.com/code4nagoya/covid19/blob/development/.github/CONTRIBUTING.md#%E3%82%B3%E3%83%9F%E3%83%A5%E3%83%8B%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%8F%82%E5%8A%A0%E6%96%B9%E6%B3%95) より。スプレッドシートの編集権限が無い場合も、こちらからリクエストしてください。