---
title: "Stripe と Cloudflare で、決済の後の「確認できない」を理由ごとに分けた話"
emoji: "🧾"
type: "tech"
topics: ["stripe", "cloudflare", "claudecode", "javascript", "決済"]
published: true
---

![](/images/stripe-thanks-reasons/cover.png)

個人で運営している小さなデジタル商品のストアで、決済と納品の仕組みを Claude Code と一緒に作りました。構成は Stripe Checkout と Cloudflare Pages Functions（保存先は Workers KV）です。

このストアの納品は、決済後の画面に出すダウンロードのリンクです。ダウンロードのときにも、Stripe で支払いと返金をもう一度確かめます。

この構成は Stripe の Webhook を使っていません。そのため、決済の後に画面を閉じてしまった人や、通信の都合で決済後の画面を開けなかった人には、自動では届きません。同じ URL を開き直してもらうか、問い合わせで個別に対応します。Webhook で納品する作りもありますが、この記事では扱いません。

この記事は、その「決済後の画面」で起きた失敗と、そこから作った仕組みの話です。

## 起きたこと：「確認できない」が1種類しかなかった

本番の確認で、決済後の画面を開こうとしました。管理画面から注文の番号（Checkout Session の ID）を写して URL を作ったところ、画面には「確認できませんでした」とだけ出ました。

仕組みが壊れたのかと思って調べると、原因は**番号の写し間違い**でした。長い ID を手で転記すると、1文字の違いが起きます。

本当の問題は、表示が1種類しかなかったことです。

- 番号の形がおかしいのか
- Stripe がその注文を見つけられないのか
- 支払いがまだなのか
- Stripe から状態を読めなかったのか

これが区別できないので、調べる人（このときは Claude Code）が、毎回ゼロから原因を探すことになります。

## 作ったもの：理由のコードを8つに分ける

![](/images/stripe-thanks-reasons/flow.png)

決済後の処理（`thanks()`）は、結果を `reason` という短いコードで返すようにしました。HTTP の状態コードは、このストアで選んだ分類です。

| reason | 意味 | 画面に出す言葉（要約） | HTTP |
|---|---|---|---|
| `ok` | ダウンロードのリンクを出した | ダウンロードのリンク | 200 |
| `bad-format` | 注文番号の形が違う | 決済の後に自動で開いたページの URL をそのまま使って | 403 |
| `not-found` | Checkout Session を取りに行ったとき、Stripe が 404 を返した | 同上 | 403 |
| `not-paid` | Checkout Session の `payment_status` が `paid` ではない（「未払い」と同じとは限らない） | 反映に少し時間がかかることがある。開き直して | 403 |
| `no-product` | 注文に商品の印（metadata）が無い、またはその商品がこのストアの商品一覧に無い | 問い合わせへ | 403 |
| `refunded` | 返金がある（一部の返金を含む） | 返金（一部の返金を含む）の記録があるため、ダウンロードできない | 403 |
| `disputed` | 異議の申し立て（チャージバック）がある | 異議の申し立ての記録があるため止めている。問い合わせへ | 403 |
| `stripe-error` | Stripe から状態を読めなかった（通信のエラー・Checkout Session の取得での 404 以外のエラー・PaymentIntent や Charge の取得のエラー〈404 を含む〉・応答が読めない・返金を確かめられない） | お支払いの状態を確認できなかった。**支払いが無かったという意味ではない**。時間をおいて開き直して | 502 |

`stripe-error` だけは、「お支払いが無かったという意味ではありません」と画面に書いています。読めなかったことを「未払い」と取り違えると、払った人を不安にさせるからです。

判定の順番はこうです（返金の確認は後の章で説明します）。

```js
export async function thanks(env, sessionId) {
  const diag = { id: idShape(sessionId) }; // ログ用。画面には出さない
  let r;
  try { r = await paidRecord(env, sessionId || ''); }
  catch (e) { return { ok: false, reason: 'stripe-error', diag: { ...diag, step: 'session', stripe: stripeInfo(e) } }; }
  if (r.missing) return { ok: false, reason: r.missing, diag };   // bad-format か not-found
  const s = r.record;
  if (!s.paid) return { ok: false, reason: 'not-paid', diag: { ...diag, status: s.status } };
  if (!s.product || !env.PRODUCTS || !env.PRODUCTS[s.product]) return { ok: false, reason: 'no-product', diag };
  // …支払い（PaymentIntent）を読んで、返金・異議を確かめる…
}
```

`diag` はログに残すための情報で、購入者の画面には出しません。画面に出すのは `reason` ごとに決めた文だけです。

`paidRecord()` の中では、ID の形を先に確かめます。形が違えば Stripe に問い合わせず `bad-format` を返します。`not-found` にするのは、**Checkout Session を取りに行って Stripe が 404 を返したときだけ**です。それ以外の Stripe のエラー（認証・回数の制限・Stripe 側の 5xx など）や、後で PaymentIntent・Charge を取りに行ったときのエラー（404 を含む）は、`stripe-error`（ダウンロードでは 502）になります。

