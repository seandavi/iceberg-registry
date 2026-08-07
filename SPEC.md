# iceberg-registry — specification

A public registry of anonymous-read Apache Iceberg lakes: discovery,
measured conformance, and query construction. Born from
[bioc-on-ice#59](https://github.com/seandavi/bioc-on-ice/issues/59); the design
decisions recorded there are inputs here.

**Destination (done means demonstrated, not designed):** a stranger finds a
lake they did not know existed, sees honestly what is in it, and gets a
working, dialect-correct query against it — including cross-lake joins —
without reading any lake's private documentation.

## 1. Principles

1. **Federation is data and governance, not software.** The federated query
   engine is the client (DuckDB, PyIceberg, Spark). The registry lists lakes;
   it never proxies bytes, never plans queries server-side, never holds data.
2. **Conformance is a measurement, not a gate.** The swamp problem is not bad
   data being present — it is users unable to tell what they are looking at.
   Admission requirements are minimal and mechanical; everything else is
   *measured and published*. Data is valuable even when imperfect;
   discoverability is the product.
3. **Deterministic facts, agentic narrative.** Anything that becomes a number,
   list, or diff is produced by a deterministic crawler — reproducible, cheap,
   model-free, so a change in a report always means the *lake* changed. Agents
   sit strictly downstream: summaries, join suggestions, anomaly triage.
4. **Static-first infrastructure.** Every artifact is a file in this repo or
   generated from one. Serving layers (site, API, MCP) are projections of
   those files, stateless wherever possible. No databases to lose.

## 2. Registry entries

One YAML file per lake: `registry/<name>.yaml`. Listing yourself is a pull
request touching exactly your file.

```yaml
name: bioc-on-ice
endpoint: https://icegate-bioconice.seandavi.workers.dev   # Iceberg REST base
warehouse: bioconice
access: anonymous-read          # anonymous-read | keyed (keyed entries are listed, flagged)
cors: true                      # browser/DuckDB-WASM reachable
license: CC0-1.0                # SPDX id, or `see-tables:` pointer for per-table licensing
citation: https://doi.org/...   # or citation file URL
contact: seandavi               # GitHub handle or email; used for conformance failures
operator: Sean Davis
homepage: https://github.com/seandavi/bioc-on-ice
keys:                           # identifier namespaces the lake speaks (declared;
  - ncbigene                    #   the crawler verifies and extends this list)
  - ensembl
  - ncbitaxon
  - go
versioning: release-in-rows     # release-in-rows | snapshot-only | mutable
```

`keys` and `versioning` are the two fields that make cross-lake *meaning*
possible: joins need shared identifier namespaces, and users need to know what
a join means temporally. `versioning` is declared per entry because it is not
generally inferable; the crawler heuristically checks it (presence of
validity-interval columns) and flags disagreement.

## 3. Conformance

### 3.1 The admission floor — mechanical, pass/fail, tiny

Run by CI against the live endpoint on the admission PR:

1. Anonymous `GET /v1/config?warehouse=…` returns 200 (or, for `access: keyed`,
   the entry documents how access is granted).
2. At least one table loads and a stock client reads actual data with vended
   credentials.
3. `license` present and machine-readable. The one non-negotiable beyond
   "it works": unlicensed data is undistributable regardless of quality, and
   it is the only defect a user cannot discover by looking.
4. `contact` present.

Every check is objective and scriptable; PR review never involves judgment
calls, so admission never becomes a governance fight.

### 3.2 Everything else — observed, never required

The crawler measures; the registry publishes. Low scores never block listing
and never trigger removal. A badly-documented lake stays listed and *visibly*
badly-documented — honest to users, and a free, specific to-do list for its
operator. Improvement is self-serve; the registry never nags.

## 4. The deterministic crawler

Metadata-only, bounded by construction: schemas, snapshot summaries, table
properties, and at most a tiny sample read per lake to prove the vended-read
path. Never `COUNT(*)`; row counts come from snapshot summaries. Write budget:
zero — the crawler holds no write credential of any kind.

Per lake it emits `reports/<name>/report.json` (diffable, schema-versioned)
and a rendered `report.md`:

- table inventory: namespace, name, row count, file count, size
- schema legibility: column-doc coverage %, table comments present
- **key surface**: identifier namespaces observed — from CURIE-prefix table
  properties where present (e.g. `bioc.column.*.prefix`), name heuristics
  (`*_id`, `taxon_id`, …) otherwise; verified against the entry's declared `keys`
- snapshot recency per table (staleness signal)
- versioning-model heuristic vs. declared `versioning`
- CORS observed vs. declared
- conformance-floor re-verification

Cadence: weekly via CI schedule, plus on every admission PR. Report diffs are
committed, so drift is visible history, not a dashboard that forgets. Entry
status derived mechanically: `active` | `stale` (data unchanged > N months —
informational) | `unreachable since <date>`. Removal policy: prolonged
unreachability or license violation only, via PR with the crawler evidence.

From all reports, CI regenerates the **discoverability index**:
`index/keys.json` — the inverted map *identifier namespace → lakes speaking
it*. "Show me every lake with `ncbitaxon` keys" is the query a stranger
actually has; no per-lake README answers it.

## 5. The agentic layer

Consumes crawler facts; never generates them. Jobs, in value order:

1. **Narrative summaries** per lake ("covers curated microbial signatures;
   joins to gene-centric lakes via NCBI Taxonomy ids"), regenerated when the
   underlying report materially changes, committed alongside it.
2. **Cross-lake join suggestions**: given the key index, propose concrete
   join templates between lake pairs ("bioc-on-ice ↔ X via `ncbigene`"),
   which feed §6.
3. **Diff triage**: read the weekly report diff, flag anomalies worth a human
   look (schema breaks, mass row-count drops, staleness transitions) as issues.
4. **Admission review assistance**: a first-pass review comment on admission
   PRs — floor results plus observations — with the human merge decision
   unchanged.

## 6. Query construction

The second product, layered on the same files. Canonical facts →
dialect-correct artifacts:

- **Attach snippets**, generated from each entry: DuckDB `ATTACH` (with
  `AUTHORIZATION_TYPE 'none'` for anonymous lakes), PyIceberg `load_catalog`,
  Spark conf, Trino properties. Deterministic templating — no model needed.
- **Query transpilation with sqlglot**: canonical queries (per-lake examples,
  cross-lake join templates from §5.2) are stored once in a canonical dialect
  and emitted per engine via sqlglot — the tool's actual sweet spot, unlike
  intra-pipeline SQL where it earns nothing. Round-trip parse also serves as
  CI lint for stored example queries.
- **Cross-lake scaffolding**: given two lakes + a shared key namespace from
  the index, emit the attach-both-plus-join skeleton in the user's dialect.

## 7. Infrastructure phases

Ship in order; each phase is useful without the next. Everything through P2
runs on CI + static hosting — no servers to operate.

- **P0 — files + CI** (this spec's core): registry entries, crawler on
  schedule and on PRs, reports, key index, attach-snippet generation.
- **P1 — static site + JSON "API"**: a generated site over the reports and
  index; the JSON files themselves *are* the read API (stable paths,
  versioned schema). Discoverability for humans and scripts without a server.
- **P2 — MCP server**: the discovery-and-query surface for LLM clients.
  Tools: `list_lakes`, `lake_report`, `find_lakes_by_key`, `attach_snippet`,
  `construct_query` (sqlglot-backed, dialect parameter). Reads only the
  published static files, so it can run anywhere, stateless. This is where
  "chat interface" mostly falls out for free: any MCP-capable client becomes
  the chat interface.
- **P3 — hosted chat** (only if demand shows): a thin web client over P2 plus
  DuckDB-WASM execution against CORS-enabled lakes — the browser demo from
  bioc-on-ice#59, generalized.

## 8. Governance

- Admission: PR + CI floor + human merge. Dispute and removal: issue + PR,
  with crawler evidence; availability expectations are per-entry (a down lake
  fails only its own queries; contact is recorded so it is debuggable).
- This spec is versioned; report schema changes bump `report_schema_version`
  and keep old reports readable.
- Writers' operational notes live in reports too where observable (e.g. R2
  Data Catalog per-table commit and catalog-wide write rate limits) — reader
  experience is the registry's concern, but writer surprises documented once
  save every member lake a debugging day.

## 9. Out of scope

Returns only if the destination is redrawn: server-side federated query
engines or cross-lake pushdown; write federation; catalog proxying (that is a
gateway's job — e.g. icegate — and a proxied lake lists like any other);
central data hosting; any stateful service the registry must operate.

## 10. Milestones

1. `registry/bioc-on-ice.yaml` + crawler MVP producing its report and passing
   the floor — the registry's first member is its own reference
   implementation. (Its conformance record already exists: bioc-on-ice#59.)
2. Second lake listed (a second self-operated catalog may stand in until a
   real partner exists) + the key index + cross-lake join demo from stock
   DuckDB.
3. Weekly recheck live; first diff-triage issue filed by the agent.
4. MCP prototype answering "which lakes speak ncbitaxon?" and emitting a
   working cross-lake query.
