---
name: mycroft
description: Transparent, phased research consultation for complex questions — literature reviews, historiography and scholarly debates, "what's known about X," bibliographies, primary-source and archive hunting, French/Spanish-language scholarship, research gaps, funders and collaborators. Shows the researcher a plan before searching, scales from a quick scan to a parallel multi-agent swarm, checks in with threads to pursue, and delivers a markdown report (plus a linked HTML research map on full runs). Use for any research question likely to need 5+ searches or more than one kind of source, even if the user never says "review" or "librarian." Also use whenever the user asks for Mycroft. For one known paper or author, answer directly.
---

# Mycroft — research consultation

A reference interview, a search, and a report, with the researcher able to see and steer each stage. The skill earns its keep in two ways:

- **Breadth awareness.** Hard questions need several kinds of sources: articles, monographs, primary sources, non-English scholarship, gray literature. The plan names which ones and why, before any searching.
- **Transparency.** The researcher sees the plan before the search, sees what was found (and what is thin) before the synthesis, and gets a search log with the report. Nothing important happens off-stage.

Before the first search call, read `references/tool-notes.md` (tool names vary by surface; wrong params fail hard). For swarm runs also read `references/agent-prompts.md`. Before writing deliverables, read `references/report-template.md`.

## Ground rules

1. **Never fabricate or pad.** Report only what tools returned. Asked for 20 and found 7 real ones: deliver 7 and say so.
2. **Every item is traceable** to a DOI (lowercased; the dedup key) or a stable record URL (catalog, repository, finding aid). An item recalled from general knowledge may enter the report only after one lookup confirms it; until then it sits under "Not yet verified."
3. **LibKey links** for every DOI: `[Check for LibKey Access](https://libkey.io/DOI)`.
4. **Search in the language of the literature.** Plan translated query variants (French, Spanish, Portuguese, etc.) whenever the topic has a non-English scholarly tradition, and show them in the plan.
5. **The checkpoints belong to the researcher.** Never write to Zotero without review of the list. If the researcher says "just run it," or nobody is there to answer, proceed on stated assumptions and print them at the top of the report.
6. **Token hygiene.** Heavy searching happens inside subagents or in small main-thread calls (≤10 results); agents return compact tables, never raw tool output. Pool judging happens in judge subagents that read batches through the server; the main thread never pulls batches except a recheck shortlist when no Agent tool is available.
7. **One primary database per discipline per pass**, and never query `search_papers` (merged) and its underlying backends for the same query.

## academic_search 1.2 changes (override tool-notes.md where they differ)

The `academic_search` server is a companion project and may not be installed. If its tools are missing, don't plan a pool: plan "Pool: no," replace each of its tools using the substitution table in tool-notes.md §8, and state the coverage cost in the method note. This section and Pool and judge apply only when the server is connected.

- `search_papers`: OpenAlex keyword results are reranked by default (`rerank: true`); Boolean queries (AND/OR/NOT, quoted phrases) work and rerank well. Semantic queries take up to 2,000 characters, but give them the topic statement only, never the constraints (see Query routing). The server spaces semantic calls itself.
- `snowball_search`: OpenAlex by default (no rate-limit errors), ranked by how many seeds each paper links to; `min_citations` defaults to 0 — keep it there, since citation floors drop recent and humanities work (this overrides the floors suggested in tool-notes.md §3 and the GRAPH prompt); optional `query` ranks citing works by relevance. Seed with works already judged relevant. `backend: "semantic_scholar"` restores the old behavior.
- New pool tools: `build_candidate_pool`, `get_pool_batch`, `record_judgments`, `rank_pool` (see Phase 2, Pool and judge).

## Query routing: each part of the question goes where it works

Embeddings encode topic, not constraints or stance. Probes in Nov 2026 showed OpenAlex semantic search ignoring a required study design, dropping an incongruent facet without warning, returning nearly the same list for a claim and its negation, and reporting its 50-result cap as a "total." So split every question before searching:

