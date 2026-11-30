---
title: "New ratings: why your number dropped, and why that's OK"
date: 2026-11-30T03:30:00
authors:
  - cesar
description: We re-rated all 10.4 million rated games on Woogles under a new rating system. Most numbers went down a lot. Here's why, and why your standing barely moved.
tags:
  - ratings
  - codecorner
cover: /images/uploads/stock-crash.jpg
---
If you logged in today and your rating looks… lower, you're not imagining it. On November 30 we switched Woogles to a new rating system, and we re-rated every rated game ever played on the site with it: all 10.4 million of them, going back to 2020.

For almost everyone, the number dropped. A lot. Among players with an established rating, the median change was **−773 points**, and 99% of established ratings went down.

![A stock chart crashing, red candle after red candle](/images/uploads/stock-crash.jpg)
*Artist's rendition of your rating this morning.*

I know that stings. Nobody likes watching their number fall, especially one you worked hard for. So first, the most important part:

### You didn't get worse

What changed is the scale, not your standing. If you were ahead of most players before, you're still ahead of them now.

In CSW regular games, the median player moved just **4 percentiles**. Nine out of ten players are within 20 percentiles of where they were. Of the players in the top 10% before, 98.7% are still in the top 20%. In NWL it's even steadier: everyone in the top 10% is still in the top 20%.

Your number moved because the ruler changed.

### So why change the ruler?

Because the old one was broken in a few ways that got worse over time.

**The bots drifted.** Bots play 70–80% of the rated games on Woogles, and the old system treated them like any other player, so their ratings floated. A bot's rating could wander 50–130 points in a single week, and the same bot sat at very different levels in different rating pools. BeginnerBot once reached 2255 in CSW ultrablitz. Since nearly every human plays the bots, that drift leaked into everyone's rating.

Now the bots have fixed ratings: BeginnerBot 600, BasicBot 1000, BetterBot 1400, STEEBot 1800, HastyBot 2050 and BestBot 2200. They play exactly as they did at launch, so their ratings no longer move. A 1400 means "plays about like BetterBot", in every rating pool, this year and five years from now.

**The curve was too steep.** The old system expected a player 400 points higher to win about 10 games out of 11. Real results on Woogles say that takes a gap of about 505 points. NASPA's ratings put it at about 722. The new system uses roughly NASPA's curve.

**The field was squeezed.** Because of that steep curve, a NASPA 1100 player and a NASPA 2000 player ended up only about 500 points apart on Woogles, and decent intermediate players were crammed in near 2000. In CSW regular, the middle 80% of established players used to fit between 1315 and 2023. Now they spread from 124 to 1444. Being 1900 used to mean a lot less than it sounded like. Now there's room to see the differences.

### Is it actually better?

We tested it by replaying the last month of human-vs-human games and asking each system to predict the winner before every game:

- **Predictions:** better on every measure we checked. For the stats nerds: log loss 0.6386 → 0.6281, and calibration 0.86 → 0.93, where 1.0 means the odds it gives are exactly right.
- **Agreement with NASPA ratings,** for the 118 NWL players we could match to their NASPA rating: correlation 0.69 → 0.82. Their average Woogles rating used to sit 158 points above their NASPA average. Now it's 5 points above.

In other words, your Woogles rating now means roughly what the same number means over the board.

### A few fun facts

- **The median established CSW regular rating** went from 1632 to 636. That isn't just the scale: a huge number of CSW players on Woogles are brand-new to the game, including many students playing for school. The new scale finally has room to tell them apart from experienced players. NWL regular went from 1624 to 1201.
- **The 2000 club got a lot more exclusive.** 2,559 established ratings were 2000+ before. Now it's 166.
- **The highest rating on the site** is now 2349, in CSW regular.
- **Yes, ratings can go negative.** 1,825 established ratings are below zero, and the lowest is −783. Mostly these belong to players who lose to BeginnerBot over and over, often by resigning. The bots are a good way to climb out!

### Other things that changed

- **New players start at 1200** with a lot of uncertainty, so their first games move their rating quickly toward where it belongs. The "?" next to a rating disappears once it's settled.
- **Your first game in a new pool,** say your first correspondence game, now starts from your rating in a similar pool you've already played, instead of from scratch. That way strong players don't drag a new pool down while they climb up from 1200.
- **Your rating gets less certain if you stop playing in a pool.** Come back after a long break and your first few games will move it more.
- **Old games keep the ratings they were played at.** We didn't rewrite any game records.
- **Puzzle ratings didn't change.**

### What's next

We're working on a rating history graph on your profile that shows your rating under the new system all the way back to your first game, with the old one faintly behind it, so you can see where you'd have been all along.

If you have questions, or something looks wrong with your rating, come find us on [Discord](https://discord.gg/WjQCn4eA). And if your number dropped 800 points today: so did nearly everyone's. You're in good company.

Happy Woogling!

-César

*Cover photo by Maxim Hopman on [Unsplash](https://unsplash.com/photos/fiXLQXAhCfk).*
