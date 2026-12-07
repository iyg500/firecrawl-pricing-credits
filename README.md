# Firecrawl Coupon Codes: Which Ones Actually Work, What Each Plan Costs per 1,000 Credits, and When Upgrading Beats a Discount (Full Pricing Table)

The only Firecrawl discounts that check out are a 10% first-purchase code, `NATE10`, published on Firecrawl's own partner page, and 10,000 free credits for verified students. Coupon sites advertising 20% and 50% off have nothing official behind them, and one of those pages contradicts its own average-discount figure two paragraphs apart. Below are the codes that work, the real per-1,000-credit price of every plan, and the billing behaviors that decide what you actually pay after the discount comes off.

> **Quick pick:** most individuals and small projects should sit on Free (1,000 credits a month) and move to Hobby at $19/month, or $16/month billed annually, when that runs dry. If your usage stays above roughly 5,000 credits a month, Standard at $99 cuts the unit price from $3.80 to $0.99 per 1,000 credits, and the gap pays for the jump fast.
>
> 👉 [See the current plans and apply the first-purchase code](https://firecrawl.link/frvps)

## Every Firecrawl plan, priced per 1,000 credits

The per-credit rate moves by nearly 4x between Hobby and Standard, so the plan you pick matters more than the coupon. All prices are in US dollars and billed in USD regardless of where the card is registered.

| Plan | Monthly | Annual (per month) | Credits / month | Per 1,000 credits (monthly / annual) | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 | free | [Start free](https://firecrawl.link/frvps) |
| Hobby | $19 | $16 | 5,000 | $3.80 / $3.17 | [Open Hobby](https://firecrawl.link/frvps) |
| Standard | $99 | $83 | 100,000 | $0.99 / $0.83 | [Open Standard](https://firecrawl.link/frvps) |
| Growth | $399 | $333 | 500,000 | $0.80 / $0.67 | [Open Growth](https://firecrawl.link/frvps) |
| Scale | $749 | $599 | 1,000,000 | $0.75 / $0.60 | [Open Scale](https://firecrawl.link/frvps) |
| Enterprise | quoted | quoted | quoted | quoted | [Ask about Enterprise](https://firecrawl.link/frvps) |

A few numbers behind that table that change the decision:

- **Annual billing saves 16.7% on Hobby, Standard and Growth, and 20% on Scale.** In cash terms: Hobby $190 a year instead of $228, Standard $990 instead of $1,188, Growth $3,990 instead of $4,788, Scale $7,190 instead of $8,988.
- **Concurrency** is 2 pages at once on Free, 5 on Hobby, 25 on Standard, 50 on Growth, 100 on Scale. If a full-site crawl needs to finish by morning, this matters as much as credits.
- **Rollover exists only on annual Scale**, and only for one month. Every other plan zeroes out at renewal.
- **Free is rate-limited** to 10 requests a minute across scrape, search and map, and 2 a minute for crawl or agent runs. That ceiling, not the 1,000 credits, is usually what pushes a working prototype onto Hobby.
- **Extra credits cost more than plan credits.** On Hobby, $5 buys 1,000 credits, against $3.80 per 1,000 inside the plan. Heavy pay-as-you-go overage on Hobby is a signal to upgrade, not to top up.

## The Firecrawl coupon codes that actually work

**`NATE10` gives 10% off your first purchase on any plan.** Firecrawl publishes it on its own partner page for Nate Herk, described as valid on any Firecrawl plan at checkout. That 10% applies once, to the first paid invoice. Renewals bill at the full plan rate unless you change plans.

**`NATE` adds 1,000 free credits.** Same page, different mechanism: it isn't entered at checkout, it's redeemed under Settings → Billing inside your account. That lands you at 2,000 credits for the first month on a fresh free account. Firecrawl doesn't state whether the two codes can be combined on the same purchase, so redeem the credit code first and see what checkout shows.

**Verified students get 10,000 credits, no card required.** Firecrawl's student program requires a valid academic email, enrollment in a college, university or accredited program, and use for educational or personal projects. The flow is signup, then Settings → Billing with the coupon code shown on the student page, and the credits land immediately. The page doesn't say whether the grant can be repeated, so treat it as one-time. For a course project or a side build, 10,000 credits plus the 1,000 monthly free allowance usually covers the whole thing without a payment method. Firecrawl says the API is used by Apple, Canva and Lovable, which is the pitch the student page leans on.

**Partner links apply 10% automatically.** Huzzler, which identifies itself as an official Firecrawl partner, gets new accounts 10% off the first purchase through its referral link with no code field involved. It says the deal was last verified on November 14, 2026, that it applies once to the first paid invoice, and that later renewals bill at the normal rate. Same 10% as `NATE10`, different delivery.

**What doesn't hold up:** couponswift advertises 20% off storewide, and SimplyCodes and hotdeals both float 50%, with hotdeals publishing the code `REFIRECRAWL501`. None of these has official support or a verifiable redemption record. SimplyCodes lists its 90-day average discount as 12% in one place and 35% in another, which tells you how much weight the 50% claim deserves. If you're ready to buy, waiting for a 50% window that Firecrawl has never announced costs you more in delayed work than the discount would save.

👉 [Start on the free tier, then apply `NATE10` at your first upgrade](https://firecrawl.link/frvps)

## What one credit actually buys

A credit is one page only on the plainest request. Everything else carries a surcharge, and surcharges stack per page.

| Action | Credits | Note |
| --- | --- | --- |
| Scrape or crawl | 1 / page | Clean Markdown, HTML or raw content |
| Map | 1 / call | Lists a site's URLs without reading them |
| Search | 2 / 10 results | Rounded up: 11 results cost 4 credits |
| JSON, page Q&A, highlights | +4 / page | A JSON scrape is 5 credits per page |
| PDF | +1 / PDF page | Documentation math; see the caveat below |
| Interact (browser session) | 2–7 / browser minute | 7 with a prompt, 2 code-only, 1-minute minimum |
| Agent | 5 free runs/day, then usage | `maxCredits` defaults to 2,500 per run |
| x.com request | 30 (34 with JSON) | LinkedIn profiles run 5–40 via partner data |
| Page returning 403 or 404 | 1 | Charged if Firecrawl returned a document |

Firecrawl's own conversion of 1,000 credits is the clearest way to size a plan:

- 1,000 pages as plain Markdown
- 200 pages as JSON
- about 90 to 100 ten-page PDFs at the documented rate
- 500 searches returning 10 results, without opening them
- 83 searches that also scrape all 10 results
- 500 minutes of code-driven browser session, or 142 minutes with a prompt
- 33 requests to x.com

That JSON line is the one people miss. A pipeline that extracts structured data from 5,000 pages burns 25,000 credits, so a Hobby plan covers 1,000 pages a month, not 5,000. Choose the plan by output format first and URL count second.

## Where the bill drifts away from the sticker price

**PDFs may bill differently than the docs say.** Firecrawl's documentation charges 1 credit for the scrape plus 1 per PDF page, which makes a 10-page PDF 11 credits. A third-party write-up published in November 2026 reported a 6-page PDF billed as 6 credits. Small sample, so test your own PDF batch before committing volume to it.

**Errors cost money.** A 403 or 404 page still bills 1 credit. Firecrawl's explanation is that the charge depends on whether it returned a document, not on whether the target site answered successfully. A request that returns nothing at all is free.

**Cached pages bill at full price.** In the same third-party test, pages served from Firecrawl's cache were charged like fresh fetches. Don't plan a re-crawl around the assumption that repeats get cheaper.

**Search gets expensive when you scrape the results.** Searching is 2 credits per 10 results, and every result you then scrape adds its own page cost. A hundred searches that return and scrape 10 pages each comes to 1,200 credits, not 200.

**Agents have a leash, and it's set to 2,500 credits.** Each run defaults to a 2,500-credit cap, and most runs consume a few hundred. Developers have complained publicly on Firecrawl's GitHub that tool descriptions don't state per-call costs, and one reported 100 credits gone in 60 seconds with no extraction written. Set a per-key spend limit before an agent touches a paid plan, always pass an explicit `limit` to crawl, and ask for Markdown unless you need JSON.

## Three limits you won't find on the pricing page

**Hosted MCP calls draw on an unpublished daily allowance.** When you connect Firecrawl to ChatGPT, Claude or Codex through the hosted MCP server, each call spends a daily MCP credit allowance before it touches your team's credits. The size of that allowance isn't published on the pricing page, the billing docs, the rate-limit page or the MCP docs. The error message when you're out reads: "Hosted MCP calls (from apps such as ChatGPT, Claude or Codex) spend a daily MCP credit allowance first and then your team's credits, and neither can cover this request." It resets at 07:12 UTC. If most of your traffic comes through an assistant rather than raw API calls, budget by daily experiments, not monthly credits.

**The usage page and the invoice can disagree.** One team's account recorded 2,351 credits of work between November 1 and 19 while the balance panel showed 1,000 granted and 1,000 used. Firecrawl's own disclaimer on the page says credit usage reflects recorded job usage and that billing rules, adjustments and reporting delays may cause differences from billed usage. Reconcile against invoices, not the dashboard.

**Free accounts stop dead.** When the 1,000 monthly credits run out, every credit-consuming request returns HTTP 402 "Payment Required: Insufficient credits" until the first of the next month. Free has no pay-as-you-go and no top-up rate. If you're demoing to a client on a Friday, that's the failure mode to plan around.

Two more billing mechanics worth knowing before you click upgrade. Upgrades take effect immediately at the new plan's full price with no proration, and the billing cycle restarts, though unused credits carry over from the old plan even on tiers without rollover. And the overage allowance that keeps requests flowing during a top-up, 1,500 credits on Hobby up to 600,000 on Scale, is headroom rather than credits you keep. Firecrawl also publishes no refund policy on its pricing or billing pages, so treat a paid month as committed money.

## Who should buy which plan

**Stay on Free** if you're evaluating the API, running a few hundred pages a month, or a student with the 10,000-credit grant. The 1,000 monthly credits renew without a card, and the rate limits only bite during real crawls.

**Hobby at $19, or $16 annual,** fits a personal RAG project, a documentation scraper, or a prototype pulling a few thousand Markdown pages a month. Five concurrent pages is enough for scheduled jobs and too slow for on-demand crawling inside a user request.

**Standard at $99** is the first tier where the economics make sense at volume. The unit price falls to $0.99 per 1,000 credits and concurrency jumps to 25. Any workload running JSON extraction at more than a thousand pages a month, or plain scraping past 5,000 credits, belongs here rather than on Hobby with top-ups.

**Growth and Scale** are for continuous pipelines: 500,000 or 1,000,000 credits a month, 50 to 100 concurrent pages, and in Scale's case one month of rollover on annual billing. If you can't forecast usage within a factor of two, Growth's $0.80 unit price gives you room that Hobby's $3.80 never will.

**Enterprise** is quoted and adds SLAs, SSO and zero-data-retention terms. Ask for it when procurement or compliance requires those, not for a lower per-credit rate.

Skip paid plans entirely if you need one big scrape and then nothing for six months. A single month of Hobby plus `NATE10` is cheaper than an annual commitment you won't use, and the credits don't roll over to soften the waste.

## Before you check out

Two things to confirm at the payment step. First, that the 10% actually appears on the invoice summary, since `NATE10` and partner-link attribution both apply to the first invoice only and neither carries into renewals. Second, which billing cycle you're on, because annual saves 16.7% but locks the money in and Firecrawl publishes no refund route.

If your monthly usage is still under 1,000 credits, none of this applies yet. Use the free tier until it 402s, then decide with real numbers in hand.

👉 [Pick a plan and apply the 10% first-purchase code](https://firecrawl.link/frvps)
