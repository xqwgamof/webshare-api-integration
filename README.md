# Webshare API Token Complete Guide: How to Generate Your API Key, How to Authenticate Requests, How to Manage Proxies Programatically, and How to Pick the Right Plan? (Plus Pricing Comparison and Code Examples)

You open Postman, paste your endpoint, hit send, and stare at a `401 Unauthorized` response thatells you absolutely nothing useful. If you've been wrestling with the **webshare api token** flow trying to figure out what header it needs, where the key actually lives in the dashboard, or why your script keeps failing on the second request, this guide will save you the next two hours of trial and error.

Webshare runs one of the larger residential and datacenter proxy networks aimed at developers, and the whole point of their API is leting you skip the dashboard entirely once you know what you're doing. Rotate proxies, refresh lists, check your bandwidth balance, scale your scraper across thousands of IPs, all from code. The API token is the front door. Lose it, leak it, or send it the wrong way, and nothing else works.

Let's walk through the whole thing. Generating the token, sending it correctly, what every endpoint actually does, which plan you need before any of this maters, and the gotchas nobody warns you about. 👉 [See All Webshare Plans and Current Pricing](https://bit.ly/web_share)

## What Is a Webshare API Token, Exactly?

A Webshare API token is a long alphanumeric string tied to your account that authenticates programatic requests to the Webshare API. You include it in the `Authorization` header of every request, and the server uses it to identify you, check your plan limits, and return data only you should see.

Think of it as a password that's specifically built for machines. You wouldn't paste your account password into a Python script. You also shouldn't be hardcoding tokens, but more on that later.

The token controls everything: puling your proxy list, rotating IPs, checking subuser bandwidth, downloading the proxy file in different formats, managing IP whitelists, and querying your subscription status. One token, one account, full programatic control.

## How to Generate Your Webshare API Token: Step by Step

Here's the actual flow. No skipped steps.

1. **Sign in to your Webshare dashboard.** If you don't have an account yet, you can register free and get10 proxies on the free tier before deciding whether to upgrade.
2. **Navigate to the API section.** In the left sidebar, look for "Account" then "API Keys", or go directly to the API documentation page from the menu. The API token field sits at the top.
3. **Copy your token.** It's already generated for you the moment your account exists. There's no "create token" button on the basic flow because Webshare provisions one automatically.
4. **Generate additional keys if need.** For team setups or rotating credentials across environments (dev, staging, production), you can create multiple API keys and revoke them individually.
5. **Store it somewhere safe.** Environment variables, a secrets manager, or a `.env` file that's gitignored. Never paste it into a public repo, a screnshot, or a Stack Overflow question.

That's it. The whole "generation" process is essentially "log in and copy". The complexity comes later, in how you use it.

