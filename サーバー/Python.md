---
tags: [サーバー, AI]
---
# Python

読みやすさを大事にした言葉。AI、データの集計、自動化の部品がそろっている。

## 小さな例

フォルダの中のMarkdownファイルを数える。

```python
from pathlib import Path

files = list(Path(".").rglob("*.md"))
print(f"{len(files)}個ありました")
```

## 仮想環境

AIの手順に必ず出てくるのがこれ。プロジェクトごとに部品の置き場所を分けて、混ざらないようにする。

```sh
python -m venv .venv
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # macOS、Linux
pip install 名前
```

> [!TIP] uv という道具
> 最近のAIは `uv` を勧めることが多い。仮想環境と部品の管理をまとめてやってくれる、速い道具。`uv add 名前` で入れて `uv run main.py` で動かすので、上の「有効にする」手順が要らない。

## 使うとき、使わないとき

- 使う: ファイルの整理、集計、AIを使った処理
- 使わない: ブラウザの中の動き。それはJavaScriptの仕事

## つまずきやすいところ

- `ModuleNotFoundError`: 仮想環境を有効にしていないか、別の場所に入れている
- WindowsのPowerShellで `activate` が止められることがある。コマンドプロンプトを使うか、`uv` なら避けられる
- 行の先頭の空白に意味がある。貼り付けでずれると動かない
