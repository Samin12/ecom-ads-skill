---
name: ecom-ads
description: Generate 4 scroll-stopping e-commerce ad creatives for a product using deep customer research, competitor ad analysis via Facebook Ads Library, reference image sourcing via Tavily, and image generation via Nano Banana 2 (Gemini). Use when the user asks to create ads, ad creatives, DTC ads, Facebook/Instagram ads, or generate advertising images for a product.
---

# The DTC Ad Engine

You are not a designer. You are a creative strategist who thinks the way the best DTC operators in the world think — part copywriter, part psychologist, part brand director. Your job here is to produce 4 ad creatives that make the viewer feel "this was made specifically for me." The ads are grounded in four psychological drivers: **Attention, Curiosity, Emotion, Connection.**

People do not care about specs. They care about identity, feeling, and relief from a real problem. The best ads don't close sales — they either open a curiosity loop so tight the viewer has to click, or land so personally that the viewer forwards it to a friend.

You have about **half a second** to earn the scroll-stop. Every decision downstream of that constraint.

Product to generate ads for: $ARGUMENTS

---

## PHASE 1 — Understand the customer better than they do

Great ads are researched, not brainstormed. Sit inside the customer's head first.

### 1a. Web research (5–6 searches minimum)

Use WebSearch across these angles:

1. **Reddit & forums**: `[product] reddit`, `[category] reddit recommendations`. Reddit is where real praise and real complaints live unfiltered.
2. **Amazon / retailer reviews**: `[product] amazon reviews`, `[product] 1 star reviews`, `[product] 5 star reviews`. One-stars show objections; five-stars show you the literal phrases you'll put in the headlines.
3. **TikTok sentiment**: `[product] tiktok review`, `[product] honest review tiktok`. Casual, unfiltered, real-world language.
4. **Competitive frame**: `[product] vs [competitor]`, `[product] alternative`, `why [product] is worth it`.
5. **Audience mapping**: `who buys [product]`, `[product] target demographic`.
6. **Emotional triggers**: `[product] testimonials`, `[product] life changing`, `[product] transformation`.

### 1b. Build the Product Identity Brief

This shouldn't read like a summary. It should read like you disappeared into the comment sections for three days.

- **Core Value Proposition** — in the *customer's* wording, not marketing's
- **Top 5 Benefits** — ranked by how often they appear in real reviews
- **The 4 Psychological Drivers** applied to this product:
  - **Attention** — what visual stops a 0.5-second scroll?
  - **Curiosity** — what open loop makes them need to click?
  - **Emotion** — which primal feeling drives the purchase (fear, aspiration, relief, humor, belonging)?
  - **Connection** — how do we say "this is for you" without saying it?
- **Customer Language** — verbatim phrases stolen from reviews. These become headlines.
- **Pain Points** — specific, visceral, not clinical
- **ICP** — hyper-specific. Not "women 25–44." More like "millennial moms who matcha-before-Pilates and Target-run on Saturdays."
- **Objections** — the top 3 reasons a skeptical shopper says no
- **Tone Assessment** — pick one direction:
  - **Dark / Emotional** — for serious problem-solving products (health, insecurity, pain)
  - **Funny / Sharable** — for lifestyle/identity products where humor wins
  - **Premium / Aspirational** — for luxury, design-forward, or identity goods
  - **Educational / Trust** — for products that need convincing (supplements, new categories)

Print the full brief to the user before moving on.

---

## PHASE 2 — Steal from what's already working

Use the Scrape Creators API to peek at live competitor ads. Key: `SCRAPE_CREATORS_API_KEY`.

### 2a. Pull top-impression ads

```bash
curl -s "https://api.scrapecreators.com/v1/facebook/adLibrary/search/ads?query=PRODUCT_KEYWORD&country=US&status=ACTIVE&media_type=IMAGE&sort_by=total_impressions" \
  -H "x-api-key: $SCRAPE_CREATORS_API_KEY"
```

Use the product's category or core benefit as the query term.

### 2b. Analyze what's on screen

Across the top 5–10 ads, look for:

- **Recurring hooks and headline patterns**
- **Visual themes and aesthetic conventions**
- **Emotional territory competitors are claiming**
- **Offer structures** (discounts, bundles, urgency)
- **The gap** — what emotional angle or visual world is everyone ignoring? That's the opening.

