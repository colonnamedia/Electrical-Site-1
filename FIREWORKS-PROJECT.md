# FIREWORKS PROJECT HANDOFF

## Project

- Storefront name: Keystone Current Electric — Electrical Contractor Website
- Industry: Residential and commercial electrical contractor
- Market scaffold: Pittsburgh and South Hills, Pennsylvania
- Repository: `https://github.com/colonnamedia/Electrical-Site-1`
- Preview: `https://electrical-site-1.vercel.app/`
- Status: fictional reusable demo; noindex; no live lead delivery or emergency availability

## Pages and reusable sections

- Home, Services, Electrical Repairs, Panel Upgrades, Lighting & EV Charging, Service Areas, Request Service.
- Reusable hero, verified-trust strip, residential/commercial routes, service cards, safe urgent guidance, coverage module, CTA band, detailed intake, and demo disclosures.
- Original generated hero: professional electrician safely inspecting a closed residential panel; optimized as `assets/electrical-hero.webp` and used in the storefront crop `assets/electrical-storefront-preview.webp`.

## Form and CTA

- Primary CTA: Request Service / Request a Call.
- Fields: first name, last name, email, phone, service type, property type, street or community, ZIP, issue/project description, preferred timing, preferred contact, and optional access/operating notes.
- Local browser validation only. The demo does not send, store, monitor, schedule, upload documents, confirm bookings, dispatch, or take payment.
- Safety guidance tells visitors to move away and call 911 or the responsible utility for immediate danger; it does not instruct hazardous repairs or promise emergency response.

## Integrations

- Current: none. Static Vercel site only; no database, auth, payments, form provider, scheduling, CRM, email, call tracking, maps, or uploads.
- Supported after scope: approved email/form provider, CRM or dispatch routing, scheduling, call tracking, analytics, secure photo intake, or payment for approved products.
- Every provider is client-specific. Require credentials in hosting environment variables, privacy and consent language, spam controls, retention decisions, and complete end-to-end testing before activation.

## Client inputs required

- Legal business name, logo, verified phone/email/address, business hours, license/registration/insurance wording, actual residential and commercial services, service boundaries, emergency or after-hours availability, permits/inspection approach, brands, warranties, financing, reviews with sources and consent, real photos with permission, privacy terms, form destination, and analytics preferences.

## Pricing rationale

- Recommended build: **$1,499**. Seven custom pages, original hero art, two customer routes, structured local SEO, service detail templates, safety-conscious urgent flow, responsive navigation, and detailed intake exceed the $999 minimum.
- Hosting is separate and not discounted: **Standard $499/year** primary or **$59.99/month**. Small Business $299/year or $39.99/month and Advanced from $899/year or $99.99/month remain available when scope fits.
- Domain: **$20/year**, separate and not discounted.
- Annual hosting is the primary storefront selection.

## Optional priced add-ons

- Form-to-email setup with spam/privacy configuration: from $199, provider fees separate.
- CRM or dispatch routing: from $399, based on provider/API scope.
- Scheduling integration: from $349, based on workflow and provider.
- Call tracking: from $199 setup, usage/provider fees separate.
- Secure photo intake: from $299, storage/privacy/provider scope required.
- Additional unique service or location page: from $175 each when supported by real content.
- Video hero upgrade: from $349 with licensed or client-provided footage.
- No discount applies to hosting, domains, provider fees, or integrations.

## SEO and demo schema

- Unique titles/descriptions, canonical URLs, semantic headings, internal links, Open Graph/Twitter images, sitemap, and JSON-LD for WebPage, ItemList, Service, ContactPage, and a clearly fictional Electrician entity.
- Keep `noindex, nofollow` and `robots.txt` blocking until every client fact, destination URL, schema property, and public claim is approved.
- Build legitimate service-area content from actual coverage and local proof; do not create duplicate doorway pages.

## Verification

- Run `npm run check` and `npm run build`.
- Verify all seven clean URLs, desktop and mobile navigation, hero crop, storefront image, local form validation and no-send message, visible sample disclosures, provider gates, preview link, checkout build price, annual-primary hosting options, monthly alternatives, and $20/year domain before marking ready.

## Future design variants

- Commercial facilities / industrial navy variant.
- Warm residential renovation variant.
- EV-first clean-energy variant.
- Premium architectural-lighting variant.

## Commits and verified results

- Template build: `a1d4fefd4c9bd48a08900a10db8164acbbe10ea0`; Vercel output configuration: `2f8e41eacb43728048146a319425cebc77b70f5a`.
- FireWorks storefront: seed `583c49ce4120775635678bcb12b611abb6a38c9f`; category `c651da113ae1aa63e3a8bf964ffee94c55643ac4`; pricing test `ceacfb057b41e5e4fec1aff026b62e55a377c840`.
- `npm run check`: passed all seven HTML pages, navigation targets, required form fields, safety copy, no-send disclosure, provider gate, metadata, and local assets.
- `npm run build`: passed; static `dist/` output generated and deployed.
- Public HTTP verification: all seven routes and both WebP assets returned 200 from `https://electrical-site-1.vercel.app/`.
- Visual verification: live desktop hero, navigation, generated electrician image, urgent issue card, CTA hierarchy, and legibility passed. Responsive CSS includes mobile navigation and stacked hero/form layouts; source checks passed mobile breakpoint coverage.
- Live form verification: a complete sample request produced the local-only success state and explicitly confirmed that nothing was sent, stored, scheduled, uploaded, or paid.


## Homepage image audit — October 19, 2026

Added three distinct supporting stock photographs to the homepage, with responsive layout, descriptive alt text, explicit dimensions, lazy loading and local optimized WebP assets. Existing hero imagery remains. Source and license references are in `PHOTO-SOURCES.md`. Standing rule: every homepage should contain four to five distinct, relevant photographs; repeated hero crops and logos do not count.

## November 7, 2026 editorial source audit

The homepage now shows its full-width panel-inspection photograph before concise hero copy and the primary service-request CTA, with the urgent safety preview and local-only form in a separate section. The repeated three-photo gallery is replaced by varied assessment, planning and documentation chapters plus an honestly labeled sample case-study slot. Four distinct relevant local photos have descriptive alt text and accurate intrinsic dimensions; supporting photos are lazy loaded. The mobile crop keeps the subject in view, but browser visual verification is still required.

`npm run build` copies seven complete static public pages and a real 404 file, and generates the sitemap from the same route inventory used by `npm run check`. The demo remains noindex. The seven-page source check passed route metadata, structure and JSON-LD; additional source checks passed image paths/dimensions, navigation text, local-only form code, four unique photos, sitemap and 404 outputs. Production direct routes, unknown-route HTTP 404, menu/form interactions and desktop/mobile visual checks remain outstanding until this revision is deployed.

## Current stock hero — 2026-12-29

Replaced the earlier generated hero artwork with locally stored Pexels photograph 32497160 (`assets/electrical-hero.webp`). It is illustrative stock, not a team member, client project, credential or endorsement. Source and license are recorded in `PHOTO-SOURCES.md`. Desktop and mobile crop verification is required on the deployed URL.
