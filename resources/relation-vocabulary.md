# Relation vocabulary (controlled — use only these)

| relation | meaning | direction | typical evidence |
|---|---|---|---|
| `uses` | subject employs object (method/material) in its work | method/task → method/material | "we used X to …", "X was applied" |
| `compares` | subject is compared with object in the paper | method/material → method/material | a comparison table / sentence naming both |
| `outperforms` | subject beats object **on a stated metric under stated conditions** | winner → loser | numeric comparison + metric + condition |
| `underperforms` | subject is worse than object on a stated metric/condition | loser → winner | as above, reversed |
| `supports` | subject evidence backs object claim | evidence/conclusion → conclusion | "these results support …" |
| `contradicts` | subject evidence conflicts with object claim **on the same defined object/conditions** | evidence → claim | explicit conflict; see note below |
| `measures` | subject quantifies object | method/metric → metric | "X was measured by …" |
| `reports` | subject (paper/researcher) states object | researcher/paper → conclusion/metric | authors' own statement |
| `applies_to` | subject method/task applies to object domain/material | method/task → material/task | "X was applied to …" |
| `is_a` | subject is an instance/kind of object | entity → entity | definition in the paper |
| `authored_by` | paper/conclusion is authored by researcher | paper/conclusion → researcher | author list / manifest |
| `cites` | subject cites object (a paper or a claim) | paper → paper/claim | citation in text |
| `defines` | subject defines object (abbreviation, term) | paper/paragraph → entity | "X (hereafter Y)" |
| `produces` | subject yields object | method/material → material/metric | "X produced Y" |
| `requires` | subject needs object as a precondition | task/method → material/method | "X requires …" |

## Rules

- `outperforms` / `underperforms` **must** carry `condition` = metric +
  dataset/sample/setting as stated. A bare "better" with no metric is not
  an `outperforms` edge — use `compares` with the quoted wording, or record
  it in `unreported`.
- `contradicts` is the most misused relation. Two different numbers in two
  different papers are **not** a contradiction: different samples, models,
  datasets, or conditions make them incomparable. Use `contradicts` only
  when a paper says so, or when the same metric on the same defined object
  under the same stated conditions gives different values — and then quote
  both values with both source ids in `do_not_merge` / `unreported`.
- `supports` needs a stated link, not co-occurrence. A conclusion and a
  result in the same paragraph do not automatically support each other.
- Never invent a relation to "complete" the graph. A sparse graph with
  honest gaps scores better than a dense graph with invented edges.
- `strength`: `direct_quote` (the quote states the relation) or
  `paraphrase_supported` (the quote directly entails it). `inferred_weak`
  edges are flagged in validation output and must never answer a query.