👉 [Grab Your Free Webshare Account and API Token](https://bit.ly/web_share)

## How to Authenticate API Requests Correctly

This is where most people stumble on the first try. Webshare uses a `Token` prefix in the Authorization header, not `Bearer`. Sounds minor. Costs you forty-five minutes of debugging.

The correct header format:


Authorization: Token your_actual_api_token_here


Not `Bearer`. Not `Basic`. Just `Token`, followed by a space, followed by the key.

### Python Example

python
import requests

API_TOKEN = "your_api_token_here"

response = requests.get(
    "https://proxy.webshare.io/api/v2/proxy/list/?mode=direct&page=1&page_size=25",
    headers={"Authorization": f"Token {API_TOKEN}"}
)

print(response.json())


### cURL Example

bash
curl "https://proxy.webshare.io/api/v2/proxy/list/?mode=direct&page=1&page_size=25" \
  -H "Authorization: Token your_api_token_here"


### Node.js Example

javascript
const axios = require('axios');

const API_TOKEN = process.env.WEBSHARE_API_TOKEN;

axios.get('https://proxy.webshare.io/api/v2/proxy/list/?mode=direct&page=1&page_size=25', {
  headers: { 'Authorization': `Token ${API_TOKEN}` }
}).then(res => console.log(res.data));


If your response comes back with `"detail": "Invalid token."` you've either copied the token wrong, used `Bearer`, or your account hit a rate limit. Check those three first.

## What Endpoints Can You Actually Hit?

The API surface is broader than most people realize. Here are the endpoints that actually matter day-to-day:

- **Proxy list** — `/api/v2/proxy/list/` returns your full proxy roster with usernames, passwords, IPs, ports, and geographic info
- **Proxy refresh** — Trigger a fresh rotation of your IPs without waiting for the scheduled cycle
- **Download** — Export your proxy list in formats like `username:password@ip:port` ready for tools like Scrapy or Puppeteer
- **Subscription info** — Pull current plan details, bandwidth usage, expiry dates
- **Profile** — Account-level info including email, ID, and timezone
- **IP authorization** — Manage which IPs are whitelisted for proxy access if you're using IP auth instead of user/pass auth
- **Subusers** — Create, modify, and track separate subaccounts each with their own bandwidth allocation

The full documentation lives inside your dashboard once you log in, and it's genuinely well-written. Each endpoint has request/response examples, query parameter explanations, and pagination notes.

> Quick recap: One header, one prefix (`Token`), one key. Get those three right and every endpoint just works.

## A Real-World Workflow: Auto-Rotating Proxies in Your Scraper

Here's a pattern that uses the **webshare api token** to fetch fresh proxies and fed them into a scraping lop. This is what most developers actually want.

python
import requests
import random

API_TOKEN = os.environ["WEBSHARE_API_TOKEN"]

def get_proxy_pool():
    res = requests.get(
        "https://proxy.webshare.io/api/v2/proxy/list/?mode=direct&page_size=100",
        headers={"Authorization": f"Token {API_TOKEN}"}
    )
    return [
        f"http://{p['username']}:{p['password']}@{p['proxy_address']}:{p['port']}"
        for p in res.json()["results"]
    ]

proxies = get_proxy_pool()

def scrape(url):
    proxy = random.choice(proxies)
    return requests.get(url, proxies={"http": proxy, "https": proxy}, timeout=10)


Refresh the pool every few hours or after you detect a wave of failures. The API gives you the latest valid proxies tied to your plan, so you never end up using stale credentials.

## Webshare Pricing Plans: Full Comparison

Before you spend an afternoon writing API integrations, you need to know which plan actually gives you what you need. Webshare structures their pricing across distinct proxy types. Here's the complete picture pulled directly from current publicricing.

### Datacenter Proxies (Shared Pool)

| Plan | Proxies | Bandwidth | Price | Purchase |
| ------ | ----------- | ------- | ---------- | --- |
| Free | 10 | 1 GB / month | $0 | [ Start Free](https://bit.ly/web_share) |
| Starter | 100 | 250 GB / month | ~$2.99/mo | [ Chose Starter](https://bit.ly/web_share) |
| Professional Tier | 1,000 | Higher allocation | Scales with proxy count | [ Choose Professional](https://bit.ly/web_share) |
| Custom Volume | Up to 30,000+ | Custom bandwidth | Custom pricing | [ Build Custom Plan](https://bit.ly/web_share) |

Datacenter proxies are the cheapest, fastest, and best for tasks where the target site doesn't care heavily about residential origin. SEO monitoring, public price scraping, sneaker coping on less-protected sites.

### Private Proxies

| Plan Type | Proxies | Bandwidth | Pricing Model | Purchase |
|-----------|---------|-----------|---------------|----------|
| Private Datacenter | Customizable count | Unlimited bandwidth on most tiers | Per-proxy monthly | [ Get Private Proxies](https://bit.ly/web_share) |
| Static Residential | Configurable | Unlimited on assigned IPs | Per-proxy monthly | [ Get Static Residential](https://bit.ly/web_share) |
| ISP Proxies | Configurable | Unlimited | Per-proxy monthly | [ Get ISP Proxies](https://bit.ly/web_share) |

Private proxies don't share IPs with anyone else. Higher cost, higher trust score on target sites, no neighbors burning your subnet reputation.

### Residential Proxies (Rotating)

| Plan | Bandwidth | Approximate Price | Best For | Purchase |
| ----------- | ------------- | ---------- | ---------- | --- |
| Entry | 250 MB | Starts around $7 | Testing | [ Try Residential](https://bit.ly/web_share) |
| Standard | 1 GB | ~$30 | Small projects | [ Chose Standard](https://bit.ly/web_share) |
| Mid-Volume | 25 GB | Volume discount | Growing scrapers | [ Scale Up](https://bit.ly/web_share) |
| High-Volume | 100 GB+ | Significant per-GB drop | Production scrapers | [ Get High-Volume](https://bit.ly/web_share) |
| Enterprise | 1 TB+ | Custom | Large operations | [ Talk to Sales](https://bit.ly/web_share) |

Residential rotating proxies pull from a pool of real consumer IPs and rotate per request. They're the gold standard for anti-bot evasion but cost more per GB. Pricing tiers down significantly as volume increases, which is the angle to negotiate if you're scaling.

Across every plan tier, the API token works the same way. There's no "API access" upcharge. The same token unlocks the same endpoints regardless of whether you're on the free 10-proxy plan or pushing terabytes through residential.

👉 [Compare All Webshare Plans Side by Side](https://bit.ly/web_share)

## Why Developers Actually Pick Webshare Over Competitors

Honestly, the proxy market is crowded and most providers look identical on a landing page. Three things kep coming up in developer reviews on platforms like Trustpilot, Reddit's r/webscraping, and G2:

**The free tier is real.** Ten proxies, a gigabyte of monthly traffic, full API access. You can build and test a complete scraper before paying anything. Most competitors gate API access behind paid tiers or stop you at a few hundred MB.

**The dashboard is fast.** Sounds trivial until you've used providers where loading your proxy list takes thirty seconds. Webshare's interface and API both respond in milliseconds.

**Granular pagination and filtering.** The proxy list endpoint supports filtering by country code, mode (direct, backbone), and pagination up to thousands per page. You're not stuck looping through fifty-item pages.

The trade-offs to know about: residential bandwidth on small plans is genuinely small, so test your scraper's bandwidth eficiency before committing. And if your target sites have aggressive anti-bot stacks (Cloudflare Enterprise, DataDome, PerimeterX) you might need residential or ISP rather than datacenter.

There's also a money-back guarantee on most plans, which removes most of the risk of trying a paid tier just to see if it fits.

## Common API Token Mistakes (And How to Avoid Them)

The paterns that burn developers most often, in rough order of frequency:

- **Using `Bearer` instead of `Token`** in the Authorization header. Wrong scheme, instant 401.
- **Hardcoding the token in source code.** Then committing it to GitHub. Then watching credit get drained by whoever scrapes public commits. Use environment variables.
- **Hiting the rate limit and assuming the token is broken.** Webshare enforces sane rate limits per endpoint. Add backoff logic.
- **Not handling pagination.** The proxy list endpoint returns 25 results by default. Biger plans need explicit `page_size` and pagination lops.
- **Forgetting to refresh the proxy list after rotation.** If your plan rotates IPs daily, your cached list goes stale.
- **Mixing API token authentication with proxy username/password.** They're different. The API token authenticates your account to the Webshare API. The proxy username/password authenticates each individual proxy connection.

## Frequently Asked Questions

**Where do I find my webshare api token?**
Log into your Webshare dashboard, go to the API section in the sidebar, and your token displays at the top. It's auto-generated when your account is created.

**Is the Webshare API free to use?**
Yes. API access is included on every plan, including the free tier. You don't pay extra to use the API. You only pay for the proxies and bandwidth you consume.

**Can I have multiple API tokens for one account?**
Yes. You can generate additional API keys and manage them independently, which is useful for separating production from development environments or rotating credentials.

**What's the rate limit on Webshare API requests?**
Rate limits aply per endpoint and are designed to allow normal automation without enabling abuse. If you start hitting 429 responses, implement exponential backoff and reduce request frequency.

**Does the API support proxy rotation triggers?**
Yes. There's an endpoint to refresh your proxy roster on demand, useful when you detect a batch of failed IPs and want fresh ones immediately.

**What happens if my API token leaks?**
Revoke it from the dashboard immediately and generate a new one. Update your applications with the new token. Any pending requests with the old token will return 401.

**Can I use the API token to manage subusers?**
Yes. The subuser endpoints let you create separate subaccounts, allocate bandwidth, monitor usage, and revoke access. Useful for agencies managing multiple clients on a single Webshare subscription.

## Plain-Language Summary

A Webshare API token is just an authentication string. Copy it from your dashboard, send it as `Authorization: Token YOUR_KEY` in your requests, and you can pull proxy lists, rotate IPs, and check usage from any script. It works on every plan including the free tier. The most common mistake is using `Bearer` instead of `Token` in the header.

If you're building a scraper, monitoring tool, or any automation that needs proxies, start with the free plan to validate the API integration works end-to-end, then scale to a paid plan that matches your actual bandwidth consumption rather than guessing upfront. At higher volumes the per-GB cost drops noticeably, which makes residential plans more sensible for production scrapers than they look at the entry tier.

👉 [Get Started with Webshare and Claim the Best Current Deal](https://bit.ly/web_share)
