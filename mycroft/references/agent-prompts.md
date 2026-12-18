# Swarm Channels and Agent Prompts

The plan's knowledge-type ratings choose the channels. Dispatch every chosen channel in **one message** (parallel), `subagent_type: "general-purpose"`.

| Rating ≥ 3 (or explicit ask) for… | Channel |
|---|---|
| Peer-reviewed articles | CORE (always, in any swarm) |
| Citation structure / different vocabularies (≥3 seeds found) | GRAPH |
| Recency, emerging work | FRONTIER (merge into CORE for moderate topics) |
| "Debates," "controversies," contested findings | DEBATE |
| Non-English scholarship | LANGUAGES (one agent can cover two languages) |
| Primary sources & archives | ARCHIVES |
| Books, dissertations, gray literature, government | CONTEXT |
| Funders, collaborators | FUND-PEOPLE |
| A thread chosen at the discovery checkpoint | THREAD (one per thread) |

Fill the placeholders: `{TOPIC}`, `{QUESTION}`, `{CONCEPTS}`, `{VARIANTS}` (incl. translations), `{WINDOW}`, `{SEED_DOIS}`, `{TOOLS}` (exact names resolved during recon), `{TOOL_NOTES}` (paste the relevant tool-notes.md sections; agents can't see your context), `{ROW_CAP}`, `{SCOPE_NOTES}` (decisions the researcher made at the plan checkpoint).

Row caps that work: CORE 25, GRAPH 15, FRONTIER 15, DEBATE 12, LANGUAGES 15, ARCHIVES 12, CONTEXT 12, FUND-PEOPLE 10 + 10, THREAD 12. Halve when the main thread is already heavy.

## Shared preamble (prepend to every prompt)

```
You are one channel of a research swarm for a reference librarian. Other agents cover other
channels; do ONLY yours. Work only from actual tool results — never invent, pad, or supply items
from memory. If you find fewer than asked, return fewer and say so.

Researcher's question: {QUESTION}
Scope decisions already made with the researcher: {SCOPE_NOTES}

Load your tools first, in ONE ToolSearch call: "select:{TOOLS}"
Tool notes (verified parameter shapes): {TOOL_NOTES}

RETURN FORMAT — your entire final message:
## Findings
| Title | Creator | Year | Lang | ID | Type | Why it matters (≤15 words) |
- ID = lowercased DOI, else the record/catalog/finding-aid URL. Never leave it blank.
- Type = article | book | chapter | thesis | collection | report | dataset | other
- Max {ROW_CAP} rows, sorted by relevance to the question.
## Channel insights
≤5 bullets: clusters, surprises, vocabulary that worked, what other channels will likely miss.
## Queries run
One line per call: tool · query · filters · results returned · rows kept.
## Caveats
Rate limits, tools unavailable, coverage limits, anything unverified.
No raw tool output, no abstracts, no prose outside this structure.
```

## CORE — canonical scholarship

```
Channel: CORE coverage of {TOPIC}.
1. search_papers keyword, intersection of {CONCEPTS}, max_results 15
2. search_papers keyword, each concept alone, sort "citations", max_results 10 (landmarks)
3. search_papers search_type "semantic": "{QUESTION}", max_results 15
4. Scite search_literature term = best Boolean form of the question, limit 15
   (skip if Scite is not in your tools)
Use {VARIANTS} to cover terminology silos. Dedup by ID. Rank by relevance, then citations.
```

## GRAPH — citation network

```
Channel: citation-graph expansion for {TOPIC}. Seeds: {SEED_DOIS}
1. snowball_search seeds, direction "both", min_citations {2–5 humanities/small fields; 10–25 large}, max_results 20
2. get_recommendations positive_paper_ids = seeds, max_results 10
Mark each row "via forward", "via backward", or "via similarity" in Why it matters.
Channel insights: which finds keyword search would likely MISS (other vocabulary, adjacent field).
```

## FRONTIER — recent work

```
Channel: research frontier of {TOPIC}, roughly the last 24 months.
1. search_papers intersection query, year_start {NOW−2}, max_results 15
2. search_papers search_type "semantic": "{QUESTION} recent approaches", max_results 15
3. get_recommendations from the 2 newest seeds in {SEED_DOIS}, max_results 10
In Channel insights label each pattern:
- EMERGING: ≥2 independent recent works pushing the same direction (name both)
- WATCH: a single notable work, not yet a trend
- CANDIDATE GAP: something recent work names as unstudied (quote the phrase briefly), or a
  query variant that returned almost nothing
```

## DEBATE — where scholars disagree

```
Channel: map the debates within {TOPIC}.
1. Scite search_literature on the core concepts, limit 15; note items with contrasting_from ≥ 3
2. For the 3–5 most contested items, fetch Smart Citation snippets (search_literature with dois
   and a focused term) and record who contests whom, in a sentence each
3. snowball_search forward (direction "citations") on 1–2 field-defining works to find responses
   and critiques; titles with "rethinking," "beyond," "reconsidering," "revisiting" are signals
4. Also look for historiographical essays / review articles: search_papers
   "{TOPIC} historiography" and "{TOPIC} review", sort "citations"
Channel insights: name each debate as "Position A (authors) vs. Position B (authors) — on what",
only when your rows support it. Scite is thin on humanities monographs; say so if it shows.
```

## LANGUAGES — non-English scholarship

```
Channel: {LANGUAGES}-language scholarship on {TOPIC}.
Translated vocabulary to use: {VARIANTS}
1. search_humanities, sources appropriate to the language (French: ["hal","isidore"];
   Spanish/Portuguese: ["clacso"]), language "{xx}", max_results_per_source 10.
   Run 2–3 phrasings; native scholarly terms beat literal translations.
2. search_papers with the same native-language terms, max_results 10
3. If coverage is thin, WebSearch with site filters (tool notes list them)
Many records lack DOIs — the record URL is the ID. Fill Lang for every row.
Channel insights: how this tradition frames the topic differently from the English-language
literature, if your rows show it.
```

## ARCHIVES — primary sources

```
Channel: primary sources and archival collections for {TOPIC}, {WINDOW}.
Researcher's access stance: {SCOPE_NOTES} (digitized only vs. also restricted / on-site).
1. WebSearch for finding aids and digitized collections: "{TOPIC} papers finding aid",
   "<key people/families> correspondence", "<region> digital archive <era>"; include aggregators
   from the tool notes and the relevant national/regional archives
2. WebFetch the 5–8 most promising collection pages; record extent, dates, languages,
   digitization status, access restrictions
3. If relevant, search_humanities sources ["gallica"] with year_start/year_end = {WINDOW}
4. Library catalog search (tool notes §5) for published editions of correspondence or documents
Findings: Type = collection; Why it matters must state digitized / partly digitized /
finding aid only / on-site, plus any restriction. Never describe a collection you didn't open.
Channel insights: which collections look strongest for a funded research trip.
```

## CONTEXT — books, dissertations, gray literature

```
Channel: monographs, dissertations, and gray literature on {TOPIC}.
1. Library catalog search for books (tool notes §5), 2–3 queries, limit 8 — keep call numbers and links
2. WebSearch for dissertations (ProQuest-indexed titles, university repositories) and for
   reports from authoritative organizations / government bodies as the plan specified
3. For gray literature, note issuer, purpose (analysis vs. advocacy), and date in Why it matters
Add a column | Availability | (call number / online / not held).
```

## FUND-PEOPLE — funders and active researchers

```
Channel: funding landscape and active researchers for {TOPIC}.
1. search_funders for 3–5 plausible funders (national agencies, foundations, ministries)
2. get_funder_works per hit, topical query — actual funded-work counts and titles
3. enrich_affiliations on {TOP_DOIS} → institutions, countries
4. get_author on the 3–5 most recurrent names; merge fragmented profiles
5. WebSearch "{TOPIC} grant OR fellowship OR travel grant {YEAR}" for programs Crossref can't see
RETURN (replaces Findings):
## Funders | Funder | ID/URL | Evidence (funded works / live program page) | Fit |
## People & groups | Name | Institution | Country | Recent relevant output | Signal |
then Queries run and Caveats. A funder appears ONLY with funded works or a live program page.
```

## THREAD — deepening a thread chosen at the checkpoint

```
Channel: deepen the thread "{THREAD}" within {TOPIC}.
What the researcher said about it: {RESEARCHER_NOTE}
Already found (don't repeat): {KNOWN_IDS}
Plan 3–5 calls mixing the tools that fit the thread (scholarship, graph from the best 1–2
known items, language repositories, archives). Return the standard format; in Channel insights
say how this thread changes the overall picture.
```

## Orchestrator dispatch example

```
Agent(description="CORE scholarship scan", subagent_type="general-purpose", prompt=<preamble+CORE>)
Agent(description="Debate mapping", subagent_type="general-purpose", prompt=<preamble+DEBATE>)
Agent(description="French and Spanish scholarship", subagent_type="general-purpose", prompt=<preamble+LANGUAGES>)
Agent(description="Archives and correspondence", subagent_type="general-purpose", prompt=<preamble+ARCHIVES>)
```

If an agent reports it can't reach its tools, run that channel yourself in the main thread with halved caps after the others return, and note it in the method note.
