# Free PDF API Checklist (Dec 25)

Before a free PDF-generation or document-conversion API tier renders invoices or reports, verify:

- [ ] **Cap math** — documents/month vs pages/document vs concurrent renders; retries/test renders
- [ ] **HTML/CSS fidelity** — flexbox/grid, web fonts, page breaks, print CSS
- [ ] **Page control** — size, margins, headers/footers, page numbers, landscape
- [ ] **Assets/fonts** — slow or private asset URLs
- [ ] **Async flow** — timeouts, status polling, signed webhooks
- [ ] **Output** — file-size limits, storage retention, expiring download links
- [ ] **Privacy** — personal data: retention, region, deletion
- [ ] **Quota end** — fail cleanly vs watermark vs auto-bill; keep a local fallback

Free tiers change — verify limits on the provider pricing page.

Daily checklists: https://t.me/day_method
