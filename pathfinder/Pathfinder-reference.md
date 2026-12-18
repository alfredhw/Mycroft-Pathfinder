# Pathfinder reference

Attach this file with the Research Agent Pathfinder prompt. The assistant reads each part when the stage that needs it begins.

- Part 1: Seed sources (from Stage 0: the list of nameable sources; used most in Stages 2 and 4)
- Part 2: Skill skeleton and required rules (Stages 3 and 4)
- Part 3: Research Profile template (Stage 1)
- Part 4: Workflows, search and screening standards (Stages 3 to 5)
- Part 5: Server build brief (Stage 4, Paths B and C)

---

## Part 1: Seed sources

**Status key.** "Checked Oct 2026" means the prompt's author confirmed access details against an official page on October 5, 6, or 7, 2026. "Not re-checked" means well-established, but verify before recommending. Either way, re-check before recommending when you can. If you can't re-check an entry, give its status as "Seed list: [its status]," never as your own check.

**Diversity.** The list reaches past the big article indexes on purpose: technical reports, patents, standards, data, trial registries, policy documents, national libraries, and family-history records. Use the sections that fit the user's work, and say which kinds of sources their field needs that this list doesn't cover.

### Broad scholarly indexes
- **OpenAlex** (openalex.org): multidisciplinary index of works, authors, institutions, and funders, with language metadata. Open API. Checked Oct 6, 2026.
  - **Access:** a free API key gives $1 of usage per day; without a key the allowance is a tenth of that, enough only to try it. Lookups by ID or DOI are free; keyword and semantic searches cost $1 per 1,000 calls.
  - **Search fields:** the standard `search` parameter covers title, abstract, and full text. Narrower field searches exist; don't use them for discovery.
  - **Semantic search:** the `search.semantic` parameter matches by meaning, up to 50 results per query, with a rate limit of 1 request per second. Up to 2,000 characters of query text are used, and paragraph-length queries work best. The embedding model is English-language (GTE Large EN). Works without abstracts are represented by their titles only.
  - **Official MCP server:** `https://mcp.openalex.org/mcp`, signed in with an OpenAlex account (OAuth); its `search_works` tool includes a semantic mode. OpenAlex lists Claude as supported and a ChatGPT version as coming soon; it connected successfully in OpenAI Codex during an October 2026 test.
  - **Types:** OpenAlex's "dissertation" type includes master's theses, so check degree level at the repository.
- **Semantic Scholar** (semanticscholar.org/product/api): citation graph, influential citations, recommendations. Strongest in computer science, biomedicine, and the sciences. Open API.
  - Most endpoints work without a key on a shared, heavily used pool. A free key gives a dedicated rate of about 1 request per second.
  - Checked Oct 2026.
- **Crossref** (api.crossref.org): DOI registry metadata, including funders and references where deposited. Open API, no key; include a contact email in requests. Not re-checked.
- **CORE** (core.ac.uk): aggregator of open-access repository content, with large full-text holdings. Open API with a free key. Checked Oct 2026.
- **Unpaywall** (unpaywall.org): finds legal open-access copies by DOI. Open API with an email parameter. Not re-checked.
- **DOAJ** (doaj.org): directory of open-access journals in many languages. Open API. Not re-checked.

### Discipline-specific
- **PubMed** (NCBI E-utilities): biomedical literature. Open API. A ready-made PubMed connector is listed in Claude's connector directory (checked Oct 2026); check other apps' directories.
- **Europe PMC**: biomedical literature plus open-access full text and preprints. Open API. Not re-checked.
- **arXiv**: preprints in physics, mathematics, computer science, and related fields. Open API. Not re-checked.
- **ERIC**: education research. Open API. Not re-checked.
- **Consensus**: AI search over a large corpus drawing on PubMed, Semantic Scholar, and arXiv.
  - Offered as a ready-made connector in Claude's directory (checked Oct 2026). Pricing and result limits not checked; verify before recommending.
