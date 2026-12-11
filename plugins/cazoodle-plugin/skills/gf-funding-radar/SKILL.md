---
name: gf-funding-radar
description: Track upcoming funding announcements (pre-solicitations, forecasts, notices of intent to publish/issue/reissue, requests for information, proposers' days) in GrantForward before full grant calls open. Use whenever the user asks about upcoming funding, agency forecasts, notices of intent, RFIs, proposers' days, or wants to plan ahead for future solicitations in a topic or from specific sponsors. Resolves sponsors and categories, searches active announcements, inspects details for estimated publication and response dates, and delivers a grounded early-preparation overview. For grants already open now use gf-funding-finder; for past funded grants use gf-award-intelligence.
compatibility: Requires the GrantForward (GF) MCP server and the gf_mcp scope, plus gf_pre_solicitations_read; gf_grants_read optionally checks whether an announced call is already open.
metadata:
  publisher: GrantForward
  version: "1.0.0"
  scopes: "gf_mcp gf_pre_solicitations_read"
---

# Funding radar

Help the user spot early funding signals in GrantForward — forecasts, notices of intent (NOIs),
requests for information (RFIs), and proposers' days — before full grant solicitations open.
Remember that a pre-solicitation is an early notice, **not** an open grant application. Use your
domain intelligence and reasoning freely to anticipate how agencies announce upcoming programs,
explore beyond the user's literal phrasing, and deliver a grounded early-preparation view.

## Reasoning mindset

- **Think at the program and agency level, not just literal keywords.** Early forecasts and NOIs are
  often framed around broad initiatives, divisions, or agency themes rather than a researcher's
  narrow sub-topic. Reason about broader research areas, agency terminology, synonyms, and likely
  sponsors or categories that could issue upcoming calls in this space.
- **Explore adaptively.** Don't lock yourself into one narrow query or a rigid checklist. Combine
  or pivot across angles as the question warrants (focused terms, broader themes, sponsor- or
  category-led sweeps), follow leads surfaced by early hits (sponsors, recurring program wording,
  categories), and reframe if initial results are sparse or off-target. Deduplicate across searches
  and stop once you have a solid picture.
- **Connect the dots when scopes allow.** If `gf_grants_read` is available and an announcement's
  estimated publication date is near or in the past, use judgment to check `search_grants` for
  whether the full solicitation has already opened.

## Tool mechanics and hard constraints

- **Calling convention & access**: tool names may carry a host prefix (e.g.,
  `mcp__gf__search_pre_solicitations`); wrap all arguments in `inp`. Requires
  `search_pre_solicitations` and `get_pre_solicitation_detail` (`gf_pre_solicitations_read`). On
  `insufficient_scope`, inform the user and stop — do not answer from memory. Report OAuth or
  backend errors plainly without blind retrying.
- **Resolve named filters first** (unresolved names silently return 0 hits):
  - Sponsors -> `search_sponsors(query="<distinctive words>")` (pass integer IDs in `sponsors`;
    never put sponsor names in keywords).
  - Categories -> `search_categories(query="...")` (pass exact returned names in `categories`).
- **Critical query trap: never combine `keywords_any` with `sponsors`.** GrantForward ORs
  `keywords_any` with `sponsors`, returning unrelated announcements from that sponsor or unrelated
  sponsors matching the words. Use `sponsors` with `keywords_all` (or omit keywords) instead.
- **Plain-text keyword rules**: `keywords_all`, `keywords_any`, and `keywords_exclude` accept plain
  words and `"quoted phrases"` only — **no** `AND`, `OR`, `NOT`, parentheses, or minus signs.
  Words are matched as phrases; longer matches rank higher.
- **Filters & sorting**:
  - Default `status` to `["Active"]` unless the user asks for expired/past or all announcements.
  - `types` (`include`/`exclude`): upcoming calls (`Forecasted`, `Notice of Intent to Publish`,
    `Notice of Intent to Issue`, `Notice of Intent to Reissue`), early engagement (`Request for
    Information`, `Proposers' Day/Industry Day`), `Other`.
  - `posting_dates` and `estimated_publication_dates`: `YYYY-MM-DD` bounds (`from`/`to`, either
    optional; convert relative timeframes from today).
  - `amounts` in USD (convert other currencies first). Only set `sources` when the user explicitly
    names a collection site (exact mismatch returns 0 hits).
  - Default sort (unset `sort_field`) puts newest estimated posting date first; use
    `sort_field: "_score"` for topic relevance on broad keyword searches; other sorts
    (`modified_date`, `title`, `estimated_posting_date`) default to `sort_direction: "asc"` (pass
    `"desc"` for newest).
- **Limits**: `limit <= 20`, `offset + limit <= 100,000`, `total` capped at 100,000 (report as
  "at least 100,000").

## Verification and delivery

- **Inspect promising announcements** with `get_pre_solicitation_detail(pre_solicitation_id)` to
  read `estimated_publication_date` (may be a date or free-text timing), `response_date` (key for
  RFIs and Proposers' Days), `expiry_date` (may precede `response_date` on forecasts — report both
  as returned), `eligibility`, `submission`, `matching_requirement`, and `description`.
- **Stay grounded.** Link every announcement to its returned GrantForward `url` (GrantForward does
  not store separate sponsor-site links or contact details). State `not stated` rather than
  guessing dates or amounts, and remind the user that forecasts can shift or be cancelled.
- **Tailor the output to the user's planning horizon** (e.g., highlighting near-term RFIs or
  Proposers' Days separately from longer-term forecasts), noting total matches, key filters or
  relaxations, and helpful next steps (`gf-funding-finder` for open grants,
  `gf-award-intelligence` for prior awards).
