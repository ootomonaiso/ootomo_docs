---
alias: [Prisma, Drizzle]
tags: [データ]
---
# ORM

[[SQL]] を直接書く代わりに、いつものコードの形でデータベースを使うための道具。[[TypeScript]] では Prisma と Drizzle、[[Python]] では SQLAlchemy がよく出てくる。

## 何が変わるか

```sql
SELECT title FROM notes WHERE done = false;
```

ORMでは、同じことをたとえば次のように書く（書き方は道具と版で違う）。

```ts
const notes = await db.note.findMany({
  where: { done: false },
  select: { title: true },
});
```

## よいところ、困るところ

- よい: 表の形と型がそろうので、列の名前の間違いにすぐ気づく
- よい: 表の形の変更を、記録しながら進められる
- 困る: 裏で何回も問い合わせて遅くなることがある
- 困る: 道具そのものの書き方も覚えることになる

## Prismaの版に注意

> [!WARNING] AIの見本と、入る版がずれやすい
> 2026年12月に `npm install prisma` で入るのは版8。AIがよく書く `schema.prisma` と `@prisma/client` の見本は版6までの形で、7でも8でもそのままでは動かないことがある。

- 7: 接続先は `prisma.config.ts` に書く。`.env` は自動では読まれない
- 8: 作りが大きく変わった。始める前に、使うデータベースに対応しているかを公式で確かめる
- 学習中なら、AIに版の番号を伝えるか、見本と同じ版を指定して入れる

[[古い書き方の見分け方]]の、いちばん分かりやすい例になっている。

## 使うとき、使わないとき

- 使う: 表が増えてきた、TypeScriptで長く作る
- 使わない: 表が1つか2つ。SQLを数行書くほうが短い

## 参考

- [Prisma 7への移行の手引き](https://www.prisma.io/docs/guides/upgrade-prisma-orm/v7)
- [Prisma 8のはじめ方](https://www.prisma.io/docs/v8)