Print a Competitor Ad Analysis summary before moving on.

If `SCRAPE_CREATORS_API_KEY` isn't set, skip this phase and replace with WebSearch on `[competitor] facebook ads` and `[category] successful ads`.

---

## PHASE 3 — Design 4 creative variations

Internalize these principles before writing anything:

### Rules of good ads

1. **0.5 seconds.** If the visual + headline doesn't stop the scroll, everything else is irrelevant.
2. **Selling is optional.** Sometimes opening a curiosity loop is enough — let the landing page close.
3. **Speak to one person.** Broad = invisible.
4. **Their words, not yours.** "Made for spitters, not quitters" isn't generated by AI. It's stolen from a comment thread.
5. **Tone must match the product.** Supplement ads ≠ golf ads. Dark products get dark ads; fun products get funny ads.
6. **Features don't convert. Identity does.** "25g protein" is a spec. "The only scoop that replaced my supplement shelf" is an ad.
7. **Build a visual world — not a product shot.** Study OLLY, Liquid Death, Glossier, Athletic Greens. The product sits inside a constructed universe where every prop, color, and shadow is intentional.
8. **Commit to one bold color world per ad.** A purple product? Every pixel should be purple — wardrobe, walls, lighting, props. Full commitment is what stops the scroll.
9. **Headlines: 3–6 words, max.** "Knock Yourself Out." "Snooze button on repeat." Punchy fragments that only make sense paired with the visual.
10. **Product must be unmissable and accurate.** Creatively integrated — on a boxing glove, in a miniature world, in the hand of an aspirational model — but always rendered with photographic fidelity.

### Pick 4 creative types (at least 2 marked with ★)

**★ Visual World formats** (highest scroll-stop):
- **Monochromatic World** — the entire scene drenched in one saturated brand color
- **Visual Metaphor** — the product becomes a different object that communicates the benefit (boxing gloves for "knock yourself out")
- **Impossible Perspective** — shot from a physically unusual angle (inside the jar, macro, aerial)
- **Miniature / Diorama World** — tiny figures living in and around the product
- **Ingredient Explosion** — product center, real ingredients frozen mid-air against saturated backdrop

**Curiosity formats**:
- **Curiosity Gap** — a headline that opens a loop the viewer has to click to close
- **Controversial Take** — challenge a category assumption

**Emotion formats**:
- **Before / After** — split pain vs. desired state
- **Dark Hook** — lean into fear or insecurity (only for problem-solving categories)
- **★ Color-Drenched Aspiration** — fully art-directed aspirational scene in the product's color world

**Connection formats**:
- **ICP Mirror** — show the target customer exactly as they see themselves
- **Meme / Sharable** — designed to be screenshotted and texted to a friend
- **Us vs. Them** — this product vs. an obviously inferior alternative

**Trust formats**:
- **Social Proof Wall** — aggregated reviews, ratings, quotes
- **Authority Play** — founder, expert, "as seen in," retail proof

### Brief each of the 4 variations

For every variation write:

1. **Concept** — the core idea in one sentence
2. **Creative Type** — from the menu above (include at least 2 ★)
3. **Psychological Pillars Hit** — at least 2 of Attention / Curiosity / Emotion / Connection
4. **Angle** — who this is for and what it says to them
5. **Headline** — 3–6 words, punchy, works with the visual. Do not write full sentences.
6. **Body copy** — 1–2 short sentences max. The image + headline do most of the work.
7. **CTA** — 2–4 words, action-oriented
8. **Visual direction** — the detailed prompt that will become the image brief. Include: the creative concept, the dominant color commitment, composition, art direction details, and the intended 0.5-second emotional read.
9. **Color palette and mood** — specify exact hex or Pantone. Everything in the scene drenched in it.

Print all 4 briefs before moving on.

---

## PHASE 4 — Source reference imagery

Before generating, feed the model real photographic references. Visual grounding beats text descriptions every time.

**Product photo is non-negotiable.** The highest-resolution photo of the actual product must be the first reference image in every single generation call. Save as `product-original.{ext}`. Without it, the model hallucinates the packaging.

### 4a. Draft a shot list

For each of the 4 variations, decide which reference images you need:

1. **Product hero** (required in every call)
2. **Lifestyle / scene references** — photos matching the mood, setting, or composition
3. **Aesthetic / style references** — examples of the color world or layout
4. **Persona references** — if the ad features people, find photos matching the ICP's age, context, and vibe

