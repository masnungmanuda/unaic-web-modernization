# Universitas Al-Irsyad Cilacap (UNAIC) — Institutional Web Modernization

[![Node.js](https://flat.badgen.net/badge/Node.js/20.x%20LTS/339933?icon=terminal)](https://nodejs.org/)
[![React](https://flat.badgen.net/badge/React/Modern%20UI/087EA4?icon=react)](https://react.dev/)
[![TypeScript](https://flat.badgen.net/badge/TypeScript/Strict%20Mode/3178C6?icon=typescript)](https://www.typescriptlang.org/)
[![Live Site](https://flat.badgen.net/badge/Live%20Website/universitasalirsyad.ac.id/0A2540?icon=chrome)](https://universitasalirsyad.ac.id)

> **Live Production Website:** [https://universitasalirsyad.ac.id](https://universitasalirsyad.ac.id)

---

## Overview

This repository documents the end-to-end engineering case study and system architecture behind the official web platform of **Universitas Al-Irsyad Cilacap (UNAIC)**. The project involved migrating a legacy, high-maintenance WordPress installation into a purpose-built, high-performance web application engineered with **Node.js, React, and TypeScript**.

As the university scaled its academic programs and digital admissions (PMB) initiatives, its public web presence needed to evolve from a static brochure site into a reliable, bilingual, conversion-focused platform. Beyond modernizing the visual experience, the rebuild prioritized strict security hygiene, search engine equity preservation across thousands of legacy URLs, and real-time operational visibility.

I designed, built, migrated, hardened, and deployed the entire ecosystem as the **Sole Developer & Head of Web Management** (**1 main website + 14 subdomains = 15 websites migrated and maintained end-to-end**)—owning every layer from database modeling and custom CMS workflows to production server security and post-launch monitoring.

---

## The Problem

The university's legacy WordPress site had accumulated years of technical debt that directly impacted credibility, security, and admissions performance:

- **Security & Defacement Exposure:** Heavy reliance on third-party plugins created a wide attack surface susceptible to automated vulnerability scans, comment/form spam, and defacement attempts.
- **Degraded Performance:** Bloated themes, unoptimized assets, and chained plugin queries caused slow Time to First Byte (TTFB) and poor mobile Core Web Vitals, hurting prospective student retention.
- **Rigid Customization:** Implementing domain-specific features—such as bilingual content parity, structured faculty/program directories, and interactive tuition calculators—required brittle workarounds.
- **High SEO Risk During Redesign:** Years of indexed news articles and academic pages carried valuable Google search authority that would be lost without a disciplined URL migration strategy.

---

## The Solution

I re-architected the platform from the ground up using **Node.js, React, and TypeScript**:

- **Type-Safe Full-Stack Architecture:** Adopting TypeScript across both the client and server eliminated entire classes of runtime regressions and enforced clear data contracts between the CMS, APIs, and public views.
- **Purpose-Built Institutional CMS:** Replacing generic WordPress plugins with a lean, custom-built CMS removed third-party attack vectors while tailoring editorial workflows specifically to university staff.
- **Performance & SEO by Design:** Server-rendered routes, optimized asset delivery, structured metadata, and a deterministic `301` redirect layer ensured faster page loads while preserving existing Google rankings.
- **Conversion-Oriented Admissions Tools:** Interactive tools like the PMB Smart Matchmaker, WhatsApp routing, and cache-controlled PDF brochures transformed passive visitors into actionable student leads.

---

## Key Features

- **Bilingual Support (ID/EN):** Full locale-aware routing and content fallback enabling seamless switching between Indonesian and English across public pages and institutional profiles.
- **PMB Smart Matchmaker:** A guided 3-step interactive tool that recommends suitable study programs and calculates transparent tuition fee simulations for prospective students and parents.
- **Real-Time Server-Log Analytics:** A lightweight telemetry pipeline parsing live server traffic to monitor visitor behavior and track PMB registration funnel activity without heavy third-party bloat.
- **Custom Institutional CMS:** A role-protected administrative portal for managing news articles, campus agendas, faculties, study programs, leadership profiles, and academic documents.
- **Admissions & Academic Integrations:** Built-in WhatsApp lead routing, instant cache-busted PDF brochure downloads, and an interactive academic calendar.
- **Zero-Loss SEO Migration:** Automated URL mapping, permanent `301` redirects, canonical tags, and dynamic XML sitemaps designed to migrate thousands of WordPress posts without damaging Google rankings.

---

## Tech Stack

| Layer | Technology / Approach | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React, TypeScript | Component-driven UI, responsive layouts, strict type safety |
| **Internationalization** | Locale-prefixed Routing (`ID` / `EN`) | Bilingual user experience & international university visibility |
| **Backend** | Node.js, TypeScript REST/JSON APIs | Content delivery, CMS operations, PMB logic, redirect handling |
| **Database** | Relational SQL (MySQL) | Structured storage for posts, faculties, programs, tuition data, and events |
| **Analytics** | Server-Log Processing Pipeline | Real-time visitor metrics and PMB registration conversion tracking |
| **Security** | TLS/SSL, Security Headers, Rate Limiting | Hardening against spam, brute-force, XSS, and defacement |
| **Deployment** | Production Build Pipeline & Linux Hosting | Deterministic builds, environment isolation, and automated backups |

---

## My Role

**Sole Developer — End-to-End Ownership**

I executed this project independently across the full software development lifecycle:
- **System Architecture & Modeling:** Designed the relational schema, API contracts, bilingual routing strategy, and modular frontend architecture.
- **Full-Stack Implementation:** Built all public interfaces, the custom CMS dashboard, the PMB Smart Matchmaker engine, and server-side API endpoints.
- **Content & SEO Migration:** Audited legacy WordPress content, mapped thousands of historical URLs, implemented `301` redirects, and verified search engine indexing.
- **Build, Deployment & Security:** Engineered the production build/packaging workflow, configured SSL/security headers, implemented rate limiting and backup routines, and maintained live production uptime.
- **Multi-Site Ecosystem Management:** Migrated & maintain 14 faculty / study program / unit subdomains from WordPress to modern stack, all indexed in Google Search Console.

---

## Documentation Index

- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — System architecture diagram, frontend/backend design, WordPress migration strategy, security hardening, and deployment workflow.
- [`docs/PMB-FEATURE.md`](./docs/PMB-FEATURE.md) — Technical breakdown and conversion rationale behind the PMB Smart Matchmaker & Tuition Simulator.
- [`docs/MIGRATION-CHECKLIST.md`](./docs/MIGRATION-CHECKLIST.md) — The production checklist used to audit content, map URLs, test 404s, benchmark performance, and verify security.

---

## Ecosystem I Manage (14 Subdomains)

Migrated 14 faculty, study program, and unit websites from WordPress to the same modern stack. The main website has full features (PMB Smart Matchmaker, AI News Studio, Analytics), while subdomains use a lightweight standardized template for fast maintenance, consistent branding, and SEO performance. This prioritization keeps 15 websites maintainable by a single developer.

**Faculties:**
- fikes.universitasalirsyad.ac.id
- feb.universitasalirsyad.ac.id
- fastek.universitasalirsyad.ac.id

**Study Programs:**
- bisnisdigital.universitasalirsyad.ac.id
- d3farmasi.universitasalirsyad.ac.id
- d3keperawatan.universitasalirsyad.ac.id
- fisioterapi.universitasalirsyad.ac.id
- informatika.universitasalirsyad.ac.id
- kewirausahaan.universitasalirsyad.ac.id
- ners.universitasalirsyad.ac.id
- s1kebidanan.universitasalirsyad.ac.id
- s1keperawatan.universitasalirsyad.ac.id

**Units:**
- lppm.universitasalirsyad.ac.id (backend)
- ppkptunaic.universitasalirsyad.ac.id

All 14 subdomains + main website are indexed in Google Search Console and actively maintained.

---

## Disclaimer

> **Proprietary Notice:** The production source code, database schemas, institutional datasets, and deployment credentials for Universitas Al-Irsyad Cilacap (UNAIC) are proprietary and confidential. This repository intentionally contains **no production source code or sensitive operational data**; it serves strictly as an architectural case study, engineering documentation, and sanitized portfolio showcase of my work.