```js
export function parseSessionId(raw) {
  const m = String(raw || '').match(/^\s*(cs_(?:test|live)_[A-Za-z0-9]+)[^A-Za-z0-9]*$/);
  return m ? m[1] : null;
}
```

受け付けるのは `cs_test_` か `cs_live_` で始まり、半角英数字が続く ID です。先頭の空白と、ID の後ろに付いた半角英数字以外の文字（空白・改行・`.`・`)` など、コピーで付きがちなもの）は取り除きます。途中に半角英数字以外が混ざったものや、後ろの記号の後にまた半角英数字が続くものは受け付けません。

## 返金と異議は、2か所で確かめる。確かめられないときは渡さない

返金や異議がある注文には、ダウンロードの鍵を出しません。決済後の画面で1回、ダウンロードのときにもう1回確かめます。

```js
// 'ok' … 返金・異議なし / 'refunded' … 返金（一部を含む） / 'disputed' … 異議 / 'unverified' … 確かめられない
export function chargeState(ch, piId) {
  if (!isPlainObject(ch) || typeof ch.id !== 'string' || !/^ch_[A-Za-z0-9]+$/.test(ch.id)) return 'unverified';
  if (typeof ch.refunded !== 'boolean' || typeof ch.disputed !== 'boolean') return 'unverified';
  if (!Number.isInteger(ch.amount_refunded) || ch.amount_refunded < 0) return 'unverified';
  // payment_intent は ID の文字列か、展開されたオブジェクト。この支払いと同じときだけ使う
  const chPi = typeof ch.payment_intent === 'string' ? ch.payment_intent
    : isPlainObject(ch.payment_intent) ? ch.payment_intent.id : null;
  if (chPi !== piId) return 'unverified';
  if (ch.disputed) return 'disputed';
  if (ch.refunded || ch.amount_refunded > 0) return 'refunded';
  return 'ok';
}
```

この関数は、比べる相手の支払い番号（`piId`）が正しいかを自分では確かめません。呼び出す側（決済後の画面とダウンロード）で、注文に支払い番号（PaymentIntent の ID）があることを先に確かめ、無ければこの関数を呼ぶ前に確認エラーにしています。

最初の版は、返金を確かめる関数が「返金あり」のときだけ止める作りでした。コードの点検に使っている OpenAI の Codex から、次の穴を指摘されました。

- Charge が取れない（`null`・展開されずに ID の文字列のまま）ときは「返金なし」と同じ扱いになり、ダウンロードを渡してしまう
- 決済後の画面では、PaymentIntent を読めなかったときにも鍵を出していた
- 異議を「返金済み」と表示していた

そこで、決済後の画面とダウンロードの両方で、**確かめられないときは渡さない**ようにしました。決済後の画面では `stripe-error`（時間をおいて開き直す案内）、ダウンロードでは 502 にします。異議は `disputed` として返金と分け、専用の文を出します。

再点検でさらに指摘を受け、次も足しました。

- Charge の項目が欠けている・型が違う・別の支払いの Charge のときも「確かめられない」にする（上のコード）
- `latest_charge` が展開されずに ID の文字列のときは、その ID で Charge を読み直し、返ってきた ID と支払いが一致するかを確かめる
- Stripe からの読み取り（GET）だけ、通信の失敗・429・5xx のときに、間をあけて2回まで再試行する（最初の1回と合わせて最大3回。書き込みは再試行しない）。成功の応答でも本文が JSON として読めない・null・配列のときは、確認エラーにする
- 確かめられないときは、ダウンロードの回数を増やさない
- このストアでは0円の注文を作らない（0円の注文には PaymentIntent が無く、この作りでは返金を確かめられないため）。割引コード・クーポンも決済画面に渡していない

テストのモックだけでは、本物の応答の形とずれるおそれがあります。そこで、Stripe のテストモードで、API で支払った試験用の支払いを使い、支払い・一部返金・異議・全額返金のそれぞれで判定が想定どおりになることも確かめました。展開した `latest_charge` はオブジェクト、その中の `payment_intent` は文字列、`refunded`・`disputed` は真偽値、`amount_refunded` は整数でした。

一部の返金でも止めるのは、このストアで決めた方針です（Stripe の決まりではありません）。

## ログには「理由」だけを残す

![](/images/stripe-thanks-reasons/log.png)

結果は1行ずつ `console.log` に出しています。ただし、Pages Functions の `console.log` はリアルタイムで流れるだけで、保存されません（Cloudflare の公式の説明に「Logs are not stored.」とあります）。見られるのは、ダッシュボードや `wrangler pages deployment tail` でログを流している間だけです。

あとで見返したい結果は、Workers KV にも書いています。残るのは最大14日で、書き込みに失敗して残らないこともあります（どの結果を書くかは次の章）。

どちらにも、**入力された文字列そのもの・注文番号の全体・メールアドレスは残しません**。残すのは、理由と、調べるのに要る最小限の情報です。入力については、次の関数で「形」だけにしてから残します。

