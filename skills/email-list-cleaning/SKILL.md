---
name: email-list-cleaning
description: Clean an email list before sending, or find contact emails for a list of company websites. Use when someone asks "are these emails valid", "clean my list", "check for typos or disposable addresses", or "find contact emails for these websites". Calls Pagecraft's email tools on Apify through the Apify MCP server. No emails are sent.
---

# Email list cleaning

Pay-per-use tools on Apify, called through the Apify MCP server. The user needs an Apify account and API token.

## Connect (once)

MCP server URL (streamable HTTP, header `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=pagecraft/email-validator,pagecraft/lead-contact-enricher
```

## Steps

1. **Validate addresses:** call `pagecraft/email-validator` with `{ "emails": ["jane.doe@gmail.com", "sam@gmial.com", "test@mailinator.com"] }`.
   Each address comes back with `status` (valid, risky, invalid or unknown), a `reason`, and flags for disposable and role addresses, plus a typo suggestion (gmial.com to gmail.com). It checks syntax, domain and MX records over DNS only; no email is sent, so it cannot prove a mailbox exists.
2. **Report:** give counts per status, list the invalid ones with the reason, and offer the suggested fix for typos. Suggest removing invalid and disposable addresses; leave the decision on risky ones to the user.
3. **Find emails for websites (when the user has domains, not addresses):** call `pagecraft/lead-contact-enricher` with `{ "domains": ["apify.com"], "emailTypes": "all" }` (use `"role"` for addresses such as info@ or sales@ only). Then validate what it finds with step 1 if the user wants.

## Cost (Apify free-plan prices, December 2026; lower on paid Apify plans)

- Email check: $0.0006 per address.
- Contact enrichment: $0.008 per website, $0.002 per website that fails.
Tell the user the cost before running more than 10,000 addresses or 500 websites.

## Rules

- Only process lists the user is allowed to use. Do not suggest emailing people who have not agreed to it where the law requires consent.
- "valid" means the domain accepts mail and the address looks right, not that a person reads it.