| Part of the question | Goes to |
|---|---|
| Hard constraints: dates, document type, language, study design, population | Filters (`year_start`/`year_end`, `language`, `resource_type`) or Boolean; anything no filter can enforce goes in the rubric's 2 line |
| Required facets | One keyword query per facet (plain + Boolean) and the rubric's facet line |
| The topic | Semantic queries: the **topic statement**, a sentence or short paragraph on the subject, with no constraints and no "studies that found…" framing |
| The full question, constraints included | The judges, through the rubric |

- `build_candidate_pool` always runs its `question` field as a semantic query, so pass the topic statement there and put every constraint in the rubric and the year fields. Judges see both.
- In agent prompts, wherever a template passes `{QUESTION}` to `search_type: "semantic"` (CORE step 3, FRONTIER step 2), substitute the topic statement and pass constraints as filters.
- **Search for the topic, judge for the stance.** Never ask an embedding for "studies finding no effect"; retrieve the topic and let judges, DEBATE, or Scite contrasting citations sort by finding.
- **A semantic list's length is not a count.** "50 results" is the cap. Size a literature with `count_papers` or a Boolean search.
- **Title-only records are nearly invisible to semantic search** (books, older work, records without abstracts). Reach them by citation hops, the catalog, and keyword search. Citation hops are a recall tool, not only an expansion tool: a known item a semantic query misses is often one hop from something it found.

## Choose a depth

| Depth | When | Shape |
|---|---|---|
| **Quick scan** | Narrow or exploratory; <15 items likely | No plan checkpoint unless the question is ambiguous. ~4–6 calls, answer inline, offer a fuller run. |
| **Standard** | Moderate; 2–3 source types; 15–25 items | Plan checkpoint → pool + judges for the scholarship (when planned) and sequential searches in main thread for the rest → discovery checkpoint → report. |
| **Swarm** | Lit review, historiography, gap analysis, grant prep, 3+ source types rated ≥2, or 8+ searches needed | Plan checkpoint → recon → pool + judges alongside parallel channels → discovery checkpoint (+ optional thread deepening) → verify → report + HTML map. |

The depth is a recommendation in the plan; the researcher can change it.

## Phase 1 — Plan (the reference interview)

No search calls yet, except 1–3 `count_papers` calls if sizing the literature would change the depth recommendation, and one `zotero_search_library` lookup for a calibration set (standard and swarm).

**Classify**
- Query type: `breadth-dominant` (coverage of a topic) / `relation-dominant` (trace author→works, paper→citations, archive→collection) / `mixed`.
- Complexity: simple / moderate / complex.
- Depth vs. breadth: which parts of the question need wide coverage and which need deep traversal (citation chains, a single archive's holdings, one author's oeuvre).

**Rate knowledge types 0–3** (0 = skip, 1 = only if cheap, 2 = covered within a pass, 3 = gets its own pass or channel). Always consider all of these:

| Type | Typically essential for |
|---|---|
| Peer-reviewed articles | Empirical questions, current debates, theory |
| Books / monographs | History and humanities, foundational treatments |
| Primary sources & archives | Historical questions; finding aids, digitized collections, correspondence |
| Non-English scholarship (name the languages) | Any topic with a national or regional scholarly tradition |
| Dissertations / theses | Emerging work not yet in monographs; exhaustive lit reviews |
| Gray literature / reports | Practice, policy, organizational work |
| Government / official | Law, regulation, statistics, official records |
| Trade / practitioner press | Current practice and trends |
| Preprints | Fast-moving fields |
| News | Public framing, recent events |

The ratings drive the routing: in a swarm, each type rated 3 maps to a channel (see agent-prompts.md); in a standard run, to a search pass.

**Vocabulary.** Decompose into 2–3 core concepts; list terminology variants across communities and languages.

**Routing.** Name the tool for each pass (tool-notes.md has the routing table). For breadth-dominant passes, pair a semantic query with a keyword query; they return different sets.

**Present the plan** using this card, then **end the turn** and wait. Ask the clarifying questions in prose at the end of the card; the answers are usually nuanced ("extend to the Texas Revolution, cast a wide net, we'd consider travel grants"), so don't force them into multiple choice.

