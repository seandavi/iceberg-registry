# Vocabulary

The words we use for the public data products and how they fit together. Use these words
in code, docs, issues and column names. Each term is defined in one place: this file owns
the public side, and
[cdsci-lake's CONTEXT.md](https://github.com/seandavi/cdsci-lake/blob/main/CONTEXT.md)
owns the private side (source, run, watermark, snapshot).

**Lake**:
The private `cdsci-lake`, where data are collected and prepared. Only that.
_Avoid_: "lake" for anything public.
_Known elsewhere as_: data lake or lakehouse, used there for any such store.

**Product**:
A public, versioned set of tables with one owner and one repository.
_Avoid_: lake, resource, dataset.
_Known elsewhere as_: data product; `dcat:Dataset`.

**Release**:
One immutable, identified version of one product. The product chooses the identifier: a
date (`2026-12-27`), a month (`2026-12`) or the upstream's own name (`r7`).
_Avoid_: snapshot, which in the lake means a DuckLake commit.

**Bundle**:
The files that make up a release: Parquet, a manifest, Croissant metadata, and usually a
DuckDB file of views.
_Known elsewhere as_: close to `dcat:Distribution`.

**Prefix**:
The kind of identifier a column holds, written as a [Bioregistry](https://bioregistry.io)
prefix such as `ncbigene` or `ncbitaxon`. Two tables can be joined directly when they
have columns with the same prefix and write the identifiers the same way.
_Avoid_: key, namespace.
_Known elsewhere as_: CURIE prefix.

**Crosswalk**:
A table that links identifiers from one system to another, where each row carries its
justification. It is a kind of table, not a kind of product, so any product can hold one.
The two sides need not be equivalent: a crosswalk can say that a file came from a sample.
_Avoid_: linkset, bridge. "Concordance" is taken: `cdsci.publish.concordance` compares two
releases of one product.
_Known elsewhere as_: mapping set (SSSOM).

**Justification**:
How a crosswalk row is known, for example stated by the source, matched by name, or
curated by hand. Never blank.
_Known elsewhere as_: `mapping_justification` (SSSOM).

**Catalog**:
The generated list of products, their tables and their prefixes. It holds no data.
_Avoid_: registry, hub. A DuckLake or Iceberg catalog is a different thing and is always
named in full.
_Known elsewhere as_: data catalog; `dcat:Catalog`.

**Edition**:
A dated, tested set of releases, one per product, that work together. Cite an edition when
a result used more than one product.
_Avoid_: release, which belongs to one product; "latest".
_Known elsewhere as_: no common term. A Bioconductor release is the nearest analogy: a set
of package versions tested together.

**Federation**:
The whole arrangement: products published separately, connected by shared prefixes and
crosswalks, listed in the catalog and pinned by editions.
