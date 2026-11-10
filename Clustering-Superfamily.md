[[Clustering]] › **Superfamily**

A superfamily groups [[Family|Clustering-Family]] clusters whose centroids are at least **30 % identical**. It is the broadest identity level; only the [[Domain|Clustering-Domain]] is above it.

## Definition

- **Input:** the centroids of the [[Family|Clustering-Family]] (60 %) clusters, clustered separately within each [[Domain|Clustering-Domain]].
- **Rule:** a family centroid joins a superfamily when its alignment to the superfamily centroid has **≥ 30 % identity** and covers **≥ 90 % of its core**. Alignments use DIAMOND's `--ultra-sensitive` mode at this level.
- **Membership is inherited:** every enzyme cluster and protein in a family belongs to that family's superfamily.
- **Centroid:** chosen in the source order PAZy → nr → Logan.
- **ID:** the centroid's PETadex ID, e.g. `/cluster/30/PL228`.
- **Parent:** each superfamily belongs to exactly one [[Domain|Clustering-Domain]].

## Counts in v260701

| | Count |
|---|---:|
| Superfamilies | 65,769 |
| Families grouped | 3,230,662 |
| Singletons (one family) | 18,866 (28.7 %) |

| Centroid source | Superfamilies |
|---|---:|
| PAZy (`PL`) | 76 |
| NCBI nr (`NR`) | 7,991 |
| Logan (`LG`) | 57,702 |

Because of the source order, a superfamily led by a Logan protein has no PAZy or nr member at all. So:

- **76 superfamilies contain a characterized PAZy enzyme.** They hold 15.8 % of all proteins.
- **PAZy and nr alone give 8,067 superfamilies.** Logan adds the other **57,702**, which contain only Logan proteins.
- **90.3 % of Logan proteins** fall into a superfamily that also has a PAZy or nr member; the remaining 9.7 % are in Logan-only superfamilies.

## Where it is used

- **Cluster page:** `/cluster/30/:id` lists the members and the families inside it.
- **Atlas:** the embedding atlas (UMAP and t-SNE of ESM-2 embeddings) plots one point per superfamily centroid.
- **Homepage:** "Superfamilies" counts this level.
- **Data:** column `c30` in `hierarchy.parquet`; `c30/` in `s3://petadex/petadex-clustering/20261104/`.

## Things to know

- **Uneven by domain.** `trypsin-like` has 3.2 % of all enzyme clusters but 20.0 % of all superfamilies (13,186), and the highest superfamily singleton rate of any domain (35.5 %). This has not been investigated.
- **More superfamilies than the earlier clustering.** v1.1 (2026-05-26) had 22,235 at 30 %; v260701 has 3.0× as many. The two are not like-for-like (full ORFs vs cores, different corpus and domains), and the difference is not fully explained.
