# Extraction guide — how the agent builds the graph (read before extracting)

## 0. Input discovery (do this first, every case)

1. Read `/input/case.json`. Note `case_id` and the input-file list.
2. Read `corpus-manifest.json` first. It is the only authority for which paper
   is which: each entry gives `source_id`, DOI, title, authors, source hash,
   licence. **The root DOI/title/authors belong to paper 1 only — never copy
   them onto paper 2.**
3. Read `primary-material.json` (paper 1) and `secondary-material.json`
   (paper 2) in full. `material.json` is only a paragraph index of the two —
   it is not a third paper and not evidence on its own. If a PDF is supplied
   instead, extract text with `pdftotext -layout` (poppler, preinstalled on
   this VM; if absent at evaluation time, fall back to the JSON/XML text and
   say so in `result.json`). `secondary-publisher.xml` is the JATS source for
   paper 2 — use it to check a paragraph id or a linearised formula, never to
   invent a page number.
4. Record in `result.json`: `case_id`, both `source_id`s, DOIs, and the input
   files actually read. If a file is missing, record it as missing and
   continue with what exists — do not reconstruct it.

## 1. Entity extraction — 抽得准

- Entity types (only these six): `researcher`, `material`, `method`, `task`,
  `metric`, `conclusion`.
- A node exists **only if the exact object is named in a paper paragraph**.
  Do not add commonsense concepts, textbook background, or entities the
  model "knows" about the topic. If in doubt, leave it out and list it in
  `unreported` as "candidate not evidenced".
- For every node record: `type`, `label` (surface form as written),
  `source_id` (its own paper), `paragraph_id` (JATS id, e.g. `s2-p4`),
  `quote` (≤400 chars, verbatim, containing the entity), `voice`
  (`authors_own` / `cited_other` / `unknown`). A cited-other claim is never
  presented as the paper's own result.
- Researchers: only people named as authors or explicitly named in the text.
  Do not infer co-authors from a citation string.
- Conclusions: a conclusion node states a claim **as the paper states it**,
  with its condition attached on the edge (`condition` field), never as a
  context-free fact.

## 2. Relation extraction — 连得对

- Relations (only the vocabulary in `relation-vocabulary.md`). Direction is
  part of the claim: `A outperforms B` ≠ `B outperforms A`.
- An edge exists **only if one paragraph states or directly entails the
  relation**. Co-occurrence in the same paragraph, a review paraphrase, and
  speculation ("may", "could", "suggests further work") are **never** direct
  evidence. Mark genuinely weak links `strength: inferred_weak` and never use
  them to answer a query.
- Every edge carries `condition` (dataset / sample / metric / setting the
  source states; empty string only if the source states none) and `evidence`
  (`source_id` + `paragraph_id` + short verbatim quote). The evidence
  `source_id` must be a paper that contains the claim.
- `supports` / `contradicts` are for claims about claims. A number in paper 2
  does not "contradict" a number in paper 1 unless a paper says so, or the
  two numbers are the same metric on the same defined object under the same
  stated conditions — record the comparison in `do_not_merge` / `unreported`
  instead of forcing a `contradicts` edge.

## 3. Alias normalisation — 对得齐

- Normalise case/whitespace/punctuation first (`"X-ray"` vs `"x-ray"`).
  Then, for each candidate alias pair, decide MERGE or DO-NOT-MERGE and
  record it — there is no third option, and no silent default:
  - **MERGE** only with a stated basis: the paper defines the abbreviation,
    the same DOI/sample/dataset id is given, or the same paragraph uses both
    forms for one object. Record in `merge_log` with `basis`, `source_id`,
    `paragraph_id`. One canonical node, aliases listed on it.
  - **DO-NOT-MERGE** when: same term, different paper, different sample /
    model instance / dataset / experimental conditions; same abbreviation for
    different expansions; same material name but different stated
    composition. Record in `do_not_merge` with `reason` and both source ids.
- **Never force every alias to merge, and never merge across papers on a
  shared generic term.** "Both papers use method X" does **not** mean they
  used the same physical sample, model instance, dataset, or conditions.
  A shared generic method/material term is a same-label candidate that
  usually ends in `do_not_merge` (different instances), not a merge.
- Same-file multiple formats (JSON + Markdown + XML of the **same** paper)
  are **not** cross-paper evidence.

## 4. Source binding — 回得去

- Every node and every edge: independent `source_id` + `paragraph_id` +
  short verbatim quote. A node from paper 1 never carries paper 2's
  paragraph id, and vice versa.
- Positions are organiser JATS paragraph ids. **This package has no PDF page
  numbers — never write "p. 1" / "page 1" / any invented page.** The
  validator rejects page-like paragraph ids.
- Inline formulae / sub- and superscripts were linearised in the text; quote
  them as they appear and do not "restore" a formula you cannot verify.
  Do not infer numbers from figures, supplementary files, or underlying
  clinical/experimental data — none are provided.

## 5. Queries — 查得到

- Write ≥3 real queries against the finished graph (templates in
  `query-templates.md`), run them with `scripts/query_graph.py`, and store
  the results in the graph's `queries` array and in `query-results.json`.
- Each query result lists the subgraph, the evidence, and — explicitly —
  what the graph **cannot** answer (`unanswerable`). A query with no result
  is reported as unanswered, never filled in from general knowledge.
- At least one query must be a cross-paper comparison (`compare` kind) that
  exercises the merge / do-not-merge decisions.

## 6. What is never done

- Never merge the two papers' conditions, samples, or numerical results
  into one conclusion. Never present a combined number.
- Never invent a DOI, author, paragraph id, page number, score, or datum.
- Never treat a label as a fact: "the task says X is about Y" is not evidence
  that paper 1 or paper 2 says so.
- Unreported items and source-internal conflicts stay in `unreported`
  verbatim — they are part of the deliverable, not a failure to hide.
