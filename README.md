# How to Scrape Amazon with Proxies: The Complete Python Guide That Actually Works

Amazon has over 350 million products. Prices change hourly. Reviews pile up by the thousands. For anyone doing e-commerce research, competitive intelligence, or market analysis, that data is pure gold — if you can get to it.

The catch? Amazon is probably the most aggressively anti-scraping website on the internet. It doesn't just block you. It misleads you. You'll get a 200 OK response with a fake page. Or a silent CAPTCHA. Or data that's just slightly wrong enough to be useless. Amazon doesn't fight fair, and it shouldn't — it's protecting its business.

That's why scraping Amazon without proxies is basically a waste of time. You'll get banned within minutes at any reasonable request volume. This guide walks you through how to scrape Amazon with proxies the right way: what tools you need, how to set them up, the Python code to make it work, and how to choose a proxy provider that won't let you down halfway through a 50,000-product crawl.

---

## Why Amazon Is So Hard to Scrape

Before jumping into the code, it helps to understand what you're actually dealing with.

Amazon doesn't just check your IP. It builds a behavioral fingerprint — your IP, your user-agent string, your request timing, whether you're following realistic browsing patterns, whether your headers look like a real browser, and whether your requests are coming in with suspicious consistency. A real person browsing Amazon doesn't hit 300 product pages in 45 seconds. A bot does.

Amazon uses AWS WAF (Web Application Firewall) as its primary defense layer. When it flags your traffic, the response isn't always obvious. Sometimes you get a hard block. More often, you get:

- A CAPTCHA that appears to be optional but silently gates all future responses
- "Robot check" pages disguised as Amazon login flows
- Product pages that load but return empty or misleading data
- 503 errors that cycle without explanation

The defense against all of this is layered: rotating IP addresses, realistic headers, randomized timing, and session management. Proxies handle the IP rotation piece — and it's the most important piece.

---

## Residential vs. Datacenter Proxies for Amazon

Not all proxies work equally well for Amazon. There are two main categories, and they behave very differently.

**Datacenter proxies** come from cloud servers — AWS, Azure, DigitalOcean. They're fast and cheap, but Amazon recognizes datacenter IP ranges easily. For light scraping they can work, but at scale you'll hit blocks fast. Amazon is particularly aggressive about datacenter traffic because that's where most scrapers live.

**Residential proxies** are IP addresses assigned by real ISPs to real home users. When a request comes in from a residential IP, Amazon sees what looks like a regular person in Des Moines checking a product page. These are significantly harder to block at the individual IP level, because blocking them means blocking real users.

For serious Amazon scraping, residential proxies are the standard choice. The trade-off is cost — residential bandwidth is more expensive than datacenter. But the success rate difference is dramatic enough that most people who've tried both don't go back.

**Mobile proxies** sit in an interesting middle ground: they're residential IPs from cellular networks, and Amazon trusts them even more than standard residential IPs because mobile users are expected to have high traffic variance. They're the most expensive option, but if you're hitting Amazon's harder-to-scrape pages, they're worth considering.

---

## Setting Up Your Python Amazon Scraper with Proxies

Here's a practical setup that actually works. We'll use Python with the `requests` library and BeautifulSoup for parsing.

### Step 1: Install Dependencies

bash
pip install requests beautifulsoup4 fake-useragent


### Step 2: Configure Proxy Connection

With a service like DataImpulse, your proxy connection follows this pattern:

python
import requests
from bs4 import BeautifulSoup
import time
import random
from fake_useragent import UserAgent

# Proxy credentials
LOGIN = "your_login"
PASSWORD = "your_password"
HOSTNAME = "gw.dataimpulse.com"
PORT = 823

proxy_url = f"http://{LOGIN}:{PASSWORD}@{HOSTNAME}:{PORT}"
proxies = {
    "http": proxy_url,
    "https": proxy_url
}


The key here is using rotating residential proxies — every request automatically goes through a different IP from the pool. With DataImpulse you get access to 90M+ residential IPs across 195 countries, so you're not burning through the same handful of addresses.

### Step 3: Build Realistic Headers

This is where a lot of people get lazy and then wonder why their scraper keeps failing:

python
ua = UserAgent()

