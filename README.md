# PDFMaster — React SaaS Starter

Premium responsive PDF tools homepage built with React + Vite. Includes browser-side PDF workflows for Merge PDF, Split PDF (page ranges), Rotate PDF, JPG/PNG to PDF, and basic PDF save optimization. Other tools are clearly marked as planned/backend-dependent.

## Run locally

1. Install Node.js 20 or newer.
2. In this folder run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.
4. Run `npm run build` to create the production build in `dist/`.

## Current functionality

- Responsive premium homepage, tool search, mobile menu, pricing, FAQ and security sections.
- Merge PDF: combines multiple PDFs in selected order.
- Split PDF: extracts specified pages/ranges, e.g. `1, 3-5`.
- Rotate PDF: rotates all pages by 90 degrees.
- JPG/PNG to PDF: creates a PDF with one image per page.
- Compress PDF: re-saves with object streams; this is not equivalent to image recompression and may not reduce every file.
- Unlock PDF: only works with files that can be opened by the browser library; password-protected PDFs may not be supported.

## Production architecture recommended

- Frontend: React + Vite (or Next.js if server rendering and SEO landing pages are priorities).
- API: Node.js + Fastify/Express, authenticated upload endpoints, request limits and rate limiting.
- Processing workers: isolated containers using qpdf, Ghostscript, LibreOffice, PDFium/Poppler and OCR as needed. Do not run untrusted document processing in the main web process.
- Storage: private object storage with short-lived signed URLs and lifecycle deletion (e.g. 30–60 minutes after completion).
- Database: PostgreSQL for users, subscriptions, usage, jobs and audit events.
- Payments: Razorpay/Stripe subscription integration with server-side webhook verification.
- Ads: AdSense only after site approval; keep ads away from upload/download controls and never promise earnings.
- Monitoring: error tracking, worker queue metrics, abuse controls, malware scanning and backups.

## Before public launch

1. Replace placeholder email `hello@pdfmaster.example` with a real support address.
2. Implement and test privacy policy, terms, cookie notice and file deletion policy.
3. Add backend processing for Word conversions, OCR, true compression, password encryption, PDF editing and signatures.
4. Add server-side file validation, MIME sniffing, size/page limits, malware scanning and isolated workers.
5. Add accessibility testing, automated tests, analytics consent, sitemap, robots.txt, canonical URLs and unique SEO pages for each tool.
6. Configure domain, HTTPS, CDN, backups, logging and alerting.

**Important:** This is a frontend starter, not a fully production-ready iLovePDF replacement. Premium payments, accounts, AdSense and server-based conversion tools are not activated.
