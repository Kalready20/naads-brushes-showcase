<div align="center">

<a href="https://naadsbrushes.com">
  <img src="assets/naads-hero-showcase.png" alt="Naads Brushes — Live Rose Glass booking platform across desktop and mobile" width="100%">
</a>

# Naads Brushes — Studio Booking & Client Growth Platform

**A custom, high-speed beauty studio booking system built for [Naads Brushes](https://naadsbrushes.com) (Kasoa, Ghana).**

[![Live Site](https://img.shields.io/badge/Live_Site-naadsbrushes.com-702c4c?style=for-the-badge)](https://naadsbrushes.com)
[![PageSpeed Desktop](https://img.shields.io/badge/PageSpeed_Desktop-100_%2F_100_%2F_100_%2F_100-18804b?style=for-the-badge)](https://naadsbrushes.com)
[![PageSpeed Mobile](https://img.shields.io/badge/PageSpeed_Mobile-100_%2F_100_%2F_100_%2F_100-18804b?style=for-the-badge)](https://naadsbrushes.com)
[![Agentic Browsing](https://img.shields.io/badge/Agentic_Browsing-3_%2F_3-0e6e78?style=for-the-badge)](https://naadsbrushes.com/services)

</div>

> **Private Source Notice:** This public showcase presents the shipped product design, engineering highlights, and visual architecture case study. All application source code and operational infrastructure are maintained privately under **K. A. Computer Solutions (`@solvgrid-lab`)**.

---

## Why This Platform Was Built

Independent beauty studios lose customers when booking depends on slow WhatsApp back-and-forth, unpriced DM enquiries, or heavy template sites that crawl on mobile 4G connections.

Naads Brushes needed a custom digital storefront that feels personal to the brand while enforcing real studio rules on the server:

- **Clear service & GH₵ pricing discovery** across nails, pedicure, manicure, and glam makeup, structured for both Google Search and AI answer engines (`/services`, Schema.org `OfferCatalog`, `/llms.txt`).
- **Tactile Rose Glass booking experience** with animated confirmation receipts, mobile-first service cards, custom accessible date/time controls, and one-tap studio directions.
- **Zero double-booking** backed by relational database slot-capacity guarantees and explicit manual MoMo deposit verification separated cleanly from UI animations.
- **Automated studio messaging & AI Service Guide** with fast transactional booking emails, owner alert workflows, and a strictly grounded, budget-capped studio assistant.

---

## Live Studio & 3D Architecture Gallery

<div align="center">
  <img src="assets/naads-screens-bento.png" alt="Naads Brushes Services Spotlight, Booking Preferences, and Three.js 3D Architecture Explorer" width="100%">
</div>

<details>
<summary><strong>Browse full desktop &amp; mobile screens</strong></summary>

<br>

| Desktop Home (`1440×900`) | Desktop Booking Preferences (`1440×900`) |
| :---: | :---: |
| <img src="assets/desktop-hero.png" alt="Naads Brushes Desktop Hero" width="100%"> | <img src="assets/desktop-booking.png" alt="Naads Brushes Booking Preferences" width="100%"> |

| Desktop Services Spotlight (`1440×900`) | Indexable Services &amp; Prices (`1440×900`) |
| :---: | :---: |
| <img src="assets/desktop-services.png" alt="Naads Brushes Service Spotlight" width="100%"> | <img src="assets/desktop-prices.png" alt="Naads Brushes Services and Prices Page" width="100%"> |

| Mobile Hero (`390×844`) | Mobile Booking Experience (`390×844`) | Interactive 3D System Map (`Three.js`) |
| :---: | :---: | :---: |
| <img src="assets/mobile-hero.png" alt="Naads Brushes Mobile Hero" width="220"> | <img src="assets/mobile-booking.png" alt="Naads Brushes Mobile Booking" width="220"> | <img src="assets/architecture-3d.png" alt="Three.js 5-Layer 3D Architecture Explorer" width="100%"> |

</details>

---

## Architecture & Engineering Highlights

| Layer | Design & Technology Choices | Impact |
| :--- | :--- | :--- |
| **Customer UI** | Zero-framework HTML5, CSS3 & vanilla JS with Rose Glass refraction, reduced-motion support, WebP media & inline home styles | **100 / 100 / 100 / 100** PageSpeed (Desktop & Mobile), **0.002–0.009 CLS**, **3/3** Agentic Browsing |
| **SEO & AI Discovery** | Semantic landmarks, Schema.org `BeautySalon` + `OfferCatalog` JSON-LD, XML sitemap, `robots.txt` & `/llms.txt` | Clean crawlability on Google & AI search without leaking private booking routes (`no-store`, `noindex`) |
| **Backend & Integrity** | Modular **Python 3.12 (FastAPI)** domain core backed by **PostgreSQL 16** exclusion constraints & append-only deposit ledgers | Guarantees studio slot capacity and isolates booking state from payment claims & UI effects |
| **Cloud Edge & Hosting** | **Cloudflare** HTTPS/TLS + edge caching + private tunnel (`0` exposed origin ports) fronting hardened **Azure Container Apps** | Non-root digest-pinned containers, scale-to-zero background jobs & predictable low monthly spend |
| **Messaging & Identity** | **Resend** HTML + plain-text transactional emails via warm sidecars, signed webhooks, one-click unsubscribe & **Entra MFA** owner access | Instant customer updates and strict idle/absolute owner session controls |
| **3D Architecture Explorer** | Custom **Three.js** 5-layer interactive WebGL workspace with dual *Plain English* and *Senior Engineer* inspection | Keeps business stakeholders and engineers aligned from one verified architecture model |

---

<div align="center">
  <sub>Engineered by <a href="https://github.com/Kalready20">King Already</a> · <a href="https://naadsbrushes.com">naadsbrushes.com</a></sub>
</div>
