[[Clustering]] › **Enzyme**

An enzyme cluster groups [[Protein|Clustering-Protein]]s whose catalytic cores are at least **90 % identical**. It is the finest cluster level and groups near-identical cores.

## Definition

- **Input:** every catalytic core in PETadex, clustered separately within each [[Domain|Clustering-Domain]].
- **Rule:** a core joins a cluster when its alignment to the centroid has **≥ 90 % identity** and covers **≥ 90 % of the member core**.
- **Centroid:** the cluster's representative protein, chosen in the source order PAZy → nr → Logan. A cluster holding a PAZy enzyme is always led by one.
- **ID:** the centroid's PETadex ID, e.g. `/cluster/90/PL228`.
- **Parent:** each enzyme cluster belongs to exactly one [[Family|Clustering-Family]].

## Counts in v260701

| | Count |
|---|---:|
| Enzyme clusters | 32,022,716 |
| Proteins clustered | 298,687,346 |
| Singletons (one protein) | 16,479,281 (51.5 %) |

| Centroid source | Clusters |
|---|---:|
| PAZy (`PL`) | 360 |
| NCBI nr (`NR`) | 2,359,241 |
| Logan (`LG`) | 29,663,115 |

The 486 PAZy enzymes fall into 360 enzyme clusters, so some characterized enzymes are ≥ 90 % identical to one another.

## Where it is used

- **Cluster page:** `/cluster/90/:id` lists the members, the families above it, organisms and sample categories. Environment profiles of sequences are summarised at this level.
- **Search results:** *Hide near-duplicates* keeps the best-ranked hit of each enzyme cluster, and the phylogenetic tree uses the best-ranked hit of each enzyme cluster. See [[Search Results Methods]].
- **Data:** column `c90` in `hierarchy.parquet`; `c90/` in `s3://petadex/petadex-clustering/20261104/`.

## Things to know

- **Half of all enzyme clusters are singletons.** Nearly all are led by a Logan protein, and together they hold a small share of all proteins.
- **Fragments can split a cluster.** The coverage rule is measured on the member core. A Logan fragment covered less than 90 % by its closest centroid starts its own cluster, even at high identity.
