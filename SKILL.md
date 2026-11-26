---
name: literature-knowledge-graph
description: Build an evidence-bound knowledge graph from two independent papers — extract researcher/material/method/task/metric/conclusion entities, relations from a controlled vocabulary, alias merges with recorded basis, do-not-merge conflicts, per-node/per-edge source binding (source_id + JATS paragraph_id + verbatim quote), at least 3 executed queries, and incremental-update rules. Use when asked to turn literature into a queryable, verifiable graph, or to answer questions about papers with traceable evidence.
---

# Literature Knowledge Graph — 文献知识图谱构建

Turn two independent papers into one queryable graph in which every node and
every edge can be traced back to a specific paper, paragraph, and verbatim
quote — and in which nothing from one paper is silently merged into the other.

## When to use this Skill

Use it when the task is to build a knowledge graph from literature, answer
questions about papers with evidence, align entities across papers, or update
a graph with a new paper. Do **not** use it to summarise a single paper
without a graph, or to answer from general knowledge — every claim here must
come from the supplied papers.

## Inputs (read them in this order)

1. `/input/case.json` — `case_id` and the input-file list for this case.
2. `corpus-manifest.json` — the authority for which paper is which
   (`source_id`, DOI, title, authors, source hash, licence). **The root
   DOI/title/authors belong to paper 1 only; never copy them onto paper 2.**
3. `primary-material.json` (paper 1) and `secondary-material.json`
   (paper 2) — the full paragraph texts. `material.json` is only a
   paragraph index of the two, not a third paper and not evidence on its own.
   `secondary-publisher.xml` is paper 2's JATS source for checking a
   paragraph id or a linearised formula.
4. If a PDF is supplied instead of JSON/XML text, extract it with
   `pdftotext -layout` (poppler; present on this VM — verify with
   `which pdftotext`). If `pdftotext` is absent at evaluation time, fall back
   to the supplied JSON/XML text and record the fallback in `result.json`.

## Workflow (5 steps)

### Step 1 — Inventory and save a partial deliverable first

Read the manifest and both papers. Write `/app/work/inventory.json` now:
`case_id`, both `source_id`s with DOI/title/authors copied from the manifest,
the input files actually read, and any file that is missing. A missing file
is recorded as missing — never reconstructed. This file is the first honest
partial deliverable; everything later builds on it.

### Step 2 — Extract entities and relations (see resources/extraction-guide.md)

- Entity types (only these six): `researcher`, `material`, `method`, `task`,
  `metric`, `conclusion`. A node exists only if the object is named in a
  paper paragraph — no commonsense concepts, no background the model knows.
- Relations (only the vocabulary in `resources/relation-vocabulary.md`):
  `uses`, `compares`, `outperforms`, `underperforms`, `supports`,
  `contradicts`, `measures`, `reports`, `applies_to`, `is_a`,
  `authored_by`, `cites`, `defines`, `produces`, `requires`. Direction is
  part of the claim. An edge exists only if one paragraph states or directly
  entails the relation — co-occurrence, review paraphrase, and speculation
  are never direct evidence.
- Every node and every edge carries `source_id` + `paragraph_id` + a short
  verbatim quote (≤400 chars). **Positions are organiser JATS paragraph
  ids, never PDF page numbers** — this package has no PDF page numbers, so
  never write "p. 1" / "page 1" or any invented page.
- Every edge carries a `condition` (dataset / sample / metric / setting as
  stated; empty string only if the source states none) and a `strength`
  (`direct_quote` / `paraphrase_supported` / `inferred_weak`; weak edges
  never answer a query).
- Keep the graph in `/app/work/graph.json` following
  `resources/schema.json`. Save it after extraction, before querying — a
  partial graph is a valid intermediate deliverable.

### Step 3 — Align aliases, record merges AND non-merges

For each candidate alias pair decide MERGE or DO-NOT-MERGE and record it —
there is no silent default (rules in `resources/extraction-guide.md` §3):

- **MERGE** only with a stated basis (paper-defined abbreviation, same
  DOI/sample/dataset id). Record in `merge_log` with basis + source +
  paragraph. One canonical node, aliases listed on it.
- **DO-NOT-MERGE** when the same term names different objects: different
  sample / model instance / dataset / conditions across papers, or the same
  abbreviation with different expansions. Record in `do_not_merge` with the
  reason and both source ids.
- **Never force every alias to merge.** A shared generic method/material
  term does **not** mean two papers used the same physical sample, model
  instance, dataset, or conditions. Never merge the two papers' conditions,
  samples, or numbers into one conclusion, and never present a combined
  number. Same-file multiple formats of one paper are not cross-paper
  evidence.

### Step 4 — Validate, query, export (run the scripts)

