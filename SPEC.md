Yes. I think this is the right scope, and I would frame it carefully: **biocOnIce is not an "Iceberg replacement for every biological file format."** It is a **Bioconductor-native data catalog and access layer**, where Iceberg is used for relational/tabular scientific data and metadata, while large scientific objects remain in their native formats (FASTA, FASTQ, BAM/CRAM, Zarr, TileDB, BigWig, etc.).

The architectural boundary is:

```text
                         biocOnIce Catalog
                                |
              +-----------------+----------------+
              |                                  |
       Structured biological              Resource metadata
             tables                           catalog
              |                                  |
        Apache Iceberg                  Apache Iceberg
              |                                  |
     genes, taxa, ontology             FASTA, FASTQ, Zarr,
     transcripts, variants             TileDB, HDF5, etc.
                                             |
                                             |
                                      Object storage
                                     (R2/GCS/S3/etc.)
```

Below is a draft engineering specification.

---

# biocOnIce Specification

## Title

**biocOnIce: A Cloud-Native Biological Annotation and Data Resource Catalog for Bioconductor**

## Vision

biocOnIce provides a versioned, language-independent, cloud-native data layer for biological annotation and experimental resources.

It replaces package-bound distribution of annotation resources with:

* Apache Iceberg tables for structured biological knowledge
* object-store references for large scientific data objects
* provenance-aware resource metadata
* reproducible snapshots
* access from R, Python, SQL, and other Iceberg-compatible clients

---

# Design Goals

## Primary goals

1. Replace package-based annotation data distribution
2. Preserve Bioconductor user workflows
3. Enable access outside R
4. Provide reproducible versioning
5. Support cloud-native data access
6. Provide machine-readable provenance
7. Support AI/ML-ready biological knowledge access

---

## Non-goals

biocOnIce will not:

* replace FASTA/FASTQ formats
* replace BAM/CRAM
* replace Zarr/TileDB
* become a compute engine
* become a workflow orchestrator
* become a universal biological database

It is a **catalog and data access layer**.

---

# System Architecture

```text
                 Data Sources

 NCBI    Ensembl    UniProt    GEO    SRA
   |        |          |        |      |
   +--------+----------+--------+------+
                    |
              ingestion pipelines
                    |
                    v

              biocOnIce warehouse

          +-----------------------+
          | Iceberg tables        |
          |                       |
          | genes                 |
          | transcripts           |
          | taxa                  |
          | ontology              |
          | resources             |
          | provenance            |
          +-----------------------+

                    |
                    |
              IceGate REST Catalog

                    |
        +-----------+------------+
        |           |            |
       R         Python       DuckDB
```

---

# Catalog Organization

The initial public catalog:

```
biocOnIce
```

Namespaces:

```
reference
annotation
taxonomy
ontology
variant
experiment
resource
provenance
```

---

# Core Data Model

## 1. Taxonomy

Namespace:

```
taxonomy
```

Tables:

## taxon

Represents biological organisms.

```sql
taxon
-----
taxon_id
parent_taxon_id
scientific_name
common_name
rank
ncbi_taxonomy_id
```

Examples:

```
9606 Homo sapiens
10090 Mus musculus
```

---

## taxon_synonym

```sql
taxon_synonym
--------------
taxon_id
synonym
source
```

---

# 2. Genome Reference

Namespace:

```
reference
```

## genome

```sql
genome
------
genome_id
taxon_id
provider
assembly_name
assembly_accession
release
checksum
is_canonical   -- one true per (taxon_id, source)
```

A taxon id is not an assembly. Ensembl 116 lists 359 assemblies over 276 taxa:
13 under 10090 (GRCm39 and 12 mouse strains), 28 under 9823 (pig breeds), 12
under 9940 (sheep). `is_canonical` names the one that stands for the organism
when a query names none — for Ensembl, the species entry with the unsuffixed
name (`mus_musculus`, `canis_lupus_familiaris`, `bos_taurus`) where there is
one, else the first alphabetically, computed from Ensembl's own species list at
ingest. `genome_id` is the INSDC accession, or the assembly name for the 13 old
assemblies Ensembl publishes no accession for.

Examples:

```
GRCh38
GRCm39
```

---

## sequence

Metadata only.

The sequence itself remains external.

```sql
sequence
--------
sequence_id
genome_id
name
length
is_circular
md5
uri
format
```

`length` and `is_circular` are what a client needs to reconstruct `seqinfo()`
and to clamp `promoters()` at chromosome ends; without them, flanking queries
run off the end of a sequence silently.

Example:

```
chr1
248956422
md5
r2://genomes/hg38.fa
```

---

# 3. Gene Annotation

Namespace:

```
annotation
```

## gene

```sql
gene
----
gene_id        -- stable, unversioned: ENSG00000141510   [identifier]
taxon_id                                                 [identifier]
source         -- asserting provider: ENSEMBL              [identifier]
genome_id      -- reference.genome.genome_id               [identifier]
version        -- upstream record version, changes over releases
symbol
gene_type
valid_from     -- biocOnIce release
valid_to     -- biocOnIce release, NULL while current
```

