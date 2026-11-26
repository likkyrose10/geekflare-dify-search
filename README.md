# Geekflare Dify Search Comparison: Highlights Cheaper Pricing Options for Integrated Web Queries — Rate Limits, Cost Management, and Reliability Tips for Building Stable Agents (Read More)

*If you've ever tried to stitch a reliable web-search capability into a Dify agent, you know the pain of juggling rate limits, credit accounting, and flaky SERP structures. This guide walks you through the **Geekflare Search API**—the engine that powers the official Dify web-search plugin—while keeping an eye on production-grade concerns like credit budgeting, retry strategies, and schema stability. We'll unpack the exact request/response contracts, show runnable Node/TypeScript snippets, compare credit costs against four well-known competitors, and help you pick the right Geekflare tier for your team's workload. All of this is framed through the lens of **Geekflare**, the platform that has been bootstrapped since 2015, trusted by more than 21,000 businesses, and backed by a 99.9% uptime SLA on Google Cloud and Cloudflare.*  

---  

## What You Actually Get Inside Geekflare's API Suite

When you integrate the Dify web-search plugin, you are calling a single endpoint:  

```
POST https://api.geekflare.com/search
```  

The request body is a JSON payload that lets you toggle four mutually exclusive modes. Each mode consumes a **fixed total credit amount**, so you never need to add a base cost on top of feature-specific costs.  

| Mode | Parameter(s) | Total Credits per Call |
|------|--------------|------------------------|
| **Standard web search** | *none* (just `query`) | **2** |
| **Full Google SERP JSON** | `serp: true` | **2** |
| **Search + scrape top results** | `scrape: true` (1-10 URLs) | **4** |
| **Grounded AI answer** | `groundedAnswer: true` | **5** |

**SERP Mode (Google-Only)**

Enabling `serp: true` returns a rich, structured JSON object that mirrors the first page of Google's search results. The payload includes:  

* **Organic results** – title, snippet, URL, and rich snippets when available.  
* **Ads** – top-of-page and bottom-of-page paid placements.  
* **Google AI Overview** – a concise summary (`data.ai_overview`) with plain-text, HTML, and source citations.  
* **People Also Ask (PAA)** – a list of question/answer pairs extracted from the SERP.  
* **Related searches**, **local pack**, **news**, **images**, and **popular products**.  

All of this is delivered for **2 credits**, regardless of whether you request JSON, Markdown, or HTML output.  

**Geo-Targeting & Device Emulation**

You can steer the search engine to any of the **65,000+ cities** that Google indexes by passing a `city` string like `"Austin,Texas,United States"` or `"London,England,United Kingdom"`. The `location` ISO-country code works as a shorthand. Device type (`device: "desktop"` or `"mobile"`) is also part of the same 2-credit envelope, so you can test mobile-first SERPs without extra cost.  

**Rich Filtering**

Geekflare lets you narrow results with the following filters, all of which are free to apply:  

* `source` – `web`, `news`, `images`.  
* `time` – `any`, `h`, `d`, `w`, `m`, `y`, `d7`.  
* `category` – `general`, `code`, `pdf`, `research`, `linkedin`, `wiki`.  
* `includeDomains` / `excludeDomains` – whitelist or blacklist specific domains.  

**Output Formats**

Set `output: "json"` (default), `"markdown"` or `"html"` to get the data in the shape that best fits your downstream pipeline.  

**Rate Limits & Reliability**

Geekflare enforces **requests-per-second (req/s)** limits per plan:  

* Free – **1 req/s**  
* Starter – **5 req/s**  
* Growth – **10 req/s**  
* Business – **25 req/s**  
* Enterprise – up to **1,000 req/s** (custom)  

These limits are hard caps; exceeding them yields a `429 Too Many Requests` response. The API returns a standard HTTP error body, and **failed 5xx responses consume zero credits**, which is essential for building robust retry loops.  

**Credit Accounting & Alerts**

Every plan ships a monthly credit bucket that **resets on the 1st of each billing cycle**. There is **no rollover**. When you cross **90%** of your allocation, Geekflare sends an email alert; at **100%**, requests are paused until you upgrade or add a one-time credit pack.  

**Proxy Add-On**

Rotating proxy access is an **add-on** that costs **+4 credits** per request and is **available only on paid tiers** (Starter, Growth, Business, Enterprise). The free tier does not include proxy capability.  