def get_headers():
    return {
        "User-Agent": ua.random,
        "Accept-Language": "en-US,en;q=0.9",
        "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
        "Accept-Encoding": "gzip, deflate, br",
        "DNT": "1",
        "Connection": "keep-alive",
        "Upgrade-Insecure-Requests": "1",
    }


Rotating user agents with `fake_useragent` gives each request a different browser identity. Amazon checks this — using the same UA string across thousands of requests is a fast path to getting flagged.

### Step 4: Write the Scraper

Here's a function that scrapes an Amazon search results page with retry logic:

python
def scrape_amazon_search(keyword, max_retries=3):
    search_url = f"https://www.amazon.com/s?k={keyword.replace(' ', '+')}"
    
    for attempt in range(max_retries):
        try:
            # Random delay — don't rush
            time.sleep(random.uniform(2, 5))
            
            response = requests.get(
                search_url,
                proxies=proxies,
                headers=get_headers(),
                timeout=30
            )
            
            if response.status_code == 200:
                soup = BeautifulSoup(response.content, "html.parser")
                
                # Check for bot detection
                if "robot" in response.url or "captcha" in response.text.lower():
                    print(f"Bot detection triggered, retrying... ({attempt + 1})")
                    time.sleep(random.uniform(5, 10))
                    continue
                
                return soup
            else:
                print(f"Status {response.status_code}, retrying...")
                
        except Exception as e:
            print(f"Error: {e}, retrying...")
            time.sleep(random.uniform(3, 7))
    
    return None


def extract_products(soup):
    products = []
    
    if not soup:
        return products
    
    # Amazon product cards
    items = soup.select('[data-component-type="s-search-result"]')
    
    for item in items:
        product = {}
        
        # Title
        title_el = item.select_one("h2 a span")
        product["title"] = title_el.get_text(strip=True) if title_el else "N/A"
        
        # Price
        price_el = item.select_one(".a-price .a-offscreen")
        product["price"] = price_el.get_text(strip=True) if price_el else "N/A"
        
        # Rating
        rating_el = item.select_one(".a-icon-star-small .a-icon-alt")
        product["rating"] = rating_el.get_text(strip=True) if rating_el else "N/A"
        
        # ASIN (product ID)
        asin = item.get("data-asin", "N/A")
        product["asin"] = asin
        product["url"] = f"https://www.amazon.com/dp/{asin}" if asin != "N/A" else "N/A"
        
        products.append(product)
    
    return products


### Step 5: Run and Save to CSV

python
import csv

