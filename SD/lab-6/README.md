# Lab 6: Personal Investment Dashboard - Design Documents

Scope: the Dashboard from Labs 2-5: market overview, trending Stocks, filter and search, Stock detail, delayed prices, daily history, and the private Watchlist. Holdings, broker import, and profit and loss from Lab 1 are a later phase. The brief asks for `SYSTEM-DESIGN.md`, but the presentation rules require `README.md`, so Section 1 is the whole-system document and Section 2 is the feature document.

---

## 1. Whole-system design document

### 1.1 Problem and scope

An individual investor needs to follow US stocks and ETFs in one place. The prices come from one Market Data Provider with a delay of about 15 minutes. **The Dashboard must show every price with its provider time and state, and must never show an old price as current.**

**Product promise (Lab 1, unchanged):**

> **Personal Investment Dashboard** helps an **individual investor** who holds stocks and ETFs **see all their holdings, manually recorded or imported from a broker, in one place with current value and gain or loss**, so that **they always know what their investments are worth and how they are performing without checking each account separately**.

This design covers the market-data and Watchlist part of the promise. Holdings and broker import are the later phase.

| Item | Statement |
| ---- | --------- |
| Actor | User: an individual investor who reads market data and manages a private Watchlist |
| External system | Market Data Provider: supplies Stock reference data, delayed prices, and history |
| External system | Identity Provider: signs the User in and issues the access token |
| External system | Brokerage: supplies read-only holdings (later phase; no flow in this design) |
| Goal 1 | Show the market overview, trending Stocks, and filter and search results |
| Goal 2 | Show Stock detail, the delayed price with its label, and daily history |
| Goal 3 | Let the User read and change a private Watchlist |
| Non-goal | Place, change, or cancel trades, or move money |
| Non-goal | Give investment recommendations, advice, or tax calculations |
| Non-goal | Support crypto, options, bonds, mutual funds, or a second currency |
| Constraint | A Stock is a US-listed common stock or ETF, priced in USD (Lab 2) |
| Constraint | One Market Data Provider; expected delay about 15 minutes |
| Constraint | A User sees and changes only their own Watchlist, with at most 100 Stocks |

### 1.2 Functional requirements

#### MUST

- Show every price with its provider time and one state: "Delayed," "At close," or "Price unavailable."
- Save a provider record only after validation: supported symbol, positive price, and a provider time that is present, not in the future, and newer than the stored one.
- Select the Watchlist only by the owner in the verified access token.
- Report a Watchlist change as successful only after the User Data Store confirms the write.
- Include every confirmed change in each later Watchlist read by the same User, or show "Watchlist unavailable."

#### SHOULD

- Give the normal labeled result from a read replica when Redis is unavailable. Exception: at the Lab 4 fallback limit, the User sees "unavailable, retry."

#### MUST NOT

- Show a price older than 20 minutes in market hours as a current price, or a missing price as zero.
- Call the Market Data Provider during a User read.
- Show or change another User's Watchlist, or show that another User's item exists.

### 1.3 Quality and workload

Workload: 3,000 concurrent Users. The Stock price read is 600 of the 792 steady reads per second (Lab 2, Lab 4).

| Target (Lab 2) | Measure and target | Operating condition |
| -------------- | ------------------ | ------------------- |
| LAT-2 | Stock price p95 latency <= 1 s, measured on the Client | Market hours, up to the market-open workload, over 30 days |
| Availability | 99.9% of market-hours minutes are usable; downtime budget 8 min 11 s | One external check per minute gets a correct read within 2 s from all six reads; 30 days |
| CON-1 | 100% of reads with a price age above 20 minutes show "Price unavailable" | Market hours; price age = read time - provider time |
| CON-2 | 100% of Watchlist reads after a confirmed change include the change | Same User, any device |
| Throughput | 792 acceptable reads/s steady; 1,030 in the 10-second market-open window | 3,000 concurrent Users; a read is acceptable only if it is correct and meets latency and consistency |

| Assumption | Source | Status |
| ---------- | ------ | ------ |
| 3,000 concurrent Users is the design size | Lab 2 brief scale level | Demand not measured |
| The provider delay is about 15 minutes | Lab 2 client brief | Not confirmed with a provider |
| One Dashboard instance serves 250 Stock price RPS; one store node serves 400 read RPS | Lab 4 brief | Not measured on this system |
| 30 days contain 21 trading days | Lab 2 | Calendar estimate |

