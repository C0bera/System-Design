# Individual Work: Smart Price Finder - Design Documents

Scope: the individual work uses the Lab 6 method with an own theme. Section 1 is the whole-system design document and Section 2 is the feature design document for product matching. The Lab 6 brief asks for `SYSTEM-DESIGN.md`, but the presentation rules require one `README.md`, so both documents are in this file.

---

## 1. Whole-system design document

### 1.1 Problem and scope

A shopper in Chișinău who wants to buy a product must visit or open the site of each grocery chain to know where the product is cheapest. Prices change often, and the same product has a different name in each chain. **Smart Price Finder must show, for a typed product name, the best offers in stores near the shopper, with the price time of each offer, and must never show a price that the store did not confirm.**

**Product promise:**

> **Smart Price Finder** helps a **shopper in Chișinău** **find the cheapest good-quality offer for a product in the stores near them**, so that **they spend less without a check of each store**.

| Item | Statement |
| ---- | --------- |
| Actor | Shopper: types a product name, reads ranked offers, rates products after a purchase |
| Actor | Catalog Curator: a staff member who confirms or corrects product matches |
| External system | Partner Store Chain: publishes a price feed with its stores, items, prices, promotions, and stock state |
| External system | Identity Provider: signs the Shopper and the Catalog Curator in and issues the access token |
| Goal 1 | Find the offers for a typed product name in the stores within a selected radius |
| Goal 2 | Rank the offers by price per unit, distance, and product rating |
| Goal 3 | Show one product once, with the offers of all chains that sell it (Section 2) |
| Non-goal | Online orders, delivery, or payments |
| Non-goal | Price history, price alerts, or shopping lists |
| Non-goal | Stores outside Chișinău, or chains without a partner feed |
| Constraint | Prices come only from partner feeds; no scraping of store websites |
| Constraint | Prices in MDL; product names in Romanian or Russian |
| Constraint | The app does not keep the Shopper location after the search response |

### 1.2 Functional requirements

#### MUST

- Find products by name in Romanian or Russian, with or without diacritics.
- Show only offers from stores within the selected radius (1, 3, or 5 km; default 3 km) of the Shopper location.
- Show for each offer: product, store, distance, price, price per unit, price time, and rating or "Not enough ratings."
- Show a promotion price only between its start time and end time from the feed.
- Rank the offers by the score below.
- Keep one rating per signed-in Shopper per Product; a new rating replaces the old one.

**Ranking score.** For each offer `o` in the result set `R` of one search:

```text
price_score    = lowest unit price in R with the same unit as o / unit price of o
distance_score = 1 - (distance of o / selected radius)
rating_score   = (average rating - 1) / 4, or 0.5 if the Product has fewer than 5 ratings
score          = (0.6 x price_score) + (0.25 x distance_score) + (0.15 x rating_score)
```

Example: search "lapte 2.5%", radius 3 km. Brands and stores are placeholders.

| Offer | Store, distance | Price | Unit price | Rating | price_score | distance_score | rating_score | score |
| ----- | --------------- | ----- | ---------- | ------ | ----------- | -------------- | ------------ | ----- |
| O1: Brand A milk 2.5%, 1 L | Store 1, 0.8 km | 19.90 MDL | 19.90 MDL/L | 4.6 (32) | 18.50 / 19.90 = 0.92965 -> 0.930 | 1 - (0.8 / 3) = 0.73333 -> 0.733 | (4.6 - 1) / 4 = 0.900 | 0.87612 -> 0.876 |
| O2: Brand A milk 2.5%, 1 L | Store 2, 2.4 km | 18.50 MDL | 18.50 MDL/L | 4.6 (32) | 18.50 / 18.50 = 1.000 | 1 - (2.4 / 3) = 0.200 | 0.900 | 0.785 |
| O3: Brand B milk 2.5%, 0.9 L | Store 1, 0.8 km | 17.10 MDL | 17.10 / 0.9 = 19.00 MDL/L | 3.8 (12) | 18.50 / 19.00 = 0.97368 -> 0.974 | 0.73333 -> 0.733 | (3.8 - 1) / 4 = 0.700 | 0.87254 -> 0.873 |

Order: O1, O3, O2. O2 has the lowest price but is 2.4 km away. O1 and O2 are the same Product in two chains; Section 2 makes that link.

