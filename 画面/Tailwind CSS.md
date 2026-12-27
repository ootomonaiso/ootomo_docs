---
alias: [Tailwind]
tags: [画面, 見た目]
---
# Tailwind CSS

見た目を、短いクラス名の組み合わせで書く道具。CSSのファイルを行き来しなくてよい。

## 小さな例

```html
<button class="rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
  保存
</button>
```

| クラス | 意味 |
|---|---|
| `rounded` | 角を丸める |
| `bg-blue-600` | 背景を青に。数字が大きいほど濃い |
| `px-4 py-2` | 内側の余白。左右に4、上下に2 |
| `hover:bg-blue-700` | マウスを乗せたときの色 |

## AIが提案する理由

見た目がタグの中に全部書かれているので、AIが1か所だけ見て直せる。[[shadcn-ui|shadcn/ui]] など、これを前提にした部品も多い。

## 始め方（Viteの場合）

```sh
npm install tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({ plugins: [react(), tailwindcss()] });
```

```css
/* src/index.css */
@import "tailwindcss";
```

> [!WARNING] 古い手順に注意
> `npx tailwindcss init` や `@tailwind base;` は版3までのもの。版4では、設定もCSSの中の `@theme` に書く。

## 使うとき、使わないとき

- 使う: 部品に分けて作る画面、AIに見た目を直してもらう場面
- 使わない: 文章だけのページ。CSSを数行書くほうが短い

## つまずきやすいところ

- `` `bg-${color}-600` `` のように組み立てた名前は効かない。クラス名は省略せずに書く
- クラスが長くて読みにくいのは普通。同じ並びが3回出たら、部品に分ける

## 参考

- [Tailwind CSS v4.0の発表](https://tailwindcss.com/blog/tailwindcss-v4)
