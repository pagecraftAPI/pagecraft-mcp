# Pagecraft Tools for AI agents (MCP)

Reliable, fairly priced web data tools that AI agents can call through the [Apify MCP server](https://mcp.apify.com/).
Every tool charges only per result, and agents can pay per request. Runs on Apify; you need an Apify account and API token.

## Job guides for AI agents (skills)

Ready-made instructions an agent can load (Claude Skills format, plain Markdown) that say which tools to call, with real inputs, prices and guardrails:

- [UK supplier check](skills/uk-supplier-check/SKILL.md): due diligence, owners, UK sanctions screening and weekly re-checks for UK companies.
- [Email list cleaning](skills/email-list-cleaning/SKILL.md): validate addresses, flag typos and disposable domains, enrich contacts from websites.
- [Website audit](skills/website-audit/SKILL.md): AI search readiness, email security (SPF, DMARC, DKIM), screenshots and a company profile for any site.

## Connect all tools

Add this as a remote (streamable HTTP) MCP server in Claude, Cursor, VS Code or any MCP client:

```
https://mcp.apify.com?tools=pagecraft/app-reviews-scraper,pagecraft/app-store-reviews-scraper,pagecraft/article-extractor,pagecraft/bluesky-scraper,pagecraft/broken-link-checker,pagecraft/website-intelligence,pagecraft/email-dns-security-audit,pagecraft/google-ads-transparency-scraper,pagecraft/google-news-scraper,pagecraft/google-play-reviews-scraper,pagecraft/ats-jobs-scraper,pagecraft/hacker-news-scraper,pagecraft/keyword-suggestions-scraper,pagecraft/ai-agent-readiness-audit,pagecraft/llms-txt-generator,pagecraft/brand-kit-extractor,pagecraft/ocr-image-to-text,pagecraft/pagespeed-checker,pagecraft/pdf-text-extractor,pagecraft/remote-jobs-scraper,pagecraft/rss-feed-reader,pagecraft/seo-site-audit,pagecraft/shopify-products-scraper,pagecraft/sitemap-url-extractor,pagecraft/tech-stack-detector,pagecraft/telegram-channel-scraper,pagecraft/uk-tenders-finder,pagecraft/wayback-machine-snapshots,pagecraft/website-contact-extractor,pagecraft/website-screenshot-pdf,pagecraft/domain-whois-lookup,pagecraft/workday-jobs-scraper,pagecraft/companies-house-scraper,pagecraft/eu-tenders-finder,pagecraft/dns-lookup,pagecraft/email-validator,pagecraft/companies-house-monitor
```

Or load a single tool with `https://mcp.apify.com?tools=pagecraft/<tool>` (links below).

## The 37 tools

| Tool | What it does | MCP URL |
|---|---|---|
| [App Reviews Scraper (iOS & Android, App Store + Google Play)](https://apify.com/pagecraft/app-reviews-scraper) | Type an app's name and get its App Store and Google Play reviews and ratings side by side. Star and date filters, any country, developer replies. | `https://mcp.apify.com?tools=pagecraft/app-reviews-scraper` |
| [App Store Reviews Scraper (iOS Reviews & Ratings)](https://apify.com/pagecraft/app-store-reviews-scraper) | Scrape Apple App Store reviews and ratings for any app in any country: rating, title, text, version, date and votes. App IDs, URLs or search, no login. | `https://mcp.apify.com?tools=pagecraft/app-store-reviews-scraper` |
| [Article Extractor (Clean Text, Markdown, Author & Date)](https://apify.com/pagecraft/article-extractor) | Turn any article or blog URL into clean text or Markdown with title, author, publish date, site name and main image. Ads, menus and footers removed. Bulk lists, ready for AI, RAG and research. | `https://mcp.apify.com?tools=pagecraft/article-extractor` |
| [Bluesky Posts & Profiles Scraper (Search, Feeds, Followers)](https://apify.com/pagecraft/bluesky-scraper) | Search Bluesky posts by keyword or hashtag, or read any profile and its posts: text, likes, reposts, replies, links, images and followers. No login, no API key. | `https://mcp.apify.com?tools=pagecraft/bluesky-scraper` |
| [Broken Link Checker (404s, Redirects, Missing Images)](https://apify.com/pagecraft/broken-link-checker) | Crawl any website and check every link and image: broken links (404, 500, dead domains), redirect chains and missing images, with the pages they sit on. | `https://mcp.apify.com?tools=pagecraft/broken-link-checker` |
| [Company Data Enrichment from Domain (Contacts, Tech Stack)](https://apify.com/pagecraft/website-intelligence) | Turn a list of domains into company profiles: name, description, logo, socials, role emails, phones, tech stack, email provider, DNS and SSL. Bulk, fast. | `https://mcp.apify.com?tools=pagecraft/website-intelligence` |
| [DMARC, SPF & DKIM Checker (Bulk Email Security Audit)](https://apify.com/pagecraft/email-dns-security-audit) | Check any domain's email security in bulk: SPF, DMARC policy, DKIM, MTA-STS, TLS-RPT, BIMI and CAA. Spoofing risk, a score out of 100 and fixes. | `https://mcp.apify.com?tools=pagecraft/email-dns-security-audit` |
| [Bulk DNS Lookup (A, MX, NS, TXT, CNAME, SOA, CAA Records)](https://apify.com/pagecraft/dns-lookup) | DNS records for many domains at once: A, AAAA, CNAME, MX, NS, TXT and SPF, SOA and CAA, plus email provider and DNS host. | `https://mcp.apify.com?tools=pagecraft/dns-lookup` |
| [Google Ads Transparency Scraper (Competitor Ads by Domain)](https://apify.com/pagecraft/google-ads-transparency-scraper) | Get any company's Google ads from the Ads Transparency Center: search, image and video ads with the ad image, format and first and last shown dates. Search by website, advertiser name or ID, in any country. No login. | `https://mcp.apify.com?tools=pagecraft/google-ads-transparency-scraper` |
| [Google News Scraper (Search, Top Stories, Any Country)](https://apify.com/pagecraft/google-news-scraper) | Scrape Google News headlines and top stories for any keyword, country and language: publisher, date and link. Time filters, deduplication, no login. | `https://mcp.apify.com?tools=pagecraft/google-news-scraper` |
| [Google Play Reviews Scraper (Android App Reviews & Ratings)](https://apify.com/pagecraft/google-play-reviews-scraper) | Scrape Google Play reviews for any Android app, country and language: rating, text, date, version, thumbs up and developer replies, plus app details. | `https://mcp.apify.com?tools=pagecraft/google-play-reviews-scraper` |
| [Greenhouse, Lever & Ashby Jobs Scraper (ATS Jobs API)](https://apify.com/pagecraft/ats-jobs-scraper) | Get every open job from any company on Greenhouse, Lever or Ashby: title, team, location, remote, salary and full description. Board name, URL or domain. | `https://mcp.apify.com?tools=pagecraft/ats-jobs-scraper` |
| [Hacker News Scraper (Stories, Comments, Ask HN, Show HN)](https://apify.com/pagecraft/hacker-news-scraper) | Search Hacker News stories and comments by keyword, author, points and date, past the usual 1,000-result limit. Front page, Ask HN, Show HN. Clean JSON. | `https://mcp.apify.com?tools=pagecraft/hacker-news-scraper` |
| [Keyword Suggestions: Google, YouTube, Bing, Amazon Autocomplete](https://apify.com/pagecraft/keyword-suggestions-scraper) | Long-tail keyword ideas from Google, YouTube, Bing and Amazon autocomplete for SEO, content and Amazon listings. A to z expansion, question words, any country and language. | `https://mcp.apify.com?tools=pagecraft/keyword-suggestions-scraper` |
| [llms.txt & AI Readiness Audit (AI Crawlers, Schema)](https://apify.com/pagecraft/ai-agent-readiness-audit) | Score any website 0 to 100 for AI search (GEO): llms.txt, GPTBot, ClaudeBot and Perplexity crawler access, structured data and MCP discovery, with fixes. | `https://mcp.apify.com?tools=pagecraft/ai-agent-readiness-audit` |
| [llms.txt Generator (Create llms.txt for Any Website)](https://apify.com/pagecraft/llms-txt-generator) | Generate a ready-to-upload llms.txt and llms-full.txt for any website from its sitemap and key pages, so ChatGPT, Claude and Perplexity can cite it. | `https://mcp.apify.com?tools=pagecraft/llms-txt-generator` |
| [Logo & Brand Colours Extractor (Favicon, Fonts, Brand Kit)](https://apify.com/pagecraft/brand-kit-extractor) | Get any company's logo, favicon, app icon, brand colours (hex codes), fonts and social image from its domain. Bulk domain lists, fast, no browser. | `https://mcp.apify.com?tools=pagecraft/brand-kit-extractor` |
| [OCR Image to Text (Bulk, 8 Languages, Lines and Word Positions)](https://apify.com/pagecraft/ocr-image-to-text) | Read text from any list of image URLs with Tesseract OCR: receipts, screenshots, scans, signs and slides. Returns text, lines, confidence and optional word positions. English, German, French, Spanish and more. | `https://mcp.apify.com?tools=pagecraft/ocr-image-to-text` |
| [PageSpeed & Core Web Vitals Checker (Bulk Lighthouse Scores)](https://apify.com/pagecraft/pagespeed-checker) | Bulk Google PageSpeed Insights: performance, accessibility, best practices and SEO scores, Core Web Vitals (LCP, INP, CLS) from real users, and the biggest fixes. Mobile and desktop. | `https://mcp.apify.com?tools=pagecraft/pagespeed-checker` |
| [PDF Text Extractor (Bulk PDF to Text, Pages & Metadata)](https://apify.com/pagecraft/pdf-text-extractor) | Extract text from any list of PDF URLs: full text, text per page, page count, title, author and dates. Fast, no OCR needed for digital PDFs, scans flagged. Ready for AI, RAG and search. Pay per PDF. | `https://mcp.apify.com?tools=pagecraft/pdf-text-extractor` |
| [Remote Jobs Aggregator (Remote OK, We Work Remotely, Jobicy)](https://apify.com/pagecraft/remote-jobs-scraper) | Remote jobs from Remote OK, We Work Remotely, Jobicy and Arbeitnow in one list, duplicates merged. Filter by keyword, location and date. Salary, tags, apply links. No login. | `https://mcp.apify.com?tools=pagecraft/remote-jobs-scraper` |
| [RSS Feed Reader (RSS, Atom & JSON Feed, Auto-Discovery)](https://apify.com/pagecraft/rss-feed-reader) | Read any RSS, Atom or JSON feed, or give a website and its feed is found for you. Titles, links, dates, authors, images, full text and podcast files. | `https://mcp.apify.com?tools=pagecraft/rss-feed-reader` |
| [SEO Audit Tool (Crawl, Score and Fix Every Page)](https://apify.com/pagecraft/seo-site-audit) | Technical SEO site audit: titles, meta descriptions, H1s, canonicals, noindex, broken pages, redirects, alt text, speed and schema. Page scores and fixes. | `https://mcp.apify.com?tools=pagecraft/seo-site-audit` |
| [Shopify Store Products Scraper (Prices, Variants, Stock)](https://apify.com/pagecraft/shopify-products-scraper) | Get every product from any Shopify store: prices, discounts, variants, SKUs, stock and images. Monitor new, changed and removed products. | `https://mcp.apify.com?tools=pagecraft/shopify-products-scraper` |
| [Sitemap URL Extractor (Every URL from Any Website)](https://apify.com/pagecraft/sitemap-url-extractor) | Extract every URL from any website's XML sitemaps and sitemap indexes, with last-modified dates and priorities. Bulk websites, URL filters, fast. | `https://mcp.apify.com?tools=pagecraft/sitemap-url-extractor` |
| [Tech Stack Detector (Website Technology Lookup)](https://apify.com/pagecraft/tech-stack-detector) | Bulk website technology lookup: CMS, framework, hosting, CDN, analytics, ads, payments and email provider. 3,600+ technologies. A Wappalyzer alternative. | `https://mcp.apify.com?tools=pagecraft/tech-stack-detector` |
| [Telegram Channel Scraper (Posts, Views, Media, Search)](https://apify.com/pagecraft/telegram-channel-scraper) | Scrape any public Telegram channel: post text, date, views, reactions, links and media, plus subscribers. Search inside channels. No login or API key. | `https://mcp.apify.com?tools=pagecraft/telegram-channel-scraper` |
| [UK Government Tenders Scraper (Find a Tender & Contracts)](https://apify.com/pagecraft/uk-tenders-finder) | Search UK public sector tenders and contract awards from Find a Tender and Contracts Finder by keyword, CPV code, value, buyer and deadline. Deduplicated. | `https://mcp.apify.com?tools=pagecraft/uk-tenders-finder` |
| [UK Companies House Scraper: Company Data, Directors & Owners](https://apify.com/pagecraft/companies-house-scraper) | UK company profiles from the official Companies House API: status, address, SIC codes, accounts dates, directors and persons with significant control. Look up by number or name, or search. | `https://mcp.apify.com?tools=pagecraft/companies-house-scraper` |
| [EU Tenders Scraper (TED): European Public Procurement Notices](https://apify.com/pagecraft/eu-tenders-finder) | EU public tenders and contract awards from TED by keyword, country, CPV code, value and deadline. Official open data. | `https://mcp.apify.com?tools=pagecraft/eu-tenders-finder` |
| [Wayback Machine Scraper (Snapshots & Archived URLs)](https://apify.com/pagecraft/wayback-machine-snapshots) | Get Wayback Machine snapshots of any page over time, or every archived URL on a website: capture dates, status codes and direct archive links. Bulk, fast. | `https://mcp.apify.com?tools=pagecraft/wayback-machine-snapshots` |
| [Website Contact Extractor (Emails, Phones, Social Links)](https://apify.com/pagecraft/website-contact-extractor) | Get emails, phone numbers and social media links from any list of websites. Reads the home page plus contact, about and team pages. Bulk lists, fast, pay per website. | `https://mcp.apify.com?tools=pagecraft/website-contact-extractor` |
| [Website Screenshot & PDF (Full Page, Any Device)](https://apify.com/pagecraft/website-screenshot-pdf) | Bulk full-page website screenshots and PDFs with cookie banners removed. Desktop, tablet and phone in one run. PNG, JPEG, WebP or PDF. Pay per capture. | `https://mcp.apify.com?tools=pagecraft/website-screenshot-pdf` |
| [WHOIS Lookup (Bulk Domain Age, Expiry & Registrar)](https://apify.com/pagecraft/domain-whois-lookup) | Bulk WHOIS and RDAP lookup for any domain: registrar, creation and expiry dates, domain age, status, nameservers, DNSSEC and availability. All TLDs. | `https://mcp.apify.com?tools=pagecraft/domain-whois-lookup` |
| [Workday Jobs Scraper (Any myworkdayjobs.com Career Site)](https://apify.com/pagecraft/workday-jobs-scraper) | Get every open job from any Workday career site, even sites over Workday's 2,000-job limit: title, location, remote type, date and full description. | `https://mcp.apify.com?tools=pagecraft/workday-jobs-scraper` |
| [Email Validator (Bulk: MX, Disposable, Role & Typo Check)](https://apify.com/pagecraft/email-validator) | Clean email lists in bulk: syntax, domain and MX record checks, disposable and role address detection, free provider flag, mail provider (Google, Microsoft...) and typo fixes like gmial.com. Valid, risky or invalid with a reason. | `https://mcp.apify.com?tools=pagecraft/email-validator` |
| [Companies House Change Alerts: Filings, Directors & Owners](https://apify.com/pagecraft/companies-house-monitor) | Watch UK companies on the official Companies House register: new filings, director and owner changes, status, name and address changes, and warning signs such as overdue accounts. One structured row per company, ready for alerts and AI agents. | `https://mcp.apify.com?tools=pagecraft/companies-house-monitor` |

## Guides

- [How to convert PDFs to Markdown for LLMs and RAG](guides/pdf-to-markdown.md)
- [How to convert web pages and HTML to Markdown](guides/html-to-markdown.md)

## Pricing

Pay per event, set on each tool's Apify Store page. Failed inputs are labelled and priced separately.

## Support

Open an issue on the tool's Issues tab on Apify.