### 1.4 Architecture

**System View**

```mermaid
flowchart LR
    user["User<br/>[Person]"]
    dashboard["Personal Investment Dashboard<br/>[Software System]<br/>Shows delayed Stock prices, history, and a private Watchlist"]
    provider["Market Data Provider<br/>[External System]"]
    identity["Identity Provider<br/>[External System]"]
    brokerage["Brokerage<br/>[External System]<br/>Later phase"]

    user -->|"Browses and filters Stocks, reads prices and history, manages private Watchlist"| dashboard
    user -->|"Signs in and gets an access token"| identity
    dashboard -->|"Reads the public keys that verify access tokens"| identity
    dashboard -->|"Requests Stock reference data, delayed prices, and history"| provider
    dashboard -.->|"Later phase: requests read-only holdings"| brokerage
```

**Container View (overview)**

```mermaid
flowchart LR
    user["User<br/>[Person]"]
    provider["Market Data Provider<br/>[External System]"]
    identity["Identity Provider<br/>[External System]"]

    subgraph dashboard["Personal Investment Dashboard"]
        mobile["Mobile App"]
        lb["Load Balancer"]
        app["Dashboard Application<br/>4 ready instances"]
        redis[("Redis")]
        collector["Market Data Collector"]
        marketStore[("Market Data Store<br/>1 write leader, 2 read replicas")]
        userStore[("User Data Store")]

        mobile -->|"Sends User requests with the access token"| lb
        lb -->|"Selects a ready instance"| app
        app -->|"Reads and fills public cache entries"| redis
        app -->|"Reads accepted market data from the read replicas"| marketStore
        app -->|"Reads and writes Watchlists"| userStore
        collector -->|"Writes validated data and sync records to the write leader"| marketStore
    end

    user -->|"Browses Stocks, manages Watchlist"| mobile
    mobile -->|"Signs the User in"| identity
    app -->|"Reads token public keys"| identity
    collector -->|"Requests market data with server credentials"| provider
```

| Container | Responsibility |
| --------- | -------------- |
| Mobile App | Shows Stocks, prices, history, and the Watchlist; keeps the access token |
| Load Balancer | Sends each request to a ready Dashboard instance |
| Dashboard Application | Verifies the token, answers every User request from stored data, applies the freshness rule, and writes Watchlists |
| Redis | Shared cache for public reads; holds no required state |
| Market Data Collector | Syncs and validates provider data; the only writer of market data; holds the provider credentials |
| Market Data Store | Keeps accepted market data and the sync records |
| User Data Store | Keeps Watchlists |

| Important state | Record that settles the state | Does not settle the state |
| --------------- | ----------------------------- | ------------------------- |
| The price and its label | `LatestPrice` (`last_price`, `provider_time`) in the Market Data Store | Redis and L1 copies, `received_at`, the Redis TTL |
| Watchlist membership | `WatchlistItem` in the User Data Store, after the confirmed write | The Mobile App screen |
| Outcome of a sync | `SyncRun` and `SyncRejection` in the Market Data Store | Collector memory |

### 1.5 Main flow and failures

Journey: open trending Stocks, open one Stock, add the Stock to the Watchlist.

```mermaid
sequenceDiagram
    actor User
    participant Identity as Identity Provider
    participant Dashboard as Personal Investment Dashboard
    participant Provider as Market Data Provider

    Note over Dashboard,Provider: Every 1 min in market hours
    Dashboard->>Provider: Request latest prices
    Provider-->>Dashboard: Prices with provider times
    Dashboard->>Dashboard: Validate and save accepted prices

    User->>Identity: Sign in
    Identity-->>User: Access token
    User->>Dashboard: Open trending Stocks
    Dashboard-->>User: Ranked Stocks with labeled prices
    User->>Dashboard: Open one Stock
    Dashboard-->>User: Detail, price with Delayed label and provider time, daily history
    User->>Dashboard: Add the Stock to the Watchlist
    Dashboard->>Dashboard: Save the Watchlist item for the token owner
    Dashboard-->>User: On Watchlist
```

