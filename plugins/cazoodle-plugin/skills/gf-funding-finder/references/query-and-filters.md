# Query and filter reference (`search_grants`)

Detailed contract for `topic` keyword expressions and structured filters in `search_grants`.

## 1. Keyword objects (`topic`)

Use a keyword object when specific terms or programs must appear, or when `sort_field` is needed.
Keywords describe the **topic only** — keep sponsor names, IDs, dates, amounts, and places in their
dedicated filters (exception: adding a place name as a keyword when specifically targeting
place-restricted grants rather than `"Unrestricted"` ones).

- Each term is matched as an **exact phrase** in the grant title and description. Common stopwords
  are ignored.
- Put **one concept per term**; keep a multi-word phrase as a single string without quotes or
  boolean operators.

### Simple form (`Keywords`)

```json
{
  "all": ["core term", "multi-word concept"],
  "any": ["synonym one", "synonym two"],
  "none": ["excluded term"]
}
```

- `all`: every term must match.
- `any`: at least one term must match.
- `none`: excludes grants matching any listed term.
- The three lists are combined with AND.

### Nested form (`KeywordsQuery`)

Use `root_group` for nested AND/OR logic (such as multiple synonym groups combined with AND):

```json
{
  "root_group": {
    "operator": "AND",
    "terms": [
      {"value": "core concept", "required": true},
      {"value": "excluded concept", "excluded": true}
    ],
    "groups": [
      {
        "operator": "OR",
        "terms": [
          {"value": "variant one"},
          {"value": "variant two"}
        ]
      }
    ]
  }
}
```

Rules for `KeywordGroup`:

- Mark must-match terms `"required": true`.
- Put alternatives/synonyms as plain terms (neither `required` nor `excluded`) inside a nested
  `"OR"` group; at least one plain term in an OR group must match.
- A term cannot have both `"required": true` and `"excluded": true`.
- An `"excluded": true` term applies to its whole group; a group itself cannot be negated.

## 2. Filter specifics

### `applicant_types`

There is **no** `exclude` list on `applicant_types`. To exclude a type, pass its `"Not for ..."`
value in `include`.

Validation rules enforced by the server:

- Never combine a type with its own `"Not for ..."` form.
- Never combine `"Any Individuals"` with `"Not for ..."` individual roles (`Undergraduate`,
  `Graduate`, `Investigator`, `Early Career`, `Senior`, `Other Individuals`), nor
  `"Not for Any Individuals"` with any of those roles.
- Never combine `"Any Organizations"` with `"Not for ..."` organization roles (`Academic
  Institution`, `Non-profit Organization`, `Commercial`, `Governmental Organization`, `Other
  Organizations`), nor `"Not for Any Organizations"` with any of those roles.

### `applicant_locations` and `activity_locations`

- Always resolve place names with `resolve_locations` (1–20 places per call) and pass returned
  `'Country'` or `'Country/State/County/City'` strings verbatim. Skip any `null` result.
- Locations are hierarchical: including a narrower region also matches grants open to its parent
  region; excluding removes only that exact place.
- `*` and `?` are plain characters, not wildcards.
- `include_unspecified` defaults to `true` (keeps grants that state no location). Even with
  `include_unspecified: false`, grants marked `"Unrestricted"` are **always** kept when `include` is
  set.

### `deadlines` vs `relative_deadline`

- `deadlines`: `{"from": "YYYY-MM-DD", "to": "YYYY-MM-DD"}` — both bounds required, `from <= to`.
- `relative_deadline`: `{"type": "within" | "from", "direction": "next" | "last", "count": N, "unit": "day" | "week" | "month"}`. Replaces `deadlines` if both are set.
- Both apply to `Open` and `Closed` grants; `Continuous` grants have no deadline and are kept
  whenever `"Continuous"` is in `status`.

### `amounts`

- USD only; convert other currencies before calling.
- Matched by range overlap (`min <= max` when both set).
- `include_unspecified` defaults to `true`.

### Limits and sorting

- `limit`: 1–20 per page.
- `offset + limit <= 50000` (larger values are rejected with the max allowed offset, not truncated).
- `total` is capped at 50,000.
- `sort_field` values: `earliest_submission`, `added_date`, `amount_per_grant_max`,
  `sponsors_sort`, `title_sort` (ignored when `topic` is a semantic string). `sort_direction`
  defaults to `asc`.
