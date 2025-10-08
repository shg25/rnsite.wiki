# ！！HerokuからRailwayに移行したのでこのページは無効！！

# ソースをGitでデプロイ

- 対象のブランチにデプロイする

# Heroku CLIを利用
```
heroku run --app=[app名] bash
```
[app名]の例
```
heroku run --app=rnsite-stg bash
```

run中にソースをデプロイすると、そのまま操作しても古いソースを操作することになる<br>
一度、`exit`して再度`run`する

# DBリセット

python manage.py dbshell でdbにアクセスできるが
基本的にはHerokuコンソールを操作する

app → Overview → Heroku Postgres → Settings → Reset Database


# 初期データ投入

## migrate実行

`python manage.py makemigrations`はローカルで実行済みの想定
```
python manage.py migrate
```

## ユーザーデータ投入

superuser作成（データは別途記載）
```
python manage.py createsuperuser
```

管理画面にログインして他のユーザーを作成

## データ投入
```
python manage.py loaddata formattedname.json
python manage.py loaddata broadcaster.json
python manage.py loaddata program.json
```

## 環境によってはテストデータ投入
STG環境など
```
python manage.py loaddata user.json
python manage.py loaddata air.json
python manage.py loaddata nanitozo.json
```

# Heroku CLI終了
```
exit
```