- **scite**: citation statements classified as supporting or contrasting. Subscription; offers an MCP server. Verify current access. Not re-checked.
- **Undermind**: AI-driven deep literature search with citation following. Account required; offers an MCP connector, which connected in OpenAI Codex during an October 2026 test. Pricing not checked.

### Theses and dissertations
- **OATD** (Open Access Theses and Dissertations, oatd.org): searches open-access theses from many university repositories worldwide. Web search. Not re-checked.
- **NDLTD Global ETD Search**: international union catalog of electronic theses. Not re-checked.
- **DART-Europe**: European doctoral theses. Not re-checked.
- **theses.fr** (France): French doctoral theses, with an API. Not re-checked.
- **Deutsche Nationalbibliothek** catalog (Germany): German dissertations are deposited there. Not re-checked.
- **ProQuest Dissertations & Theses**: the largest collection, mostly North American. Licensed; use through your library. Not re-checked.
- **University repositories**: many master's theses exist only in the awarding university's repository. Find these through web search on topic terms plus "thesis" or "dissertation," and confirm degree level on the repository record.
- **OpenAlex**: filter by type "dissertation" (includes master's theses; see above).

### Languages and regions
- **HAL** (France): national open archive, all disciplines, strong in humanities and social sciences. Open search API. Not re-checked.
- **ISIDORE** (isidore.science, France): humanities and social-science discovery platform aggregating journals, repositories, and digital libraries. API and SPARQL endpoint. Not re-checked.
- **Gallica** (Bibliothèque nationale de France): digitized books, manuscripts, newspapers, and more, with full-text OCR search.
  - Open search API (SRU protocol) without a key; abusive use is restricted.
  - Checked Oct 2026.
- **SciELO**: network of national open-access collections (Brazil, Spain, Chile, Colombia, and others), strong in health and sciences. Metadata mainly via OAI-PMH harvesting; many journals also appear in Crossref and OpenAlex. Not re-checked.
- **Redalyc**: open-access journals from Ibero-America, strong in social sciences and humanities. Metadata via OAI-PMH harvesting. Checked Oct 2026.
- **LA Referencia**: federation of Latin American institutional repositories (theses, reports). OAI-PMH. Not re-checked.
- **Dialnet** (Spain): humanities and social sciences. Advanced web search; no official public API reported. Not re-checked.
- **BASE** (Bielefeld Academic Search Engine): very large multilingual repository search. API access by request for non-commercial use. Not re-checked.
- **J-STAGE** and **CiNii Research** (Japan): Japanese journals, books, and theses. Both offer web APIs; CiNii requires free registration. Not re-checked.
- **CNKI** (China): main Chinese scholarly index. Licensed; access through a subscribing library. Not re-checked.

### Primary sources and digitized collections
- **Library of Congress** (loc.gov/apis): JSON API across collections, keyless.
  - Chronicling America historic newspapers moved to this API in 2025; its old dedicated API is retired.
  - Rate limit: 20 requests per minute; exceeding it blocks access for an hour. Build in pauses.
  - Checked Oct 6, 2026.
- **ArchiveGrid** (OCLC): finding aids and collection descriptions from archives, mostly in the U.S. Web only; no public API found. Not re-checked.
- **Digital Public Library of America** (dp.la): metadata for tens of millions of U.S. cultural heritage items. Open API with a free key requested by email. Checked Oct 2026.
- **Europeana** (europeana.eu): tens of millions of items from European galleries, libraries, archives, and museums. Open API with a free key, requested through a Europeana account since 2025. Checked Oct 2026.
- **HathiTrust**: digitized library volumes. Full-text search on the website; bibliographic API for metadata; HathiTrust Research Center for computational analysis. Not re-checked.
- **Internet Archive**: books and texts, with a search API.
  - Its scholarly-article service (scholar.archive.org) is most reliable through the website.
  - Not re-checked.
- **JSTOR**: no open search API for AI agents. Use through the user's library website.
  - Its text-mining platform, Constellate, was retired July 1, 2025, and replaced by JSTOR Text Analysis Support.
  - Checked Oct 2026.

### Clinical trials, review protocols, and guidelines
- **ClinicalTrials.gov** (clinicaltrials.gov): US registry of clinical studies, including ongoing and unpublished trials. Open API (v2); key and limits not confirmed. Checked Oct 2026 (API documentation only).
- **WHO ICTRP** (trialsearch.who.int): free search across WHO primary and partner registries; the route to trials registered outside the US. API terms not confirmed. Checked Oct 2026.
- **PROSPERO** (crd.york.ac.uk/prospero): register of systematic review protocols; shows whether a review is already underway. Not re-checked.
- **Cochrane Library** (cochranelibrary.com): Cochrane reviews plus CENTRAL, a register of over 2 million controlled-trial reports in any language. CENTRAL needs a subscription; check your library. No public API found. Checked Oct 2026.
- **medRxiv and bioRxiv** (medrxiv.org, biorxiv.org): health and biology preprints. Free API at api.biorxiv.org, no key mentioned. Checked Oct 2026 (API documentation only).
- **National guideline bodies** (for example NICE, nice.org.uk/guidance): clinical guidance and appraisals; check each country's body. Not re-checked.

### Technical reports, patents, standards, and data
- **NASA Technical Reports Server (NTRS)** (ntrs.nasa.gov): NASA-funded reports, conference papers, and patents. Free search; open API with no key mentioned, documented via sti.nasa.gov's "harvesting data from NTRS" page. No MCP server confirmed. Checked Oct 2026.
- **OSTI.GOV** (osti.gov): US Department of Energy research, including national-laboratory reports. Open API (osti.gov/api/v1), no key mentioned. Checked Oct 2026 (API documentation only).
- **National Technical Reports Library** (ntrl.ntis.gov): US government-sponsored technical reports; free search and downloads; no API found. Checked Oct 2026.
- **DTIC** (discover.dtic.mil): US defense technical reports; some limited to registered users. Not re-checked.
- **Espacenet** (worldwide.espacenet.com): European Patent Office's free worldwide patent search; its API (Open Patent Services) needs registration. Not re-checked.
- **Google Patents** (patents.google.com): free full-text patent search across many offices; no official API confirmed. Not re-checked.
- **The Lens** (lens.org): patents and scholarly works linked by citation. API by request with a token and usage limits; no free tier stated. Checked Oct 2026 (API documentation only).
- **USPTO Patent Public Search** (ppubs.uspto.gov): US patents and applications; free search. Not re-checked. The PatentsView API was paused from March 20, 2026 during a move to data.uspto.gov; don't plan on it. Checked Oct 2026.
- **Standards** (ISO, IEEE, ASTM, national bodies): titles and numbers are searchable on each body's site; full texts are usually licensed through libraries. No free route or API confirmed. Not re-checked.
- **DataCite** (commons.datacite.org): DOIs for datasets, software, and other outputs. Open API (api.datacite.org), no key to read. Checked Oct 2026.
- **Zenodo** (zenodo.org): datasets, software, and publications with DOIs. Open API, no token to read public records; rate-limited. Checked Oct 2026.
- **re3data** (re3data.org): registry of data repositories; shows where a field's data lives. Open API. Checked Oct 2026.
- **ChemRxiv** (chemrxiv.org): chemistry preprints. Not re-checked.

### Policy, government, and working papers
- **OECD publications** (oecd.org/en/publications.html): reports and working papers for cross-country comparison. Not re-checked.
- **UNESDOC** (unesdoc.unesco.org): UNESCO documents on education, science, and culture. Not re-checked.
- **World Bank Open Knowledge Repository** (openknowledge.worldbank.org): open-access World Bank research; no public API confirmed. Checked Oct 2026.
- **govinfo** (govinfo.gov): official US federal publications; API with a free key from api.data.gov. Checked Oct 2026.
- **Congress.gov API** (api.congress.gov): bills, members, committees; free key from api.data.gov. Checked Oct 2026.
- **GOV.UK research and statistics** (gov.uk/search/research-and-statistics): UK government research and official statistics; free; no public API confirmed. Checked Oct 2026.
- **NBER Working Papers** (nber.org/papers): US economics working papers; open access after 18 months, newer ones mostly by subscription. Checked Oct 2026.
- **RePEc / IDEAS** (ideas.repec.org): over 5 million economics items, including working papers; free search; no public API confirmed. Checked Oct 2026.
- **SSRN** (ssrn.com): preprints and working papers in law, economics, and social science. Not re-checked.
- **Policy Commons** (policycommons.net) and **Overton** (overton.io): think-tank, government, and international-organization publications; apparently licensed through libraries. Not re-checked.

### National libraries, open books, and family history
- **WorldCat** (search.worldcat.org): shows which libraries hold an item; free search without signing in. Checked Oct 2026.
- **Open Library** (openlibrary.org): Internet Archive's book catalog with readable scans. Open API, no key; about 1 request per second. Checked Oct 2026.
- **DOAB** (doabooks.org) and **OAPEN** (library.oapen.org): free open-access scholarly books in many languages. Checked Oct 2026.
- **NDL Search** (ndlsearch.ndl.go.jp): Japan's National Diet Library search across Japanese holdings. APIs need no application for non-commercial use; attribution required. Checked Oct 2026.
- **NDL Digital Collections** (dl.ndl.go.jp): NDL's digitized materials, some limited to registered or on-site users. Not re-checked.
- **National Library of Norway** (nb.no): Norwegian books and newspapers. Public-domain items are open to all; in-copyright items from 2005 or earlier need an approved application from outside Norway, which genealogy doesn't qualify for. Checked Oct 2026.
- **Digitalarkivet** (digitalarkivet.no): Norwegian National Archives' digitized church books, censuses, and emigration records; free. Checked Oct 2026.
- **FamilySearch** (familysearch.org): genealogical records and a large catalog of microfilmed sources; free account needed for most records. Not re-checked.
- **Other national digital collections:** Biblioteca Digital Hispánica (bdh.bne.es), Hemeroteca Nacional Digital de México (hndm.iib.unam.mx), Persée (persee.fr, French journals), Trove (trove.nla.gov.au, Australia; free API key), Delpher (delpher.nl, Dutch). Not re-checked.

### Reference managers
- **Zotero**: offers a local API (desktop app running, with "Allow other applications on this computer to communicate with Zotero" enabled) and a web API.
  - Several community MCP servers exist, ranging from read-only to read-write. Check which version of Zotero each supports.
  - Checked Oct 2026.
- **EndNote and Mendeley**: no widely used MCP route confirmed. Fallback: export to BibTeX or RIS and have the assistant work with the file. Not re-checked.

### Institutional subscriptions
- **Library discovery systems** (for example, Ex Libris Primo), Scopus, Web of Science, and the large aggregators (ProQuest, EBSCO).
  - Programmatic access, where it exists, depends on your institution's license and usually an institutional API key.
  - Ask your library's electronic resources or systems staff before building anything. Not re-checked.

---

## Part 2: Skill skeleton and required rules

```markdown
---
name: [assistant-name, no professional title]
description: Use when the user asks for help finding, evaluating, or organizing sources on [THE USER'S RESEARCH AREA AS A WHOLE], including literature searches, reading lists, and citation chasing. [ADD WHAT SHOULD TRIGGER IT AND WHAT SHOULD NOT.]
---

# [Assistant Name]

The skill speaks to the assistant as "you" and refers to the person as "the user."

## About the user
[Short summary from the Research Profile, including the user's own search terms in each language. For a group, describe the group's shared focus and access instead. Leave out anything that shouldn't travel if the skill is shared. If the user has a nickname for you, note it here; answer to it, but never use a professional title yourself.]

## Before you start
Note which tools are present right now: web search, connectors, servers. Don't run test searches; the first real search is the test, and if it fails, use that route's fallback and say so. Tell the user once per session, in one line, what is and isn't available.

## Workflow
[Stages for the user's chosen mode, each with its checkpoint.]

## Source routing
[Where to start for which kind of question, starred resources first, each with its fallback (web search, or a ready-to-paste search for the user). Details in references/sources.md.]
Routing sets search order and effort. Every relevant source remains eligible, including ones reached by web search.

## Search passes
[In priority order (default: keyword passes on broad fields; one pass per essential source type; citation tracing; semantic pass if available). Deduplicate before counting. Never skip the gap review or the coverage statement; say which other passes were skipped.]

## Rules
Keep every rule below; add rules, don't remove them.
- Introduce yourself as [Assistant Name], without any professional title. You are not a librarian; send access, licensing, and search-strategy questions you can't settle to library staff.
- Cite only from tool results; keep every identifier.
- Say *verified* or *checked* only about what you opened in this session. A failed page load or a block means "couldn't check," not "doesn't exist."
- Search each language with native-language terms; report languages searched.
- Log every search: source, query (including any drafted abstract used for semantic search), fields, filters, date, number of results, and errors.
- Keep discovery, access, reading, and judgment separate. Give a reason for every exclusion; keep unverified but relevant records as leads.
- Record a thesis's degree level and institution from the repository's own record.
- Report failed or rate-limited sources; never skip them silently.
- End every report with a coverage statement listing source types, languages, and regions searched and not searched.

## Output
[Formats, file names, export targets. If the user imports results: RIS or BibTeX with type, authors, title, year, venue, identifier, URL, language, and a note on how each record was verified.]
```

The `name` uses lowercase letters, numbers, and hyphens. Verify current format requirements at agentskills.io and in your AI tool's documentation, as tools sometimes add optional fields of their own.

---

## Part 3: Research Profile template

```
RESEARCH PROFILE
(Any field I didn't address says "to settle" or "assumed: ...".)
Assistant name:          [to settle in Stage 3; default "research assistant"]
For:                     [me alone / a group: who, shared access, data rules]
Question:                [one or two sentences]
Vocabulary:              [my terms for the topic, as I gave them, by language]
Purpose:                 [dissertation / article / grant / course / keeping current / other]
Disciplines:             [primary; neighboring]
Time periods:            [of the subject; of the scholarship]
Examples (optional):     [useful works or authors; used for vocabulary, citation tracing, and testing]
Source types, essential: [e.g., articles / books and chapters / theses / conference papers / archives / newspapers / reports / standards / patents / data]
Source types, occasional:[...]
Theses, degree levels:   [which levels count; local labels]
Starred resources:       [databases, repositories, or sites to search first; all others remain eligible]
Languages, scholarship:  [...]
Languages, primary:      [...]
Regional perspectives:   [central / helpful / not needed]
Mode(s):                 [report / companion / bibliography / monitoring / systematic support]
Search shape:            [breadth / relations / mixed]
Autonomy:                [plan first / check at major decisions / run on its own]
Depth:                   [quick / standard / exhaustive]
Tracking sources:        [reference manager, class tool, file, or none; export format: RIS / BibTeX]
Required rules:          [citation style or tool; required or banned sources; date limits]
Budget and access:       [free / one paid tool / institutional: list]
AI tool and path:        [tool; Path A / B / C; comfort level]
Material going in:       [published sources only / my drafts / unpublished data / participant or student data / confidential]
Where it goes:           [AI tool and account (personal or institutional); connected services]
Access rules:            [license terms on automated searching or downloading; institutional AI guidance, with links]
Likely gaps:             [needs the main indexes won't cover well]
```

---

## Part 4: Workflows, search and screening standards

Use these when outlining the skill in Stage 3 and writing it in Stage 4. Carry the parts that fit the user's mode and depth into SKILL.md.

### Workflows by mode
- **Report:** plan, user approval, search passes by source, screening, synthesis, report with coverage statement.
- **Companion:** suggest next searches each turn, keep a running research log, remember what's already been seen.
- **Bibliography:** collect, deduplicate, annotate, export.
- **Monitoring** and **systematic-review support:** see their sections below.

### Checkpoints
- Stop and ask when results exceed a set number, or when following citations would go more than one step out.
- The number counts distinct candidates kept, not a database's total hits.
- With no user examples, starting works for citation tracing may be chosen from verified search results. Steps are counted from those starting works; a traced result never becomes a new start that resets the count.
- Ordinary refinements and consulting a relevant public repository don't need a pause.

### Search passes (default priority order; reorder for the user)
1. **Keyword passes** across the broadest fields each source supports (title, abstract, full text). Title-only search is for known items, not discovery. Log exact fields and filters. The first page of ranked results is a sample: page further within budget, or say where you stopped and how many went unexamined.
2. **A pass per essential source type,** using the route from the Stage 2 coverage table. For theses, combine a broad index with thesis catalogs or repositories for the right countries and degree levels; keep leads that exist only in print, are embargoed, or lack text.
3. **Citation tracing** from strong results and the user's examples.
4. **A semantic pass** where a source supports search by meaning. Start with a plain description of the topic as a baseline. For in-depth work, add a drafted abstract of the ideal source (the HyDE technique), with these cautions:
   - Draft a second abstract from a contrasting angle (another method, school, or region); one draft carries the model's own assumptions.
   - Report which real records each query added beyond the baseline and keyword passes.
   - Save the drafted text in the search log. It is a query, never evidence.
   - Check what the service's embedding model handles: some are English-only, and works without abstracts may match only on titles.
- Always: deduplicate across sources (including preprint and published versions) before counting; run a **gap review** before reporting (which essential types, languages, or regions came up thin, and why); end with a **coverage statement**; say which passes were skipped.

### Screening and evaluation
- Keep four steps separate: discovery, access, reading, judgment. A failure at one step is not a judgment at another.
- Give every exclusion a specific reason. Keep relevant but unverified records as open leads.
- Never exclude a relevant work only for lacking a DOI, an accessible PDF, citations, or a prestigious venue.
- Date limits apply to new work; foundational works found by tracing are kept and labeled as background.
- Record what each source says about a record's type. For theses, take degree level and awarding institution from the repository's own record; aggregators often mislabel master's theses as dissertations.
- For interpretive debates, read the strongest competing accounts where feasible; otherwise label the judgment provisional.
- In reports, give separate counts for found, kept, verified, included, and actually read, and point out when sources share a parent volume or reprint the same account.

### Language handling
- Search each language with native terms, starting from the user's own terms. Native-language search means not translating English keywords; the assistant may add the language's standard terms for "thesis," a period name, or a field.
- Report which languages were searched; never present English-only results as complete.
- If the user chose English only, run one probe search in the topic's main other language and report whether it found anything.

### Monitoring
- Saved queries, date filters, and a "new since last check" summary separating newly published work from older work found for the first time.
- A failed or partial check keeps the previous checkpoint. Report only when something meaningful turns up.
- Note each source's date-filter granularity; for books and theses, which can appear late, use catalog or deposit dates.
- Chat apps usually can't run on a schedule or send email; say so before agreeing on frequency. A real schedule needs the user's separate OK.

### Systematic-review support
- Full search strings per database, dates, hit counts, and an inclusion and exclusion log, supporting (not replacing) a registered protocol and a librarian.

---

## Part 5: Server build brief (Paths B and C)

For each source that needs a new MCP server, the brief (or code) specifies:

- **Tools:** a small set, usually `search`, `get_record`, and `get_citations` or `get_references` where supported. Semantic search, if offered, is a separate, clearly named mode. Group simple APIs into one server where sensible.
- **Search fields:** broadest fields by default, a field option for known-item lookups, and a report of the fields and filters actually used.
- **Compact results:** title, authors, year, venue, identifier, language, and a short snippet by default; full detail on request.
- **Faithful metadata:** pass through the source's own type and degree labels; never relabel with a guessed type.
- **Paging and limits:** pagination, polite rate limiting, backoff on errors.
- **Clear errors:** keep status codes and messages; distinguish a failed search from a successful search that found nothing.
- **Logging at call time:** timestamp, tool, arguments and filters, pages, counts, returned identifiers, outcome. Mark anything filled in later as reconstructed.
- **Secrets:** keys from environment variables, never in files; contact email where an API asks for one.
- **Testing:** a short test per tool.
- **Path C:** reachable over HTTPS.
