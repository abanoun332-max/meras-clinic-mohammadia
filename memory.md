# Project memory

## Product intent & audience

- Single-file `index.html` landing page (HTML + CSS + minimal JS) for عيادات مراس – فرع المحمدية, a medical/aesthetic clinic in Riyadh; deploy target is static hosting (Netlify).
- Audience: beauty/clinic clients in Riyadh; mobile-first with RTL layout (`dir="rtl"`) and Gulf Arabic copy (polite, confident, natural — not literal translations).
- Contact details in use: unified phone 920012415, WhatsApp/booking +966555077931, email Meras@merasmed.com, Google Maps link for the Al Mohammadiyyah branch.

## Brand personality & voice

- Upscale, calm, trustworthy medical-aesthetic tone; warm Khaleeji phrasing focused on beauty, skincare, and confidence.

## Visual design & UX direction

- Palette: deep emerald/teal green, crisp white, soft light gray, subtle gold accents.
- Typography: Cairo + IBM Plex Sans Arabic (Google Fonts); generous spacing, smooth scroll.
- Structure: header (text logo + gold "احجزي موعدك" CTA), hero with photo + emerald overlay and dual CTAs (WhatsApp primary, call secondary), trust/stats strip with count-up animation on scroll, 4-card services grid (laser, dermatology/skincare, body/MedSpa, cosmetic dentistry & surgery — each links to WhatsApp), location/booking section with Maps directions button, fixed floating WhatsApp button with pulse animation, footer with copyright + email.
- Mobile-first responsive; fade-in scroll animations; service cards double as WhatsApp inquiry links.

## Decisions, constraints & rationale

- Deliberately self-contained single HTML file for drop-in Netlify deployment.
- Branch hours not stated as fixed; copy directs users to confirm via WhatsApp pending verification.
- Stats shown as group-level highlights: +64 أطباء، +13 مركز، +397 ألف عميل سعيد.

## Open questions & assumptions

- Exact branch opening hours need verification before launch (currently deferred to WhatsApp confirmation).
- Hero uses a stock clinic photo; may want real branch imagery later.
- No analytics, SEO meta, or form backend yet — assume plain static hosting only.