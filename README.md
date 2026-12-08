# Awesome E-Commerce, Resale, Social, Travel & B2B APIs (2026 Developer Index)

A curated, developer-focused catalog of structured JSON APIs, zero-proxy **Apify Actors**, zero-dependency SDKs, **Model Context Protocol (MCP)** servers, and **n8n** workflow templates across E-Commerce, European Fashion Resale, Indonesian Commerce, China Sourcing, Travel, Social Video, and Enterprise B2B/Gov Intel.

> Criteria for inclusion: documented schema, reproducible JSON output, active 2026 maintenance, and clear authentication/rate-limit behavior.

---

## 1. E-Commerce, Fashion Resale & Cross-Border Sourcing APIs

| Platform / Vertical | Coverage | Key Capabilities | SDK / MCP / Links |
| :--- | :--- | :--- | :--- |
| **Vinted Marketplace** ([Apify](https://apify.com/jistudio/vinted-scraper)) | **18+ EU, UK, US & AU domains** | Listing prices + buyer protection fees, sizes, conditions, seller wardrobes, brand directories (Zero Proxy @ 256 MB) | [`vinted-scraper-api`](https://github.com/jistudiodev/vinted-scraper-api) · [`apify-ecommerce-scrapers`](https://github.com/jistudiodev/apify-ecommerce-scrapers) |
| **Tokopedia Indonesia** ([Apify](https://apify.com/jistudio/tokopedia-scraper)) | Indonesia marketplace | IDR prices, discounts, parsed `"rb+"` sold counts, **classic + 64-bit Official Store IDs**, variant SKUs & masked reviews | [`tokopedia-scraper-api`](https://github.com/jistudiodev/tokopedia-scraper-api) · [`apify-ecommerce-scrapers`](https://github.com/jistudiodev/apify-ecommerce-scrapers) |
| **Shopee Global API** ([Apify](https://apify.com/jistudio/shopee-scraper) · [RapidAPI](https://rapidapi.com/Techssss/api/shopee-e-commerce-live-affiliate-intelligence)) | 8 markets (`VN, ID, TH, PH, MY, SG, TW, BR`) | Exact unrounded sold counts, Live bags, multi-image HD, shop profiles & affiliate engine | [`shopee-api-sdk`](https://github.com/jistudiodev/shopee-api-sdk) · [`shopee-mcp-server`](https://github.com/jistudiodev/shopee-mcp-server) |
| **1688 China Wholesale** ([Apify](https://apify.com/jistudio/1688-wholesale-scraper)) | Mainland China B2B factories | Factory wholesale tiers, MOQ, bilingual EN/中文 search & visual sourcing | [`china-ecommerce-sourcing-sdk`](https://github.com/jistudiodev/china-ecommerce-sourcing-sdk) |
| **Goofish / Xianyu (闲鱼)** ([Apify](https://apify.com/jistudio/goofish-xianyu-scraper)) | China C2C resale market | Fresh 2025/2026 pools, `wantCount`, seller credit levels & good-rate without login | [`china-ecommerce-sourcing-sdk`](https://github.com/jistudiodev/china-ecommerce-sourcing-sdk) |
| **AliExpress & Lazada** ([AliExpress](https://apify.com/jistudio/aliexpress-scraper) · [Lazada](https://apify.com/jistudio/lazada-scraper)) | Global & SEA retail | Multi-currency pricing, shipping specs, store catalog & verified reviews | [`china-ecommerce-sourcing-sdk`](https://github.com/jistudiodev/china-ecommerce-sourcing-sdk) |
| **Shopify Store Spy** ([Apify](https://apify.com/jistudio/shopify-store-products-spy)) | Any Shopify storefront | Full SKU variants, pricing, bestsellers, theme & **50+ installed Shopify apps** | [`apify-ecommerce-scrapers`](https://github.com/jistudiodev/apify-ecommerce-scrapers) |
| **Shopify Storefront API** ([Docs](https://shopify.dev/docs/api/storefront)) | Merchant-owned stores | Official GraphQL catalog, carts & checkout for authorized stores | Official JS/Python SDKs |
| **Amazon Product Advertising API** ([Docs](https://webservices.amazon.com/paapi5/documentation/)) | Global Amazon locales | Official affiliate product metadata for approved associates | Official PA-API 5.0 SDKs |

---

## 2. Social, Short-Video & Transcript APIs

| Platform / Vertical | Coverage | Key Capabilities | SDK / MCP / n8n |
| :--- | :--- | :--- | :--- |
| **TikTok & TikTok Shop API** ([Apify](https://apify.com/jistudio/tiktok-shop-scraper) · [RapidAPI](https://rapidapi.com/Techssss/api/tiktok-data-tiktok-shop-no-watermark-video)) | 43 endpoints · 22+ countries | No-watermark HD MP4, comments, Whisper VTT transcripts, TikTok Shop cart SKUs & SEA/US anchors | [`tiktok-shop-mcp`](https://github.com/jistudiodev/tiktok-shop-mcp) |
| **YouTube Transcript & Downloader** ([Transcript](https://github.com/jistudiodev/youtube-transcript-mcp) · [Downloader](https://apify.com/jistudio/youtube-video-downloader)) | Global YouTube (Cloud-IP safe) | Plaintext + timestamped JSON + `.SRT` captions + Top-5 Most-Replayed Heatmap peaks | [`youtube-transcript-mcp`](https://github.com/jistudiodev/youtube-transcript-mcp) |
| **Twitter (X) Real-Time Data** ([Apify](https://github.com/jistudiodev/solana-x-intel-sdk) · [RapidAPI](https://rapidapi.com/Techssss/api/twitter-x-real-time-data-crypto-x-intel)) | Tweets, timelines, threads & trends | Zero-cookie tweet hydration, thread unrolling & batch lookup | [`solana-x-intel-sdk`](https://github.com/jistudiodev/solana-x-intel-sdk) |

---

## 3. Travel, App Store ASO, Real Estate & Enterprise B2B Intel

| Platform / Vertical | Coverage | Key Capabilities | Links |
| :--- | :--- | :--- | :--- |
| **Airbnb Listings & Prices** | Global stays | 48 fields: itemized pricing, room details, amenities & city comparisons | [Apify Actor](https://apify.com/jistudio/airbnb-listings-prices-scraper) |
| **Skyscanner Flights** | Global multi-airline routes | Live one-way & round-trip fares, calendar & cabin classes | [`skyscanner-flights-sdk`](https://github.com/jistudiodev/skyscanner-flights-sdk) · [Apify Actor](https://github.com/jistudiodev/skyscanner-flights-sdk) |
| **Apple App Store & Google Play ASO** | iOS & Android global | Reviews, rating histograms, Top Charts & ASO metadata (`$0.12/1K`) | [Apify Actor](https://apify.com/jistudio/appstore-google-play-reviews-aso) |
| **B2B Buying Intent & SEC Form D / YC** | Global B2B / US startups | Multi-ATS jobs, DNS/tech stacks, SEC Form D & 6,400+ YC companies | [B2B Intent](https://apify.com/jistudio/b2b-buying-intent-scraper) · [SEC/YC](https://apify.com/jistudio/sec-form-d-yc-startup-funding) |
| **Gov Tenders, Biotech FDA & Real Estate** | US/UK/EU/AU/SG | SAM.gov, TED, ClinicalTrials v2, OpenFDA, Redfin Deals & Off-Market Permits | [Apify Store](https://apify.com/jistudio) |

---

## 4. Ready-to-Import n8n Templates & MCP Servers

- **n8n Templates (12 Free Workflows)**: [`jistudiodev/free-n8n-ecommerce-workflows`](https://github.com/jistudiodev/free-n8n-ecommerce-workflows)
- **MCP Servers for Claude Desktop / Cursor**:
  - [`jistudiodev/shopee-mcp-server`](https://github.com/jistudiodev/shopee-mcp-server) — 8 Shopee markets (`stdio` JSON-RPC 2.0)
  - [`jistudiodev/tiktok-shop-mcp`](https://github.com/jistudiodev/tiktok-shop-mcp) — 43 TikTok & TikTok Shop endpoints (Remote MCP + SDKs)
  - [`jistudiodev/youtube-transcript-mcp`](https://github.com/jistudiodev/youtube-transcript-mcp) — YouTube transcripts, SRT & heatmap peaks (`stdio` JSON-RPC 2.0)
- **Developer Docs Hub**: [https://github.com/jistudiodev](https://github.com/jistudiodev)
