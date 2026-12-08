# System Architecture — UNAIC Web Platform (15-Site Ecosystem)

> **Privacy Note:** This document outlines sanitized, high-level architectural concepts engineered for [universitasalirsyad.ac.id](https://universitasalirsyad.ac.id) and its 14 institutional subdomains. Internal routes, credentials, database schemas, and proprietary source code are intentionally omitted.  
> *Disclaimer: Code examples are sanitized pseudo-code for illustration only, not production code.*

---

## High-Level Platform Architecture

```mermaid
flowchart TB
    Client["Client Browser & Mobile\n(Prospective Students, Parents, Public)"]
    Admin["University Staff\n(CMS Editors & Admissions Team)"]

    subgraph Edge ["Edge & Security Layer"]
        TLS["HTTPS / TLS + HSTS"]
        RL["Rate Limiter & Security Headers\n(CSP, Anti-Spam, Hardening)"]
        Redir["301 Legacy URL Redirect Layer\n(WordPress SEO Preservation)"]
    end

    subgraph App ["Application Server (Node.js + React + TypeScript)"]
        FE["React + TypeScript Frontend\n(SSR, Responsive UI, i18n ID/EN)"]
        API["Node.js API Layer\n(Editorial, Academic, PMB, CMS)"]
        PMB["PMB Smart Matchmaker &\nTuition Simulator Engine"]
        LogPipe["Real-Time Server-Log\nAnalytics Collector"]
    end

    subgraph Data ["Data & Storage Layer"]
        DB[("Relational Database\n(Editorial, Academic & PMB Data)")]
        Assets["Static & Media Storage\n(WebP Assets, Cache-Busted PDFs)"]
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

## 1. Multi-Site Ecosystem Architecture (1 Main Site + 14 Subdomains)

Managing 15 institutional websites as a **Sole Developer & Head of Web Management** requires deliberate architectural prioritization rather than duplicating heavy features everywhere. The ecosystem uses a **Tiered Hub-and-Spoke Architecture**:

```mermaid
flowchart TB
    Main["Main University Hub (Full-Featured)\nuniversitasalirsyad.ac.id\nPMB Smart Matchmaker | AI News Studio | Analytics | Bilingual CMS"]

    subgraph Spokes ["14 Standardized Lightweight Subdomains (Same Modern Stack)"]
        Fac["3 Faculty Portals\nfikes | feb | fastek"]
        Prodi["9 Study Program Portals\nbisnisdigital | d3farmasi | d3keperawatan | fisioterapi\ninformatika | kewirausahaan | ners | s1kebidanan | s1keperawatan"]
        Units["2 Institutional Units\nlppm (backend) | ppkptunaic"]
    end

    GSC["Google Search Console\nAll 15 Properties Indexed & Monitored"]

    Main --> Fac
    Main --> Prodi
    Main --> Units
    Main -.-> GSC
    Spokes -.-> GSC
```

### Architectural Prioritization & Trade-Offs
- **Hub (Full-Featured Main Portal):** Concentrates complex, high-leverage capabilities—**PMB Smart Matchmaker**, **AI News Studio**, **Real-Time Server-Log Analytics**, and cross-institution admissions funnels—in one flagship application.
- **Spokes (14 Lightweight Standardized Subdomains):** Migrated from WordPress onto the same Node.js + React + TypeScript stack using a **lightweight standardized template** focused on consistent branding, clean SEO metadata, and rapid maintenance.
- **Isolated Blast Radius:** Each subdomain operates with isolated deployment and database boundaries, preventing an editorial or runtime issue on one unit portal from cascading across the university's main admissions portal.
- **Unified Search Indexing:** All 14 subdomains plus the main portal are verified, tracked, and actively maintained in Google Search Console.

---

## 2. Frontend Architecture (React + TypeScript)

*Component (sanitized): Public Institutional Views & Editorial Dashboard*

The client layer is built around strict TypeScript interfaces and reusable domain components to keep maintenance predictable across the ecosystem:

- **Modular Routing Separation:** Public institutional modules (news, faculties, admissions, academic resources) are cleanly separated from authenticated administrative modules.
- **Internationalization (`i18n`):**
  - Locale-prefixed routing (`ID` / `EN`) backed by dictionary UI translations and bilingual database fields.
  - Graceful fallback to Indonesian whenever an English editorial translation is not yet populated, preventing broken or empty UI states.
- **Cache-Controlled Document Delivery:** Frequently updated admissions documents (such as the official PMB PDF brochure) are served with explicit `no-store, no-cache, must-revalidate` headers so prospective students always download the newest revision rather than a stale browser cache.

---

## 3. Backend Architecture (Node.js API)

*Component (sanitized): Logical API Boundaries*

The backend exposes typed JSON endpoints in Node.js + TypeScript with centralized validation, role-based access enforcement, and consistent response envelopes. Exact internal route paths are omitted for security; logical service boundaries are summarized below:

| Logical Domain | Access Model | Responsibility |
| :--- | :--- | :--- |
| **Editorial Delivery** | Public (Read-Only) | Paginated news feeds, category filtering, and SEO metadata resolution |
| **Academic Catalog** | Public (Read-Only) | Faculty hierarchy, study program details, accreditation status, and curriculum |
| **Admissions Engine (PMB)** | Public (Rate-Limited) | Evaluates 3-step matchmaker inputs and computes itemized tuition simulations |
| **Document Service** | Public Read / Admin Write | Serves cache-controlled brochure files and handles authenticated PDF updates |
| **Log Analytics Service** | Authenticated Admin | Aggregates real-time visitor and PMB registration metrics from server logs |
| **Institutional CMS APIs** | Authenticated Admin (RBAC) | Role-protected CRUD operations for news, agendas, faculties, and study programs |

### Conceptual Approach (Sanitized Pseudo-Code)

```ts
// Illustrative pseudo-code only — renamed identifiers, not production code
async function handleProgramLookup(req: IncomingRequest, rawKey: string): Promise<HttpResponse> {
  const normalizedKey = rawKey.trim().toLowerCase();
  const record = await catalogStore.findActiveProgramSummary(normalizedKey);

  if (!record) {
    return buildJsonResponse({ ok: false, error: "Program not found" }, 404);
  }

  return buildJsonResponse(
    {
      ok: true,
      program: {
        key: record.key,
        displayTitle: record.localizedTitle,
        accreditationStatus: record.accreditation,
        estimatedTuition: record.tuitionOverview,
      },
    },
    200
  );
}
```

---

## 4. WordPress Content Migration & SEO Preservation

Migrating thousands of institutional news posts and academic pages from WordPress across the main portal and 14 subdomains without losing years of Google Search authority was one of the highest-risk phases of the project.

### Conceptual Migration Pipeline
1. **Content Extraction & Sanitization:** Exported legacy WordPress posts, taxonomies, and media references; stripped proprietary WordPress shortcodes, inline plugin styles, and malformed HTML while normalizing semantic headings.
2. **Deterministic URL Mapping:** Built a master inventory of indexed WordPress URLs from Google Search Console and legacy sitemaps, mapping historical paths to their new canonical destinations.
3. **Permanent `301` Redirect Layer:** Implemented server-level and middleware-level `301 Moved Permanently` rules so users and search crawlers cleanly transfer link equity without multi-hop redirect chains.
4. **Search Engine Continuity:** Deployed dynamic XML sitemaps, `robots.txt`, canonical tags, and structured OpenGraph metadata at cutover, followed by ongoing Google Search Console crawl monitoring to eliminate residual `404` responses.

---

## 5. Security Architecture

Moving off legacy WordPress eliminated third-party plugin vulnerabilities and was reinforced with defense-in-depth controls:

- **Transport & Header Hardening:** Enforced HTTPS with TLS/SSL and HSTS (`Strict-Transport-Security`), alongside `Content-Security-Policy`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, and strict `Referrer-Policy`.
- **Rate Limiting & Anti-Spam:** Applied per-IP throttling on authentication, public inquiry, and admissions endpoints to mitigate brute-force login attempts and automated spam.
- **Anti-Defacement & Upload Hygiene:**
  - Enforced server-side MIME type and extension checks on all CMS uploads.
  - Sanitized filenames to prevent path traversal and converted raster uploads into optimized WebP assets.
  - Isolated environment secrets with restricted filesystem permissions (`chmod 600`) excluded from version control and deployment archives.
- **Backup & Recovery:** Automated scheduled database dumps and media backups stored separately from live application files.

---

## 6. Build, Deployment & Monitoring

### Deterministic Build Strategy
To avoid memory limits and native toolchain mismatches on shared Linux hosting environments, production bundles are compiled deterministically prior to release:

1. Run TypeScript validation, asset compilation, and production bundling in a controlled build environment.
2. Package only verified production artifacts and updated runtime files using POSIX-compliant archives (excluding environment secrets, development caches, source maps, and live user uploads).
3. Extract, verify build integrity via an activation step, and perform a clean Node.js process restart.

### Environment & Monitoring
- **Environment Isolation:** Strict separation between local development configuration and production runtime secrets (`[REDACTED]`).
- **Server-Log Analytics & Health Monitoring:** Live access and error logs are continuously monitored to track traffic spikes during peak admissions waves, detect anomalous `4xx`/`5xx` patterns early, and measure visitor-to-PMB registration conversions in real time.
