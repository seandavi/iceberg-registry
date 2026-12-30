# 0001. Federate metadata, not storage

- Status: Proposed
- Date: 2026-12-30

## Context

This repository was founded on 2026-08-07 as `iceberg-registry`, a public list of
anonymous-read Apache Iceberg lakes. An entry was an Iceberg REST endpoint.

The products have since moved off Iceberg. OmicIDX
([ADR-0004](https://github.com/seandavi/omicidx/blob/main/docs/adrs/0004-public-serving-parquet-plus-views-sql.md)),
biocOnIce
([ADR-0014](https://github.com/seandavi/bioc-on-ice/blob/main/docs/adr/0014-public-releases-are-parquet-plus-duckdb-views.md))
and Cancer Basemap
([ADR-0001](https://github.com/seandavi/cancer-on-ice/blob/main/docs/adr/0001-public-releases-monthly-parquet-bundles.md))
publish releases of Parquet files with DuckDB views. HTAN and CDA publish Parquet on
Hugging Face. The last two ADRs note that the registry entry they planned has lost its
basis.

The need remains: a user should be able to find these products, see how they join, and
repeat an analysis that used several of them.

## Decision

1. **Products stay separate.** Each keeps its own repository, schema, cadence and storage.
   Nothing is copied into a shared store.
2. **The shared contract is metadata.** Every product publishes
   [Croissant 1.1](https://docs.mlcommons.org/croissant/docs/croissant-spec-1.1.html) with
   a licence, a sha256 for every file, and a prefix on every identifier column.
3. **The catalog is generated** from that metadata and served as static files.
4. **Products connect through shared prefixes and crosswalks**, not a merged schema.
5. **Editions pin the set.** An edition names one release of each product and is published
   only after cross-product queries pass on it.
6. **Iceberg endpoints are no longer entries here.** icegate has no role in the federation.
7. **The catalog starts with our own products.** Prefixes come from Bioregistry. An
   unknown prefix is flagged and still listed.

## What this changes from the founding spec

- **Scope is narrower.** The founding aim was that a stranger could find any public
  Iceberg lake. The first aim is now that five products we run work together. Listing
  outside products stays possible, since an entry is only a Croissant URL.
- **Decision 7 bears on
  [issue #1](https://github.com/seandavi/iceberg-registry/issues/1)** (domain-general or
  bio-specific): biology first, with nothing that shuts out other fields. The issue stays
  open until the owner accepts this.
- **Kept:** measured facts over self-description, static files, no server-side queries,
  and no central copy of the data.

## Alternatives considered

- **One merged schema**, with a single `subject` or `sample` table. The sources disagree
  for real reasons, and we would own every conflict.
- **One shared catalog database** (Iceberg or DuckLake). OmicIDX's three months of access
  logs showed flat Parquet taking 99% of requests and no real use of an attached DuckLake
  catalog. An Iceberg catalog also brings credential vending, which static files do not need.
- **A central query service.** It would have to be run, secured and paid for, and DuckDB
  already does the joins.
- **Our own `manifest.json` as the contract.** `cdsci-publish` keeps writing it, but an
  outside product could not take part without adopting our code.

## Consequences

- HTAN and CDA need work before they meet the contract. SPEC.md lists the gaps.
- Joins across products are only as good as the prefixes. Undeclared columns cannot be
  found, so declaring prefixes is the first work, not polish.
- Views that span products fail unless those products are attached first. The catalog
  therefore ships a script (`attach.sql`), not one database file.
- Dated releases on R2 expire, so editions must point to permanent copies.
