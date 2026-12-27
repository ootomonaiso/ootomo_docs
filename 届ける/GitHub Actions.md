---
alias: [CI, CI/CD]
tags: [道具, 自動化]
---
# GitHub Actions

GitHubにコードを送ったとき、決めておいた作業を自動でしてくれる仕組み。確認を自動にすることを「CI」、公開まで自動にすることを「CD」と呼ぶ。

## 小さな例

`.github/workflows/check.yml` に置く。

```yaml
name: check
on: [push]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - run: npm ci
      - run: npm test
```

送るたびに、新しい部屋（仮のパソコン）で部品を入れ直し、テストを動かす。結果は「Actions」のタブに出る。

## AIと作るときの使いどころ

AIが別の場所を壊しても、自動の確認が気づいてくれる。ただし、確かめる内容である[[自動テスト]]がなければ、何も見つけられない。

> [!WARNING]
> 失敗を直すように頼むと、AIがテストのほうを消したり緩めたりすることがある。緑になったら、テストの変更も読む。

## つまずきやすいところ

- 手元では動くのに失敗する: ファイル名の大文字と小文字が違う、`package-lock.json` を送っていない
- キーをファイルに直接書かない。設定の「Secrets」に入れ、`${{ secrets.名前 }}` で読む
- 他の人の `uses:` は、知らない人のコード。[[npm#入れる前に見ること]]と同じ目で見る

## 参考

- [GitHub公式: Node.jsの確認を自動にする](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs)
