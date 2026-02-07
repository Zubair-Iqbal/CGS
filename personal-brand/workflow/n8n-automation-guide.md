# n8n Automation Guide (Future Setup)

## Overview

This is a guide for when you're ready to automate parts of the content pipeline.
Right now, the manual workflow (Google Doc → Claude → Canva → Post) works fine for
3-4 LinkedIn posts and 2-3 reels per week. Automate only when the manual process
becomes a bottleneck, not before.

## What's Worth Automating

### Worth It
1. **Voice memo transcription** — Whisper API transcribes your voice memos automatically
2. **Note collection** — Pull notes from Google Docs into a structured format
3. **Draft generation** — Send raw notes to Claude API with your prompt templates
4. **Cross-posting** — Post the same content to Twitter/X when you repurpose LinkedIn

### Not Worth Automating
1. **Final editing** — Your voice check must be manual. AI can draft, you must edit.
2. **Canva design** — Carousel design needs your eye. Templates speed this up, not automation.
3. **Recording reels** — Obviously.
4. **Publishing timing** — You said you'll post manually. Fine. Keep it that way until volume demands otherwise.

## n8n Workflow Architecture

### Workflow 1: Voice Memo → Draft Post

```
Trigger: New file in Google Drive folder "Voice Memos"
    ↓
Node 1: Whisper API — Transcribe audio to text
    ↓
Node 2: Claude API — Apply linkedin-text-post prompt template to transcription
    ↓
Node 3: Google Docs — Append draft to "Content Drafts" doc with date and source tag
    ↓
Node 4: (Optional) Slack/Telegram notification — "New draft ready for review"
```

### Workflow 2: Raw Note → Multiple Drafts

```
Trigger: Manual trigger OR scheduled (daily at your work start time)
    ↓
Node 1: Google Docs API — Read latest entries from "Content Raw" doc
    ↓
Node 2: Claude API — For each note, generate:
         - LinkedIn text post draft
         - Carousel slide copy draft
         - Reel script draft
    ↓
Node 3: Google Docs — Write all drafts to "Content Drafts" doc, organized by date
```

### Workflow 3: LinkedIn → Twitter Repurpose

```
Trigger: Manual trigger (after you post on LinkedIn)
    ↓
Node 1: Input — Paste your LinkedIn post text
    ↓
Node 2: Claude API — Convert to Twitter thread using twitter-thread prompt template
    ↓
Node 3: Output — Formatted thread ready to copy-paste to Twitter
```

## Setup Requirements

### Tools Needed
- n8n (self-hosted or cloud) — Free tier works for this volume
- OpenAI API key (for Whisper transcription) — ~$0.006/minute of audio
- Anthropic API key (for Claude drafts) — ~$0.01-0.03 per draft
- Google Cloud credentials (for Docs/Drive API access)

### Estimated Monthly Cost
- n8n cloud starter: $20/month (or free if self-hosted)
- Whisper API: <$1/month (assuming 20-30 voice memos)
- Claude API: <$5/month (assuming 15-20 drafts)
- **Total: ~$25/month or ~$5/month if you self-host n8n**

## When to Set This Up

Don't set this up now. Set it up when:
1. You've posted manually for at least 4 weeks
2. You know which prompt templates work best for your voice
3. You've refined the templates based on what actually performs
4. The manual process feels like a bottleneck, not a learning opportunity

The manual phase is important because it teaches you what good output looks like.
If you automate too early, you won't catch when the AI produces generic content.

## Alternative: No n8n, Just Claude

If n8n feels like overkill, the entire system works with just:
1. Google Doc for capture
2. Claude (chat, not API) for processing
3. Canva for design
4. Manual posting

This is the recommended starting setup. n8n is a future optimization, not a requirement.