**Success point:** the User Data Store confirms the Watchlist item. Before that point the Mobile App does not show "On Watchlist." Each read before the add succeeds when the User sees the data with a labeled price.

**Dependency failure: the Market Data Provider stops during market hours.** The Dashboard continues to answer from stored data. Prices keep the "Delayed" label while the price age is at most 20 minutes, which is 4 to 5 minutes after the last accepted sync. After that time, the Stock shows "Price unavailable," never the old price. The trending list shows "No trending Stocks now," because no Stock with an unavailable price is ranked (Lab 5). Stock detail, daily history, and the Watchlist add continue to work.

### 1.6 Solutions and decision

| Solution | Approach | Benefit | Cost or risk | Requirement fit |
| -------- | -------- | ------- | ------------ | --------------- |
| A. Separate Collector and stores (Labs 3-4) | The Dashboard Application answers requests. A separate Market Data Collector syncs. Market data and User data are in two stores. | A failed, slow, or rate-limited sync cannot use read capacity, and read load cannot delay the sync. The provider credentials are in one application. | Two applications and two stores to deploy, release, and monitor. No store enforces the reference from `WatchlistItem` to `Stock`. | LAT-2 and throughput: 4 instances, 2 read replicas, Redis (Lab 4). CON-1: depends only on the Collector. CON-2: User Data Store. |
| B. One Backend, one database | One application answers requests and runs the sync schedule. One database, with the same read replicas, keeps market data and User data. | One application and one store to operate. The database enforces the `WatchlistItem` reference. | Sync and reads share process capacity and releases. Each of the 4 instances has the schedule, so the database needs a one-run-at-a-time rule. Each instance holds the provider credentials. | Can meet the same targets with the same instance and replica counts. LAT-2 and CON-1 must be verified while a sync and the market-open burst run together. |

**Decision: A.** Deciding reason: CON-1 leaves about 4 minutes for the sync (Section 2.3), and the availability budget is 8 min 11 s in 30 days. In A, a sync fault cannot slow the 600 RPS of Stock price reads, and read load cannot delay the sync. Negative consequence: A has two applications and two stores to operate, and the server must check the Stock on every Watchlist add because no store enforces the reference.

### 1.7 Risks and open questions

| Risk | Effect | Response | Owner |
| ---- | ------ | -------- | ----- |
| The only Market Data Provider stops for longer than the 4-minute sync budget in market hours | Every price shows "Price unavailable." An outage of about 13 minutes uses the whole 30-day availability budget (Lab 2). | Alert on the age of the newest `provider_time`. Get the provider incident history and SLA; then decide on a second provider. Until then the exposure stays. | Product owner |
| The Market Data Collector stops or a sync is late | CON-1: prices become unavailable after the 4-minute sync budget | Recovery design in Section 2 | Collector engineer |
| Market-open burst: 792 to 1,030 reads/s in 10 seconds | Reads queue past the latency targets | Lab 4 warmup; step load test before release | Backend engineer |

| Open question | Next action | Owner | Answer needed |
| ------------- | ----------- | ----- | ------------- |
| What does the provider return in the first 15 minutes of a session? If the newest price is the previous close, the freshness rule shows every price as "Price unavailable" from 09:30 to 09:45 ET. That is 15 minutes on each trading day against a budget of 8 min 11 s in 30 days. | Read the provider documentation and record one market open. The Product owner then decides the label for that window. | Product owner and Collector engineer | Before the design is accepted |
| Is the provider delay 15 minutes or less in practice? | Record `received_at - provider_time` on every sync for 5 trading days | Collector engineer | Before the sync budget in Section 2.3 is accepted |

---

## 2. Feature design document: latest-price sync

### 2.1 Problem and bounds

The Market Data Collector copies the latest prices from the Market Data Provider into the Market Data Store every minute in market hours. CON-1 makes a price "unavailable" at a price age above 20 minutes, **so the sync must recover from a failure in minutes and without an operator.** Labs 3 and 5 define validation and the provider retries. They do not define how the Collector decides that a run is still active, or what happens to a `running` SyncRun after the Collector stops.

Bounds: the latest-price sync only. The reference, daily-bar, split, and calendar syncs keep their Lab 5 rules. No client endpoint changes.

