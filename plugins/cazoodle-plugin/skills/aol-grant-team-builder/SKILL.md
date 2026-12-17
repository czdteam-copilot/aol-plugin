---
name: aol-grant-team-builder
description: Assemble a research team for a grant or funding opportunity with the Academic Online (AOL) MCP tools, and match lists of funding opportunities to researchers. Use this whenever the user wants to put together a proposal team; find co-PIs, co-investigators or senior personnel; staff the expertise a solicitation requires; decide who at their institution should apply for a call; or route a batch of funding opportunities (NSF, NIH, DOE, foundations) to the right faculty. Use it even if the user only pastes a solicitation, names a GrantForward grant, or asks "who should be on this proposal". It turns the opportunity into expertise roles, searches inside and outside the institution, vets candidates on recent work and funding, checks team cohesion, and delivers a role coverage matrix with primary and backup picks. With the GrantForward (GF) MCP server connected, it also reads the opportunity and precedent awards there. Invitation emails go through aol-research-outreach, and nothing is sent without explicit approval.
compatibility: Requires the Academic Online (AOL) MCP server and the aol_mcp scope, plus aol_researchers_read; profile_info for 'my institution'. Optionally, the GrantForward (GF) MCP server with gf_mcp and gf_grants_read reads the opportunity record; gf_awards_read, gf_pre_solicitations_read and gf_sponsors_read add award history, forecasts and sponsor context.
metadata:
  publisher: Academic Online
  version: "1.3.0"
  scopes: "aol_mcp aol_researchers_read profile_info"
---

# Grant team builder

Reviewers judge a team on three questions. Does every aim have a credible owner? Have these people
worked together? Can this team deliver? Build the team the same way: from the opportunity's
requirements to roles, and from roles to candidates backed by evidence.

## Ground rules for AOL tools

- Tool names may carry a host prefix (for example `mcp__aol__search_researchers`).
  Put every argument inside the single `inp` object. `get_current_user_profile` and
  `get_current_user_affiliations` take `{}`.
- Reuse returned IDs, and resolve names with `suggest_researcher_names` or `search_researchers`
  before reading records.
- An error is not "no matches". Before using a result, check `isError` and any payload `error` or
  `error_code`. Report denials and failures plainly, and name any missing scope.
- A `null` metric is unavailable or masked. Write "n/a", and never read it as weak.
- Link every person named to their `academic_online_url`. Never build or guess URLs.
- A search hit or recommendation shows topical fit only. It says nothing about availability,
  eligibility or interest, so present candidates as leads to confirm.

## GrantForward tools (optional)

The GrantForward (GF) MCP server holds the funding side: grants (open calls), pre-solicitations
(calls to come), awards (grants already given) and sponsors. AOL holds the people. When both are
connected, read the opportunity from GF and build the team in AOL. The parts marked **With GF**
below need it; everything else works without it.

- **Check first.** GF is connected when tools such as `search_grants` and `get_grant_detail` are
  in the tool list, often under another host prefix (for example `mcp__gf__get_grant_detail`).
  If they are missing, skip the **With GF** parts and work from what the user provides. Mention
  GF only if the user asked for a GF record you cannot read.
- **Scopes are per tool.** A call without its scope answers
  `insufficient_scope: required <scope>`. Name the scope, skip that part and carry on. Don't
  retry, and don't fill the gap from memory.

  | GF tools | Scope |
  |---|---|
  | `search_grants`, `get_grant_detail` | `gf_grants_read` |
  | `search_awards`, `get_award_detail` | `gf_awards_read` |
  | `search_pre_solicitations`, `get_pre_solicitation_detail` | `gf_pre_solicitations_read` |
  | `get_sponsor_detail` | `gf_sponsors_read` |
  | `search_sponsors` | any one of the four |

- **Same calling convention.** Every argument goes inside `inp`, and `limit` is at most 20.
- **IDs don't cross servers.** GF grant, sponsor and award IDs are integers and mean nothing to
  AOL. GF has no researcher records: people appear only as name text on awards.
- **Resolve sponsors first.** `search_sponsors(query="<distinctive words>")` returns the integer
  ID that the `sponsors` filters take. A sponsor name typed as a keyword silently matches nothing
  useful.
