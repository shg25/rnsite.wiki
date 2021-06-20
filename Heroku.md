# 準備

## Account Verification
* 機能によっては必要
* ここでクレジットカードを登録 → https://heroku.com/verify

## [Heroku CLI](https://devcenter.heroku.com/articles/getting-started-with-python#set-up)
```
$ brew install heroku/brew/heroku
```

## [ログイン](https://devcenter.heroku.com/articles/getting-started-with-python#set-up)
```
$ heroku login
```

## [アプリ作成](https://devcenter.heroku.com/articles/getting-started-with-python#deploy-the-app)
```
$ heroku create
```

## [Heroku CLI のオートコンプリート](https://devcenter.heroku.com/articles/heroku-cli-autocomplete)
* 省略可のはず
```
$ heroku autocomplete
$ printf "$(heroku autocomplete:script bash)" >> ~/.bashrc; source ~/.bashrc
```


# 設定ファイル

## [runtime.txt](https://devcenter.heroku.com/articles/python-runtimes)

```
python-3.9.4
```

## [Procfile](https://devcenter.heroku.com/articles/procfile)
* アプリを起動するために実行するコマンドを記述
```
web: gunicorn [プロジェクト名].wsgi
```

## [requirements.txt](https://devcenter.heroku.com/articles/getting-started-with-python#declare-app-dependencies)
* アプリの依存関係を宣言
* デプロイ時にHerokuで`pip install -r`が実行されてインストールされる

サンプル
```
dj-database-url==0.5.0
Django==3.1.3
django-heroku==0.3.1
django-widget-tweaks==1.4.8
gunicorn==20.1.0
pytz==2020.4
requests==2.25.0
```

### ローカルで実行可能
ついでにlistで確認
```
$ pip3 install -r requirements.txt
$ pip3 list
```



# 基本操作

## [デプロイ](https://devcenter.heroku.com/articles/getting-started-with-python#deploy-the-app)
```
$ git push heroku main
```

## [collectstatic](https://devcenter.heroku.com/articles/django-assets)
* デプロイ時にDjangoの場合はHerokuで`python manage.py collectstatic`が実行される
* 色々やってみたけどエラーになって解決できなかったので、現時点では回避している
  * ローカルでの実行はフォルダを作るといけたし、フォルダ内に更にフォルダを作ってgitkeepでいけそうな記事を見かけたけどダメ
  * 回避しても問題は見当たらず
  * `whitenoise`ともども、不要なら回避でいいけど理解はしたいところではある

回避するには以下を環境設定に追加
```
$ heroku config:set DISABLE_COLLECTSTATIC=1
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

## [ログを表示する](https://devcenter.heroku.com/articles/getting-started-with-python#view-logs)
* `Control+C`で停止
```
$ heroku logs --tail
```



# [環境設定](https://devcenter.heroku.com/articles/config-vars)

環境設定の確認
```
$ heroku config
```

環境設定を取得
```
$ heroku config:get DISABLE_COLLECTSTATIC
```

環境設定を設定
```
$ heroku config:set DISABLE_COLLECTSTATIC=1
```

環境設定を削除
```
$ heroku config:unset DISABLE_COLLECTSTATIC
```




# アドオン

## DB
`Heroku Postgres`は無料でアプリのデプロイ時に自動的にプロビジョニングされている

### アドオンを確認
```
$ heroku addons
```

### DATABASE_URLを確認
```
$ heroku config
```

さらに詳細を表示する`pg`コマンド
```
$ heroku pg
```

リモートデータベースに接続
```
$ heroku pg:psql
```

Django のmanage.py migrate​を実行
```
$ heroku run python manage.py makemigrations
$ heroku run python manage.py migrate
```


## [アドオンをプロビジョニングする](https://devcenter.heroku.com/articles/getting-started-with-python#provision-add-ons)

### [Papertrail](https://devcenter.heroku.com/articles/papertrail)というアドオンをプロビジョニングする
* 本番では今は入れてないが、必要があれば別途追加
```
$ heroku addons:create papertrail
```

### プロビジョニングしたPapertrailを開く
```
$ heroku addons:open papertrail
```



# [Heroku上でコマンドを実行](https://devcenter.heroku.com/articles/getting-started-with-python#start-a-console)

例1
```
$ heroku run python manage.py shell
```

例2
```
$ heroku run bash
```



# Heroku上でユーザー作成

* 最初のユーザーはコマンドで作成
* 2人目以降は管理画面`/admin/auth/user/add/`で作成

最初のユーザー作成
```
$ heroku run python manage.py createsuperuser
```


# Issue

* [Herokuへのデプロイを試す #19](https://github.com/shg25/rnsite/issues/19)
* [HerokuでAccount Verificationする #23](https://github.com/shg25/rnsite/issues/23)
* デプロイ時の python manage.py collectstatic --noinput を把握する #26
* [Heroku上でユーザー作成 #27](https://github.com/shg25/rnsite/issues/27)
* 開発環境を理解する #30
* ドメインを指定する #29
* HTTPSにする #28