Columns marked `[identifier]` form the Iceberg identifier fields — the merge
key. They are the *unversioned* stable id: an upstream version bump is an
update to an existing row, not a new one. `valid_from` / `valid_to` are
explained under [Versioning Model](#versioning-model).

This is the gene as **Ensembl** defines it, keyed by Ensembl stable id.

`genome_id` is in the key, and in the merge scope `(taxon_id, source,
genome_id)`, of `gene`, `transcript` and `exon` — every table that carries
coordinates — and in the replace scope of `raw.ensembl__gtf`. Each assembly of a
taxon has its own GTF with its own gene ids (`MGP_129S1SvImJ_G…` for a mouse
strain), so under a `(taxon_id, source)` scope loading one assembly retired the
previous one's rows (issue #94). A query that names only `taxon_id` returns
every loaded assembly; for the reference one, join `reference.genome` on
`(genome_id, taxon_id, source)` and filter `is_canonical`.

---

## ncbi_gene

The gene as **NCBI Gene** defines it, keyed by Entrez GeneID.

```sql
ncbi_gene
---------
gene_id        -- Entrez GeneID: 7157                     [identifier]
taxon_id                                                  [identifier]
symbol
description    -- 'tumor protein p53'; OrgDb's GENENAME
gene_type      -- NCBI's vocabulary: protein-coding, ncRNA
chromosome
map_location   -- cytogenetic band, 17p13.1; OrgDb's MAP
valid_from
valid_to
```

Descriptions, cytogenetic bands and NCBI gene types are **not** columns on
`gene`, and this is the one place two sources describing the same entity are
kept in separate tables rather than distinguished by a `source` column in one.
The reason is the key, not the provenance: `gene_info` is keyed by Entrez id,
and the Entrez↔Ensembl mapping is many-to-many in both directions — 261 of
human's 38,284 mapped Ensembl genes correspond to more than one Entrez gene.
Writing `description` onto an Ensembl-keyed row would therefore mean silently
choosing one of several NCBI records for those genes. Joining through
`identifier_mapping` keeps that fan-out visible to the client instead of
resolving it at write time.

"Gene" here is NCBI's sense of the word: most rows are `gene_type`
`biological-region` — regulatory features, 128,261 of human's 193,809 records
against 20,595 protein-coding. They are kept rather than filtered, because
`gene_type` distinguishes them and OrgDb's ENTREZID key space includes them.

---

## transcript

```sql
transcript
-----------
transcript_id  -- stable, unversioned                      [identifier]
taxon_id                                                   [identifier]
source                                                     [identifier]
genome_id                                                  [identifier]
gene_id
version
biotype
canonical
valid_from
valid_to
```

---

## exon

```sql
exon
----
exon_id        -- stable, unversioned                      [identifier]
transcript_id  -- an exon is shared across transcripts     [identifier]
taxon_id                                                   [identifier]
source                                                     [identifier]
genome_id                                                  [identifier]
sequence_name
start
end
strand
rank           -- ordinal within the transcript, 5' to 3'
cds_start      -- NULL where this exon is not translated
cds_end
cds_phase      -- reading frame; not recoverable from coordinates
valid_from
valid_to
```

This one table stands in for three of TxDb's. TxDb separates `exon`, `cds` and
a `splicing` junction carrying `(tx_id, exon_rank, exon_id, cds_id,
cds_phase)`; because a row here is already keyed by exon *and* transcript, it
is that junction, and a coding segment always falls within an exon of the same
transcript, so the CDS bounds ride along.

`rank` is load-bearing, not a convenience: it is the only thing that orders a
transcript's exons biologically rather than by coordinate, which is the
difference between correct and reversed on the minus strand. Without it
`exonsBy(by="tx")`, `intronsByTranscript()`, `transcriptLengths()`,
`extractTranscriptSeqs()` and the whole `mapToTranscripts()` family cannot be
served. A GTF supplies it as `exon_number`, so omitting it is a modelling
error rather than a data limitation.

`cds_phase` is likewise unrecoverable downstream — coordinates do not imply
frame — and without it `proteinToGenome()` and any correct-frame translation
are impossible. UTRs are NOT stored: they are derived from CDS bounds, and a
transcript with no CDS correctly has no UTRs rather than empty ones.

---

## protein

```sql
protein
-------
protein_id
gene_id
transcript_id
uniprot_id
```

---

# 4. Identifier Mapping

This replaces much of OrgDb.

```sql
identifier_mapping
------------------
source_namespace
source_id

target_namespace
target_id

taxon_id
source
confidence
valid_from
valid_to
```

Here the whole tuple `(source_namespace, source_id, target_namespace,
target_id, taxon_id, source)` is the identifier — a mapping has no attributes
that can change, so it is only ever asserted or withdrawn, never updated.
`source` is part of it because writers assert independently: when NCBI and
HGNC both map the same pair, those are two assertions, and one writer
withdrawing its own must not retire the other's. That makes
`valid_to` the only signal that a cross-reference went away, and the reason
retirement has to be modelled rather than left implicit.

`identifier_mapping` carries no assembly. Ensembl's rows (`source = 'ENSEMBL'`)
are written for the taxon's canonical assembly only; an alternate assembly's
gene ids get no rows here, and their symbols are on `gene`.

RNAcentral's ENA cross-references (`database = 'ENA'`, composite
`accession:range:feature` ids) are excluded from `identifier_mapping` for every
taxon. They stay landed whole and published in `raw.rnacentral__id_mapping`,
with `urs` and `taxon_id`. For human and mouse, none of them exactly matches an
id another source puts in `identifier_mapping` (ADR-0015). The release SELECT
(#183) drops them; `rnacentral.py`'s retiring Iceberg lander still writes them.

`taxon_id` appears on `transcript`, `exon` and `identifier_mapping` beyond what
the entity itself strictly needs, because it is part of every merge key: it
keeps ingest scoped to one species without a scan of the whole table.

Examples:

```
ENSEMBL ENSG00000141510
ENTREZ 7157
SYMBOL TP53
```

---

# 5. Ontologies

Namespace:

```
ontology
```

## term

```sql
term
----
ontology
term_id
name
definition
namespace
synonyms
obsolete
replaced_by
```

Landed from each ontology's own OBO Graphs JSON release (issue #83): `namespace` is the
OBO namespace/aspect (GO's biological_process/molecular_function/cellular_component);
`synonyms` is every synonym '|'-joined into one string, regardless of scope
(exact/narrow/broad/related); `obsolete` terms are kept, never dropped, with `replaced_by`
carrying the successor's id where the ontology names exactly one.

---

## relationship

```sql
relationship
------------
ontology
subject_id
predicate
object_id
```

`subject`/`object` in the original design are `subject_id`/`object_id`: both are term ids,
and every other table in this catalog names an id column `<entity>_id` rather than bare
`<entity>`.

---

## annotation

```sql
annotation
----------
entity_id
term_id
evidence
source
```

Supports:

* GO
* HPO
* MONDO
* Cell Ontology
* Uberon

---

# Resource Metadata Layer

This is the key expansion beyond OrgDb/TxDb.

Namespace:

```
resource
```

## Per-source resource tables

There is no universal `resource` table (ADR-0017). Each catalog that references
objects lands its own tables, named `resource.<source>__<entity>`, keyed on the
upstream's own identifier and declared like every other table (ADR-0003):

```
resource.cellxgene__dataset       resource.eqtlcatalogue__dataset
resource.encode__experiment       resource.encode__file
resource.bedbase__bedfile         resource.bedbase__bedset
```

Each such table MUST:

* carry each referenced object as a typed URI column named for what it points
  at (`h5ad_uri`, `sumstats_uri`, `s3_uri`), never a generic `uri` qualified by
  a sibling `type` column, with size and checksum beside it where the upstream
  publishes them;
* reference the object and never land it;
* put every multi-valued field in `resource_relationship`, below;
* version its rows with the source's release, while the object it points at is
  immutable and identified by URI plus checksum.

A companion file at a fixed suffix (a `.tbi` beside a tabix file) is stated in
its URI column's doc; a companion with its own URI is its own column. Internal
structure (array axes), a companion-file child table, access shape
(range-readable or not) and a shared assembly key are deferred until a source
needs them (ADR-0017). A cross-source view, if one is wanted, is derived at
release time, not written.

---

## resource_relationship

Connects resources.

```sql
resource_relationship
---------------------
resource_id
relationship
target_id
source          [the writer; its merge scope]
```

The joinable form of every multi-valued field on a resource row: a
CELLxGENE dataset's tissues, cell types, diseases and assays are rows here
(`has_tissue`, `has_cell_type`, …) whose `target_id` joins `ontology.term`; a
resource row may additionally carry the same ids as a sorted list column for
`list_contains()` convenience, never as delimited text.

Examples:

```
FASTQ
 derived_from
 BioProject
```

---

# Experimental Metadata

Namespace:

```
experiment
```

## dataset

```sql
dataset
-------
dataset_id
title
description
organism
assay
publication
```

---

## sample

```sql
sample
------
sample_id
dataset_id
taxon_id
attributes
```

---

## assay

```sql
assay
-----
assay_id
technology
platform
```

---

# Large Data Integration

biocOnIce does not ingest FASTQ, BAM, H5AD, Zarr, TileDB or any other large
object. It records where the object is, in a typed column of the source's own
resource table:

```sql
resource.cellxgene__dataset.h5ad_uri         -- https://datasets.cellxgene.cziscience.com/<id>.h5ad
resource.encode__file.s3_uri                 -- s3://encode-public/<path>
resource.eqtlcatalogue__dataset.sumstats_uri -- ftp://ftp.ebi.ac.uk/<path>.all.tsv.gz (+ .tbi)
```

A source whose objects are Zarr or TileDB stores follows the same rule
(`resource.cellxgene__dataset.spatialdata_uri` is the OME-Zarr case).

---

# Variant Resources

Namespace:

```
variant
```

These are the part of the showcase that is **not** a replacement. They are
selected for being things a Bioconductor annotation package cannot carry, so
their presence argues for the architecture rather than merely matching it.

## Selection rule

A resource qualifies only if it is (a) redistributable by a third party, (b)
published as a complete dump per release, since retirement is computed by set
difference, and (c) not already served well by a maintained Bioconductor
package. Licence is a hard gate assessed **before** any ingest work.

## Selected for the first release

| Resource | Why | Licence |
| --- | --- | --- |
| **Open Targets Platform** | already native Parquet on EBI's FTP, complete versioned re-release per cycle, and it now absorbs Open Targets Genetics | CC0 1.0 |
| **ClinVar** | the canonical fast-moving resource — comprehensive TSV weekly, archived monthly — and Bioconductor ships none of it | NCBI open, attribution requested |
| **GWAS Catalog** | cheap flat TSV, complete per release, and joins to Open Targets on study accessions | EMBL-EBI terms |

**gnomAD gene constraint** (pLI, LOEUF, missense z; #48) is accepted as CC0
by the maintainer's decision on 2026-12-23. That decision rests on our reading
of the terms, and the gnomAD team has not confirmed it. The terms
(gnomad.broadinstitute.org/policies) dedicate "the primary data from the
gnomAD exomes and genomes" to CC0 and name only SpliceAI as restricted. The
constraint file is derived data that no term names, and it has no SpliceAI
column. Its `mis_pphen.*` columns count PolyPhen-2 "probably damaging"
missense variants; they are aggregate counts, not PolyPhen scores. No source
cites the ODbL reading that the closed #27 gave. Only the constraint file is
in scope; per-variant frequencies are not. It lands in cdsci-lake first
(ADR-0015, seandavi/cdsci-lake#189), and the release derives it from there.
If gnomAD says the dedication does not cover this file, the table comes out.

ClinVar MUST be ingested from the tab-delimited comprehensive release, not the
VCF, which NCBI marks partial. Reproducible pins use the archived monthly
release; the weekly serves currency.

## Ruled out, and why

Recording these so they are not revisited casually:

* **COSMIC** — downloads are registration-gated and the academic grant runs to
  the registered user, not to a republisher. Also blocks using Open Targets'
  Cancer Gene Census evidence as an indirect route.
* **DisGeNET** — non-commercial and share-alike; the NC term alone is
  disqualifying for a public catalog.
* **gnomAD per-variant frequencies** — out of scope for size, not licence:
  a separate and much larger decision than the gene constraint file below.
  The SpliceAI annotations bundled with the variant files are CC BY-NC 4.0
  (Illumina) and stay out either way.
* **dbSNP** — 28 GB of VCF for a resource that moves every year or two; the
  worst effort-to-value ratio on the list, notwithstanding that Bioconductor's
  SNPlocs packages are frozen at build 155.
* **HPO** — a custom licence requiring that the logical relationships not be
  altered, which normalising into `ontology.relationship` arguably does. Needs
  review before ingest.
* **KEGG** (the OrgDb `PATH` column) — redistribution is restricted, so this
  column is knowingly out of scope for OrgDb parity.

## Candidates for later releases

Verified as having **no** R or Bioconductor coverage of any kind — no package,
no CRAN client, no AnnotationHub or ExperimentHub record: **eQTL Catalogue**
(migrating to Parquet, which suits us), **NCBI ALFA**, **MaveDB**, and **NCBI
dbVar**. GTEx eQTL/sQTL is reachable only through a rate-limited CRAN REST
wrapper unsuited to bulk work, with nothing at all in AnnotationHub. PharmGKB
appears only as a pathway subset inside `graphite`.

These are recorded because the gap is the argument; none is in scope before
the delivery path and the parity layer exist.

The ontology packages tell the same story more sharply, and bear directly on
the `ontology` namespace: `DO.db` still ships a 2015 snapshot, `HPO.db` a 2023
one while two newer snapshots sit unused in AnnotationHub, and `ontoProc`'s
whole ontology set froze in April 2023 — including MONDO at the 2022-12-01
release, against a monthly upstream cadence. Meanwhile `DOSE` solved its own
currency problem by dropping those packages and downloading current data from a
personal GitHub Pages branch, with no Bioconductor versioning, no
AnnotationHub record, and no provenance trail at all. That is precisely the
failure mode biocOnIce exists to remove: the choice should not be between
stale-but-tracked and current-but-untraceable.

---

# Provenance Model

Namespace:

```
provenance
```

## release

One table, `provenance.release` ([ADR-0007](docs/adr/0007-release-manifest.md)),
one row per (release, source, artifact) — what each biocOnIce release was built
from, file by file. It replaced the `provenance.source` and
`provenance.transformation` tables first sketched here.

```sql
release
-------
release          -- biocOnIce release, 2026.10
source           -- the provider: ensembl, ncbi_gene, obo
artifact         -- what of it was read: homo_sapiens, gene_info, cl
source_version   -- in the source's own vocabulary
version_method   -- how that version was learned
retrieved_at
url
checksum         -- sha256 of the retrieved file, or the one the source publishes
etag             -- HTTP validators, where the URL was read without a local copy
last_modified
row_count
```

## What a write was built from

What `transformation` was for — which input produced which output — rides on
each Iceberg snapshot's summary instead, set once in the shared write path: a
raw table's snapshot carries `bioc.release`, `bioc.source`, `bioc.artifact` and
`bioc.url`; a derived table's carries `bioc.release`, `bioc.source` and
`bioc.input.<raw table>`, the raw snapshot it was derived from. Snapshots
expire and the manifest does not, which is why the manifest is the record and
these are the detail.

---

# Versioning Model

Three things are versioned, and conflating any two of them causes trouble:

| Concept | Created by | Scope | Identified as |
| --- | --- | --- | --- |
| **biocOnIce release** | us, editorially | the whole catalog | `2026.10` |
| **Iceberg snapshot** | every write, automatically | one table | opaque int64 |
| **upstream version** | the data provider | one source | Ensembl 116, GO 2026-06-26 |

A **release** is a curatorial claim: one coherent state across every table and
every source, of the kind a methods section cites.

```
biocOnIce 2026.10
  |
  +-- Ensembl 116
  +-- NCBI taxonomy retrieved 2026-08-06
  +-- GO 2026-06-26
```

Releases are `YYYY.MM`, ordered lexicographically, with **zero-padded**
`YYYY.MM.NN` for corrections — unpadded, `'2026.10.10'` sorts before
`'2026.10.2'` and every `valid_to > R` comparison inverts at the tenth
correction. A published release MUST NOT be redefined; a mistake is corrected
by publishing a successor.

A **snapshot** is a mechanical record of a single write to a single table. It
is per-table, so no snapshot describes the catalog; it is per-write, so several
compose one release and some correspond to nothing meaningful (a re-run after a
bug fix). Snapshot ids are opaque and unordered across tables.

## Dataset releases

A source that has moved to dataset releases (ADR-0013) is published as
immutable **full-snapshot releases**, not as row history. The release is the
whole-product bundle (ADR-0014), built, gated, uploaded and archived by the
shared `cdsci.publish` package (cdsci-lake ADR-0027); the per-dataset
`cdsci.lake.publish` releases that ADR-0013 first used (`bioconice-bugsigdb`)
are retired. A release id is the UTC build date, `YYYY-MM-DD`; a completed
dated release is never overwritten, so a second build on the same day waits
for the next date. Upstream versions are recorded in provenance, never in the
id. Each release carries every current row of its tables; there are no
`valid_from` / `valid_to` columns: `valid_from`, `valid_to` and `landed_in`
are dropped from every table, including those still read from Iceberg, which
are filtered to `valid_to IS NULL` first (#222).

**Cadence and retention** (ADR-0016). The public whole-product release
(ADR-0014) is published weekly, Sundays 00:00 UTC, and only after it passes the
publish gate. R2 keeps the 4 newest `v{YYYY-MM-DD}/` folders, counted, not
aged; one-off releases count toward the 4, `latest/` does not. R2 is for
querying in place. Each month the first weekly release that passed the gate is
copied to the Hugging Face dataset repo `seandavis/bioconice` as one commit
tagged `YYYY-MM`. Tags are
never deleted, and they replace pinned releases: nothing on R2 is pinned. A
Bioconductor release cites the nearest `YYYY-MM` tag. Monthly releases are
downloaded and queried locally, never queried in place through `hf://`,
because anonymous Hugging Face reads are rate-limited (HTTP 429).

**Publish gate.** The public release bundle (ADR-0014) MUST pass `bioconice gate`
before it is uploaded. The gate compares the bundle with the previous published
release: every table's columns and types must be unchanged, and its row count
must stay within its contract's bounds of the previous count. A table with a
`TableContract` must also have a non-null, unique key and full coverage of the
columns it declares as joins. A table without a contract fails the gate unless
it is in the previous release and listed as exempt (#208). The reference MUST be
an older release than the bundle, and the bundle's `manifest.json` MUST match its
Parquet (row counts, columns, types). The order is publish, gate, dry-run upload,
upload `--apply`. A deliberate schema change needs the owner's approval:
`bioconice gate --allow-schema-change TABLE…` lets the named tables differ from
the previous release only by dropping `valid_from`, `valid_to` or `landed_in`,
and records the tables and dropped columns in the report and in `gate.json`
(`schema_changes`). During the lake migration (#183) a release schema may follow
the lake's types: `bioconice gate --allow-column-change TABLE…` lets the named
tables add, remove, rename, retype or reorder columns, and records the exact
change (added and removed columns with their types, retyped ones old → new type,
whether the order changed) in the report and in `gate.json` (`column_changes`).
The weekly release passes neither flag. When a source legitimately grows past the
bounds, `bioconice gate --allow-row-growth TABLE=FROM:TO` (#274) lets one table
grow from exactly FROM rows in the reference to exactly TO in the bundle, and
records it in `gate.json` (`row_count_changes`). The weekly release may pass this
one: the approval no longer matches once the new count is published. Every other
check still runs on the tables a flag names. A pass leaves `gate.json` in the
bundle, bound to its `manifest.json` by sha256; only a bundle with a matching one
is copied to Hugging Face.

**Archive rule.** The Iceberg tables of a source keep their `valid_from` /
`valid_to` rows only until the source moves to dataset releases, then receive
no further writes and remain as a read-only archive.

## History lives in the rows, not in the files

This section governs the Iceberg tables of sources not yet moved to dataset releases.

Point-in-time access MUST be served by the `valid_from` / `valid_to` columns
on every row-bearing table, not by Iceberg time travel:

```sql
-- the catalog as it stood at release 2026.10
WHERE valid_from <= '2026.10'
  AND (valid_to IS NULL OR valid_to > '2026.10')

-- current state
WHERE valid_to IS NULL
```

This follows from what the two mechanisms can express. A release spans tables
and snapshots do not, so a snapshot-per-release scheme is only as coherent as
our discipline in tagging every table alike, with nothing enforcing it. It also
pins a complete generation of every table's files for as long as the release is
published, where validity columns store an unchanged row once no matter how
many releases it survives — for exons, which barely change between Ensembl
releases, that is the difference between linear growth and near-flat growth.
And a predicate is something an R, Python or SQL client can write, where
resolving a release to a per-table snapshot id is not.

The corollary is that snapshot expiry becomes a pure storage optimization
rather than a destructive act, since no published release depends on snapshot
retention. Cutting a release SHOULD still tag the resulting snapshot with the
release name as a rollback anchor, but nothing about serving that release may
depend on the tag surviving.

The cost of this choice is that "current" is a filter, and a client that omits
it silently sees retired records. Clients MUST therefore default to
`valid_to IS NULL` and require an explicit opt-in to see history.

## Raw and derived are separate layers

Ingest is ELT, in two phases with different semantics.

**Land**: the source file is written verbatim into the `raw` namespace, before
interpretation — for a GTF, all nine columns including the unparsed attribute
blob. **Transform**: derived tables are computed by reading `raw` back out.

The split buys two things. Changing how a source is *interpreted* becomes a
re-run of transform rather than a re-download, so a parsing fix or a
newly-needed attribute costs nothing upstream. And the raw layer is the audit
trail: what we were given, as we were given it, separable from what we made of
it.

The two layers MUST NOT share write semantics:

| | `raw` | derived |
| --- | --- | --- |
| identity | none — a source line has no natural key | declared identifier fields |
| write | replace wholesale per source version | merge |
| history | accumulated source versions | `valid_from` / `valid_to` |

A source file is landed **whole**. It MUST NOT be filtered down to the subset
the derived tables currently need — not to the species we happen to annotate,
not to the record types we happen to read. A filter at land time makes `raw` a
function of what we derive, so adding a species or a column later costs a
re-fetch, and it quietly breaks the layer's other purpose: raw is a resource in
its own right, useful to somebody whose question is not ours. Scoping belongs in
transform, which is scoped by design: to one species, or to every species the
source carries.

A source release that is immutable — an Ensembl release, an archived ClinVar
month — makes raw idempotent under re-ingest without any merge machinery:
replacing everything for that version is both correct and cheap. Validity
intervals belong on the derived tables, which are the ones with keys and a
maintained current state.

Raw therefore grows with the number of source versions retained, which is the
price of being able to re-derive without re-fetching. How many are kept is a
retention policy, not a correctness question.

## Columns exist when something fills them

A column is added when a source populates it, by schema evolution, rather than
shipped early as a permanent NULL. A column that is always NULL advertises a
capability the catalog does not have, and is worse than its absence — a client
cannot distinguish "not loaded yet" from "not applicable". Assembly checksums
are absent for this reason until a source fills them. Gene descriptions were
too, until NCBI Gene landed — and they arrived in `annotation.ncbi_gene` rather
than as a column on `annotation.gene`, because the source that fills them is
keyed by Entrez id rather than by Ensembl id.

## Ingest is release-scoped

A release is cut by running every source against it, so ingest takes the
biocOnIce release as an argument and the upstream version as a source-specific
one. Each source's records are merged on the identifier fields:

- **not matched** — insert a version starting at this release
- **matched, and some attribute differs** — close the current version at this
  release and insert a new one. A row is a *version*, and nothing is ever
  updated in place: overwriting a changed attribute destroys history, and did
  (see [ADR-0006](docs/adr/0006-full-type-2-history.md))
- **present with `valid_to IS NULL` but absent upstream** — close the current
  version at this release
- **matched and identical** — untouched

These are row-level semantics, not a claim about write volume: a record that
survives a release unchanged keeps its `valid_from` and is not logically
touched, but an implementation MAY rewrite it physically. Storage is bounded by
snapshot expiry rather than by write granularity, since history lives in the
rows — see [ADR-0004](docs/adr/0004-merge-recomputes-scope.md).

A record that is retired and later reappears upstream is a **new record**, not
a revival of the old one. It is inserted with `valid_from` set to the release
it reappeared in, and the retired row is left untouched. The two rows carry
disjoint validity intervals, so the point-in-time predicate still resolves to
exactly one row for any release, and `valid_to IS NULL` still yields exactly
one current row.

This makes the business key and the row key distinct, and both MUST be
declared as such:

* the **business key** — `(gene_id, taxon_id)` and its equivalents — is what a
  merge joins on to classify a record as new, changed or retired.
* the **row key** is the business key plus `valid_from`, and is what the
  Iceberg identifier fields declare. Declaring only the business key asserts a
  uniqueness that this model does not have.

The invariant an implementation MUST enforce is therefore narrower than
uniqueness: **at most one row per business key may have `valid_to IS NULL`.**
Iceberg enforces neither, so it is the implementation's obligation.

The consequence for clients is the one already stated: a query that filters
neither to current nor to a release will see every historical row, and a join
on a business key alone will fan out.

Retirement is computed by set difference against the previous state, which
requires each source to publish a **complete** dump per release. Sources that
publish deltas are out of scope for this model.

Retirement is scoped: a merge is responsible only for the records it claims,
and MUST NOT retire records written by a different source into the same table.
Tables written by more than one source therefore carry the source in their
identifier fields, and each writer's scope names it.

If releases are ingested out of order or one is skipped, a record retired
upstream during the gap is attributed to the release that noticed it. That is
accepted, and MUST be documented rather than papered over.

## Retirement is not the same as merging

Set difference cannot tell a record that *disappeared* from one that was
**merged into another identifier**. dbSNP is the canonical case: rsIDs are
routinely merged between builds, so a naive diff reports the absorbed id as
retired when it in fact still resolves, and a client following the old id gets
a false negative rather than a redirect.

A source with merge semantics MUST therefore supply its merge history, which
is ingested alongside the data so that a superseded identifier records what
replaced it. A source that merges identifiers and publishes no merge table
cannot be retired correctly and MUST NOT be ingested under this model.

## Every release records what it was built from

Each ingest writes a `provenance.release` row per artifact it reads — a file,
a species, an ontology: the biocOnIce release, the source and artifact, the
upstream version **in the source's own vocabulary**,
and `version_method` — how that version was determined. `unavailable` is a
legitimate value; a source that publishes no version MUST be recorded as such
rather than given a fabricated one. This is what makes a release reproducible:
resolve it here to each source's own version, then query each table at that
release. Unlike Iceberg snapshot summaries, it does not expire.

## Deciding whether a source changed

For unversioned sources, no HTTP-layer signal answers this. NCBI serves no
`ETag` and regenerates its dumps nightly, so `Last-Modified` and any published
checksum both change daily on identical content; Ensembl serves a size-and-
mtime `ETag`, but its release number already answers the question. The merge
diff is therefore the authority on whether anything changed: if nothing did,
it writes nothing.

Conditional requests are a bandwidth optimization, not a correctness
mechanism. `ETag`, `Last-Modified` and retrieval time MUST be recorded as
provenance regardless of whether they were used to skip a fetch.

---

# Semantic Layer

The catalog MUST be self-describing. An agent — or a person — that can reach
the catalog and nothing else must be able to determine what a table holds, what
each column means, and how to join it to another table, without access to this
document or to any biocOnIce client library.

This is a requirement on every table from the first release, not a later
enrichment. Documentation that ships separately from the data drifts from it;
documentation carried *by* the table cannot.

## Where the descriptions live

Iceberg carries this natively, so biocOnIce MUST NOT introduce a sidecar
metadata store:

* **Column descriptions** use the Iceberg schema's per-field `doc`. These
  survive conversion to Arrow as field metadata, so they reach R, Python and
  DuckDB clients without biocOnIce being involved, and `update_column` can
  revise them without rewriting data.
* **Table descriptions** use the table property `comment`.
* **Namespace descriptions** use namespace properties.

Because `doc` and identifier fields both require a declared Iceberg schema,
tables MUST NOT be created from an inferred Arrow schema.

## What a description must say

A column's `doc` states what the value *is*, not what it is called. It MUST
resolve the things a reader cannot infer from the name and type:

* the authority a value belongs to — `gene_id` holds Ensembl stable ids, not
  arbitrary strings
* cardinality, where a join would otherwise be assumed unique — an Ensembl
  exon id recurs across every transcript containing it
* the convention behind a number — coordinates are 1-based and
  end-inclusive, following Ensembl and GTF, and NOT the 0-based half-open
  convention of BED and UCSC
* what a null means, where null is meaningful — `valid_to IS NULL` means
  current, not unknown

## Machine-actionable properties

Prose serves agents well and programs badly, so two facts that software must
act on are ALSO carried as structured table properties, keyed by column:

* `bioc.column.<name>.prefix` — the [Bioregistry](https://bioregistry.io)
  prefix for an identifier column (`ensembl`, `ncbigene`, `ncbitaxon`, `hgnc`,
  `go`), which is what lets a client resolve a bare id to a URI without
  hard-coding a mapping per column.
* `bioc.column.<name>.coordinate_system` — `1-based-inclusive` on any
  coordinate column.

These two are structured because getting them wrong is silent: an off-by-one
from a coordinate convention and a mis-resolved identifier both produce
plausible, wrong answers rather than errors. Everything else stays prose. This
is deliberately not an ontology, and MUST NOT grow into one without a decision
recorded against this spec.

## One declarative source

Descriptions and semantic properties MUST be declared in a single file in the
repository and applied at table creation and on schema evolution — never
written inline at the call site that happens to create a table, which is how
they rot. A table whose columns lack `doc` is incomplete, and the acceptance
suite checks this.

---

# API Expectations

## R

Future:

```r
library(biocOnIce)

gene <- bioc_table(
    "annotation.gene"
)

gene |>
    filter(symbol=="TP53") |>
    collect()
```

---

## Python

```python
catalog.load_table(
    "annotation.gene"
)
```

---

## SQL

```sql
SELECT *
FROM annotation.gene
WHERE symbol='TP53'
```

---

# Acceptance Criteria

What "it works" means. Each criterion is stated so that it can fail: a claim
that cannot be checked against a live catalog is not a criterion.

Criteria are verified by an acceptance suite run against a real deployment
with real clients, following icegate's convention — not by unit tests with
mocks.

## A. Versioning and point-in-time

1. Two releases are cut from two different Ensembl releases. A point-in-time
   query at the earlier release returns exactly the row set that release
   returned when it was current.
2. A gene retired upstream between those releases is absent from the current
   view, carries `valid_to` equal to the later release, and is still present
   in the point-in-time view of the earlier one.
3. **All snapshots except the current one are expired, and both point-in-time
   queries still return identical results.** This is the criterion that proves
   history lives in the rows; if it fails, the versioning model is wrong.
4. Re-ingesting a source whose content has not changed adds no data files and
   changes no row.
5. Warehouse size after N releases grows with upstream churn, not with N times
   the size of the catalog.
6. Every ingest writes a `provenance.release` row per artifact carrying URL,
   retrieval timestamp, upstream version where one exists, a checksum where
   the file was retrieved to disk or the source publishes one, and `ETag` /
   `Last-Modified` where the server supplies them and the URL was read directly.

## B. Self-description

1. Every column of every published table has a non-empty `doc`; every table has
   a `comment`; every namespace has a description. A table failing this does
   not ship.
2. Those descriptions are visible to a client that has only the catalog
   endpoint — verified in both R and Python, through the Arrow field metadata,
   with no biocOnIce library installed.
3. Every identifier column declares a Bioregistry prefix that resolves, and
   every coordinate column declares `1-based-inclusive`.
4. An LLM agent given catalog access, a fixed set of biological questions, and
   **no access to this spec or to biocOnIce documentation** writes SQL that
   returns the correct answers. This is the operational definition of
   agent-aware, and the question set is version-controlled alongside the suite.

## C. Access through icegate

1. The catalog is served through icegate and every criterion in this document
   is verified through that endpoint, not against the backend catalog directly.
2. PyIceberg, DuckDB, and R read the catalog using only stock Iceberg client
   configuration — an endpoint, a warehouse name, and a token. No
   biocOnIce-specific client code is required to read any table.
3. Browser-based DuckDB-WASM reads the catalog, exercising icegate's CORS
   handling.
4. Anonymous read access works for the public namespaces, and the public
   catalog cannot be written through, whatever key is presented.
5. Table data is read directly from object storage via vended credentials;
   only metadata traffic crosses the gateway.

## D. OrgDb parity

`org.Hs.eg.db` exposes 26 columns off a central ENTREZID key, and `select()`
is explicitly many-to-many.

1. These columns are served: ENTREZID, ENSEMBL, ENSEMBLTRANS, ENSEMBLPROT,
   SYMBOL, ALIAS, GENENAME, GENETYPE, REFSEQ, UNIPROT, ACCNUM, UCSCKG, MAP,
   OMIM, PMID, GO, GOALL, ONTOLOGY, ONTOLOGYALL, EVIDENCE, EVIDENCEALL.
2. Knowingly **not** served, and documented as such: PATH (KEGG, redistribution
   restricted) and the legacy protein-domain columns PFAM, PROSITE, IPI,
   ENZYME. A criterion that is out of scope must be stated, not silently
   dropped.
3. A key with several matches returns **every** match — the full multiset, one
   row per match, matching `select()`'s row-multiplication rule. Returning a
   deduplicated or first-match-only result is a failure, since `mapIds()`'s
   `multiVals` behaviour is a client-side collapse of exactly this.
4. `GOALL` / `ONTOLOGYALL` / `EVIDENCEALL` include ancestor terms. This is a
   transitive closure over the GO graph, not a join, and is the form GO
   enrichment consumes.
5. For a fixed gene set, results are compared against a real `org.Hs.eg.db`
   and every difference is attributable to a stated source-release difference.

## E. TxDb parity

Compared against a TxDb built by `txdbmaker` **from the same Ensembl GTF**, so
that any difference is ours rather than the source's.

1. `exonsBy(by="tx")` returns each transcript's exons ordered by rank, verified
   on minus-strand transcripts where rank and coordinate order disagree.
2. `intronsByTranscript()`, `fiveUTRsByTranscript()` and
   `threeUTRsByTranscript()` reproduce. A transcript with no CDS yields no
   UTRs rather than empty ones.
3. `cds()` and `cdsBy(by="tx")` reproduce, including `cds_phase`.
4. `transcriptLengths(with.cds_len=TRUE, with.utr5_len=TRUE,
   with.utr3_len=TRUE)` reproduces.
5. `seqinfo()` carries sequence lengths and circularity, so `promoters()`
   clamps correctly at chromosome ends.
6. A range-overlap query returns the same features as the equivalent
   `subsetByOverlaps` against the TxDb.

## F. AnnotationHub parity

1. An AnnotationHub record is representable with all of its metadata fields —
   title, dataprovider, species, taxonomyid, genome, description,
   coordinate_1_based, maintainer, rdatadateadded, preparerclass, tags,
   rdatapath, sourceurl, sourcetype, rdataclass — plus its accession.
2. Free-text search across that metadata returns the records `query()` would.
3. A record resolves to a fetchable URI for the underlying object, which is
   referenced and not ingested.
4. Coverage is reported honestly as a fraction of the **117,671** records the
   hub actually holds, with the unrepresented classes named.

The hub publishes its entire catalog as a SQLite database at
`https://annotationhub.bioconductor.org/metadata/annotationhub.sqlite3`
(~131 MB), with ExperimentHub alongside it. Ingest reads that file directly —
there is no scraping and no API pagination. Note that the record count printed
in the AnnotationHub vignette is stale; the database is authoritative.

## G. Variant resources

1. Open Targets Platform, ClinVar and GWAS Catalog are queryable through the
   same catalog, each carrying its licence and required attribution in table
   metadata.
2. A cross-resource join is demonstrated that no combination of current
   Bioconductor packages can perform — for example ClinVar clinical
   significance joined to GWAS Catalog associations and Open Targets evidence
   for one gene, in a single query.
3. Currency is demonstrated against the packaged alternatives, which are
   frozen at dbSNP 155 (2021) for SNPlocs, dbSNP 137 for SIFT and dbSNP 131
   for PolyPhen, with no ClinVar package at all and `ensemblVEP` removed after
   Bioconductor 3.20.
4. Every ingested resource's redistribution terms are recorded, and a resource
   whose licence has not been positively established is not ingested.

---

# Milestones

## Milestone 1 — Live catalog, DuckDB surface

Goal:

> A real catalog, on real infrastructure, that a stranger can query.

The riskiest part of biocOnIce is not the ETL — that is incremental — it is
the path from object storage to a client's query. Warehouse on Cloudflare R2,
icegate in front of it, DuckDB as the query surface. Everything else waits
until that path is proven end to end.

### Acceptance

Sections A, B and C of [Acceptance Criteria](#acceptance-criteria): point-in-
time and retirement, self-describing tables, and access through icegate
including vended credentials, anonymous read, and browser DuckDB-WASM.

---

## Milestone 2 — The parity layer

An R package whose objects answer to the real Bioconductor generics, backed by
the catalog, so existing scripts run unchanged:

1. **OrgDb** — `select()`, `mapIds()`, `keys()` over identifier space,
   replacing `org.Hs.eg.db` and `org.Mm.eg.db`
2. **TxDb** — `genes()`, `exonsBy()`, `cdsBy()`, the UTR pair,
   `intronsByTranscript()`, `transcriptLengths()`, replacing
   `TxDb.Hsapiens.*` and `TxDb.Mmusculus.*`
3. **AnnotationHub** — the resource catalog, read from the hub's published
   SQLite database, with external objects referenced rather than ingested

Scoped to the accessors named in acceptance sections D, E and F — not the whole
of GenomicFeatures.

This is deliberately **after** Milestone 1. Parity is the loudest claim
biocOnIce makes, and making it before the delivery path works would be
building the argument before the thing it argues about.

---

## Milestone 3 — ExperimentHub integration

Add:

* GEO metadata
* SRA metadata
* BioProject/BioSample
* processed matrices

---

## Milestone 4 — AI-ready biological knowledge layer

Add:

* embeddings
* entity resolution
* knowledge graph exports
* semantic search

---

## Why this scope is powerful

The first milestone is deceptively small. If you successfully replace:

* `org.Hs.eg.db`
* `TxDb.Hsapiens`
* `AnnotationHub` metadata

you have already proven the architecture.

Everything else becomes incremental ETL.

And this aligns almost perfectly with IceGate: biocOnIce becomes the first flagship public catalog behind IceGate, with the same principles you have been developing for OmicIDX:

* immutable snapshots
* open formats
* provenance
* language neutrality
* cloud-native access
* reproducibility

I would actually make Milestone 1 the formal "proof of concept": **"Bioconductor annotation packages without packages."** That is a very crisp story.

