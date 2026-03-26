# 🏭 Tagen Foods B2B Portal: Zero-Cost Cloud Architecture

> **Architecture & Development by:** Kolog Magdy
> **Domain:** B2B / Food Manufacturing Export

## 📌 Executive Summary
A high-performance, fully decoupled B2B web portal engineered for "Tagen Foods" (a frozen Egyptian food brand). The primary business objective was to replace legacy, slow, and expensive monolithic systems with a modern **Headless Architecture**. This approach guarantees sub-second load times globally, robust security, and a **Zero-Cost monthly infrastructure** while maintaining a premium B2B user experience.

---

## 🏗️ System Architecture & Tech Stack

The infrastructure is strategically divided to ensure maximum scalability and independent deployment cycles:

* **Frontend Framework:** `Next.js` (React) - Utilized for Server-Side Rendering (SSR) and Static Site Generation (SSG) to achieve maximum SEO visibility for B2B keywords.
* **Headless CMS (Database):** `Sanity.io` - A real-time, decoupled content lake. It provides the client with a custom, intuitive studio to manage product catalogs and WhatsApp routing without developer intervention.
* **Edge Deployment:** `Vercel` - The frontend is deployed on Vercel's global Edge Network, ensuring ultra-low latency for international importers accessing the portal.
* **DNS & Security:** `Cloudflare` - Utilized strictly for fast DNS resolution (Proxy bypassed to prevent double-proxying with Vercel) and integrating **Cloudflare Turnstile** for invisible, frictionless spam protection on B2B lead-generation forms.

---

## ⚙️ Key Engineering Decisions

### 1. The "Zero-Cost" Baseline
By leveraging the generous free tiers of Vercel (Hobby/Pro scaling) and Sanity, the operational cost (OPEX) for hosting and database management was reduced to **$0/month** for the initial B2B traffic volume, transferring full digital asset ownership to the client without recurring technical debt.

### 2. Bypassing the CAPTCHA Friction
B2B clients (importers/distributors) have zero tolerance for solving image puzzles. Google reCAPTCHA was rejected in favor of **Cloudflare Turnstile**, which verifies human interaction silently in the background, drastically increasing the contact form conversion rate.

### 3. Decoupled Content Delivery (CORS Strategy)
Strict CORS policies were implemented at the database level (Sanity). API payloads are strictly whitelisted to the official production domains, preventing unauthorized data scraping of the factory's product catalog.

---

## 🛡️ Handover Protocol (Security First)
This project was delivered using a "White-Glove Handover" protocol. 
1.  A dedicated IT Master Email was established for the client.
2.  All repositories, databases, and hosting environments were transferred to the client's direct ownership.
3.  Full independent SLA boundaries were defined to separate development environments from commercial production environments.

---
*Note: This repository is a public architectural overview. The actual source code is housed in a private, client-owned repository to protect commercial intellectual property.*
