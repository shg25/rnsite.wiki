# インストール手順
- Heroku Postgresのページにアクセス
  - https://elements.heroku.com/addons/heroku-postgresql
- 「Install Heroku Postgres」を選択
- 料金プランとプロビジョニング先のアプリを選択してSubmit

# DB情報確認

```
$ heroku pg:info --app [アプリ名]
```
↓ 出力サンプル
```
=== HEROKU_POSTGRESQL_XXXXX_URL, DATABASE_URL
Plan:                  Hobby-dev
Status:                Available
Connections:           1/20
PG Version:            13.8
Created:               2021-06-13 16:09 UTC
Data Size:             9.9 MB/1.00 GB (In compliance)
Tables:                17
Rows:                  650/10000 (In compliance)
Fork/Follow:           Unsupported
Rollback:              Unsupported
Continuous Protection: Off
Add-on:                postgresql-XXXX-12345
```

# 新しいDBにデータをコピーする

## 利用ケース
- DBのバージョンアップ
  - 有料プランに変更した後は`pg:upgrade`が使えるかもしれない
- 料金プラン変更
  - 途中でプラン変更不可

## 手順
- 新規DBインストール
  - 料金プランを変更したい場合はここで新プランを選択
- 使用中のDBから新規DBにデータをコピー
- 新規DBをプロモート
- DB情報を確認して新規DBに`DATABASE_URL`の表示が移っていたらOK
- 古いDBを削除（コンソールからでいける）

使用中のDBから新規DBにデータをコピー
```
$ heroku pg:copy [使用中のDB名] [新規DB名] --app [app名]
```

新規DBをプロモート
```
$ heroku pg:promote [新規DB名] --app rnsite-stg
```


## 参考
https://devcenter.heroku.com/ja/articles/upgrading-heroku-postgres-databases#upgrading-with-pg-copy

