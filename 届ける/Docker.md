---
alias: [コンテナ]
tags: [道具]
---
# Docker

アプリを、動くのに必要なものごと箱（コンテナ）に詰める道具。「自分のパソコンでは動くのに」を減らせる。

## 3つの言葉

- **Dockerfile**: 箱の作り方を書いた手順書
- **イメージ**: 手順書から作った、箱の型
- **コンテナ**: 型から作って、実際に動いている箱

## 小さな例

[[Node.js#小さな例]]の `server.mjs` を箱に入れる。同じフォルダに `Dockerfile` を作る。

```dockerfile
FROM node:24-slim
WORKDIR /app
COPY server.mjs .
USER node
CMD ["node", "server.mjs"]
```

```sh
docker build -t hello .
docker run --rm -p 3000:3000 hello
```

`-p 3000:3000` は「パソコンの3000番を、箱の3000番につなぐ」という意味。

## 使うとき、使わないとき

- 使う: [[PostgreSQL]] を手元で試す、サーバーで動かす、複数人で環境をそろえる
- 使わない: 1人で画面を作っているだけ。AIが勧めても、今は飛ばしてよい

> [!NOTE] Docker Desktop の料金
> 個人の利用、学習、小さな会社（250人未満で、年の売上が1000万ドル未満）は無料。それより大きな会社の仕事で使うなら、有料の契約が要る。

## つまずきやすいところ

- 箱を消すと、中に書いたデータも消える。残したいものは「ボリューム」に置く
- コードを直しても変わらない: `docker build` をやり直していない
- `.env` を箱の型に入れない。`.dockerignore` に書いておく
- 古い箱の型がたまってディスクを使う。`docker system df` で量を見る

## 参考

- [Docker Desktopの利用条件](https://docs.docker.com/subscription/desktop-license/)
