# Tool Notes

Verified shapes and quirks. `academic_search` shapes verified by live calls (July 2026) and against the server source (Sept 2026, which added `search_humanities`). If a field errors, the error names it; fix once from here.

## 1. Resolving tool names (do this once per run)

The same server shows up under different prefixes depending on where the session runs:

| Surface | Example name |
|---|---|
| Desktop app, local MCP | `mcp__academic_search__search_papers` |
| Cloud session linked to the computer | `mcp__remote-devices__academic_search__search_papers` |
| Alternate bridge naming | `mcp__claude-device__lcl-<server>-<tool>` |
| Cloud connector | `mcp__Scite__search_literature` |

Most are deferred: load with ToolSearch before calling. Find by keyword (`+academic_search`, `+library`, `+zotero`, `+scite`), then load everything a pass needs in **one** `select:` call. When local and cloud versions of the same server both exist (Scite), either works; prefer the cloud connector. In a swarm, the orchestrator resolves exact names during recon and pastes them into each agent prompt, since agents start without that knowledge.

If a server's tools can't be found, `mcp__remote-devices__get_device_info` → `localMcpServers` shows whether it is running on the user's machine. Report the actual state; don't guess.

## 2. Routing table

| Need | Primary | Secondary |
|---|---|---|
| English-language scholarship, any field | `search_papers` (merged S2 + OpenAlex) | Scite `search_literature` |
| Natural-language / cross-terminology discovery | `search_papers` `search_type:"semantic"` | — |
| French / Francophone scholarship | `search_humanities` sources `["hal","isidore"]`, query in French | `search_papers` with French terms |
| Spanish / Portuguese / Latin American scholarship | `search_humanities` sources `["clacso"]`, query in Spanish/Portuguese | `search_papers` with Spanish terms; WebSearch (SciELO, Dialnet, Redalyc) |
| French primary sources (BnF) | `search_humanities` sources `["gallica"]` | Browser on gallica.bnf.fr |
| Citation network | `snowball_search`, `get_recommendations` | Scite `citation_graph` |
| Scholarly debate / contested claims | Scite `search_literature` (contrasting Smart Citations) | `snowball_search` forward |
| Books, holdings, local access | Library catalog connector, if any (§5) | WebSearch WorldCat |
| Archives, finding aids, digitized collections | WebSearch / WebFetch (see §7) | built-in browser for portals WebFetch can't render |
| Gray literature, government, trade | WebSearch (site-restricted) | WebFetch the documents |
| Funders, people, institutions | `search_funders`, `get_funder_works`, `get_author`, `enrich_affiliations`, `get_institution` | WebSearch program pages |
| Geographic diversity | `diversity_search`; `search_papers` with `continent` / `is_global_south` | `enrich_affiliations` |
| Verification | `get_paper`; Scite `search_literature` with `dois` | library catalog |
| Researcher's own materials | `zotero_search_library` | Scite `search_collections` |
| Education research | ERIC server, if connected | `search_papers` |

## 3. academic_search (every tool takes a single `params` object)

### search_papers
```json
{"params": {"query": "borderlands identity Texas", "max_results": 10, "response_format": "markdown",
            "sort": "citations", "year_start": 2024, "search_type": "semantic"}}
```
- Only `query` required. Auto-routing: plain → merged S2 + OpenAlex; `search_type:"semantic"` → OpenAlex semantic (max 50, ~1 req/s); geographic filters (`institution_country`, `is_global_south`, `continent`) → OpenAlex; `filter_issn` / `filter_funder` → Crossref; `fields_of_study` / `min_citations` → S2. Force with `routing`.
- `sort:"citations"` with no year filter = landmark pass; `year_start: <now−2>` = frontier pass.
- Keyword and semantic return substantially different sets. Prefer 2–3 tight decomposed queries over one broad one.

### search_humanities (HAL, ISIDORE, CLACSO, Gallica)
```json
{"params": {"query": "frontière Texas Mexique identité", "sources": ["hal", "isidore"],
            "year_start": 1990, "language": "fr", "hal_domain": "shs.hist", "max_results_per_source": 8}}
```
- `sources` default `["hal","isidore","clacso"]`; `gallica` is opt-in (primary sources, not scholarship). Run Gallica separately when its date range differs (`year_start` accepts 800+).
- **Query in the literature's language.** English queries return far less.
- `language`: ISO 639-1 (`fr`, `es`, `pt`, `it`, `la`, `ca`, `oc`, …). `hal_domain`: `shs` (default), `shs.hist`, `shs.litt`, `shs.phil`, `shs.relig`, `shs.art`, `shs.langue`, `shs.class`, `shs.musiq`, `all`.
- Gallica: `gallica_scope` (`metadata` default, `title`, `author`, `subject`, `fulltext`, `all`), `gallica_doc_type` (`book`, `manuscript`, `periodical`, `image`, `map`, …).
- CLACSO harvests Redalyc and Latin American university journals; `clacso_full_text_only` limits to items with files.
- `max_results_per_source` 1–25 (default 5). Results come grouped by source, not merged. **Many records have no DOI**: the record URL is the identifier.

### count_papers
`{"params": {"query": "..."}}` → total (S2). Use in planning/recon to size the literature and choose vocabulary.

### snowball_search
```json
{"params": {"seed_papers": ["10.xxxx/..."], "direction": "both", "min_citations": 5, "max_results": 20}}
```
`direction`: `both` | `citations` (forward) | `references` (backward). Raise `min_citations` (10–25) in big fields, lower (2–5) in small or humanities fields. Falls back to a Crossref title lookup when a seed isn't in S2. Best tool for work that uses different vocabulary.

