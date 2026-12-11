---
name: gf-sponsor-intelligence
description: Discover, disambiguate, and profile funding sponsors (government agencies, foundations, corporations, international bodies, societies) in GrantForward. Use whenever the user wants to find organizations that fund a research area, learn about a specific sponsor's mission and focus, compare sponsors by active grant volume, or see a sponsor's combined portfolio of open grants, upcoming forecasts, and past awards. Searches by name, country, type, and research interests, disambiguates similar entities, reads sponsor details, and optionally synthesizes cross-domain portfolios when those scopes are granted. For finding specific open grants use gf-funding-finder.
compatibility: Requires the GrantForward (GF) MCP server and the gf_mcp scope, plus gf_sponsors_read; gf_grants_read, gf_pre_solicitations_read and gf_awards_read enrich sponsor profiles with open calls, forecasts and past awards when granted.
metadata:
  publisher: GrantForward
  version: "1.0.0"
  scopes: "gf_mcp gf_sponsors_read"
---

# Sponsor intelligence

Help the user discover relevant funding sponsors, disambiguate organizations, and build grounded
sponsor dossiers in GrantForward. Think like a funding-landscape strategist: use your domain
knowledge to identify both obvious and non-obvious funders, translate user topics into the
canonical interest taxonomy sponsors actually use, and enrich profiles with portfolio evidence when
relevant scopes are available.

## Reasoning mindset

- **Translate topics into funder thinking, not literal queries.** Sponsor `interests` are concise,
  canonical research tags — not project pitches. Reason about core disciplines, parent/adjacent
  fields, application domains, and funder types (agencies, foundations, societies, international
  bodies) that naturally back the work.
- **Combine discovery angles freely.** Don't rely on a single interest query. Pair interest-based
  discovery with hypothesis-driven name lookups (`search_sponsors(query=...)`) for major funders
  your domain knowledge flags as worth checking, and treat neighboring `interests` returned on
  strong hits as clues for follow-up queries. Disambiguate parent agencies, sub-units, and regional
  chapters thoughtfully using `grant_count`, `country`, `type`, `aliases`, and `parent_id`.
- **Synthesize across domains when it adds value.** When profiling specific sponsors, enrich with
  open grants, upcoming forecasts, and past awards if those scopes are granted and relevant to the
  user's decision — skipping any missing scope gracefully without derailing the answer.

## Tool mechanics and hard constraints

- **Calling convention & access**: tool names may carry a host prefix (e.g.,
  `mcp__gf__search_sponsors`); wrap all arguments in `inp`. Full profiling requires
  `get_sponsor_detail` (`gf_sponsors_read`) — note that `search_sponsors` can succeed under other
  domain scopes, so only `get_sponsor_detail` confirms sponsor-profile access. On
  `insufficient_scope: required gf_sponsors_read`, inform the user and stop. For optional portfolio
  calls (`search_grants`, `search_pre_solicitations`, `search_awards`), note any missing scope and
  deliver the rest. Report OAuth or backend errors plainly without blind retrying.
- **Name lookup**: pass distinctive name words (not necessarily the full official title); expand
  acronyms if they return nothing.
- **Interest & filter discovery** (see `references/interest-queries.md` for full matching rules):
  - `query=""` is allowed when other filters are set.
  - `interests`: exact lowercase research-interest tags (ORed).
  - `advanced_interests`: `Keywords` (`all`/`any`/`none`) or `KeywordsQuery` (`root_group`) matched
    against a sponsor's **research interests** (not grant text) — multi-word terms must match an
    interest **exactly**, while single words match any interest containing that word. `*` and `?`
    are literal. Relax multi-word phrases to core words or broader disciplines if results are sparse.
  - `types` (`IncludeExclude`: `Federal/National`, `State/Provincial`, `Foundation`, `Corporate`,
    `Professional Association/Society`, `Academic`, `International`, `Other`) and `countries`
    (common spellings normalized automatically).
  - Returned `interests` list up to 20 tags with **matched ones first**, followed by the sponsor's
    other top interests (unrelated tags later in the list are normal).
- **Limits & latency**: `limit <= 20`, `offset + limit <= 100,000` (rejected if exceeded).
  `sort_field: "grant_count"` is the slowest query — use it on a **single page** (`offset: 0`,
  `limit <= 20`) to surface top funders or disambiguate main entities, never for deep pagination.
  It ranks at most 100,000 matching sponsors, and grant counts refresh every 2 minutes.
- **Optional portfolio queries**:
  - Open grants (`gf_grants_read`): `search_grants(sponsors={"include": [id]}, status=["Open", "Continuous"], ...)`
  - Upcoming forecasts (`gf_pre_solicitations_read`): `search_pre_solicitations(sponsors=[id], status=["Active"], ...)` — **never combine `sponsors` with `keywords_any`** (ORed).
  - Past awards (`gf_awards_read`): `search_awards(sponsors=[id], sort_field="start_date", sort_direction="desc", ...)` — **never combine `sponsors` with `keywords_any`** (ORed).
  - Add topic filtering via `topic` (grants) or `keywords_all` (pre-solicitations/awards) when relevant.

## Verification and delivery

- **Read sponsor details** with `get_sponsor_detail(sponsor_id)` on target or top discovered
  sponsors to ground their mission `description`.
- **Stay grounded.** Link every sponsor to its returned `url` (never fabricate URLs). GrantForward
  does **not** store sponsor emails, phone numbers, or program-officer contacts — state that plainly
  if asked and point to the sponsor's GrantForward `url`.
- **Tailor the presentation** to the user's goal (focused dossier, comparative shortlist, or
  landscape overview): include links, `type`, `country`, `aliases` (when helpful), `grant_count`,
  research `interests`, mission summary, any portfolio findings (or skipped-scope notes), relevant
  caveats, and helpful next steps (`gf-funding-finder`, `gf-award-intelligence`).
