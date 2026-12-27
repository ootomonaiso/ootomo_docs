---
alias: [HTML, CSS, JavaScript]
tags: [画面]
---
# HTMLとCSSとJavaScript

ブラウザが直接読める3つの言葉。画面の技術は、最後にはすべてこの3つになる。

| 言葉 | 役割 | 家にたとえると |
|---|---|---|
| HTML | 何があるか | 柱と部屋 |
| CSS | どう見えるか | 壁紙と家具の配置 |
| JavaScript | どう動くか | 電気のスイッチ |

## 小さな例

`index.html` という名前で保存し、ブラウザで開くだけで動く。インストールは要らない。

```html
<!doctype html>
<meta charset="utf-8">
<title>数える</title>
<style>
  button { font-size: 1.5rem; padding: 0.5em 1em; }
</style>
<button>0</button>
<script>
  const button = document.querySelector("button");
  let count = 0;
  button.addEventListener("click", () => {
    count += 1;
    button.textContent = count;
  });
</script>
```

## 使うとき、使わないとき

1画面で終わる道具なら、これだけで足りる。同じ部品が何度も出てきたり、1つの操作で画面のあちこちが変わるようになったら、[[React]] を考える。

## つまずきやすいところ

- 動かないときは、F12キーで開発者ツールを開き、「コンソール」の赤い文字を見る。その文をAIに渡すと早い
- `<meta charset="utf-8">` がないと、日本語が文字化けすることがある

> [!TIP]
> AIに頼むとき「1つのHTMLファイルで、外部の部品は使わずに」と付けると、この形で返ってくる。

## 参考

- [MDN: ウェブ開発を学ぶ](https://developer.mozilla.org/ja/docs/Learn_web_development)
