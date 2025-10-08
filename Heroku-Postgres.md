# ！！HerokuからRailwayに移行したのでこのページは無効！！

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


# バックアップ

## バックアップ情報の確認

```
$ heroku pg:backups --app [app名]
```
↓ 出力サンプル
```
ID    Created at                 Status                               Size     Database
────  ─────────────────────────  ───────────────────────────────────  ───────  ────────
a017  2022-10-13 20:01:02 +0000  Completed 2022-10-13 20:01:04 +0000  78.79KB  DATABASE
a016  2022-10-12 20:02:30 +0000  Completed 2022-10-12 20:02:33 +0000  78.79KB  DATABASE
a015  2022-10-11 20:01:20 +0000  Completed 2022-10-11 20:01:22 +0000  78.79KB  DATABASE
a014  2022-10-10 20:00:50 +0000  Completed 2022-10-10 20:00:52 +0000  78.79KB  DATABASE
a013  2022-10-09 20:03:48 +0000  Completed 2022-10-09 20:03:49 +0000  78.79KB  DATABASE
a012  2022-10-08 20:03:12 +0000  Completed 2022-10-08 20:03:18 +0000  78.79KB  DATABASE
a011  2022-10-07 20:03:12 +0000  Completed 2022-10-07 20:03:17 +0000  78.79KB  DATABASE
a010  2022-10-06 20:03:46 +0000  Completed 2022-10-06 20:03:47 +0000  78.79KB  DATABASE
b001  2022-07-08 12:38:01 +0000  Completed 2022-07-08 12:38:03 +0000  78.45KB  DATABASE
```

※コンソールの「Durability」タブからでも確認可能

## 手動でバックアップ作成

```
$ heroku pg:backups:capture --app [app名]
```

## バックアップがダウンロードできるURLを取得

```
$ heroku pg:backups:url [バックアップID] --app [app名]
```

## ローカルの開発環境のDBにリストアする

```
$ pg_restore -U postgres -d [DB名] [バックアップデータのファイルパス]
```

## 自動バックアップのスケジュール設定

```
$ heroku pg:backups:schedule DATABASE_URL --at '05:00 Asia/Tokyo' --app [app名]
```

## 自動バックアップのスケジュール確認

```
$ heroku pg:backups:schedules --app [app名]
```