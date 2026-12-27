---
alias: [shadcn/ui, shadcn]
tags: [画面, 見た目]
---
# shadcn/ui

ボタンや入力欄などの部品集。普通の部品集と違い、部品のコードを自分のプロジェクトに写して使う。写した後は自分のコードなので、好きに直せる。

## 小さな例

```sh
npx shadcn@latest init
npx shadcn@latest add button
```

```tsx
import { Button } from "@/components/ui/button";

export default function Page() {
  return <Button variant="outline">保存</Button>;
}
```

部品は `components/ui/` に入る。気に入らなければ、そのファイルを開いて書き換える。

## AIが提案する理由

部品のコードが手元にあるので、AIが読んで直せる。見た目も最初から整っている。

## 使うとき、使わないとき

- 使う: [[React]] と [[Tailwind CSS]] をすでに使っていて、見た目を早く整えたい
- 使わない: その2つをまだ知らない。先に素のボタンを自分で作ってみるほうが、後で直せるようになる

## つまずきやすいところ

- 自分のコードになるので、元の部品が改良されても自動では届かない
- `@/` は「`src` などの決まったフォルダから」という意味の近道。エラーが出たら、近道の設定が抜けていることが多い

## 参考

- [shadcn/ui: Viteへの入れ方](https://ui.shadcn.com/docs/installation/vite)
