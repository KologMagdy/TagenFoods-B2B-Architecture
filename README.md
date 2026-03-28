# 🏭 Tagen Foods B2B Portal: Decoupled Edge Architecture

**Architecture & Engineering by:** Kelog Magdy Morris  
**Domain:** B2B / Food Manufacturing & Export  

## 📌 Architectural Overview
A high-performance, fully decoupled Headless B2B web portal engineered for "Tagen Foods". The primary architectural objective was to deprecate legacy monolithic infrastructure in favor of a modern Serverless/Edge stack. This approach guarantees sub-second global resolution for international importers, zero-downtime deployments, and highly optimized OPEX (Operational Expenditure).

## 🏗️ Core Infrastructure & Tech Stack

* **Frontend (Edge Compute):** `Next.js (App Router)` 
  * Leveraged for aggressive Static Site Generation (SSG) and localized caching at the Edge to ensure maximum SEO indexing for B2B export keywords.
* **Headless Data Lake:** `Sanity.io` 
  * A decoupled content repository allowing the commercial team to manage the global product catalog with zero developer intervention.
* **Transactional Email & Routing:** `Resend` 
  * Integrated for reliable B2B lead generation via secure sub-domain routing, fully authenticated with custom SPF, DKIM, and DMARC records.

## ⚙️ Key Architectural Decisions & Problem Solving

### 1. On-Demand Cache Revalidation (ISR)
Instead of relying on time-based caching which wastes bandwidth or serves stale data, a custom **Webhook API Route** was engineered. When the commercial team publishes a catalog update in Sanity, a secure payload triggers Vercel to invalidate and rebuild only the affected Edge cache paths in real-time (Sub-second sync).

### 2. Complex DNS Routing & Legacy Mail Preservation
The network layer (`Cloudflare`) was surgically configured to handle traffic routing without disrupting the client's existing business operations:
* **Proxy Bypassing:** Cloudflare's proxy (Orange Cloud) was explicitly bypassed (`DNS Only`) for the root domain and `www` to allow Vercel to natively handle SSL/TLS handshakes, preventing round-robin IP conflicts.
* **Mail Server Protection:** Legacy MX, TXT, and CNAME records tied to the client's shared hosting were preserved and isolated from the HTTP traffic layer to guarantee zero downtime for corporate email operations (`info@tagenfoods.com`).

### 3. CI/CD Pipeline & Deployment Hooks Strategy
To maintain a strict separation of concerns and bypass unauthorized trigger limits, an automated CI/CD pipeline was established using **Vercel Deploy Hooks**. Commits pushed to the client-owned GitHub repository automatically trigger secure, headless deployments on Vercel, bypassing the need for shared team seats while maintaining strict version control.

### 4. Frictionless B2B Lead Verification
Traditional CAPTCHAs were rejected due to high drop-off rates among B2B importers. `Cloudflare Turnstile` was implemented to provide invisible, JavaScript-challenge-based spam protection, significantly increasing lead conversion rates.

## 🛡️ White-Glove Handover & Security Protocol
* Complete digital asset transfer (Repositories, DNS, CMS, Hosting) to isolated client-owned environments.
* Strict CORS policies enforced at the database level to prevent unauthorized scraping of B2B catalog payloads.
* *Note: This repository serves as a public architectural summary. The proprietary source code resides in a secured, private repository owned by the client.*
