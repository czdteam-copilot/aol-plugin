---
name: gf-grant-fit-check
description: Audit eligibility, scope alignment, and suitability of specific GrantForward funding opportunities against an applicant's profile, or compare candidate grants side by side. Use whenever the user provides grant IDs, titles, or GrantForward URLs and wants to evaluate eligibility, check constraints and deadlines, compare candidates, or decide whether to pursue a grant. Fetches full grant records, evaluates key eligibility dimensions without guessing unstated requirements, flags limited submissions, and optionally enriches with precedent awards and sponsor context when those scopes are available. For discovering new grants from scratch use gf-funding-finder.
compatibility: Requires the GrantForward (GF) MCP server and the gf_mcp scope, plus gf_grants_read; gf_awards_read and gf_sponsors_read add precedent award and sponsor context when granted.
metadata:
  publisher: GrantForward
  version: "1.0.0"
  scopes: "gf_mcp gf_grants_read"
---

# Grant fit check

Evaluate whether specific GrantForward funding opportunities fit an applicant's profile and project,
and help the user compare, prioritize, or make a go/no-go decision. Think like an experienced grant
advisor: base every judgment on full grant records, reason carefully about practical fit and hidden
risks (timeline, limited-submission hurdles, scope alignment, real precedent), clearly separate
confirmed facts from unstated fine print, and adapt the depth and format to the user's question.

## Reasoning mindset

- **Locate targets flexibly.** When the user gives `grant_id` values (or GrantForward URLs with
  `grant_id=<id>`), fetch them directly with `get_grant_detail`. When they give titles, informal
  program names, or vague descriptions, use your domain knowledge (official program names, acronym
  expansions, likely sponsor resolved via `search_sponsors`, or distinctive topic terms — leaving
  `status` unset in case a grant is already closed) to locate and confirm the exact record.
- **Evaluate holistically, not as a mechanical checklist.** Weigh the dimensions that actually
  decide fit for this applicant — status and realistic timeline, applicant/organization type,
  career stage, location and citizenship, project scope and funding mechanism, budget alignment,
  and limited-submission caps (`is_limited: true`, which usually require an earlier internal
  competition). Ask a brief clarifying question only if neither a grant nor meaningful context was
  provided; otherwise audit against what is known and flag unknown applicant attributes to confirm.
- **Use precedent and sponsor context smartly when available.** If `gf_awards_read` or
  `gf_sponsors_read` is granted and adds real signal (e.g., to gauge whether a project matches what
  the sponsor actually funds, typical award sizes, or recipient profiles), pull precedent awards
  and sponsor mission details — thinking beyond the user's literal pitch wording if narrow keywords
  return few precedent awards.

## Tool mechanics and hard constraints

- **Calling convention & access**: tool names may carry a host prefix (e.g.,
  `mcp__gf__get_grant_detail`); wrap all arguments in `inp`. Requires `get_grant_detail`
  (`gf_grants_read`). On `insufficient_scope: required gf_grants_read`, inform the user and stop —
  do not answer from memory. Handle missing optional scopes (`search_awards`, `get_sponsor_detail`)
  gracefully by noting what was skipped and completing the audit from grant records. Report OAuth
  or backend errors plainly without blind retrying.
- **Public grants only**: a `grant_id` outside GrantForward's public index returns "not found" in
  `get_grant_detail`; report that plainly.
- **Never assume unstated eligibility**: GrantForward's `eligibility` text is a summary. When a
  requirement (citizenship, indirect cost cap, cost-sharing, appointment track, etc.) is absent
  from `get_grant_detail`, mark it to **verify on the official solicitation** rather than assuming
  eligibility.
- **Precedent award query trap**: when calling `search_awards` with `sponsors=[<sponsor_id>]`, use
  `keywords_all` (or omit keywords) — **never combine `keywords_any` with `sponsors`**, because
  GrantForward ORs them. Sort recent awards with `sort_field: "start_date"`,
  `sort_direction: "desc"` and inspect closest matches via `get_award_detail`.
- **Sponsor context**: `get_sponsor_detail(sponsor_id)` provides mission `description` (GrantForward
  does not index sponsor contact details).

## Verification and delivery

- **Inspect full grant records** via `get_grant_detail(grant_id)` (`status`, `earliest_submission`,
  `amount_info`, `is_limited`, `all_types`, `all_applicant_types`, `eligibility`, `description`,
  `categories`, `sponsors`).
- **Distinguish three states clearly** across relevant criteria:
  - **Met**: explicitly supported by returned fields.
  - **Risk / Blocker**: clear conflict or major hurdle (closed status, incompatible applicant/org
    type, limited-submission cap, tight deadline, or scope/budget mismatch).
  - **Verify**: not stated in GrantForward or dependent on official solicitation / institutional
    fine print.
- **Stay grounded & deliver a clear recommendation.** Link every grant to its returned
  GrantForward `url` (never fabricate URLs). Choose the layout that best answers the user's
  question (single-grant verdict, side-by-side comparison, or targeted check), highlight decisive
  reasons and verification items, include precedent/sponsor insights when gathered, and suggest
  natural next steps when helpful (`gf-funding-finder` to widen options, `gf-funding-radar` for
  upcoming calls).