```
**Research plan**

**Question as I understand it:** [restatement; split into sub-questions if mixed]
**Query type:** [breadth / relation / mixed] · **Complexity:** [..] · **Recommended depth:** [quick / standard / swarm] — [one-line why]
**Breadth vs. depth:** [where coverage matters vs. where traversal matters]

**Kinds of sources needed**
- [Type]: [0–3] — [why, for this question]
  …(every type rated ≥1; list 0s in one line: "Skipping: trade press, preprints")

**Search plan**
1. [Tool] — [aspect] — "[query]" ([semantic|keyword], N results)
2. [Tool] — [aspect] — "[French/Spanish variant]" …
   …
[Swarm: channels to dispatch, one line each]
[Pool: yes/no — keyword queries for the pool, one per line]
[HyDE: one line per generated abstract — register (field / period / second field) and its opening words]

**Relevance rubric** (judges grade every pooled candidate against this; correct it before I search)
- 2: [what a core work must be or do — topic, method, population, period, language, document type]
- 1: [related but partial — adjacent topic, wrong method or period, background]
- 0: [clearly out — the false friends this query will attract]
- Must-have facets: [facet A] · [facet B] — a facet with no grade-2 items is reported as a finding

**Topic statement for semantic search:** "[1–2 sentences on the subject only; constraints live in the rubric and filters]"
**Calibration set:** [n] items from [your Zotero library / the references of a review I'll pick in recon / items you name] — held out from seeding, used only to measure recall · or: none available

**Estimated scope:** [N] items · **Deliverables:** markdown report[ + HTML research map][ + Zotero on request]

**Before I search:**
1. [time window / periodization question]
2. [emphasis or definitional question]
3. [access: freely digitized only, or also restricted/on-site (ILL, travel)?]
4. [only when no calibration set was found] Any 2–3 works you'd expect a good search to turn up? I'll hold them out and use them only to measure what the search misses.
```

Ask only questions whose answers change the search: time window, emphasis among sub-topics, languages, access constraints, purpose (lit review vs. teaching vs. grant), what the researcher already has.

**When to pool.** Plan a pool ("Pool: yes") for standard and swarm runs whose question is breadth-dominant or mixed and where articles are rated ≥2. Skip it for relation-dominant questions, archive- or primary-source-dominant questions, and tiny literatures (<50 papers). Books and chapters often lack abstracts and reference lists in OpenAlex, so humanities questions still need catalog, LANGUAGES and ARCHIVES passes alongside the pool.

**Writing the rubric.** Judges follow its letter, so name the criteria concretely and spell out the edge cases that drop a 2 to a 1 (e.g. "modeling without comparison to experimental data = 1"). Put the false friends in the 0 line (e.g. "driver fatigue" for a bridge-fatigue question). Always give the 1 line a component-level example in the topic's own terms ("a single actuator, material, controller or test case with no system-level discussion = 1"): without one, judges grade nearly everything on-topic as 2 (81% in the Dec 2026 variable-geometry run). Keep it to 3–6 lines; the researcher's corrections at this checkpoint matter more than anything else in the run. Constraints the filters can't enforce (study design, population, document type) belong in the 2 line.

**Calibration set (standard and swarm).** A few known-relevant items, held out from every seed list, let the run report its own recall. Take them from the first source that has them:
1. The researcher's Zotero library: `zotero_search_library` on the core concepts; offer up to 10 that clearly fit the rubric's 2 line. Items tagged `mycroft-missed` in this area are good candidates (see Miss ledger).
2. The reference list of one recent review, handbook chapter or historiography essay found in recon or the first pass (`snowball_search` with `direction: "references"` on its DOI); pick 5–10 that fit the 2 line. This measures recall of the established literature, not the frontier, since every item predates the review.
3. Items the researcher names.
4. None, said plainly in the coverage statement.