#### SHOULD

- If the Shopper denies the location permission, let the Shopper select one of the five Chișinău sectors (Botanica, Buiucani, Centru, Ciocana, Râșcani). The distance then starts at the sector center.

#### MUST NOT

- Show an offer whose price time is more than 36 hours old.
- Show offers of two different Products as one Product.
- Accept a price from any source other than a partner feed.
- Keep the Shopper location after the search response.

### 1.3 Quality and workload

```text
searches per day  = daily Shoppers x searches per Shopper
                  = 10,000 x 4
                  = 40,000 searches/day

peak-hour rate    = (searches per day x peak-hour share) / 3,600 s
                  = (40,000 x 0.15) / 3,600 s
                  = 6,000 / 3,600 s
                  = 1.6667 -> 1.67 searches/s

peak burst        = peak-hour rate x burst factor
                  = 1.6667 x 3
                  = 5.00 searches/s

design load       = peak burst x 2 (margin)
                  = 10 searches/s

availability time = 30 days x 16 h x 60 min
                  = 28,800 min
downtime budget   = 28,800 min x (1 - 0.995)
                  = 144 min
```

| Target | Measure and target | Operating condition |
| ------ | ------------------ | ------------------- |
| LAT-1 | Search p95 latency <= 1.5 s, measured on the Client | Up to 10 searches/s, over 30 days |
| Availability | 99.5% of minutes from 07:00 to 23:00 are usable; downtime budget 144 min | One external check per minute gets a correct search within 3 s; 30 days |
| FRESH-1 | 100% of shown offers have a price time at most 36 hours old | Any search; price age = search time - feed price time |
| PROMO-1 | 100% of shown promotion prices are inside their start and end time | Any search |
| MATCH-1 | At most 1% wrong automatic product links (Section 2.3) | Weekly sample of 200 automatic links |

| Assumption | Source | Status |
| ---------- | ------ | ------ |
| 10,000 daily Shoppers, 4 searches each, 15% in the peak hour, burst factor 3 | Own estimate for a first city | Demand not measured |
| 4 partner chains, 120 stores, about 8,000 items per store: 120 x 8,000 = 960,000 offers | Own estimate | No partner signed |
| Each partner publishes a full feed at least once per day | Planned partner contract | Not agreed |
| The ranking weights 0.6, 0.25, 0.15 match what Shoppers mean by "best" | Product owner decision | Not tested with Shoppers |

### 1.4 Architecture

**System View**

```mermaid
flowchart LR
    shopper["Shopper<br/>[Person]"]
    curator["Catalog Curator<br/>[Person]"]
    finder["Smart Price Finder<br/>[Software System]<br/>Finds and ranks offers for a product in nearby stores"]
    chain["Partner Store Chain<br/>[External System]"]
    identity["Identity Provider<br/>[External System]"]

    shopper -->|"Searches products, reads ranked offers, rates products"| finder
    curator -->|"Confirms and corrects product matches"| finder
    shopper -->|"Signs in and gets an access token"| identity
    curator -->|"Signs in and gets an access token"| identity
    finder -->|"Reads the public keys that verify access tokens"| identity
    finder -->|"Downloads the price feed with partner credentials"| chain
```

**Container View (overview)**

```mermaid
flowchart LR
    shopper["Shopper<br/>[Person]"]
    curator["Catalog Curator<br/>[Person]"]
    chain["Partner Store Chain<br/>[External System]"]
    identity["Identity Provider<br/>[External System]"]

    subgraph finder["Smart Price Finder"]
        mobile["Mobile App"]
        console["Curator Console<br/>Web app"]
        lb["Load Balancer"]
        api["API Application<br/>2 ready instances"]
        importer["Feed Importer<br/>with Product Matcher"]
        db[("Catalog Database<br/>PostgreSQL, full-text and geo search")]

        mobile -->|"Sends searches and ratings"| lb
        console -->|"Sends match decisions with the access token"| lb
        lb -->|"Selects a ready instance"| api
        api -->|"Searches offers, writes ratings and match decisions"| db
        importer -->|"Writes stores, items, offers, product links, and import records"| db
    end

    shopper -->|"Searches, rates"| mobile
    curator -->|"Reviews matches"| console
    mobile -->|"Signs the Shopper in"| identity
    console -->|"Signs the Curator in"| identity
    api -->|"Reads token public keys"| identity
    importer -->|"Downloads the feed with partner credentials"| chain
```

