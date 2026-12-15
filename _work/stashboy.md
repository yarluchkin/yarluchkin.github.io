---
title: "Stashboy: what is this thing worth?"
name: "Stashboy"
kind: product
order: 1.5
state: now
work: "Telegram Mini App that prices used items from a photo"
period: "2026–now"
scale: "≈ $0.015 per scan"
role: "Solo: product, UX, UI"
lede: "My own product. Take a photo of something you own, and a Telegram Mini App tells you what it sells for second-hand, writes the listing and turns a good find into a card to share."
cover: "/assets/img/stashboy/cover.webp"
preview: "/assets/img/stashboy/preview.webp"
cover_alt: "Stashboy screens: home with recent scans, a price estimate for a vintage cardigan and a generated listing"
facts:
  Type: "Own product"
  Period: "2026–now"
  My role: "Product, UX and UI, solo"
  Platform: "Telegram Mini App and bot"
outcomes:
  - "A working product in closed testing: recognition, pricing, listings, payments and referrals."
  - "A scan costs about $0.015 in AI and search. In every paid pack a scan earns roughly 2–4× what it costs."
  - "Picked the AI model on 8 items with known prices, and keep 61 regression cases for pricing and rejections."
outcome_note: "No public launch yet, so there are no user numbers to show."
---

## Context

People keep things they no longer use because they don’t know what those things are worth. To find out, you search a classifieds site, scroll through dozens of listings and guess which of them are real. Most people give up before they post anything.

My audience lives in Telegram, so the product lives there too: a Mini App and a bot, with nothing to install.

## Problem

- **Prices are scattered.** One item has dozens of listings at very different prices, and asking prices are not selling prices.
- **Photos are messy.** A shoe on the floor, a toy in bad light, three items in one shot.
- **Every answer costs money.** Each scan calls an AI model and a search. A free product with a careless pipeline loses money on every user.

## What I did

- **One photo, one answer.** The whole first screen is a camera frame. The answer is a range, not a single number: *sell fast*, *typical* and *if you’re not in a hurry*, plus the price abroad in US dollars.
- **One question instead of a form.** When the photo is not enough, the app asks the one thing that changes the price most, such as the size on the tag. Corrections are free but limited to three per item.
- **Honest condition.** The model judges condition from the photo. If the person says “like new” and the photo shows wear, the app says so instead of quietly raising the price.
- **Listing in one tap.** The app writes a title and description that fit the classifieds limits. The rule is “nothing invented”: if the person didn’t mention a charger, the text doesn’t promise one. If the stated defects are worse than the estimate assumed, the price updates.
- **A reason to share.** A good find becomes a card with a tier, from *common item* to *treasure*. I drew the mascot for each tier. The card goes to any chat with one tap and brings friends back with a referral code.
- **Light and dark.** The app takes Telegram’s theme, so it looks native in both. Colours are tokens with a value for each theme, and the header bar takes the page colour so there is no seam at the top.
- **Neutral by design.** The app names no marketplace and pushes no one to a particular platform: the price is the person’s, where to sell is their call.

![Home: the camera frame comes first, recent scans below]({{ '/assets/img/stashboy/home.webp' | relative_url }}) ![Estimate: a range instead of one number, and one clarifying question]({{ '/assets/img/stashboy/result.webp' | relative_url }}) ![Listing: title and description ready to copy]({{ '/assets/img/stashboy/listing.webp' | relative_url }})

![Dark theme: the same screens follow Telegram’s theme]({{ '/assets/img/stashboy/dark.webp' | relative_url }})

![Share cards: the tier depends on the price within the category]({{ '/assets/img/stashboy/cards.webp' | relative_url }})

## Prices from two markets

A price the model guesses is easy to make and hard to trust, so every estimate rests on real listings.

- **Local market.** The app searches current classifieds for the exact model and builds the range from what it finds. When nothing is found, it falls back to the model’s estimate and treats it as a guess.
- **Abroad, through the eBay API.** I connected the eBay Browse API: the app asks for used, fixed-price listings of the same item, drops accessories and “for parts” offers and keeps the low, median and high price. One request takes about a second and returns 40–50 listings for a popular item. Only these three numbers are stored, never the listings themselves, which also kept the eBay data compliance simple.
- **New, used and for parts are different markets.** Each gets its own price basis, so a broken phone is not priced against working ones.
- **Condition and completeness change the price, not the search.** “Fair” is 0.8 of the basis, “poor” is 0.5. A missing earbud is 0.4 of a full set, measured against what a typical listing includes: a missing cable doesn’t count, a missing earbud does. The screen shows a short line explaining the adjustment.

## A listing that doesn’t lie

- **Written from the estimate, not from scratch.** The title and description use what the app already knows about the item and what the person added: size, kit, defects. Fields left empty stay out of the text.
- **Limits of real classifieds.** The title fits 50 characters, the description is plain text ready to paste. Condition, brand and colour are left to the platform’s own dropdowns, and the app says so.
- **Price follows the truth.** If the defects or a missing part in the listing are worse than what the estimate assumed, the app offers to update the price before the person posts.
- **Cheap to use.** One generation per item, edits save automatically and cost nothing, and a listing costs about $0.0005.

## Saying no

Not every photo is something to sell. The app recognises six reasons to say no and explains each in one line: no item in the photo, opened consumables, packaging and disposables, things worth next to nothing, worn underwear and hygiene items, and goods that can’t be resold legally, checked against the classifieds rules. A rejected photo doesn’t cost a scan, within a daily limit so it can’t be abused. I keep 50 such cases as a regression test.

## Unit economics

I treated cost as a design constraint, the same as screen space.

- **Model choice by test, not by name.** I ran 8 items with known prices through several models. One cheap model missed brands. A free tier kept failing under load. Gemini Flash-Lite got the brands right in 7–11 seconds and won.
- **Search I can afford.** A general web search tool cost about $0.06 per scan. I replaced it with an index search limited to classifieds, which brought the whole scan to about $0.015.
- **Corrections without a new AI call.** The price basis for an item is fixed for 6 hours. A correction only applies a condition factor, so it costs a fraction of a cent.
- **Free data where possible.** The eBay API costs nothing, so the price abroad adds nothing to a scan.

## Money and growth

![Scans: three packs for Telegram Stars and an invite link]({{ '/assets/img/stashboy/buy.webp' | relative_url }})

- **3 free scans, then packs.** Packs of 10, 30 and 100 scans for Telegram Stars, cheaper per scan in bigger packs. Corrections and listings never cost a scan. A scan that fails for technical reasons is returned automatically.
- **Referrals.** A friend who comes by your link and makes a first estimate gives you both two scans. Codes are random, so a link doesn’t reveal who sent it.
- **Analytics without personal data.** Events go from the server to PostHog with hashed IDs: no photos, names or hints. Dashboards show the scan funnel, purchases and which channels bring people.

## How it’s built

I designed the product and built it with Claude Code as my engineering partner. I made the product and design decisions, set the cost limits and checked every change on a phone. That let one designer ship a full product: the Mini App, the bot, the database, payments and a test suite that guards pricing against regressions.

## Next steps

Move from my own computer to a server, then open it to everyone. After that, ask people what they actually sold for, so the app learns real prices that no listing shows.
