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

なぜかエラーになるけどこんな感じのはず。

1. `npm install`する
2. `typings install`する
3. `gulp build`する


### デバッグ

元の`botauth`モジュールと差し替える。`package.json`の`botauth`の設定を、`git clone`したローカルリポジトリのパスに書き換えるだけ。

http://liberty-technology.biz/PublicItems/npm/package.json.html

なお、`botauth`を修正した場合に、`npm install`し直す必要はない。


### リリース

T.B.D.


### 使い方

実際に運用する際は、`package.json`の`botauth`の設定をGitHub上のリポジトリのURLにしておく。

https://qiita.com/DQNEO/items/28535b17ca263a0d2b71
