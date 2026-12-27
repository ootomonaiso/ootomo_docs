---
alias: [Postgres]
tags: [データ]
---
# PostgreSQL

「ポストグレス」と略して呼ばれる、無料で使える本格的なデータベース。大勢が同時に読み書きしても、データが壊れにくい。

## AIが提案する理由

長く使われていて、大きくなっても乗り換えなくてよい。JSONや、[[RAG]] で使う「意味の近さ」の検索（`pgvector` という追加機能）にも対応できる。

## 手元で動かす

[[Docker]] があれば、1つの命令で試せる。

```sh
docker run --name my-db -e POSTGRES_PASSWORD=dev-only -p 127.0.0.1:5432:5432 -d postgres:18
docker exec -it my-db psql -U postgres
```

終わったら `docker stop my-db`、次からは `docker start my-db`。

## 使うとき、使わないとき

- 使う: みんなで使うアプリ、後から大きくなりそうなもの
- 使わない: 1人で使う道具。[[SQLite]] のほうが楽
- 自分で管理したくない: [[Supabase]] などで借りる

## つまずきやすいところ

- `connection refused`: 動いていないか、番号（普通は5432）が違う
- 表の形を変えるときは、変更の手順をファイルに残す。これを「マイグレーション」と呼ぶ
- 控え（バックアップ）は、戻せることを一度試してから信用する
