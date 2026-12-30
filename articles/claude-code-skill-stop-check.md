---
title: "Claude Code のスキルを毎回自動で使わせる3つ（入れるだけでは使われない）"
emoji: "🧰"
type: "tech"
topics: ["claudecode", "ai", "自動化", "hooks"]
published: false
---

Claude Code に、Instagram の投稿づくり用のスキルを 13 個入れていました。台本・説明文・手本の調べ方など、それぞれに手順が書いてあるスキルです。

ところが、**AI は毎回はスキルを使っていませんでした**。依頼に合うスキルがあるのに、呼ばずに自分の考えだけで書いて返してくる回がありました。

「入れておけば自動で使われる」は思い込みでした。この記事では、毎回自動で使わせるためにうちで入れた 3 つを紹介します。

## なぜ毎回は使われないのか

Claude Code の公式の説明（[Skills](https://code.claude.com/docs/en/skills)）には、こう書かれています。

> Claude uses skills when relevant, or you can invoke one directly with `/skill-name`.

> the `description` helps Claude decide when to load the skill automatically.

つまり AI は、スキルの**説明文（`description`）を見て、今の依頼に合いそうな時だけ**スキルを読み込みます。説明文があいまいだと「合いそう」と判断されず、使われません。

## 1. スキルの説明文に「いつ使うか」をはっきり書く

`SKILL.md` の先頭の `description` に、何をするかだけでなく**使う場面**を書きます。公式の説明でも、呼ばれない時は「人が自然に言う言葉が説明文に入っているか確かめる」ように書かれています（Check the description includes keywords users would naturally say.）。

うちのリールの台本用のスキルは、説明文にこう書いてあります（抜粋）。

```text
Use whenever the user wants a Reel, a short-form video script, a hook, a voiceover, "make a reel about X" ...
```

日本語で書くなら、たとえばこうです。

```yaml:.claude/skills/reel-script/SKILL.md
---
name: reel-script
description: Instagram のリールの台本を作る。リール・台本・ショート動画・つかみ・ナレーションを頼まれた時は、必ずこのスキルを使う。
---
```

## 2. CLAUDE.md に「この仕事ではこのスキル」と 1 行書く

CLAUDE.md は、AI が毎回読む決まりのファイルです。ここに仕事とスキルの組み合わせを 1 行書きます。

```text
Instagram の仕事では、答える前に必ず ig-reel のスキルを使う。
```

1 と 2 で、スキルが呼ばれやすくなります。ただ、どちらも「AI が判断して使う」ことに変わりはなく、長い作業の途中では抜けることがありました。そこで 3 つ目で、**抜けても終われない**ようにしました。

## 3. フックで、合うスキルを毎回伝え、使わずに終わろうとしたら止める

hooks は、決まった時に自動で動く仕組みです。2 つ使います。

### 3-1. 依頼を打つたびに、使うスキルを伝える（UserPromptSubmit）

`UserPromptSubmit` のフックが終了コード 0 で標準出力に書いた文は、AI が読む文脈に足されます（[Hooks](https://code.claude.com/docs/en/hooks)）。依頼の言葉に合うスキルの名前を、毎回ここで伝えます。

```js:.claude/hooks/skill-hint.mjs
#!/usr/bin/env node
// 人が依頼を打つたびに、依頼の言葉に合うスキルの名前を AI に伝える（UserPromptSubmit）
import fs from 'node:fs';

// 「この言葉が依頼に入っていたら、このスキルを使う」（skill-stop-check.mjs と同じ表）
const RULES = [
  { words: /インスタ|Instagram|リール|キャプション/i, skills: ['ig-reel', 'ig-caption', 'ig-viral'] },
  { words: /見出し|コピー|LP/, skills: ['copywriting'] },
];

const input = JSON.parse(fs.readFileSync(0, 'utf8') || '{}');
const hit = RULES.filter((r) => r.words.test(String(input.prompt || '')));
if (hit.length) {
  // 終了コード 0 で標準出力に書いた文は、AI が読む文脈に足される
  console.log(`この依頼で使うスキル：${hit.flatMap((r) => r.skills).join('・')}（Skill ツールで呼んでから答える）`);
}
```

### 3-2. スキルを使わずに返事を終えようとしたら止める（Stop）

AI が返事を終えようとする時に動く `Stop` のフックで、「決めた仕事なのに、この返事でスキルを 1 つも呼んでいない」なら `decision: "block"` を返して、やり直させます。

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
  reason: `この仕事では、スキル（${rule.skills.join('・')}）のどれかを使う決まりです。Skill ツールで呼んでからやり直してください。`,
}));
```

`.claude/settings.json` に 2 つとも登録します。

```json:.claude/settings.json
{
  "hooks": {
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "node .claude/hooks/skill-hint.mjs" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "node .claude/hooks/skill-stop-check.mjs" }] }
    ]
  }
}
```

`RULES` の言葉とスキルの名前は、自分の仕事に合わせて書きかえてください（2 つのファイルで同じ表にします）。

### 試したこと

作った会話の記録と依頼の文で、次を試して思ったとおりに動くことを確かめました。

| 試した事 | 結果 |
|---|---|
| 「リールの台本を作って」を打つ（skill-hint） | 「この依頼で使うスキル：ig-reel・…」が出る |
| 決めた仕事ではない依頼を打つ（skill-hint） | 何も出ない |
| Instagram の依頼で、スキルを呼ばずに返事（skill-stop-check） | 止まる |
| 同じ依頼で、ig-reel を呼んでから返事 | 通る |
| 1 回止めた後（`stop_hook_active`） | 通る（止め続けない） |
| 決めた仕事ではない依頼 | 通る |
| プラグインのスキル（`名前:ig-caption`）を呼んだ | 通る |

### 気をつけること

- **止めるのは 1 回だけ**にしています（`stop_hook_active` のとき）。止め続けると返事が終わらなくなるためです。
- 依頼の言葉で仕事を見分けているので、言葉の選び方で止まりすぎたり、止まらなかったりします。最初は言葉を少なくして、様子を見ながら足すのがおすすめです。
- 会話の記録のファイルの形は、Claude Code の版で変わる可能性があります。動かなくなったら、記録の 1 行を開いて形を確かめてください。

## まとめ

- スキルは、入れただけでは毎回使われない。AI は説明文を見て、合いそうな時だけ使う。
- ① 説明文に使う場面を書く ② CLAUDE.md に「この仕事ではこのスキル」と 1 行 ③ フックで毎回伝えて、使わずに終わろうとしたら止める。
- うちでは今、Instagram の仕事でスキルを使わずに返事を終えようとすると一度止められ、スキルを呼んでからやり直すようになっています。
