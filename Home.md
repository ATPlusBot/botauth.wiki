開発者向けの説明。


### 事前準備

typescriptで書かれているため色々と準備が必要。
必要なnpmモジュールをglobalでインストールしておく。

```
> npm install --global gulp-cli
> npm install --global typings
```

バージョンが分からない。
他にも何か要るかも。


### ビルド

多分こんな感じのはず。

1. `npm install`する
2. `typings install`する
3. `gulp build`する

そもそもtypingsがDEPRECATEDでnode.jsのv6.0.0までしか対応してない？


### デバッグ

fork元のbotauthモジュールと差し替える。`package.json`のbotauthの設定を、`git clone`したローカルリポジトリのパスに書き換えるだけ。

http://liberty-technology.biz/PublicItems/npm/package.json.html

なお、botauthを修正した場合に、`npm install`し直す必要はない。


### リリース

T.B.D.


### 使い方

実際に運用する際は、`package.json`のbotauthの設定をGitHub上のリポジトリのURLにしておく。

https://qiita.com/DQNEO/items/28535b17ca263a0d2b71