**Why this feature needs a medium-level design:** the sync crosses an external dependency, an application, and a store. A process stop between the provider reply and the store write is not visible in one container. The recovery time is part of the CON-1 budget, so the choice of recovery method changes a User-visible result.

### 2.2 Functional requirements

#### MUST

- Save a provider record only if the symbol is supported, the price is positive, and the provider time is present and not in the future.
- Replace a stored price only with a record that has a newer `provider_time`.
- Record every run in SyncRun and every rejected record in SyncRejection.
- After the Collector stops and starts again, close the interrupted run as `failed` and continue to sync without an operator.
- Keep the accepted prices unchanged when a run fails.

#### MUST NOT

- Run two latest-price syncs at the same time.
- Retry immediately after a provider rate limit.
- Leave a SyncRun as `running` after the run ended.

### 2.3 Quality targets

```text
sync budget = freshness limit - provider delay - maximum cache age
            = 20 min - 15 min - 60 s
            = 4 min

recovery budget = sync budget - sync interval - run time
                = 4 min - 1 min - run time
                = 3 min - run time
```

The sync budget covers the interval, the run time, and the recovery. The maximum cache age is the 60 s of Lab 4.

| ID | Target | Condition |
| -- | ------ | --------- |
| SYNC-1 | The newest `provider_time` over all LatestPrice rows is at most 19 minutes old (20 min - 60 s) | Market hours; provider healthy with a delay of at most 15 minutes; 11,152 supported Stocks |
| SYNC-2 | After a Collector stop, the Market Data Store confirms the next accepted prices within 3 minutes of the missed trigger (`restart time + run time <= 3 min`) | Same condition; the platform restarts the Collector |

The run time is not measured (Section 2.7).

### 2.4 Container View and contracts

```mermaid
flowchart LR
    provider["Market Data Provider<br/>[External System]"]

    subgraph dashboard["Personal Investment Dashboard: latest-price sync"]
        collector["Market Data Collector<br/>Application"]
        leader[("Market Data Store, write leader<br/>LatestPrice, SyncRun, SyncRejection")]
        replicas[("Market Data Store, read replicas")]
        app["Dashboard Application"]

        collector -->|"Opens and closes SyncRun, saves accepted prices and rejections"| leader
        leader -->|"Copies accepted changes"| replicas
        app -->|"Reads accepted prices"| replicas
    end

    collector -->|"Requests snapshots of all supported Stocks, in batches, with server credentials"| provider
```

