# Specification

What this repository must do. Terms are defined in [CONTEXT.md](CONTEXT.md), and the
reasoning is in [ADR-0001](docs/adr/0001-federate-metadata-not-storage.md).

**Done means:** someone who has read no product's documentation can find the products that
hold an identifier, join two of them with one short query, and repeat that query a year
later.

## 1. Principles

1. **No data here.** The catalog describes files that products host. The user's client
   reads them.
2. **Facts are measured.** Counts, columns and prefixes come from published metadata by a
   repeatable script. Any text an agent writes is kept apart from them.
3. **Gaps are shown, not hidden.** A product that falls short is listed with its gaps.
4. **Static files only.** A site, API or MCP server may read these files, but none is
   needed to use them.

## 2. The product contract

A product publishes, for each release:

| Requirement | Why |
|---|---|
| Croissant 1.1 at a stable URL | One format for every product |
| A licence, or a statement that none was found | Users cannot see this from the data |
| sha256 for every file | Editions pin files by hash |
| A Bioregistry prefix on every identifier column | Makes joins findable |
| A permanent copy with a version tag | Editions must outlive short-term storage |

Prefixes are written the way `cdsci-publish` writes them, as an extra `dataType`:

```json
"dataType": ["sc:Integer", "bioregistry:ncbitaxon"]
```

Identifiers with no Bioregistry prefix are described in the column's text and listed as a
gap. Every crosswalk has a justification column.

### Where the products stand (2026-12-30, read from their repositories)

| Product | Croissant | Prefixes | To do |
|---|---|---|---|
| biocOnIce | 1.1 | yes | none known |
| OmicIDX | 1.1 | no | declare prefixes |
| Cancer Basemap | not found | no | move to a `cdsci-publish` with Croissant; declare prefixes |
| HTAN | not found | no | publish Croissant; its `manifest.json` says version 1 but differs from the `cdsci-publish` version 1 |
| CDA | 1.0 | no | move to 1.1; declare prefixes; source metadata has no explicit licence |

## 3. Catalog entries

One file per product, `catalog/<name>.yaml`. It holds only what Croissant cannot say:

```yaml
name: bioconice            # the name used in SQL
repository: https://github.com/seandavi/bioc-on-ice
croissant: https://bioconice.cancerdatasci.org/data/latest/croissant.json
duckdb: https://data.bioconice.cancerdatasci.org/latest/bioconice.duckdb   # optional
archive: https://huggingface.co/datasets/seandavis/bioconice
contact: seandavi
```

An entry is accepted when its Croissant file loads, one table can be read without an
account, and licence and contact are present. Other gaps are reported and do not block it.

## 4. Generated files

A scheduled CI job reads every entry and writes:

- **`catalog.parquet`**: one row per product, table and column, with type, description and
  prefix
- **`prefixes.json`**: each prefix, and the columns that hold it
- **`attach.sql`**: makes every product available in DuckDB under its own name. It attaches
  the product's DuckDB file, or builds views over its Parquet if there is none.
- **`report.md`**: gaps against the contract, and what changed since the last run

After `attach.sql`, tables are addressed as `product.schema.table`.

## 5. Editions

One file per edition, `editions/YYYY-MM.yaml`. For each product it gives the release, the
permanent copy's URL and tag, and the sha256 of every file used by the edition's tests. A
published edition never changes.

An edition is published when:

1. every pinned file is present and matches its hash;
2. every example query runs on the pinned releases;
3. each tested join reports how many identifiers matched, and none has fallen below its
   recorded floor.

Hugging Face limits anonymous requests, so clients should download an edition's tables and
query them locally.

## 6. Order of work

1. **Contract:** bring HTAN and CDA onto Croissant 1.1, and declare prefixes in every
   product.
2. **Catalog:** entries for the five products and the four generated files.
3. **First cross-product question:** one that no single product can answer, joining HTAN
   and CDA.
4. **First edition:** the releases that answer it, with that query as a test.
5. **Later, if wanted:** a read-only MCP server and a small site over the same files.

## 7. Out of scope

Hosting data, extraction and cleaning, server-side queries, a merged schema, writing to
products, and Iceberg catalogs or gateways. Publishing code and the manifest schema stay in
[`cdsci-publish`](https://github.com/seandavi/cdsci-lake/tree/main/packages/cdsci-publish).

## 8. Open questions

- Should outside products be listed, and when? See
  [issue #1](https://github.com/seandavi/iceberg-registry/issues/1).
- How often should editions come out? The products release daily to monthly, or only when
  the upstream source does.
- Where are the generated files served?