| Container | Responsibility |
| --------- | -------------- |
| Mobile App | Sends the search with the current location, shows ranked offers, sends ratings |
| Curator Console | Shows the review queue and reports; sends link, unlink, and block decisions |
| Load Balancer | Sends each request to a ready API instance |
| API Application | Verifies the token, runs the search and the score, applies FRESH-1 and PROMO-1, writes ratings and match decisions; does not log the location |
| Feed Importer | Downloads and validates each feed, writes offers, and runs the Product Matcher on new or changed items; the only holder of the partner credentials |
| Catalog Database | Keeps stores, Products, store items, offers, ratings, match decisions, and import records |

| Important state | Record that settles the state | Does not settle the state |
| --------------- | ----------------------------- | ------------------------- |
| The price of an offer | `Offer` (`price`, `promo_price`, `promo_start`, `promo_end`, `feed_time`) | The feed file, the Mobile App screen |
| Which items are the same Product | `StoreItem.product_id` and `MatchDecision` | The matcher score in Importer memory |
| A Shopper rating | `Rating`, unique on (`user_id`, `product_id`) | The Mobile App screen |
| Outcome of an import | `FeedImport` (`chain_id`, `feed_version`, `status`) | Importer memory |

### 1.5 Main flow and failures

Journey: search "lapte 2.5%", open the first offer, rate the Product after the purchase.

```mermaid
sequenceDiagram
    actor Shopper
    participant Identity as Identity Provider
    participant Finder as Smart Price Finder
    participant Chain as Partner Store Chain

    Note over Finder,Chain: Every 1 h, if a new feed version exists
    Finder->>Chain: Download price feed
    Chain-->>Finder: Stores, items, prices, promotions
    Finder->>Finder: Validate, save offers, match new items to Products

    Shopper->>Finder: Search "lapte 2.5%", location, radius 3 km
    Finder-->>Shopper: Ranked offers with price time and distance
    Shopper->>Finder: Open offer O1
    Finder-->>Shopper: Product, store, price, unit price, rating
    Shopper->>Identity: Sign in
    Identity-->>Shopper: Access token
    Shopper->>Finder: Rate the Product 5 stars
    Finder->>Finder: Save the rating for the token owner
    Finder-->>Shopper: Rating saved
```

**Success point:** for the search, the Shopper sees the ranked offers with their price times. For the rating, the Catalog Database confirms the `Rating` row. Before that point the Mobile App does not show "Rating saved."

**Dependency failure: one Partner Store Chain publishes no feed for 2 days.** The search continues with the stored offers. The offers of that chain stay in the results with their price time until the price age reaches 36 hours. After that time they are not shown, and the result shows "Prices from Chain X are not available now." The offers of the other chains are ranked as usual. The ratings and the matches do not change.

### 1.6 Solutions and decision

| Solution | Approach | Benefit | Cost or risk | Requirement fit |
| -------- | -------- | ------- | ------------ | --------------- |
| A. Separate search engine | The Catalog Database keeps the records. An Indexer copies Products and offers into a search engine (for example OpenSearch). The API Application searches only the search engine. | Better text relevance and typo tolerance. The search engine scales separately from the database. | A second store to deploy, monitor, and keep in step. A curator correction or a new price shows in search only after the Indexer copies it. Two places to check when a result is wrong. | LAT-1: yes. FRESH-1 and MATCH-1: depend on the index lag, which needs its own target and alert. |
| B. One PostgreSQL database | The Catalog Database also does the search: full-text search with the Romanian and Russian configurations, `unaccent`, trigram similarity for typos, and a geo index for the radius. | One store and one source of truth. A committed price or curator correction is in the next search. | Weaker relevance and typo tolerance than a search engine. The import and the search share one database. | LAT-1 at 10 searches/s: expected, to be load-tested. FRESH-1 and MATCH-1: no index lag. |

