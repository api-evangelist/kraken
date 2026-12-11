# Kraken

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Kraken is one of the world's largest and longest-running cryptocurrency exchanges, founded in 2011 and headquartered in San Francisco. Kraken offers Spot and Futures trading, staking and yield through Kraken Earn, NFT marketplace access, OTC services, custody, prime brokerage, and a B2B Embed surface for partners. Kraken exposes a comprehensive set of APIs spanning REST, WebSocket, and FIX across the Spot exchange, Futures exchange (Kraken Futures, formerly Crypto Facilities), institutional services (Custody, OTC, Prime), and partner integration surfaces (Embed, Ramp, OAuth).

**Areas:** Kraken · Cryptocurrency · Exchange · Trading · Market Data · Spot Trading · Futures · Derivatives · Staking · Earn · NFT · WebSocket

## Kraken on APIs.io

Everything profiled for Kraken is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/kraken/](https://apis.io/providers/kraken/)** — or go straight to one of the APIs or properties below.

### APIs (26)

- [Kraken Spot WebSocket API v2](https://apis.io/apis/kraken/kraken-spot-websocket-api-v2/) — Real-time market data and private user data over WebSocket v2 using subscribe/unsubscribe semantics. Public channels include ticker (L1), book (L2), trade,…
- [Kraken Spot WebSocket API v1 (Legacy)](https://apis.io/apis/kraken/kraken-spot-websocket-api-v1-legacy/) — Legacy Kraken Spot WebSocket API. Continues to operate alongside v2 but v2 is the recommended path for new integrations. Public channels include ticker,…
- [Kraken Futures WebSocket API](https://apis.io/apis/kraken/kraken-futures-websocket-api/) — Real-time market data and private user feeds for Kraken Futures over WebSocket. Public feeds include trade, book, ticker, ticker_lite, heartbeat; private…
- [Kraken FIX API](https://apis.io/apis/kraken/kraken-fix-api/) — FIX 4.4 / 5.0 SP2 protocol access for Kraken Spot and Futures, used by institutional and high-frequency clients. Provides order management (NewOrderSingle,…
- [Kraken NFT API](https://apis.io/apis/kraken/kraken-nft-api/) — REST API for Kraken's NFT marketplace surfaces: collections, asset lookups, listings, offers, watchlist, and user portfolio views. The NFT API is consumed…
- [Kraken Earn API](https://apis.io/apis/kraken/kraken-earn-api-2/) — REST endpoints for Kraken Earn (staking, yield, rewards). Lists strategies, allocates funds to a strategy, deallocates funds, and surfaces allocation status…
- [Kraken Embed REST API](https://apis.io/apis/kraken/kraken-embed-rest-api/) — B2B integration API enabling partners to embed Kraken trading, custody, and Earn capabilities into their own products. Provides user management, assets,…
- [Kraken OAuth REST API](https://apis.io/apis/kraken/kraken-oauth-rest-api/) — OAuth 2.0 authorization surface allowing third-party applications to request scoped delegated access to a Kraken account holder's data and trading capabilities.
- [Kraken Ramp REST API](https://apis.io/apis/kraken/kraken-ramp-rest-api/) — Fiat on/off-ramp API surface that lets partner applications offer crypto purchase and conversion experiences powered by Kraken liquidity.
- [Kraken Custody REST API](https://apis.io/apis/kraken/kraken-custody-rest-api/) — Institutional custody API providing programmatic access to vaulting, sub-vaulting, wallet generation, transfers, and policy/governance configuration for…
- [Kraken OTC REST API](https://apis.io/apis/kraken/kraken-otc-rest-api/) — Over-the-counter execution API for institutional clients to request quotes (RFQ), execute block trades, and retrieve OTC trade history.
- [Kraken Prime REST + WebSocket + FIX API](https://apis.io/apis/kraken/kraken-prime-rest-websocket-fix-api/) — Prime brokerage API surface (REST, WebSocket, FIX) for institutional clients consolidating execution, custody, financing, and reporting under a single…
- [Kraken Account API](https://apis.io/apis/kraken/kraken-account-api/) — Accounts, positions, orders, fills
- [Kraken Account Data API](https://apis.io/apis/kraken/kraken-account-data-api/) — Private endpoints returning account-scoped data
- [Kraken Auth API](https://apis.io/apis/kraken/kraken-auth-api/) — API key checks
- [Kraken Charts API](https://apis.io/apis/kraken/kraken-charts-api/) — OHLC candle data and analytics
- [Kraken Earn API](https://apis.io/apis/kraken/kraken-earn-api/) — Staking and yield allocation endpoints
- [Kraken Funding API](https://apis.io/apis/kraken/kraken-funding-api/) — Private endpoints for deposits, withdrawals, and transfers
- [Kraken History API](https://apis.io/apis/kraken/kraken-history-api/) — Account, execution, order, trigger, and market history
- [Kraken Subaccounts API](https://apis.io/apis/kraken/kraken-subaccounts-api/) — Subaccount creation and inter-account transfers
- [Kraken Transfers API](https://apis.io/apis/kraken/kraken-transfers-api/) — Wallet, margin, and subaccount transfers
- [Kraken WebSocket API](https://apis.io/apis/kraken/kraken-websocket-api/) — Endpoints that mint tokens for private WebSocket subscriptions
- [Kraken Funding Beta API](https://apis.io/apis/kraken/kraken-funding-beta-api/) — The funding-beta API from Kraken — 12 operation(s) for funding-beta.
- [Kraken Transparency API](https://apis.io/apis/kraken/kraken-transparency-api/) — The Transparency API from Kraken — 2 operation(s) for transparency.
- [Kraken Market Data API](https://apis.io/apis/kraken/kraken-market-data-api/) — The Market Data API from Kraken, for market data.
- [Kraken Trading API](https://apis.io/apis/kraken/kraken-trading-api/) — The Trading API from Kraken, for trading.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (10)

Multi-step workflows that chain operations into a business task.

- [Kraken Amend an Open Order](https://apis.io/arazzos/kraken/kraken-amend-open-order-workflow/)
- [Kraken Balance-Aware Spot Buy](https://apis.io/arazzos/kraken/kraken-balance-aware-buy-workflow/)
- [Kraken Cancel and Replace a Spot Order](https://apis.io/arazzos/kraken/kraken-cancel-and-replace-order-workflow/)
- [Kraken Allocate Earn Funds and Confirm](https://apis.io/arazzos/kraken/kraken-earn-allocate-and-confirm-workflow/)
- [Kraken Fund the Futures Wallet from Spot](https://apis.io/arazzos/kraken/kraken-fund-futures-wallet-workflow/)
- [Kraken Futures Account Snapshot](https://apis.io/arazzos/kraken/kraken-futures-account-snapshot-workflow/)
- [Kraken Place a Futures Order](https://apis.io/arazzos/kraken/kraken-place-futures-order-workflow/)
- [Kraken Preflight and Place Spot Order](https://apis.io/arazzos/kraken/kraken-preflight-place-spot-order-workflow/)
- [Kraken Reconcile Spot Trade History](https://apis.io/arazzos/kraken/kraken-reconcile-trade-history-workflow/)
- [Kraken Withdraw Funds with Fee Preview](https://apis.io/arazzos/kraken/kraken-withdraw-funds-workflow/)

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Kraken Spot WebSocket API v2](https://apis.io/asyncapis/kraken/kraken-asyncapi/)
- [Kraken Webhooks](https://apis.io/asyncapis/kraken/kraken-webhooks/)

#### Event channels (6)

Individual events and webhooks the provider emits.

- [book](https://apis.io/channels/kraken/book/)
- [instrument](https://apis.io/channels/kraken/instrument/)
- [ohlc](https://apis.io/channels/kraken/ohlc/)
- [ping](https://apis.io/channels/kraken/ping/)
- [ticker](https://apis.io/channels/kraken/ticker/)
- [trade](https://apis.io/channels/kraken/trade/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [kraken](https://apis.io/servers/kraken/kraken/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Kraken Agentic Access](https://apis.io/agentic-access/kraken/kraken-agentic-access/)

#### JSON Schema (159)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/kraken/futures-rest-account/)
- [AccountsResponse](https://apis.io/schemas/kraken/futures-rest-accounts-response/)
- [EditOrderFuturesRequest](https://apis.io/schemas/kraken/futures-rest-edit-order-futures-request/)
- [Instrument](https://apis.io/schemas/kraken/futures-rest-instrument/)
- [InstrumentsResponse](https://apis.io/schemas/kraken/futures-rest-instruments-response/)
- [SendOrderRequest](https://apis.io/schemas/kraken/futures-rest-send-order-request/)
- [Ticker](https://apis.io/schemas/kraken/futures-rest-ticker/)
- [TickersResponse](https://apis.io/schemas/kraken/futures-rest-tickers-response/)
- [AccountTransferRequest](https://apis.io/schemas/kraken/kraken-account-transfer-request/)
- [AccountTransferResponse](https://apis.io/schemas/kraken/kraken-account-transfer-response/)
- [AccountsResponse](https://apis.io/schemas/kraken/kraken-accounts-response/)
- [Add Standard Order Request Body](https://apis.io/schemas/kraken/kraken-add/)
- [AddOrderRequest](https://apis.io/schemas/kraken/kraken-add-order-request/)
- [addresses-4](https://apis.io/schemas/kraken/kraken-addresses-4/)
- [Amend Order Request Body](https://apis.io/schemas/kraken/kraken-amend/)
- [amends-2](https://apis.io/schemas/kraken/kraken-amends-2/)
- [Asset](https://apis.io/schemas/kraken/kraken-asset/)
- [BaseEnvelope](https://apis.io/schemas/kraken/kraken-base-envelope/)
- [Add Standard Order Request Body](https://apis.io/schemas/kraken/kraken-batchadd/)
- [BookData](https://apis.io/schemas/kraken/kraken-book-data/)
- [BookEnvelope](https://apis.io/schemas/kraken/kraken-book-envelope/)
- [Candle](https://apis.io/schemas/kraken/kraken-candle/)
- [CreateSubaccountRequest](https://apis.io/schemas/kraken/kraken-create-subaccount-request/)
- [CreateSubaccountResponse](https://apis.io/schemas/kraken/kraken-create-subaccount-response/)
- [EarnAllocateRequest](https://apis.io/schemas/kraken/kraken-earn-allocate-request/)
- …and 134 more published on APIs.io

#### JSON Structure (117)

Data models expressed in JSON Structure.

- [Futures Rest Account Structure](https://apis.io/json-structure/kraken/futures-rest-account-structure/)
- [Futures Rest Accounts Response Structure](https://apis.io/json-structure/kraken/futures-rest-accounts-response-structure/)
- [Futures Rest Edit Order Futures Request Structure](https://apis.io/json-structure/kraken/futures-rest-edit-order-futures-request-structure/)
- [Futures Rest Instrument Structure](https://apis.io/json-structure/kraken/futures-rest-instrument-structure/)
- [Futures Rest Instruments Response Structure](https://apis.io/json-structure/kraken/futures-rest-instruments-response-structure/)
- [Futures Rest Send Order Request Structure](https://apis.io/json-structure/kraken/futures-rest-send-order-request-structure/)
- [Futures Rest Ticker Structure](https://apis.io/json-structure/kraken/futures-rest-ticker-structure/)
- [Futures Rest Tickers Response Structure](https://apis.io/json-structure/kraken/futures-rest-tickers-response-structure/)
- [Kraken Asset Structure](https://apis.io/json-structure/kraken/kraken-asset-structure/)
- [Kraken Book Data Structure](https://apis.io/json-structure/kraken/kraken-book-data-structure/)
- [Kraken Book Envelope Structure](https://apis.io/json-structure/kraken/kraken-book-envelope-structure/)
- [Kraken Candle Structure](https://apis.io/json-structure/kraken/kraken-candle-structure/)
- [Kraken Instrument Envelope Structure](https://apis.io/json-structure/kraken/kraken-instrument-envelope-structure/)
- [Kraken Ohlc Envelope Structure](https://apis.io/json-structure/kraken/kraken-ohlc-envelope-structure/)
- [Kraken Pair Structure](https://apis.io/json-structure/kraken/kraken-pair-structure/)
- [Kraken Ping Request Structure](https://apis.io/json-structure/kraken/kraken-ping-request-structure/)
- [Kraken Pong Response Structure](https://apis.io/json-structure/kraken/kraken-pong-response-structure/)
- [Kraken Price Level Structure](https://apis.io/json-structure/kraken/kraken-price-level-structure/)
- [Kraken Subscribe Book Request Structure](https://apis.io/json-structure/kraken/kraken-subscribe-book-request-structure/)
- [Kraken Subscribe Instrument Request Structure](https://apis.io/json-structure/kraken/kraken-subscribe-instrument-request-structure/)
- [Kraken Subscribe Ohlc Request Structure](https://apis.io/json-structure/kraken/kraken-subscribe-ohlc-request-structure/)
- [Kraken Subscribe Request Base Structure](https://apis.io/json-structure/kraken/kraken-subscribe-request-base-structure/)
- [Kraken Subscribe Ticker Request Structure](https://apis.io/json-structure/kraken/kraken-subscribe-ticker-request-structure/)
- [Kraken Subscribe Trade Request Structure](https://apis.io/json-structure/kraken/kraken-subscribe-trade-request-structure/)
- [Kraken Subscription Status Response Structure](https://apis.io/json-structure/kraken/kraken-subscription-status-response-structure/)
- …and 92 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Kraken Context](https://apis.io/jsonld/kraken/kraken-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Kraken Vocabulary](https://apis.io/vocabularies/kraken/kraken-vocabulary/)

#### Examples (71)

Example requests and responses.

- [Futures Rest Batch Order Futures 200 Example](https://apis.io/examples/kraken/futures-rest-batch-order-futures-200-example/)
- [Futures Rest Cancel All Orders After Futures 200 Example](https://apis.io/examples/kraken/futures-rest-cancel-all-orders-after-futures-200-example/)
- [Futures Rest Cancel All Orders Futures 200 Example](https://apis.io/examples/kraken/futures-rest-cancel-all-orders-futures-200-example/)
- [Futures Rest Cancel Order Futures 200 Example](https://apis.io/examples/kraken/futures-rest-cancel-order-futures-200-example/)
- [Futures Rest Check Api Key V3 200 Example](https://apis.io/examples/kraken/futures-rest-check-api-key-v3-200-example/)
- [Futures Rest Edit Order Futures 200 Example](https://apis.io/examples/kraken/futures-rest-edit-order-futures-200-example/)
- [Futures Rest Get Account Log 200 Example](https://apis.io/examples/kraken/futures-rest-get-account-log-200-example/)
- [Futures Rest Get Accounts 200 Example](https://apis.io/examples/kraken/futures-rest-get-accounts-200-example/)
- [Futures Rest Get Chart Candles 200 Example](https://apis.io/examples/kraken/futures-rest-get-chart-candles-200-example/)
- [Futures Rest Get Fills 200 Example](https://apis.io/examples/kraken/futures-rest-get-fills-200-example/)
- [Futures Rest Get Historical Executions 200 Example](https://apis.io/examples/kraken/futures-rest-get-historical-executions-200-example/)
- [Futures Rest Get Historical Orders 200 Example](https://apis.io/examples/kraken/futures-rest-get-historical-orders-200-example/)
- [Futures Rest Get Historical Triggers 200 Example](https://apis.io/examples/kraken/futures-rest-get-historical-triggers-200-example/)
- [Futures Rest Get Instruments 200 Example](https://apis.io/examples/kraken/futures-rest-get-instruments-200-example/)
- [Futures Rest Get Instruments Status 200 Example](https://apis.io/examples/kraken/futures-rest-get-instruments-status-200-example/)
- [Futures Rest Get Market History 200 Example](https://apis.io/examples/kraken/futures-rest-get-market-history-200-example/)
- [Futures Rest Get Notifications 200 Example](https://apis.io/examples/kraken/futures-rest-get-notifications-200-example/)
- [Futures Rest Get Open Orders Futures 200 Example](https://apis.io/examples/kraken/futures-rest-get-open-orders-futures-200-example/)
- [Futures Rest Get Open Positions Futures 200 Example](https://apis.io/examples/kraken/futures-rest-get-open-positions-futures-200-example/)
- [Futures Rest Get Order Book Futures 200 Example](https://apis.io/examples/kraken/futures-rest-get-order-book-futures-200-example/)
- [Futures Rest Get Ticker For Symbol 200 Example](https://apis.io/examples/kraken/futures-rest-get-ticker-for-symbol-200-example/)
- [Futures Rest Get Tickers 200 Example](https://apis.io/examples/kraken/futures-rest-get-tickers-200-example/)
- [Futures Rest Send Order 200 Example](https://apis.io/examples/kraken/futures-rest-send-order-200-example/)
- [Futures Rest Transfer Futures 200 Example](https://apis.io/examples/kraken/futures-rest-transfer-futures-200-example/)
- [Futures Rest Withdrawal Futures 200 Example](https://apis.io/examples/kraken/futures-rest-withdrawal-futures-200-example/)
- …and 46 more published on APIs.io

#### Collections (16)

Postman and Open Collection request collections.

- [Kraken Futures REST Account API](https://apis.io/collections/kraken/open-kraken-account-api/)
- [Kraken Futures REST Account Account Data API](https://apis.io/collections/kraken/open-kraken-account-data-api/)
- [Kraken Futures REST Account Auth API](https://apis.io/collections/kraken/open-kraken-auth-api/)
- [Kraken Futures REST Account Charts API](https://apis.io/collections/kraken/open-kraken-charts-api/)
- [Kraken Futures REST Account Earn API](https://apis.io/collections/kraken/open-kraken-earn-api/)
- [Kraken Futures REST Account Funding API](https://apis.io/collections/kraken/open-kraken-funding-api/)
- [Kraken Futures REST API](https://apis.io/collections/kraken/open-kraken-futures-rest/)
- [Kraken Futures REST Account History API](https://apis.io/collections/kraken/open-kraken-history-api/)
- [Kraken Futures REST Account Market Data API](https://apis.io/collections/kraken/open-kraken-market-data-api/)
- [Kraken Spot REST API](https://apis.io/collections/kraken/open-kraken-spot-rest/)
- [Kraken Futures REST Account Subaccounts API](https://apis.io/collections/kraken/open-kraken-subaccounts-api/)
- [Kraken Futures REST Account Trading API](https://apis.io/collections/kraken/open-kraken-trading-api/)
- [Kraken Futures REST Account Transfers API](https://apis.io/collections/kraken/open-kraken-transfers-api/)
- [Kraken Futures REST Account WebSocket API](https://apis.io/collections/kraken/open-kraken-websocket-api/)
- [Kraken Futures REST API](https://apis.io/collections/kraken/postman-kraken-futures-rest/)
- [Kraken Spot REST API](https://apis.io/collections/kraken/postman-kraken-spot-rest/)

#### Overlays (17)

OpenAPI overlays, including conversational phrasing for each operation.

- [Kraken Account Api Certification Overlay](https://apis.io/overlays/kraken/kraken-account-api-certification-overlay/)
- [Kraken Account Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-account-api-phrasing-overlay/)
- [Kraken Account Data Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-account-data-api-phrasing-overlay/)
- [Kraken Auth Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-auth-api-phrasing-overlay/)
- [Kraken Charts Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-charts-api-phrasing-overlay/)
- [Kraken Earn Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-earn-api-phrasing-overlay/)
- [Kraken Funding Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-funding-api-phrasing-overlay/)
- [Kraken Funding Beta Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-funding-beta-api-phrasing-overlay/)
- [Kraken Futures Rest Overlay](https://apis.io/overlays/kraken/kraken-futures-rest-overlay/)
- [Kraken History Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-history-api-phrasing-overlay/)
- [Kraken Market Data Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-market-data-api-phrasing-overlay/)
- [Kraken Spot Rest Overlay](https://apis.io/overlays/kraken/kraken-spot-rest-overlay/)
- [Kraken Subaccounts Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-subaccounts-api-phrasing-overlay/)
- [Kraken Trading Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-trading-api-phrasing-overlay/)
- [Kraken Transfers Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-transfers-api-phrasing-overlay/)
- [Kraken Transparency Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-transparency-api-phrasing-overlay/)
- [Kraken Websocket Api Phrasing Overlay](https://apis.io/overlays/kraken/kraken-websocket-api-phrasing-overlay/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Kraken — asyncapi rules](https://apis.io/rules/kraken/kraken-asyncapi-spectral-rules/)
- [Kraken — jsonschema rules](https://apis.io/rules/kraken/kraken-jsonschema-spectral-rules/)
- [Kraken API Rules](https://apis.io/rules/kraken/kraken-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Kraken Authentication](https://apis.io/security/kraken/kraken-authentication/)
- [Kraken Domain Security](https://apis.io/security/kraken/kraken-domain-security/)
- [Kraken Trust Center](https://apis.io/security/kraken/kraken-trust-center/)
- [Kraken Vulnerability Disclosure](https://apis.io/security/kraken/kraken-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Kraken Plans Pricing](https://apis.io/plans/kraken/kraken-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Kraken Rate Limits](https://apis.io/rate-limits/kraken/kraken-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Kraken Finops](https://apis.io/finops/kraken/kraken-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.kraken.com/)
- [Documentation](https://docs.kraken.com/)
- [Getting started](https://docs.kraken.com/api/docs/guides/global-intro)
- [API reference](https://docs.kraken.com/exchange/api-reference/unified-websocket)
- [Pricing](https://www.kraken.com/features/fee-schedule)
- [Support](https://support.kraken.com/)
- [Changelog](https://www.kraken.com/press/releases)
- [Blog](https://blog.kraken.com/)
- [Security](https://www.kraken.com/features/security)
- [Compliance](https://trust.payward.com/)
- [Terms of service](https://www.kraken.com/legal)
- [Privacy policy](https://www.kraken.com/legal/privacy)
- [GitHub](https://github.com/krakenfx)
- [Status](https://status.kraken.com/)

## API Evangelist rating

**Kin Score 62.5** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 43.5 |
| Contract governance | 31.8 |
| Operational transparency | 35.7 |
| Developer ergonomics | 89.3 |
| Access clarity | 55.3 |

**Agent readiness 49.5** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 46.3** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/kraken/](https://apis.io/providers/kraken/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Kraken: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/kraken/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
