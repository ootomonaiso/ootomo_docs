---
alias: [TS]
tags: [画面, サーバー]
---
# TypeScript

[[HTMLとCSSとJavaScript|JavaScript]] に「この値は数字」「これは文字」という型の印を付けられるようにした言葉。間違いを、動かす前に見つけてくれる。

## AIが提案する理由

- 型があると、AIが書いたコードの食い違いも機械が見つけてくれる
- [[Next.js]] などのひな形が、最初からTypeScriptになっている

## 小さな例

```ts
type User = { name: string; age: number };

function greet(user: User) {
  return `${user.name}さん、こんにちは`;
}

greet({ name: "つむぎ", age: 20 }); // よい
greet({ name: "つむぎ" });          // 書いた時点で「ageがない」と分かる
```

## 使うとき、使わないとき

- 使う: 何日も書き足すもの、AIにたくさん書いてもらうもの
- 使わない: 1ファイルで終わる小さな道具

## つまずきやすいところ

> [!WARNING] 型は、外から来たデータまでは守らない
> 型は実行するときには消える。APIの返事や利用者の入力が本当にその形かは、別に確かめる。そのための部品が [[Zod]]。

- 赤い線を消すために `any` を付けると、確認そのものが止まる。AIが `any` で直してきたら「any を使わずに」と頼み直す
- 版7からは中身が作り直されて速くなった。一部の周辺ツールは版6を必要とするので、ひな形が選んだ版を無理に上げない

## 参考

- [TypeScript 7.0の発表](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
