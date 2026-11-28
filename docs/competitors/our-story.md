# Competitor: "הסיפור שלנו" / Our Story (our-story.io)

Checked 28.11.2026 from the public site (/he, /he/pricing, /he/legal/privacy, /he/contact, /he/templates/growing-up).
Nothing below is a guess unless marked "estimate".

## Who
- Israeli sole trader (עוסק; name on /he/contact#business). Payments via Cardcom (Israel) + Google Pay, prices in ₪ (USD outside Israel).
- Privacy policy is "version 29", start date "pending legal review", several providers marked "not verified yet" -> live but young, iterating fast.
- Hebrew + English. Support by WhatsApp and email ("answer within one business day"). Meta pixel (consent-gated).
- Stack: Railway (EU, Amsterdam) for DB/servers/worker, Cloudflare R2 (EU) for media, Cloudflare in front, Resend email.
- AI: **fal.ai** (not KIE) for the animation, "model provider chosen per template" (not named). Request header `X-Fal-Store-IO: 0` (ask fal not to store I/O).
  Photo enhancement: OpenAI gpt-image-2 via fal (stronger OpenAI model on request), fallback Google nano-banana-2.
  **Anthropic Claude** plans each transition and judges each clip. Google Cloud Vision moderates every upload and 1 frame/sec of every finished film.

## Their pipeline (privacy policy section 4.4, the most useful part for us)
1. Upload -> Google Cloud Vision content check (before payment).
2. Optional "smart photo check" (Claude, 1024 px): duplicate photo, face too small, suggested order. Wheelchair / mobility aid detection.
3. Optional photo enhancement (gpt-image-2), included in the price.
4. After payment, per AI transition: Claude gets both photos (1024 px), first lists who is where, pose, what they hold, main clothing colours, the place;
   then writes a short motion text. Rules: people only by role ("the child") and position, never face/hair/skin/body/origin, no names, no copied text.
   An automatic check rejects motion text that breaks the rules. Baby present -> limited motion (nobody stands up or walks).
   Wheelchair -> person stays seated (and the model text is not used for that pair).
5. Clip judge: 4 frames per new clip (512 px) to Claude. Checks: two images blending, freeze then jump, person appearing/disappearing/duplicated,
   clearly distorted face, distorted hands. Problem -> regenerate once at their cost, keep the better of the two.
6. Customer re-do: picks a reason from a fixed list; Claude gets 4 frames + reason and picks one fix from a fixed list.
7. Delivery "usually ~30 min" after payment, contractual max 3 days or full refund.

## Product and prices (one-time, /he/pricing)
- 6 to 61 photos, every transition 5 s (transitions = photos - 1). 1080p 30 fps, 16:9 / 9:16 / 1:1. 9 templates
  (bar/bat mitzvah, growing up, growing up to the wedding, first year, birthday journey, love story, our way to the wedding, life in pictures, our year, pets "growing on four").
- Free trial: one 5 s transition + up to 2 photo enhancements, no card. Music library + captions included. Gift vouchers, referral codes, reviews.
- Free fixes = number of transitions, within 30 days; a defect always fixed free; user sees old vs new and picks. Library kept 12 months, private share link.

| Pack | Transitions / photos | Price |
|---|---|---|
| ~1 min | up to 12 / 13 | ₪89.90 (also the price for fewer photos, min 6) |
| ~2 min | up to 24 / 25 | ₪164.90 |
| ~3 min | up to 36 / 37 | ₪234.90 |
| ~4 min ("recommended") | up to 48 / 49 | ₪294.90 |
| ~5 min | up to 60 / 61 | ₪349.90 |

About 50% above Memvivo (₪59.90 for 1 min). No original song, no voiceover seen.

## Estimate: their cost per 1-min film (fal list prices from our notes, model unknown)
- 12 clips x ~$0.42 (Kling 3.0 Std 5 s on fal) = ~$5, up to ~$10 if every clip is regenerated once, + Claude calls (cents) + enhancement.
- ₪89.90 incl. 18% VAT = ~₪76 net -> healthy margin even with retries.

## What to take for Momenty Express
- This is the closest thing to our "one click" plan and it is already live: vision-model judge + one automatic regenerate + fallback.
  Our edge must now be the guaranteed fallback transition, delivery time, and quality, not "we have a judge".
- Copy into our prompt rules: describe people by role + position only; per-pair scene inventory before writing motion; baby -> no standing/walking;
  wheelchair / mobility aid -> stays seated; their judge checklist (blend, freeze-jump, appear/disappear/duplicate, face, hands) matches our OTHER PEOPLE rule.
- Copy for the product: photo check before payment (duplicates, small faces, order), customer re-do with a fixed reason list mapped to fixed fixes,
  old-vs-new choice, Cloud Vision moderation, `X-Fal-Store-IO: 0` on fal calls, 3-day delivery promise with refund.
- Price space in Israel now: Memvivo ₪59.90 / Our Story ₪89.90 for ~1 min.
