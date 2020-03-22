## 本番へのデプロイ方法

(200312 fussy113記述)

- [リポジトリのプルリク一覧ページ](https://github.com/code4nagoya/covid19/pulls)開きます。
- 右上部分にある緑の`New Pull Request`ボタンをクリックします。

![](https://i.imgur.com/2dzLjKj.png)

- どのリポジトリのどのブランチをどのリポジトリのどのブランチにマージしますか?という感じの画面出てくるので、下記のように選択します。
    - base repository: code4nagoya/covid19
    - base: master
    - head repository: code4nagoya/covid19
    - compare: development
※ base repositoryがデフォルトだと、東京都本家にプルリクが飛んでしまうので要注意！

![](https://i.imgur.com/hGpe7XG.png)

- 選択したら、`Create Pull Request`ボタンをクリックします。

![](https://i.imgur.com/2Bledy7.png)

- プルリク作成の画面に行くので、タイトル、概要を記入します。
    - タイトルはいつのリリース分なのか
    - 概要は何をリリースするのかを書けると幸せになれそう

![](https://i.imgur.com/3JFIuBP.png)

- `Create Pull Request`をクリックして、プルリクを作成
- マージすればmasterが更新され、自動で本番にデプロイされます。

※ 本番デプロイは世に公開することなので大きな責任が伴うのを忘れずに。
※ 本家ではおそらく関さんが基本はmasterへのプルリクの作成、マージをしているので、本番デプロイ者は絞っても良いかと思います。