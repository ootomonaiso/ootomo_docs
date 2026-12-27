---
alias: [Node]
tags: [サーバー, 道具]
---
# Node.js

[[HTMLとCSSとJavaScript|JavaScript]] を、ブラウザの外で動かすための土台。画面だけを作る場合でも、開発の道具を動かすために入れる。

## 入れ方

[公式サイト](https://nodejs.org/)から、LTSと書かれた版を入れる。LTSは、長い間直してもらえる版のこと。2026年12月の時点では22、24、26がLTSで、新しく始めるなら24か26がよい。

```sh
node -v
npm -v
```

両方とも番号が出れば、準備はできている。

## 小さな例

`server.mjs` として保存し、`node server.mjs` で動かす。

```js
import { createServer } from "node:http";

createServer((request, response) => {
  response.setHeader("Content-Type", "text/plain; charset=utf-8");
  response.end("こんにちは");
}).listen(3000, () => console.log("http://localhost:3000"));
```

## 使うとき、使わないとき

- 使う: 画面とサーバーを同じ言葉で書きたい
- 使わない: AIやデータの処理が中心。そちらは [[Python]] の部品が多い

## つまずきやすいところ

- `EADDRINUSE`: 同じ番号をもう使っている。前に動かしたものを Ctrl+C で止める
- `command not found` や「認識されていません」: 入れた後に、ターミナルを開き直す

## 参考

- [Node.jsの版の一覧](https://nodejs.org/en/about/previous-releases)
