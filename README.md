# Can AI Search Actually Read Local Websites? (Open Dataset)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24695958.svg)](https://doi.org/10.5281/zenodo.24695958) · [Figshare Mirror (`10.6084/m9.figshare.35165545`)](https://doi.org/10.6084/m9.figshare.35165545) · [Harvard Dataverse (`10.7910/DVN/KIQINJ`)](https://doi.org/10.7910/DVN/KIQINJ)

Anonymized AI crawlability, `/llms.txt` adoption, `LocalBusiness` JSON-LD completeness, raw HTML signal efficiency, and headless Chromium runtime benchmark dataset published by **[Mirin Research](https://mirin.com/research)** under **CC BY 4.0**.

- **Interactive Report:** [Can AI Search Actually Read Local Websites? (1,063 sites)](https://mirin.com/research/local-business-ai-search-readability-2027)
- **Free Live Checker:** [AI Search Readability Checker](https://mirin.com/tools/ai-readability-checker)
- **Companion Open Datasets:** [9 Website Platforms, Tested Live (406 sites)](https://github.com/mirinlabs/website-builder-benchmarks-2027) · [Speed by Industry & Therapy Websites (692 sites)](https://github.com/mirinlabs/website-speed-benchmarks-2027)
- **Downloadable Open Data:** CSV and JSON files in [`data/`](data/) (no login, no API key, CC BY 4.0)

![2027 Local Business AI Search Readiness Summary](https://mirin.com/research/charts/ai-readability-summary-2027.png)

## Headline Findings

Mirin Research sampled **1,320** independent U.S. local businesses from public OpenStreetMap business nodes across six metro areas (Seattle, Austin, Boston, Portland, Nashville, Phoenix), audited **1,063 live responses** (**949** clean HTML pages plus **114** hard WAF/bot-challenge walls), and ran **135** clean headless Chromium runtime comparisons across major website builders.

| Metric | Result (n = 949 clean HTML; 1,063 reachable) |
| --- | ---: |
| **Hard WAF / 403 bot walls before HTML** | **10.7%** (114 of 1,063) |
| **Median AI Readiness Score** | **66.0 / 100** (IQR 55.9 to 78.4) |
| **AI-Ready (score 75+)** | **30.6%** (290 of 949) |
| **Partial (score 50 to 74)** | **54.3%** (515 of 949) |
| **Poor (score under 50)** | **15.2%** (144 of 949) |
| **Verified `200 OK` text/markdown `/llms.txt`** | **27.5%** (261 of 949) |
| **Any JSON-LD present** | **67.7%** (642 of 949) |
| **Typed `LocalBusiness` (or vertical subtype) JSON-LD** | **35.4%** (336 of 949; 64.6% missing) |
| **Structured `openingHours` in JSON-LD** | **24.7%** (234 of 949) |
| **Structured `geo` coordinates in JSON-LD** | **16.0%** (152 of 949) |
| **Structured `priceRange` in JSON-LD** | **14.8%** (140 of 949) |
| **Blocks live search AI bots (`OAI-SearchBot` / `PerplexityBot`) in `robots.txt`** | **1.1%** (10 of 949) |
| **Median HTML-to-text signal ratio** | **2.31%** (142.4 KB raw HTML, 531 visible words) |
| **Runtime third-party ad beacons (Chromium, n = 135)** | **39.3%** (vs. 18.2% static HTML scan) |

Key takeaways:

- **Bot walls beat `robots.txt` 10 to 1:** Only **1.1%** of local sites block live AI search bots (`OAI-SearchBot` or `PerplexityBot`) via `robots.txt`, yet **10.7%** (114 of 1,063) block non-browser HTTP fetchers outright with a Cloudflare, Sucuri, Akamai, or host-level `403` challenge wall.
- **The `/llms.txt` split is driven by platform defaults:** Shopify (**98.8%**), Wix (**98.1%**), and GoDaddy (**66.7%**) auto-generate verified `/llms.txt` endpoints, while WordPress sits at **19.6%** (via SEO plugins), Squarespace trails at **3.3%**, and Square Online / Weebly sits at **0.0%**.
- **Extreme markup bloat and blank no-JS shells:** Wix averages **764.0 KB** of raw HTML, a **0.21%** signal ratio (99.79% markup/script payload), and **97** JavaScript requests per Chromium load. Squarespace averages **216.0 KB** HTML (**0.71%** signal ratio, **39** JS requests). On Square Online / Weebly (`n = 25`), **64.0%** return fewer than 30 visible words (median `0` words) without JavaScript.
- **64.6% miss typed `LocalBusiness` JSON-LD:** Even though Shopify leads on `/llms.txt`, **90.1%** of local brick-and-mortar Shopify stores omit typed `LocalBusiness` JSON-LD (only 9.9% include it).
- **Runtime ad beacons double static scans:** Static HTML detection spots ad pixels on **18.2%** of sites (including **19.3%** of Healthcare & Therapy sites), while headless Chromium execution (`n = 135`) reveals live third-party ad beacons on **39.3%** across a median of **7** external hosts.

![Platform /llms.txt Adoption Divide](https://mirin.com/research/charts/ai-llms-divide-2027.png)

## Platform Breakdown (Clean HTML Cohorts, n >= 10)

| Platform | Sites | Median Score | AI-Ready (75+) | Verified `/llms.txt` | `LocalBusiness` JSON-LD | Median HTML KB | Signal Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| WordPress | 322 | 69.0 | 38.2% | 19.6% | 32.3% | 152.8 KB | 2.96% |
| Custom / Other | 278 | 60.8 | 27.7% | 11.9% | 25.9% | 56.6 KB | 6.29% |
| Squarespace | 121 | 69.9 | 31.4% | 3.3% | 72.7% | 216.0 KB | 0.71% |
| Shopify | 81 | 63.0 | 11.1% | 98.8% | 9.9% | 316.9 KB | 1.40% |
| Wix | 52 | 71.5 | 40.4% | 98.1% | 69.2% | 764.0 KB | 0.21% |
| Square / Weebly | 25 | 34.0 | 0.0% | 0.0% | 0.0% | 55.5 KB | 0.00% |
| Other Builders | 19 | 69.0 | 36.8% | 57.9% | 31.6% | 149.0 KB | 2.63% |
| Next.js / React | 19 | 61.0 | 15.8% | 10.5% | 26.3% | 191.3 KB | 1.75% |
| GoDaddy | 18 | 68.6 | 33.3% | 66.7% | 66.7% | 114.2 KB | 1.76% |
| Webflow | 14 | 72.5 | 42.9% | 35.7% | 35.7% | 124.5 KB | 4.77% |

![Runtime JS Tax and Ad Beacons](https://mirin.com/research/charts/ai-runtime-js-tax-2027.png)

## Industry Verticals (n = 949 Clean HTML)

| Industry Vertical | Sites | Median Score | AI-Ready (75+) | Verified `/llms.txt` | `LocalBusiness` JSON-LD | Any AI Bot Blocked | Static Ad Pixel |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Healthcare & Therapy | 197 | 76.0 | 51.8% | 25.4% | 48.7% | 11.7% | 19.3% |
| Trades & Home Services | 187 | 66.4 | 32.6% | 32.1% | 36.9% | 4.8% | 20.9% |
| Professional Services | 151 | 65.0 | 29.8% | 19.9% | 32.5% | 7.9% | 14.6% |
| Beauty, Med Spas & Wellness | 208 | 64.5 | 27.4% | 21.6% | 36.5% | 1.4% | 16.3% |
| Local Retail & Specialty | 206 | 60.0 | 12.1% | 36.9% | 22.3% | 6.3% | 19.4% |

## Files Included

- [`data/mirin-ai-readability-2027-anonymized.csv`](data/mirin-ai-readability-2027-anonymized.csv): 949 anonymized clean HTML site records (26 columns: vertical, metro, platform, AI readiness score, TTFB, HTML size, visible no-JS words, signal ratio, external scripts, robots/sitemap/llms flags, JSON-LD entity flags, phone/booking CTA cues, ad pixels, session replay).
- [`data/ai-readability-summary-2027.json`](data/ai-readability-summary-2027.json): Aggregate cohort metrics, 95% Wilson confidence intervals, platform and vertical breakdowns, bot block rates, and 135-site Playwright runtime summary.

## Free Tools & Related Resources

- [AI Search Readability Checker](https://mirin.com/tools/ai-readability-checker): Run these exact `robots.txt`, `/llms.txt`, raw no-JS HTML signal, and `LocalBusiness` JSON-LD checks on any website.
- [LocalBusiness Schema Generator](https://mirin.com/tools/local-business-schema-generator): Generate valid `LocalBusiness` JSON-LD with hours, geo, service areas, and `sameAs` links.
- [Done-for-You Small Business Websites](https://mirin.com/done-for-you-small-business-website): See how Mirin builds clean, server-rendered websites with structured entity data included.
- [Domain Ownership & Content Export Guide](https://mirin.com/docs/domain-and-export): Full domain ownership and export policy documentation.

## Citation

> Mirin Research (2026), "Can AI Search Actually Read Local Websites?": anonymized crawl of 1,063 live U.S. local-business websites (949 clean HTML, 114 WAF walls) and 135 headless Chromium runtime audits. Median AI Readiness Score 66.0/100; 30.6% AI-ready (75+); 64.6% lack LocalBusiness JSON-LD; 27.5% publish verified /llms.txt. https://mirin.com/research/local-business-ai-search-readability-2027

## License

Published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
