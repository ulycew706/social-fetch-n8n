# Social media scraper API for n8n: which node do you install, can you run it on Cloud, and what does a call actually cost? (plans, credits, and the 100-page limit)

Social Fetch is the one I'd point you at if you want a social media scraper API that already speaks n8n: it ships as a verified n8n community node, so you install it from the nodes panel on n8n Cloud and on self-hosted instances alike, paste an API key that starts with `sfk_`, and pull profiles, posts, comments and transcripts from TikTok, Instagram, YouTube, X, Facebook, LinkedIn and Reddit. n8n validates that key against `GET /v1/whoami` the moment you save the credential, so a wrong key fails at setup rather than forty items into a run. Pricing starts at $29/month for 18,000 credits, and signup comes with 100 free credits, no card.

The rest of this is about the three things that decide your bill: how the node hands data back, where the credit meter actually spins, and the one requirement that quietly blocks most self-hosted users from the trigger.

> **Short version:** take the 100 free credits first and run one real workflow with them. If it earns a place in your stack, the Starter plan at $29/month for 18,000 credits is where nearly everyone should start; Growth at $79/month only makes sense once you've watched a month of usage and know you'll exceed 18,000.
> 👉 [Start with the free Social Fetch credits](https://socialfetch.dev/r/cash20)

## All Social Fetch plans and credit packs

Everything below is credits. There isn't a per-request price list, because each endpoint carries its own credit cost, published on that endpoint's docs page and echoed back in the response as `meta.creditsCharged`. That field is the single most useful thing in the API for budgeting.

| Plan | Included credits / month | Monthly | Annual | Seats | Get it |
| --- | --- | --- | --- | --- | --- |
| Free signup | 100 (250 more if you save a card, nothing charged) | $0 | — | — | [Claim the free credits](https://socialfetch.dev/r/cash20) |
| Starter | 18,000 | $29 | $310 | 1 | [Open Starter at $29/mo](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 | $79 | $850 | 5 | [Open Growth at $79/mo](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 | $225 | $2,430 | 25 | [Open Scale at $225/mo](https://socialfetch.dev/r/cash20) |

Monthly rates work out to $1.61, $1.58 and $1.50 per 1,000 credits; the Scale annual plan drops to about $1.35 per 1,000 ($2,430 for 1,800,000 credits a year). Annual plans carry unused credits into the next month, up to one month's allowance. Monthly plans don't roll over, so finish the balance or expect to lose the remainder.

If you'd rather not subscribe, prepaid packs work and never expire:

| Credit pack | Credits | Price | Per 1,000 credits | Get it |
| --- | --- | --- | --- | --- |
| Small | 1,000 | $14 | $14.00 | [Buy a 1,000-credit pack](https://socialfetch.dev/r/cash20) |
| Medium | 25,000 | $59 | $2.36 | [Buy the 25,000-credit pack](https://socialfetch.dev/r/cash20) |
| Large | 230,000 | $379 | $1.64 | [Buy the 230,000-credit pack](https://socialfetch.dev/r/cash20) |

Two things worth knowing before you pick a lane. Extra seats cost $5 each per month on Growth and Scale only. Above roughly a million credits a month you're into enterprise territory with invoicing, and there's no contractual SLA at any tier, just a public uptime page.

## Why the node saves you work compared with wiring HTTP Request by hand

Because the boring parts are already decided for you. One node holds a **Resource** per platform and an **Operation** per endpoint, the primary input (a handle, a URL, a query) sits directly on the node, and everything optional lives under **Additional Fields**. No building URLs, no mapping a response envelope, no guessing whether the field is `followers` or `follower_count`.

Simplify is on by default and returns one item per result: one video, one post, one comment. That's what you want downstream in n8n, because Split Out and Loop Over Items stop being your problem. Switch Simplify off and you get the raw response, including `data.page` and `meta.creditsCharged`, which is how you audit what a run cost.

The node is also marked usable as a tool, so an n8n AI Agent can call it directly instead of you hand-writing a tool definition. It's an MIT-licensed npm package, `n8n-nodes-socialfetch`, with zero runtime dependencies, generated from Social Fetch's OpenAPI spec. Small maintenance surface, which matters when a community node sits in the middle of a production workflow.

## Where the credits actually go

Three settings move the meter more than anything else in your workflow.

### Return All is capped at 100 pages, and each page is a separate billed request

Return All follows `data.page.nextCursor` or `data.page.nextPage` until the API runs out of pages, hard stop at 100. Every one of those pages is a request and consumes credits. Pull a channel's back catalogue with Return All on and a single node execution can quietly become a hundred billable calls.

If you're refreshing a few dozen profiles every morning, leave it off. Take one page, do your work, and paginate deliberately when you actually need depth.

### The Trigger charges per check, not per new post

The Social Fetch Trigger fires when a watched account, channel, subreddit or search has something new, across TikTok, Instagram, YouTube, X, LinkedIn and Reddit. It works through a Social Fetch monitor: publishing the workflow creates the monitor, unpublishing deletes it, and the monitor checks on your schedule and delivers signed events to the trigger. Testing in the editor gets you a sample event within seconds.

Each check uses credits. Set a monitor to every 15 minutes and you've scheduled 96 checks a day whether or not anything was posted. Before you turn on a tight interval across twenty accounts, work out what a quiet week costs.

### A "not found" is a 200 response, so it bills

This is the part people get wrong in both directions. Genuine failures aren't charged: a bad key, an empty balance, a request that errors out. But a lookup that completes with `lookupStatus` of `not_found`, `private` or `restricted` is a 200, not an error, and it costs credits like any other successful call.

So if your input list is a scraped mess of dead handles and private accounts, you're paying to be told they're dead. Clean and dedupe the list before the paid node, not after it. Same logic applies if you chain a transcript call after a search: filter first, pay second.

Two endpoints stay free at all times, `GET /v1/whoami` and `GET /v1/balance`, so you can health-check a key or watch a balance without spending anything.

## The self-hosted requirement that blocks the Trigger

The Trigger needs your n8n instance reachable at a public `https://` address on port 443. n8n Cloud satisfies that by default. A self-hosted instance on a home network, a VPN-only box or an internal Docker network does not, and no amount of node configuration will fix it.

If you're self-hosted and can't expose 443, skip the Trigger and put a Schedule Trigger in front of the regular Social Fetch node with a list of handles. You lose the "only run when there's something new" behaviour and you'll pay for one call per handle per run, but it works behind a firewall and it's easy to reason about.

On Cloud, or on a self-hosted instance with a proper public address, the Trigger is the cheaper shape for watchlists: one monitor check instead of N account lookups.

## Node version 1 vs 2: why old screenshots don't match

Version 2 is the default for new nodes. Version 1 nodes keep their original behaviour: the full response, one item per page, and most inputs buried under Additional Fields. Updating the package doesn't change existing workflows, so a v1 node you built last year keeps running exactly as it did.

The practical upshot: if you're following a tutorial whose screenshots show everything under Additional Fields, you're looking at v1. Drop a fresh node on the canvas and the same inputs will be sitting on the node itself.

## Four ways to get social data into n8n

| Route | Node on n8n Cloud? | Coverage | Billing unit | Failed or empty lookups | Trigger |
| --- | --- | --- | --- | --- | --- |
| **Social Fetch** (verified community node) | Yes, install from the panel | TikTok, Instagram, YouTube, X, Facebook, LinkedIn, Reddit and more; one operation per endpoint | Credits per endpoint, reported in `meta.creditsCharged` | Request errors not charged; `not_found` / `private` / `restricted` are billed | Yes, monitor-backed, needs public https on 443 |
| **Scrape Everything** (community node) | No, self-hosted node only; on Cloud you use HTTP Request with Header Auth | 9 platforms, 46 endpoints | 1 to 3 credits per call; 100 free credits for new accounts | Data returned is billed, including "not found" and private accounts; platform-side blocks and timeouts are refunded; cache hits are free | None documented |
| **SocialCrawl** (community node or HTTP Request) | Node needs n8n v1.94.0 or newer for one-click verified install; HTTP Request works anywhere | 65 platforms, 574 endpoints per its GitHub repo | Per endpoint, with `credits_used` in the envelope; universal search is a flat 20 credits | 400/402/404 marked non-retryable; balance check is free | Monitors as API operations, not a trigger node |
| **HTTP Request + Scrapersocial** | Yes, nothing to install | TikTok, Instagram, Reddit, LinkedIn and others | $0.005 per credit; a TikTok search result costs 2 credits | Missing captions return 404 and cost nothing | None documented |

A few things that table doesn't show. Scrape Everything's **Cache Days** setting makes a repeat lookup of the same target free, which is a real advantage for daily refreshes of the same accounts. SocialCrawl's node lags its REST API by a version or more, so if you need the newest endpoint, use HTTP Request. Scrapersocial's cheapest plan is $5/month for 1,000 credits, which is the lowest entry price of the four, and it also exposes an MCP endpoint for AI agents.

On retries, the two philosophies diverge in ways that will bite you. Scrapersocial's docs recommend turning Retry On Fail on for 429s and 5xx. SocialCrawl says the opposite, because n8n's Retry On Fail will happily retry a 402 insufficient-credits error and ignores the `Retry-After` header; it wants you to branch on `error.retryable` instead. Social Fetch sits closer to the first camp: failed lookups aren't charged, so turning on Retry On Fail for unattended workflows is safe. If you combine Retry On Fail with an On Error setting of Continue, test it on your own version first; n8n issue #9236, filed against 1.35.0, reported that the retry settings were ignored in that combination.

## Which route fits your workflow

**You have a fixed list of handles and want fresh numbers every morning.** Regular Social Fetch node, Simplify on, Return All off, Schedule Trigger. Boring, cheap, and the item-per-post output drops straight into Sheets or a database. 👉 [Set it up on the Starter plan](https://socialfetch.dev/r/cash20)

**You need to know when an account posts something new.** Use the Trigger if you're on Cloud or already expose https on 443. If you're not, poll on a schedule and eat the per-handle cost.

**You want one keyword search across many platforms in a single call.** SocialCrawl's universal search does exactly that for a flat 20 credits. Social Fetch's search operations are per platform, so the same job is several nodes and several charges. Neither is wrong, they're different shapes.

**You're testing an idea and don't want a subscription.** The 100 free Social Fetch credits, or a $14 prepaid pack, will tell you whether the data quality is good enough before you commit to a monthly plan.

**You need transcripts at volume.** Compare per-endpoint credit costs on the docs pages before you build. Scrapersocial charges 2 credits for a TikTok transcript and has published per-minute pricing for Instagram reel transcripts, though its own docs contradict themselves on whether reel transcripts are available at all, so verify before you design around it. Also check the thread: a 404 for missing captions should cost nothing on most of these APIs, but a private account is a different story on Social Fetch.

## FAQ

**Can I install the Social Fetch node on n8n Cloud?**
Yes. It's a verified community node, so the nodes panel offers an Install node button. You need owner or admin rights on the instance.

**Where does the API key come from, and why did saving fail?**
Create it on the Social Fetch API keys page; it starts with `sfk_`. Paste it into a new Social Fetch API credential. n8n calls `GET /v1/whoami` when you save, so a failure there means a wrong key, a revoked key or a stray space.

**Why was I charged for a lookup that returned nothing?**
Because `not_found`, `private` and `restricted` come back as 200 responses with a lookup status, not as errors. Errors aren't billed; empty answers are.

**Why did one node execution eat so many credits?**
Return All. It follows pagination up to 100 pages and each page is a billed request. Turn it off unless you need the full history, and check `meta.creditsCharged` with Simplify disabled to see the real number.

**Can an n8n AI Agent call this?**
Yes, the node is usable as a tool, so you can attach it to an AI Agent node without writing a tool schema.

**What happens when the balance runs out?**
Metered routes return `402 insufficient_credits`. The node's error message points at the cause, and the request ID links to the Social Fetch request log. Auto-refill can top up from a prepaid pack when the balance gets low.

## Before you buy

Match the plan to the work, not to the biggest number on the page. Refreshing 200 profiles a day plus a handful of comment pulls fits comfortably inside Starter's 18,000 credits. Running monitors across dozens of accounts on a 15-minute schedule does not, and that's the case where Growth earns its $79.

Two checks before you enter a card. First, open the docs page for the two or three endpoints you'll actually call and read their credit costs; multiply by your daily volume and compare against 18,000. Second, confirm your n8n can be reached at a public https address on 443 if you intend to use the Trigger, because that single requirement decides whether you're buying a webhook-driven workflow or a scheduled one.

Everything else is small print you can live with: monthly credits don't roll over, extra seats cost $5 each, and there's no contractual SLA.

👉 [Compare the plans and start with 100 free credits on Social Fetch](https://socialfetch.dev/r/cash20)
