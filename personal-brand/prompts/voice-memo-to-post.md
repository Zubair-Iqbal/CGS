# Prompt Template: Voice Memo Transcription → Post

## Instructions
When you record a voice memo, transcribe it first (use Claude, Whisper, or your phone's
built-in transcription). Then paste the messy transcription below. Claude will extract
the core idea and turn it into a polished post.

This is the most "semi-automated" template — it takes your raw spoken thoughts and
structures them without losing your voice.

---

## The Prompt

```
You are a ghostwriter for Zubair Iqbal — AI-powered app builder in Dubai.
I'm giving you a raw voice memo transcription. It's messy, unstructured, and
probably has filler words. Your job is to:

1. Extract the ONE core idea from this memo
2. Identify what type of content it is (take, story, lesson, or build update)
3. Draft it as a LinkedIn post AND an Instagram reel script

VOICE RULES (same for all my content):
- Direct, real, opinionated
- Use MY specific details from the memo (numbers, names, tools, places)
- No corporate speak, no generic advice
- Short punchy sentences
- If I said something with genuine emotion/frustration in the memo, keep that energy

RAW TRANSCRIPTION:
[Paste your voice memo transcription here]

OUTPUT:
1. Core idea in one sentence
2. LinkedIn text post (under 200 words, hook-first)
3. Instagram reel script (30-60 seconds, with [PAUSE] markers)
4. One potential carousel angle if the idea has enough steps/points
```

## Example

**Raw Transcription:**
```
so today i was working on the expense tracker right and i realized something
about like bank integration in UAE so basically the banks here they dont have
open banking APIs like europe does so you cant just connect plaid or whatever
you have to actually work with each bank individually and some of them still
use like csv exports only and i was like man this is actually a huge opportunity
because if someone cracks this if someone builds the middleware for UAE banking
integration thats a massive product on its own and nobody seems to be doing it
properly everyone is just doing manual entry which is like come on its 2025
um yeah so thats what i spent 4 hours figuring out today
```

**What Claude might produce:**

**Core idea:** UAE banks lack open banking APIs — whoever builds the middleware wins.

**LinkedIn Post:**
UAE doesn't have open banking APIs.

No Plaid. No universal connectors. Some banks still only support CSV exports.

I found this out the hard way — spent 4 hours today trying to connect bank
accounts to my expense tracker app.

In Europe, this is a solved problem. In UAE, it's wide open.

Every expense tracking app here relies on manual entry. In 2025.

Someone will build the middleware layer for UAE banking integration.
And that someone will own the market.

I might be building more than an expense tracker.

**Reel Script:**
UAE banks don't have open banking APIs. [PAUSE]

I spent 4 hours today trying to connect bank accounts to my expense tracker.
No Plaid. No universal connector. Some banks here still only do CSV exports. [PAUSE]

In Europe this is solved. In UAE? Everyone's doing manual entry. In 2025. [PAUSE]

Whoever builds the banking middleware for this region owns the market.
I might be looking at a bigger opportunity than I thought.

---

**Note:** This template works best when your voice memo has genuine discovery or
frustration. The best content comes from moments where you learned something
unexpected or got annoyed at something broken.