**Decision: B.** Deciding reason: the design load is 10 searches/s, so a second store is not necessary for capacity. With one store, a curator correction or a new price is in the next search, which MATCH-1 and FRESH-1 need. Negative consequence: the search relevance is weaker than in a search engine. If the search quality fails the Shopper test in Section 1.7, A is the next step.

### 1.7 Risks and open questions

| Risk | Effect | Response | Owner |
| ---- | ------ | -------- | ----- |
| Chains do not agree to publish a feed | No data; the product cannot start | Contact the 4 largest chains; start only with at least 2 partners, because a comparison needs 2 | Product owner |
| A wrong product link or an old price shows a wrong "cheapest" offer | The Shopper goes to a store and pays more; consumer complaint and legal risk | FRESH-1, MATCH-1, a "Not the same product" report on each offer (Section 2), and the text "Price from the store feed at <time>; the price at the till applies" | Product owner |
| The ranking weights do not match what Shoppers call "best" | Shoppers do not trust the order | Shopper test with 3 weight sets before release | Product owner |

| Open question | Next action | Owner | Answer needed |
| ------------- | ----------- | ----- | ------------- |
| Do the partner feeds give the barcode (GTIN) of each item, and for what share of the items? | Get one sample feed from each partner and count the items with a valid GTIN | Importer engineer | Before the matching decision in Section 2.6; this question blocks it |
| Does one chain have one price in all its stores, or a price per store? | Ask each partner; check the sample feed | Product owner | Before the `Offer` table is final; a chain price divides the offer count by the stores per chain |
| Does the search with PostgreSQL find what Shoppers type? | Test 100 real queries from 10 Shoppers; count the searches where the wanted Product is in the top 5 | Backend engineer | Before release |

---

## 2. Feature design document: product matching

### 2.1 Problem and bounds

Each chain names the same product in a different way, for example "Lapte Brand A 2,5% 1L" and "Молоко Brand A 2.5% 1 л". Without a link, the search shows the same product two times, the ratings split, and the ranking cannot compare the two prices. **The Product Matcher must link store items of the same product to one Product, and must never link two different products**, because a wrong link shows a wrong "cheapest" offer.

Bounds: the link of a store item to a Product, the review of uncertain links, and the correction of a wrong link. The download and validation of a feed, the search, and the score do not change.

**Why this feature needs a medium-level design:** the matching crosses an external dependency (the feed), the Feed Importer, the Catalog Database, the API Application, and a human decision. A wrong link changes the result that the Shopper sees, and a curator decision must stay valid after every later import.

### 2.2 Functional requirements

#### MUST

- Link each `StoreItem` to exactly one `Product`.
- Link automatically when the item GTIN is valid (length and check digit) and equals the GTIN of a Product.
- Without a GTIN match, link automatically only if brand, quantity, unit, and variant (for example fat %) are equal after normalization, the name similarity is at least 0.85, and only one candidate reaches 0.85.
- Send the item to the review queue if the best candidate has a similarity from 0.5 to 0.85, or 2 or more candidates reach 0.85. Until the decision, link the item to a new Product of its own.
- Create a new Product if no candidate reaches 0.5.
- Run the matcher only for a new item or an item whose name, brand, quantity, unit, or GTIN changed. A price change does not run it.
- When a curator links an item to another Product, move the ratings of an empty Product to the target. If a Shopper rated both, keep the newer rating.

#### MUST NOT

- Link automatically two items with a different quantity, unit, or variant, or with two different valid GTINs.
- Change a link that a Catalog Curator set, or link an item to a Product that a curator blocked for that item.
- Accept a match decision from a token without the `catalog_curator` role.

### 2.3 Quality targets

```text
new items per week   = chains x new items per chain per week
                     = 4 x 150
                     = 600 items/week
review tasks         = 600 x 0.25 (share sent to review)
                     = 150 tasks/week
curator time         = 150 x 2 min
                     = 300 min = 5 h/week

first import         = 4 chains x 12,000 items per chain
                     = 48,000 items
first review backlog = 48,000 x 0.25
                     = 12,000 tasks
first review time    = 12,000 x 2 min
                     = 24,000 min = 400 h
```

