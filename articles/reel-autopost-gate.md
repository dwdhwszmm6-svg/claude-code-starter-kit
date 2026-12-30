---
title: "AI に動画を自動投稿させる前に入れた「検査に通った物しか出ない」関門"
emoji: "🚦"
type: "tech"
topics: ["claudecode", "cloudflareworkers", "instagram", "ai", "自動化"]
published: true
---

Instagram のリールを、AI（Claude Code）に作らせて、Cloudflare Workers から決まった時刻に自動で投稿しています。

自動にするときに一番こわかったのは、**検査していない動画が、気づかないうちに出ていくこと**でした。AI は「直しました」「確認しました」と言えますが、言っただけでは、出ていく物が検査した物と同じだとは限りません。

そこで、投稿の直前に「検査に通った物でなければ出さない」関門を、コードと試験で入れました。この記事はその作りの記録です。

## 全体の流れ

1. 動画を作る（AI が台本・声・画面を組み立てる）
2. 検査する（字幕のはみ出し・声の読み間違い・表紙の有無など）。**合格したときだけ**完成版のファイルと、検査の記録（`gate.json`）ができる
3. 完成版を Workers の KV に置く。置く道具は、検査の記録に書かれた **ファイルのハッシュ（sha256）** を、一緒に KV の metadata に付ける
4. 予約表（`queue.json`）に、出す日時と、同じハッシュを書く
5. 毎朝の時計（Durable Object の alarm）が、予約表の中で時刻が来た物だけを出す

ポイントは、**予約表・置いた動画・検査の記録の3つが、同じハッシュでつながっている**ことです。

## 関門1：置いた動画のハッシュが、検査の記録と同じか

投稿の前に、KV に置いた動画の metadata のハッシュと、予約表のハッシュを比べます。

```js
export async function gate4(env, item) {
  if (!/^[0-9a-f]{64}$/.test(item.gate_sha256 || '')) return { ok: false, why: '予約表にハッシュが無い' };
  const m = /\/media\/([a-z0-9-]+\.mp4)$/.exec(item.media_url || '');
  if (!m) return { ok: false, why: 'media_url が置き場の mp4 ではない' };
  const { keys } = await env.KZIG.list({ prefix: `media:${m[1]}` });
  const k = (keys || []).find((x) => x.name === `media:${m[1]}`);
  const sh = k && k.metadata && k.metadata.sha256;
  if (!sh) return { ok: false, why: '置いた動画に検査の記録が無い' };
  if (sh !== item.gate_sha256) return { ok: false, why: '置いた動画が検査した物と違う' };
  return { ok: true };
}
```

検査の後に動画を差し替えると、ハッシュが変わるので出ません。検査を通さずに置いた動画は metadata にハッシュが無いので、これも出ません。

## 関門2：曲が必要な投稿は、曲と音量がそろっていないと出さない

リールには、投稿のときに Instagram の曲を付けています（Graph API の `audio_configuration`）。曲を付ける決まりの投稿で、曲の ID が抜けていたり、音量が決まりと違ったりした物は、出さないようにしました。

```js
export const MUSIC_VOLUME = 20; // 声100 に対して曲20
export const musicOk = (x) =>
  x.music !== 'instagram' ||
  (x.type === 'REELS' && !!x.audio &&
   /^\d+$/.test(String(x.audio.audio_id || '')) &&
   Number(x.audio.audio_volume) === MUSIC_VOLUME &&
   Number(x.audio.video_volume ?? 100) === 100);
```

「出す物を選ぶ関数」に、この条件を AND でつないでいます（ほかの条件は省略しています）。

```js
export function due(queue, now) {
  return queue.filter((x) => x.approved === true && musicOk(x) && x.id && x.at &&
    new Date(x.at) <= now && ['IMAGE', 'REELS'].includes(x.type));
}
```

`approved` も同じ並びにあります。**人（または決められた判断役）が OK の印を付けた物だけ**が対象です。

## 関門3：決まりを試験に書く

決まりは、コードの中だけでなく試験にも書きます。たとえば「音量30の投稿は出さない」「声の音量が100でない物も出さない」。

```js
assert.equal(musicOk({ ...base, music: 'instagram', audio: { audio_id: '544713431841568', audio_volume: 30 } }), false);
assert.equal(musicOk({ ...base, music: 'instagram', audio: { audio_id: '544713431841568', audio_volume: 20, video_volume: 80 } }), false);
assert.equal(musicOk({ ...base, music: 'instagram', audio: { audio_id: '544713431841568', audio_volume: 20 } }), true);
```

予約表そのものも試験で読みます。「ある日以降のリールは、全部 曲の指定がある」「曲が入っている物は音量20」。予約表を AI が書き換えたときに、決まりから外れていれば試験が落ちて、配置できません。

## 配置の前に、予約表の差分を見る

予約表は Workers のコードと一緒に配置されます。そのため、配置するたびに「前に配置した予約表」と「今の予約表」を比べ、**増えた・消えた・変わった項目**を出してから配置しています。

```python
o = {x['id']: x for x in old}; n = {x['id']: x for x in new}
print('added',   [k for k in n if k not in o])
print('removed', [k for k in o if k not in n])
print('changed', [k for k in n if k in o and n[k] != o[k]])
```

「OK の印の付いていない物が増えただけ」なら、配置しても何も出ていきません。この確認を、配置の手順に入れています。

## この関門で止まった例

- 作り直した動画の元のファイルが作業環境の再起動で消え、検査をやり直せなかった回がありました。検査の記録が無い動画は出せないので、その回は**投稿しない**で終わりました。誤った物が出るより、出ない方がよい、という判断をコードがします。
- 期間つきの無料配布のページでは、期間が終わった後の動き（410 を返す）を試験が想定しておらず、期間が終わった日に試験が落ちました。ページではなく試験の方を直しました。時刻に依存する試験は「前・中・後」の3つを全部書いておくべきでした。

## まとめ

- AI の「確認しました」を信じる代わりに、**出ていく物と検査した物が同じかを、ハッシュで機械に確かめさせる**。
- 決まり（曲・音量・OK の印）は、**出す物を選ぶ関数の条件**と**試験**の両方に書く。
- 配置の前に、**予約表の差分**を見る。

自動投稿は「出す」より「出さない」を先に作ると、安心して任せられるようになりました。
