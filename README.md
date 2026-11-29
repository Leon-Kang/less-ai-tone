# less-ai-tone

English | [简体中文](#简体中文) | [日本語](#日本語)

Agent Skill and standalone writing rules for English, Simplified Chinese, and Japanese that strip common LLM stylistic habits while keeping facts, numbers, and uncertainty intact.

Each reference file is written in its target language to address the syntax, rhythm, and discourse habits specific to that language.

## Repository layout

```text
less-ai-tone/
├── SKILL.md            # Agent Skills router (loads only the target language file)
└── references/
    ├── en.md           # English prose rules
    ├── zh.md           # Simplified Chinese prose rules
    └── ja.md           # Japanese prose rules
```

## Design principles

1. Explicit conflict priority. Every file enforces the same precedence when rules collide:
   `factual & epistemic accuracy > author intent, task scope & house style > natural expression > genre fit > removing AI tells`.
   A style guide, writing sample, or format convention supplied by the user or the project always wins over these rules.
2. Separate drafting from editing. When drafting from scratch, lead with concrete claims and skip decorative metaphors. When editing an existing draft, keep every fact, number, quote, and level of certainty (`may`, `likely`, `可能`, `かもしれない`) unchanged in both directions, and check this item by item before returning.
3. Narrow scope. A "remove AI tone" request changes only AI stylistic habits; a general polish request may also fix clear typos and grammar errors. Sentences that already read naturally stay untouched, and the agent reports what it changed and what it kept, unless the user wants the text alone or a downstream program consumes the output directly.
4. Target language-specific structural habits instead of naive word banlists:
   - English ([`references/en.md`](./references/en.md)): unprompted contrasts, `rather than` crutches, shallow trailing `-ing` clauses, inflated copulas, redundant bold-colon lists, and summary closers.
   - Chinese ([`references/zh.md`](./references/zh.md)): unprompted "不是 A，而是 B" reversals, throat-clearing colons, awkward Europeanized modifiers, synonym cycling within a paragraph, and tech-media moralizing at the end.
   - Japanese ([`references/ja.md`](./references/ja.md)): uniform sentence and paragraph rhythm, inanimate subjects taking human verbs (`データが物語る`), abstract buzzwords (`解像度`, `手触り`), and `〜といえます` closers.
5. Prevent overcorrection. Each file whitelists normal expressions that human writers use regularly, such as `Note that` in English, rhetorical questions and `这意味着` in Chinese, and `体言止め` (in essays/blogs), `最後に`, and `まさに` in Japanese.

## Usage

### Agent Skills CLI (Claude Code, Codex, Cursor, OpenCode)

```bash
npx skills add Leon-Kang/less-ai-tone
```

The root [`SKILL.md`](./SKILL.md) detects the prose language and loads only the matching file under `references/`.

### Cursor Rules (`.mdc`)

Each file under `references/` includes Cursor frontmatter (`description` + `alwaysApply: false`), so you can drop individual languages into `.cursor/rules/` for on-demand agent loading or manual `@less-ai-tone-*` mentions:

```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/Leon-Kang/less-ai-tone/main/references/en.md -o .cursor/rules/less-ai-tone-en.mdc
curl -fsSL https://raw.githubusercontent.com/Leon-Kang/less-ai-tone/main/references/zh.md -o .cursor/rules/less-ai-tone-zh.mdc
curl -fsSL https://raw.githubusercontent.com/Leon-Kang/less-ai-tone/main/references/ja.md -o .cursor/rules/less-ai-tone-ja.mdc
```

Set `alwaysApply: true` on your primary language if you want it active in every session, or download only the languages you use.

### `CLAUDE.md` / `AGENTS.md` / ChatGPT

Copy the body below the YAML frontmatter (`---`) into `CLAUDE.md`, `AGENTS.md`, Claude Project Instructions, or ChatGPT Custom Instructions.

## 简体中文

面向英文、简体中文、日文三语的去 AI 腔 Agent Skill 与独立写作规则。每份规则均使用目标语言编写，直接针对该语种的句法与篇章习惯，而非简单互译禁用词表。

- 入口路由：[`SKILL.md`](./SKILL.md)（支持 `npx skills add Leon-Kang/less-ai-tone` 一键安装，按需只加载当前语种）
- 中文规则：[`references/zh.md`](./references/zh.md)（技术博客、项目复盘、方案文档、长文润色）
- 英文规则：[`references/en.md`](./references/en.md)（文档、PR 描述、博客、邮件）
- 日文规则：[`references/ja.md`](./references/ja.md)（技术文章、PR 说明、设计文档、博客、邮件）

### 设计重点

- 明确的冲突优先级：`事实与确定性准确 > 作者原意、任务要求与指定风格规范 > 中文自然顺口 > 文体适配 > 消除 AI 痕迹`，低优先级不得破坏高优先级。用户或项目给了风格指南、写作样本或格式规范时，以它为准。
- 区分从零起草与修改成稿：起草时不编造装饰性比喻；改稿时严守最小改动与信息守恒，双向保留数字、专名、直接引语与确定性程度，并在返回前逐项核对。
- 范围克制：只要求去 AI 味时只改 AI 痕迹，要求整体润色时才顺带修正错别字和语病；读着自然的句子不动，改完说明改了什么、刻意保留了什么（用户只要正文或下游程序直接使用结果时，不附说明）。
- 压住句法套路与结尾升华：清理翻案腔（含跨句变体）、预告式冒号、拗口欧化修饰、同段同义词轮换，要求把具体内容说完就停，不拔高到行业意义。
- 防矫枉过正：保留设问句、“这意味着”、“一、二、三”序数小标题、三个顺口短词的顿号并列、长文里帮读者认路的过渡句等正常中文表达。

## 日本語

英語・中国語（簡体字）・日本語それぞれの文章からAI特有の書き癖や翻訳調を抑えるための Agent Skill および執筆・推敲ルール集です。言語ごとにAIのクセが異なるため、言語別で設計しています。

- ルーター：[`SKILL.md`](./SKILL.md)（`npx skills add Leon-Kang/less-ai-tone` で導入可能。対象言語のファイルのみを読み込みます）
- 日本語ルール：[`references/ja.md`](./references/ja.md)（技術記事、PR説明、設計書、ブログ、メール）
- 英語ルール：[`references/en.md`](./references/en.md)
- 中国語ルール：[`references/zh.md`](./references/zh.md)

### 特徴

- 明確な優先順位：`事実・数値・確信度の正確さ ＞ 書き手の意図・依頼範囲・指定された文体規約 ＞ 日本語の自然さ ＞ 文体適合 ＞ AI特有のクセの除去` を徹底し、下位の規則のために上位を崩しません。ユーザーやプロジェクトの文体ガイドがあれば、そちらを優先します。
- 新規執筆と推敲の分離：推敲時は元にない事実・数値・意見を足さず、「かもしれない」「未検証」などの確信度も双方向でそのまま保ち、返す前に1つずつ確かめます。
- 範囲を絞った推敲：「AI臭さを消して」という依頼ではAI特有のクセだけを直し、自然に読める文には触りません。直した箇所と、あえて残した箇所を報告します（本文だけを求められた場合や、下流のプログラムが結果をそのまま使う場合は報告を付けません）。
- 日本語固有のクセに対処：均一すぎる文長・段落リズム、無生物主語＋人間動詞（「データが物語る」）、大仰な抽象語（「解像度」「手触り」）、文末の総括（「〜といえます」「今後の展開が注目されます」）を抑えます。
- 過剰修正の防止：人間の文章でも自然に使われる「体言止め」（エッセイ・ブログの場合）、「最後に」「まさに」、長い記事で構成を伝える一文、定着した漢語・外来語を機械的に削りません。

## Acknowledgments

The rules draw on findings, ideas, and word lists from the projects and studies below. All examples in this repository are original.

- English: [blader/humanizer](https://github.com/blader/humanizer), [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing), [Mnemosyne Research Labs: *We measured what gives away AI writing* (2026)](https://mnemosyneresearch.com/findings/what-gives-away-ai-writing), and the [Opace Research index](https://github.com/OpaceDigitalAgency/opace-ai-content-checker-detector/blob/main/docs/RESEARCH-INDEX.md)
- Chinese: [larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) by shiujan (CC BY-NC 4.0; only its published statistical findings are referenced, no text is reused)
- Japanese: [coji/natural-japanese](https://github.com/coji/natural-japanese) and its [Zenn write-up](https://zenn.dev/coji/articles/natural-japanese-ai-smell-lint), [iKora128/stop-ai-slop-jp](https://github.com/iKora128/stop-ai-slop-jp), [yourbright-jp/humanizer-jp](https://github.com/yourbright-jp/humanizer-jp), and [DebateCross (2026)](https://debatecross.com/notes/ai-like-writing-features)

## License

[MIT](./LICENSE)
