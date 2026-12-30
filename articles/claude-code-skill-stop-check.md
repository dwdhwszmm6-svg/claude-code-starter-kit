---
title: "Claude Code のスキル、入れただけで使えてる？　使わない返事を止める Stop フック"
emoji: "🧰"
type: "tech"
topics: ["claudecode", "ai", "自動化", "hooks"]
published: false
---

Claude Code に、Instagram の投稿づくり用のスキルを 13 個入れていました。台本・説明文・手本の調べ方など、それぞれに手順が書いてあるスキルです。

ところが、**AI は毎回はスキルを使っていませんでした**。依頼に合うスキルがあるのに、呼ばずに自分の考えだけで書いて「できました」と返してくる回がありました。Claude Code は合うスキルを自分で選んで使うこともありますが、毎回とは限りません。

この記事では、うちで入れた直し方を 3 つ紹介します。いちばん効いたのは 2 つ目の「スキルを使っていない返事は、仕上げの前に止める」です。

## 1. ルールに「この仕事ではこのスキルを使う」と書く

まず CLAUDE.md（または毎回読むルールのファイル）に、仕事とスキルの組み合わせを書きます。そのまま写せる 1 行はこれです。

```text
〇〇の仕事では、必ず △△ のスキルを使って。終わったら、使ったスキルを1行で書いて。
```

例：

```text
Instagram の投稿を作るときは、必ず ig-reel と ig-caption のスキルを使って。終わったら、使ったスキルを1行で書いて。
```

ただ、CLAUDE.md に書くだけでは強制にはならず、長い作業の途中で忘れることがあります。報告の「使ったスキル」も AI の自己申告です。そこで、実際に呼んだかを記録で確かめる 2 つ目を足しました。

## 2. スキルを使っていない返事は、仕上げの前に止める（Stop フック）

Claude Code の hooks には、AI が返事を終えようとする時に動く **Stop** があります。ここで「決めた仕事なのに、この返事でスキルを 1 つも呼んでいない」なら、返事を止めてやり直させます。

Stop フックには、会話の記録のファイル（`transcript_path`）が渡されます。記録の中から、人が打った最後の依頼と、その後に AI が `Skill` ツールで呼んだスキルの名前を探します。

```js:.claude/hooks/skill-stop-check.mjs
#!/usr/bin/env node
// 決めた仕事なのに、この返事でスキルを1つも呼んでいなければ、返事を止めてやり直させる
import fs from 'node:fs';

// 「この言葉が依頼に入っていたら、このスキルのどれかを使う」
const RULES = [
  { words: /インスタ|Instagram|リール|キャプション/i, skills: ['ig-reel', 'ig-caption', 'ig-viral'] },
  { words: /見出し|コピー|LP/, skills: ['copywriting'] },
];

const input = JSON.parse(fs.readFileSync(0, 'utf8') || '{}');
if (input.stop_hook_active) process.exit(0); // 1回止めた後は止めない（止め続けないため）

const lines = fs.readFileSync(input.transcript_path, 'utf8').split('\n').filter(Boolean)
  .map((l) => { try { return JSON.parse(l); } catch { return null; } }).filter(Boolean);

// 人が打った最後の依頼（ツールの結果ではない user の行）を探す
const isHuman = (e) => e.type === 'user' && (typeof e.message?.content === 'string'
  || (Array.isArray(e.message?.content) && !e.message.content.some((c) => c.type === 'tool_result')));
let last = -1;
for (let i = lines.length - 1; i >= 0; i--) if (isHuman(lines[i])) { last = i; break; }
if (last < 0) process.exit(0);
const c = lines[last].message.content;
const ask = typeof c === 'string' ? c : c.filter((x) => x.type === 'text').map((x) => x.text).join('\n');

const rule = RULES.find((r) => r.words.test(ask));
if (!rule) process.exit(0);

// その依頼の後で、Skill ツールで呼んだスキルの名前を集める
const used = lines.slice(last + 1)
  .flatMap((e) => (e.type === 'assistant' && Array.isArray(e.message?.content) ? e.message.content : []))
  .filter((b) => b.type === 'tool_use' && b.name === 'Skill').map((b) => String(b.input?.skill || ''));
if (used.some((s) => rule.skills.some((k) => s === k || s.endsWith(`:${k}`)))) process.exit(0);

console.log(JSON.stringify({
  decision: 'block',
  reason: `この仕事では、スキル（${rule.skills.join('・')}）のどれかを使う決まりです。Skill ツールで呼んでからやり直し、最後に「使ったスキル：…」を1行書いてください。`,
}));
```

`.claude/settings.json` に登録します。

```json:.claude/settings.json
{
  "hooks": {
    "Stop": [
      { "hooks": [{ "type": "command", "command": "node .claude/hooks/skill-stop-check.mjs" }] }
    ]
  }
}
```

`RULES` の言葉とスキルの名前は、自分の仕事に合わせて書きかえてください。止めたときは `decision: "block"` と理由を返すので、AI はその理由を読んで、スキルを呼んでからやり直します。

### 試したこと

この例は、作った会話の記録で次の 5 通りを試して、思ったとおりに動くことを確かめました。

| 会話の中身 | 結果 |
|---|---|
| Instagram の依頼で、スキルを呼ばずに返事 | 止まる |
| 同じ依頼で、ig-reel を呼んでから返事 | 通る |
| 1 回止めた後（`stop_hook_active`） | 通る（止め続けない） |
| 決めた仕事ではない依頼 | 通る |
| プラグインのスキル（`名前:ig-caption`）を呼んだ | 通る |

### 気をつけること

- **止めるのは 1 回だけ**にしています（`stop_hook_active` のとき）。止め続けると返事が終わらなくなるためです。
- 依頼の言葉で仕事を見分けているので、言葉の選び方で止まりすぎたり、止まらなかったりします。最初は止まる言葉を少なくして、様子を見ながら足すのがおすすめです。
- 記録のファイルの形は、Claude Code の版で変わる可能性があります。動かなくなったら、記録の 1 行を開いて形を確かめてください。

## 3. 報告に「使ったスキル」を 1 行書かせる

最後に、返事の終わりに「使ったスキル：…」を 1 行書かせます。2 つ目の止める理由にもこの 1 行を入れているので、止められた後のやり直しでも書くようになります。

人が読み返すときに、どのスキルで作った物かがすぐ分かり、使っていない回にも気づけます。

## まとめ

- スキルは、入れただけでは毎回使われないことがある。
- ルールに「この仕事ではこのスキル」と書き、**Stop フックで使っていない返事を止め**、報告に「使ったスキル」を 1 行書かせる。
- うちでは、これを入れてから、スキルを使わずに返事を終えようとすると一度止められ、スキルを呼んでやり直すようになりました（止めるのは1回だけ・決めた仕事の言葉が入っているときだけ）。
