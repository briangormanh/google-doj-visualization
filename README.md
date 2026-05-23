# How Google Actually Ranks — DOJ Trial & API Leak

A visual training resource explaining what we learned about Google's ranking system from:

1. **The U.S. v. Google antitrust trial** (2023–2025) — testimony from Google executives under oath
2. **The Google Content Warehouse API leak** (May 2024) — ~2,500 internal documents accidentally pushed to GitHub revealing ~14,000 attribute names

Created as internal SEO training material for Sixth City Marketing.

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | **Main visual.** A walkthrough following one specific page (a Cleveland plumbing service page) through 11 stages of Google's ranking pipeline — from discovery to click, plus the NavBoost feedback loop. Served at the root URL when GitHub Pages is enabled. |
| `DOJ Trial & API Leak - Visual.html` | Editorial reference infographic covering the full ranking architecture, named systems, leaked features, boost/demote twiddlers, and public-denial vs. revealed-reality. |
| `DOJ Trial & API Leak - Page Journey.pdf` | PDF export of the main visual, suitable for sharing in Drive or printing. |
| `DOJ Trial & API Leak - Lesson Guide.md` | Markdown source for the full teaching guide covering systems, features, twiddlers, demotions, public denials, and discussion questions. |
| `DOJ Trial & API Leak - Lesson Guide.docx` | Word-formatted version of the lesson guide for sharing. |

## Concepts covered

- **The pipeline** — Mustang, Ascorer, NavBoost, Glue, RankBrain, DeepRank, RankEmbed, Tangram, Twiddlers
- **Top-level signals** — Q* (Quality), P* (Popularity), T* (Topicality), plus the ABC signals (Anchors, Body, Clicks)
- **Site-level features** — `siteAuthority`, `siteFocusScore`, `siteRadius`, `hostAge`, `smallPersonalSite`, `unauthoritativeNew`, NSR
- **Content quality features** — `contentEffort` (LLM-graded), `OriginalContentScore`, `pageQuality`, `shortDocument`, `titlematchScore`, `topicEmbedding`
- **User interaction features** — `goodClicks`, `badClicks`, `lastLongestClicks`, `chromeInTotal`
- **Author / E-E-A-T features** — `isAuthor`, `authorVectors`
- **Boost Twiddlers** — NavBoost, QualityBoost, RealTimeBoost, WebImageBoost, FreshnessTwiddler
- **Demotion signals** — `anchorMismatchDemotion`, `exactMatchDomainDemotion`, `navDemotion`, `productReviewPDemotion`, `serpDemotion`, `locationDemotion`, `spamMuppetDemotion`
- **The feedback loop** — how NavBoost ingests user behavior and shapes future rankings

## Sources

- DOJ v. Google trial transcripts and exhibits (2023–2025)
- Google Content Warehouse API leak documentation (May 2024)
- Mike King / iPullRank — technical analysis of the API leak
- Hobo Web — ongoing leak documentation and Google updates mapping
- Vizion Interactive, Kopp Online Marketing, Mojo Dojo — supplementary analysis
