## data.jsonの更新方法

(200312 fussy113記述)

excel -> data.jsonへの整形をphpを使って書いてます。
phpの実行環境に関してはDockerの用意をしてあります。(多分今の所名古屋だけです。)

Dockerのインストール方法はこちら
[Mac](https://qiita.com/kurkuru/items/127fa99ef5b2f0288b81)
[Windows](https://ops.jig-saw.com/tech-cate/docker-for-windows-install)
[ubuntu](https://qiita.com/tkyonezu/items/0f6da57eb2d823d2611d)
[centos](https://qiita.com/ymasaoka/items/b6c3ffea060bcd237478)

もちろんlocal上でphp、composerが動く環境ある方はdockerで無くても実行可能です。

### 手順

- はじめに、県が公開しているPDFのデータを、手動でexcelファイルに打ち込んでいきます。

 [愛知県新型コロナウイルス感染症対策サイト](https://www.pref.aichi.jp/site/covid19-aichi/)で公開されている[県内発生事例一覧](https://www.pref.aichi.jp/uploaded/attachment/327109.pdf)を参考にしています。

- [ドライブ](https://drive.google.com/drive/u/0/folders/1VjPRWhY41pnZPYn9aUMLbvGWlIPrYO0K)からexcelファイルをローカルにDLします。

![](https://i.imgur.com/pDH1HEj.png)

- excelのファイル名を`patients.xlsx`に変更し、プロジェクトの`tool/downloads/`に格納します。
- プロジェクトのホームディレクトリ(.githubとかが置いてあるところ)で下記のコマンドを実行します。

※ ${プロジェクトの絶対バス}の部分は各自で置き換えてください

```bash
$ docker build -f ./Dockerfile_php -t convert-php .
$ docker run --rm -it -v '${プロジェクトの絶対パス}:/app' convert-php
```

- これで`tool/convert.php`が実行され、data.jsonが更新されます。
- 更新されたdata.jsonはGitHubにあげて、developmentにマージします。