| ID | Target | Condition |
| -- | ------ | --------- |
| MATCH-1 | At most 2 wrong links in a weekly random sample of 200 automatic links (at most 1%) | A Catalog Curator checks the sample; all chains |
| MATCH-2 | 95% of review tasks get a decision within 2 working days | At most 150 new tasks per week, after the first backlog |
| MATCH-3 | 100% of searches that start after a confirmed curator decision use the new link | Any search |

The share sent to review (25%) is an assumption. It depends on the GTIN coverage (Section 2.7).

### 2.4 Container View and contracts

```mermaid
flowchart LR
    chain["Partner Store Chain<br/>[External System]"]
    shopper["Shopper<br/>[Person]"]
    curator["Catalog Curator<br/>[Person]"]

    subgraph finder["Smart Price Finder: product matching"]
        importer["Feed Importer<br/>with Product Matcher"]
        db[("Catalog Database<br/>Product, StoreItem, MatchDecision, ReviewTask")]
        api["API Application"]
        console["Curator Console"]
        mobile["Mobile App"]

        importer -->|"Writes items, automatic links, new Products, review tasks"| db
        console -->|"Sends link, unlink, and block decisions"| api
        mobile -->|"Sends 'Not the same product' reports"| api
        api -->|"Writes decisions and reports, reads links for search"| db
    end

    importer -->|"Downloads the feed"| chain
    shopper -->|"Reports a wrong product"| mobile
    curator -->|"Decides review tasks"| console
```

**Stored data**

| Record | Fields | Rule |
| ------ | ------ | ---- |
| `Product` | `id`, `name`, `brand`, `quantity`, `unit`, `variant`, `gtin` (optional, unique), `status` (`active`, `retired`) | A retired Product has no items and no ratings |
| `StoreItem` | `chain_id`, `item_code` (key), `name`, `brand`, `quantity`, `unit`, `variant`, `gtin`, `product_id`, `link_source` (`auto`, `curator`), `match_score` | Exactly one `product_id` |
| `MatchDecision` | `chain_id`, `item_code`, `product_id`, `decision` (`link`, `block`), `curator_id`, `decided_at` | Read by the matcher before each automatic link |
| `ReviewTask` | `id`, `chain_id`, `item_code`, `candidate_product_id`, `score`, `reason` (`uncertain`, `report`), `status` (`open`, `done`) | One open task per item |

- **Correctness rule:** the matcher skips every item with `link_source = curator`, and never links an item to a Product with a `block` decision for that item.
- **Atomic link:** the creation of a new Product and the link of the item are in one transaction, so a stop of the Importer leaves no Product without an item.
- **Access rule:** the API Application accepts a match decision only from a token with the `catalog_curator` role. Only the Feed Importer holds the partner credentials.
- **Normalization:** lower case, no diacritics, Cyrillic to Latin letters, `,` to `.` in numbers, quantity to g, ml, or pieces.

### 2.5 Main sequence and recovery

**Normal path: a new item in the daily feed**

```mermaid
sequenceDiagram
    participant Importer as Feed Importer
    participant Chain as Partner Store Chain
    participant DB as Catalog Database

    Importer->>Chain: Download feed version 2026-12-02
    Chain-->>Importer: Items with prices
    Importer->>DB: Insert FeedImport, status running
    loop Each new or changed item
        Importer->>Importer: Normalize name, brand, quantity, unit, variant
        alt Valid GTIN equals a Product GTIN
            Importer->>DB: Save item, link to the Product, link_source auto
        else Exactly one candidate with similarity >= 0.85
            Importer->>DB: Save item, link to the candidate, link_source auto
        else Best candidate 0.5 to 0.85, or 2+ candidates >= 0.85
            Importer->>DB: Create Product, link item, open ReviewTask (one transaction)
        else No candidate >= 0.5
            Importer->>DB: Create Product, link item (one transaction)
        end
        DB-->>Importer: Saved
    end
    Importer->>DB: Close FeedImport, status succeeded, with counts
```

**Success point:** the Catalog Database confirms the link of the item. From that point, the next search shows the offer under that Product.

**Failure and recovery: a wrong automatic link**

The matcher linked "Brand A milk 1.5%, 1 L" of Chain 2 to the Product "Brand A milk 2.5%, 1 L", because the feed of Chain 2 gives no fat % in the variant field. The search shows the 1.5% price as the cheapest 2.5% offer.

