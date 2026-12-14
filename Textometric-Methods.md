# Textometric Methods

[Home](Home)

## Lexical evidence and positions

The Latin compiler uses a GF-generated candidate lexical bank and matching rules. Search normalization applies NFKC, case folding, ligature expansion, accent removal and Latin j/i and v/u equivalence. Original UTF-8 source objects are preserved and verified by SHA-256; Unicode character positions are zero-based with exclusive ends. The compressed postings store delta starts and lengths as little-endian uint32 pairs with zlib compression.

A target counts distinct starting word positions, not every matching rule. Counts for different targets are not additive. Specialized notions remain separate from universal themes. Candidate morphological matches may be ambiguous.

## Statistical profiles

Profiles include count, density per 1,000 words, coverage of fixed 200-word blocks, DP dispersion, sliding peaks (50/200/1,000 words), and positive synthetic 1,000-word sections. DP is half the sum of absolute differences between occurrence proportions and block-length proportions.

Calibration uses positive documents of at least 200 words, with at least 20 eligible documents per target. Percentiles use the nearest-rank convention. Of 910 targets, 888 were calibrated; 22 remain available through exhaustive search without invented thresholds.

| Mode | Meaning |
|---|---|
| Exhaustive | Every positive profile, including rare targets and short documents |
| Essential | Density threshold with at least two occurrences OR calibrated peak-200 threshold |
| Concentrated | Calibrated peak-200 threshold |
| Transversal | At least two occurrences, two positive synthetic sections and coverage at or above conditional P75 |
| Specific | Descriptive document/corpus density ratio, not a p-value |

## Relationships and similarity

Theme-pair co-occurrence requires distinct starting positions in a common fixed 200-word block. Lift is descriptive. Network edge weights use `ln(lift) * n/(n+s)`; the default graph filters use n >= 100, lift >= 1.1 and s = 100. Deterministic greedy community detection does not guarantee a global optimum. Minimum-cost graph paths are not logical inferences.

Document and editorial similarity use cosine on square-root transformed theme counts, optionally weighted by documentary IDF `1 + ln((D+1)/(df+1))`. A zero vector has no defined cosine. A high score does not demonstrate doctrinal or semantic equivalence.

Related passages and divisions are searched within one to 100 shortlisted documents (default 40). Only the selected scope is searched exactly. No full corpus-wide similarity matrix is stored.

## Structural profiles

Each admissible division has 128 dimensions, including absent themes. The actual v1.0 contract assigns an expression to a division by its starting word in `[first, end)`, even if the expression ends outside the division. It deduplicates starts per theme. Structural density, expected frequency, ratio to the rest of the document and peak-200 are descriptive statistics, not implicit significance tests. Overlapping or nested ranges must be combined by interval union for coverage, never by summing lengths.
