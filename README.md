# x-viral-posts

A Claude Code skill that generates algorithm-optimized X/Twitter posts, replies, and posting strategy — engineered around X's actual recommendation algorithm source code.

## What it does

Based on how X's Phoenix scorer, banger initial screen, and engagement weight system actually work (from the open-sourced algorithm), this skill generates:

- **3 post variations** — reply bait, repost bait, and follow bait angles
- **3 ready-to-use replies** — targeted at big accounts in your niche, scored to hit 2-3/3 on X's reply scorer
- **Posting strategy** — optimal time windows + early engagement tactics for Phoenix OON distribution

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

Minimal input works too — just give a topic and it'll generate from context.

## License

MIT