### get_recommendations
`{"params": {"positive_paper_ids": ["10.xxxx/..."], "max_results": 10}}`. The field is `positive_paper_ids`, not `seed_papers`; optional `negative_paper_ids`. Skews recent and low-citation: good for frontier, weak for landmarks.

### get_paper
`{"params": {"identifier": "10.xxxx/..."}}`. The field is `identifier`. Accepts DOI, S2, arXiv, OpenAlex IDs. Citation counts drift from search results; verify title/year/authors, not counts.

### get_author / get_institution / enrich_affiliations
- `get_author` `{"params": {"query": "Name"}}` (field is `query`). Returns fragmented S2 profiles for one person; merge before reporting metrics.
- `get_institution` `{"params": {"query": "University of Example"}}`.
- `enrich_affiliations` `{"params": {"dois": [...]}}` → institutions (ROR), countries, `diversity_summary`. Feed the ~10 core papers through it for collaborators and structural gaps.

### search_funders / get_funder_works
`{"params": {"query": "National Endowment for the Humanities"}}` then `{"params": {"funder_id": "...", "query": "...", "max_results": 10}}`. Registry "0 works" is misleading; query `get_funder_works` anyway. Crossref only knows deposited funding: absence ≠ no funding; complement with WebSearch of program pages.

### get_journal / get_journal_works
`{"params": {"issn": "..."}}`; `{"params": {"issn": "...", "query": "...", "max_results": 10}}`.

### diversity_search
`{"params": {"query": "...", "include_global_south": true}}`. Does **not** accept `max_results`. Several OpenAlex calls under the hood: watch the rate limit.

## 4. Scite

- `search_literature`: `term` (Boolean, phrases, proximity), `limit` (keep 10–25), `date_from`/`date_to`, `paper_type`, `contrasting_from`, `dois` (metadata lookup without `term`; full-text excerpts with `term`). Returns abstracts, Smart Citation snippets classified supporting / contrasting / mentioning, `editorialNotices`, and access links.
- **Debate mapping:** papers with many contrasting citations, and the contrasting snippets themselves, are direct evidence of where scholars disagree. Strongest in the sciences and social sciences; thin for humanities monographs.
- `citation_graph`: traversal from seed DOIs with supporting/contrasting intent per edge. Check its schema on load.
- `read_fulltext`: paginated body text for open-access papers.
- `bibliography`: formats references for cited DOIs from stored metadata.
- `report_citations`: **required once at the end** of any answer that used Scite, listing included and excluded sources with reasons. `citation_report` produces a PRISMA-style screening summary when the researcher wants one.
- Payloads are heavy: keep Scite inside subagents during swarms.

## 5. Library catalog (optional, set up per library)

No catalog connector ships with this skill. If the researcher's library has one (for example, an MCP server for Ex Libris Primo), find its tools by keyword, read their schemas on load, and use them for monographs and holdings checks, not for relevance ranking. Pass catalog links through, and note any collections the catalog doesn't cover.

Without a connector, use WebSearch on WorldCat (search.worldcat.org) to confirm books, and say in the report that local holdings were not checked.

## 6. Zotero

- `zotero_search_library` `{query, field: everything|title|creator|tag|fulltext, limit}`: check what the researcher already has.
- `zotero_batch_create` `{items: [{item_type, title, authors: ["A B"], date, doi, publication, abstract, url}], collection, tags}`: max 50 per call; `zotero_import_bibtex` for large batches. Only after the researcher reviews the list and picks essential vs. comprehensive. Trust success messages.
- `zotero_create_collection`, `zotero_add_tags`, `zotero_create_note` (good for attaching the search log to the collection).

## 7. Archives and primary sources (WebSearch / WebFetch / browser)

Academic indexes barely see archives. Search for finding aids and digitized collections directly; prefer the repository's own collection page as the citation.

- **Aggregators:** ArchiveGrid (finding aids across many US repositories), WorldCat (archival materials format), DPLA, HathiTrust, Internet Archive, Chronicling America (US newspapers), Europeana.
- **French:** Gallica (via `search_humanities`), FranceArchives, Calames (manuscripts in French higher-ed libraries), CCFr.
- **Spanish / Hispanic:** PARES (Spanish state archives), Biblioteca Digital Hispánica (BNE), national and state archives of the relevant Latin American country.
- **Regional US:** state archives, university special collections, and statewide portals (search "<state> digital archive finding aids").
- Pattern: WebSearch `"<topic>" papers finding aid` and `"<family/person> correspondence" collection`, then WebFetch the finding aid for extent, dates, language, digitization status, and access restrictions.
- When WebFetch can't render a portal (JavaScript search pages), use the built-in browser and read the results page as text.

## 8. Substitution table

| Missing | Substitute | Coverage cost (put in method note) |
|---|---|---|
| academic_search | Scite `search_literature` + WebSearch + library catalog | Lose snowball, recommendations, funders, semantic search, HAL/ISIDORE/CLACSO/Gallica |
| `search_humanities` only | WebSearch with site filters (hal.science, isidore.science, openedition.org, persee.fr, cairn.info, redalyc.org, scielo.org, dialnet.unirioja.es) | Unsystematic, no counts |
| Scite | `search_papers` + `snowball_search` forward | No contrasting-citation evidence for debates |
| snowball_search | Scite `citation_graph`, or `get_recommendations` | Weaker graph coverage |
| Library catalog | WebSearch WorldCat | No local availability |
| Agent tool | Run channels sequentially in main thread with halved caps | Slower; watch context |
| Consensus (if ever connected) | Optional extra CORE source; very token-heavy, subagents only; pass through any sign-up message it returns | — |
