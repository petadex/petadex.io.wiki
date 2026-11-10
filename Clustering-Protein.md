[[Clustering]] › **Protein**

The smallest unit in PETadex: one protein sequence. Every other level of the [[Clustering]] is a group of proteins.

## What a protein is

- **One sequence from one source:** PAZy (`PL`), NCBI nr (`NR`) or Logan (`LG`). The ID prefix gives the source.
- **One catalytic core.** The core is the region of the sequence matched by a PETadex HMM. Only proteins with a *complete* core, carrying all catalytic residues, are in PETadex. If a protein has several HMM hits, only its single best hit is used, and only if that hit is complete.
- **The core is what is clustered.** Identity and coverage at every level are computed over the core, not over the full-length sequence. Two proteins with near-identical cores but different flanking regions fall into the same [[Enzyme|Clustering-Enzyme]] cluster.

## Counts in v260701

| Source | Proteins | Median core length |
|---|---:|---:|
| PAZy (`PL`) | 486 | |
| NCBI nr (`NR`) | 6,764,617 | 293 aa |
| Logan (`LG`) | 291,922,243 | 213 aa |
| **Total** | **298,687,346** | |

## Where a protein sits in the hierarchy

Every protein belongs to exactly one cluster at each level:

| Level | Column in `hierarchy.parquet` |
|---|---|
| [[Enzyme|Clustering-Enzyme]] (90 %) | `c90` |
| [[Family|Clustering-Family]] (60 %) | `c60` |
| [[Superfamily|Clustering-Superfamily]] (30 %) | `c30` |
| [[Domain|Clustering-Domain]] | `cath_domain` |

A protein is a **centroid** when it represents a cluster; otherwise it is a **member**. A protein can be the centroid at several levels at once (e.g. a PAZy enzyme that leads its enzyme cluster, family and superfamily), but never of more than one cluster at the same level.

## What a protein page shows

`/sequence/:id` gives the sequence, its catalytic core and catalytic residues, its 90 / 60 / 30 % clusters, and, for Logan proteins, the BioSamples and SRA runs it was assembled from.

## Things to know

- **Logan proteins can be fragments.** Logan ORFs are called stop-to-stop from assemblies, so the N-terminus may be missing or wrong. Their cores are shorter on average than nr cores.
- **Accessions:** only PAZy and nr proteins have an external accession (GenBank / RefSeq). Logan proteins are identified by their PETadex ID only.