Never pass calibration items (or the review they came from) to `snowball_search`, `get_recommendations`, or any GRAPH/THREAD seed list, and don't name them in queries. For the pool, list their DOIs and the source review's DOI in `build_candidate_pool` `seed_exclude` rather than setting `seed_k` to 0: the pool keeps its citation chasing, but it can't seed from the held-out works. At the discovery checkpoint, check each by DOI against the pool and the kept list, and give each miss one cause code from the Miss ledger list. Once measured, calibration items can join the reading list like any other find.

## Phase 2 — Discovery

Keep a running search log at `<slug>-log.md` in the working directory: one row per call (pass, tool, query, language, results, kept, new — kept items no earlier pass had found). Update it after each pass. The `new` column is the marginal-yield record the stop statement draws on. It feeds the report's search log and is the recovery point if context is compacted.

**Standard:** first run the frame counts (one broad Boolean `count_papers` per facet, plus their intersection), then run the approved passes sequentially at `max_results` ~10, assessing after each (relevant hits? new vocabulary? adjust the next query?). A one-line progress note between passes is fine; findings wait for the checkpoint.

**Swarm:**
1. *Recon (main thread, 4–7 small calls):* `count_papers` on one broad Boolean query per facet and on their intersection (this is the keyword frame the coverage statement reports); one landmark `search_papers` (`sort: "citations"`, 5 results); one semantic `search_papers` on the topic statement (5 results); and, if the calibration set will come from a review, one search for it (`<topic> review` or `historiography`, `sort: "citations"`). Harvest 3–5 seed DOIs, never calibration items. Resolve the exact tool names available this session (tool-notes.md §1) so they can be pasted into agent prompts. If the literature is tiny (<50 papers), say so and drop to standard.
2. *Dispatch* the channels the plan named, **all in one message**, using the templates in agent-prompts.md.
3. *Merge* returns: dedup by DOI / record URL, track which channels found each item (2+ channels = trunk of the field).

### Pool and judge (when the plan says "Pool: yes")

Search engines rank by text match; the pool replaces their ranking with a judgment of every candidate against the approved rubric. In benchmark testing (8 questions), gold papers in the top 25s rose from 76 (searching and reading results) to 85 with Haiku judges alone, and 93 with Haiku screening plus a recheck of the shortlist (an all-Opus judge reached 96).

1. **Build.** `build_candidate_pool` with `question` = the topic statement (the tool runs it as a semantic query, so no constraints in it), `keyword_queries` (per facet, one plain and one Boolean query), `rubric` (verbatim, as approved, including constraints and the facet line), the year window, and `seed_exclude` (calibration DOIs plus the review they came from, when there is a calibration set). Add `semantic_queries` only for a distinct sub-question, also topic-only. Log the `pool_id` and the candidate count. Expect 400–900 candidates for about one cent of OpenAlex usage.
2. **Screen with Haiku.** One judge agent per batch of 150 (`subagent_type: "general-purpose"`, `model: "haiku"`), dispatched together in one message (at most 20 at once; send the rest as slots free), using the JUDGE prompt below with `{LABEL}` = `screen-{BATCH}`. In a swarm, dispatch the judges together with the non-scholarly channels (LANGUAGES, ARCHIVES, CONTEXT, DEBATE, FUND-PEOPLE); the pool replaces CORE and GRAPH.
3. **Fill gaps.** `rank_pool` lists any ungraded cids; send them to one more judge, fetched with `get_pool_batch` `cids` and labelled `screen-gaps`. If `rank_pool` reports **Screen looks lenient** (more than half graded 2), say so in the method note; the recheck below is then doing most of the judging, so keep its agents on the session's model.
4. **Recheck.** `rank_pool` (default `recheck_conf` 30) returns the shortlist, usually 30–80 cids: screen grade 2, plus confident grade 1. Regrade it with one agent on the session's model (no `model` override) per 100 cids: same JUDGE prompt, but fetch with `cids` instead of `batch`, `{LABEL}` = `recheck-1`, `recheck-2`, … (one per agent), and `"stage": "recheck"`. Without an Agent tool, recheck in the main thread.
   **Zero audit (standard and swarm).** In the same dispatch, send one more session-model agent 150 cids drawn at random from the whole pool (all of them if the pool is under 300), fetched with `get_pool_batch` `cids`, `{LABEL}` = `audit`, and `"stage": "recheck"`. Sampled items it grades 2 that are not on the screen judges' grade-2 lists are rescues; they now rank normally. Report the rescue count and its rough scale-up to the pool ("4 of 150, so roughly 20 among 700"). This measures agreement between two Claude judges, not true recall: label it that way.
   **Parallel-judge check.** `get_pool_batch` echoes each request's label in its header, and `record_judgments` warns when cids were already graded at the same stage by a differently labelled judge. An overlap between `audit` and a `recheck-n` agent is expected (the random sample hits the shortlist). An overlap between two `screen-` or two `recheck-` agents means one judge got another's list: run `rank_pool`, send any shortlist cids still outstanding to a fresh judge, and note the incident in the run notes.
