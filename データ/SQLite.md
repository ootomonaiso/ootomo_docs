---
tags: [データ]
---
# SQLite

ファイル1つがそのままデータベースになる。サーバーの準備が要らず、スマホのアプリなどでも広く使われている。

## 小さな例

[[Python]] なら、何も入れなくても使える。

```python
import sqlite3

db = sqlite3.connect("notes.db")
db.execute("CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, title TEXT)")
db.execute("INSERT INTO notes (title) VALUES (?)", ("買い物",))
db.commit()
print(db.execute("SELECT * FROM notes").fetchall())
```

## 使うとき、使わないとき

- 使う: 自分用の道具、学習、1台のサーバーで動く小さなアプリ
- 使わない: 何台ものサーバーから同時に書き込む

> [!NOTE] 「SQLiteは本番では使えない」は言いすぎ
> 1台で動き、書き込みが激しくなければ十分なことも多い。困ってから [[PostgreSQL]] に移っても遅くない。

## つまずきやすいところ

- [[Vercel]] のような公開先では、書き込んだファイルが残らない。そこでは外のデータベースを使う
- `commit()` を忘れると保存されない
- `database is locked`: 別のプログラムが書き込み中。開きっぱなしの道具を閉じる
- `notes.db` を [[Git]] に入れない。中身は個人の記録かもしれない