**Credits vs. Dollar Rates**

Geekflare publishes per-credit pricing for each tier. For example, the **Growth** plan provides **100,000 credits** for **$69/mo** (monthly) or **$58/mo** when billed annually, which works out to **$0.00069 per credit**. The same credit pool can be spent on any combination of modes, so you can mix standard searches, SERP calls, and AI-grounded answers without worrying about hidden multipliers.  

---  

## Working Code: Calling Geekflare in Minutes

Below are two minimal, production-ready examples that show how a Dify-style plugin can invoke the Search API. The first uses the official **Node.js/TypeScript SDK** (`@geekflare/api-node`). The second is a plain **cURL** request that you can run from a terminal or embed in a shell script.  

### 1️⃣ Node / TypeScript SDK

```ts
import { GeekflareClient } from '@geekflare/api-node';

// Your API key – keep it secret (do NOT commit to repo)
const client = new GeekflareClient({
  apiKey: process.env.GEEKFLARE_API_KEY,
  baseUrl: 'https://api.geekflare.com',
});

async function searchWithPAA(query: string, city = 'Austin,Texas,United States') {
  const payload = {
    query,
    serp: true,               // ask for full SERP JSON
    city,
    device: 'desktop',
    output: 'json',
  };

  try {
    const response = await client.search(payload);
    // The response includes `data.paa` – People Also Ask entries
    console.log('PAA questions:', response.data.paa.map((q: any) => q.question));
    console.log('Top organic titles:', response.data.organic.map((r: any) => r.title));
  } catch (err) {
    console.error('Geekflare request failed:', err);
    // Retry logic – respect 1 req/s for Free tier or 5 req/s for Starter
  }
}

// Example usage
searchWithPAA('best open source ETL frameworks');
```

**Key points for production:**  

* Respect the plan's `req/s` limit by throttling calls (e.g., use `p-limit` or a token bucket).  
* On a `429` response, back-off exponentially and retry; credits are **not** deducted for the failed attempt.  
* Log the `X-RateLimit-Remaining` header to anticipate the 90% usage alert.  

### 2️⃣ cURL Example

```bash
curl -X POST https://api.geekflare.com/search \
  -H "Content-Type: application/json" \
  -H "x-api-key: $GEEKFLARE_API_KEY" \
  -d '{
        "query": "how to monitor data pipelines",
        "serp": true,
        "city": "London,England,United Kingdom",
        "device": "mobile",
        "output": "json"
      }' | jq .data
```

The response includes a top-level `data` object with fields such as `organic`, `ads`, `ai_overview`, `paa`, `local_pack`, and `related_searches`. The `paa` array holds the **People Also Ask** Q&A pairs that Dify can surface directly to the end user.  

---  

## Flat Credits vs. Multiplier Billing: Running the Real Numbers

Because Geekflare's model is **credit-first**, you can compare it directly to competitors that use dollar-per-thousand-queries multipliers. Below we size three realistic Dify workloads and express the cost in credits and plan tiers.  

| Workload | Daily Queries | Monthly Queries | Credits Needed (Standard) | Credits Needed (SERP) | Credits Needed (Scrape) | Credits Needed (Grounded) |
|----------|---------------|----------------|---------------------------|-----------------------|--------------------------|---------------------------|
| **Small knowledge bot** – 10 keywords, 3 queries each | 30 | 900 | 1,800 | 1,800 | 3,600 | 4,500 |
| **Medium research assistant** – 100 keywords, 5 queries each | 500 | 15,000 | 30,000 | 30,000 | 60,000 | 75,000 |
| **Enterprise data-enrichment pipeline** – 1,000 keywords, 10 queries each | 10,000 | 300,000 | 600,000 | 600,000 | 1,200,000 | 1,500,000 |

**Mapping to Geekflare Plans**

* **Small bot** – fits comfortably inside the **Free** tier (500 credits) if you use only **standard** searches (2 credits each). Switch to **SERP** mode (still 2 credits) and you stay under the limit.  
* **Medium assistant** – requires **30,000 credits** for standard or SERP calls. The **Starter** plan provides **10,000 credits**, so you'd need a **Blaze** pack (50,000 credits for $50) on top of Starter, or upgrade to **Growth** (100,000 credits for $69/mo).  
* **Enterprise pipeline** – exceeds the Business tier's 1,000,000 credits if you mix scrape and grounded answers. You'd need **Enterprise** custom limits (up to 1,000 req/s) and a negotiated credit volume.  