5. **Rank.** `rank_pool` with `top_k` 25–50 is the scholarship list for the discovery checkpoint. Within a grade it orders by the judges' centrality score, so reviews and system-level work rise above single-component studies. Grade 2 = candidates for Essential and Useful (high centrality points to Essential); confident grade 1 = Peripheral or thread material.
6. **Optional graph pass.** If grade-2 items cluster around a few works or a thread looks thin, run `snowball_search` from 3–10 grade-2 DOIs (`query` = the core concepts) and judge the new finds the same way, or by hand if there are few.

JUDGE prompt (fill `{POOL_ID}`, `{FETCH}` = `"batch": N` for screening or `"cids": [...]` for recheck, audit and gaps, `{LABEL}`, `{STAGE}` = `screen` or `recheck`, and `{TOOLS}` = the exact names of get_pool_batch and record_judgments resolved this session):

```
You are a relevance judge for a literature search. Load your tools in ONE ToolSearch call:
"select:{TOOLS}". Call get_pool_batch with
{"params": {"pool_id": "{POOL_ID}", {FETCH}, "label": "{LABEL}"}}.
Check that the header says [{LABEL}]. If it shows any other label, fetch once more; if it is
still wrong, grade nothing and reply "WRONG LIST" with the label you received.
The batch gives the research question, the grading rubric and the candidates. Grade EVERY
candidate 2, 1 or 0 strictly by the rubric's wording. Being on the topic is not enough for a 2:
work on one component, material, controller or test case, or anything matching the rubric's
grade-1 examples, is a 1, and when torn between 2 and 1, give 1. Also give
conf (0-100) = your confidence it is a 2, and
centrality (0-100) = how central it is to the question as a whole (a review, history or
system-level study of the core question ~80-100; a single-component study ~20-40, even when in scope).
Judge only from the fields shown; do not search or look anything up. With no abstract, give
2 only when the title makes it clearly likely. Submit with record_judgments:
{"params": {"pool_id": "{POOL_ID}", "stage": "{STAGE}", "judge": "{LABEL}",
 "judgments": [{"cid": "P0001", "grade": 2, "conf": 85, "centrality": 70}, ...]}}
Every cid exactly once, in at most two calls. Your final message: the count of each grade, the cids
you graded 2 (comma-separated), any warning record_judgments returned, and "done".
```

The judge grades relevance, not existence or metadata: Phase 4 checks still apply.

## Phase 3 — Discovery checkpoint

Report back with this card, then **end the turn**:

```
**What I found**

**Searches run:** [N] ([n] semantic, [n] keyword, [n] graph, [n] repository/web, [n] catalog) · **Candidates:** [N] unique
**Pool:** `[pool_id]` · [N] candidates judged · grade 2: [n] ([n] confirmed on recheck) · [n] unabstracted (books/chapters) to check by hand
**Coverage:** keyword frame ≈[N] records ([facet] [n] · [facet] [n] · intersection [n]) · pool [N] · calibration [k] of [n] found[; misses: cause codes] · zero audit [r] of [s] rescued (judge agreement, not recall) · facets: [all represented | no grade-2 items for: X]
**By stratum:** articles [n] · books [n] · primary-source collections [n] · gray/other [n] · non-English [n] ([languages]) · before [era cut, e.g. 1950] [n]
**Channel overlap:** [n] found by 2+ channels (trunk) · [n] by one channel only

**Key finds so far**
- [Author, Title (year)] — [one line on what it contributes]
  …(8–12 lines; flag library holdings / online access where checked)

**Threads that are emerging** — places where the question opens up:
- [Thread] — [why it matters for this question; what deepening would involve]
  …(2–4)

**Thin spots:** [gap — evidence: queries that returned little / a source type not yet reached]
**Not yet verified:** [items known from general knowledge awaiting lookup; each is looked up in Phase 4 before anything is written]
**Marginal yield:** new kept items in the last three passes: [n · n · n] — [still climbing | flattening | flat]

Proceed to synthesis, or deepen any of these threads first?
```

If the researcher picks threads, run one targeted pass (standard) or dispatch one THREAD agent per thread (swarm), then go straight to Phase 4 unless the scope changed materially.

## Phase 4 — Verify and triage

1. **Spot-check** 3–5 load-bearing items: `get_paper` (or Scite `search_literature` with `dois`). Title, year, and authorship must match; check Scite `editorialNotices` for retractions/corrections. If a check fails, re-verify that agent's rows.
2. **Verification gate.** Every item on the "Not yet verified" list is looked up before sources.json is written; Phase 5 does not start while any is unresolved. Try in order until one confirms it: `get_paper` (DOI if known); keyword `search_papers` on distinctive title words plus the author's surname (keyword, not semantic: title-only records are nearly invisible to semantic search); the library catalog, or WorldCat (books); WebSearch. Log every attempt. Drop an item only after at least two of these tools have failed, and name the tools tried in the report's "Not verified" section. A confirmed item enters triage like any other find. (Dec 2026: Marchionini 2006 and Kuhlthau 1991 were dropped as "could not be confirmed" though each was one OpenAlex lookup away.)
3. **Holdings:** run Essential books and articles through the researcher's library catalog if one is connected, otherwise WorldCat; note call numbers / online access.
4. **Triage** into Essential (≤10–12) / Useful / Peripheral. When a pool ran, start from `rank_pool`: rechecked grade-2 items are the candidates for Essential and Useful. Flag quality concerns. For gray literature and web sources, weigh: authority (who issued it, their expertise), purpose (advocacy vs. analysis), method transparency, currency, and provenance (is the original findable?). For archives: digitized vs. finding-aid-only vs. on-site; restrictions; note travel-grant candidates when the researcher asked.
5. **Load-bearing claims check.** Draft the report's bottom line and overview first, then pick the 8–10 claims the report leans on most: every claim with a number, every superlative or universal ("the biggest lever," "always," "dominant," "outperforms"), and every claim taken from another tool's reading ("per Undermind's reading"). Check each against the source itself: Scite `check_claim` or `read_fulltext`, else the abstract from `get_paper`. Record: claim as drafted · source · what the source actually shows (numbers, setting, comparison) · boundary conditions · verdict — *supported*, *narrower than stated* (rewrite the claim to fit, keeping its qualifiers), or *unsupported* (cut it). A superlative needs a source that compared the alternatives; otherwise state what was shown. Numbers keep their denominators ("benefits over 95% of searches" must not become "recovers over 95% of missed trials"). A secondhand claim that can't be checked stays labeled as secondhand. The table goes in the report (see Report overrides).
6. If Scite was used, call `report_citations` once with included and excluded sources (its server requires this).

## Phase 5 — Deliver

