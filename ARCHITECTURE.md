# System Architecture — UNAIC Web Platform

This document outlines the high-level architecture, migration strategy, security posture, and deployment pipeline engineered for [universitasalirsyad.ac.id](https://universitasalirsyad.ac.id). All code snippets and endpoint structures below are **sanitized representations** of the production design.

---

## High-Level Architecture

```mermaid
flowchart TB
    Client["Client Browser / Mobile<br/>(Prospective Students, Parents, Public)"]
    Admin["University Staff<br/>(CMS Editors & Admissions Team)"]

    subgraph Edge ["Edge & Security Layer"]
        TLS["HTTPS / TLS + HSTS"]
        RL["Rate Limiter & Security Headers<br/>(CSP, X-Frame-Options, Anti-Spam)"]
        Redir["301 Legacy URL Redirect Layer<br/>(WordPress SEO Preservation)"]
    end

    subgraph App ["Application Server (Node.js + React + TypeScript)"]
        FE["React + TypeScript Frontend<br/>(SSR, Responsive UI, i18n ID/EN)"]
        API["Node.js API Layer<br/>(News, Faculties/Prodi, PMB, CMS)"]
        PMB["PMB Smart Matchmaker &<br/>Tuition Simulator Engine"]
        LogPipe["Real-Time Server-Log<br/>Analytics Collector"]
    end

    subgraph Data ["Data & Storage Layer"]
        DB[("Relational Database<br/>(Posts, Prodi, Tuition, Agendas)")]
        Assets["Static & Media Storage<br/>(WebP Assets, Cache-Busted PDFs)"]
        Backup["Automated Scheduled Backups"]
    end

    Client --> TLS
    Admin --> TLS
    TLS --> RL --> Redir
    Redir --> FE
    Redir --> API
    FE --> API
    FE --> PMB
    API --> DB
    API --> Assets
    App --> LogPipe --> DB
    DB --> Backup
```

---

## 1. Frontend Architecture (React + TypeScript)

The client layer is built around strict TypeScript interfaces and reusable domain components to keep maintenance predictable for a solo developer.

- **Component & Routing Structure:** Routes are cleanly separated into public institutional modules (`/berita`, `/fakultas`, `/pmb`, `/akademik`) and authenticated administrative modules (`/admin/*`).
- **Internationalization (`i18n`):**
  - Uses locale-prefixed routing (`/id/...` and `/en/...`) with dictionary-based UI translations and database-level bilingual fields (`title` / `titleEn`, `content` / `contentEn`).
  - Implements graceful fallback to Indonesian whenever an English editorial translation is not yet populated, preventing blank UI states.
- **Media & Document Delivery:** Static promotional assets such as the official PMB PDF brochure are served with explicit cache-control headers (`no-store, must-revalidate`) so prospective students always download the latest revision rather than a stale browser cache.

---

## 2. Backend Architecture (Node.js API)

The backend exposes structured JSON endpoints in Node.js + TypeScript with centralized validation, authentication middleware, and consistent response envelopes.

### Sanitized API Surface

| Domain | Method & Sanitized Route | Responsibility |
| :--- | :--- | :--- |
| **Editorial** | `GET /api/news`, `GET /api/news/:slug` | Paginated news feed, category filtering, and SEO metadata resolution |
| **Academic** | `GET /api/faculties`, `GET /api/programs/:slug` | Faculty hierarchy, study program details, accreditation status, and curriculum |
| **Admissions (PMB)** | `POST /api/pmb/matchmaker` | Evaluates intake answers and returns ranked study programs + fee breakdown |
| **Documents** | `GET /api/brochure/latest`, `POST /api/admin/brochure` | Serves current brochure metadata and handles authenticated PDF replacement |
| **Analytics** | `GET /api/admin/analytics/summary` | Aggregates visitor counts and PMB funnel actions derived from server logs |
| **CMS Admin** | `POST/PUT/DELETE /api/admin/*` | Authenticated CRUD operations for news, agendas, faculties, and programs |

### Sanitized Request Handler Pattern (Pseudocode)

```ts
// Sanitized architectural pattern (non-proprietary pseudocode)
async function handleGetProgramBySlug(req: Request, slug: string): Promise<Response> {
  const sanitizedSlug = slug.trim().toLowerCase();
  const program = await repository.findProgramWithTuition(sanitizedSlug);

  if (!program) {
    return jsonResponse({ success: false, error: "Program not found" }, 404);
  }

  return jsonResponse({
    success: true,
    data: {
      id: program.id,
      name: program.localizedName,
      accreditation: program.accreditation,
      tuitionEstimate: program.tuitionSummary,
    },
  }, 200);
}
```

---

## 3. WordPress Content Migration & SEO Preservation

Migrating thousands of institutional news posts and academic pages from WordPress without losing years of Google Search authority was one of the highest-risk phases of the project.

### Migration Pipeline

1. **Content Extraction & Sanitization:**
   - Exported legacy WordPress posts, taxonomies, and media references.
   - Stripped proprietary WordPress shortcodes, inline plugin styles, and broken HTML tags while normalizing image paths and semantic headings (`<h1>`–`<h3>`).
2. **Deterministic URL Mapping:**
   - Generated a master inventory of all high-traffic and indexed WordPress URLs from Google Search Console and legacy XML sitemaps.
   - Mapped every legacy path (e.g., `/2024/05/legacy-post-slug/` or `/akademik/old-route/`) to its canonical destination in the new routing hierarchy (e.g., `/id/berita/legacy-post-slug`).
3. **Permanent `301` Redirect Layer:**
   - Implemented server-level and middleware-level `301 Moved Permanently` rules so both users and search engine crawlers seamlessly transfer link equity to the new URLs.
4. **Search Engine Continuity:**
   - Deployed dynamic `sitemap.xml`, `news-sitemap.xml`, `robots.txt`, canonical tags, and structured OpenGraph metadata immediately at cutover.
   - Monitored crawl errors in Google Search Console post-launch to eliminate residual `404` responses.

---

## 4. Security Architecture

Moving away from WordPress drastically reduced plugin-related risks, and was reinforced with defense-in-depth controls:

- **Transport & Header Hardening:** Enforced HTTPS with TLS/SSL and HSTS (`Strict-Transport-Security`), alongside `Content-Security-Policy`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, and strict `Referrer-Policy`.
- **Rate Limiting & Anti-Spam:** Applied request throttling on authentication, contact, and inquiry endpoints to mitigate brute-force login attempts and automated form spam.
- **Anti-Defacement & Upload Hygiene:**
  - Enforced strict server-side MIME type and extension validation on all CMS uploads.
  - Sanitized filenames to prevent path traversal and automatically converted uploaded raster images to optimized formats.
  - Isolated environment secrets (`.env`) with restricted filesystem permissions (`chmod 600`) outside version control and deployment archives.
- **Backup & Recovery:** Implemented scheduled database dumps and media backup routines stored separately from application runtime files to guarantee rapid recovery in any failure scenario.

---

## 5. Build, Deployment & Monitoring

### Deterministic Build Strategy
To avoid memory limits and native toolchain mismatches on production Linux hosting environments, production bundles are compiled deterministically prior to release:

1. Run TypeScript validation, asset compilation, and production bundling in a controlled build environment.
2. Package only the verified production artifacts and updated runtime files using POSIX-compliant archives (excluding `.env`, development caches, source maps, and production user uploads).
3. Extract, verify build integrity via an activation script, and perform a clean Node.js process restart.

### Environment & Monitoring
- **Environment Isolation:** Clear separation between local development config and production runtime variables (database URIs, auth secrets, external integration tokens).
- **Server-Log Analytics & Health Monitoring:** Production access and error logs are continuously monitored to track traffic spikes during peak admissions waves, detect anomalous `4xx`/`5xx` patterns early, and measure real-time visitor-to-PMB registration conversions.
