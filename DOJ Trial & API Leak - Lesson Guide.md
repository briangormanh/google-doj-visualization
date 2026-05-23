# How Google Actually Ranks: DOJ Trial + API Leak

**Lesson guide for internal SEO training**

---

## Why this lesson exists

For 15+ years, SEOs operated on what Google said publicly about ranking. Then two things happened in quick succession that gave us the real story:

1. **The DOJ antitrust trial (late 2023)** — Google executives testified under oath about how Search actually works. Pandu Nayak (Google VP of Search) and others described systems, signals, and click-data usage that Google had publicly denied for years.
2. **The Google Content Warehouse API leak (May 2024)** — ~2,500 internal documents containing ~14,000 attribute names were accidentally pushed to GitHub. The documents named the actual systems and features used in ranking, confirming and extending what came out at trial.

Together, these are the closest thing to a leaked playbook we'll ever get. This lesson covers the systems, the features, the demotions, and what it means for how we work.

**The big mental shift:**
- **Old mental model:** "Add the right ranking factors and the page goes up."
- **Post-DOJ/leak mental model:** "Build something users actually want, earn site-level trust, and avoid demotion triggers. Real user engagement is the multiplier on everything else."

---

## How Google ranks (the architecture)

Ranking isn't one algorithm. It's a pipeline of systems that score, rank, then re-rank results before showing them to the user.

### Top-level signals

- **Q\* (Quality)** — A query-independent quality score. Roughly: how good is this page/site, regardless of what's being searched? Includes site-level trust and content quality.
- **P\* (Popularity)** — Popularity signals, driven heavily by user interaction data (NavBoost) and link signals.
- **T\* (Topicality)** — How well does the page match the query? Includes anchor text, body content, and click-through patterns.

These get combined and then handed to re-rankers.

### Core systems

| System | What it does |
|---|---|
| **Mustang** | Google's primary scoring/ranking/serving system. |
| **Ascorer** | The primary ranking algorithm that scores pages before any re-ranking. |
| **SuperRoot** | Orchestrates the ranking flow across systems. |
| **NavBoost** | Click-based re-ranker using ~13 months of user click data. One of Google's strongest signals. |
| **Glue** | Like NavBoost but for non-web SERP features (image packs, knowledge panels, etc.) — assembles the universal results page using user behavior. |
| **RankBrain** | ML system that helps Google interpret query intent, especially for novel queries. |
| **DeepRank** | Neural network (BERT-based) used later in the pipeline for fine-grained understanding. |
| **RankEmbed / RankEmbed BERT** | Embedding-based system that represents queries and documents as vectors for semantic matching. |
| **Tangram** | Assembles the final SERP layout. |
| **Twiddlers** | Re-ranking functions that adjust scores right before display (covered below). |

### The flow, simplified

1. **Retrieval** — Pull candidate documents from the index.
2. **Ascorer/Mustang** — Score and rank them using core signals.
3. **NavBoost + other re-rankers** — Adjust based on user behavior history.
4. **Twiddlers** — Apply boosts/demotions for specific situations.
5. **Tangram** — Assemble final SERP.

---

## Key features the leak revealed

These are actual attribute names from the leaked documentation. Knowing the *category* matters more than memorizing every name, but the names give us hard evidence of what Google tracks.

### Site-level features (sitewide signals)

