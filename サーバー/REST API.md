---
alias: [Web API, エンドポイント]
tags: [サーバー]
---
# REST API

画面とサーバーが話すときの、よくある決まりごと。「どこの」「何を」「どうする」をアドレスと動詞で表す。

## 読み方

| 動詞 | アドレス | 意味 |
|---|---|---|
| `GET` | `/notes` | 一覧をください |
| `GET` | `/notes/3` | 3番をください |
| `POST` | `/notes` | 新しく作って |
| `PATCH` | `/notes/3` | 3番の一部を直して |
| `DELETE` | `/notes/3` | 3番を消して |

アドレスの1つずつを「エンドポイント」と呼ぶ。

## 小さな例

```js
const response = await fetch("/notes", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "買い物" }),
});
if (!response.ok) throw new Error(`失敗: ${response.status}`);
const note = await response.json();
```

> [!WARNING]
> `fetch` は、サーバーが「失敗」と答えてもエラーにならない。`response.ok` を自分で見る。AIのコードから抜けていることがある。

## 返ってくる番号

- 200番台: うまくいった
- 400番台: 頼み方が悪い。401はログインしていない、403は権限がない、404は見つからない
- 500番台: サーバーの中で失敗した。サーバー側の記録を見る

## 似た言葉

`GraphQL` や `tRPC` も画面とサーバーの話し方。小さなアプリなら、RESTで困ることは少ない。
