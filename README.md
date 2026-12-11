# Wivy AI Enterprise Pricing: What Enterprise Costs, Is Pro Enough, and Is $0.04/s the Real Rate? (Full Plan Table + Per-Clip Cost Math)

Wivy AI doesn't publish an Enterprise price. The pricing page lists its top tier as **Custom**, with no starting figure, no per-seat rate and no SLA anywhere on the public site. The highest plan with a sticker price is Pro: **$149/month, or $82/month if you pay for a year up front**, which carries 20,000 credits a month plus 133 bonus credits.

That's the short answer for anyone filling in a procurement form. The useful part is what you can work out from the public numbers before you email sales: what a clip actually costs at the resolution you'll ship, how far 20,000 credits goes, where Wivy's own pages disagree about billing, and which questions only a sales conversation can settle. All figures below come from Wivy's pricing page, terms and docs as they stood in December 2026.

> **Quick pick:** most teams should not start with Enterprise. Buy the **$15 pay-as-you-go pack (2,000 credits)**, render the exact clip you plan to produce, and count the credits it burns. Move to **Create at $21/month billed yearly (3,000 credits/month)** once you're generating every month, and to **Pro at $82/month billed yearly (20,000 credits/month)** when volume justifies it. Talk to sales only when you need multiple seats, a contract, a security review or consolidated invoicing across entities.
> 👉 [Check the current plans and start with the $15 pay-as-you-go pack](https://wivy.ai/?ref=likk)

## All four Wivy plans, side by side

| Plan | Price and billing | Credits | Cost per 1,000 credits | Get started |
| --- | --- | --- | --- | --- |
| Pay as you go | No subscription; 2,000 credits for $15 (the FAQ separately lists top-ups at $19 per 1,000) | One-off pack | $7.50 at the pack price; $19 at the FAQ price | [Buy the $15 pack](https://wivy.ai/?ref=likk) |
| Create | $39/mo, or $21/mo billed yearly | 3,000 per month | $13 monthly; $7 yearly | [Start Create](https://wivy.ai/?ref=likk) |
| Pro | $149/mo, or $82/mo billed yearly | 20,000 per month, plus 133 bonus | About $7.45 monthly; $4.10 yearly | [Start Pro](https://wivy.ai/?ref=likk) |
| Enterprise | Custom (contact sales) | Custom | Custom | [Request Enterprise pricing](https://wivy.ai/?ref=likk) |

The yearly figures are the monthly equivalent of a plan you pay for twelve months at once. Every plan, including pay as you go, gets the full model list, HD to 4K export, watermark removal and commercial use. Plans add seats and more generations at once, though the pricing page never says how many seats or what the concurrency ceiling is.

Two extras worth knowing: top up more than $200 in one go and you get $50 in bonus credits, and Wivy is run by Cinnamon Technology Limited, the England and Wales company (number 15351712) behind MakeUGC. The homepage claims 10,000+ companies on the platform.

## Enterprise has no sticker price. Here's how to budget anyway

The lowest published rate per credit is Pro billed yearly: $984 for a year, 240,000 credits across twelve months, which works out to **$4.10 per 1,000 credits**. Treat that as your ceiling, not a quote. Volume pricing in an Enterprise contract could beat it, but nothing public says by how much.

To turn credits into clips, use Wivy's own per-model rates. Each of these is a 10-second clip except Veo, which runs 4 to 8 seconds.

| Clip | Credits | Pay as you go ($15 per 2,000) | Pay as you go ($19 per 1,000) | Pro billed yearly ($4.10 per 1,000) |
| --- | --- | --- | --- | --- |
| Seedance 2.5, 480p, 10 sec | 54 | $0.41 | $1.03 | $0.22 |
| Seedance 2.5, 720p, 10 sec | 255 | $1.91 | $4.85 | $1.05 |
| Seedance 2.5, 1080p, 10 sec | 644 | $4.83 | $12.24 | $2.64 |
| Kling 4.0, 1080p, 10 sec | 268 | $2.01 | $5.09 | $1.10 |
| Veo 3.1, 1080p, 8 sec | 159.2 | $1.19 | $3.02 | $0.65 |

The dollar columns are arithmetic on Wivy's credit rates, not official quotes, and they exclude wasted drafts.

A worked example. Say your team ships 50 Seedance 2.5 clips a month at 1080p. That's 50 × 644 = **32,200 credits** a month. At the Pro yearly rate that's about **$132** worth of credits; at the $15 pack rate it's about $242. One Pro plan only covers 20,000 credits, so this is exactly the volume where you either stack top-ups or start asking about Enterprise.

Which raises the biggest unknown in any budget: **what you pay for credits beyond your plan's monthly allowance.** The plan card prices 2,000 credits at $15, while the pricing FAQ describes top-ups at $19 per 1,000. Those are not the same number, and on a high-volume account the gap swamps any Enterprise discount you might negotiate. Confirm the overage rate in writing before you sign anything.

## Why the $0.04/second headline doesn't match your invoice

Wivy advertises Seedance 2.5 "from $0.04/s". At 480p and the $15 pack price, that checks out: 54 credits for a 10-second clip lands at $0.41, or roughly four cents a second.

Change the resolution and the multiplier moves. Seedance 2.5 at 1080p uses 644 credits for the same 10 seconds, about **12 times** the 480p figure. Same model, same clip length, $4.83 instead of $0.41 at pack pricing. That's the entire gap between the ad and your invoice, and it applies to every "from" rate on the site: Kling 4.0 "from $0.09/s", Veo 3.1 "from $0.1484/s", GPT Image 2 "from $0.0058/image". The "from" marks the cheapest settings, not the ones you'll pick.

The second variable is which pay-as-you-go price you're actually charged. At $15 per 2,000 credits a 1080p Seedance clip costs $4.83; at the FAQ's $19 per 1,000 it costs $12.24. Same clip, same platform, 2.5× apart depending on which page you believed.

This is why the $15 pack is the right first purchase. Render one real 1080p clip you'd actually publish, look at the credits it consumed in your dashboard, multiply by your monthly volume. That number is your budget input.

👉 [Buy the $15 pack and price your own clip](https://wivy.ai/?ref=likk)

## Five things to pin down before Enterprise procurement

**1. Seats and concurrency, in numbers.** The pricing page says plans "add seats and more generations at once" and stops there. Wivy's own X account claims "no concurrency or hourly limits" as of December 2026, which doesn't square with a page that sells extra simultaneous generations as a paid upgrade. Ask for the seat count per tier and the concurrent job limit for API and MCP traffic, and get it in the contract rather than a marketing post.

**2. Which wallet pays for API and MCP calls.** Wivy's pages contradict each other here, and this one matters for forecasting:

- The pricing FAQ says API, SDK and MCP calls draw on a separate Developer USD balance at API rates.
- The API and MCP docs quote and charge jobs in US dollars from a wallet.
- The homepage says you pay from one credit balance, with the same prices in the app, via MCP and through the API.

Three official sources, three descriptions. Before you top up for automation work, open Billing in your dashboard and see which balance actually moves. An Enterprise contract should name it explicitly.

**3. Whether credits expire.** The pricing page says credits from plans and top-ups never expire. The terms say credits last for the period shown when you buy. On a prepaid annual commitment, that difference decides whether unused budget evaporates at renewal. Check what the checkout page states and have Enterprise terms override it in writing.

**4. Refunds and pilot risk.** Wivy's refund policy makes every payment final and non-refundable apart from rights the law gives you; the terms say refunds are assessed against the transaction, the service provided and applicable law, with mandatory consumer rights untouched. There's no free plan, no trial and no free credits, so the $15 pack is genuinely the cheapest way to test the platform. For a corporate pilot, negotiate the exit terms before the first invoice, not after.

**5. Output rights and real-person footage.** Generated outputs may be inaccurate, similar to other users' outputs, or subject to model providers' terms. Wivy doesn't promise an output is unique, copyrightable or cleared for a particular use. The terms also ban cloning a real person's face or voice without documented consent, fake endorsements and deceptive deepfakes, and require labelling where a platform or the law demands it. If your Enterprise use case involves talent, spokespeople or client likenesses, that clause belongs in your legal review.

👉 [Review the plans and billing details before you commit](https://wivy.ai/?ref=likk)

## Is Wivy actually the cheapest? What the numbers support

Wivy's homepage claims the lowest price in the world and backs it with a comparison table it says was checked on 17 November 2026. These are the vendor's own figures, not independently verified, and the table doesn't state resolution, clip length or mode for any row. Wivy's own prices start at the lowest setting, so this isn't a like-for-like comparison.

| Model | Wivy | fal | Higgsfield | kie.ai |
| --- | --- | --- | --- | --- |
| Seedance 2.5 | $0.04 | $0.215 | $0.206 | $0.14 |
| Kling 4.0 | $0.09 | $0.157 | $0.157 | $0.1425 |
| GPT Image 2 | $0.0058 | $0.006 | — | $0.03 |
| Nano Banana 2.1 | $0.0192 | — | — | $0.02 |
| OmniHuman 2 | $0.0893 | — | — | $0.07 |

Two things stand out. Even in Wivy's own table, kie.ai undercuts it on OmniHuman 2 ($0.07 against $0.0893). And the missing settings mean the cheap headline rows may not describe the same output. If price is your main reason for looking, take the two or three models you'll actually use and compare the same model, resolution and clip length on each provider's own pricing page.

## FAQ

**Does Wivy have a free trial?** No free plan, trial or free credits are published. The $15 pay-as-you-go pack for 2,000 credits is the cheapest entry point.

**Can I buy credits without a subscription?** Yes. Pay as you go has no recurring charge.

**Is the API billed separately from app credits?** Wivy's pages disagree, as covered above. The pricing FAQ describes a separate Developer USD balance; the homepage describes one shared credit balance. Check Billing in your dashboard before you fund API or MCP work.

**How do I connect the MCP server?** The address is `https://wivy.ai/api/mcp`. In Claude, go to Customize → Connectors → add a custom connector, paste the address and sign in with your Wivy account, then enable Wivy in a new chat. ChatGPT takes the same address as a custom MCP server. Cursor, Codex and similar clients use a scoped API key from your dashboard as a Bearer token. Every generation runs quote → approve → submit, and the quote shows the maximum dollar cost first. Workspace owners can set daily and monthly spending caps, which is worth doing before you hand a paid balance to any agent. Uploads cap at 100 MiB per file and are kept 90 days.

**Is Wivy the same as MakeUGC?** No, they're two products from the same company. Wivy is the multi-model platform with the API and MCP connector; MakeUGC is a UGC ad tool built around a library of AI actors, with plans from $59/month.

## Which plan to buy

Match the plan to how much you'll actually render, not to the tier name.

- **Testing the platform or producing a handful of clips:** the $15 pay-as-you-go pack. No subscription, no renewal risk, and you learn your true per-clip cost.
- **Generating every month at modest volume:** Create at $21/month billed yearly for 3,000 credits, which covers roughly 117 seconds of Seedance 2.5 at 720p or 24 Kling 4.0 clips at 720p.
- **High output or a small team needing seats:** Pro at $82/month billed yearly, which brings the credit rate down to $4.10 per 1,000.
- **Multiple seats, a contract, security review or multi-entity billing:** Enterprise, which is quoted only through sales.

Two checks before you pay. First, confirm the credits-per-second rate for the exact resolution and model you'll use, since the 480p-to-1080p jump is around twelvefold. Second, confirm what an extra credit costs once your plan's allowance runs out, because the $15-per-2,000 pack price and the $19-per-1,000 FAQ price tell very different stories about overage.

👉 [Start on the $15 pack, then move to Pro yearly if the volume holds](https://wivy.ai/?ref=likk)
