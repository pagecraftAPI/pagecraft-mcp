---
name: uk-supplier-check
description: Check a UK company before trading with it (supplier, customer or credit applicant) and keep watching it. Use when someone gives a UK company name or Companies House number and asks "is this company OK", "check this supplier", "who owns this company", "is this name sanctioned", or wants a weekly re-check of a list of UK companies. Calls Pagecraft's UK KYB tools on Apify through the Apify MCP server.
---

# UK supplier check

Pay-per-use tools on Apify, called through the Apify MCP server. The user needs an Apify account and API token.

## Connect (once)

MCP server URL (streamable HTTP, header `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=pagecraft/uk-company-due-diligence,pagecraft/uk-company-ownership-check,pagecraft/companies-house-monitor,pagecraft/uk-new-companies-finder,pagecraft/uk-sanctions-check
```

## Steps

1. **Get the company number.** If the user gives only a name, ask for the Companies House number (8 characters, e.g. `00445790` or `SC123456`). Keep leading zeros.
2. **First check:** call `pagecraft/uk-company-due-diligence` with
   `{ "companies": ["00445790, tescoplc.com"] }` (number, then optionally a comma and the website).
   Report: company status, risk level (low, medium, high), each risk flag in plain words, active directors, owners, significant filings in the last 12 months, and the website and email (SPF, DMARC) result when a website was given.
3. **Owners in more detail (only if asked or if owners look unusual):** call `pagecraft/uk-company-ownership-check` with `{ "companies": ["00445790"] }`. Add `"includeFormer": true` for history.
4. **Sanctions (when the user asks, or for a new customer or credit decision):** call `pagecraft/uk-sanctions-check` with `{ "names": ["<company name>", "<director or owner names>"] }`. Default `minScore` 85. A match is a POSSIBLE match: show `bestScore`, `bestMatchName` and `bestMatchId` and say a person must compare dates of birth and other identifiers on the UK Sanctions List entry. UK list only (not OFAC, EU, UN or PEP).
5. **Keep watching (when the user wants re-checks):** either run step 2 again on a schedule with `"watchName": "my-suppliers"` (each report is marked `new`, `changed` or `unchanged` since the last run), or for every filing, officer and owner event call `pagecraft/companies-house-monitor` with `{ "companyNumbers": ["00445790"], "lookbackDays": 7, "onlyChanged": true }`.

## Cost (Apify free-plan prices, December 2026; lower on paid Apify plans)

- Due diligence report: $0.025 per company.
- Ownership check: $0.01 per company.
- Sanctions check: $0.03 per run plus $0.01 per name.
- Change alerts: $0.004 per company checked.
Companies not found and bad input are not charged by the due diligence tool. Tell the user the cost before running a list of more than 100.

## Rules

- Flags are prompts for review, not a verdict. Never say a company is "safe", "approved", "compliant" or "cleared".
- This is not legal, credit or compliance advice; say so once when giving a risk level.
- Data comes from the official Companies House register (Open Government Licence v3.0) and the UK Sanctions List published by the FCDO.
