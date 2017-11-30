本リポジトリはbotauthにscopeの設定機能を追加したもの。scopeの詳細に関しては以下のドキュメントを参照のこと。

https://developer.microsoft.com/en-us/graph/docs/concepts/permissions_reference


### 使い方

`package.json`のbotauthの設定を以下のように記述する。

```
"dependencies": {
    "botauth": "git+https://github.com/ATPlusBot/botauth#master",
    /* いろんなモジュール */
}
```

BotAuthenticatorの初期化時に、scopeの設定を渡す。

```
const botAuthenticator = new botauth.BotAuthenticator(server, bot, {
	secret: 'something secret',
	baseUrl: botURL,
	scope: [
		'openid',
		'profile',
		'offline_access',
		'https://outlook.office.com/Mail.Read'
	]
});
```

ローカルでテストする場合は`npm install`、azure上で行う場合はデプロイするだけで自動でインストールされる。


### 開発環境構築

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

でもエラーが出る。
そもそもtypingsがDEPRECATEDでnode.jsのv6.0.0までしか対応してない？


### デバッグ

fork元のbotauthモジュールと差し替える。`package.json`のbotauthの設定を、`git clone`したローカルリポジトリのパスに書き換えるだけ。

http://liberty-technology.biz/PublicItems/npm/package.json.html

なお、botauthを修正した場合に、`npm install`し直す必要はない。


### リリース

T.B.D.
