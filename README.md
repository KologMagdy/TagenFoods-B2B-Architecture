# 🏭 Tagen Foods B2B Portal: Decoupled Edge Architecture

**Live Project:** [https://tagenfoods.com](https://tagenfoods.com)  
**Architecture & Engineering:** Kolog Magdy  
**Domain:** B2B / Food Manufacturing & Export  

## 📌 Executive Summary
Tagen Foods required a high-performance web portal to serve international B2B importers. The legacy monolithic architecture was deprecated in favor of a modern **Decoupled Edge Stack**. This transition achieved three main objectives:
1. **Sub-second global resolution** for international traffic.
2. **Zero-downtime deployment cycles** with automated CI/CD.
3. **Optimized OPEX (Operational Expenditure)**, leveraging serverless computing to bring monthly hosting and database costs down to a highly efficient baseline without sacrificing enterprise-grade performance.

---

## 🏗️ System Architecture & Tech Stack

The infrastructure is strictly divided into specialized micro-services to ensure independent scaling and security:

* **Frontend Compute (Edge):** `Next.js (App Router)` 
  Deployed on Vercel's Edge Network. Utilizes aggressive Static Site Generation (SSG) for instantaneous load times and robust SEO indexing crucial for B2B export visibility.
* **Headless Data Lake:** `Sanity.io` 
  A fully decoupled content repository. It provides a customized studio environment allowing the commercial team to manage the global product catalog in real-time without developer intervention.
* **Network & DNS Layer:** `Cloudflare` 
  Utilized for strict DNS routing and invisible security, acting as the gatekeeper before traffic hits the Edge compute nodes.
* **Transactional Routing:** `Resend` 
  Handles B2B lead generation via secure sub-domain routing, fully authenticated to guarantee deliverability.

---

## ⚙️ Engineering Challenges & Architectural Solutions

### 1. The Caching Dilemma: On-Demand Revalidation (ISR)
**The Problem:** Next.js App Router heavily caches data fetches by default to optimize speed and cost. However, a B2B catalog requires real-time accuracy. Relying on time-based revalidation (e.g., clearing cache every 60 seconds) would waste bandwidth and serve stale data.
**The Solution:** Engineered a custom API Route acting as a Webhook listener. When the commercial team publishes or deletes a document in Sanity, a secure, cryptographically signed payload is sent to Vercel. This triggers an instant **On-Demand Revalidation**, invalidating and rebuilding *only* the affected Edge cache paths in sub-seconds.

### 2. Surgical DNS Routing & Legacy Mail Preservation
**The Problem:** Moving the domain to Vercel's nameservers would instantly destroy the client's legacy corporate email infrastructure (`info@tagenfoods.com`) hosted on a shared cPanel environment.
**The Solution:** Implemented a split-routing strategy via Cloudflare:
* **HTTP Traffic:** Cloudflare's proxy (Orange Cloud) was explicitly bypassed (`DNS Only`) for the root domain and `www`. This allows Vercel to handle native SSL/TLS handshakes, preventing round-robin IP conflicts and SSL mismatch errors.
* **Mail Operations:** Legacy MX, TXT, SRV, and CNAME records were meticulously preserved, isolated, and bypassed from the proxy network to guarantee zero downtime for critical business communications.

### 3. Circumventing Vercel Team Limits via Deploy Hooks
**The Problem:** Vercel's Hobby tier blocks deployments if the Git committer does not match the Vercel account owner, which forces unnecessary seat upgrades for simple client handovers.
**The Solution:** Disconnected the automated Git repository link and established a custom CI/CD pipeline using **Vercel Deploy Hooks**. Commits pushed to the client-owned GitHub repository trigger a GitHub Webhook, which securely strikes the Vercel Deploy API. This allows the engineering team to push code securely while bypassing unauthorized trigger limits and maintaining cost efficiency.

### 4. Frictionless B2B Lead Verification & Email Authentication
**The Problem:** Traditional CAPTCHAs cause high drop-off rates for busy B2B importers. Furthermore, unauthenticated server-sent emails often land in spam.
**The Solution:** * Integrated `Cloudflare Turnstile` for invisible, JavaScript-challenge-based spam protection.
* Configured `Resend` on an isolated sub-domain (`send.tagenfoods.com`). Engineered strict DNS authentication including custom SPF, DKIM, and strict DMARC policies to ensure 100% deliverability of importer quotation requests.

---

## 🛡️ Security & White-Glove Handover Protocol
* **Asset Isolation:** Complete digital asset transfer (Repositories, DNS, CMS, Hosting) to secure, client-owned environments.
* **Payload Protection:** Strict CORS policies enforced at the Sanity database level to whitelist only production Vercel domains, preventing unauthorized scraping of the factory's B2B catalog.
* *Note: This repository serves as a public architectural summary. The proprietary source code resides in a secured, private repository owned by the client.*
