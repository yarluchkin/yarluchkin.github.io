---
title: "Otter Cove: a cozy game built for coming back"
name: "Otter Cove"
kind: concept
order: 6.5
state: shipped
work: "Cozy fishing game, from idea to a build anyone can play"
period: "2026"
scale: "Playable in the browser"
role: "Solo: product, game design, art direction"
lede: "My side project: a fishing game about an otter on a tropical island. I ran it like a product. I set a retention goal, modelled the economy before tuning it and let playtests decide what to fix next."
cover: "/assets/img/otter-cove/cover.webp"
preview: "/assets/img/otter-cove/preview.webp"
cover_alt: "Otter Cove: the otter by the fishing shop, the reeling minigame, the shop window with Old Gen the tanuki and the pier at dusk"
facts:
  Type: "Side project, a game"
  Year: "2026"
  My role: "Product, game design, art direction"
  Built with: "Godot, Claude Code"
outcomes:
  - "A finished game for Windows and the browser. On Windows up to four friends fish together online."
  - "The first version could be finished in 3 hours. After I modelled and tuned the economy, the best rod takes about 3 hours and the village about 30."
  - "Sorted 12 playtest notes and 27 review findings by how much they confuse a player, and fixed the top of the list first."
outcome_note: "No public launch yet, so there are no player numbers. Hours are simulated play time."
---

[Play Otter Cove in the browser](https://ceoofdesign.itch.io/otter-cove){: .btn .btn--main data-goatcounter-click="cta-play-otter-cove" data-goatcounter-title="Play Otter Cove"}

## Context

Cozy fishing games are easy to love and easy to leave. The best-known game in the genre got warm reviews, yet after a few evenings players had little reason to return: catch, sell, buy a better rod, done.

I wanted to see whether a small cozy game can bring people back with no timers that punish a missed day and no shop that sells shortcuts.

## Problem

- **The loop ends.** Catching, selling and upgrading fit into one evening.
- **Friends only play next to each other.** Nothing they do adds up to a shared result.
- **A good catch disappears.** The best fish of the night goes into an inventory where nobody sees it.

## What I did

Each reason to come back answers one of these problems. A missed day never takes away anything the player already has.

Every day the village board gives three tasks. Finishing all three extends a streak that pays more during the first week, and a missed day only resets the streak.

Every week there is a guest fish and a few spots where fish bite better. Both run on the real clock and match on every computer, so friends share the same world.

- **A shared goal.** Players invest fish in the village together, and it grows through five levels.
- **A collection.** A journal of 22 fish. Some bite only at night or in the rain, rare ones can carry a mutation, and every species keeps a size record.
- **Something to show.** A fresh catch can be held up in both paws for everyone online to see. Each player also has an aquarium that friends can visit and like.
- **Rewards earned by playing.** The rarest fur needs 15 species in the journal or a 7-day streak. Coins can’t buy it.

![The catch card: size, rarity, price and a new journal entry]({{ '/assets/img/otter-cove/catch.webp' | relative_url }})

![The village board: three daily tasks, the streak and this week’s fish]({{ '/assets/img/otter-cove/board.webp' | relative_url }}) ![The journal: 22 species, the card border shows rarity]({{ '/assets/img/otter-cove/journal.webp' | relative_url }})

## An economy modelled before it was tuned

Prices guessed in a spreadsheet are usually wrong, so I had a simulation built on the game’s real rules. In it, 40 players of three skill levels play 40 hours each: they cast, play the reeling minigame, walk to the shop and do the daily tasks.

The first run put the problem in numbers. A player earned 18,000 coins an hour and finished everything in 3 hours. I changed prices, bite time, rarity weights and minigame difficulty, and ran it again until the curve looked like this:

| Milestone | Simulated hours |
|---|---|
| First better rod | 0.2 |
| Best rod | about 3 |
| 20 of 22 fish in the journal | about 5 |
| Village fully grown | about 30 |

The same model set the reeling minigame. An experienced player lands the hardest fish 99% of the time and a beginner almost never, so a rare catch feels earned. The best rod narrows the gap: with it, a beginner lands that fish 79% of the time.

![Reeling: hold and release to keep the white bar in the green zone]({{ '/assets/img/otter-cove/reeling.webp' | relative_url }})

## Two rounds of playtests

After the first playtest I had 12 notes. A review against game studio checklists for UX, balance and QA added 27 findings. I sorted all of them by one question: does this stop a player from understanding the game?

- **Understanding first.** The next goal is always on screen. Players never found the aquarium gallery, so a fish now goes into the aquarium straight from the keepnet. The tutorial no longer gets stuck if the player sells their only fish.
- **No regrets.** “Sell common fish” leaves rare fish, mutations and the fish in your paws alone. Investing in the village asks first.
- **Less noise.** Hints became small plates, and the reeling hint shows only the first three times.
- **Then the look.** A cuter otter with a face that reacts, a merchant who talks, fish models in the water and footsteps that sound different on grass, sand and wood.

For the second round I played the browser build the way a stranger would and wrote down 9 problems. Most were craft: all emotes looked alike, the pier railings let the otter through, a few objects hung above the ground and the rain was too loud.

One problem needed a product decision. Taking a fish out of the aquarium left a copy behind. I could have patched the copy, but the feature gave players little. Now a fish in the aquarium can only be sold, which is a simpler rule and leaves no room for the bug.

The browser build also has to run on an ordinary laptop. On mine Chrome drew the game without the graphics card. The game now notices a software renderer and lowers the quality on its own, and the menu opens in about 30 seconds, down from about 50.

![The shop: Old Gen the tanuki comments on every sale]({{ '/assets/img/otter-cove/shop.webp' | relative_url }}) ![The wardrobe: kariyushi shirts, hats and fur]({{ '/assets/img/otter-cove/wardrobe.webp' | relative_url }})

## Look and feel

Y2K and Frutiger Aero meet Okinawa: glossy turquoise water, a red-roofed stall, kariyushi shirts and Old Gen, a tanuki merchant. The interface is pixel art drawn on a 640×360 canvas. Its font covers Latin and Cyrillic, so English and Russian look equally sharp. There are no asset packs: the models, icons and sounds are generated by code.

![Holding up a fresh catch on the pier]({{ '/assets/img/otter-cove/holding.webp' | relative_url }}) ![The island at dusk]({{ '/assets/img/otter-cove/dusk.webp' | relative_url }})

## Scope decisions

- **Progress belongs to the player.** In online play the host checks the rules, and every save stays on its owner’s computer. Nobody loses progress when the host leaves.
- **No world leaderboard yet.** It needs a server. A local hall of fame keeps the best catches of everyone you have played with.
- **The browser build is single-player.** A browser tab can’t host a room. For a first try, a link that opens straight into the game matters more than online play.

## How it’s built

Godot 4 and GDScript. I built the game with Claude Code as my engineering partner and a set of game studio agents that review UX, balance and QA against checklists. I made the product and design calls and played every build. Over 10,000 automated checks and bots that play the game, alone and as three players online, guard the rules against regressions.

## Next steps

Show it to strangers and measure what matters for this kind of game: how many come back on day 2 and day 7, and which loop brought them back. After that, a server for a world leaderboard, gamepad support and accessibility settings.
