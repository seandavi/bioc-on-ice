# biocOnIce

**Bioconductor annotation without the packages.** Biological annotation and
pointers to public data resources, published as dated releases of Parquet
plus a DuckDB database that R, Python, DuckDB, a browser or an AI assistant can
query directly. No package to install, no account, no token.

## Why

Annotation is data, but Bioconductor distributes it as software: one versioned
R package per organism per release, and hubs whose records are serialized R
objects. That ties the data to one language, freezes it at each six-monthly
release, and leaves no easy way to recover the annotation a past analysis used.

biocOnIce publishes the same knowledge as open tables on object storage:

- **Any language.** One artifact serves R, Python, SQL and the browser through
  plain Parquet and DuckDB. Nothing here is R-specific.
- **Every release stays queryable.** History lives in the rows, so the catalog
  as it stood at release `2026.08` is a `WHERE` clause, not an archived package.
- **Every species at once.** NCBI Gene covers 51,796 taxa and Ensembl 276 in
  the same tables, not one package each.
- **Sources coexist.** Each row names the provider that asserts it, so Ensembl
  and NCBI sit side by side instead of being reconciled into one view.
- **Self-describing.** Every column carries its documentation to the client,
  which is what lets an assistant write correct SQL against it
  ([Ask an assistant](#ask-an-assistant)).
- **Joins across resources.** A gene's papers and everyone who cites them, or
  single-cell datasets by cell-type lineage, in one query.
- **Cheap to keep alive.** No server and no query engine: about 63 GB on object
  storage and a small gateway for metadata. A copy of the bucket is the whole
  resource.

[SPEC.md](SPEC.md) is the design source of truth, and
[the wayfinder map](https://github.com/seandavi/bioc-on-ice/issues/1) tracks the
work. The public releases are listed at
https://bioconice.cancerdatasci.org/releases
([ADR-0014](docs/adr/0014-public-releases-are-parquet-plus-duckdb-views.md)).

## What it replaces

The data is live for each row below. The R layer that answers to the
Bioconductor generics (`select()`, `exonsBy()`, ...) so existing scripts run
unchanged is Milestone 2 and not built yet.

| Bioconductor | biocOnIce tables | Live today |
| --- | --- | --- |
| `org.*.eg.db` (OrgDb), one per organism | `annotation.ncbi__gene`, `annotation.identifier_mapping`, `annotation.ncbi__gene_go`, `annotation.ncbi__gene_pubmed` | 51,796 taxa: symbols, aliases, descriptions, cross-references between Entrez, Ensembl, RefSeq, HGNC and OMIM, GO, PubMed |
| `TxDb.*`, `EnsDb.*`, one per organism per build | `annotation.gene`, `annotation.transcript`, `annotation.exon`, `reference.genome` | Ensembl 116, 276 species: 7.4M genes, 14.1M transcripts, 143.3M exons |
| `GO.db` | `ontology.term`, `ontology.relationship` | GO, plus CL, UBERON, MONDO, EFO, DO, HsapDv and MmusDv: 273,258 terms, 514,649 edges |
| AnnotationHub, ExperimentHub | `resource.*` (see below) | CELLxGENE Discover. The hubs' own 117,671 records are planned |
| `bugsigdbr` | `raw.bugsigdb__full_dump`, `annotation.signature_taxon` | BugSigDB v1.3.1: 7,365 signatures, 59,486 signature-taxon rows |
| `Orthology.eg.db` | `annotation.ortholog` | NCBI gene_orthologs: 37.8M ortholog pairs across 1,753 taxa, stored in both directions, stacked by `source` so a second writer can join |
| OrgDb symbols | `annotation.hgnc__gene` | HGNC complete set: 45,083 approved genes, 128,704 cross-references (Entrez, Ensembl, UCSC, OMIM) |
| nothing equivalent | `annotation.mane__transcript` | MANE v1.5: 19,437 transcripts (19,363 Select, 74 Plus Clinical) pairing RefSeq and Ensembl |
| `gwascat` | `clinical.gwas_catalog__association`, `clinical.gwas_catalog__study` | GWAS Catalog 2026-09-15: 1,192,472 associations, 230,057 studies, traits as ontology term ids — EFO, OBA, MONDO, HP, GO, as the MAPPED TRAIT URI gives them — that join `ontology.term` |
| nothing equivalent | `annotation.interaction`, `annotation.complexportal__complex`, `annotation.complexportal__participant` | BioGRID 5.0.261 (2.94M interactions) and IntAct 2026-01-09 (1.79M) stacked by `source`; Complex Portal: 20,579 complexes, 101,561 participants |
| `rWikiPathways` (API client) | `annotation.wikipathways__pathway`, `annotation.wikipathways__gene_pathway` | WikiPathways 20260910: 1,957 pathways in 18 species, 76,046 gene-pathway rows |
| nothing equivalent | `annotation.cellosaurus__cell_line`, `annotation.cellosaurus__xref`, `annotation.cellosaurus__disease` | Cellosaurus 56.0: 168,970 cell lines, 473,381 cross-references (DepMap, ENCODE, GEO, CLO...), 124,953 disease rows |
| nothing equivalent | `annotation.rnacentral__rna`, `identifier_mapping` under `source='RNACENTRAL'` | RNAcentral 27: all 264M id-mapping rows landed; derived for human and mouse so far (5.9M ncRNA cross-references to miRBase, Rfam, HGNC, Ensembl, RefSeq) |
| nothing equivalent | `annotation.icite__publication`, `annotation.icite__metrics`, `annotation.icite__citation` | NIH iCite: every PubMed record and ~930M citation edges |
| nothing equivalent | `annotation.pubtator3__mention` | NCBI PubTator3, 2026-09-19 dump landed whole: 478M paper–concept links (disease 185M, chemical 148M, gene 82M, species 55M, mutation 8M) keyed by `pmid`, concept and the asserting `resource` (text mining, MeSH, gene2pubmed, CTD, ClinVar, BioGRID…), so curated-only is a filter; joins `icite__*` and `ncbi__gene` |

Knowingly not served: KEGG pathways (redistribution is restricted) and the
legacy protein-domain columns of OrgDb.

## Pointers to data, not copies of it

Large data stays where it lives. The `resource` namespace catalogs it (what
exists, how big it is, what it contains, where to fetch it) so that finding a
dataset is a query, and the bytes come from the original host.

| Resource | In the catalog | Points at |
| --- | --- | --- |
| [CELLxGENE Discover](https://cellxgene.cziscience.com) | 2,228 datasets in 391 collections: 291.8M cells (171.1M primary), 10 species, 664 spatial datasets | `h5ad_uri` per dataset, and the Census `2025-11-08` SOMA build on public S3 |
| CELLxGENE ontology links | 44,139 rows in `resource.resource_relationship`: cell type, tissue, assay, disease | terms in `ontology.term`, so a dataset search can walk the ontology |
| [BEDbase](https://bedbase.org) | BEDbase's own monthly Parquet snapshot (2026-09-01), landed whole: all 663,721 BED files and 22,188 bedsets, 2.0M `resource_relationship` rows — 1.43M to GEO/ENCODE accessions, 578,552 `member_of_bedset` | every genome complete, hg38 included (546,706); per-file URIs, size and statistics are not in the snapshot — see #115 |
| [ENCODE](https://www.encodeproject.org) | 28,642 experiments and 1,659,000 files, 1.71M `resource_relationship` rows (file → dataset, experiment → biosample term and target gene) | `href` and public S3 URI per file; every one of BEDbase's 405,210 ENCODE file targets now resolves |
| [eQTL Catalogue](https://www.ebi.ac.uk/eqtl/) | release 7: 758 datasets from 42 studies, tissue and cell type as UBERON/CL/EFO terms | summary statistics and credible sets on the EBI FTP, by URI |

Human datasets containing any kind of T cell, largest first, with the file to
fetch. The recursive CTE walks `is_a` so subtypes need not be listed by hand
(`bioc` is attached as in [Query it](#query-it)):

```sql
WITH RECURSIVE descendants(term_id) AS (
  SELECT 'CL:0000084'                      -- T cell
  UNION
  SELECT r.subject_id
  FROM bioc.ontology.relationship r
  JOIN descendants d ON r.object_id = d.term_id
  WHERE r.predicate = 'is_a' AND r.ontology = 'cl'
)
SELECT DISTINCT ds.title, ds.cell_count, ds.h5ad_uri
FROM bioc.resource.resource_relationship rr
JOIN descendants d ON rr.target_id = d.term_id
JOIN bioc.resource.cellxgene__dataset ds   -- resource_id is the dataset VERSION id
  ON ds.dataset_version_id = rr.resource_id
WHERE rr.relationship = 'has_cell_type'
  AND ds.taxon_id = 9606
ORDER BY ds.cell_count DESC;
```

## Status

Ensembl 116 is live on Cloudflare R2 for 276 species. Human and mouse as an
example of scale:

| Table | Human | Mouse |
| --- | --- | --- |
| `raw.ensembl__gtf` | 11,248,794 | 8,417,898 |
| `annotation.gene` | 78,941 | 78,348 |
| `annotation.transcript` | 646,577 | 481,956 |
| `annotation.exon` | 5,087,789 | 3,763,037 |
| `annotation.identifier_mapping` | 43,458 | 77,797 |

Ingest takes under a minute per species. The genome-feature tables
(`annotation.gene`, `annotation.transcript`, `annotation.exon`,
`reference.genome`) are stacked multi-writer tables: every row names its
asserting provider in a `source` column — `'ENSEMBL'` today — so RefSeq or
GENCODE later land as new rows, not new tables. They are keyed by assembly too
(`genome_id`): Ensembl ships 13 mouse, 28 pig and 12 sheep assemblies under one
taxon id each, so for a taxon with more than one loaded, pick one —
`reference.genome.is_canonical` marks the reference assembly. Not in the public
release yet: the live tables predate `genome_id` on the feature tables and
`is_canonical` (production migrations owed in #176), so this query fails there
today; with one assembly loaded per taxon, `taxon_id` alone selects it.

```sql
SELECT count(*) FROM bioc.annotation.gene g
JOIN bioc.reference.genome r USING (genome_id, taxon_id, source)
WHERE g.taxon_id = 10090 AND r.is_canonical;
```

NCBI Gene adds the attributes a GTF cannot carry — descriptions, aliases,
cytogenetic bands, Entrez cross-references. Its raw tables are landed **whole**,
every organism NCBI knows, because raw is an audit trail and a resource in its
own right rather than a function of what we currently derive:

| Table | Rows |
| --- | --- |
| `raw.ncbi__gene_info` | 71,471,729 |
| `raw.ncbi__gene_history` | 27,079,420 |
| `raw.ncbi__gene2ensembl` | 17,859,274 |

| Derived (all 51,796 taxa) | Rows |
| --- | --- |
| `annotation.ncbi__gene` | 72,153,077 |
| `annotation.identifier_mapping` (NCBI-asserted) | 121,856,131 |

Landing streams the files in record batches, so it needs little memory.
Deriving every taxon is a single merge per table that holds the whole scope in
memory. Measured into R2 on 2026-09-12 (land + derive, per command):

| Command | Derived rows | Time | Peak memory |
| --- | --- | --- | --- |
| `ingest-ncbi` | 72.2M genes, 121.9M mappings | 6m40s | 131 GB |
| `ingest-gene2go` | 124.7M | 4m34s | 110 GB |
| `ingest-ncbi-pubmed` | 82.9M | 1m44s | 35 GB |
| `ingest-ncbi-accession` | 330.9M mappings | 13m37s | 320 GB (first load); 19m59s, 435 GB when re-merged against the existing rows on 2026-09-18 — see #147 |

A one-species refresh (`--taxa 9606`) stays small.

Both sources coexist in `annotation.identifier_mapping` without retiring each
other: 121,255 Ensembl-asserted rows and 846,880 NCBI-asserted rows, live
simultaneously. That is the merge scope naming its writer, verified at scale.

**BugSigDB**: `raw.bugsigdb__full_dump`, 7,425 curated microbial signatures at
release tag `v1.3.1`, CC BY 4.0. Landed from a tag rather than the hourly
`devel` export, so it is immutable and citable — each release carries a Zenodo
DOI. The two nested member-list columns are unpacked into
`annotation.signature_taxon`, one row per signature member (59,486 rows).

The release manifest now carries both version axes at once, which is the point of
[ADR-0007](docs/adr/0007-release-manifest.md): `bugsigdb` resolves to `v1.3.1` by
`release_number`, `ncbi_gene` to a date by `retrieval_date`. It is keyed
`(release, source, artifact)`: `ncbi_gene` has a row per dump (`gene_info`,
`gene2ensembl`, `gene_history`, …), `ensembl` a row per species, `obo` a row per
ontology, each with its own URL and row count. The public release does not
carry `artifact` yet (#176), so it shows one summed `ncbi_gene` row:

```sql
SELECT source_version, row_count, url
FROM bioc.provenance.release WHERE release = '2026.09' AND source = 'ncbi_gene';
```

Serving is the public release on R2 ([Query it](#query-it)), static files
with **anonymous public read** — no token needed. The Iceberg catalog behind
icegate still holds the Type-2 history until phase 2 of #187 retires it.
Browse the release — tables, column docs, row counts, copyable queries and an
in-browser query box — at https://bioconice.cancerdatasci.org/explorer/.

Not yet: the `ensembl` row of the release manifest (see below), sequence lengths,
and everything in Milestone 2.

> **Known gap.** `provenance.release` currently holds only the `ncbi_gene` row.
> The manifest is written by each source's `land_raw`, and R2's Ensembl data was
> landed before [ADR-0007](docs/adr/0007-release-manifest.md) existed, so release
> 2026.08 is not yet reproducible from the manifest alone. Re-landing the GTFs
> fixes it; making the manifest writable without a re-land would be better.

## Query it

No account, no token, no extension to install — anonymous read is public:

```sql
ATTACH 'https://data.bioconice.cancerdatasci.org/latest/bioconice.duckdb' AS bioc (READ_ONLY);
```

`bioconice.duckdb` holds only views, one per table, named as before
(`bioc.annotation.gene`), over the release's Parquet files. `latest/` moves
with each release; pin one by its dated folder
(`https://data.bioconice.cancerdatasci.org/v2026-11-01/bioconice.duckdb`).
Only the newest 4 dated folders are kept (plus the one just uploaded, if it
is older), about four weeks once releases go weekly; a monthly archive on
Hugging Face, tagged `YYYY-MM`, becomes the copy to cite
([ADR-0016](docs/adr/0016-release-cadence-weekly-r2-monthly-hf.md)). The
releases, with row counts and checksums, are at
https://bioconice.cancerdatasci.org/releases. For a local copy (about 57 GB),
run that folder's `restore.sql`, which materialises every table and checks the
row counts against `manifest.json`:

```sh
curl -O https://data.bioconice.cancerdatasci.org/latest/restore.sql
duckdb bioconice-local.duckdb < restore.sql
```

Each folder also holds `croissant.json`,
[Croissant 1.1](https://docs.mlcommons.org/croissant/docs/croissant-spec-1.1.html) metadata
for the release: one record set per table, column docs and types, and each identifier
column's Bioregistry prefix as its semantic type (`gene_id` → `bioregistry:ncbigene`).

From R, the same `ATTACH` through the duckdb package:

```r
con <- DBI::dbConnect(duckdb::duckdb())
DBI::dbExecute(con, "ATTACH 'https://data.bioconice.cancerdatasci.org/latest/bioconice.duckdb' AS bioc (READ_ONLY)")
DBI::dbGetQuery(con, "SELECT count(*) FROM bioc.annotation.gene WHERE taxon_id = 9606")
```

A release holds current rows only, with no row-history columns
(`valid_from`, `valid_to`, `landed_in`; dropped by #222). To reproduce a
result, pin the dated release (`/v<date>/` instead of `/latest/`); row history
before that lives in the Type-2 Iceberg tables, which become a frozen archive (ADR-[0013](docs/adr/0013-versioned-datasets-not-versioned-rows.md),
[0014](docs/adr/0014-public-releases-are-parquet-plus-duckdb-views.md)).

The TxDb query — a canonical transcript's exons in biological order, with
coding bounds:

```sql
SELECT e.rank, e.start, e.end, e.strand, e.cds_start, e.cds_end, e.cds_phase
FROM bioc.annotation.gene g
JOIN bioc.annotation.transcript t USING (gene_id, taxon_id, source)
JOIN bioc.annotation.exon e USING (transcript_id, taxon_id, source)
WHERE g.symbol = 'TP53' AND g.taxon_id = 9606 AND g.source = 'ENSEMBL'
  AND t.canonical
ORDER BY e.rank;
```

Order by `rank`, never by coordinate: on the minus strand the two disagree and
coordinate order reverses the transcript.

## iCite

NIH's bibliometrics for every PubMed record, from the monthly
[iCite Database Snapshot](https://nih.figshare.com/collections/4586573)
(CC BY 4.0). The raw table holds the latest snapshot verbatim, citation lists
included. Two derived tables split the columns by how fast they change:
`annotation.icite__publication` is what a paper *is* (doi, title, authors,
journal, year, flags), Type 2 by `pmid`; `annotation.icite__metrics` is how it
is cited as of one snapshot, keyed by `(pmid, snapshot)`, so every month's RCR
and citation counts are kept without opening 40M version rows. Both join to
`annotation.ncbi__gene_pubmed` on `pmid`. `annotation.icite__citation` is the
graph itself, ~930M `(citing_pmid, cited_pmid)` edges exploded from the
`references` lists (exactly the Open Citation Collection) and merged in 16 shards of `cited_pmid`; "who cites X" is
`WHERE cited_pmid = X`.

```sh
BIOCONICE_SCRATCH=/data/tmp uv run bioconice ingest-icite --release 2026.09             # latest snapshot
uv run bioconice ingest-icite --release 2026.09 --snapshot 2026-08                     # a named one
uv run bioconice ingest-icite --release 2026.09 --snapshot 2026-08 --csv icite_metadata.csv  # already extracted
```

The zip is ~14 GB and the CSV ~40 GB; they are kept under `BIOCONICE_SCRATCH`
(default: the system temp dir) and reused on re-run.

## Ingest it

```sh
uv run bioconice ingest-ensembl homo_sapiens --release 2026.08 --ensembl-release 116
uv run bioconice ingest-ensembl homo_sapiens --release 2026.08 --transform-only
uv run bioconice ingest-ncbi --release 2026.08                    # every taxon in the dump
uv run bioconice ingest-ncbi --release 2026.08 --taxa 9606,10090  # just these
```

The NCBI dumps are always landed whole and, by default, *derived* whole too:
one merge per table covering every taxon NCBI Gene carries. `--taxa` narrows
the derivation to named species — a cheap refresh of one organism. A
single-taxon scope is contained in the all-taxa one, so the two can alternate
without either retiring the other's rows.

`--release` is the biocOnIce release; `--ensembl-release` is the upstream
version. With no `BIOCONICE_URI` set this writes a local sqlite warehouse in
`./warehouse`, so nothing needs cloud credentials. Set `BIOCONICE_URI`,
`BIOCONICE_WAREHOUSE` and `BIOCONICE_TOKEN` to write to a REST catalog instead
— the ingest code is identical either way.

Ingest is ELT in two phases. **Land** writes the GTF verbatim into
`raw.ensembl__gtf`, attribute blob and all. **Transform** derives the annotation
tables from it, so reinterpreting a source — a parsing fix, an attribute nobody
needed before — is a re-run rather than a re-download. That is what
`--transform-only` does.

## Conventions

`gene_id` is the bare Ensembl stable id (`ENSG00000141510`) with the upstream
`version` as its own column, so a version bump updates a row rather than
creating one. Coordinates are 1-based and end-inclusive, following Ensembl and
GTF, **not** the 0-based half-open convention of BED and UCSC. UTRs are derived
from CDS bounds rather than stored, so a transcript with no CDS has no UTRs
instead of empty ones. Every column carries an Iceberg `doc`, which reaches R
and Python clients as Arrow field metadata. Plain-named tables in a derived
namespace (`annotation.gene`, `annotation.identifier_mapping`) are
multi-writer: rows are discriminated — and merge-scoped — by `source`, the
asserting provider; single-source views carry a `source__` prefix
(`annotation.ncbi__gene`).

A biocOnIce release is a point-in-time claim across the whole catalog,
expressed by the `first_seen` / `retired_in` columns rather than by Iceberg
time travel — see [SPEC.md](SPEC.md#versioning-model) for why.

## Ask an assistant

`bioconice-mcp` (issue #100) hands an MCP-capable assistant the same
anonymous, read-only access the "Query it" section above describes by hand:
`list_tables`, `describe_table` (live column docs, not a copy of them),
`resolve_release`, a guarded `query`, and a fixed set of worked `recipes`
(gene → citing literature, dataset by cell-type rollup, ...). No account, no
token, same as the raw DuckDB `ATTACH`. The server runs locally over stdio:
queries execute on your machine against the public release. No hosted
endpoint is offered.

**Claude Desktop** (`claude_desktop_config.json`) and **Claude Code**
(`claude mcp add`, or `.mcp.json`) read the same shape:

```json
{"mcpServers": {"bioconice": {"command": "uvx", "args": ["--from", "git+https://github.com/seandavi/bioc-on-ice", "bioconice-mcp"]}}}
```

For Claude Code specifically, that is also one command:

```sh
claude mcp add bioconice -- uvx --from git+https://github.com/seandavi/bioc-on-ice bioconice-mcp
```

The [MCP guide](https://bioconice.cancerdatasci.org/guides/mcp.html) covers
Claude Desktop's config (it needs an absolute `uvx` path), each tool and what
it returns, and example prompts.

## Develop

```sh
uv run pytest       # raw ingest -> transform -> query, on a fixture, offline
```

## Release it

A release is built locally, gated against the previous published release, then
uploaded. The upload writes `v<date>/` and `latest/`; without `--apply` it only
prints the plan.

```sh
uv run bioconice publish --out release/
uv run bioconice gate --release release/        # vs latest/; exits non-zero on a failed check
uv run bioconice upload --release release/      # dry run
uv run bioconice upload --release release/ --apply
uv run bioconice upload --prune-only --apply    # only the keep-4 pruning, around latest/
```

The gate (`src/bioconice/gate.py`, over the shared `cdsci.publish.gate`) checks every
table's columns and types and keeps its row count within bounds of the previous
release. Tables with a contract also get key (not null, unique) and join checks.
Tables still without one are listed in `UNCONTRACTED_TABLES` (#208). It also checks that `manifest.json` gives each
table's true row count, columns and types, and it refuses a reference that is not
older than the bundle: once `latest/` is this release, pass
`--reference https://data.bioconice.cancerdatasci.org/v<date>` instead. The README
queries run on the bundle as warnings only.

A pass writes `gate.json` into the bundle, bound to its `manifest.json` by sha256.
Once a month that bundle is archived on Hugging Face, as one commit tagged
`YYYY-MM` of its release date
([ADR-0016](docs/adr/0016-release-cadence-weekly-r2-monthly-hf.md)):

```sh
uv run bioconice hf-push --release release/          # dry run
uv run bioconice hf-push --release release/ --apply  # seandavis/bioconice@YYYY-MM
```

`hf-push` refuses a bundle without a matching `gate.json` or whose Parquet does
not match the manifest sha256s, does nothing if the tag already holds this
`manifest.json`, and fails if it holds another (a release is never replaced). The
token is `HF_TOKEN`, else GSM secret `cdsci-huggingface-token` (project
`cdsci-infra`). `systemd/bioconice-hf-push.{service,timer}` runs it every Monday with
`--once-a-month`, which does nothing once the month has its tag.

The weekly release (Sundays 00:00 UTC, ADR-0016) runs the four commands above as
`scripts/release.sh` from a systemd `--user` timer on onclappc02; see
[`systemd/README.md`](systemd/README.md) for the units, install and recovery.

A release that changes a table's columns cannot pass that script's gate. It is run
once by hand with the owner's approval, `gate --allow-schema-change` (dropped
row-history columns) or `gate --allow-column-change` (any column change), with the
timer stopped and under the script's lock
([one-off procedure](systemd/README.md#one-off-a-release-that-changes-columns-222-183)).
A table that legitimately grew past the row bounds needs no one-off: the approved
counts go in `scripts/release.sh` as `gate --allow-row-growth TABLE=FROM:TO`
([gate recovery](systemd/README.md#recovery)).

## Acceptance

[SPEC.md](SPEC.md#acceptance-criteria) sections A–C, checked against the live
deployment through the gateway, anonymously — SELECTs, metadata reads and one
unauthenticated write that must be refused. About five minutes; deselected from
the default run:

```sh
uv run pytest -m slow tests/acceptance -rsx
```

`-rsx` lists the gaps: criteria that need the write key (A3, A4, C4's keyed
half) or a browser (C3, #116) are skips, and criteria the live catalog does not
yet meet are strict xfails, which start failing the day the gap closes.
[`tests/acceptance/questions.json`](tests/acceptance/questions.json) is the
held-out question set for criterion B4: an agent under test gets the endpoint
and the `question` text only, and is right when its SQL returns `expected`.

## Licence

The code is [MIT](LICENSE). The data keep their sources' own terms: each
source's licence is on its page at
<https://bioconice.cancerdatasci.org/sources/> and in the table descriptions.
