# WordPress-to-Modern-Stack Migration Checklist

This checklist documents the exact verification workflow I followed when migrating **Universitas Al-Irsyad Cilacap (UNAIC)** from a legacy WordPress site to a modern Node.js, React, and TypeScript platform—ensuring zero data loss, intact Google SEO rankings, and hardened production security.

---

## 1. Pre-Migration Content & Asset Audit

- [x] **Full Inventory Export:** Export all WordPress posts, pages, categories, tags, and custom post types.
- [x] **Traffic & Top-Pages Baseline:** Snapshot the top 100 landing pages and organic keywords from Google Search Console and server logs.
- [x] **Media & Document Audit:** Identify actively referenced images and institutional PDFs (brochures, accreditation certificates, academic calendars) and discard orphaned media clutter.
- [x] **HTML Sanitization Rules:** Strip deprecated WordPress shortcodes, broken inline styles, and unmaintained embed scripts during transformation.
- [x] **Bilingual Parity Check:** Audit Indonesian (`ID`) and English (`EN`) content fields and verify fallback behavior for untranslated legacy posts.

---

## 2. URL Mapping & 301 Redirect Strategy

- [x] **Master URL Mapping Sheet:** Map every legacy WordPress permalink structure (date-based posts, category archives, legacy `/akademik/*` paths) to its new canonical route.
- [x] **Permanent Redirects (`301`):** Configure deterministic `301 Moved Permanently` redirects (avoiding temporary `302` redirects and multi-hop redirect chains).
- [x] **Canonical Tags:** Verify `<link rel="canonical">` points to the exact HTTPS production URL on every page.
- [x] **Sitemap & Robots Validation:** Generate updated `/sitemap.xml`, `/news-sitemap.xml`, and `/robots.txt` reflecting only valid new routes.
- [x] **External Backlink Protection:** Manually verify that high-authority backlinks (government portals, accreditation bodies, partner universities) resolve cleanly to `200 OK` or single-hop `301 -> 200 OK`.

---

## 3. 404 & Functional Regression Testing

- [x] **Automated Crawl Verification:** Crawl the staging build to detect broken internal links (`404`), server errors (`500`), or infinite redirect loops.
- [x] **Legacy URL Spot-Checks:** Test a representative sample of migrated news slugs, faculty pages, and document downloads via `curl -I` to confirm proper HTTP status codes.
- [x] **Custom 404 Experience:** Ensure unmatched routes return a true HTTP `404` status (not a soft-404) with helpful navigation back to key pages.
- [x] **End-to-End Critical Flows:**
  - [x] Bilingual toggle (`ID` <-> `EN`) across desktop and mobile.
  - [x] PMB Smart Matchmaker (3 questions -> program recommendation -> tuition simulation).
  - [x] CMS publishing flow (create/edit/delete news, upload PDF brochure, verify cache invalidation).
  - [x] WhatsApp CTA routing and PDF brochure download across Chrome, Safari, and mobile browsers.

---

## 4. Performance & Core Web Vitals Testing

- [x] **Asset Optimization:** Convert heavy hero/news images to WebP and enforce responsive sizing and lazy loading.
- [x] **Bundle & Payload Audit:** Inspect production JS/CSS chunks, strip source maps from production deployment packages, and verify compression (Gzip/Brotli).
- [x] **Cache Policy Verification:**
  - [x] Immutable long-term caching for hashed static JS/CSS assets.
  - [x] Strict `no-store, no-cache, must-revalidate` headers on frequently replaced files (e.g., PMB PDF brochures).
- [x] **Lighthouse & Core Web Vitals Benchmark:** Validate LCP, CLS, and INP on both desktop and throttled mobile profiles before and after cutover.

---

## 5. Security & Production Hardening Verification

- [x] **SSL/TLS Configuration:** Confirm valid HTTPS certificate, automatic HTTP-to-HTTPS redirection, and HSTS header presence.
- [x] **HTTP Security Headers:** Verify `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy` in live response headers.
- [x] **Rate Limiting & Abuse Protection:** Stress-test login and public form endpoints to confirm rate limits trigger appropriately.
- [x] **Secret & File Permission Audit:**
  - [x] Confirm `.env` and production uploads are excluded from deployment zips and Git history.
  - [x] Verify `.env` permissions on the Linux server (`chmod 600`).
- [x] **Upload Security Test:** Attempt invalid MIME/extension uploads and path-traversal payloads against CMS upload endpoints to confirm rejection.
- [x] **Backup & Rollback Readiness:** Take a full pre-cutover snapshot of the legacy database and files, and verify the automated backup job on the new database.

---

## 6. Post-Launch Monitoring (First 30 Days)

- [x] **Google Search Console Submission:** Submit the new XML sitemaps and monitor indexing coverage daily.
- [x] **Server-Log Monitoring:** Track real-time visitor traffic, PMB conversion events, and any unexpected `404`/`5xx` spikes from live server logs.
- [x] **Patching & Rollback Discipline:** Deploy incremental post-launch fixes using verified local builds and atomic activation scripts while preserving live user uploads.
