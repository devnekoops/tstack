# tstack

Agent Skills のコレクションです。

## インストール

```bash
npx skills add devnekoops/tstack
npx skills add coji/natural-japanese
npx skills add ayghri/i-have-adhd
```

tstack は、同じフォルダに入った `principle-*` スキルを読みに行きます。`--skill` で一部だけ入れると原則が読めなくなるので、全部まとめて入れてください。

返信の言い回しは [natural-japanese](https://github.com/coji/natural-japanese)、体裁は [i-have-adhd](https://github.com/ayghri/i-have-adhd) で整えます。この2つは同梱しない外部スキルなので、上に続けてインストールしてください。

`skills/tstack/worker.md` は upstream の [pstack](https://github.com/backnotprop/pstack)(MIT)の `skills/poteto-mode/worker.md` を原文のまま置いてある。和訳ではない。更新は upstream のファイルを丸ごと差し替える。

## スキル一覧

| スキル | 説明 |
| --- | --- |
| [tstack](skills/tstack/SKILL.md) | 普段の作業スタイル（簡潔で自然な日本語、サブエージェントの使い分け、シンプルなコード、検証してから出す）。`/tstack` で呼び出す |
| `principle-*`（24個） | tstack が判断に使う原則。1つの原則につき1スキルで、使う場面(WHEN)・やること(DO)・理由(WHY)を書いている。tstack の SKILL.md に索引がある |

## スキルの追加

`skills/<スキル名>/SKILL.md` を作り、frontmatter に `name`（ディレクトリ名と同じ）と `description` を書きます。
