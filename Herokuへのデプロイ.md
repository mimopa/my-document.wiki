# アプリをHerokuへデプロイする手順(Node.js版)  

## Herokuへのアカウント登録
1. HerokuのWebサイトにアクセス
https://www.heroku.com/home
2. 「Sign up」をクリック
3. 新規アカウント情報を入力して「Create Free Account」をクリック
4. 確認メールの中の確認リンクにアクセス
5. パスワードを入力して「Set password and log in」をクリック
6. Welcome画面が表示されるので「Click here to proceed as <メールアドレス>」のリンクをクリック

## Heroku Toolbelt(CLI)のインストール
1. 以下のページにアクセス
Heroku Toolbelt
https://toolbelt.heroku.com/
2. Heroku Toolbeltをダウンロード
3. Heroku Toolbeltをインストール
ダウンロードしたインストーラーを実行してHeroku Toolbeltをインストール
4. ターミナルでherokuコマンドのバージョンを確認
Heroku Toolbeltをインストールすると、herokuコマンドが追加されている
```
$ heroku --version
```
## アプリ作成とデプロイ
1. Gitリポジトリの作成
```
git init
```
2. .gitignoreファイルの作成
```.gitignore
npm-debug.log
node_module
```

3. Herokuにプログラム起動方法を教える設定ファイル作成
```Procfile
web: node index.js
```
※「web」は死活監視されるなどの特別な意味を持つ

4. Heroku CLIを使ってHerokuにログイン
```
$ heroku login
Enter your Heroku credentials.
Email: あなたのEmail
Password (typing will be hidden): 
Logged in as あなたのEmail
```
5. 続けてHeroku CLIでHeroku上にアプリケーションを作成
```
$ heroku apps:create あなたのアプリ名
Creating ? あなたのアプリ名... done
https://あなたのアプリ名.herokuapp.com/ | https://git.heroku.com/あなたのアプリ名.git
```

6. アプリ内で環境変数を取得する場合の設定(LINE Messenger APIを使う場合)
```
$ heroku config:set LINE_ACCESS_TOKEN=あなたのアクセストークン
$ heroku config:set LINE_CHANNEL_SECRET=あなたのChannel Secret
```
※Node.jsアプリ上では``process.env.LINE_ACCESS_TOKEN``で取得

7. アプリのHerokuへのデプロイ
```
$ git add .
$ git commit -m "First commit"
$ git push -u heroku master
// 途中出力省略
remote: Verifying deploy.... done.
To https://git.heroku.com/あなたのアプリ名.git
 * [new branch]      master -> master
```

8. アプリを取得する場合
```
$ git pull heroku master
```