# 0017 — Resources live in per-source tables, not one universal catalog

**Status**: Accepted (issue #30)

## Context

SPEC.md's Resource Metadata Layer was drafted as AnnotationHub's shape: one
universal `resource` table (`resource_id`, `title`, `type`, `format`, `uri`,
`size`, `checksum`, ...) identical for every object whatever its kind. Issue #30
asked whether a flat table is enough for objects biocOnIce references but does
not ingest, and named four things it cannot hold: structure inside the object
(Zarr arrays, TileDB dimensions, a BAM header), companion files (`.bai`, `.tbi`,
`.zmetadata`), access shape (range-readable or download-whole), and genomic
framing (assembly, `chr17` versus `17`). It also said the first ingester should
not settle the question alone.

The first ingesters settled it in practice anyway. By 2026-09 every source that
references objects had landed its own table, none of them the universal one:

| table | keyed on | referenced objects |
| --- | --- | --- |
| `resource.cellxgene__dataset` | `dataset_version_id` | `h5ad_uri`, `spatialdata_uri` |
| `resource.eqtlcatalogue__dataset` | `dataset_id` | `sumstats_uri` (+ `.tbi`), `credible_sets_uri`, `lbf_uri` |
| `resource.encode__experiment` | `resource_id` (`encode:ENCSR…`) | through `encode__file` |
| `resource.encode__file` | `resource_id` (`encode:ENCFF…`) | `https_uri`, `cloud_uri`, `s3_uri`, with `size`, `md5sum` |
| `resource.bedbase__bedfile` | `resource_id` | none yet: per-file URIs wait on #115 |
| `resource.bedbase__bedset` | `resource_id` | none: a bedset is a grouping |

plus `resource.resource_relationship` for every multi-valued field, scoped by
the writer's `source` (ADR-0004). This ADR ratifies that pattern so that the
AnnotationHub / ExperimentHub import (#24) follows it rather than reopening it.

## Decision

1. **One table per source entity, `resource.<source>__<entity>`.** Each has its
   own declared schema (ADR-0003), keyed on the upstream's own identifier, with
   the columns that source actually fills. There is no universal `resource`
   table. A cross-source "find me a resource" view, if one is wanted, is derived
   from these tables at release time (ADR-0002, ADR-0015), never written to.
2. **Referenced objects are typed URI columns**, named for what they point at
   (`h5ad_uri`, `sumstats_uri`, `s3_uri`), never a generic `uri` whose meaning
   depends on a sibling `type` column. Size and checksum sit beside the URI
   where upstream publishes them. The object itself is never landed.
3. **Multi-valued facts are rows in `resource.resource_relationship`**
   (`resource_id`, `relationship`, `target_id`, `source`): tissues, cell types,
   membership, derivation. A source table may also carry the same ids as a
   sorted list column for `list_contains()`; never as delimited text.
4. **Two lifetimes stay separate.** A row's metadata is versioned with its
   source's release (ADR-0013); the object it points at is immutable and
   identified by URI plus checksum. A changed object is a new upstream id or a
   new checksum, never an edit of a referenced file.

## Deferred, not rejected

Issue #30's four gaps are real; none of them is filled by a shipped source, and
building for them now would ship columns that are always NULL. Each is added
when a source needs it, against that source's real data:

- **Internal structure** (`resource_axis`: name, length, dtype). Only array-like
  objects need it, and no landed source publishes array shapes in its catalog.
- **Companion files** (`resource_file`). Today a companion at a fixed suffix is
  stated in its URI column's doc (`sumstats_uri` + `.tbi`), and a companion with
  its own URI is its own column. A child table is the answer once a source has a
  variable number of files per resource.
- **Access shape** (range-readable versus download-whole). Stated in column docs
  where it matters; not a column until a client acts on it.
- **Genomic framing.** Assembly is carried as the source states it
  (`bedbase__bedfile.genome_digest`, `encode__file.assembly` as a label);
  a shared assembly key is #94's question, not this one's.

Two things were **not checked** when this was decided (2026-12):

- how many AnnotationHub records need more than one file (AnnotationHub's
  `rdatapaths` is a child table of `resources`, so a BAM plus its index is
  representable there); the hub database was not queried;
- whether any user needs to search inside objects (array dimensions, chromosome
  lists) before downloading.

#24 answers the first against `annotationhub.sqlite3` when it lands. If records
with several files are common, that source gets a child table
(`resource.annotationhub__rdatapath`, say) under this ADR; it does not need a
new one. Evidence that users search inside objects would reopen the
`resource_axis` deferral.

## Why not one flat table (AnnotationHub's shape)

The sources disagree on the things a shared table needs them to agree on. Their
keys come from different namespaces (`dataset_version_id`, `QTD…`, `encode:ENCFF…`);
their objects differ in number and kind (one H5AD; three FTP files and an
index; a file in three URI forms); their descriptive fields barely overlap. A
universal table forces either the lowest common denominator, losing what each
source says, or a wide table of columns NULL for most rows, which SPEC.md
already forbids ("A column that is always NULL advertises a capability the
catalog does not have"). AnnotationHub can be flat because its only question is
"find a record and hand me the file"; ours include "which datasets have cell type
X in tissue Y", answered by joins the source tables keep typed.

## Why not a flat core plus `map<string,string>`

Cheapest, and it puts every format-specific attribute in an untyped bag: no
declared type (ADR-0003), no column doc for the gate to check (SPEC.md B1), and
key spelling drift across writers. Per-source tables give each attribute a real
column at the same cost of one schema per source, which every source already
pays.

## Why not a table per format family

Alignment, track, array, sequence tables are the most faithful to the objects
and the wrong axis for the catalogs. A catalog spans formats
(`encode__file` holds BAM, bigWig, BED and FASTQ), so one upstream record would
be split across tables by a column its own source treats as an attribute, and
every new format becomes a migration. biocOnIce ingests catalogs, so the table
boundary follows the catalog.

## Consequences

- Each new resource source adds its own `resource.<source>__<entity>` tables and,
  where it has multi-valued fields, a `source` slice of
  `resource.resource_relationship`. `tests/test_schemas.py` holds the naming.
- A client searching across sources unions tables, or reads a derived view;
  there is no single table to `SELECT * FROM resource`.
- The same concept is spelled per source (`license` versus `license_id`,
  `provider` present or not). That is the cost; a derived view is where it would
  be reconciled, if a client needs it.
