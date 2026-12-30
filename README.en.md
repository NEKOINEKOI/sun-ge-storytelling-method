# sun-ge-storytelling-method

<!-- TOMOAI:LANG:BEGIN -->
[中文](README.md) · **English**
<!-- TOMOAI:LANG:END -->

Sun Ge's communication-master storytelling method — write a story the way Sun Ge tells it. The story can be already drafted or still just an idea.

Numbers replace adjectives, restraint replaces lyricism, the most painful point is passed over in one line, and the ending does not state the theme.

You give the material, it produces the draft. Complete material gets a different telling; incomplete material is filled first — **added parts are listed and marked so you can delete or edit them.**

## Before / after

Original material:

> 更要命的是，明天就要给顾客的定制源文件也没了。

Rewritten:

> 明天要交付给顾客的定制源文件，也没了。

Only five characters changed. The original urges the reader to worry; the rewrite lets the reader worry on their own — that is the core of this method.

Here is a longer passage. Material:

> 前后用了两个恢复工具，一个是三方叫 R-Studio，另外一个是微软自己的 Windows File Recovery。所有流程都足够顺利，然后一打开才发现完全不是那么回事。好消息是所有文件都找回来了，坏消息是全都损坏了。

Rewritten:

> 我用两个工具找回。先是 R-Studio 扫分区，扫完举到屏幕前看一眼，再换 Windows File Recovery 扫一遍。先是快速，再深度，最后把认出来的文件名一个一个对着看。
>
> 挖出来不少。全坏了。txt 是乱码，没有一个能打开。

"Used two tools" is broken into the actual steps; the "good news / bad news" turn is removed entirely, leaving only the result.

Full before/after comparisons are in `references/examples.md`.

## How to use

Depends on what you have:

| What you have | Say this |
|---|---|
| A written experience / finished draft | "Rewrite it in Sun Ge's tone" |
| Outline / fragments / bullet points | "Use Sun Ge's storytelling method to turn this into a complete story" |
| Only an idea | "I want to write a story about XX, told the way Sun Ge tells it" |

**Messy material is fine.** Out-of-order timeline, stream of consciousness, one sentence here and a whole paragraph there — it first breaks the fragments apart, rearranges them into a beginning-development-turn-conclusion skeleton, then changes the telling.

It asks about gaps; what must be filled but cannot be asked about is marked — **it never silently invents for you.**

## Three intensity levels

| Level | What it uses | Best for |
|---|---|---|
| Light | Calm tone + action restraint + a few numbers | Just toning down lyrical phrasing |
| Standard (default) | + numeric anchors, motif recurrence, time cuts, third-party devices | Most rewrites |
| Full style | + complete five-act structure, high-density techniques, all signature moves | Pursuing maximum texture |

Rules like "a motif must appear ≥3 times" or "must have five acts" belong only to Full style; other levels treat them as optional intensity — otherwise every subject comes out of the same mold.

## Installation

```bash
git clone https://github.com/NEKOINEKOI/sun-ge-storytelling-method ~/.workbuddy/skills/sun-ge-storytelling-method
```

## What it will not do

- **Never invent silently**: asks first; what must be filled but cannot be asked about is listed and marked for you to delete or edit.
- **Keep fact and fiction separate**: for true stories, facts / numbers / dialogue come only from you; for fictional stories, scene details may be added but are likewise marked.
- **No padding**: finished length is determined by the material; nothing is added to hit a word count.
- **No fabricated numbers**: missing numbers stay fuzzy ("I stopped counting after the twentieth"); approximations are not made exact ("100+ GB" does not become "103GB").
- **No commentary or moralizing**: the ending returns to the motif and closes, with no life lessons, era reflections, calls to action or thematic punchlines.
- **No ready-made sentences**: no reuse of distinctive sentences, motif combinations or plot order from existing works; only abstract mechanisms.
- **No internet slang in the narrative**: playful phrasing breaks the cold tone; if the material contains memes, strip the meme and keep the fact.

## Have your own voice? Use the hybrid version

Pure cold narration can grind away your own voice. If you are a creator with an established conversational persona, use the **hybrid version**:

- **Keep the skeleton**: numeric anchors, motif echo, third-party devices, inverse length ratio, motif-closure ending, process paragraphs
- **Put back your voice**: filler words, your memes, short judgments, interaction with readers
- **Do not put back**: long commentary and moralizing, or explaining emotions (both are red lines and apply to the hybrid too)

One-line criterion: **delete all voice markers and what remains should still be a solid piece of cold narration.**

See Appendix A of `rewrite-protocol.md` for the concrete procedure.

## Self-check

After rewriting, score against the 10-point table at the end of `references/rewrite-protocol.md`, focusing on the three signature moves (process-level intimacy, motif evolution, third-party devices) and any fabricated numbers (automatic fail).

<!-- TOMOAI:FOOTER:BEGIN -->
---

## About the Author & License

I'm Zhijing (TOMOAI), an AI content creator behind the WeChat Official Account and WeChat Channels account "智井AI", covering hands-on AI tool reviews and practical workflows.

This project and all other TOMOAI open projects are **for personal learning and self-use only. No commercial use** (including but not limited to selling, renting, integrating into paid products, offering paid services, or using in a commercial environment). Third-party dependencies, tools and assets keep their own licenses. See [LICENSE](LICENSE) for details.

<div align="center">

| WeChat Official Account · 智井AI | WeChat Channels · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI WeChat Official Account" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI WeChat Channels" width="220" /> |

Scan to follow for AI tool reviews and practical updates. Star the repo if it helps.

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->
