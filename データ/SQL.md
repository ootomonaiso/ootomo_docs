---
alias: [データベース]
tags: [データ]
---
# SQL

表の形でしまったデータに、質問や命令をする言葉。[[SQLite]] でも [[PostgreSQL]] でも、基本は同じ。

## 小さな例

```sql
CREATE TABLE notes (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  done INTEGER NOT NULL DEFAULT 0
);

INSERT INTO notes (title) VALUES ('買い物'), ('掃除');
UPDATE notes SET done = 1 WHERE id = 1;
SELECT title FROM notes WHERE done = 0;
```

最後の行の答えは「掃除」だけになる。

## まず読めるようになる4つ

- `SELECT`: 取り出す
- `INSERT`: 足す
- `UPDATE`: 直す
- `DELETE`: 消す

> [!CAUTION] WHERE を忘れると全部変わる
> `DELETE FROM notes;` は全部の行を消す。直す前や消す前に、同じ `WHERE` を付けた `SELECT` で、対象になる行を見る。

## 入力をそのままつながない

```python
# 悪い例。入力に細工をされると、別の命令になる
db.execute(f"SELECT * FROM notes WHERE title = '{title}'")

# よい例。値は別に渡す
db.execute("SELECT * FROM notes WHERE title = ?", (title,))
```

悪い例の弱点を「SQLインジェクション」と呼ぶ。AIのコードでも、文字をつないでいないかを必ず見る。

## 次に読む

コードの形で書きたくなったら [[ORM]]。ただし、上の4つを読めるようになってからのほうが、困ったときに調べやすい。
