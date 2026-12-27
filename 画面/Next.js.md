---
alias: [NextJS]
tags: [画面, サーバー]
---
# Next.js

[[React]] に、ページの切り替え、サーバーでの処理、画像の調整などを足した「全部入り」の枠組み。画面とサーバーを1つのプロジェクトに書ける。

## AIが提案する理由

「Webアプリを作りたい」とだけ言うと、いちばんよく出てくる。何でもできるので外しにくいからだ。その分、覚えることも多い。

## 始め方

```sh
npx create-next-app@latest my-app
cd my-app
npm run dev
```

そのまま進むと、[[TypeScript]] と [[Tailwind CSS]] も入る。

## 小さな例

フォルダの形が、そのままアドレスになる。

```
app/page.tsx             →  /
app/about/page.tsx       →  /about
app/notes/[id]/page.tsx  →  /notes/123
```

```tsx
// app/notes/[id]/page.tsx
import { Suspense } from "react";

type Props = { params: Promise<{ id: string }> };

async function Title({ params }: Props) {
  const { id } = await params;
  return <h1>ノート {id}</h1>;
}

export default function Page({ params }: Props) {
  return <Suspense fallback={<p>読み込み中</p>}><Title params={params} /></Suspense>;
}
```

`Suspense` は「中身が決まるまで、代わりにこれを出す」という囲み。

> [!WARNING] 見本のとおりなのに `npm run build` が失敗する
> 今のひな形では、`await params` を `Suspense` で囲まないと「blocks the page load」のようなエラーになる。古い見本には、この囲みがない。`next.config.ts` の `cacheComponents: true` が関係している。

## いちばん大事な区別

| | サーバーの部品 | ブラウザの部品 |
|---|---|---|
| 印 | 何も書かない | 先頭に `"use client"` |
| できること | データベースを読む、秘密の値を使う | ボタン、入力、`useState` |

> [!TIP]
> `useState` のエラーが出たら、その部品がサーバー側になっていることが多い。全体ではなく、動きのある小さな部品だけに `"use client"` を付ける。

## 使うとき、使わないとき

- 使う: 検索に出したい、ログインやデータの保存も要る
- 使わない: Reactを初めて学ぶ、画面だけで足りる。[[Vite]] のほうが考えることが少ない

## つまずきやすいところ

- `NEXT_PUBLIC_` で始まる[[環境変数]]は、ブラウザに届く
- 版の違いで書き方が変わりやすい。[[古い書き方の見分け方#2026年12月の時点でよくあるもの]]を参照

## 参考

- [Next.js 16への移行の手引き](https://nextjs.org/docs/app/guides/upgrading/version-16)
