# Hi — Lumorb Tools Hub

I build **pay-per-event Apify Actors** for lead generation, hiring intelligence and security audits.

**Every tool: per-event billing · $0 start fee · Free plan tier · failed results are not charged.**

Live hub → **[https://xiaokaizhou.github.io/lumorb-tools-hub/](https://xiaokaizhou.github.io/lumorb-tools-hub/)**  ·  source & raw price data → **[github.com/xiaokaizhou/lumorb-tools-hub](https://github.com/xiaokaizhou/lumorb-tools-hub)**

## The 15 Actors

| Actor | from /1K events | Store median /1K* |
|---|---|---|
| [AI Crawler, llms.txt & x402 Readiness Audit](https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor) | $3.60 | $50.00 |
| [Greenhouse, Lever & Ashby ATS Jobs Scraper](https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby) | $0.65 | $1.43 |
| [Bulk Email Verifier & Validator (MX, SPF, DMARC)](https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc) | $0.35 | $0.70 |
| [Bulk Domain DNS, SPF, DMARC & Security Auditor](https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor) | $0.32 | $1.30 |
| [EU VIES VAT, IBAN & Invoice Compliance Check](https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator) | $2.16 | $4.00 |
| [EVM Token Honeypot, Tax & DEX Liquidity Scanner](https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner) | $0.36 | $5.50 |
| [GitHub Repo Contributors & Dev Leads Extractor](https://apify.com/mr.xiao/github-repo-contributors-leads-extractor) | $0.54 | $0.68 |
| [Hacker News Posts, Who Is Hiring Jobs & Comments](https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper) | $0.18 | $1.34 |
| [ISO 20022 XML Payment & Statement Validator](https://apify.com/mr.xiao/iso-20022-xml-payment-validator) | $2.88 | n/a |
| [SBOM & Dependency Security Auditor (OSV+KEV)](https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor) | $2.88 | $6.00 |
| [Remote Jobs Aggregator (Remotive, Arbeitnow & Jobicy)](https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow) | $0.40 | $2.00 |
| [SEC EDGAR Form 4 Insider & 8-K Filings Tracker](https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker) | $0.50 | $2.00 |
| [SEC EDGAR XBRL Company Financials & Ratios](https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios) | $3.60 | $2.00 |
| [Shopify Store Products, Prices & Variants Scraper](https://apify.com/mr.xiao/shopify-store-products-prices-scraper) | $0.32 | $1.80 |
| [Website Email, Phone, Social & Tech Stack Finder](https://apify.com/mr.xiao/website-email-phone-social-tech-extractor) | $0.58 | $3.50 |

\* median of the comparable Apify Store listings that publish a price, measured 2026-12-13 via the public Store API; our own listings excluded. Full pool in [`data/competitor-relevant.json`](https://github.com/xiaokaizhou/lumorb-tools-hub/blob/main/data/competitor-relevant.json).

## Categories

* **Lead generation** — website email/phone/social extraction, Shopify catalog & price scraper, bulk email verifier (MX/SPF/DMARC), GitHub contributor & dev-lead extractor
* **Hiring intelligence** — ATS jobs scraper (Greenhouse/Lever/Ashby), remote jobs aggregator (Remotive/Arbeitnow), Hacker News posts & comments
* **Security & compliance audits** — domain DNS/SPF/DMARC/SSL auditor, EVM token honeypot & DEX liquidity scanner, SBOM & dependency security auditor (OSV+KEV), EU VIES VAT/IBAN/invoice validator, ISO 20022 XML payment & statement validator, SEC EDGAR XBRL financials & Form 4/8-K insider tracker
* **Web infrastructure for AI** — AI crawler, `llms.txt` & x402 readiness auditor

## Pricing model

`Pay per event` — the platform bills per successfully returned event, not per run. A $0 start fee means a failed extraction costs nothing.