def main():
    keyword = "wireless headphones"
    print(f"Scraping Amazon for: {keyword}")
    
    soup = scrape_amazon_search(keyword)
    products = extract_products(soup)
    
    if not products:
        print("No products found — check proxy setup or Amazon response")
        return
    
    # Save to CSV
    with open("amazon_products.csv", "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["title", "price", "rating", "asin", "url"])
        writer.writeheader()
        writer.writerows(products)
    
    print(f"Saved {len(products)} products to amazon_products.csv")

if __name__ == "__main__":
    main()


---

## Amazon's Two Page Types: What You're Actually Scraping

When you scrape Amazon, you're dealing with two fundamentally different page types, and they require slightly different approaches.

**Search/listing pages** are the results you see when you search for something. They show basic info: titles, prices, ratings, image thumbnails, and product URLs. These are the entry point for most scrapers — you collect ASINs here, then drill into individual pages.

**Product detail pages** are the individual product pages (e.g., `amazon.com/dp/ASIN`). These have the full description, all specifications, the complete review breakdown, and usually more accurate pricing data. They're also more heavily guarded — Amazon knows product pages are where the valuable data lives.

For a complete scraping pipeline, you typically:

1. Scrape search pages to collect a list of ASINs
2. Feed those ASINs into a second scraper that hits individual product pages
3. Combine the data and save it

The request delay between product page hits should be longer than between search page hits — 3-8 seconds per request, randomized. And each request needs fresh headers and ideally a fresh proxy IP.

---

## Anti-Detection Tactics That Actually Matter

Here's the short list of things that actually move the needle on Amazon scraping success rates:

**Randomize everything you can.** Request timing, user agents, header order — all of it. Real browsers don't behave identically across requests. Bots do.

**Use sessions for continuity, but rotate IPs.** A `requests.Session()` lets you maintain TCP connections and cookie state — this looks more like a real browser. But you still want your proxy provider to rotate the underlying IP per-request or every few requests.

**Respect 429 and back off.** If Amazon returns a rate-limit response, don't immediately retry. Wait 30-60 seconds, switch to a fresh IP, and try again.

**Check the actual response content, not just the status code.** Amazon regularly returns 200 OK with a CAPTCHA or bot check page. Always verify that your soup actually contains product data before trying to parse it.

**Target specific geo-locations when relevant.** If you're scraping amazon.co.uk, route your requests through UK residential IPs. Amazon localizes content and pricing, and requests coming from the wrong country can trigger additional scrutiny. With DataImpulse, geo-targeting down to country, city, and even ZIP code is included — no extra fee for the country level.

---

## DataImpulse Proxy Plans for Amazon Scraping

DataImpulse works on a pay-as-you-go model — you pay for the bandwidth you use, and unused traffic never expires. That's actually a pretty meaningful feature for Amazon scrapers who might run intensive jobs one week and nothing the next.

Here's the full pricing breakdown across all proxy types:

### Residential Proxies — $1/GB

| Plan | Data Included | Price | Price per GB | Purchase |
|------|--------------|-------|-------------|---------|
| Intro (New Users) | 5 GB | $5 | $1.00/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Basic | 50 GB | $50 | $1.00/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Advanced | 1 TB | $800 | $0.80/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $4,000 | Custom | [ Contact Sales](https://dataimpulse.com/?aff=86938) |

### Datacenter Proxies — From $0.45/GB

| Plan | Data Included | Price | Price per GB | Purchase |
|------|--------------|-------|-------------|---------|
| Intro (New Users) | 10 GB | $5 | $0.50/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Basic | 100 GB | $50 | $0.50/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Advanced | 1 TB | $450 | $0.45/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $2,250 | Custom | [ Contact Sales](https://dataimpulse.com/?aff=86938) |

### Mobile Proxies — From $1.60/GB

| Plan | Data Included | Price | Price per GB | Purchase |
|------|--------------|-------|-------------|---------|
| Intro (New Users) | 2.5 GB | $5 | $2.00/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Basic | 25 GB | $50 | $2.00/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Advanced | 1 TB | $1,600 | $1.60/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $8,000 | Custom | [ Contact Sales](https://dataimpulse.com/?aff=86938) |

### Premium Residential Proxies — From $5/GB

| Plan | Data Included | Price | Price per GB | Purchase |
|------|--------------|-------|-------------|---------|
| Intro (New Users) | 1 GB | $5 | $5.00/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Basic | 10 GB | $50 | $5.00/GB | [ Get Started](https://dataimpulse.com/?aff=86938) |
| Custom+ | 5 TB+ | From $20,000 | Custom | [ Contact Sales](https://dataimpulse.com/?aff=86938) |

For most Amazon scraping use cases, the **Residential Proxies Basic or Advanced** plan is the sweet spot. The $1/GB rate is competitive — most other providers charge $3-8/GB for equivalent residential IPs. The Advanced plan drops to $0.80/GB at 1TB scale, which adds up quickly on large crawls.

The key advantages for scrapers specifically:

- **90M+ ethically-sourced IPs** across 195 countries — a large pool means lower chance of hitting a burned IP
- **No traffic expiration** — run your scraper on your schedule, not around a billing cycle
- **Rotating and sticky sessions** — use rotating for per-request IP changes, sticky when you need session continuity
- **SOCKS5 support** — useful for more advanced scraping setups
- **Geo-targeting included** — target specific countries without extra charges

👉 [Try DataImpulse with 5GB for $5 — no subscription required](https://dataimpulse.com/?aff=86938)

---

## When to Use Headless Browsers Instead of Requests

The `requests` + BeautifulSoup setup described above works well for most Amazon pages. But Amazon increasingly uses JavaScript to load certain content — particularly review sections, some pricing data, and pages that detect non-browser traffic patterns.

If you're consistently getting incomplete data or hitting detection even with good proxies, it might be time to step up to a headless browser.

**Playwright** is currently the go-to for this. It's faster than Selenium, has better stealth support, and works well with proxy rotation:

python
from playwright.async_api import async_playwright
import asyncio

async def scrape_with_playwright(url, proxy_url):
    async with async_playwright() as p:
        browser = await p.chromium.launch(
            proxy={"server": proxy_url}
        )
        page = await browser.new_page()
        
        await page.goto(url, wait_until="networkidle")
        content = await page.content()
        
        await browser.close()
        return content


The trade-off: headless browsers use significantly more bandwidth per page than simple HTTP requests, which means higher proxy costs. For Amazon's standard product and search pages, `requests` with good headers and proxies usually gets the job done. Bring in Playwright when you're hitting walls.

---

## Scaling Up: From 100 to 100,000 Products

Once your basic scraper works, scaling introduces new challenges.

**Use asynchronous requests.** Python's `asyncio` with `aiohttp` lets you run many requests concurrently without the overhead of threading. A well-tuned async setup can handle dozens of concurrent requests while keeping per-request delays human-realistic.

**Build a request queue.** Instead of scraping linearly, use a queue (Redis works well) to distribute work across multiple scraper instances. Each instance pulls a URL, scrapes it, saves the result, and pulls the next.

**Monitor your success rate.** Track the percentage of requests that return valid product data vs. blocks/captchas. If it drops below 80%, something's wrong — usually it's an IP pool issue, headers problem, or insufficient delay. A good proxy provider with a large pool keeps that rate high.

**Cache ASINs you've already scraped.** Amazon's product catalog is huge but not infinitely dynamic. Avoid re-scraping products you've recently hit unless you specifically need fresh price data.

For high-volume operation, DataImpulse's Custom+ plans offer dedicated account management and customized pricing — useful when you're moving terabytes of proxy traffic per month. The no-expiration model also means you can burst heavily one week and go quiet the next without wasting paid bandwidth.

---

## Frequently Asked Questions

**Is scraping Amazon legal?**

Scraping publicly available data isn't generally illegal, but it does violate Amazon's Terms of Service. Amazon's typical response is IP blocking and CAPTCHA deployment, not legal action — but before building a commercial product on scraped Amazon data, it's worth checking with a lawyer who knows your jurisdiction.

**Do I need residential proxies or will datacenter proxies work?**

Datacenter proxies work for low-volume scraping (a few hundred requests). For anything larger, Amazon's IP reputation systems will start blocking datacenter subnets. Residential proxies are more reliable for sustained, high-volume Amazon scraping.

**How do I handle CAPTCHAs?**

The best strategy is to avoid triggering them: realistic headers, appropriate delays, rotating IPs, and not running at bot-like speeds. If you're still hitting CAPTCHAs frequently, your IP pool may be too small or your delays too short. Services like 2captcha exist for CAPTCHA solving, but they add latency and cost.

**What data can I actually extract from Amazon?**

Publicly visible data includes: product titles, descriptions, prices (including sale prices), ratings, review counts and text, Best Sellers Rank, product images, ASINs, seller information, and category data. Anything behind a login wall is off-limits.

**Why do I get 200 OK but empty pages?**

Amazon does this deliberately. The response looks successful but the content is a bot-check page. Always validate your response contains expected HTML elements before parsing. Check for "robot" in the URL, look for the Amazon search input or a product title element — if they're not there, you got a fake page.

---

## Wrapping Up

Scraping Amazon with proxies isn't magic, but it's also not as complicated as Amazon wants you to think. The core formula is: good residential proxies + realistic headers + randomized timing + smart retry logic.

The proxy choice is the biggest lever. A large, high-quality residential pool dramatically reduces the block rate and the amount of defensive code you need to write. DataImpulse's 90M+ IP network, pay-per-GB pricing, and no-expiration model make it a practical choice for projects of any size — from a weekend experiment to a production price-tracking system.

Start with the Intro plan for $5 to test your setup, then scale up once you've confirmed your scraper is working. The traffic never expires, so there's no pressure to burn through it by a certain date.

👉 [Start scraping Amazon with DataImpulse residential proxies](https://dataimpulse.com/?aff=86938)
