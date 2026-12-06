---
name: website-audit
description: Audit one website or a list of websites: AI search readiness (llms.txt, AI crawler access), email domain security (SPF, DMARC, DKIM), full-page screenshots or PDFs, and a company profile from the site. Use when someone asks "is my site ready for ChatGPT or AI search", "can our domain be spoofed", "screenshot these pages", or "what does this company do, from its website". Calls Pagecraft's website tools on Apify through the Apify MCP server.
---

# Website audit

Pay-per-use tools on Apify, called through the Apify MCP server. The user needs an Apify account and API token.

## Connect (once)

MCP server URL (streamable HTTP, header `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=pagecraft/ai-agent-readiness-audit,pagecraft/email-dns-security-audit,pagecraft/website-screenshot-pdf,pagecraft/website-intelligence
```

## Pick the tool for the question

| Question | Tool | Input |
|---|---|---|
| Is the site ready for AI search and agents? | `pagecraft/ai-agent-readiness-audit` | `{ "domains": ["stripe.com"] }` |
| Can someone spoof our email domain? | `pagecraft/email-dns-security-audit` | `{ "domains": ["stripe.com"] }` |
| Screenshot or PDF of pages | `pagecraft/website-screenshot-pdf` | `{ "urls": [{ "url": "https://apify.com" }], "format": "jpeg", "captureMode": "fullPage" }` (format can be jpeg, png, webp or pdf) |
| What does this company do, how to contact it, what tech it uses | `pagecraft/website-intelligence` | `{ "domains": ["apify.com"] }` |

## Report back

- AI readiness: `score` (0 to 100), `grade` (A to E) and the first 3 `recommendations` in order.
- Email security: `score`, `grade`, `spoofingRisk` and the first fix.
- Screenshots: the link to each capture. Links point to the Apify run's storage, which Apify deletes after its retention period, so tell the user to download anything they need to keep.

## Cost (Apify free-plan prices, December 2026; lower on paid Apify plans)

- AI readiness audit: $0.02 per site ($0.0015 if the site fails).
- Email security audit: $0.005 per domain.
- Screenshot: $0.005 per capture up to 3 screens tall, $0.012 for taller full pages ($0.003 if it fails).
- Website profile: $0.008 per site ($0.0015 if it fails).

## Rules

- Only audit sites the user owns or has a business reason to check; these tools read public pages and DNS only.
- Grades are a checklist score, not a guarantee of ranking in any AI product.
