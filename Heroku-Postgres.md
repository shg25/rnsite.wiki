# インストール

https://elements.heroku.com/addons/heroku-postgresql
- 「Install Heroku Postgres」を選択
- 料金プランとプロビジョニング先のアプリを選択してSubmit

# バージョン確認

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