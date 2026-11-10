[[Clustering]] › **Domain**

The top level of the hierarchy. A domain is a structural class of catalytic core, based on CATH. PETadex v260701 has **15 domains**, and every [[Protein|Clustering-Protein]] belongs to exactly one.

Domains are not identity clusters. They partition the corpus *before* clustering: the [[Enzyme|Clustering-Enzyme]], [[Family|Clustering-Family]] and [[Superfamily|Clustering-Superfamily]] levels are all built separately inside each domain, so no cluster spans two domains.

## How a protein gets its domain

The domain comes from the PAZy enzyme the protein was found through, via a **component**:

1. **Components.** Each of the 486 PAZy enzymes carries a fixed component label (C001–C046). A component is a group of known enzymes connected by ≥ 30 % identity and e < 1e-5 in an all-vs-all comparison.
2. **Components → domains.** Each of the 46 components is assigned to one of the 15 domains. Most domains hold one component; `abhydrolase` holds 27, `betalactamase` 5 and `trypsin-like` 2.
3. **nr and Logan proteins inherit.** Each nr or Logan protein takes the component of the PAZy enzyme it matched best in the initial search, and its catalytic core is then confirmed with that component's HMM. Its domain is that component's domain.

Domain and component are both in `hierarchy.parquet` (`cath_domain`, `component`).

## The 15 domains

Sorted by number of proteins. Each column is a count of units at that level.

| Domain | Proteins | Enzymes (90 %) | Families (60 %) | Superfamilies (30 %) | Superfamilies with a PAZy enzyme |
|---|---:|---:|---:|---:|---:|
| `abhydrolase` | 112,935,829 | 14,798,413 | 1,524,968 | 28,379 | 52 |
| `cytochrome-p450` | 70,837,045 | 4,907,992 | 361,128 | 6,627 | 1 |
| `betalactamase` | 29,012,479 | 3,851,379 | 351,840 | 5,295 | 5 |
| `amidase-signature` | 18,210,616 | 1,863,544 | 92,757 | 667 | 4 |
| `metallo-phosphatase` | 15,523,050 | 1,282,086 | 120,628 | 1,120 | 1 |
| `trypsin-like` | 11,486,008 | 1,034,752 | 300,558 | 13,186 | 2 |
| `cupredoxins` | 11,403,171 | 899,455 | 44,402 | 1,065 | 1 |
| `peptidase-s8-s53` | 11,201,349 | 1,725,242 | 298,501 | 6,135 | 2 |
| `d-ala-esterase` | 6,782,218 | 646,508 | 20,604 | 178 | 2 |
| `acid-protease` | 6,433,757 | 211,038 | 36,218 | 1,574 | 1 |
| `sgnh-hydrolase` | 2,776,818 | 477,312 | 56,857 | 959 | 1 |
| `oxygenase-like` | 749,194 | 92,106 | 8,548 | 238 | 1 |
| `gh-deacetylase` | 638,836 | 89,769 | 3,074 | 37 | 1 |
| `cytochromec-like` | 622,059 | 134,197 | 9,725 | 284 | 1 |
| `peroxidase` | 74,917 | 8,923 | 854 | 25 | 1 |
| **Total** | **298,687,346** | **32,022,716** | **3,230,662** | **65,769** | **76** |

Every domain contains at least one PAZy enzyme, because every component starts from one.

## Data

In `s3://petadex/petadex-clustering/20261104/`, each level folder (`c90/`, `c60/`, `c30/`) has one file per domain: `members/<domain>.tsv` and `centroids/<domain>.faa`, named with the identifiers in the table above.

## Things to know

- **A component is not a domain, and neither is a cluster.** Components are pieces of a similarity network among known enzymes; one domain can hold many components (`abhydrolase` has 27). Clustering per domain rather than per component lets sequences from different components of the same domain join one superfamily.
- **The domain is inherited, not predicted per protein.** It is never recomputed from the protein's own structure or sequence.
