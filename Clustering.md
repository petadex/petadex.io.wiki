How the sequences in PETadex **v260701** are grouped. The site, the search results and the downloads all use this hierarchy.

## The hierarchy

Five levels, from the broadest to the single sequence:

| Level | What one unit is | Units in v260701 | Site route |
|---|---|---:|---|
| [[Domain|Clustering-Domain]] | A structural domain class (CATH-based) that a catalytic core belongs to | 15 | — |
| [[Superfamily|Clustering-Superfamily]] | A 30 % identity cluster | 65,769 | `/cluster/30/:id` |
| [[Family|Clustering-Family]] | A 60 % identity cluster | 3,230,662 | `/cluster/60/:id` |
| [[Enzyme|Clustering-Enzyme]] | A 90 % identity cluster | 32,022,716 | `/cluster/90/:id` |
| [[Protein|Clustering-Protein]] | One sequence, with one catalytic core | 298,687,346 | `/sequence/:id` |

- **Strictly nested.** Every protein is in exactly one enzyme cluster, every enzyme cluster in exactly one family, every family in exactly one superfamily, and every superfamily in exactly one domain. This was checked for all 15 domains.
- **Clustered on the catalytic core, not the full sequence.** Identity and coverage are measured over the core: the region matched by the PETadex HMMs. See [[Protein|Clustering-Protein]].
- **Clustered within each domain.** The three identity levels are built separately inside each of the 15 domains, so no cluster crosses a domain boundary. See [[Domain|Clustering-Domain]].

```
Domain (15)
└── Superfamily, 30 % (65,769)
    └── Family, 60 % (3,230,662)
        └── Enzyme, 90 % (32,022,716)
            └── Protein (298,687,346)
```

## Sources and IDs

Every protein comes from one of three sources. The ID prefix gives the source.

| Source | What it is | ID prefix | Proteins |
|---|---|---|---:|
| PAZy | Characterized plastic-degrading enzymes, curated from PAZy and the literature | `PL` | 486 |
| NCBI nr | Relatives in NCBI's non-redundant protein database | `NR` | 6,764,617 |
| Logan | ORFs assembled from public sequencing runs (SRA) by the Logan project | `LG` | 291,922,243 |

A cluster is named after its **centroid** (representative) protein, e.g. `/cluster/90/PL228`. Cluster IDs are therefore protein IDs.

## How the clusters are built

- **Tool:** the `unid/` pipeline by Benjamin Buchfink ([bbuchfink/clustering](https://github.com/bbuchfink/clustering)), with DIAMOND 2.2.4. Run completed 2026-11-04.
- **Order:** one domain at a time, levels built bottom-up and chained:
  1. **90 %**: all catalytic cores of the domain are clustered.
  2. **60 %**: the 90 % centroids are clustered.
  3. **30 %**: the 60 % centroids are clustered.

  Because each level clusters the centroids of the level below, nesting is exact.
- **Source priority:** within each level, sources are processed in the order PAZy → nr → Logan.
  1. PAZy cores are clustered among themselves.
  2. nr cores are mapped onto the PAZy centroids; the ones that do not map form new clusters among themselves.
  3. Logan cores are mapped onto the PAZy and nr centroids; the ones that do not map form new clusters among themselves.

  So a centroid is always from the highest-priority source in its cluster. If a cluster contains a PAZy enzyme, its centroid is a PAZy enzyme.
- **Membership rule:** a core joins a cluster when its alignment to the centroid reaches the level's identity (90, 60 or 30 %) and covers at least 90 % of the member core.
- **DIAMOND settings** for every alignment: `--ext full --comp-based-stats 0 --masking 0`. Sensitivity rises as identity drops; the 30 % level uses `--ultra-sensitive`.

## Counts by level

| Level | Clusters | Singletons | Centroid from PAZy | from nr | from Logan |
|---|---:|---:|---:|---:|---:|
| Enzyme (90 %) | 32,022,716 | 16,479,281 (51.5 %) | 360 | 2,359,241 | 29,663,115 |
| Family (60 %) | 3,230,662 | 1,541,646 (47.7 %) | 204 | 414,325 | 2,816,133 |
| Superfamily (30 %) | 65,769 | 18,866 (28.7 %) | 76 | 7,991 | 57,702 |

A singleton is a cluster with one member at that level. Per-domain counts are on the [[Domain|Clustering-Domain]] page.

## Data

The clustering is in the public `petadex` S3 bucket, under `s3://petadex/petadex-clustering/20261104/`. Start with `LAYOUT.md` there.

| File | Content |
|---|---|
| `hierarchy.parquet` | One row per core: `domain_id`, `petadex_id`, `source`, `component`, `cath_domain`, `c90`, `c60`, `c30` |
| `c90/`, `c60/`, `c30/` | Per level: `members/<domain>.tsv` (`centroid<TAB>member`, no header, including a self row per centroid), `centroids/<domain>.faa`, `counts.tsv` |

## Known limitations

- **One PAZy enzyme is missing.** PL559 (AII11221.1, a cupredoxin) is not in the clustering input, because only each protein's single best HMM hit is kept, and only if that hit is complete. PL559's best hit is incomplete, though its second hit covers the full catalytic site. Open.
- **Logan proteins are often fragments.** Logan ORFs are called stop-to-stop, and their cores are shorter (median 213 aa, against 293 aa for nr). A fragment can fail the 90 % coverage rule and form its own cluster.
- **Not comparable one-to-one with the earlier clustering (v1.1, 2026-05-26).** v1.1 clustered full-length ORFs from an older corpus over 11 domains; v260701 clusters catalytic cores over 15 domains. v260701 has 1.8× (90 %, 60 %) to 3.0× (30 %) as many clusters. The 30 % difference is not fully explained.
