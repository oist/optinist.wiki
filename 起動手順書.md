### dockerのインストール
dockerのインストールについては外部サイトを参照していただきたい。

こちらの公式サイトからダウンロード可能。
https://docs.docker.com/get-docker/


### optinistのclone
optinistをローカル環境にクローンする.
```
git clone git@github.com:oist/optinist.git
```

### docker環境の作成
1. ビルド
```
cd optinist
docker-compose build
```
初回ビルドにはやや時間かかります。

2. 起動
```
docker-compose up
```
起動が遅く、502番が返ってきます。1分程お待ちください。


下記のように各コンテナが起動すればいったんOK。
```
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS          PORTS                                   NAMES
0f3ebfbad0eb   nginx:1.17          "nginx -g 'daemon of…"   48 minutes ago   Up 48 minutes   0.0.0.0:8000->80/tcp, :::8000->80/tcp   optinist_nginx_1
276144fa16e9   optinist_frontend   "/bin/bash /app/run.…"   59 minutes ago   Up 48 minutes   8000/tcp                                optinist_frontend_1
29fd1c7df2da   optinist_backend    "conda run --no-capt…"   59 minutes ago   Up 48 minutes                                           optinist_backend_1
```
3. [http://localhost:8000/](http://localhost:8000/)にアクセスしてAlgorithm一覧やパラメータが取得できていることを確認。
※ [SwaggerUI](http://localhost:8000/api/docs)でも確認可


エラーなどはログで確認可能。
```
docker-compose logs
```
サービス別に見たい時は以下のようにする。
```
docker-compose logs -f name_of_service # frontend|backend|db
```

### 起動
- http://localhost:8000  でアプリのページを開ける