# 🎨 ecom-ads

> Turn one product photo into 4 scroll-stopping DTC ad creatives. Built as a Claude skill.

---

## ⚡ Quick Setup (the lazy way)

**Copy this entire `SKILL.md` file. Paste it into Claude. Say:**

> *"Help me set this skill up. Here's the file — walk me through what keys I need and store them safely on my machine."*

Claude will:

1. Ask you for the 3 API keys (links included below).
2. Save them into a shell environment file (`~/.zshrc` on Mac, `~/.bashrc` on Linux) so every future session picks them up automatically.
3. Tell you to restart Claude Desktop once, and you're done.

**⚠️ Security note — paste these keys carefully.** Treat them like passwords. After Claude stores them locally:

- Keys live only in your own shell config, never in this chat.
- **Rotate the keys after this setup call** from each provider's dashboard — a fresh key is always safer than a shared one.
- Never commit `.zshrc`, `.bashrc`, or any env file to Git.

---

## 🔑 The 3 Keys You'll Need

| # | Provider | What it does | Get key |
|---|----------|--------------|---------|
| 1 | **Google AI Studio** | Image generation (Nano Banana 2 / Gemini) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| 2 | **Tavily** | Web image search for reference aesthetics | [tavily.com](https://tavily.com) |
| 3 | **Scrape Creators** | Competitor ads from the Facebook Ads Library | [scrapecreators.com](https://scrapecreators.com) |

Gemini is the only **required** key. The other two have graceful fallbacks to Claude's built-in web search — but paying for them makes the output significantly better.

---

## 🧑‍🍳 What this actually does

Think of it like hiring a mini DTC creative team for 5 minutes:

- **Strategist** reads every Reddit thread, Amazon review, and TikTok comment about your product.
- **Competitive analyst** scrapes the top-impression competitor ads running right now.
- **Creative director** writes 4 fully different ad concepts — each with a punchy 6-word headline, ICP angle, and full visual direction.
- **Art director + photographer** generates the actual finished ad images using your real product photo as the reference.
- **Strategist** hands you back a campaign brief with funnel-stage recommendations, A/B testing strategy, and platform-specific copy.

All from one product photo and one sentence.

---

## 🚀 Running it

Once setup is complete, just talk to Claude:

```
Use the ecom-ads skill on this product photo:
/path/to/your/product.jpg
```

Or with a `/slash-command` invocation if your Claude setup supports it:

```
/ecom-ads 40oz pink insulated tumbler — photo at ~/Downloads/tumbler.heic
```

Outputs land in `./ad-workspace/<timestamp>/`:
- `ad-1-*.png` through `ad-4-*.png` (the four creatives)
- `references/` (the raw source imagery the model used)
- `campaign-brief.md` (the strategic wrap-up)

---

## 🔧 Manual install (if you'd rather do it yourself)

```bash
mkdir -p ~/.claude/skills/ecom-ads
curl -sL https://raw.githubusercontent.com/Samin12/ecom-ads-skill/main/SKILL.md \
  -o ~/.claude/skills/ecom-ads/SKILL.md
```

Then add this to `~/.zshrc` (or `~/.bashrc`):

```bash
export GEMINI_API_KEY="..."
export TAVILY_API_KEY="..."           # optional
export SCRAPE_CREATORS_API_KEY="..."  # optional
```

Restart Claude Desktop. Run the skill.

---

## 💸 Cost to run

- Claude Pro: ~$20/mo (required to run skills reliably)
- Gemini image generation: free tier covers casual use, then ~$0.03 / image
- Tavily: free tier (1,000 searches/mo) is plenty
- Scrape Creators: ~$29/mo (optional)

Realistic total: **$20/mo solo**, **$50/mo full stack**. Cheaper than a single hour of a freelance designer.

---

## 📁 Works for any product

Tumblers, candles, supplements, beauty, apparel, cookware, pet food, software — doesn't matter. The skill reads your product photo and infers everything. Drop in, generate, iterate.
