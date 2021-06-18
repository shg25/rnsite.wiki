# インストール

## Heroku CLI
```
$ brew install heroku/brew/heroku
```

## Heroku CLI のオートコンプリート
```
$ heroku autocomplete
$ printf "$(heroku autocomplete:script bash)" >> ~/.bashrc; source ~/.bashrc
```


# 準備

## ログイン
```
$ heroku login
```

## アプリ作成
```
$ heroku create
```


# 設定ファイル

## Procfile
```
web: gunicorn [プロジェクト名].wsgi
```

## requirements.txt
アプリの依存関係を宣言
```
```
→デプロイ時にHerokuで`pip install -r`が実行されてインストールされる

### ローカルで実行可能
ついでにlistで確認
```
$ pip3 install -r requirements.txt
$ pip3 list
```

# 基本操作

## デプロイ
```
$ git push heroku main
```

## 'dyno'の数を確認
```
$ heroku ps
```

## 'dyno'の数を1にする
* 0にするとサイトアクセスしてもエラーになる
* 2以上は有料
```
$ heroku ps:scale web=1
```

## Webサイトを開く
```
$ heroku open
```

## ログを表示する（`Control+C`で停止）
```
$ heroku logs --tail
```


# Issue

* [Herokuへのデプロイを試す #19](https://github.com/shg25/rnsite/issues/19)
* HerokuでAccount Verificationする #23
* デプロイ時の python manage.py collectstatic --noinput を把握する #26
* Heroku上でユーザー作成 #27
* 開発環境を理解する #30
* ドメインを指定する #29
* HTTPSにする #28