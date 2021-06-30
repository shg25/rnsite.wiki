|画面名 |パス |開発環境 |本番環境 |備考 |
|---|---|:---:|---|---|
|管理サイト |admin/ |[Link](http://127.0.0.1:8000/admin/) | |ログインは`is_staff`権限が必要 |
||||||
|ログイン |accounts/login/ |[Link](http://127.0.0.1:8000/accounts/login/) | | |
|ログアウト |accounts/logout/ |[Link](http://127.0.0.1:8000/accounts/logout/) | | |
|パスワード変更 |accounts/password_change/ |[Link](http://127.0.0.1:8000/accounts/password_change/) | | |
||||||
|ホーム | |[Link](http://127.0.0.1:8000/) | | |
|放送詳細 |[int:pk]/ |[Link](http://127.0.0.1:8000/1/) | |関連する何卒一覧を表示<br>自身が作成した何卒は削除可 |
|何卒一覧 |ns/ |[Link](http://127.0.0.1:8000/n/) | |自身が作成した何卒は削除可 |
|何卒作成 |n/create/ |[Link](http://127.0.0.1:8000/n/create/) | |複数画面に分けた方がいいかも |
|何卒修正 |n/update/ |[Link](http://127.0.0.1:8000/n/update/) | | |
|リスナー一覧 |users/ |[Link](http://127.0.0.1:8000/user/) | | |
|リスナー詳細 |user/[int:pk]/ |[Link](http://127.0.0.1:8000/user/1/) | | |
||||||
|放送局一覧 |broadcasters/ |[Link](http://127.0.0.1:8000/broadcaster/) | | |
|放送局詳細 |broadcaster/[int:pk]/ |[Link](http://127.0.0.1:8000/broadcaster/1/) | | |
|番組一覧 |programs/ |[Link](http://127.0.0.1:8000/program/) | | |
|番組詳細 |program/[int:pk]/ |[Link](http://127.0.0.1:8000/program/1/) | | |
|出演者一覧 |casts/ |[Link](http://127.0.0.1:8000/cast/) | | |
|出演者詳細 |cast/[int:pk]/ |[Link](http://127.0.0.1:8000/cast/1/) | | |