```bash
python3 scripts/validate_graph.py --graph /app/work/graph.json --manifest corpus-manifest.json --out /app/work/validation.json
# fix every error (exit code 1) before proceeding; warnings are reviewed, not ignored
python3 scripts/query_graph.py --graph /app/work/graph.json --queries /app/work/queries.json --out /app/work/query-results.json
python3 scripts/export_graph.py --graph /app/work/graph.json --out-dir /app/work/export
```

- Write ≥3 real queries first (`/app/work/queries.json`; templates in
  `resources/query-templates.md`). At least one must be a cross-paper
  `compare` query exercising the merge / do-not-merge decisions.
- Copy each executed query result into the graph's `queries` array.
- A query with no result is reported as `unanswerable` — never filled in
  from general knowledge. "No outperforms relation in the graph" and
  "different objects — kept as separate nodes" are successful answers.
- `export_graph.py` produces `graph.md` (readable tables + merge/conflict
  logs), `graph.dot` (Graphviz; render with `dot -Tpng` only if Graphviz is
  installed — `graph.md` is the readable export otherwise), and `edges.csv`.

### Step 5 — Write result.json and finish

Write `/app/output/result.json` with **all** original `output_contract`
fields from the case plus `case_id`, and at minimum:

```json
{
  "case_id": "<from /input/case.json>",
  "status": "complete | partial | unanswerable",
  "sources": [{"source_id": "...", "doi": "...", "title": "...", "authors": ["..."]}],
  "graph": { "nodes": 0, "edges": 0, "merge_log_entries": 0, "do_not_merge_entries": 0 },
  "queries": [{"id": "q1", "question": "...", "answer": "...", "node_ids": [], "edge_ids": [], "unanswerable": ""}],
  "unreported": ["...things the papers do not report, source-internal conflicts..."],
  "uncertainty": ["...judgements that remain uncertain and why..."],
  "change_log": [{"date": "...", "change": "..."}],
  "validation": {"status": "pass", "errors": [], "warnings": []},
  "limits": ["...what this graph does not cover..."]
}
```

Also copy `graph.json`, `query-results.json`, and `export/graph.md` into
`/app/output/`. `status` is `partial` if any required part is missing (say
which), `unanswerable` if the inputs cannot support a graph at all (say
why). Never claim `complete` with validation errors outstanding.

## Incremental update (new paper joins)

Follow `resources/incremental-update.md`: register the new source from its
manifest entry, extract it as a fresh pass with continuing node ids (never
renumber, never reuse an id for a different object), align each new node
against existing ones (merge with basis / do-not-merge with reason /
undecided → keep separate + record in `unreported`), re-validate, re-run
the same queries, and record what changed in `change_log`.

## What is never done

- Never invent a DOI, author, paragraph id, page number, score, or datum.
- Never infer numbers from figures, supplementary files, or underlying
  clinical/experimental data — none are provided.
- Never treat a task label as evidence that a paper says something.
- Unreported items and source-internal conflicts stay in `unreported` —
  they are part of the deliverable, not a failure to hide.

## Dependencies and fallbacks

- Python 3 stdlib only for all three scripts (verified on Python 3.12.3;
  no third-party packages). Node is not required.
- `pdftotext` (poppler 24.02.0 on this VM) for PDF input only; JSON/XML
  text is the primary input and needs no tool. LibreOffice, LaTeX, pandoc,
  tesseract, and Graphviz are **not** required; if Graphviz is absent, skip
  the PNG render and ship `graph.md`.
- Platform-declared resources referenced by name: `pdf-text-tool`
  (pdftotext fallback above), `scientific-python` (stdlib scripts),
  `official-deepseek-harness` (the evaluation runner), `execution-contract`
  (result.json fields). No other declared resource is required by this Skill.
- Deterministic: scripts sort all output by id; extraction judgements are
  recorded (merge/do-not-merge logs), not hidden, so a re-run can be
  compared field by field.

## Self-check (before reporting done)

1. `validate_graph.py` exits 0 (no errors).
2. ≥3 queries executed; each has an answer or an explicit `unanswerable`.
3. Every node/edge has `source_id` + `paragraph_id` + quote; no paragraph
   id looks like a page number; paper 1's DOI/title/authors appear nowhere
   on paper 2's nodes.
4. `merge_log` and `do_not_merge` are both non-empty in a two-paper case
   (if either is empty, re-check the alias candidates — an empty log usually
   means the check was skipped, not that there was nothing to decide).
5. `result.json` exists under `/app/output/` with `case_id` and an honest
   `status`.

## Minimal example

See `examples/minimal-example.md` (input + labelled EXAMPLE output). The
worked sample files are `examples/sample-input.json`,
`examples/sample-graph.json`, and `examples/sample-queries.json` — all
clearly marked SAMPLE, invented by the builder to test the scripts, not
official cases.