- **Provider request:** the Lab 5 server integration. After a timeout or server error, the Collector retries up to 2 times, 3 s apart. After a rate limit, the Collector does not retry in the same run.
- **Stored data:** `LatestPrice`, `SyncRun`, and `SyncRejection` as defined in [Lab 5, Section 1](../lab-5/README.md#1-data-model). One change: `error_code` gets the value `interrupted`, for a run that the Collector closed after a restart.
- **Correctness rule:** a save replaces `LatestPrice` only if the new `provider_time` is newer. A repeated record changes nothing.
- **One active run:** one Collector instance exists (Lab 3). While the Collector runs, the Collector knows from its own process whether a run is active, and skips a trigger during an active run. A stored `running` SyncRun is read only at start.
- **Access rule:** only the Collector holds the provider credentials and writes market data. The Dashboard Application only reads.
- **Client contract:** unchanged, [`openapi.yaml`](../lab-5/api/openapi.yaml).

### 2.5 Main sequence and recovery

**Normal run**

```mermaid
sequenceDiagram
    participant Collector as Market Data Collector
    participant Provider as Market Data Provider
    participant Store as Market Data Store, write leader

    Note over Collector: Trigger every 1 min in market hours
    Collector->>Store: Insert SyncRun, outcome running
    loop Each batch of supported Stocks
        Collector->>Provider: Request snapshots
        Provider-->>Collector: Records with provider times
        Collector->>Collector: Validate each record
        Collector->>Store: Save accepted prices with a newer provider_time, and rejections
        Store-->>Collector: Saved
    end
    Collector->>Store: Close SyncRun as succeeded or partial, with counts
    Store-->>Collector: Closed
```

**Success point:** the Market Data Store confirms the save of a batch. From that point, later reads get the accepted prices of that batch. The run ends when the SyncRun is closed.

**The Collector stops during a run**

```mermaid
sequenceDiagram
    participant Collector as Market Data Collector
    participant Provider as Market Data Provider
    participant Store as Market Data Store, write leader

    Collector->>Store: Insert SyncRun R1, outcome running
    Collector->>Provider: Request batch 1
    Provider-->>Collector: Records with provider times
    Collector->>Store: Save accepted prices of batch 1
    Store-->>Collector: Saved
    Note over Collector: The Collector stops before batch 2
    Note over Store: R1 stays running. Batch 1 prices stay accepted.
    Note over Collector: The platform restarts the Collector
    Collector->>Store: Close each running SyncRun as failed, error_code interrupted
    Collector->>Store: Insert SyncRun R2, outcome running
    loop Each batch, from batch 1
        Collector->>Provider: Request snapshots
        Provider-->>Collector: Records with provider times
        Collector->>Store: Save accepted prices with a newer provider_time
        Store-->>Collector: Saved
    end
    Note over Store: A repeated batch 1 record with the same provider_time changes nothing
    Collector->>Store: Close SyncRun R2
```

During the recovery, Users keep the "Delayed" label while the price age is at most 20 minutes. If the recovery takes longer than the recovery budget, prices show "Price unavailable" until R2 saves. Provider timeouts, server errors, and rate limits follow the Lab 3 sequence; the run closes as `partial` or `failed`, and the next trigger starts a new run.

### 2.6 Solutions and decision

| Solution | Approach | Benefit | Cost or risk | Requirement fit |
| -------- | -------- | ------- | ------------ | --------------- |
| A. Checkpoint per batch | SyncRun stores the last saved batch. After a restart, the Collector continues the interrupted run from the next batch. | No batch is requested twice. The recovery does not include a full run. | New stored fields and resume logic. The batch limits must be the same before and after the stop. An old checkpoint needs a rule that discards it. | Meets SYNC-2 also when the run time is long |
| B. Full run that is safe to repeat | After a restart, the Collector closes the interrupted run as `failed` and starts a new full run. The newer-`provider_time` rule makes a repeated batch harmless. | One new `error_code` value and no new field. The normal run and the recovery use the same code path. | The Collector requests saved batches again, so a crash uses more provider quota. The recovery includes one full run time. | Meets SYNC-2 only if `restart time + run time <= 3 min` |

**Decision: B.** Deciding reason: the rule that makes a repeat safe already exists (Labs 3 and 5), so B needs one new value and no resume logic. Negative consequence: every crash repeats provider requests and uses more provider quota. The decision depends on the run time: if `restart time + run time` is more than 3 minutes, B does not meet SYNC-2 and A is necessary.

### 2.7 Implementation, risks, and open questions

1. Add `interrupted` to `error_code`.
2. At Collector start, close every `running` latest-price SyncRun as `failed` with `interrupted`. Then start a run immediately if the time is in market hours.
3. Alert when the newest `provider_time` is more than 19 minutes old in market hours (SYNC-1).

Checks before release:

- Stop the Collector between two batches. After the restart, verify that R1 is `failed` with `interrupted`, that R2 is closed, and that no `provider_time` moved back.
- Send the same batch twice, and verify that the second save changes 0 rows.
- Measure the restart time and the run time, and verify `restart time + run time <= 3 min`.

| Risk | Effect | Response | Owner |
| ---- | ------ | -------- | ----- |
| The Collector does not restart, for example after a host loss | No sync; prices become unavailable after the sync budget | The platform restarts the Collector on another host; the SYNC-1 alert shows the gap. One Collector instance stays a single point of failure. | Platform engineer |
| The run time grows with more Stocks or a slower provider | SYNC-1 fails without a crash | Record the run time from `started_at` and `finished_at` of every SyncRun; change to Solution A before `restart time + run time` reaches 3 minutes | Collector engineer |

| Open question | Next action | Owner | Answer needed |
| ------------- | ----------- | ----- | ------------- |
| How long is one full run for 11,152 Stocks, and which batch size and request quota does the provider allow? | Run the sync against the provider for one trading day and record the run times and rate-limit replies | Collector engineer | Before Solution B is accepted; this question blocks the decision |
