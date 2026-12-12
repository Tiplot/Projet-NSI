# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: current students and their parents. They visit to access practical daily information — schedules, CDI (library) resources, meal services, school news, and staff contact. The site is their operational reference, not a marketing brochure.

## Product Purpose

A static, zero-dependency website that gives the Lycée Charles de Foucauld community reliable, fast access to essential daily information. Success means students and parents find what they need without friction — no broken links, no layout shifts on mobile, no missing content.

## Positioning

The only Parisian high school site that can credibly lead with verified academic excellence: #1 in the Paris rankings and consistent 100% bac pass rates across general and STMG streams. This proof point is the differentiator; everything else supports it.

## Operating Context

- Daily use on mobile and desktop by students checking timetables, parents checking meals/CDI, staff referencing contact info
- No CMS — content updates require editing HTML/CSS directly
- Deployed as static files; any static host works (GitHub Pages, Netlify, school server)
- Internet required for Google Fonts; offline fallback fonts defined in CSS
- External links to partner sites (CreC, UGSEL, Ambassadair, Parcoursup, Education Nationale) are fixed requirements

## Capabilities and Constraints

- **Stack:** Static HTML + CSS only. No framework, no build step, no JavaScript beyond the scroll-header helper. This is a deliberate constraint — keep it.
- **Language:** French only. No multilingual requirements.
- **Brand assets locked:** `Image_logo/logo_madone.jpg`, color `#232369` (deep blue), Google Fonts (loaded externally)
- **Partner logos locked:** Five institutional partners in footer (CreC IDF, UGSEL 75, Ambassadair, Parcoursup, Ministère de l'Éducation) — these cannot be removed or restyled
- **Structure:** Three pages — `Site.html` (home), `Presentation.html` (school detail), `admission-service.html` (empty placeholder for admissions/services)
- **Navigation:** Mega-menu with images on desktop; hamburger menu on mobile — both must keep working

## Brand Commitments

- Name: Lycée Charles de Foucauld — Groupe Scolaire La Madone
- Logo: `logo_madone.jpg` (used in header and footer)
- Color: `#232369` (deep blue) — used for headings, table accents, key UI
- Voice: Institutional, warm, confident — "excellence et bienveillance"
- Identity: Catholic private school under contract with the State, 18th arrondissement, established 1965

## Evidence on Hand

- Bac results table (2023–2025) for General and STMG streams — real data, must not be fabricated
- Le Parisien ranking article (linked) — external validation of #1 position
- Team photos, facility photos, event photos in `Image_logo/`
- Partner logos in `image-footer/`
- Google Fonts (requires internet connection)

## Product Principles

1. **Reliability over novelty** — static files that work everywhere beat features that break
2. **Mobile-first utility** — parents and students check this on phones; every page must be usable at 375px
3. **Truthful evidence** — rankings, results, photos are real; never invent testimonials or metrics
4. **Institutional continuity** — partner logos, brand color, school name are non-negotiable
5. **Zero maintenance burden** — no build, no deps, no CMS; a teacher can edit HTML if needed

## Accessibility & Inclusion

- French-language content for French-speaking community
- Semantic HTML structure (headings, landmarks, alt text on images)
- Color contrast on `#232369` against white meets WCAG AA for large text; verify on body copy
- Keyboard-navigable mega-menu and hamburger menu
- No motion-reduce violations (only scroll-triggered header shrink)