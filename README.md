# Nadia Overseas Consultants

A multilingual overseas recruitment platform, candidate application portal, and custom operations dashboard built to connect skilled Indian workers with verified employers across Dubai and the Gulf.

**Live Demo:** [https://nadiaoverseas.com](https://nadiaoverseas.com)

![Nadia Overseas Consultants Homepage](./screenshots/home-desktop.png)

> **Note:** Source code is private. Demo data is shown in screenshots.

---

## Overview

### The Client
**Nadia Overseas Consultants** is an international manpower consultancy based in India and Dubai (UAE) that recruits skilled construction, MEP, driving, hospitality, and facility-management professionals for employers across the GCC region.

### The Business Problem
Blue-collar and technical candidates searching for overseas jobs often face confusing websites, language barriers, unverified agents, and slow paper-based application processes. At the same time, recruitment coordinators struggle with scattered WhatsApp messages, missing CVs, and manual follow-ups when tracking candidate applications and employer manpower demands.

### The Solution
I designed and built a fast, mobile-first web platform and private management portal tailored specifically for overseas recruitment:
- **Accessible in 3 Languages:** Job seekers can browse openings, read requirements, and apply comfortably in **English**, **Hindi**, or **Urdu** (with full Right-to-Left layout support).
- **Direct Digital Pipeline:** Candidates submit structured trade profiles and upload their CV/documents online, while Gulf employers submit bulk manpower requisitions in under two minutes.
- **Unified Operations Dashboard:** Staff manage live job openings, review incoming leads with timestamps and downloadable CVs, publish announcements, and export records for interviews—all in one place.

---

## Key Features

- **Multilingual & RTL Experience (EN / HI / UR):** Automatic locale routing and translated navigation, job cards, forms, and legal pages so workers and families can read terms clearly in their preferred language.
- **Dubai & Gulf Job Discovery:** Dedicated Dubai category hub plus a filterable job directory by country, trade, and salary range, complete with shift hours, contract length, and accommodation/food/ticket benefits.
- **Frictionless Candidate Applications:** Guided application form with client- and server-side validation, spam protection, and secure CV/passport/photo file uploads stored for authorized staff review.
- **B2B Employer & Partner Portals:** Dedicated intake flows for international companies requesting Indian workforce batches and partner agencies registering for trade-test collaboration.
- **AI Virtual Counselor (`Nadia AI`):** Built-in multilingual chat assistant powered by Google Gemini to answer candidate questions on available trades, visa steps, and office support around the clock.
- **Mobile-First Conversion Bar:** Thumb-friendly sticky mobile action bar giving job seekers one-tap access to **Apply Now** and **WhatsApp** from any page.
- **Protected Management CMS & Lead CRM:** Two-factor (email OTP) authenticated dashboard for posting and editing job vacancies, reviewing candidate applications and uploaded documents, exporting CSV reports, and updating announcements, FAQs, reels, and fraud alerts.
- **Search Engine Ready (Technical SEO):** Server-rendered pages with per-page canonical URLs, `hreflang` alternates (`en`, `hi`, `ur`), Open Graph social previews, structured `JobPosting` schema, and a dynamic XML sitemap.

---

## Screenshots Gallery

### 1. Home & Trust Overview (Desktop)
![Nadia Overseas Desktop Homepage](./screenshots/home-desktop.png)
*Clean above-the-fold hero showcasing regional coverage, quick application buttons, key credibility highlights, and the integrated AI counselor.*

### 2. Full Urdu Right-to-Left (RTL) Localization
![Urdu RTL Homepage View](./screenshots/multilingual-urdu.png)
*Complete Urdu translation with mirrored Right-to-Left layout across the navigation bar, hero section, stats, and call-to-action controls.*

### 3. Category-Wise Dubai Jobs Hub
![Dubai Jobs by Category](./screenshots/dubai-jobs-hub.png)
*Structured breakdown of high-demand Dubai trades showing clear salary ranges, duty hours, education notes, and seat counts.*

### 4. Filterable Gulf Jobs Directory
![Filterable Gulf Jobs Directory](./screenshots/jobs-directory.png)
*Multi-filter job search allowing candidates to narrow verified GCC openings by country, trade category, salary bracket, or employer.*

### 5. Candidate Application & CV Upload Form
![Candidate Online Application Form](./screenshots/candidate-apply-form.png)
*Simple candidate intake form collecting trade, experience, passport status, consent, and optional CV/biodata attachments.*

### 6. Employer Manpower Requisition Portal
![Gulf Employer Requisition Form](./screenshots/employer-requisition-form.png)
*B2B hiring request portal enabling international employers to specify worker counts, required trades, benefits, and project timelines.*

### 7. Mobile Experience with Sticky Quick-Apply Bar
![Mobile Responsive View](./screenshots/mobile-home.png)
*Optimized mobile layout designed for smartphone visitors, featuring a persistent bottom bar for instant online applications or WhatsApp outreach.*

### 8. Staff Overview Dashboard (Demo / Empty Local Store)
![Staff Overview Dashboard](./screenshots/admin-dashboard.png)
*Private management dashboard centralizing candidate counters, open vacancies, employer requests, CMS shortcuts, and recent activity tracking.*

### 9. Job Vacancies Management CMS (Sample Catalog)
![Jobs Management CMS](./screenshots/admin-jobs-cms.png)
*Internal vacancy manager allowing staff to search listings by country or status, create new postings, and display employer names and benefits.*

### 10. Candidate Pipeline View (Demo / Empty Local Store)
![Candidate Applications Pipeline](./screenshots/admin-applications.png)
*Protected applicant review workspace with trade/status filters, timestamped submissions, document inspection, and CSV export.*

---

## Tech Stack

- **Frontend & Full-Stack Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Styling & UI Icons:** Tailwind CSS, Lucide React
- **Internationalization:** `next-intl` (English, Hindi, and Urdu with RTL support)
- **Forms & Validation:** React Hook Form, Zod, and custom server-side input & file sanitization
- **Edge Hosting & Storage:** Cloudflare Workers (`@opennextjs/cloudflare`, Wrangler) and Cloudflare KV (job listings, leads, and uploaded candidate files)
- **CMS & Notifications:** Firebase Firestore REST integration, Nodemailer (SMTP alerts & 2FA OTP delivery)
- **AI Assistant:** Google Gemini API (`gemini-2.5-flash` / fallback model chain)

---

## My Role & What I Delivered

Working end-to-end as the solo full-stack developer and technical architect, I delivered:
1. **Product UX & Responsive Interface:** Built the public website, trade-category landing pages, multi-language switcher, and mobile conversion flows from scratch.
2. **Backend APIs & Document Handling:** Engineered validated form submission endpoints, rate-limited APIs, secure file validation, and authenticated document retrieval.
3. **Private Staff Portal & CMS:** Built the two-factor protected operations dashboard covering vacancy management, candidate/employer/inquiry pipelines, CSV export, and dynamic content controls.
4. **Edge Deployment & SEO Architecture:** Configured Cloudflare Workers deployment via OpenNext, fixed multilingual canonicals and `hreflang` tags, and set up dynamic sitemaps and structured data.

---

## Challenges & How I Solved Them

- **Challenge 1: Keeping pages fast and SEO-friendly across 3 languages (including RTL Urdu)**
  - *Solution:* Implemented a shared server-side metadata helper with per-locale self-referencing canonicals, `hreflang` alternates, and dynamic XML sitemap generation while separating client-only form components behind server-rendered layouts.
- **Challenge 2: Securing candidate document uploads on edge infrastructure**
  - *Solution:* Added strict file extension, double-extension, MIME-type, and file-size checks before writing candidate CVs and documents to private Cloudflare KV storage, served exclusively through authenticated staff endpoints.
- **Challenge 3: Protecting staff operations without sacrificing deployment portability**
  - *Solution:* Built stateless HMAC-SHA256 session cookies combined with email-delivered 6-digit OTP verification, per-IP rate limiting, honeypot fields, and crawler-blocking response headers.

---

## Contact

Built by **Rukh Nabeel** — **Alt+Delever**  
Website: [https://altdelever.store](https://altdelever.store)

---

*Note: Source code is private. Demo data is shown in screenshots.*
