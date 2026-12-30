# cdsci-federation

Where work that spans the cdsci data products is coordinated. It holds the shared
vocabulary, the decisions that bind more than one product, the catalog of products, and
the tested sets of releases we call editions.

It holds no data and runs no servers. Each product is built and published from its own
repository, and your own client (DuckDB, Polars, Arrow, R) does the joining.

- **[CONTEXT.md](CONTEXT.md)**: what the words mean
- **[SPEC.md](SPEC.md)**: what this repository must do
- **[docs/adr/](docs/adr/)**: why decisions went the way they did

**Status:** vocabulary and specification only. The catalog and editions are not built yet.

## Products

| Product | Covers | Repository |
|---|---|---|
| OmicIDX | SRA, GEO, BioSample and BioProject metadata | [omicidx](https://github.com/seandavi/omicidx) |
| biocOnIce | Genes, transcripts, ontologies and other annotation | [bioc-on-ice](https://github.com/seandavi/bioc-on-ice) |
| Cancer Basemap | Population cancer data by place and time | [cancer-on-ice](https://github.com/seandavi/cancer-on-ice) |
| HTAN | Human Tumor Atlas Network metadata | [HTAN](https://github.com/seandavi/HTAN) |
| CDA | NCI Cancer Data Aggregator metadata (unofficial copy) | [CancerDataAggregator](https://github.com/seandavi/CancerDataAggregator) |

## Where an issue goes

If closing it takes changes in two or more products, open it here. Otherwise open it in
the product's own repository. The private lake and the shared publishing package live in
[cdsci-lake](https://github.com/seandavi/cdsci-lake).
