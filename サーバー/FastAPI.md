---
tags: [サーバー]
---
# FastAPI

[[Python]] で [[REST API]] を作る道具。短く書けて、試すための画面も自動でできる。

## 始め方

```sh
uv init my-api --bare
cd my-api
uv add "fastapi[standard]"
```

`main.py` を作る。

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()
notes = []

class Note(BaseModel):
    title: str

@app.get("/notes")
def list_notes():
    return notes

@app.post("/notes")
def add_note(note: Note):
    notes.append(note)
    return note
```

`uv run fastapi dev` で動かし、`http://127.0.0.1:8000/docs` を開く。説明書がそのまま試せる画面になっている。

## AIが提案する理由

- 型を書くだけで、入力の確認と説明書が付いてくる
- Pythonなので、[[LLMのAPI]]や[[RAG]]の部品とつなぎやすい

## 使うとき、使わないとき

- 使う: Pythonの処理を、画面や他のアプリから呼びたい
- 使わない: 画面も一緒に作り、Pythonが要らない。[[Next.js]] だけで足りる

## つまずきやすいところ

> [!NOTE] この例のデータは、止めると消える
> `notes` はメモリの中にしかない。残したいときは [[SQLite]] にしまう。

- 画面から呼ぶと `CORS` のエラーになる: 別のアドレスからの呼び出しを、サーバー側で許可していない。許可する相手は自分の画面だけにし、`*`（全員）で済ませない

## 参考

- [FastAPI: 最初の一歩](https://fastapi.tiangolo.com/tutorial/first-steps/)
