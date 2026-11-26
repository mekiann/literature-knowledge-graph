# Usage & method — literature-knowledge-graph Skill

## What this Skill does

Builds an evidence-bound knowledge graph from **two independent papers** and
answers real queries against it. Workflow in 5 steps (full detail in
`SKILL.md`):

1. **Inventory** — read `/input/case.json`, then `corpus-manifest.json`
   (paper identities), then both papers (`primary-material.json`,
   `secondary-material.json`). Save `/app/work/inventory.json` first.
2. **Extract** — entities (6 types) + relations (15-term controlled
   vocabulary), each bound to `source_id` + JATS `paragraph_id` + verbatim
   quote, into `/app/work/graph.json` per `resources/schema.json`.
3. **Align** — every alias candidate gets a recorded MERGE (with basis) or
   DO-NOT-MERGE (with reason). Shared generic terms across papers are
   usually *different* objects, not merges.
4. **Validate → query → export** — run the three stdlib scripts; ≥3 real
   queries including one cross-paper comparison; export readable `graph.md`.
5. **Report** — `/app/output/result.json` with `case_id`, honest `status`,
   sources, queries, `unreported`, uncertainty, change log, validation.

## Running it on a case (exact steps for a stranger/agent)

```bash
# 0. Locate the Skill (installed by the platform under /skills/weekly-skill)
#    and the case input:
ls /input/case.json
cat /input/case.json          # note case_id and input files
mkdir -p /app/work /app/output

# 1. Inventory (read corpus-manifest.json + both material files; record what was read)
#    -> /app/work/inventory.json

# 2-3. Extract + align following resources/extraction-guide.md
#    -> /app/work/graph.json, /app/work/queries.json  (templates: resources/query-templates.md)

# 4. Validate, query, export (scripts live in the Skill's scripts/ dir):
python3 scripts/validate_graph.py --graph /app/work/graph.json --manifest corpus-manifest.json --out /app/work/validation.json
#    exit 0 = pass; exit 1 = errors listed in validation.json — fix them, do not proceed
python3 scripts/query_graph.py --graph /app/work/graph.json --queries /app/work/queries.json --out /app/work/query-results.json
python3 scripts/export_graph.py --graph /app/work/graph.json --out-dir /app/work/export
#    produces export/graph.md, export/graph.dot, export/edges.csv

# 5. Write /app/output/result.json (all output_contract fields + case_id, status,
#    sources, queries, unreported, uncertainty, change_log, validation, limits)
#    and copy graph.json, query-results.json, export/graph.md into /app/output/
```

## Input discovery

| File | What it is | Where it is read from |
|---|---|---|
| `case.json` | case id + input-file list | `/input/case.json` |
| `corpus-manifest.json` | per-paper source_id, DOI, title, authors, hash, licence | case input dir |
| `primary-material.json` | paper 1 full paragraph text | case input dir |
| `secondary-material.json` | paper 2 full paragraph text | case input dir |
| `material.json` | paragraph index of the two papers (not a paper, not evidence) | case input dir |
| `secondary-publisher.xml` | paper 2 JATS source (check paragraph ids / linearised formulae) | case input dir |
| PDF (if supplied) | extract with `pdftotext -layout` | case input dir |

**Root DOI/title/authors belong to paper 1 only.** Never copy them onto
paper 2. Positions are organiser JATS paragraph ids, never PDF page numbers
(this package has no PDF page numbers).

## Dependencies and fallbacks (verified on this VM, 2026-11-26)

| Capability | This VM | Evaluation image | Fallback |
|---|---|---|---|
| Python 3 (scripts) | 3.12.3, stdlib only | pinned image, Python 3 expected | scripts use no third-party packages |
| Node | 24.22.1 | not required | not used by this Skill |
| `pdftotext` (PDF input) | poppler 24.02.0 present | `pdf-text-tool` declared | use supplied JSON/XML text; record fallback |
| LibreOffice / LaTeX / pandoc / tesseract / Graphviz | LibreOffice present; LaTeX, pandoc, tesseract absent | not required | none needed; skip PNG render if Graphviz absent, ship `graph.md` |
| Network / API keys | none needed | none needed | — |

## Local test (builder's own run, 2026-11-26)

Sample input (invented by the builder, clearly labelled SAMPLE — two tiny
fake papers about chromatography, `examples/sample-input.json`) and a
hand-built sample graph (`examples/sample-graph.json`, 8 nodes, 4 edges,
1 merge, 3 do-not-merge entries) plus 3 sample queries
(`examples/sample-queries.json`).

```bash
python3 scripts/validate_graph.py --graph examples/sample-graph.json --out /tmp/kg-test/validation.json
# -> exit 0, status pass, 8 nodes / 4 edges, 0 errors, 3 warnings (W2: same sentence
#    legitimately evidences two nodes in the tiny sample)
python3 scripts/query_graph.py --graph examples/sample-graph.json --queries examples/sample-queries.json --out /tmp/kg-test/query-results.json
# -> exit 0, 3 queries run: 2 answered, 1 unanswered (no 'outperforms' relation — correctly reported, not invented)
python3 scripts/export_graph.py --graph examples/sample-graph.json --out-dir /tmp/kg-test/export
# -> exit 0, graph.md + graph.dot + edges.csv written
# Negative test: a graph with paragraph_id "page 3" and an unrecorded duplicate node
# -> validate_graph.py exit 1, errors E6 (page-like paragraph id) and E4 (duplicate node)
```

## Limits (honest)

- Extraction quality depends on the executing model reading the papers; the
  scripts validate structure and evidence completeness, they cannot verify
  that a quote really states the claimed relation — the human reviewer can,
  because every edge carries its quote and paragraph id.
- The graph covers only the two papers in the case; it says nothing about
  the wider literature.
- No figures, supplementary files, or underlying data are provided, so no
  numbers are inferred from them; anything not in the text is `unreported`.
- Abbreviation/alias decisions that the text does not settle are kept as
  separate nodes and recorded, not guessed.
- Budgets: the Skill is designed to fit the platform budget (64 model
  requests, 900 s, 16384 tokens/response) — extraction is one careful pass
  per paper plus a short alignment pass; the scripts run in under a second.

## Self-check method

Run the 5 checks in `SKILL.md` ("Self-check") before reporting done. The
fastest mechanical check is: `validate_graph.py` exit 0, `query-results.json`
shows ≥3 queries with every result carrying either an answer or an explicit
`unanswerable`, and `result.json` exists under `/app/output/` with the case's
`case_id` and an honest `status`.

## File map

- `SKILL.md` — the Skill (this file's companion; read it first at runtime)
- `README.md` — this usage/method doc
- `resources/schema.json` — graph JSON schema
- `resources/extraction-guide.md` — extraction / alignment / evidence rules
- `resources/relation-vocabulary.md` — the 15 controlled relations
- `resources/query-templates.md` — ≥3 query templates (incl. cross-paper compare)
- `resources/incremental-update.md` — adding a new paper without renumbering
- `scripts/validate_graph.py` — schema/evidence/duplicate/merge validation
- `scripts/query_graph.py` — executes queries against graph.json
- `scripts/export_graph.py` — readable graph.md + graph.dot + edges.csv
- `examples/minimal-example.md` — minimal call example (labelled EXAMPLE)
- `examples/sample-input.json`, `examples/sample-graph.json`,
  `examples/sample-queries.json` — builder's SAMPLE test fixtures (invented)
