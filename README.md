# ecom-ads — Claude Skill

Generate 4 scroll-stopping e-commerce ad creatives from a single product photo.

## What it does
Runs a full DTC creative pipeline inside Claude:
1. Deep customer research (Reddit, Amazon, TikTok)
2. Competitor ad scraping via Facebook Ads Library
3. 4 creative briefs with punchy headlines
4. Reference image sourcing
5. Image generation via Nano Banana 2 (Gemini)
6. Campaign brief with funnel recommendations

## Install
Drop `SKILL.md` into `~/.claude/skills/ecom-ads/SKILL.md`, then invoke with `/ecom-ads <product>`.

## Required API keys
- `GEMINI_API_KEY` (required — image generation)
- `TAVILY_API_KEY` (optional — falls back to web search)
- `SCRAPE_CREATORS_API_KEY` (optional — competitor ads)