| Feature | What it means |
|---|---|
| **siteAuthority** | A sitewide authority score. Google publicly denied this metric existed for years. Every page on the domain inherits some of it. |
| **siteFocusScore** | How topically focused the site is. A site that stays in one lane scores higher than one that sprawls. |
| **siteRadius** | How far individual pages drift from the site's core topic. Wide radius = topical sprawl = lower trust. |
| **hostAge** | How long the domain has been around. New sites get held back (the "sandbox" Google said didn't exist). |
| **smallPersonalSite** | A flag for small/personal sites. They get treated differently — and often demoted — unless they earn engagement. |
| **unauthoritativeNew** | A flag for new sites that haven't earned authority yet. |
| **predictedDefaultNsr / nsr** | Site-level neural quality scoring. NSR roughly = "Normalized Site Rank." |

**Teaching point:** Site-level trust compounds. A new page on a strong site outranks a better page on a weak site. Investing in *site-wide* signals (topical focus, brand-building, real audience engagement) lifts every page.

### Content-level features (page quality signals)

| Feature | What it means |
|---|---|
| **contentEffort** | An LLM-based estimate of how much effort went into the content. Likely the engine behind the Helpful Content System. Measures originality, depth, and human labor. |
| **OriginalContentScore** | How original the content is vs. recycled/derivative. |
| **pageQuality / pageQuality2** | Page-level quality scores. |
| **shortDocument** | A flag for documents below a certain length threshold — thin content. |
| **titlematchScore** | How well the title tag matches the query (yes, title tags still matter a lot). |
| **topicEmbedding / topicalEmbedding** | Vector representation of what the page is "about." |

**Teaching point:** Content effort is now algorithmically measured. Writing 500 words of thin AI slop won't cut it. Original research, expert sourcing, depth, and uniqueness are quantified.

### User-interaction features (the NavBoost layer)

| Feature | What it means |
|---|---|
| **goodClicks** | Clicks where the user appears satisfied (long dwell, no return to SERP). |
| **badClicks** | Pogo-stick clicks where the user bounces back to the SERP fast. |
| **lastLongestClicks** | The longest dwell click on a result — used as a satisfaction signal. |
| **chromeInTotal** | Chrome browser usage data, used at the site level. (Google denied using Chrome data for ranking.) |
| **clickAttribution** | Attribution of clicks to specific URLs/queries. |

**Teaching point:** Post-click experience directly feeds ranking. Page speed, intent match, design quality, and content readability aren't "soft" factors — they create the click data NavBoost feeds on.

### Author/E-E-A-T features

| Feature | What it means |
|---|---|
| **isAuthor** | A flag identifying author entities. |
| **authorVectors** | Vector representations of authors (for tracking expertise across the web). |

**Teaching point:** Author identity is structurally tracked. Bylines, author bios, and author entity-building (consistent presence across the web) feed into how Google understands E-E-A-T.

### Link features

| Feature | What it means |
|---|---|
| **sourceType** | Categorizes the source of a link (tier of the linking site). |
| **anchorMismatchDemotion** (see below) | Penalizes when anchor text doesn't match destination topic. |
| Various spam/trust link scores | Including signals tied to link velocity, link quality tiers, and disavow data. |

**Teaching point:** Not all links are equal. The source tier matters. Anchor text relevance matters. Velocity (spike patterns) gets flagged.

---

## Twiddlers (the re-ranking layer)

After Ascorer produces a base score, **Twiddlers** are functions that adjust the score right before the SERP is shown. They're modular — different Twiddlers can fire for different queries, intents, or contexts.

### Boost Twiddlers (push results up)

| Twiddler | What it does |
|---|---|
| **NavBoost** | Boosts based on click data (the biggest one). |
| **QualityBoost** | Boosts high-quality results based on quality signals. |
| **RealTimeBoost** | Boosts time-sensitive/breaking content. |
| **WebImageBoost** | Boosts results with relevant images. |
| **FreshnessTwiddler** | Boosts fresh content for queries with fresh intent. |

### How Twiddlers change SEO thinking

- **The algorithm isn't one thing.** A page can be technically excellent but get pushed down by a Twiddler if the query has freshness intent and the page is stale.
- **Different queries fire different Twiddlers.** Same page can rank #2 on Monday and #8 on Friday because Twiddler weights shifted.
- **You can't optimize for "the algorithm."** You optimize for the *intent* that triggers favorable Twiddlers.

---

## Demotion signals (what gets pushed down)

The leak revealed Google doesn't just rank up — it actively demotes. Knowing the demotions helps us avoid trigger conditions.

| Demotion | What triggers it |
|---|---|
| **anchorMismatchDemotion** | Anchor text of inbound links doesn't match the destination page's topic. Legacy of Penguin. |
| **exactMatchDomainDemotion** | Sites using a keyword-stuffed domain (like "best-cleveland-plumbers.com") to manipulate rankings. Implementation of the 2012 EMD update. |
| **navDemotion** | Users have poor navigation/UX on the destination — slow site, confusing layout, page doesn't deliver on the SERP promise. |
| **productReviewPDemotion** | Thin or unhelpful product reviews. Implementation of the Product Reviews Update. |
| **serpDemotion** | Pages that get low CTR on the SERP get demoted. |
| **locationDemotion** | Misaligned location signals. |
| **spamMuppetDemotion** | Spam classifier demotion (yes, that's what it's actually called). |

**Teaching point:** Half the game is avoiding demotion triggers. Over-optimized anchor text, thin product reviews, slow sites, mismatched location signals — these don't just fail to help, they actively hurt.

---

## The public denials that were contradicted

Worth knowing because clients and other SEOs often still believe Google's public statements. The leak proved:

| What Google said publicly | What the leak/trial showed |
|---|---|
| "We don't use click data for ranking." | NavBoost has used click data since ~2005. |
| "We don't have a domain authority metric." | `siteAuthority` is a real feature. |
| "There's no sandbox for new sites." | `hostAge`, `unauthoritativeNew`, and `smallPersonalSite` flags hold new sites back. |
| "We don't use Chrome data for ranking." | `chromeInTotal` is in the documentation. |
| "Subdomains are treated like main domains." | Site-level signals are computed and inherited at the host level. |
| "E-E-A-T isn't a ranking factor." | Author entities, author vectors, and quality signals are explicitly tracked. |

**Teaching point:** Trust Google's actions (algorithm updates, leaked docs) more than Google's words. Public statements are PR, not engineering documentation.

---

## What this changes about how we work

This is the "so what" — the practical implications for client work.

### 1. Real engagement is the multiplier
Everything is downstream of users actually liking the page. CTR, dwell time, journey completion, return visits — these feed NavBoost, which is one of the strongest signals. **Implication:** Optimize for the post-click experience, not just the rank.

### 2. Site-level trust compounds
A strong domain lifts every page on it. **Implication:** Topical focus, brand-building, removing thin/duplicate content, and clean site architecture aren't optional — they're force multipliers.

### 3. Content effort is measured
`contentEffort` is an LLM-graded score. Generic, thin, regurgitated content gets caught. **Implication:** Originality, expert sourcing, depth, and uniqueness aren't nice-to-haves.

### 4. Author identity matters structurally
`isAuthor` and `authorVectors` are tracked. **Implication:** Bylines, author bios, and consistent author presence across the web build entity strength.

### 5. New sites need to earn trust
The sandbox is real (it's just not called that). **Implication:** Set expectations honestly with new-domain clients. Brand-building and link acquisition unlock ranking capacity.

### 6. Demotions are real and avoidable
Anchor mismatch, EMD, thin reviews, slow sites — all explicit demotion triggers. **Implication:** Audit for demotion risks during every site review.

### 7. Twiddlers mean rankings move for non-content reasons
Freshness intent, query shifts, RealTimeBoost — rankings change without your page changing. **Implication:** Don't panic about a 2-position drop. Look for sustained patterns.

---

## Discussion questions for the lesson

Use these to test comprehension:

1. Why is NavBoost considered one of Google's most important signals? What does it actually measure?
2. What's the difference between Ascorer and Twiddlers? Why does the distinction matter for SEO?
3. If `siteAuthority` is real, what does that mean for how we approach a new section on an established client site vs. a brand-new domain?
4. Give an example of how `navDemotion` could affect a client. What would we do to avoid triggering it?
5. The `contentEffort` feature is LLM-graded. What does that mean for the content we produce? What does it mean for thin AI-generated content?
6. Why does the leak suggest that brand-building and PR aren't "nice-to-haves" for SEO?
7. What's one thing Google publicly said that the leak proved wrong, and how does that change how you'd advise a client?

---

## Sources

- DOJ v. Google trial transcripts and exhibits (2023-2025)
- Google Content Warehouse API leak documentation (May 2024)
- iPullRank analysis: Mike King's "Secrets from the Google Algorithm Leak"
- Hobo Web's ongoing analysis of leak documents
- Vizion Interactive's API revelation breakdown
- Kopp Online Marketing's ranking-relevant systems analysis
