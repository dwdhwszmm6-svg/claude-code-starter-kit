# Claude Code Starter Kit（無料のミニ版）

Claude Code に毎日の仕事を任せるための、**作業ルールのひな形（CLAUDE.md）**と**早見表**です。

個人の小さなサイトとストアを、実際に Claude Code で運用しています。その中で作ったルールを、だれでも使える形に直しました。

![全体の流れ：人・まとめ役の AI・担当の AI・記録](images/readme/overview.png)

## 入っているもの

| ファイル | 中身 |
|---|---|
| [starter/CLAUDE.template.md](starter/CLAUDE.template.md) | 作業ルールのひな形。`CLAUDE.md` の名前でリポジトリの直下にコピーし、`<…>` を埋める |
| [starter/quick-reference.png](starter/quick-reference.png) | 早見表（毎回の最初・状態・承認・エラー・書かないもの・日報） |
| [articles/](articles/) | 運用で実際に起きた失敗と、その防ぎ方（Zenn の記事） |

## このひな形で決まること

- **止まれる**：`control/STOP` があれば、AI は何も変えずに終わる。
- **範囲が決まる**：作業してよいフォルダ・変えないファイル・人が最後に行う操作（公開・購入・送信・削除）。
- **確かめてから完了**：テストに合格し、確かめた内容を書いてから完了にする。
- **無限に再試行しない**：同じ操作は2回まで。直らなければ `blocked`。
- **書かない**：キー・パスワード・個人情報・確かめていない数字。

## 使い方

1. `starter/CLAUDE.template.md` を自分のリポジトリの直下に `CLAUDE.md` という名前でコピーする。
2. Claude Code に「CLAUDE.md の `<…>` を、質問しながら埋めて」と頼む。
3. 早見表を手元に置いて、指示書（`queue/tasks/`）で仕事を渡す。

![早見表](starter/quick-reference.png)

## 注意

- 個人が制作したものです。Anthropic 社とは関係ありません。Claude・Claude Code は Anthropic 社のサービスです。
- 自分の環境に合わせて書き換えて使ってください。成果や安全を約束するものではありません。
- ライセンス：MIT（[LICENSE](LICENSE)）。この無料版だけが対象です。

---

指示書・承認・日報・ブラウザ作業の受け渡しまでをまとめ、Claude Code が導入まで行う有料版は [kazpn.com/shop](https://kazpn.com/shop/) にあります。