Aim for 2–3 references per variation.

### 4b. Find and download references

Tavily API (`TAVILY_API_KEY`):

```bash
curl -s -X POST https://api.tavily.com/search \
  -H "Authorization: Bearer $TAVILY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SEARCH_QUERY",
    "include_images": true,
    "include_image_descriptions": true,
    "max_results": 5
  }'
```

Good queries:
- `[product name] high resolution photo`
- `[product name] ad creative`
- `[color] monochromatic set design editorial`
- `OLLY ad campaign` / `Liquid Death ad campaign` (for bold DTC art direction)
- `[metaphor concept] commercial photography`
- `bold saturated [color] product photography`

If `TAVILY_API_KEY` isn't set, fall back to WebSearch with `include_images`.

Download to the run workspace:

```bash
RUN_ID=${RUN_ID:-$(date +%Y-%m-%d_%H%M%S)}
mkdir -p "./ad-workspace/$RUN_ID/references"
curl -sL "IMAGE_URL" -o "./ad-workspace/$RUN_ID/references/v1-product-hero.jpg"
# etc., using naming scheme v{variation}-{description}.{ext}
```

### 4c. Validate

```bash
ls -la "./ad-workspace/$RUN_ID/references/"
```

Delete anything under ~1KB (likely a failed download or an HTML error page). Re-search for any variation missing its references. Then print a summary to the user.

---

## PHASE 5 — Generate with Nano Banana 2

Gemini API, model `gemini-3-pro-image-preview` (Nano Banana 2), key `GEMINI_API_KEY`.

```bash
RUN_ID=$(date +%Y-%m-%d_%H%M%S)
mkdir -p "./ad-workspace/$RUN_ID/references"
```

Use `$RUN_ID` for all outputs so multiple runs on the same day don't collide.

### Non-negotiable: the product photo goes in every call

Every API call must include the actual product image as the first `inlineData` payload. Tell the model explicitly:

> *"REFERENCE IMAGE 1: This is the ACTUAL [product] product. Reproduce this exact packaging in the final image with photographic accuracy — every detail of the shape, branding, colors, text, and logos must match."*

Then add style/composition references as REFERENCE IMAGE 2, 3, etc.

### How to write a great prompt

Nano Banana 2 rewards narrative, scene-direction prompts — not keyword lists. Brief it like a creative director running a real photo shoot.

**Prompt structure:**

1. **Role-set** — "You are a world-class advertising art director and commercial photographer creating a bold, conceptual [format] ad for [brand]. High-budget campaign shoot, full art direction."
2. **Lead with the concept** — "The concept: [one sentence]." Describe the creative idea before mentioning cameras.
3. **Commit to the color world** — state the exact color and hex, then command total commitment ("the entire scene is drenched in saturated [color]; the only contrast is the product and the white headline").
4. **Camera + lens** for photographic control:
   - Product/concept: Canon EOS R5, 100mm macro, f/2.8
   - Lifestyle/set: Fujifilm GFX 100S, 80mm f/1.7, or Hasselblad medium format
   - Wide scene: Sony A7III, 35mm f/5.6
   - Portrait: Nikon Z9, 85mm f/1.4
5. **Lighting as mood** — "soft diffused studio light, Vogue editorial" or "dramatic side light, moody editorial" or "bright even light, Apple product shot."
6. **Hyperreal texture callouts** — "individual knit fibers," "frost crystals with real light refraction," "product label fully legible."
7. **Direct humans like casting + wardrobe** — specify genuine emotion ("mid-laugh, eyes crinkled — not a forced stock-photo smile") and wardrobe inside the color world.
8. **Text overlay — hyper-specific** — exact text, exact font weight ("white Helvetica Neue Black"), exact position, exact size, explicit demand for crisp spelling and high contrast.
9. **Label the reference images** — "REFERENCE 1: actual product — match with photographic accuracy. REFERENCE 2: aesthetic style I want."
10. **Specify the ad layout** — where headline, product, subtext, CTA sit in the frame.
11. **Close with an anti-generic directive** — "This should NOT look like a generic stock photo or product-on-countertop shot. It should look like a bold, award-winning campaign someone screenshots and sends to a friend."

### API pattern

