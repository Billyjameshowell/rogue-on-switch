# Product

<!-- impeccable:product-schema 1 -->

Facts below are inferred from `ROGUE-ON-SWITCH-PRD.md` and the shipping Astro site. The request was “make this site 1000x better. ready go,” which was taken as proceed-without-interview. Nothing here was confirmed in a live answer.

## Platform

web

## Users

Nintendo Switch owners looking for a run-based game. They arrive with a constraint already in mind: play style, budget, session length, difficulty, or whether a second player can join. Inferred.

## Product Purpose

Rogue On Switch is an independent editorial directory of roguelikes, roguelites, and clearly labeled run-based hybrids that run on Nintendo Switch (and, where a record says so, Nintendo Switch 2). It answers questions store listings leave open: who a game suits, how a run feels, what it costs in USD, and what to try next. Success, from the PRD: a first-time visitor can identify a suitable game within three interactions, and every indexable page is useful original guidance rather than store copy.

## Positioning

Find the next run by how it plays, what it costs, and whether someone else can join. Neighboring storefronts list games; this directory files them by playstyle, run length, price, and co-op, with Best for / Skip if on each title.

## Operating Context

Static, indexable pages. A visitor browses the homepage, then a genre, feature, collection, or editorial guide, then a game page. Prices, platform notes, and “last checked” dates are editorial facts tied to sources. The site is not a store and does not sell or launch games.

## Capabilities and Constraints

- Routes that must keep working: `/`, `/games/`, `/games/[slug]/`, `/best/[topic]/`, `/genre/[slug]/`, `/features/[slug]/`, `/collections/[slug]/`, plus `robots.txt`, sitemap, and `llms.txt`.
- Stack is Astro 7, content collections, and local data in `src/data/games.ts` and `src/content/games/`. Do not invent prices, co-op, run lengths, or performance claims.
- Do not imitate Nintendo branding or use Nintendo logos in the site identity. “Nintendo Switch” is descriptive only. Footer states the directory is independent and unaffiliated.
- Canonical origin in code is `https://switchroguelikes.com` unless `SITE` is set. Public name in the interface is Rogue On Switch.
- SEO already ships unique titles, descriptions, canonical URLs, breadcrumbs, and JSON-LD. Preserve them.
- Interactive client filters are out of scope; indexable hubs carry the filters.

## Brand Commitments

Name: Rogue On Switch. Voice: practical, candid, enthusiast-led. The PRD’s previous visual direction (dark charcoal field guide, pixel accents) is the incumbent look being replaced, not a binding identity. The independence disclaimer is binding.

## Evidence on Hand

- Game records and research markdown under `src/data/games.ts` and `src/content/games/`, including cover images referenced from those entries.
- Homepage art: `src/assets/pixel-dungeon-gate-roguelike-homepage.webp` and `src/assets/hades-underworld-feature-art.webp`.
- No testimonials, press quotes, or traffic numbers. Do not fabricate them.

## Product Principles

- Show the comparison (run length, price, playstyle, co-op) before the essay.
- Every recommendation names who it is for and who should skip it.
- Facts stay sourced; the design may change, the record may not.
- A visitor with one constraint (short run, couch co-op, under a price) reaches a list in one click.
- The directory stays obviously unofficial.

## Accessibility & Inclusion

No product-specific standard beyond a readable public website. Inferred requirement: text contrast, keyboard focus, and reduced motion for any new motion.
