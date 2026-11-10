[[Clustering]] › **Family**

A family groups [[Enzyme|Clustering-Enzyme]] clusters whose centroids are at least **60 % identical**. It is the middle level of the hierarchy.

## Definition

- **Input:** the centroids of the [[Enzyme|Clustering-Enzyme]] (90 %) clusters, clustered separately within each [[Domain|Clustering-Domain]].
- **Rule:** an enzyme centroid joins a family when its alignment to the family centroid has **≥ 60 % identity** and covers **≥ 90 % of its core**.
- **Membership is inherited:** every protein in an enzyme cluster belongs to that enzyme cluster's family.
- **Centroid:** chosen in the source order PAZy → nr → Logan.
- **ID:** the centroid's PETadex ID, e.g. `/cluster/60/PL228`.
- **Parent:** each family belongs to exactly one [[Superfamily|Clustering-Superfamily]].

## Counts in v260701

| | Count |
|---|---:|
| Families | 3,230,662 |
| Enzyme clusters grouped | 32,022,716 |
| Singletons (one enzyme cluster) | 1,541,646 (47.7 %) |

| Centroid source | Families |
|---|---:|
| PAZy (`PL`) | 204 |
| NCBI nr (`NR`) | 414,325 |
| Logan (`LG`) | 2,816,133 |

## Where it is used

- **Cluster page:** `/cluster/60/:id` lists the members, the enzyme clusters inside it and the superfamily above it.
- **Search results:** the *Family* column on the results page is the hit's 60 % cluster, named by its centroid. See [[Search Results Methods]].
- **Homepage:** "Enzyme families" counts this level.
- **Data:** column `c60` in `hierarchy.parquet`; `c60/` in `s3://petadex/petadex-clustering/20261104/`.

## Things to know

- **Not the same as the earlier atlas "family".** Before v260701, the site's atlas used "family" for a different unit (64,730 groups). In v260701, family always means the 60 % cluster.
- **Identity is measured between centroids.** Two members of a family can be less than 60 % identical to each other, since each is only required to be within 90 % of its enzyme centroid, and that centroid within 60 % of the family centroid.