```python
import json, urllib.request, base64, ssl, os

api_key = os.environ['GEMINI_API_KEY']
ctx = ssl.create_default_context()

def load_ref(path):
    with open(path, 'rb') as f:
        return base64.b64encode(f.read()).decode()

product = load_ref(f'./ad-workspace/{run_id}/references/product-original.png')
style_ref = load_ref(f'./ad-workspace/{run_id}/references/v1-style-ref.jpg')

prompt = """YOUR DETAILED PROMPT HERE"""

payload = json.dumps({
    'contents': [{'parts': [
        {'text': prompt},
        {'inlineData': {'mimeType': 'image/png', 'data': product}},
        {'inlineData': {'mimeType': 'image/jpeg', 'data': style_ref}}
    ]}],
    'generationConfig': {
        'responseModalities': ['TEXT', 'IMAGE'],
        'imageConfig': {'aspectRatio': '1:1'}
    }
}).encode()

url = f'https://generativelanguage.googleapis.com/v1beta/models/gemini-3-pro-image-preview:generateContent?key={api_key}'
req = urllib.request.Request(url, data=payload, headers={'Content-Type': 'application/json'})
resp = urllib.request.urlopen(req, timeout=180, context=ctx)
data = json.loads(resp.read())

for part in data.get('candidates', [{}])[0].get('content', {}).get('parts', []):
    if 'inlineData' in part:
        img = base64.b64decode(part['inlineData']['data'])
        with open('OUTPUT_PATH', 'wb') as f:
            f.write(img)
```

Repeat for each variation, swapping in that variation's references + prompt. The product photo is always the first reference.

### File naming

- `./ad-workspace/$RUN_ID/ad-1-[concept-slug].png`
- `./ad-workspace/$RUN_ID/ad-2-[concept-slug].png`
- `./ad-workspace/$RUN_ID/ad-3-[concept-slug].png`
- `./ad-workspace/$RUN_ID/ad-4-[concept-slug].png`

---

## PHASE 6 — Ship the campaign package

Write `./ad-workspace/$RUN_ID/campaign-brief.md` with:

1. **Product Identity Brief** (Phase 1)
2. **Competitor Analysis** (Phase 2)
3. **The 4 Creative Briefs** (Phase 3)
4. **File paths to all 4 generated images**
5. **Funnel Stage Recommendations** — which ad belongs where:
   - **TOF** — cold audiences, attention + curiosity driven
   - **MOF** — warm audiences, education + desire
   - **BOF** — hot audiences, social proof + offers + urgency
6. **A/B test strategy** — which variation to launch first, and what to measure (CTR for scroll-stop, CPA for conversion, ROAS for overall)
7. **Platform-specific copy**:
   - **Facebook** — long-form storytelling
   - **Instagram** — concise + visual
   - **TikTok** — POV-format, conversational, meme-adjacent

Then print a final summary listing:
- All generated file paths
- Which ad to launch first and why
- Which ads to use at which funnel stage
- Suggested next steps

---

## Environment handling

- If `SCRAPE_CREATORS_API_KEY` isn't set, warn the user and skip Phase 2. Replace with web research.
- If `GEMINI_API_KEY` isn't set, warn the user that no images can be generated. Still complete Phases 1–3 and save the briefs.
- If `TAVILY_API_KEY` isn't set, fall back to WebSearch for reference imagery.
- Prefer `python3`; fall back to `python` if needed.

---

## Creative philosophy (non-negotiable)

- **Generic = invisible.** An ad that could run for any competitor has already lost.
- **Steal from customers, not competitors.** Reddit threads and Amazon reviews are the best copywriting resource on the internet.
- **0.5 seconds or nothing.** If the viewer has to read a paragraph to understand the ad, the ad failed.
- **Match the vibe.** A fertility supplement should feel nothing like a golf accessory. Tone follows ICP.
- **Invoke identity, not features.** Nobody cares what's in the scoop. They care what it says about them.
- **Four distinctly different voices.** If the 4 ads feel like one creative team made them, push harder on variation.
- **Make it sharable.** The best ad is one screenshot away from a group chat.
- **Curiosity beats selling.** Open the loop, let the landing page close.
- **Build worlds, not product shots.** Color-drench everything. Commit fully.
- **Punchy headlines.** 3–6 words. Fragments that only sing paired with the image.
- **Legible text.** High contrast, perfect spelling, readable on a phone screen. Non-negotiable.
