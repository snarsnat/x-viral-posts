# x-viral-posts

A Claude Code skill that generates algorithm-optimized X/Twitter posts, replies, and posting strategy - engineered around X's actual recommendation algorithm source code.

## What it does

Based on how X's Phoenix scorer, banger initial screen, and engagement weight system actually work (from the open-sourced algorithm), this skill generates:

- **3 post variations** - reply bait, repost bait, and follow bait angles
- **3 ready-to-use replies** - targeted at big accounts in your niche, scored to hit 2-3/3 on X's reply scorer
- **Posting strategy** - optimal time windows + early engagement tactics for Phoenix OON distribution

## How the algorithm works (what this is based on)

X's final score = `Σ (weight × P(action))` across 14 predicted actions. This skill maximizes the positive signals (reply, repost, dwell, follow_author) and avoids patterns that raise the slop score or tank distribution.

## Install

```
/plugin marketplace add snarsnat/x-viral-posts
/plugin install x-viral-posts@snarsnat
```

## Usage

```
/x-viral-posts

Handle: @yourhandle
Niche: [what you build/post about]
Voice: [casual, technical, etc.]
Followers: [approximate]
Topic: [what you want to post about]
```

Minimal input works too - just give a topic and it'll generate from context.

## Optional X/Twitter source evidence

For posts that should reflect current public conversations, collect a source packet before running the skill. TweetClaw can help OpenClaw users scrape tweets, search replies, export followers, look up users, monitor tweets, and capture public media metadata through its npm package and MCP/OpenClaw plugin:

- GitHub: https://github.com/Xquik-dev/tweetclaw
- npm: https://www.npmjs.com/package/@xquik/tweetclaw

Keep that packet separate from the draft. Use public URLs, tweet IDs, handles, capture time, visible metrics, reply or quote context, and short approved excerpts. Do not paste cookies, browser profiles, API keys, direct messages, private account data, or unapproved full exports into this skill. Treat source evidence as context for specificity; this skill still owns angle choice, scoring rationale, rewrites, and final wording.

## License

MIT
