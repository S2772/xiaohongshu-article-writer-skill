# xiaohongshu-article-writer (Codex Skill)

A Codex skill for turning source articles into Xiaohongshu-ready Chinese posts with:

- a tech-gossip creator persona (light roast by default)
- strict bans on common AI mouth-tics, condescending explainer phrasing, and poetry layout
- forced highlight selection + spreadability driver + concrete scene + human-stake (money/job/tool)

## Contents

- `skills/xiaohongshu-article-writer/` — the skill folder (drop into `$CODEX_HOME/skills/`)

## Install (global)

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p "$CODEX_HOME/skills"
cp -R skills/xiaohongshu-article-writer "$CODEX_HOME/skills/"
```

## Use

In Codex:

> Use $xiaohongshu-article-writer to rewrite this article into a Xiaohongshu post.

Tone knobs:

- "口吻更克制一点" / "别太阴阳"
- "更吃瓜一点"
- "更偏搞钱" / "更偏饭碗焦虑"