```js
export function idShape(raw) {
  const s = String(raw || '');
  const kind = /^\s*cs_live_/.test(s) ? 'cs_live' : /^\s*cs_test_/.test(s) ? 'cs_test'
    : /^\s*pi_/.test(s) ? 'pi' : s ? 'other' : 'empty';
  return { kind, len: s.length, clean: /^[A-Za-z0-9_]*$/.test(s) };
}
```

実際に残している項目は次のとおりです。

- 理由（`reason`）と、記録した日時
- 入力の形：種類（`cs_live`・`cs_test` など）・長さ・半角英数字と `_` だけでできているか（`idShape()`）
- どこで失敗したか（`step`：Checkout Session の取得か、返金の確認か）
- Stripe のエラーの状態コード・種類・エラーコード（メッセージは残さない。鍵の一部が混ざることがあるため）
- Checkout Session の状態（`status`。`not-paid` のとき）と、本番か試験か（`livemode`）
- 領収メールの設定の結果（設定した・設定済み・失敗など）
- ダウンロードでは、HTTP の状態コードと理由
- 想定外のエラーのときは、エラーの種類の名前（`Error` など）

最初の版では、入力の先頭12文字も残していました。番号以外のもの（たとえばメールアドレス）を入れられると、その一部がログに残ってしまうので、外しました。

「長さが1違う」「使えない文字が混ざっている」は、写し間違いを見つける手がかりになります。ただし、ログだけで原因が分かるとは限りません。

## Workers KV に書くのは、Stripe で確かめられた結果だけ

はじめは、すべての結果を Workers KV にも保存していました。しかし、KV の無料の枠には書き込みの回数に上限があり、誰でも起こせる結果まで書くと、その枠を外から減らされるおそれがあると指摘を受けました。

そこで、KV に残すのを、Stripe で注文を確かめられた結果だけにしました。

```js
// KV に残すのは、Stripe で注文を確かめられたもの（ok・not-paid・no-product・refunded・disputed）だけ。
// 形が違う・見つからない・通信のエラーは、だれでも何度でも起こせるので console.log だけにする
const KV_REASONS = new Set(['ok', 'not-paid', 'no-product', 'refunded', 'disputed']);
```

これで書き込みの量は減りますが、上限への対策が完了したわけではありません。ほかの書き込み（計測など）にも、別に上限をかけています。

## テストで、理由の分け方を固定する

![](/images/stripe-thanks-reasons/terminal.png)

理由の分け方は、Stripe の API をモックに差し替えたテストで固定しています。

- 形が違う番号では、Stripe に1回も問い合わせない（`bad-format`）
- Checkout Session の取得で 404 なら `not-found`、それ以外のエラーなら `stripe-error`（状態コードを記録）。PaymentIntent・Charge の取得のエラーは `stripe-error`
- 未払い・このストアの商品でない注文・返金・一部返金は、それぞれのコードで拒否する
- 異議は `refunded` ではなく `disputed` で拒否する
- PaymentIntent を読めない・Charge が無い・支払い番号が無いときは、鍵を出さない（ダウンロードは 502）
- Charge の項目が欠けている・型が違う・別の支払いの Charge のときも、渡さない
- `latest_charge` が ID の文字列なら、その ID で読み直して確かめる
- 一時的なエラーは短く再試行し、読めなければ 502 で、回数を増やさない
- 0円・不正な価格の決済画面は作らない
- メールアドレス・電話番号・短い不正な入力を入れても、ログ用の情報にその中身が入らない

Claude Code に直しを頼むときも、このテストが通ることを完了の条件にしています。今回の点検の指摘も、先に「落ちるテスト」を足してから直しました。

## Claude Code への頼み方

今回の直しで、Claude Code に渡した頼み方の要点です。

> エラーの表示を1つにまとめないで。理由ごとにコードを分けて、画面の言葉も理由ごとに変えて。読めなかったことは「未払い」と区別して。返金を確かめられないときは渡さないで。ログには、理由と、調べるのに要る最小限の情報（どこで失敗したか・Stripe の状態コードと種類・入力の種類と長さなど）だけを残して（入力の中身・番号の全体・メールアドレス・エラーのメッセージは残さない）。それぞれの理由にテストを足して、直す前に落ちること、直した後に全部通ることを確かめてから完了にして。

## まとめ

- 「確認できない」を1種類にしない。理由のコードに分けると、原因の切り分けがしやすくなった。
- 読めなかったことと未払いは、画面でも分ける。
- 返金を確かめられないときは、渡さない。異議と返金は分ける。
- ログは理由と、調べるのに要る最小限の情報だけ。入力の中身や個人情報は残さない。Pages Functions の `console.log` は保存されない。
- 誰でも起こせる結果は、上限のある保存先に書かない。
- 分け方はテストで固定する。

---

作業ルールのひな形と早見表は、GitHub で無料で公開しています（[claude-code-starter-kit](https://github.com/dwdhwszmm6-svg/claude-code-starter-kit)）。この記事の決済と納品の仕組み（理由のコード・返金の確認・期限と回数つきのダウンロード・テスト）をまとめ、Claude Code での導入を支援するキットも作りました。気になった方は [kazpn.com/shop](https://kazpn.com/shop/) をご覧ください。
