# iceberg-registry

A public registry of anonymous-read Apache Iceberg lakes: discovery, measured
conformance, and query construction. The federated query engine is your own
client — the registry tells it where to point and what the data means.

[SPEC.md](SPEC.md) is the source of truth. Registry entries live in
`registry/`, one YAML per lake; listing yourself is a pull request, and the
admission bar is deliberately small and mechanical (§3). Everything else about
a lake is measured by a deterministic crawler and published — quality is
visible, never gatekept.

First member: [bioc-on-ice](https://github.com/seandavi/bioc-on-ice).
