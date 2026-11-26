# Query templates — at least 3 real queries per case

Write the case queries as a JSON array and run them with
`scripts/query_graph.py --graph graph.json --queries queries.json --out query-results.json`.
Every result records the subgraph, evidence, and what is unanswerable.

## Template Q1 — methods in use (kind: neighbors)

```json
{"id": "q1", "kind": "neighbors",
 "question": "Which methods does paper 1 use, and what evidence supports each use?",
 "node_label": "<a task or paper node label from paper 1>"}
```
Ask the same for paper 2 as a second query if useful. The answer is the
incident `uses` edges with their evidence — not a list of methods the model
remembers about the topic.

## Template Q2 — comparison outcome (kind: by_relation)

```json
{"id": "q2", "kind": "by_relation",
 "question": "Which outperforms/underperforms relations exist, on what metric and under what conditions?",
 "relation": "outperforms"}
```
If the result is empty, the honest answer is "no outperforms relation in
the graph" — do not upgrade a `compares` edge into an `outperforms` edge.

## Template Q3 — cross-paper comparison (kind: compare) — REQUIRED

```json
{"id": "q3", "kind": "compare",
 "question": "Do the two papers study the same <material/method/sample>, or different ones?",
 "label_a": "<paper 1 label>", "label_b": "<paper 2 label>"}
```
This query must exercise the merge / do-not-merge decision. The correct
answer is often "different objects — kept as separate nodes" with the
`do_not_merge` reason. That is a successful query, not a failure.

## Template Q4 — trace a claim to its evidence (kind: evidence)

```json
{"id": "q4", "kind": "evidence",
 "question": "What is the source binding for conclusion '<label>'?",
 "node_label": "<conclusion label>"}
```

## Template Q5 — connection between two objects (kind: path)

```json
{"id": "q5", "kind": "path",
 "question": "How is <label A> connected to <label B> in the graph?",
 "from_label": "<label A>", "to_label": "<label B>"}
```
"No path" is a valid, reportable result.

## Template Q6 — coverage check (kind: by_type)

```json
{"id": "q6", "kind": "by_type",
 "question": "Which metrics does the graph contain, and which paper does each come from?",
 "type": "metric"}
```

## Rules

- Query labels must match node labels in the graph exactly (case-insensitive).
  A label that matches nothing makes the query `unanswerable` — fix the
  label, do not invent a node.
- At least 3 queries per case; include Q3 (cross-paper compare) always.
- Copy each executed query result into the graph's `queries` array
  (`id`, `question`, `answer`, `node_ids`, `edge_ids`, `unanswerable`).
