# E-commerce Agencies Stack Index

**207 verified e-commerce & web agencies · 29 countries · 174 public business emails · 28 columns**

A curated B2B dataset of real e-commerce and web agencies with detected technology stacks (WordPress, WooCommerce, Webflow, Next.js, Shopify, GA4, Cloudflare and more), firmographics and public business contacts. Every row passed the same quality gate: homepage returned HTTP 200 at crawl time, at least one technology detected, homepage classified as an agency (not a webshop, SaaS or ad network), and a public business email extracted from the agency's own site when available.

Product page: <https://ecomstack-data.github.io/ecommerce-agencies-stack-index/>

## Preview — first 5 rows of the free sample

The free sample contains 25 rows and **no email addresses**. Full dataset has 207 rows with 174 emails.

| id | name | domain | country | primary_platform | tech_stack | tech_count | score |
| :--- | :--- | :--- | :--- | :--- | :--- | ---: | ---: |
| S-01 | Emerge Digital | emergedigital.co | India | WooCommerce | Cloudflare; GA4; Google Tag Manager; Mailchimp; Meta Pixel; Trustpilot; WooCommerce; WordPress | 8 | 96 |
| S-02 | Alkeme Design | alkeme.design | Romania | Wix | Cloudflare; GA4; Google Tag Manager; Microsoft Clarity; Trustpilot; Wix | 6 | 92 |
| S-03 | BETC | betc.com | France | WordPress | Cloudflare; GA4; Hotjar; Matomo; Next.js; WordPress | 6 | 92 |
| S-04 | Kookies | kookies.io | India | WooCommerce | Cloudflare; GA4; Google Tag Manager; Microsoft Clarity; Webflow; WooCommerce | 6 | 92 |
| S-05 | Sweet Lava | sweetlava.eu | Poland | WooCommerce | Astro; GA4; PrestaShop; Sanity; Shopware; WooCommerce | 6 | 92 |

[Download the free sample CSV (25 rows)](https://ecomstack-data.github.io/ecommerce-agencies-stack-index/sample.csv)

## Get the full dataset — $29

Instant ZIP download: `full.csv`, `full.json`, `leads.csv`, `manifest.json`, `README.md` and commercial single-user license. Includes 12 months of free updates.

[![Buy the full dataset — $29](https://img.shields.io/badge/Buy%20the%20full%20dataset-%2429-ff90e8?style=for-the-badge)](https://ecomstack.gumroad.com/l/zdobzj)

Or open the checkout link directly: <https://ecomstack.gumroad.com/l/zdobzj>

## Columns (28)

| # | Column | Description |
| ---: | :--- | :--- |
| 1 | `id` | Stable row ID (`AG-0001`…), sorted by score. |
| 2 | `name` | Company name. |
| 3 | `domain` | Normalized root domain (no `www.`). |
| 4 | `website` | Website URL. |
| 5 | `country` | Country from the source record, when known (29 named countries; ~20% unknown). |
| 6 | `industry` | Industry label from the source record. |
| 7 | `founded` | Founding date (YYYY-MM-DD) when available. |
| 8 | `employees` | Employee count from the source record when available. |
| 9 | `primary_platform` | Main e-commerce/CMS platform detected (WordPress, WooCommerce, Webflow, Shopify, …). |
| 10 | `tech_stack` | All detected technologies, `;`-separated. |
| 11 | `tech_count` | Number of detected technologies. |
| 12 | `tech_categories` | Technologies grouped by category (`analytics: GA4, GTM; …`). |
| 13 | `email` | First public business email found on the site (if any). |
| 14 | `emails` | All public business emails found (max 3). |
| 15 | `linkedin` | Public company LinkedIn profile URL. |
| 16 | `instagram` | Public company Instagram profile URL. |
| 17 | `twitter` | Public company X/Twitter profile URL. |
| 18 | `facebook` | Public company Facebook profile URL. |
| 19 | `youtube` | Public company YouTube channel URL. |
| 20 | `github` | Public company GitHub profile URL. |
| 21 | `page_title` | Homepage title at crawl time. |
| 22 | `meta_description` | Homepage meta description at crawl time. |
| 23 | `http_status` | HTTP status of the homepage at crawl time (200 = live). |
| 24 | `score` | Quality score 0–100 (completeness + detection confidence). |
| 25 | `quality_flags` | Missing-field flags (`no_email`, `missing_country`, …). |
| 26 | `source` | Origin of the record (`wikidata`, `wikipedia` or seed file). |
| 27 | `source_url` | Source record URL (Wikidata item or Wikipedia article). |
| 28 | `fetched_at` | UTC timestamp of the crawl. |

## Files in the full ZIP

| File | Rows | What you get |
| :--- | ---: | :--- |
| `data/full.csv` | 207 | Complete dataset, flat CSV (28 columns). |
| `data/full.json` | 207 | Same data as nested JSON with per-technology detection evidence. |
| `data/leads.csv` | 174 | Only agencies with a public business email — ready for outreach. |
| `data/manifest.json` | — | Row counts, columns, sources, SHA-256 checksums. |
| `README.md` + `LICENSE.txt` | — | Documentation and commercial single-user license. |

## License and data sources

Commercial single-user license: internal use, client work, research and derivative analyses are permitted; redistribution or resale of the raw dataset is prohibited. Built from open Wikidata records (CC0), English Wikipedia category listings (CC BY-SA 4.0) and a polite crawl of public homepages (`robots.txt` respected). Public business data only — no personal or consumer data. Removal requests: <ecomstackindex@gmail.com>.