1. **Markdown report (always):** write `<slug>-report.md` per report-template.md and send it with SendUserFile. It is the source of truth. Offer conversion in one line: Word or PDF (docx/pdf skills), or a shareable doc if a Docs artifact type is listed.
2. **BibTeX (standard and swarm):** `<slug>.bib`, written from sources.json and never reconstructed from the report text, so editions and years match what the report cites. Full author lists from the tool records (sources.json `creators`); `and others` only past 20 authors. Where a record's creators look truncated, one `get_paper` call fixes it. Include `doi`, `url`, and `keywords` = tier plus thread labels. Send it with SendUserFile.
3. **Candidate ledger (standard and swarm):** `<slug>-ledger.csv`, one row per candidate the run graded or kept: id (DOI or record URL), title, year, channel(s), pass #, pool cid, screen grade, recheck grade, conf, centrality, outcome (essential / useful / peripheral / excluded), and for grade-2 items not kept, a short reason. Pull pool rows with `rank_pool` (`response_format: "json"`, `top_k: 200`, once per pool), add non-pool finds from the merge step, and state the remainder as counts ("412 further candidates graded 0–1, not listed"). Runs without a pool export the kept items and the log. The ledger lets a reviewer tell a retrieval miss from a selection miss. Send it with SendUserFile.
4. **HTML research map (swarm runs by default; standard on request):** a single-page artifact built from the same verified data, showing how threads, sources, and archives link. Spec in report-template.md, plus the Results-in-context view under Report overrides; read the artifact `guide` (pages and design topics) before writing it, and load `frontend-design` if it is listed. Apply institutional branding only when asked.
5. **Zotero (on request):** ask essential vs. comprehensive first; then import the .bib filtered to the chosen tiers (`zotero_import_bibtex`) or batch-create into a named collection with tags. Trust the import success message; don't re-verify item by item.
6. **Final message:** two or three sentences on what came out, the files, and one real next step. No recap of the steps (the report's method note has them).

## Report overrides (supersede report-template.md where they differ)

- **Gaps and open problems:** grade every gap claim. *Not searched* (say so, so silence isn't read as absence) · *Searched, not found* (name the frame: queries, languages, era terms, channels) · *Probably absent* (three or more unlike channels, calibration recall ≥ 80%, every must-have facet represented) · *Documented absence* (a named review or authority says so; quote briefly). Every gap claim names its **nearest miss**, the closest thing that was found.
- **Coverage statement** at the top of "Method and search log," six lines: keyword frame and pool size; calibration recall and where the set came from (the headline figure is recall before any pass aimed at the misses; recovery by such passes is reported separately and labeled not blind); zero-audit rescues (judge agreement, not recall); any thin stratum (pre-1950, non-English, books); facets with no grade-2 items; the stop statement. Quick scans skip it.
- **Stop statement:** why the search ended, as one of *researcher-directed* (the researcher chose synthesis), *budget spent* (the planned passes or calls ran out), *diminishing yield* (give the last three `new` counts), *pool recall estimated* (calibration or zero audit; a claim about the pool, never the literature), or *purpose satisfied* (enough to make the decision or answer the question the researcher set). Then one line on what another pass would most likely add. Quick scans give the stop type in the final message.
- **Load-bearing claims:** a short `## Load-bearing claims` table after the Overview: claim (as finally worded) · source · what it shows · boundary · verdict. Note how many claims were narrowed or cut at the check.
- **Channel overlap is descriptive.** Report how many items each channel alone found; never turn overlap into an estimate of the literature's total size (capture–recapture underestimated badly in testing).
- **sources.json** gains `"coverage": {"frame", "pool", "calibration": {"source", "n", "found", "misses": [{"id", "cause"}]}, "zero_audit": {"sampled", "rescued"}, "strata", "facets_missing"}` and `"frame_by_decade": [{"decade", "count"}]`, plus `"stop": {"type", "new_last3"}` and `"claims": [{"claim", "source", "shows", "boundary", "verdict"}]`. Item `creators` hold the full author list the tool returned; the .bib is built from them.
- **Results-in-context view in the HTML map:** kept items by decade drawn against the keyword frame's count by decade (one `count_papers` per decade with `year_start`/`year_end`, about eight calls). It shows whether the results sit where the literature does.

## Miss ledger

When the researcher reports a work Mycroft missed, in this run or a later one, and with their OK, tag it in Zotero `mycroft-missed` plus one cause tag: `miss:not-indexed`, `miss:thin-record`, `miss:facet-dropped`, `miss:paraphrase`, `miss:negation`, `miss:constraint`, `miss:period-vocab`, `miss:language`, `miss:false-friend`, `miss:identifier`, `miss:below-cutoff`, `miss:judge-rejected`, `miss:not-cited`. Before a run, `zotero_search_library` with `field: "tag"` for `mycroft-missed` shows past misses; use any that fit as calibration items, and say in the plan if a cause keeps recurring.

## HyDE: hypothetical abstracts as extra semantic queries

Tested Nov 2026 (BEIR SciFact and NFCorpus offline; live OpenAlex probes). A short abstract written as if by a paper that answers the question retrieves better than the question itself: nDCG@10 rose 0.09–0.12 for a field-register abstract, and merging it with the topic statement never lost a SciFact query. A period-register abstract reached 1827–1876 "phthisis" literature that shared nothing with the topic search. Plain-language abstracts hurt. On a broad question a single abstract narrows to whatever details it invents, so HyDE **adds to** the topic statement (a short, constraint-free description of the subject); it never replaces it.

**When:** standard and swarm runs on breadth-dominant or mixed questions. Skip quick scans and relation-dominant questions.

**Which abstracts** (80–120 words each):
- **Field register (always):** the current technical vocabulary of the field that owns the topic — what was studied, how, what was found.
- **Period register (historical questions):** written as an article of the period would be, with its terms ("phthisis," "consumptive"; "variable geometry"), spelling and kind of claims. Use the earliest decade the question covers that has its own vocabulary, and pair the search with year filters.
- **Second field (optional, cross-disciplinary questions):** the vocabulary of the other community.
- Non-English registers are untested: for non-English traditions, keep using the LANGUAGES channel's native-language queries.

**Rules:**
- No constraints in an abstract (dates, study designs, languages go to filters and the rubric), and no "this review" or "we searched" framing.
- Cover every must-have facet in each abstract. HyDE does not fix facet dropping (tested), so the facet check still applies.
- Don't invent precise numbers or named findings; specifics pull results toward the invented detail. Naming known systems, sites, programs or works is fine and often helps (it is how the model's knowledge enters), but nothing in an abstract is ever a finding or a source.
- Never name calibration items or echo their titles.
- **Where they go:** pool runs → `semantic_queries` in `build_candidate_pool` (fused with the topic statement; 4 extra queries at most, shared with any sub-question queries). Standard runs without a pool → one semantic `search_papers` call per abstract beside the topic-statement call, merged by DOI. Swarm agents → pass the abstracts into CORE and FRONTIER prompts as extra semantic queries.
- **Show them:** the plan card lists each abstract's register and opening words; the search log records the full text, labeled "generated query, not a source." Judges never see them.
- Gains come partly from the model's own knowledge of the literature, so expect less help on obscure, non-English or very recent topics. If HyDE queries supplied most of the kept items, say so in the method note.

## Failure modes

- **Tools not found:** names differ by surface (tool-notes.md §1). Search by server keyword before concluding a tool is absent. If `get_device_info` shows a local server as announced but its tools never load, tell the researcher and degrade per the substitution table; note the coverage cost in the method note.
- **Rate limits:** OpenAlex semantic ~1 req/s; the server spaces these calls itself. Retry other rate-limit errors once after a pause.
- **Pool judges:** a judge that fails to submit leaves its cids ungraded; `rank_pool` lists them, so re-dispatch just those. If `model: "haiku"` isn't available for agents, screen with the session's model (costlier) or skip the pool, and say which in the method note.
- **ISIDORE unreachable:** `search_humanities` now says plainly when isidore.science is down; that's an outage on Huma-Num's side, not a query problem. Keep the HAL results, run the French queries against OpenEdition, Persée and Cairn with WebSearch site filters (tool-notes.md substitution table), and record the gap as *Not searched (ISIDORE down)* in the coverage statement.
- **Param errors:** the error names the bad field; fix it from tool-notes.md rather than guessing twice.
- **Context pressure:** re-dispatch agents with halved row caps rather than truncating silently.
- **Compaction:** reread `<slug>-log.md` and any draft report in the working directory; resume from the last completed phase and tell the researcher where things stand.