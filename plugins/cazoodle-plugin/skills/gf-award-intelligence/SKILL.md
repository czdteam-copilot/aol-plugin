---
name: gf-award-intelligence
description: Analyze past and ongoing funded awards (grants already given) in GrantForward to understand what sponsors actually fund, benchmark award amounts, identify funded institutions and principal investigators, or review a researcher's or organization's funding history. Use whenever the user asks about funded projects, sponsor funding patterns, award size benchmarks, or recipient and PI track records. Resolves sponsors and categories, avoids keyword/sponsor OR traps, inspects abstracts of representative awards, and delivers grounded analysis with clear sample caveats. For open grants to apply for use gf-funding-finder; for upcoming forecasts use gf-funding-radar.
compatibility: Requires the GrantForward (GF) MCP server and the gf_mcp scope, plus gf_awards_read.
metadata:
  publisher: GrantForward
  version: "1.0.0"
  scopes: "gf_mcp gf_awards_read"
---

# Award intelligence

Analyze past and ongoing funded awards in GrantForward to reveal what sponsors actually fund in
practice: funding levels, supported themes, recipient organizations, and investigator track
records. Remember that an **award** is a grant already given — not an open opportunity to apply
for. Think like a sharp research analyst: look beyond the user's literal phrasing, explore the
evidence from the angles that best answer their underlying question, and keep every insight
strictly grounded in retrieved records and explicit sample boundaries.

## Reasoning mindset

- **Look beyond literal wording.** Funded project titles and abstracts use varied technical terms,
  acronyms, and agency-specific program names, and PIs or organizations appear under multiple name
  variants. Use your domain knowledge to think of synonyms, adjacent sub-fields, likely sponsors or
  categories, and name formats — then test and verify against GrantForward records.
- **Explore and triangulate adaptively.** Don't treat a single query or single sort order as the
  whole picture. Depending on the analytical question, combine complementary angles (e.g.,
  alternative terminology, sponsor/category sweeps, or checking both `desc` and `asc` ends for
  amount benchmarks), mine strong hits for `program_title`, `categories`, `cfda_number`, and
  sponsors to follow leads, and reframe if a narrow search misses the real landscape. Deduplicate
  across passes and stop when the pattern is clear.
- **Read beyond titles.** Titles alone can mislead; inspect abstracts on representative awards to
  understand what was actually funded before drawing conclusions.

## Tool mechanics and hard constraints

- **Calling convention & access**: tool names may carry a host prefix (e.g.,
  `mcp__gf__search_awards`); wrap all arguments in `inp`. Requires `search_awards` and
  `get_award_detail` (`gf_awards_read`). On `insufficient_scope`, inform the user and stop — do not
  answer from memory. Report OAuth or backend errors plainly without blind retrying.
- **Resolve named filters first** (unresolved names silently return 0 hits):
  - Sponsors -> `search_sponsors(query="<distinctive words>")` (pass integer IDs in `sponsors`;
    never put sponsor names in keywords).
  - Categories -> `search_categories(query="...")` (pass exact returned names in `categories`).
- **Critical query trap: never combine `keywords_any` with `sponsors`.** GrantForward ORs
  `keywords_any` with `sponsors`, returning unrelated awards from that sponsor or unrelated
  sponsors matching the words. Use `sponsors` with `keywords_all` (or omit keywords) instead.
- **Plain-text keyword rules**: `keywords_all`, `keywords_any`, and `keywords_exclude` accept plain
  words and `"quoted phrases"` only — **no** `AND`, `OR`, `NOT`, parentheses, or minus signs. They
  match title, program, abstract, and program manager.
- **Filters & sorting**:
  - `recipients` (organizations) and `principal_investigators` (people): each entry must match all
    its words; multiple entries are ORed. Investigator names are commonly stored as `"LAST, FIRST"`.
  - `status`: `Ongoing`, `Finished`, or `Unspecified`; leave unset for all.
  - `start_dates`: `YYYY-MM-DD` bounds (`from`/`to`, either optional; convert relative timeframes
    from today).
  - `amounts`: awarded amount in USD (`min`/`max`, either optional; convert other currencies first).
  - `types` (`IncludeExclude` of fixed award types such as `Research Project`,
    `Fellowship/Scholarship/Dissertation`, `Training/Course`, `Equipment/Facility/Organization`,
    `Collaboration/Cooperative Agreement`), `categories`, `cfda_numbers`.
  - Unset `sort_field` ranks by relevance. When `sort_field` is set (`award_title`, `start_date`,
    `awarded_amount`), `sort_direction` defaults to **`asc`** — pass `"desc"` for newest or largest.
- **Limits**: `limit <= 20`, `offset + limit <= 100,000`, `total` capped at 100,000 (report as
  "at least 100,000").

## Verification and delivery

- **Inspect representative records** with `get_award_detail(award_id)` to examine `abstract`,
  `program_title`, `categories`, `cfda_number`, and `fiscal_year`. Fetch extra pages (`offset > 0`)
  when needed to validate a pattern.
- **Stay grounded and honest about sample boundaries.** Link every award to its returned
  GrantForward `url` (no separate sponsor-site URL exists) and mark null fields as `not stated`.
  Always scope observed patterns, medians, ranges, or counts to the **retrieved sample** whenever
  `total` exceeds the records inspected — never present page-level figures as full-index statistics.
- **Deliver actionable analysis** tailored to the user's question: direct answer with total matches
  and key filters/relaxations, grounded highlights with links, sample-scoped takeaways, and useful
  next steps (`gf-funding-finder` for open calls, `gf-funding-radar` for upcoming forecasts,
  `gf-sponsor-intelligence` for sponsor dossiers).