- **Award and pre-solicitation keywords** (`keywords_all`, `keywords_any`, `keywords_exclude`) are
  plain words and `"quoted phrases"`, with no `AND`, `OR`, `NOT` or parentheses. Never combine
  `keywords_any` with `sponsors`: GF ORs the two. Use `keywords_all` with `sponsors`.
- **Sorting.** `sort_direction` defaults to `asc`; pass `"desc"` for newest or largest first.
- **Stay grounded.** Link every grant, award and pre-solicitation to its returned `url`, and write
  "not stated" for a null field. GF's `eligibility` text is a summary: mark any rule it doesn't
  state as "verify on the official solicitation".
- For the identity of "me", keep using AOL's `get_current_user_profile`. GF's `get_current_user`
  returns only the token's subject and scopes.

## Pick the mode

- **One opportunity, build a team**: follow Steps 1-7.
- **Many opportunities** (a funding newsletter, a list of calls, or a GF search), deciding who
  should hear about each: go to [Batch matching](#batch-matching).
- **A project idea but no opportunity yet**, with GF connected: find the opportunity first. Follow
  the `gf-funding-finder` skill if it is available. Otherwise call
  `search_grants(topic="<one-sentence objective>", status=["Open", "Continuous"])`, let the user
  pick a call, and then follow Steps 1-7.

## 1. Capture the opportunity

Pull these from the user's text, the solicitation, or a URL if the host can read web pages:

- sponsor and program
- deadline and funding level
- team rules: PI eligibility, limits on senior personnel, multi-institution requirements, and
  required roles such as an evaluator, a community partner or an industry partner
- review criteria
- the project idea or aims

Ask only for what blocks the search, usually the project focus and whether external members are
allowed. Assume the rest and state the assumptions.

**With GF**, read the record instead of asking the user for facts it holds:

| The user gives | Call |
|---|---|
| A grant ID, or a GrantForward URL with `grant_id=<id>` | `get_grant_detail(grant_id=<id>)` |
| A title or program name | `search_grants(topic={"all": ["<distinctive phrase>"]})` with `status` unset, so closed calls are found too. Narrow with `sponsors={"include": [<sponsor id>]}`. Then `get_grant_detail`. If several records fit, ask which one. |
| A call that isn't open yet | `search_pre_solicitations(keywords_all="<topic>", status=["Active"])`, then `get_pre_solicitation_detail`. Report `estimated_publication_date` as returned, and say that forecasts can shift or be cancelled. |

How to use the grant record:

- `sponsors`, `status`, `earliest_submission` (the deadline) and `amount_info` fill the first two
  items above. A `Continuous` grant has no deadline. If `status` is `Closed`, say so and ask
  whether to plan for the next cycle.
- `description` and `categories` feed the roles in Step 2. `eligibility`, `all_applicant_types`
  and `all_types` feed the team rules.
- `is_limited: true` means a limited submission: the institution may send only a capped number of
  proposals, usually chosen by an internal competition. Put it in Gaps and risks, with the advice
  to contact the research office before recruiting external partners.
- GF rarely states senior-personnel limits or multi-institution requirements. Take them from the
  solicitation text if the user gave it; otherwise list them under "verify".

## 2. Turn requirements into roles

Write a role table before searching:

| Role | Why the proposal needs it | Search concepts (2-5) | Must-haves | Internal / external |
|---|---|---|---|---|

Typically 3-6 roles. Include the PI: read their profile with `get_current_user_profile` (or
`get_researcher_profile` for a named PI) and don't recruit for expertise the PI already covers.
Search concepts should be specific: "clinical decision support" and "EHR phenotyping" find better
people than "health".

To draft them from a solicitation, project summary or the grant's `description`, call
`extract_research_keywords(text="<that text>")`. Its candidates are broad and unverified: read
each `definition`, keep only the concepts the text is actually about, preferring `wording`
evidence, and drop wrong senses. Only levels 0-3 are the verified glossary and level 4 holds
common noun phrases, so take specific concepts in the order level 3, 2, 4, 1, 0, the order
the list comes in. Assign the kept concepts to roles. Show the user the roles and kept concepts, 
never the candidate list.

**With GF** (`gf_awards_read`), check what the sponsor has already funded in this area before
fixing the roles:

- Call `search_awards(sponsors=[<sponsor id>], keywords_all="<core topic>",
  sort_field="start_date", sort_direction="desc")`.
- Read 2-3 close matches with `get_award_detail`: the `abstract` and `program_title` show which
  kinds of expertise funded projects combined, `awarded_amount` shows a realistic scale, and
  `recipients` shows which organizations won.
- Add a role when funded projects consistently include expertise the draft table lacks.
- These few awards are a sample. Say "in the N awards read", never "the sponsor always".
- `get_sponsor_detail(sponsor_id)` adds the sponsor's mission `description` when the fit to the
  sponsor is in doubt.

## 3. Search per role, through several channels

| Channel | Call | Notes |
|---|---|---|
| Whole-project fit | `search_researchers(research_interests=[<every concept kept in Step 2>])` | Check `extracted_keywords` to see what was searched. |
| Per role | `search_researchers(keyword_query={"must": [...], "should": [...]}, institution_id=<own>)`, or `exclude_institution_ids=[<own>]` for external roles | Add `positions`, `seniorities` and `states` as the rules require. `page_size` 20-30. |
| Strongest internal people per topic | `rank_researchers(institution_id or unit_id, subject_area or subject_areas, year_range: "last_5_years", top_k: 5-10)` | Needs an explicit scope: take it from `get_current_user_affiliations`, and ask which one if several fit. Pass exactly one of `subject_area` or `subject_areas`. |
| External partners with a sponsor track record (**with GF**) | GF `search_awards(sponsors=[<sponsor id>], keywords_all="<role concept>")`, then AOL `search_institutions` for a recurring `recipients` name, then `search_researchers(keyword_query=..., institution_id=<that institution>)` | For external roles only. A recipient name is text: confirm the AOL institution before searching in it. |

With GF, draft the search concepts from the grant's `description` as in Step 2.
`recommend_researchers_to_grants` is for routing many opportunities
([Batch matching](#batch-matching)); for one team, the channels above give richer results.

Merge the candidates for each role by `id`.

## 4. Vet the candidates

For the top 2-4 candidates per role:

- `get_researcher_profile`: position, department and `research_keywords`.
- `get_researcher_publications` with `page_size` 5-10: recent work that matches the role. Record
  one concrete title and year.
- `get_researcher_grants`: prior awards from the **same sponsor** are a strong plus. Several large
  active awards can mean limited capacity; flag that, but don't assume it.
- **With GF** (`gf_awards_read`), cross-check the sponsor track record of the primary picks:
  `search_awards(principal_investigators=["<Last>, <First>"], sponsors=[<sponsor id>])`. GF
  usually stores investigators as "LAST, FIRST". Add `status=["Ongoing"]` to see current load.
  - GF matches a name, not a person. Count an award for a candidate only when its `recipients`
    include an institution from their AOL profile or `get_researcher_experience`, and its topic
    fits their field. Otherwise report it as "possible match, unconfirmed", or leave it out.
  - The same award can appear in both AOL and GF. Count it once.
  - An empty result is not evidence of no funding: name spellings vary, and GF may not hold the
    award.
- `get_researcher_experience(section: "honor_award")` when distinctions matter, for example career
  awards for early-career co-PIs.

PI and co-PI eligibility depends on institutional policy. Flag the position (for example
"Assistant Professor (tenure-track?)") for the user to confirm instead of deciding it.

## 5. Check team cohesion

Prior joint work strengthens a proposal. Call `get_researcher_collaborators` for the PI with
`page_size: 50`. If the core team is small, do the same for each core member. Then note existing
co-authorships among the proposed members: "has published with the PI (N joint papers)" versus
"new collaboration". Some new ties are fine; a team of strangers is a weakness worth naming.

## 6. Compose the team

Pick a primary and a backup for each role, and balance:

- coverage of every role without duplicating expertise
- career stages (senior credibility plus early-career investigators)
- the internal/external mix the user or sponsor wants
- disciplinary breadth where the call asks for convergence

Stay within the sponsor's size limits.

## 7. Deliver

With GF, open with one line for the opportunity: its title linked to the GF `url`, the sponsor,
`status`, the deadline, the amount, and "limited submission" if `is_limited` is true.

1. **Team at a glance**: `Role | Primary | Backup | Key evidence | Internal/External | Cohesion`.
2. **Coverage matrix**: roles × members, with ● for primary coverage and ○ for secondary.
3. **Member rationales**: 2-3 lines each with concrete evidence (a paper or grant, with year) and
   the AOL link.
4. **Gaps and risks**: uncovered expertise, eligibility questions, capacity flags, and missing
   email addresses.
5. **Next steps**: confirm interest, then outreach. With GF, offer a full eligibility audit of
   the call through the `gf-grant-fit-check` skill if it is available.

Keep the sources apart: people and their records come from AOL and link to `academic_online_url`;
opportunities and awards come from GrantForward and link to their `url`.

If the user asked for invitation emails, follow the `aol-research-outreach` skill. If it isn't
available:

- Write each email from verified facts only.
- Use addresses exactly as AOL returns them, and mark missing ones as missing; never guess them.
- Present the drafts for approval.
- **Don't send or schedule anything until the user approves the exact recipients and text.**

## Batch matching

1. **With GF**, when the user hasn't supplied the list, build it. Call `search_grants` with
   `status=["Open", "Continuous"]` and the user's constraints, for example
   `relative_deadline={"type": "within", "direction": "next", "count": 3, "unit": "month"}`,
   `sponsors={"include": [<sponsor id>]}`, or `is_limited=true` for a limited-submission round.
   For anything more involved, follow the `gf-funding-finder` skill if it is available. Each page
   holds at most 20 grants: report `total`, and agree on how many to route before paging further.
   Then read each chosen grant with `get_grant_detail`, because the search result has no
   description.
2. Normalize each opportunity to an `id`, a `title`, and 4-8 specific `keywords` taken from the call
   text. Avoid generic words such as "research" or "innovation". For a GF grant, use its integer
   `id` and its `title`, and take the keywords from its `description`. Its `categories` are broad
   subject fields: use them as hints, not as the keywords.
3. Call `recommend_researchers_to_grants(grants=[{"id": ..., "title": "...", "keywords": [...]}],
   top_k: 5-10)` with at most 20 grants per call; split longer lists.
   - Matching uses the keywords only; `title` is a label. More specific keywords give more
     discriminating results.
   - `threshold` sets a minimum keyword h-index, which favors established expertise.
   - `exclude_institution_ids` keeps institutions out of the outside lists.
4. Read the output.
   - `grant_matches` is keyed by the grant `id` as a string (a GF grant `12345` comes back under
     `"12345"`). **Inside** means the caller's institution, and **outside** means everyone else.
   - `score` is the **number of the grant's keywords a researcher matches**. It is not a quality
     score, so report it as "matched 4 of 6 topics". `matched_keywords` names them, when the
     server returns it.
   - Each match also carries `position` and `institution_name` when available.
   - `withheld_count` above 0 means that many top matches were left out by the visibility
     policy. Say so in one line; a short list is then not a weak match.
   - If the caller has no institution context, inside lists can be empty; say so.
   - If the payload has `error`, report it as a failure, not as "no matches".
   - If the call fails, say so in the reply and fall back to `search_researchers` (or
     `rank_researchers`) per opportunity with the same keywords, filtered to the caller's
     institution. Label the routing as a fallback: there are no "matched N of M" counts.
5. Spot-check the suggested lead of each opportunity with `get_researcher_profile` and drop false
   positives: a keyword match on a peripheral topic is not a focus. `matched_keywords` shows
   which matches to doubt: one that rests on the call's broadest keywords needs the check most.
6. Deliver a routing table. Put one line above it on how to read the numbers: "matched N of M"
   counts the opportunity's keywords found in a researcher's AOL topics; it is not a quality
   rating. Follow the table with short notes on weak or empty matches:

   `Opportunity | Deadline | Best internal matches (matched/total keywords) | Suggested lead | External partners (if relevant) | Notes`

   With GF, link each opportunity to its `url`, take the deadline from `earliest_submission`
   ("no deadline" for a `Continuous` grant), and add `amount_info` to Notes. For a grant with
   `is_limited: true`, write "limited submission" in Notes and suggest one lead, since the
   institution has to choose among its applicants.
