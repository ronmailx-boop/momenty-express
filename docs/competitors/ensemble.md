# Competitor: Ensemble (ensemblestudio.io)

Checked 28.11.2026 from the public site (/legal/privacy v1.21, /legal/events, /shop, /shop/growing-up, /shop/save-the-date-childhood).
Nothing below is a guess unless marked "estimate".

## Who
- Israeli sole trader (עוסק פטור; name in the privacy policy, section 1). Payments via Grow (Meshulam), prices in ₪.
- Not a growing-up specialist: an AI marketing studio for businesses ("brain" of the business, agents, ads reports, Instagram/Facebook publishing,
  digital presenter, brand film, credits plans). Plus a **"shop" of one-off consumer products, ordered and delivered over WhatsApp, no account**.
- Stack: Vercel (Frankfurt; video edit/render in Vercel Sandbox, Vercel Blob), Neon (DB, Frankfurt), Resend, PostHog, Twilio (WhatsApp), Telegram (ops alerts).
- AI: **fal.ai** -> **Kling and Seedance** for video (also MiniMax, ElevenLabs listed), Google Gemini (image edit, restore/colorize/expand old photos,
  trend search, WhatsApp free-text understanding), Anthropic Claude (agents; photo analysis and planning for the real-estate video), ElevenLabs (voiceover).

## Shop products (one-time, /shop)
| Product | Price | What |
|---|---|---|
| סרטון גדילה (growing up) | ₪99 | 3-5 photos by age, a growth transition between each pair, vertical, music only (no text, no voiceover), one bundled fix |
| סייב דה דייט מהילדות | ₪99 | two childhood photos + one couple photo today; AI makes a new photo of the two kids together and a clip of them growing into the couple |
| סייב דה דייט | ₪49 | |
| סרטון נדל״ן | ₪149 | |
| תמונות שחוזרות לחיים | (in the events terms, price not seen) | restore, colorize, expand and animate old family photos (up to 20); free demo of one photo, deleted after 24 h |

- Flow: pay on the site (email only) -> personal link -> WhatsApp chat: name, then 3-5 photos, a summary to approve -> video sent in the chat,
  "usually within 30 minutes of approving the summary". One bundled round of fixes.
- Kids' photos and generated clips deleted automatically after 30 days; download link valid 30 days.
- Old-photo product: a vision model compares the restored/animated face with the original; if it fails, the face is not animated.
  Children's photos taken less than 18 years ago get only a slow zoom, no face animation (except in growing-up and childhood save-the-date).

## Estimate: their cost per growing-up video (model unknown between Kling / Seedance)
- 2-4 transitions x ~$0.42 (Kling 3.0 Std 5 s on fal) = ~$1-2 + one fix round. ₪99 incl. VAT exempt (עוסק פטור, no VAT) -> very high margin, short product.

## What it means for Momenty Express
- Different segment: short (~20 s, 3-5 photos) WhatsApp gift, not a 1-6 min event film. Competes with our low end and the "gift" use.
- Ideas worth taking:
  - **WhatsApp ordering and delivery without an account** (pay -> link -> chat -> video in the chat). Fits our WhatsApp delivery lessons.
  - **Summary to approve before generating** (a cheap "brief" step before spending credits).
  - **Face-similarity check** (vision model: result face vs original) before accepting a clip.
  - **Childhood save-the-date** (two kids' photos -> kids together -> the couple today): a new occasion product for our templates.
  - **Restore/colorize old photos** as an add-on (they use Gemini via fal; Our Story uses gpt-image-2).
- Price space in Israel now: Ensemble ₪99 for 3-5 photos (~20 s) / Memvivo ₪59.90 per minute / Our Story ₪89.90 per minute.
