# TODO

skills/tstack/SKILL.md が参照しているのに、まだリポジトリにないもの。用意できたら消す。

## ファイル

- [ ] `skills/tstack/worker.md`:サブエージェントに渡すルール(SKILL.md の「必ず守ること」で1行目に読ませる)
- [ ] `skills/tstack/playbooks/prototype.md`:答えが出る選択肢で迷ったときの試作の手順
- [ ] `skills/tstack/playbooks/` の Babysit:PR の状態を見る手順
- [ ] `skills/tstack/playbooks/` の Shipping:CI が通った PR のスタックを取り込む手順
- [ ] `skills/tstack/playbooks/` の残りファイル:本文の一覧(調査、bug-fix、performance、hillclimb、実行時フォレンジック、トレースフォレンジック、feature、リファクタリング、ビジュアル整合、skill-creation、eval、release、自律実行、autopilot、autopilot-stack、セッション再開、安全な一時停止、多段階計画、worktree-cleanup、create-pr)に対応するファイルを書く
- [ ] figure-it-out:どのプレイブックにも当てはまらないタスクの手順

## 同梱するスキル

- [ ] architect:関数の境界をまたぐ変更の設計
- [ ] swarm:作業を並列に分ける
- [ ] arena:複数の案を競わせて選ぶ
- [ ] interrogate:設計に異論があるときに、変更を壊しにかかって確かめる
- [ ] unslop:文章から AI らしさを抜く
- [ ] technical-writing:ドキュメント、PR の説明、コミットメッセージの書き方
- [ ] no-comments:レビュー前に不要なコメントを消す
- [ ] benchmark-checklist:自分で測った数値を確かめる
- [ ] show-me-your-work:長い作業で判断を記録する

## Cursor 専用の参照の置き換え

- [ ] `/deslop`(cursor-team-kit):コミット前に、AI が入れがちな余計なコードを消す
- [ ] `control-ui` / `control-cli`(cursor-team-kit):UI や CLI を動かして動作を確かめる
- [ ] 「Cursor に組み込まれた babysit」への言及を消す
