# Deliverables

Two outputs, one body of verified data:

1. `<slug>-report.md` — always. The source of truth; exports to Word/PDF on request.
2. HTML research map — swarm runs by default, standard runs on request. Built from `<slug>-sources.json`, so it can never say something the report doesn't.

Write `<slug>-sources.json` first (after triage), then the report, then the map.

## sources.json

```json
{
  "question": "…as agreed with the researcher",
  "scope": ["1830–1872", "identity broadly defined", "restricted archives included"],
  "generated": "YYYY-MM-DD",
  "threads": [{"id": "t1", "label": "Slavery, freedom, and the river", "summary": "1–2 sentences"}],
  "items": [{
    "id": "10.xxxx/… or record URL",
    "title": "…", "creators": ["…"], "year": 2004, "lang": "en",
    "type": "article|book|chapter|thesis|collection|report|dataset|other",
    "tier": "essential|useful|peripheral",
    "threads": ["t1", "t3"],
    "note": "one-line annotation",
    "channels": ["CORE", "GRAPH"],
    "access": "LibKey | call no. | online | digitized | finding aid only | on-site, restricted",
    "links": {"libkey": "https://libkey.io/…", "record": "https://…"},
    "relations": [{"to": "<id>", "kind": "responds-to|contests|extends|edits|holds-papers-of"}]
  }],
  "debates": [{"label": "…", "sides": [{"position": "…", "items": ["<id>"]}]}],
  "log": [{"pass": 1, "tool": "search_humanities", "query": "…", "lang": "fr", "results": 14, "kept": 3}]
}
```

`relations` only when a tool result or the item itself supports them (a review that names its target, a Smart Citation, a collection that holds a person's papers). No inferred links.

## Report: `<slug>-report.md`

Prose paragraphs, not bullet dumps; tables only where they carry data. Every work cited carries year and ID; DOIs get `[Check for LibKey Access](https://libkey.io/DOI)`. Leave out sections that don't apply.

```
# {Topic}: Research Report
*Prepared {date} for {patron/researcher, if named} · {N} sources from {M} search passes · search log at end*

## The question
The question as agreed, the scope decisions made at the checkpoints (window, emphasis,
languages, access stance), and any assumptions made without the researcher.

## Overview
2–4 paragraphs: shape and maturity of the literature, the landmark works anchoring it,
the dominant framings and methods.

## Major threads and debates
One subsection per thread (3–6). What the thread argues, key works, how settled it is.
Where scholars disagree, name the positions and who holds them; cite contrasting-citation
evidence when Scite supplied it. Works found by several channels are the trunk of the field;
say so.

## Scholarship in other languages            (when non-English scholarship was searched)
What the French / Spanish / … literature adds or frames differently; key works.

## Primary sources and archives               (when archives were searched)
| Repository · Collection | Dates | Extent / languages | Access | Why it matters |
Access is one of: digitized (link) · partly digitized · finding aid only · on-site / restricted.
Follow with prose on which collections justify a visit or a travel-grant application.

## Emerging avenues                            (when FRONTIER ran)
Only trends backed by ≥2 independent recent works, named. Then "Watch items," labeled as such.

## Gaps and open problems
Each gap states its evidence: [searched, little found] with the queries named ·
[named limitation] from a review or study, quoted briefly · [structural] from affiliation or
language data. No evidence, no gap.

## Funding and people                          (when FUND-PEOPLE ran)
Funders with evidence; active researchers framed as "active in this literature," not endorsements.

## Reading list
**Essential** (≤10–12, one line each on why) · **Useful** (one line each) · **Peripheral** (titles).
Include library holdings / access notes. This is the list a Zotero export draws from.

## Not verified
Anything recalled but not confirmed by a lookup, and why it was left out. Omit if empty.

## Method and search log
- Depth used (quick / standard / swarm) and channels dispatched
- Checkpoints: what the researcher decided at each
- Tools used; tools unavailable and the coverage cost
- Verification: items spot-checked and results; retractions/corrections found
- Search log table: | # | Tool | Query | Lang | Results | Kept |
- Date of run and known limits (rate limits, row caps)
```

## HTML research map

A single self-contained page, published as an artifact. Load `artifact-design` first (and `artifact-diagramming` if drawing a graph). Embed sources.json as a `<script type="application/json">` block; render everything from it.

What it must do (the point is the linkages, which the linear report can't show):

- **Threads view** (default): each thread as a section or column with its sources; a source that belongs to several threads appears in each with a marker, and hovering or selecting it highlights its other appearances.
- **Source detail**: selecting a source shows its note, tier, access, LibKey / record links, the channels that found it, and its `relations` as clickable links to the related sources.
- **Debates**: each debate shows its sides with the works on each side, linked to source detail.
- **Archives**: collections with access status, filterable to "digitized" vs. "requires visit."
- **Filters**: type, language, tier, access. Plus a text filter.
- **Search log tab**: the log table, so the method is visible from the page too.
- Works at phone width; light and dark themes. Institutional branding only when the researcher asks for it.

Publish with a short `description`; in chat, one sentence on what the page shows.