```mermaid
sequenceDiagram
    actor Shopper
    actor Curator as Catalog Curator
    participant API as API Application
    participant DB as Catalog Database
    participant Importer as Feed Importer

    Shopper->>API: Report "Not the same product" on offer O2
    API->>DB: Open ReviewTask, reason report
    Curator->>API: Unlink item from Product P (2.5%), link it to Product Q (1.5%), block P
    API->>API: Check the catalog_curator role
    API->>DB: In one transaction: set product_id Q, link_source curator, save MatchDecision block P, close ReviewTask
    DB-->>API: Committed
    API-->>Curator: Decision saved
    Note over API,DB: The next search shows O2 under Q
    Importer->>DB: Next daily import, item name changed
    Importer->>Importer: Skip the item, link_source is curator
```

Until the curator decision, the wrong offer stays visible; MATCH-2 limits that time to 2 working days for 95% of tasks. After the commit, MATCH-3 applies: no search shows the old link. If the Feed Importer stops during an import, the `FeedImport` stays `running`. At the next start the Importer closes it as `failed` and imports the same feed again. Items that are already linked do not change, so a repeat creates no second Product.

### 2.6 Solutions and decision

| Solution | Approach | Benefit | Cost or risk | Requirement fit |
| -------- | -------- | ------- | ------------ | --------------- |
| A. Rules: GTIN, attributes, and name similarity | Section 2.2: exact GTIN; else equal brand, quantity, unit, and variant, plus trigram name similarity in the Catalog Database | Every link has a clear reason that a curator can check. No external service and no cost for each item. The same input gives the same link. | Low recall for items without a GTIN whose names are in two languages, so more review tasks. The thresholds need tuning. | MATCH-1: strict attribute rules keep wrong links low. MATCH-2: depends on the review share. |
| B. Language model matching | Text embeddings of item names (multilingual) find the 5 nearest Products; a language model compares the item with each candidate, returns a decision and a confidence, and also extracts the attributes | Better recall across Romanian and Russian names and missing fields. Fewer review tasks. | A cost and a latency for each item; a new external dependency; the same input can give another result; a wrong link has no simple reason to check | MATCH-1: depends on the model and needs a larger sample to prove. MATCH-2: smaller review queue. |

**Decision: A.** Deciding reason: MATCH-1 is the most important target, because a wrong link shows a wrong cheapest offer. Rules with an exact GTIN and equal attributes give links that a curator can check. Negative consequence: more items go to review, and the first import makes a backlog of about 400 curator hours. The decision depends on the GTIN coverage: if less than 70% of the items have a valid GTIN, the review share is too high for one curator, and B becomes necessary for the items without a GTIN.

### 2.7 Implementation, risks, and open questions

1. Add `StoreItem`, `MatchDecision`, and `ReviewTask`, and the `link_source` and `status` fields.
2. Add the normalization and the GTIN check digit check to the Feed Importer.
3. Add the "Not the same product" report to the Mobile App and the review queue to the Curator Console.
4. Alert when the open review tasks exceed 300 or the oldest task is older than 2 working days (MATCH-2).

Checks before release:

- Import the same item from two chains, one with a GTIN and one without. Verify one Product with two offers.
- Import "milk 1.5%" and "milk 2.5%" of the same brand and size. Verify two Products.
- Set a curator link, change the item name in the next feed, and import again. Verify that the link does not change.
- Stop the Importer during an import, start it, and verify no Product without an item.

| Risk | Effect | Response | Owner |
| ---- | ------ | -------- | ----- |
| The first import makes 12,000 review tasks (400 h) | Many products show as single-store offers at launch | Review the tasks of the 2,000 most-searched queries first; the other items stay as their own Product until review | Product owner |
| A feed field changes its meaning, for example the variant moves into the name | Many wrong or missing links in one import | Compare the counts of automatic links and review tasks with the last import; stop the matching for that chain if the review share doubles | Importer engineer |

| Open question | Next action | Owner | Answer needed |
| ------------- | ----------- | ----- | ------------- |
| What share of the items has a valid GTIN, and what share goes to review with the 0.85 and 0.5 thresholds? | Run the matcher on one sample feed from each partner; a curator checks 200 automatic links and counts the review tasks | Importer engineer | Before Solution A is accepted; this question blocks the decision |
