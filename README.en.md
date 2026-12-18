<div align="center">

![SERP Helper Banner](./assets/banner.png)

# ⚡ SERP Helper (`@serpHelper_bot`)

**Automated Bulk Keyword Search Volume (Baidu & Bing) + Webmaster Site Verification & Bing API Key Extraction on Telegram**

[![Telegram Bot](https://img.shields.io/badge/Telegram-@serpHelper__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/serpHelper_bot)
[![Language](https://img.shields.io/badge/Docs-English%20%7C%20中文-0ea5e9?style=for-the-badge)](./README.md)
[![Pay As You Go](https://img.shields.io/badge/Billing-Pay--Per--Use%20·%20Auto--Refund-10b981?style=for-the-badge)](https://t.me/serpHelper_bot)

[中文文档](./README.md) | **English Documentation**

👉 **Try It Now (Free Welcome Credits on `/start`)**: [https://t.me/serpHelper_bot](https://t.me/serpHelper_bot)

</div>

---

## 🎯 Why SERP Helper?

Managing large SEO sites, programmatic content networks, or multi-domain portfolios comes with three repetitive bottlenecks:
1. **Expensive & slow bulk keyword volume tools**: Most SEO SaaS suites force high monthly subscriptions and cap bulk uploads at 500–1,000 keywords per run.
2. **Manual Bing Webmaster first-site verification & API key generation**: Setting up Bing Webmaster Tools accounts, handling proxies/redirects, deploying `BingSiteAuth.xml`, verifying, and copying API keys one by one doesn't scale.
3. **Tedious Baidu Webmaster batch site onboarding**: Solving rotating CAPTCHAs, downloading verification files, confirming ownership, and grabbing push tokens across dozens or hundreds of domains takes hours manually.

**SERP Helper (`@serpHelper_bot`)** turns the entire workflow into a 24/7 Telegram automation bot — **no software install, pure pay-as-you-go pricing, instant CSV delivery, and automatic refunds for any failed items**.

---

## ✨ Core Features

| Feature | Capabilities | Batch Limit | Output |
| :--- | :--- | :---: | :--- |
| 🔎 **Bulk Baidu Search Volume** | Monthly search volume (Total / Desktop / Mobile), competition, suggested CPC, est. impressions & clicks | **100,000 keywords / order** | UTF-8 BOM CSV |
| 🌱 **Baidu Seed Keyword Expansion** | Expand seed keywords into high-intent long-tail keywords with monthly volume | **50 seeds → 3,000 keywords** | CSV |
| 🌐 **Bulk Bing Search Volume** | Official Bing 180-day exact & broad impressions (`us/en-US` & `cn/zh-CN`), optional related keywords | **20,000 keywords / order** | CSV |
| 💡 **Baidu + Bing Autocomplete** | Real-time search suggest scraping across both engines | **20 free runs / day** | Instant reply |
| 🧩 **Bing First-Site Bind + API Key** | Isolated ephemeral browser + dedicated residential IP, exports XML/Meta/CNAME, 1-click verify & extract API Key | **200 sites / batch** | Verification & API Key CSV |
| 🔑 **Bulk Bing API Key Extraction** | Extract Bing Webmaster API keys in batch from verified accounts | **200 keys / batch** | API Key CSV |
| 🐻 **Baidu Webmaster Batch Bind** | Auto-solve rotate CAPTCHA, batch add sites, 24h free 1-click verify + extract push Token, optional `site_api` auto-verify | **500 sites / batch** | Verification CSV + Token |
| 🚀 **Baidu URL Push API** | Auto-chunked URL submission (2,000 URLs/chunk) via Baidu Open API | **50,000 URLs / run** | Submission summary |

> 🛒 **No Cookies? No Problem!**
> For Baidu site binding, Bing first-site binding + API key, and standalone Bing API key retrieval, you can choose between **Bring Your Own Cookie** (lowest cost) or **Managed Account / On-Demand Fulfillment** (just send your domains or quantity — no account prep needed).

---

## ⚙️ Automation Pipeline

```mermaid
flowchart LR
    U["Upload Domains / Keywords (.txt / .csv)"] --> B["@serpHelper_bot\nFreeze Estimated Credits"]
    B -->|"Keyword Volume"| KW["Chunked Lookup + 30-Day Cache\nLive Progress Bar"]
    B -->|"Own Cookie"| OWN["Sticky Residential Proxy + Isolated Sandbox\nAuto CAPTCHA / Site Onboarding"]
    B -->|"Managed Mode"| MGD["Account Pool Instant Run\nor On-Demand Fulfillment"]
    MGD --> OWN
    OWN --> V["Deploy Verification File\nFree 1-Click Verify within 24h"]
    V --> OUT["CSV Export + Tokens / Bing API Keys\nBilled by Actual Success · Auto Refund · Cookie Wiped"]
    KW --> OUT
```

---

## 🏷️ Transparent Pay-Per-Use Pricing

No forced monthly subscriptions. Credits are frozen upfront and **settled strictly on actual successful keywords/sites — failed items are refunded automatically**. (100 credits = 1 CNY; ~1 USDT = 720 credits)

| Service | Own Cookie | Managed (No Cookie) | Notes |
| :--- | :---: | :---: | :--- |
| 🔎 Baidu Keyword Volume | **20 credits / 100 words** (~$0.03) | N/A | Up to 100k words/order |
| 🌐 Bing Keyword Volume | **20 credits / 100 words** (~$0.03) | N/A | `us/en-US` & `cn/zh-CN`, up to 20k/order |
| 🌱 Baidu Keyword Expansion | **30 credits / run** | N/A | Up to 3,000 expanded keywords |
| 💡 Baidu + Bing Suggest | **Free** | N/A | 20 free queries/day |
| 🧩 Bing First-Site Bind + API Key | **50 credits / site** (~$0.07) | **500 credits / site** (~$0.70) | Free verification & key extraction within 24h |
| 🔑 Bing API Key Extraction | **50 credits / key** (~$0.07) | **500 credits / key** (~$0.70) | CSV export for batch orders |
| 🐻 Baidu Webmaster Batch Bind | **50 credits / site** (~$0.07) | **200 credits / site** (~$0.28) | Includes CAPTCHA + verify + Token |
| 🚀 Baidu URL Push / Reverify | **5 credits / run** | — | Up to 50,000 URLs/run |

### 💎 Automated USDT (TRC20) Top-Up & Volume Bonuses
- Starts from **1 USDT**, auto-credited on-chain within ~15 seconds:
  - **≥ 20 USDT**: **+10% bonus credits**
  - **≥ 50 USDT**: **+20% bonus credits**
  - **≥ 100 USDT**: **+30% bonus credits**

---

## 🔒 Security & Privacy
- **Ephemeral Isolation**: Every browser automation task runs in a clean isolated Chromium context with a dedicated sticky residential IP.
- **Zero Retention**: User-supplied cookies are encrypted with AES-256-GCM only during the active verification window and permanently wiped immediately upon completion or expiration.

---

## 🚀 Quick Start

1. Open Telegram and start **[@serpHelper_bot](https://t.me/serpHelper_bot)**
2. Claim your free welcome credits automatically on `/start`
3. Upload a `.txt`/`.csv` keyword list or choose a webmaster automation task from the persistent menu!

---

<div align="center">

⭐ Found this useful? Give this repo a **Star**!

[Launch @serpHelper_bot](https://t.me/serpHelper_bot) · [中文文档](./README.md)

</div>
