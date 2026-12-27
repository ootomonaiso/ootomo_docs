---
tags: [画面]
---
# React

画面を、部品の組み合わせで作るための道具。データが変わると、画面の該当する場所を自動で描き直してくれる。

## AIが提案する理由

利用者が多く、見本も多いので、AIが得意としている。ただし「得意だから」と「自分に要るから」は別の話だ。

## 小さな例

```tsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

読み方は2つだけ覚えればよい。

- **部品（コンポーネント）**: 画面のかけらを返す関数。名前は大文字で始める
- **状態（state）**: 変わる値。`setCount` で変えると、画面が描き直される

## 使うとき、使わないとき

- 使う: 1つの操作で、画面の何か所もが変わる
- 使わない: 文章が中心のページ。HTMLだけのほうが速くて簡単

## 始め方

Reactだけでは動かないので、土台を選ぶ。公式はNext.jsなどを勧めていて、仕組みを学びたい場合はViteなどで始める道も案内している。

- 学ぶ、画面だけ作る: [[Vite]]
- サーバーも要る: [[Next.js]]

## つまずきやすいところ

- `count = count + 1` と直接書き換えても、画面は変わらない。必ず `setCount` を使う
- `useEffect` が何度も動く: AIは `useEffect` を多めに書く。「useEffect なしで書ける？」と聞くと、たいてい短くなる
- `create-react-app` を勧められたら古い。[[古い書き方の見分け方]]を参照

## 参考

- [React: 新しく始める](https://react.dev/learn/creating-a-react-app)
