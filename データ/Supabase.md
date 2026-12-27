---
tags: [データ, 借りるサービス]
---
# Supabase

[[PostgreSQL]]、ログイン、ファイル置き場などをまとめて借りられるサービス。サーバーをほとんど書かずに、みんなで使うアプリを作れる。

## 小さな例

```ts
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(url, publishableKey);
const { data, error } = await supabase.from("notes").select("title");
```

## いちばん大事なこと: RLS

RLSは「行ごとの門番」。この例では画面から直接データベースに話しかけるので、門番がいないと、他の人のデータまで読まれるおそれがある。

```sql
alter table notes enable row level security;

create policy "自分のノートだけ読める" on notes
  for select to authenticated
  using ((select auth.uid()) = user_id);
```

> [!CAUTION]
> AIが「エラーになるなら RLS を切りましょう」と言っても、切らない。足りないのは、許可の決まり（policy）のほうだ。

## キーは2種類

| キー | 置いてよい場所 | 門番 |
|---|---|---|
| `sb_publishable_...` | 画面でもよい | 通る |
| `sb_secret_...` | サーバーだけ | 素通りする |

古い記事の `anon` は1つ目、`service_role` は2つ目に当たる。公式は、古いキーを2027年の初めに廃止する予定としている。秘密のキーは[[環境変数]]に置く。

## 使うとき、使わないとき

- 使う: ログインとデータの保存が両方要る
- 使わない: 1人で使う道具、ネットにつながらない場所で使うもの

## つまずきやすいところ

- 無料のプロジェクトは、1週間ほどほとんど使わないと一時停止する。データは残る
- `error` を見ずに `data` だけ使うと、失敗に気づけない

## 参考

- [APIキーの説明](https://supabase.com/docs/guides/getting-started/api-keys)
- [使っていないプロジェクトの停止](https://supabase.com/kb/faqs/platform/free-project-pausing)
