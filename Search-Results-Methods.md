How each figure and table on the PETadex search results page (`/results`) is computed. It applies to results with `search_version` 1.5.0 or later, which are searched against the **v260701** corpus. Each section's heading matches the "Methods ↗" link beside the figure it describes.

## Search

- **Corpus (v260701):** about 299 million protein sequences from three origins:
  - **Plasticome:** characterized plastic-degrading enzymes, curated from PAZy and the literature. IDs start with `PL`.
  - **NCBI nr:** uncharacterized relatives from NCBI's non-redundant protein database. IDs start with `NR`.
  - **Logan:** open reading frames assembled from public sequencing runs (SRA) by the Logan project. IDs start with `LG`.
- Every sequence carries a complete catalytic core, by construction of the corpus.
- **Clusters:** the corpus is clustered hierarchically at 90 %, 60 % and 30 % identity. On the page, **Family** is the 60 % cluster, named by its representative (centroid) sequence.
- **Engine:** DIAMOND `blastp --very-sensitive`, with an E-value cutoff of 1e-3. The search runs over corpus shards. When the corpus manifest records the total corpus size, it is passed as `--dbsize`, so E-values are on the whole corpus's scale.
  - Hits are ranked by bit score (descending), with ties broken by E-value (ascending).
  - The top 500 hits are stored. Every significant hit can be exported from the results page.
- **Identity** is DIAMOND's `pident`: identical positions over the alignment length.
- **Query coverage** is the share of the query between `qstart` and `qend`.

## Hits

- One row per stored hit, in search rank order by default. Every column header sorts.
- **Filters** apply to every hit, not only the visible page: origin, an identity window, a coverage floor and a sample keyword.
- **Hide near-duplicates** keeps the best-ranked hit of each 90 % cluster.
- **Evidence badges** give each metadata value's source:
  - *stated*: written in the source record;
  - *measured*: an experimental value;
  - *organism physiology*: inferred from the host organism;
  - *inferred*: derived from other fields;
  - *profile*: assigned by the environment classifier.
- **Sample keywords** (saline, hot, waste, plastic) are literal pattern matches in a BioSample's recorded text and its study title. They describe the sample record, never the enzyme.
- Downloads (FASTA, CSV, JSON) contain the filtered rows. FASTA headers are the bare PETadex ID.

## Identity

- **Identity by origin:** hits in 5 % identity bins, stacked by origin.
- **Query coverage vs identity:** each hit at (query coverage, identity).
  - Top right are close relatives over the whole query.
  - High identity at low coverage is a shared domain or fragment, not a full-length relative.
- Origin colors: Plasticome blue, NCBI nr orange, Logan green. The palette is checked for color-vision deficiency in both themes.

## Coverage and alignment

- **Depth:** the number of hits whose alignment covers each query position, over all stored hits.
- **Map:** one row per hit in rank order, drawn in query coordinates. Each bar spans `qstart`–`qend`.
  - Thin grey extensions are the hit's own sequence before and after the aligned region (`sstart − 1` and `slen − send`). They are drawn to scale up to 80 residues, and longer ones are labelled with their length.
- Rows are colored by identity to the query or by origin.
- Per-residue comparisons in a hit's record ("Alignment to query") are rebuilt from DIAMOND's BTOP string together with the hit's full sequence.

## Phylogenetic tree

- **Sequences:** the query, every Plasticome hit, and the best-ranked hit of each 90 % cluster, in rank order, up to 200.
- **Alignment:** FAMSA, default settings.
- **Tree:** FastTree, `-lg -gamma` (LG substitution model with gamma-distributed rate heterogeneity).
  - Branch lengths are in substitutions per site.
  - The tree is unrooted and is drawn from FastTree's arbitrary root.
- The tree is built automatically, in the background, after every search, usually within about 10 s of the result.
- **Drawing:** circular, with branches to scale by default. The cladogram option aligns every tip on the outer circle.
- **Downloads:**
  - *Newick* is FastTree's output unchanged.
  - *SVG* is the tree as drawn, with the current branch-length and label-color settings, in light-theme colors.

## Multiple alignment

- The FAMSA alignment behind the tree.
- **Order:** by default, rows are sorted by identity to the query (DIAMOND `pident`), with the query first. *Tree* puts them in the tree's leaf order instead, so related sequences sit together.
- **Query columns only** (on by default) hides the columns where the query has a gap.
- Residues are colored by physicochemical class: hydrophobic, aromatic, polar, positive, negative, and special (G, P, C).
- **Download:** *Aligned FASTA* is the whole alignment, every column, rows in alignment order.

## Environments

The question is whether this search's Logan sequences come from some environments more often than a random PETadex Logan sequence does.

- **Unit:** each Logan hit with at least one profiled BioSample weighs 1. That weight is split over the environment profiles of its BioSamples, in proportion to sample counts. The background (a random PETadex Logan sequence) is computed the same way over the whole corpus.
- **× expected:** a profile's share among this search's Logan hits, divided by its background share. It is drawn on a log₂ axis centered on 1×: enriched to the right, depleted to the left.
- **Identity strata (≥ 90 % · ≥ 70 % · All):** the same computation, restricted to hits at or above that identity to the query. Background shares don't change.
  - *All* is the aggregator's own summary, computed over every stored hit.
  - The stricter strata are recomputed in the browser from the same hits.
  - Hover a bar to compare one profile across all three strata.
- **Significance (prototype):**
  - Test: an exact two-sided binomial test of the profile's count against its background share.
  - Correction: Benjamini–Hochberg q-values across all profiles.
  - Interval: a 95 % Wilson interval on the share, divided by the background share.
  - Fractional counts are rounded to whole numbers for the test.
  - Bars with q ≥ 0.05 are faded.
  - The test counts either each sequence (the default) or each 90 % cluster once, with its members' profile weights averaged. Hits are not independent, because one lineage can be sampled many times in one study, and the per-cluster unit guards against that pseudo-replication.
  - The background share is per sequence and is reused for the cluster unit as an approximation.
- **Validation:** how often these environments match a sequence's known source is being benchmarked against curated ground truth (the Plasticome, BacDive isolation categories, and Logan leave-one-out). Until results are published here, read the chart as a description of the hits, not a prediction.
- **BioSamples by environment:** every profile, in the chart's order. Clicking a bar opens its profile. Each lists its BioSamples among the hits in the current stratum. Each BioSample shows its study, recorded isolation source, country, most abundant species, keywords, and the hits it holds. BioSamples are sorted by most hits, then most runs.

## Data and code

- Search pipeline: `petadex/petadex-sequence-search` (orchestrator, workers, aggregator, align).
- Results page: `petadex/petadex.io`, `frontend/src/components/search/`.