**Competitor Credit Multipliers**

| Vendor | Pricing Model | Typical Cost per 1 K Queries |
|--------|---------------|------------------------------|
| **SearchApi.io** | Tiered monthly volume (see their pricing page) | See SearchApi.io pricing |
| **Brave Search API** | $5 / 1 K searches, $4 / 1 K AI answers + token fees | See Brave Search pricing |
| **Serper** | Pre-paid Google SERP packs (price per pack varies) | See Serper pricing |
| **Exa** | $7 / 1 K searches, +$1 / 1 K content, $5 / 1 K answers | See Exa pricing |

Geekflare's **flat-credit** approach eliminates hidden per-feature multipliers. For example, a **grounded AI answer** costs **5 credits** regardless of the underlying LLM usage, whereas Brave adds a separate token-cost line item.  

---  

## Full Geekflare Tier Matrix and Billing Policies

| Tier | Monthly Price | Credits / Mo | Credit Cost / Credit | Req/s | Team Seats | Log Retention | Proxy Add-On | Notes  | Link |
|------|---------------|--------------|----------------------|------|------------|---------------|--------------|------- | --- |
| **Free** | $0 | 500 | — | 1 | 1 | 7 days | **No** proxy | No credit card required  | [Start Free](https://geekflare.com/pricing/) |
| **Starter** | $19 | 10,000 | $0.0019 | 5 | 3 | 30 days | +4 credits per request | Good for small bots  | [Get Starter](https://geekflare.com/pricing/) |
| **Growth** | $69 /mo **or** $58 /mo billed yearly | 100,000 | $0.00069 | 10 | 5 | 30 days | +4 credits per request | Most popular  | [Get Growth](https://geekflare.com/pricing/) |
| **Business** | $349 | 1,000,000 | $0.000349 | 25 | 25 | 90 days | +4 credits per request | Enterprise-grade  | [Get Business](https://geekflare.com/pricing/) |
| **Enterprise** | Custom | Custom | Custom | up to 1,000 | Custom | Custom | Custom | Negotiated SLA  | [Contact Sales](https://geekflare.com/pricing/) |

**Billing policies you must know:**  

* **No credit rollover** – each month's credits reset on the 1st.  
* **90% usage alert** – email notification; at **100%** the API pauses.  
* **7-day money-back guarantee** – if you consume less than **10%** of your plan's credits.  
* **Failed 5xx requests are free** – useful for implementing exponential back-off without credit waste.  
* **One-time credit packs** (valid 1 year, stackable):  

| Pack | Price | Credits | Approx. $/1K Credits |
|------|-------|---------|----------------------|
| Spark | $10 | 5,000 | $2.00 |
| Blaze | $50 | 50,000 | $1.00 |
| Inferno | $100 | 100,000 | $1.00 |
| Supernova | $200 | 200,000 | $1.00 |

You can buy a pack at any time and apply it to any tier, which is handy for occasional spikes (e.g., a quarterly data-enrichment run).  

---  

## Using Geekflare Across Code, AI Agents, and No-Code Flows

**Official SDKs**

| Language | Package | Install Command |
|----------|---------|-----------------|
| **Python** | `geekflare-api` | `pip install geekflare-api` |
| **Node / TypeScript** | `@geekflare/api-node` | `npm install @geekflare/api-node` |
| **Go / PHP / Java / Ruby** | REST examples in docs | — |

All SDKs share the same authentication model (`x-api-key` header) and expose a thin wrapper around the `/search` endpoint, plus helpers for pagination and error handling.  

**Hosted MCP (Managed Connector Platform)**

Geekflare ships a hosted MCP server at **`https://mcp.geekflare.com/mcp`**. The MCP bundles **18 tools**—including `search`, `webScrape`, `screenshot`, `url2Pdf`, `metaScrape`, and more—behind a single OAuth flow. You can spin up the MCP locally with `npx -y @geekflare/mcp`. The MCP is especially useful when you want to orchestrate multi-step pipelines (search → scrape → extract) without writing glue code.  

**AI Framework Integrations**

* **LangChain** – install `pip install langchain-geekflare`. The provider implements `search` and `scrape` chains that return structured objects ready for downstream LLM prompting.  
* **LlamaIndex** – install `pip install llama-index-tools-geekflare`. Offers a `GoogleSERPReader` that parses the `paa` field directly into indexable nodes.  
* **Vercel AI SDK** – the NPM package `@geekflare/ai-sdk` (no external link needed) adds a `search` tool that can be bound to Vercel's serverless functions.  

These integrations let you embed the same credit-aware API into any LLM-driven workflow, including Dify agents.  

**No-Code Connectors**

* **n8n** – a verified node (`n8n.io`) lets you configure a "Search" action with all the filters described above.  
* **Zapier** – a ready-made "Search Google SERP" trigger (`zapier.com`).  
* **Make (formerly Integromat)** – a Geekflare module (`make.com`).  
* **Google Sheets** – you can call the API via Apps Script or the built-in `IMPORTJSON` pattern (no external URL required).  

These connectors respect the same credit accounting, so you can monitor usage in the Geekflare dashboard even when the calls originate from a visual workflow.  

---  

## An Independent Side-by-Side Look at Leading Providers

| Feature | **Geekflare** | SearchApi.io | Brave Search API | Serper | Exa |
|---------|---------------|--------------|------------------|--------|-----|
| **Engine** | Google SERP (page 1) | Multi-engine (Google, Bing, etc.) | Independent index | Google SERP | Neural semantic search |
| **Built-in Scrape** | Yes (`scrape:true`) | No – separate product | No | No | No |
| **People Also Ask** | Included in SERP JSON | Not guaranteed | Not provided | Not provided | Not provided |
| **Credit Model** | Flat credits per call | Tiered monthly volume | $5/1K search + answer fees | Pre-paid packs | $7/1K search + add-ons |
| **Rate Limits** | 1 / 5 / 10 / 25 req/s (Enterprise up to 1,000) | Varies per plan | 10 req/s default | 5 req/s default | 1 / 5 / 10 / 25 req/s (Enterprise up to 1,000) |
| **Proxy Access** | Add-on (+4 credits) on paid tiers | Separate proxy product | Not included | Not included | Not included |
| **Pricing Transparency** | Fixed credit buckets, no hidden per-feature fees | Tiered, price list on site | Simple per-K pricing, token fees separate | Pack-based, price list on site | Detailed per-feature pricing |
| **Uptime SLA** | 99.9% (GCP + Cloudflare) | vary by plan — see vendor pricing | 99.9% (self-hosted) | 99.9% (cloud) | 99.9% (cloud) |
| **Free Tier** | 500 credits, 1 req/s | 100 requests/day | No free tier | 100 requests/day | No free tier |

**Takeaway:** Geekflare gives you the most **feature-dense** package for a single credit cost: Google SERP JSON with PAA, optional scraping, and AI-grounded answers—all behind one API key. Competitors either split these capabilities across multiple products or charge extra per-feature fees, which can quickly erode budget predictability for Dify agents that need both search and extraction.  

---  

## Which Geekflare Plan Makes Sense for Your Team Stage?

| Monthly Request Volume (Standard 2-credit calls) | Approx. Credits Needed | Recommended Tier | Reason |
|-----------------------------------------------|------------------------|------------------|--------|
| **≤ 250** (Free tier ceiling) | ≤ 500 | **Free** | No credit card, 1 req/s sufficient for low-traffic bots |
| **≈ 2,500** (e.g., 10 keywords × 5 queries × 30 days) | 5,000 | **Starter** | 10,000 credits gives headroom, 5 req/s handles bursty traffic |
| **≈ 15,000** (medium research assistant) | 30,000 | **Growth** + **Blaze** pack (optional) | 100,000 credits covers mixed SERP + scrape workloads; 10 req/s fits parallel Dify agents |
| **≈ 150,000** (large content-enrichment) | 300,000 | **Business** | 1,000,000 credits and 25 req/s support high concurrency |
| **> 300,000** (enterprise-scale pipelines) | > 600,000 | **Enterprise** (custom) | Custom credit volume and up to 1,000 req/s for massive parallelism |

**One-Time Packs** can bridge gaps: a **Blaze** pack ($50) adds 50,000 credits, while **Supernova** ($200) adds 200,000 credits, both valid for a full year. Use them when you have seasonal spikes (e.g., quarterly market-trend scans).  

---  

## How Engineers Should Judge a Dify Web Search Plugin Provider

1. **Credit Predictability** – Fixed-credit costs per mode avoid surprise per-token fees when you add AI-grounded answers.  
2. **Feature Bundling** – A single endpoint that returns SERP, PAA, and optional scraped HTML reduces orchestration complexity.  
3. **Rate-Limit Granularity** – Knowing the exact `req/s` ceiling lets you design throttling logic that stays within SLA without hammering the provider.  
4. **Proxy Availability** – If you need to bypass geo-blocks, an add-on that simply adds **+4 credits** per request is far simpler than managing a separate proxy service.  
5. **Reliability Guarantees** – 99.9% uptime, free-on-error credits, and a 7-day refund window give you a safety net for production roll-outs.  

---  

## Annual vs. Monthly Billing — Plus One-Time Credit Packs

Geekflare's **Growth** plan illustrates the annual-vs-monthly trade-off clearly:  

* **Monthly** – $69 per month, 100,000 credits.  
* **Yearly** – $58 per month (billed once a year), still 100,000 credits.  

The **2-month free** discount is baked into the $58 figure; you do **not** need to compute an annual lump sum. If your team can commit to a year, you save the equivalent of two months' fees while retaining the same credit pool.  

**Refund policy** – Cancel anytime within the first 7 days and receive a full refund as long as you have used less than **10%** of your allocated credits.  

**Credit packs** – Purchase a **Spark** pack for $10 (5,000 credits) when you need a quick boost, or a **Supernova** pack for $200 (200,000 credits) for a quarterly data-science sprint. Packs never expire within a year, and they stack on top of any existing subscription.  

---  

## When Geekflare Is the Right Call (and When It Isn't)

**Right for you** if:  

* You need **Google SERP** data **including PAA** and want to avoid stitching together separate search and scraping services.  
* Your Dify agents require **grounded AI answers** with inline citations, and you prefer a flat credit cost over per-token pricing.  
* You value **predictable credit budgeting**, 99.9% uptime, and a generous free tier for prototyping.  

**Maybe not the best fit** if:  

* Your use case depends on **Bing, DuckDuckGo, or other non-Google engines**—Geekflare is Google-only.  
* You need **deep pagination** beyond the first SERP page; Geekflare only returns page 1.  
* You require **specialized verticals** such as Google Maps, Flights, or Trends, which are not exposed via the Search API.  

Even with these limitations, Geekflare's **4.9 overall rating** (G2 4.8, Google 4.9, Product Hunt 5.0) and **99.9% uptime** make it a solid default choice for most Dify-based knowledge-graph or research assistants.  

---  

## Frequently Asked Questions

**What is the difference between `serp:true` and `scrape:true`?**  
`serp:true` returns the structured Google SERP JSON (including PAA, local pack, etc.) for **2 credits**. `scrape:true` goes a step further: after performing the search, it fetches the full HTML of the top 1-10 result pages and returns them, costing **4 credits total**.  

**Can I mix modes in a single request?**  
No. Each request must specify exactly one mode (`serp`, `scrape`, or `groundedAnswer`). Mixing would double-count credits, which the API deliberately prevents.  

**How do I monitor credit consumption in real time?**  
The dashboard shows a live counter and sends an email at **90%** usage. Additionally, each response includes the `X-RateLimit-Remaining` header, which you can log and act upon in your application.  

**Is there a way to get higher rate limits without moving to Enterprise?**  
The highest tier before Enterprise is **Business**, which offers **25 req/s**. If you need more, you must contact Geekflare for a custom Enterprise agreement that can scale up to **1,000 req/s**.  

**Do failed 5xx responses affect my credit balance?**  
No. Credits are only deducted on successful responses (2xx, 3xx, or client-error 4xx). This makes it safe to implement retries without worrying about hidden credit loss.  

---

Explore plans on [Geekflare Pricing](https://geekflare.com/pricing/), read the [Search API Docs](https://docs.geekflare.com/guides/search.md), or test the [Geekflare Search API](https://geekflare.com/search/) on the card-free Free tier (500 credits/month).
